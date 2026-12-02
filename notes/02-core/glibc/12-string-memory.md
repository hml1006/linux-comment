# 字符串与内存函数：向量化实现与 CPU 分派

`memcpy`、`memmove`、`memset`、`strlen`、`strcmp` 这些函数看起来"只是循环"，实际上是 glibc 里被优化得最狠的部分：它们按 CPU 特性选择 SIMD 实现、处理对齐与页边界、区分重叠语义。它们不是系统调用，也不持有状态，但语义细节（尤其是重叠与越界）直接决定程序是否正确。本文讲通用原理，不绑定版本。

---

## 1. 为什么值得单独优化

这些函数是几乎所有程序的热路径：字符串处理、缓冲区拷贝、清零、比较。一次 `memcpy` 可能搬运几 KB 到几 MB，逐字节循环的吞吐远低于 SIMD。因此 glibc 为它们提供多套实现，并在加载时按 CPU 能力选择（IFUNC，见 [04-dynamic-linker §10](04-dynamic-linker.md)）。

优化手段：

- **宽加载/宽存储**：一次处理 16/32/64 字节（NEON、AVX、SVE）。
- **字-at-a-time 技巧**：`strlen` 用整字并行检测零字节，避免逐字节。
- **对齐处理**：头部/尾部用标量或掩码处理，主体用对齐的宽访问。
- **rep movsb / ERMS**（x86）：大块拷贝交给微码，配合 FSRM 优化短拷贝。
- **页边界安全**：`strlen`/`strcmp` 不能因为向量化而读到字符串结尾之后的未映射页。

---

## 2. memcpy 与 memmove：重叠语义

| 函数 | 重叠 | 语义 |
| --- | --- | --- |
| `memcpy(dst, src, n)` | **不允许重叠**（UB） | 可用任意顺序的宽存储，最快 |
| `memmove(dst, src, n)` | 允许重叠 | 保证结果如同先拷到临时区再写回 |

`memmove` 的实现根据 `dst` 与 `src` 的相对位置选择方向：

- `dst < src`：正向拷贝（从低地址到高地址），不会覆盖尚未读的源；
- `dst > src` 且区间重叠：反向拷贝（从高地址到低地址）；
- 不重叠：退化为 `memcpy` 路径。

```plantuml
@startuml
title memmove 的方向选择
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
start
:memmove(dst, src, n);
if (区间重叠?) then (否)
  :走 memcpy 快速路径;
  stop
else (是)
  if (dst < src?) then (是)
    :正向拷贝\n低 → 高;
  else (否)
    :反向拷贝\n高 → 低;
  endif
  stop
endif
@enduml
```

*图 2-1：重叠时方向决定正确性；不重叠时 memmove 与 memcpy 等价。*

要点：

- `memcpy` 的指针带 `restrict` 语义，编译器与实现都假设不重叠；**用 `memcpy` 拷重叠区间是未定义行为**，即使"看起来能工作"。
- 编译器可能把结构体赋值、`std::copy` 等 lowering 成 `memcpy`；若源/目的可能重叠，应显式用 `memmove`。
- `memcpy(dst, src, 0)` 合法，即使指针为 NULL（标准允许 n=0 时指针无效）。

---

## 3. memset 与清零

- `memset(p, c, n)` 把 `n` 字节设为 `(unsigned char)c`；向量化填充。
- `memset(p, 0, n)` 常被编译器识别为清零，可能用更宽的零存储或 `rep stosb`。
- **擦除敏感数据**不要用普通 `memset`：编译器可能因"之后不再读"而优化掉。用 `explicit_bzero()`（glibc）或 `memset_explicit()`（C23），它们保证不被优化消除。
- `calloc` 的清零与 `memset` 不同：新页本来为零时可跳过（见 [01-malloc §8](01-malloc.md)）。

---

## 4. strlen 与页边界安全

`strlen` 要找到第一个 `\0`。向量化实现的难点是**不能越界读**：字符串可能正好停在页末尾，下一页未映射，宽加载会触发 `SIGSEGV`。

常见策略：

- 先按字对齐处理头部，使主体加载落在对齐边界；
- 主体用整字/SIMD 并行检测零字节（如 `(x - 0x0101..) & ~x & 0x8080..` 技巧）；
- 接近页边界时改用掩码加载或逐字节，避免跨页；
- 尾部标量收尾。

因此 `strlen` 的耗时与字符串长度、对齐、是否跨页都相关；对未终止的缓冲区调用 `strlen` 会一直读到越界或崩溃——**它不检查长度**。需要限长时用 `strnlen`。

---

## 5. 比较与搜索

| 函数 | 语义 | 注意 |
| --- | --- | --- |
| `strcmp` | 按无符号字节比较到 `\0` | 与 locale 无关；locale 排序用 `strcoll`（见 [09](09-locale-iconv.md)） |
| `strncmp` | 最多比较 n 字节 | 不要求 NUL 结尾 |
| `memcmp` | 比较 n 字节 | 不要求 NUL；可用于二进制 |
| `strchr`/`strrchr` | 找首/末次出现 | 包含终止符的匹配语义 |
| `strstr` | 子串搜索 | 两串都需 NUL 结尾 |
| `strnlen` | 限长求长度 | 安全替代 `strlen` |

比较函数返回值的**符号**有意义（<0 / 0 / >0），但具体差值不保证；不要依赖差值大小。

---

## 6. CPU 分派：IFUNC 与 hwcap

glibc 用 IFUNC 让一个符号在加载时绑定到最优实现：

```plantuml
@startuml
title memcpy 的 IFUNC 分派
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "加载器 ld.so" as ld
participant "IFUNC resolver" as r
participant "CPU 特性" as cpu
participant "实现" as impl

ld -> r : 处理 IRELATIVE 重定位
r -> cpu : 读 hwcap / CPUID\n（NEON/SVE/AVX/ERMS…）
cpu --> r : 特性位
r -> impl : 选择 memcpy 变体
impl --> ld : 返回函数地址
ld -> ld : 写入 GOT
@enduml
```

*图 6-1：resolver 在加载阶段运行一次，之后调用直接命中选中的实现，无运行期分支开销。*

- arm64：通过 `AT_HWCAP`/`AT_HWCAP2`（`getauxval`）判断 NEON/SVE 等；
- x86：CPUID 判断 SSE/AVX/ERMS/FSRM；
- 选择结果对进程固定；`LD_HWCAP_MASK` 等可影响（调试用）。
- 因此同一二进制在不同 CPU 上走不同实现，性能与行为（如页边界处理）可能略有差异，但语义一致。

---

## 7. 加固与 fortified 变体

- `_FORTIFY_SOURCE` 会把 `memcpy`/`memset`/`strcpy` 等替换为 `__memcpy_chk`/`__memset_chk` 等带边界检查的版本；编译期已知大小时可静态报错，运行期越界触发 `__chk_fail`。
- `strcpy`/`strcat` 无边界检查，已被视为危险；优先 `snprintf`/`strlcpy`（若可用）/显式长度。
- fortified 不改变语义，只增加检查；不要依赖它代替正确的长度管理。

---

## 8. 常见错误

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 重叠拷贝结果错乱 | 用 `memcpy` 拷重叠区间（UB） | 改 `memmove` |
| `strlen` 崩溃/读越界 | 缓冲区未 NUL 终止 | 用 `strnlen` 或保证终止 |
| 向量化读取触发 SIGSEGV | 实现跨页读（极少见，多为自定义 SIMD） | 用库函数而非手写跨页 SIMD |
| 敏感数据残留 | `memset` 被优化掉 | `explicit_bzero`/`memset_explicit` |
| 比较结果差值被误用 | 依赖 `strcmp` 差值大小 | 只用符号 |
| 拷贝性能差 | 小拷贝走通用路径/未对齐 | 信任库分派；避免逐字节循环 |
| fortified 报错 | 编译期/运行期检测到越界 | 修正长度，而非关闭 fortify |

---

## 9. 小结

字符串/内存函数的复杂性不在算法而在**语义边界与硬件适配**：重叠决定 memcpy/memmove 的选择，页边界决定 strlen 的安全加载，CPU 特性决定 IFUNC 分派。理解这些，才能解释"为什么 memcpy 重叠会错"、"为什么 strlen 会崩"、"为什么同一函数在不同机器上快慢不同"。它们与 [01-malloc](01-malloc.md) 的缓冲区管理、[03-printf-scanf](03-printf-scanf.md) 的字符串输出共同构成 libc 的数据搬运层。
