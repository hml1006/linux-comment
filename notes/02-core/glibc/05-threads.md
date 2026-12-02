# pthread：线程创建、栈、TLS 与生命周期

内核只提供 `clone()`：它创建的是一个"共享了部分资源的新任务"。把 `clone` 包装成 `pthread_create()`、管理线程栈、TLS、返回值、取消与析构，全部是 libc（NPTL，Native POSIX Thread Library）的工作。本文讲通用模型，不绑定版本。

---

## 1. pthread 到 clone 的映射

`pthread_create()` 最终调用 `clone()`，通过标志位决定与父线程共享什么：

| clone 标志 | 含义 | 对 pthread 的影响 |
| --- | --- | --- |
| `CLONE_VM` | 共享地址空间 | 线程能看到彼此的全局变量与堆 |
| `CLONE_FS` | 共享文件系统信息 | `chdir`、`umask`、根目录共享 |
| `CLONE_FILES` | 共享 fd 表 | `close` 会影响所有线程 |
| `CLONE_SIGHAND` | 共享信号处置 | `sigaction` 是进程级行为 |
| `CLONE_THREAD` | 同一线程组 | `getpid()` 相同，`gettid()` 不同 |
| `CLONE_SYSVSEM` | 共享 System V 信号量 undo | 与传统 IPC 语义一致 |
| `CLONE_SETTLS` | 设置 TLS 指针 | 新线程有自己的 TCB |
| `CLONE_PARENT_SETTID` | 父线程写入子 tid | `pthread_create` 拿到 tid |
| `CLONE_CHILD_CLEARTID` | 退出时清零 tid 并唤醒 | `pthread_join` 依赖它等待 |

注意"共享"与"独立"的边界：

- **信号处置**共享，但**信号屏蔽字**每个线程独立。
- **地址空间**共享，但**栈**各自独立。
- **凭证**（uid/gid）进程级共享；多线程 `setuid` 需要内部信号同步所有线程。
- **`exec()`** 会替换整个进程，其他线程全部消失。

---

## 2. 线程控制块与 TLS

```plantuml
@startuml
title struct pthread（TCB）与 TLS 的关系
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

class "线程栈（mmap 区域）" as stack #E8F5E9 {
  guard page（PROT_NONE）
  ...
  栈向低地址增长
}
class "struct pthread（TCB）" as tcb #FFF3E0 {
  self / TCB 指针
  tid / pid
  cancelhandling
  cleanup / cleanup_jmp_buf
  result
  joinid
  stackblock / stackblock_size
  guardsize
  specific（TSD 数组）
  robust_list
}
class "静态 TLS 块" as tls #E3F2FD {
  各 DSO 的 PT_TLS 副本
  __thread / _Thread_local 变量
}
class "DTV（动态 TLS 向量）" as dtv #F3E5F5 {
  模块 ID → TLS 块
}

stack --> tcb : 高地址端
tcb --> tls : 相邻/固定偏移
tcb --> dtv : 动态模块
@enduml
```

*图 2-1：TCB 通常位于线程栈块的一端，`TP`/`FS` 寄存器指向它；`pthread_self()` 只是读取这个指针。静态 TLS 与 TCB 一起分配，动态加载模块的 TLS 通过 DTV 查找。*

要点：

- `pthread_t` 本质上是 `struct pthread *`，不是内核 tid。
- 每个线程有独立的 `errno`、`__thread` 变量、栈保护 canary、取消状态。
- TLS 访问模型（IE/LE/GD/LD）决定代码是直接算偏移还是调用 `__tls_get_addr`，详见 [04-dynamic-linker](04-dynamic-linker.md) §9。
- 栈大小默认受 `RLIMIT_STACK` 影响，常见默认是 8 MiB；可用 `pthread_attr_setstacksize()` 调整。
- 栈末端有一页 `PROT_NONE` 的 guard page，溢出时触发 `SIGSEGV` 而不是静默破坏相邻映射。

---

## 3. pthread_create 的流程

```plantuml
@startuml
title pthread_create 的创建流程
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "调用线程" as p
participant "libc/NPTL" as n
participant "内核（clone）" as k
participant "新线程" as c

p -> n : pthread_create(&tid, attr, start, arg)
n -> n : 分配 struct pthread + 栈\n设置 guard、TLS、属性
n -> k : clone(CLONE_VM|…|CLONE_SETTLS\n|CLONE_CHILD_CLEARTID, …)
k --> n : 子 tid
k --> c : 新任务开始执行
c -> c : start_thread：设置 TLS/栈边界\n调用 start(arg)
c -> c : 返回值 → pthread_exit
n --> p : 0（成功）
@enduml
```

*图 3-1：`clone` 返回两次——父线程拿到 tid，子线程从入口函数开始执行。NPTL 在用户态完成栈、TLS、TCB 的准备工作。*

创建失败时常见原因：

- `EAGAIN`：线程数/内存限制（`RLIMIT_NPROC`、cgroup `pids.max`、栈空间不足）。
- `EINVAL`：属性非法（栈大小、guard 大小、调度参数）。
- `EPERM`：需要特权的调度策略/优先级。

---

## 4. 生命周期：join、detach、exit

线程有两种回收方式：

| 方式 | 行为 |
| --- | --- |
| joinable（默认） | 退出后资源保留，直到其他线程 `pthread_join()` 取走返回值并回收 |
| detached | 退出后自动回收；不能 join，返回值不可获取 |

`pthread_join()` 的等待基于 tid：

- 线程退出时内核清零 `tid` 并唤醒 futex（`CLONE_CHILD_CLEARTID`）；
- `pthread_join` 在 tid 上等待，返回后读取 `result`，释放栈与 TCB；
- 不能 join 自己（`EDEADLK`）；重复 join 同一线程是未定义行为。

`pthread_exit()` 与从入口函数 `return` 等价，都会：

1. 执行 `pthread_cleanup_push` 注册的清理函数（逆序）；
2. 调用 TSD 析构函数（最多若干轮，直到没有新值）；
3. 设置返回值；
4. 调用内核 `exit` 结束本线程；
5. 若为 detached，自动回收；否则等待 join。

`pthread_detach()` 可以在创建后或线程内部调用；detached 线程结束后资源立即释放，因此**不要再次访问它的 `pthread_t`**。

---

## 5. 线程取消

取消不是"杀线程"，而是一套协作机制：

| 概念 | 取值/行为 |
| --- | --- |
| 取消状态 | `PTHREAD_CANCEL_ENABLE` / `PTHREAD_CANCEL_DISABLE` |
| 取消类型 | `PTHREAD_CANCEL_DEFERRED`（默认）/ `PTHREAD_CANCEL_ASYNCHRONOUS` |
| 取消点 | `read`、`write`、`open`、`close`、`nanosleep`、`wait`、`accept`、`connect`、`recv` 等可能阻塞的函数 |
| 主动检查 | `pthread_testcancel()` |

流程：

1. `pthread_cancel(tid)` 设置目标线程的取消标志，并发送内部信号 `SIGCANCEL` 唤醒它；
2. 若为 deferred，目标线程在下一个取消点检查标志并开始退出；
3. 若为 async，信号到达时立即开始退出（风险高）；
4. 退出时执行 cleanup handler 与 TSD 析构，返回 `PTHREAD_CANCELED`。

注意：

- **取消点上的资源必须用 cleanup handler 释放**，否则锁、内存、fd 会泄漏。
- 在持有互斥锁时被取消，锁会保持锁定；若使用 robust mutex，内核可以在线程退出时标记 `EOWNERDEAD`（见 [06-futex-sync](06-futex-sync.md)）。
- 异步取消可能在任意指令处发生，几乎无法安全使用；除非有严格约束，否则不要开启。
- `pthread_setcancelstate(PTHREAD_CANCEL_DISABLE, …)` 可以保护临界区。

---

## 6. 线程局部存储（TSD）

pthread 提供两套 TLS：

| 机制 | 接口 | 特点 |
| --- | --- | --- |
| 编译期 TLS | `__thread`、`_Thread_local` | 由加载器/编译器实现，访问快 |
| 运行期 TSD | `pthread_key_create`、`pthread_setspecific`、`pthread_getspecific` | 动态键，适合库代码 |

TSD 要点：

- 每个键可关联一个析构函数；线程退出时按键值调用；
- 析构函数运行期间若又设置了新值，会继续下一轮，但有次数上限，防止死循环；
- 键的数量有限（典型约 1024），用完返回 `EAGAIN`；
- TSD 与 `__thread` 的存储位置不同，但都随线程生命周期存在。

---

## 7. 属性、调度与命名

`pthread_attr_t` 在创建前描述线程：

| 属性 | 接口 | 说明 |
| --- | --- | --- |
| 栈大小 | `pthread_attr_setstacksize` | 过小会栈溢出，过大浪费虚拟内存 |
| 栈地址 | `pthread_attr_setstack` | 调用者提供栈内存，需自行管理 guard |
| guard 大小 | `pthread_attr_setguardsize` | 0 表示不要 guard page |
| detached | `pthread_attr_setdetachstate` | 创建即分离 |
| 调度 | `pthread_attr_setinheritsched`、`setschedpolicy`、`setschedparam` | 默认继承创建者 |
| 亲和性 | `pthread_attr_setaffinity_np` | CPU 绑定 |
| 名称 | `pthread_setname_np` | 只影响 `/proc/self/task/*/comm`，便于调试 |

运行期还可以用 `pthread_setschedparam`、`pthread_setaffinity_np`、`pthread_getattr_np` 查询/修改。

---

## 8. 线程与进程、fork 的交互

- 同一进程的线程共享 fd 表、当前目录、地址空间、信号处置；`getpid()` 相同，`gettid()` 不同。
- `fork()` 后子进程只保留调用线程；其他线程的栈、TLS、锁状态都不存在，但**锁可能仍显示为已持有**。
- `pthread_atfork(prepare, parent, child)` 用于在 fork 前后整理锁：
  - prepare 按注册逆序执行；
  - parent/child 按注册顺序执行；
  - 典型做法是在 prepare 加锁、parent/child 解锁。
- 多线程程序 fork 后，子进程应立即 `exec`；在子进程中调用 `malloc`、stdio、可能持锁的库函数都有死锁风险。

---

## 9. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 创建线程返回 `EAGAIN` | 线程数/内存/`RLIMIT_NPROC` 限制 | 减少线程、增大栈/内存限制 |
| 栈溢出 | 栈太小或递归过深 | 增大 `stacksize`，检查大局部变量 |
| joinable 线程未 join | 资源未回收，内存上涨 | join 或创建时设 detached |
| join 自己/重复 join | 生命周期错误 | 记录线程状态，只 join 一次 |
| 取消后死锁 | 取消点持锁，cleanup 未解锁 | 用 cleanup handler 解锁 |
| TLS 数据错乱 | 跨线程共享了 `__thread` 指针 | 每个线程独立初始化 |
| fork 后子进程卡死 | 继承了其他线程持有的锁 | fork 后只调用 async-signal-safe 函数，尽快 exec |

---

## 10. 小结

pthread 的语义由 libc 定义，但底层完全建立在 `clone` 之上：共享/独立的边界由标志位决定，线程身份由 TCB 与 TLS 决定，生命周期由 tid + futex + 用户态栈管理决定。下一篇 [06-futex-sync](06-futex-sync.md) 讨论线程之间如何用原子操作与 futex 实现互斥、条件变量与读写锁。
