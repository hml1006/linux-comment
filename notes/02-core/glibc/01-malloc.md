# malloc 与 ptmalloc2：用户态堆管理

`malloc()` 不是系统调用。内核只提供 `brk`、`mmap` 这类"批量化获取虚拟内存"的原语；如何把这些大块内存切成 `malloc(24)` 能返回的小块、如何合并、如何避免多线程争抢，全部由 glibc 的分配器完成。主流实现是 **ptmalloc2**（pthread malloc 2），本文讲它的通用设计，不绑定版本，也不引用行号。

---

## 1. 定位：批量化、缓存与碎片管理

内核的页分配器（伙伴系统 + SLUB）面向页和内核对象；用户态 `malloc` 的请求粒度小、生命周期不规则、线程分布不均。如果每次 `malloc` 都调用 `mmap`，开销不可接受，因此 ptmalloc2 做了三件事：

1. **批发**：一次向内核要一大段（`brk` 扩展堆，或 `mmap` 一块堆区），再切给调用者。
2. **缓存**：释放的 chunk 留在 bin/tcache 中，下一次同尺寸请求直接复用，不还给内核。
3. **隔离**：每个线程尽量绑定到独立 arena，减少锁竞争；小对象还有线程私有的 tcache，多数情况下完全不加锁。

代价是：**`free()` 不保证 RSS 下降**，因为内存往往还留在分配器的缓存里。这是很多"内存泄漏"误判的来源。

---

## 2. chunk：分配器的基本单位

已分配 chunk 与空闲 chunk 的布局不同，但都从同一个地址开始：

```plantuml
@startuml
title ptmalloc2 chunk 布局（64 位典型）
top to bottom direction
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
skinparam class {
  BackgroundColor #F5F5F5
  BorderColor #666666
  RoundCorner 8
}
hide empty members

class "已分配 chunk" as alloc {
  prev_size（前一块空闲时才有效）
  size + 标志位
  user data（返回给调用者的指针）
  ...
}
class "空闲 chunk" as free {
  prev_size
  size + 标志位
  fd（同尺寸 bin 前驱）
  bk（同尺寸 bin 后继）
  fd_nextsize / bk_nextsize（仅 largebin）
}
class "下一个 chunk" as next #E3F2FD {
  prev_size
  size
  ...
}

alloc --> next : + chunksize
free --> next : + chunksize
@enduml
```

*图 1-1：`malloc` 返回的是 user data 指针，chunk 头在它前面；`free` 通过 `size` 字段反推下一块的位置。`prev_size` 只在"前一块空闲"时有效，属于空间复用。*

关键字段：

| 字段/标志 | 含义 |
| --- | --- |
| `prev_size` | 前一个 chunk 的大小；前一块已分配时，这块空间可被前一块的用户数据使用 |
| `size` | 本 chunk 总大小（含头），低 3 位是标志 |
| `PREV_INUSE` | 前一块已分配；为 0 时可向前合并 |
| `IS_MMAPPED` | 该 chunk 由 `mmap` 单独映射，`free` 时直接 `munmap` |
| `NON_MAIN_ARENA` | 属于非主 arena，释放时要回到对应的 arena |
| `fd` / `bk` | 空闲时挂在 bin 上的双向链表指针（覆盖用户数据区） |
| `fd_nextsize` / `bk_nextsize` | largebin 的尺寸跳表，加速 best-fit |

约束：

- 64 位下对齐到 16 字节（`2 * sizeof(size_t)`）；最小 chunk 通常 32 字节，最小可用大小约 24 字节。
- `malloc(0)` 返回一个唯一的可释放指针（或 `NULL`），不保证可解引用。
- 用户可写范围以请求大小为准；`malloc_usable_size()` 返回的更大范围不应被依赖。

---

## 3. 分配路径：从快到慢

```plantuml
@startuml
title malloc 的分配路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
skinparam activity {
  BackgroundColor #F8F9FA
  BorderColor #666666
}
start
:请求大小对齐为 chunk 大小;
if (tcache 对应 bin 非空?) then (是)
  :弹出 tcache 项;\n几乎无锁;
  stop
endif
if (chunk 在 fastbin 尺寸范围?) then (是)
  :尝试 fastbin;\nLIFO，不合并;
  stop
endif
if (smallbin 尺寸?) then (是)
  :smallbin 精确匹配;\nFIFO;
  stop
endif
:扫描 unsorted bin;\n顺带把小/大块归入各自 bin;
if (找到合适 largebin?) then (是)
  :best-fit 拆分;
  stop
endif
if (top chunk 足够?) then (是)
  :从 top 切分;
  stop
endif
:sysmalloc：\nbrk 扩展主堆\n或 mmap 新堆/大块;
stop
@enduml
```

*图 1-2：真实实现有更多分支（合并、`malloc_consolidate`、arena 切换、mmap 阈值判断），但主路径就是"线程缓存 → 快速 bin → 常规 bin → top → 向内核要内存"。*

几个容易混淆的点：

- **tcache 在 fastbin 之前**：已释放的小块优先从线程缓存拿，连 arena 锁都不需要。
- **fastbin 不合并**：相邻 fastbin 块即使物理相邻也保持独立，直到一次较大的请求触发 `malloc_consolidate()`。
- **unsorted bin 是缓存而非最终分类**：新释放的块先进入 unsorted；下一次分配扫描它，把块按尺寸归入 smallbin/largebin，同时完成一次"顺带分配"。
- **大块直接 `mmap`**：超过阈值（典型 128 KiB，且会动态调整）的请求不进入 arena 的 bin，而是单独映射，`free` 时立即归还内核。

---

## 4. bins 与 tcache

| 结构 | 组织方式 | 尺寸范围（64 位典型） | 特点 |
| --- | --- | --- | --- |
| tcache | 每线程、每尺寸单链表 | 小尺寸，最多 64 个 bin | LIFO，默认每 bin 最多 7 个，无合并 |
| fastbin | 单链表 | 小尺寸，默认上限约 128 字节 | LIFO，不合并，`size` 校验防伪造 |
| smallbin | 双向循环链表 | 小于约 1 KiB，每 16 字节一档 | 精确匹配，FIFO |
| largebin | 双向链表 + 尺寸跳表 | 大于 smallbin | 按尺寸排序，best-fit |
| unsorted bin | 双向链表 | 所有刚释放、尚未分类的块 | 分配时的中转站 |

**tcache 的取舍**：它把"释放再分配"的常见模式变成无锁操作，但缓存的内存不会参与合并，也不容易被 `malloc_trim` 回收。多线程程序里每个线程都可能持有若干 tcache 块，这是 RSS 偏高的常见原因之一。

**largebin 的跳表**：同尺寸链表之外，还按尺寸维护 `fd_nextsize/bk_nextsize`，让"找不小于请求尺寸的最小块"不必遍历所有块。

---

## 5. arena：多线程扩展的核心

```plantuml
@startuml
title arena、heap 与线程的关系
top to bottom direction
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
skinparam rectangle {
  RoundCorner 12
  BackgroundColor #F8F9FA
  BorderColor #666666
}

rectangle "主 arena\n（进程启动即存在）" as main #FFF3E0 {
  rectangle "top chunk" as top
  rectangle "bins / tcache 指针" as bins
}
rectangle "非主 arena #1" as a1 #E3F2FD {
  rectangle "heap_info（mmap 64 MiB 区域）" as h1
  rectangle "subheap / top" as s1
}
rectangle "非主 arena #2" as a2 #E3F2FD {
  rectangle "heap_info" as h2
  rectangle "subheap / top" as s2
}
rectangle "线程 A" as t1
rectangle "线程 B" as t2
rectangle "线程 C" as t3

t1 --> main : 首次 malloc 后绑定
t2 --> a1 : 竞争时新建
t3 --> a2 : 继续扩展
main --> main : brk 扩展
a1 --> a1 : mmap 扩展
a2 --> a2 : mmap 扩展
@enduml
```

*图 1-3：主 arena 通过 `brk` 扩展进程堆；非主 arena 通过 `mmap` 获得固定大小的 heap 区域（典型 64 MiB），不够时再挂 subheap。线程默认先抢主 arena，失败或竞争激烈时才分配新 arena。*

- **arena 数量**有上限（通常与 CPU 数相关，可用 `MALLOC_ARENA_MAX` 限制）。上限存在的意义是防止线程数远大于核数时 arena 无限膨胀。
- **chunk 归属**由 `NON_MAIN_ARENA` 标志记录；在线程 B 中 `free` 线程 A 分配的块，会回到 A 的 arena，因此仍然可能产生锁竞争。
- **arena 锁**是普通的用户态锁（早期基于 futex），获取失败会尝试其他 arena；这也是 ptmalloc2 在多核扩展性上不如现代分配器的原因之一。
- `fork()` 时分配器需要处理锁状态：prepare 阶段锁住所有 arena，parent/child 阶段解锁，避免子进程继承一把"被其他线程持有"的死锁。

---

## 6. 与内核的交互

| 场景 | 内核接口 | 说明 |
| --- | --- | --- |
| 主 arena 扩展 | `brk` / `sbrk` | 调整 program break，连续扩展堆 |
| 非主 arena 创建 | `mmap` | 典型 64 MiB 预留，按需提交 |
| 大块分配 | `mmap` | 超过 mmap 阈值，独立映射 |
| 大块释放 | `munmap` | `IS_MMAPPED` 的块直接归还 |
| 堆收缩 | `brk` 回退、`madvise` | `malloc_trim`、`heap_trim` 触发 |
| 页回收提示 | `madvise(MADV_DONTNEED)` | 部分路径用于释放物理页 |

**mmap 阈值是动态的**：当程序释放了一个 mmap 分配的大块，分配器可能上调阈值（上限通常 32 MiB），让后续同样大小的请求改走 arena，减少 `mmap/munmap` 的频率。这就是"为什么第一次大分配慢、后面变快"的一个解释。

**trim 阈值**控制 top chunk 缩到多小才把内存还给内核；`M_TRIM_THRESHOLD`、`M_TOP_PAD` 会影响 `brk` 的收缩与预留。

观测接口：

```c
malloc_stats();          /* 向 stderr 打印各 arena 统计 */
mallinfo2(&mi);          /* 结构化统计 */
malloc_info(0, stdout);  /* XML 形式，适合脚本分析 */
malloc_trim(0);          /* 主动尝试归还空闲内存 */
```

---

## 7. free：缓存、合并与归还

`free()` 的主路径与 `malloc()` 相反：

1. **mmap 块**：`munmap` 立即归还；若开启了动态阈值，顺带调整阈值。
2. **tcache**：对应 bin 未满则直接入链，写 `key` 防重复释放；否则继续。
3. **fastbin**：尺寸合适则入 fastbin，不合并。
4. **常规合并**：检查前一块（`PREV_INUSE=0`）与后一块是否空闲，合并后放入 unsorted bin。
5. **top 合并**：如果与 top 相邻，直接并入 top，必要时收缩 `brk`。
6. **大块**：归入 largebin 的排序链。

合并是双向的：向后看下一块的 `size`，向前用 `prev_size` 与 `PREV_INUSE`。因此 **chunk 头被溢出破坏会导致分配器在 `free` 时崩溃或产生任意写**，堆溢出历来是漏洞利用的重点。

---

## 8. realloc、calloc 与可用大小

- `realloc(p, n)`：能原地扩展就扩展（合并后面的空闲块或从 top 切）；否则分配新块、拷贝、释放旧块。mmap 大块可能用 `mremap` 扩展。
- `realloc(p, 0)`：等价于 `free(p)` 并返回 `NULL`（不要依赖返回指针）。
- `realloc(NULL, n)`：等价于 `malloc(n)`。
- `calloc(n, m)`：检查 `n*m` 溢出，必要时清零；从 top 或 mmap 拿到的新页本来为零，可跳过清零。
- `malloc_usable_size(p)`：返回 chunk 可用字节数，通常大于请求值；只适合诊断，不适合作为缓冲区边界假设。

### 8.1 对齐分配

| 接口 | 对齐要求 | 说明 |
| --- | --- | --- |
| `posix_memalign(&p, align, size)` | align 为 2 的幂且 ≥ `sizeof(void*)` | 返回 0 成功，错误码直接返回（不设 errno）；`free` 释放 |
| `aligned_alloc(align, size)`（C11） | size 必须是 align 的整数倍 | 否则 UB/失败；`free` 释放 |
| `memalign(align, size)`（GNU/旧） | 2 的幂 | 已不推荐，用 posix_memalign |
| `valloc(size)` / `pvalloc(size)` | 页对齐 | 旧接口，不推荐 |

要点：

- 普通 `malloc` 已保证最大基本对齐（64 位下 16 字节）；只有 SIMD/页/DMA 等需要更大对齐时才用对齐分配。
- 对齐块同样走 chunk/bin 管理，`free` 统一释放；不要对对齐块用错释放函数。
- `posix_memalign` 失败时**不修改** `*p`，且返回错误码而非设 errno，检查方式与 malloc 不同。
- `aligned_alloc` 的"size 为 align 倍数"是 C11 硬约束，glibc 可能放宽但不应依赖。

---

## 9. 调优、安全与调试

### 9.1 常用调优

| 参数 | 作用 |
| --- | --- |
| `MALLOC_ARENA_MAX` | 限制 arena 数量，降低多线程 RSS |
| `M_MMAP_THRESHOLD` | 超过该值的请求走 `mmap` |
| `M_TRIM_THRESHOLD` | top chunk 收缩阈值 |
| `M_TOP_PAD` | 每次 `brk` 扩展的额外预留 |
| `M_ARENA_MAX` | 同上限，`mallopt` 形式 |
| `glibc.malloc.tcache_count` | 每线程每 bin 的 tcache 上限（tunables） |
| `glibc.malloc.mmap_threshold` | 新版通过 tunables 配置 |

### 9.2 安全机制

- **safe-linking**：空闲链表中的 `next` 指针与自身地址做异或/移位混淆，降低堆地址泄露后的利用价值；调试时看到的不是原始地址。
- **tcache key**：释放时写入 `tcache` 指针作为 `key`，再次释放同一块可检测 double free（可被绕过，但提高了门槛）。
- **size 校验**：fastbin/tcache 取出时校验尺寸对齐与范围。
- **malloc hooks 已移除**：不要再依赖 `__malloc_hook` 做内存跟踪，改用 `LD_PRELOAD`、`malloc_info` 或专门工具。

### 9.3 调试手段

```text
MALLOC_CHECK_=3         # 轻量一致性检查
MALLOC_PERTURB_=165     # 分配/释放时填充字节，暴露未初始化读
mtrace()/muntrace()     # 记录 malloc/free 轨迹
valgrind --tool=memcheck
gdb + p *((struct malloc_chunk*)p - 1)
```

---

## 10. 常见问题

| 现象 | 根因 | 排查 |
| --- | --- | --- |
| `free` 后 RSS 不降 | 内存留在 tcache/bin/top | `malloc_trim`、`malloc_info`、`MALLOC_ARENA_MAX=1` |
| 内存持续上涨但无泄漏 | 碎片或 per-thread 缓存 | 观察 arena 数与 tcache 上限 |
| 随机崩溃在 `free` | 堆溢出、double free、跨线程误用 | `MALLOC_CHECK_`、ASan、valgrind |
| `fork` 后子进程卡死 | 继承了被其他线程持有的 arena 锁 | 避免在多线程 fork 后立即 malloc；用 `posix_spawn` |
| `malloc` 返回 `NULL` | 虚拟地址空间/overcommit 限制 | 检查 `ulimit -v`、cgroup memory |
| 大块分配性能抖动 | 反复 `mmap/munmap` | 调整 mmap 阈值或使用池化 |

---

## 11. 小结

ptmalloc2 的本质是**在用户态维护一组按尺寸分级的空闲链表，并用 arena 把线程竞争局部化**。理解它之后，很多现象会变得可解释：`free` 不还内存、线程缓存导致 RSS 偏高、堆溢出为什么危险、`fork` 后为什么可能死锁。下一节 [02-stdio](02-stdio.md) 讨论另一类用户态缓冲——`FILE` 流；它与 malloc 一样，都是"内核不做、libc 代做"的典型。
