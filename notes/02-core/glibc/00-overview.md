# glibc 原理分析：总览

前面的系统调用章节从内核视角看"一次 `read()` 到底做了什么"；本章反过来，从用户态运行时视角看 glibc 如何在系统调用之上构造抽象：缓冲、堆管理、动态链接、线程、名字解析、locale。两者是同一件事的两端——glibc 既大量依赖内核，也承担了大量内核刻意不做的工作。

本文不绑定某个 glibc 版本，也不引用具体行号。涉及版本差异时会单独标注（例如 tcache、safe-linking、libpthread 合并），其余内容描述主流 glibc 2.x 的通用设计。**与系统调用严格一一对应的函数不单独成文**，只在 §3 的清单里出现；真正复杂的机制按主题拆成后续各篇。

---

## 1. glibc 的组成与边界

"glibc" 不只是一个 `libc.so.6`：

| 组件 | 典型产物 | 职责 |
| --- | --- | --- |
| C 库核心 | `libc.so.6` | 字符串/内存、stdio、进程、信号、locale、NSS 调度、系统调用封装 |
| 数学库 | `libm.so.6` | 浮点数学函数，部分依赖 libc |
| 动态链接器 | `ld.so` / `ld-linux-*.so.*` | ELF 加载、重定位、符号解析、TLS、`dlopen` |
| NSS 模块 | `libnss_files.so.2`、`libnss_dns.so.2` 等 | passwd/group/hosts 等数据库的具体后端 |
| gconv 模块 | `gconv/` 目录 | `iconv` 的字符集转换后端 |
| locale 数据 | `locale-archive` 或分目录文件 | 字符分类、排序、日期/数字格式 |

历史上 `libpthread`、`libdl`、`librt` 是独立库，新版本已并入 `libc.so.6`；但 API 与符号版本仍保持兼容。阅读时不必把"库文件"与"功能边界"画等号。

```plantuml
@startuml
title glibc 在用户态与内核之间的位置
top to bottom direction
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
skinparam rectangle {
  RoundCorner 12
  BackgroundColor #F8F9FA
  BorderColor #666666
}

rectangle "应用程序 / 其他运行时\n（C++、Go、Python…）" as app #FFF3E0
rectangle "glibc API\nstdio / malloc / pthread / NSS / locale / dl*" as api #E3F2FD
rectangle "薄封装层\n参数转换 + errno + 取消点" as wrap #E8F5E9
rectangle "ld.so\nELF 加载、重定位、符号解析、TLS" as ld #FFF8E1
rectangle "内核\nsyscall / 信号 / 调度 / 内存管理 / VFS / 网络" as kernel #FCE4EC
rectangle "vDSO\nclock_gettime / gettimeofday / time / getcpu" as vdso #F3E5F5

app --> api
api --> wrap : 普通 libc 函数
api --> ld : 动态链接相关
wrap --> kernel : syscall 指令
api --> vdso : 无陷获快速路径
ld --> kernel : mmap / openat / read / mprotect
vdso --> kernel : 数据页由内核维护
@enduml
```

*图 0-1：应用只看见 glibc API；glibc 内部一部分是轻量封装，一部分是有状态的运行时（堆、流、线程、locale），还有一部分是独立的动态链接器。vDSO 是内核映射到用户态的只读代码页，让时间类调用不必陷入内核。*

### 1.1 三类"进入内核"的方式

1. **普通系统调用**：`svc`/`syscall` 指令，经封装层设置 `errno`。
2. **vDSO**：内核在进程启动时映射一小段代码，`clock_gettime()` 等直接读共享数据页，只有在快速路径失败时才退化成系统调用。
3. **信号返回**：信号处理函数返回时通过 restorer 触发 `rt_sigreturn`，由内核恢复被中断的上下文与信号屏蔽字。它不属于普通函数调用路径，但属于 libc 与内核的契约。

---

## 2. 什么函数"不需要单独文档"

判据不是"函数短不短"，而是：**去掉参数检查、ABI 转换、`errno` 和取消点之后，函数语义是否完全由内核系统调用决定**。满足这条的函数，其原理应在系统调用章节里讲，本章只在清单中列出。

典型薄封装：

| 类别 | 代表函数 | 说明 | 内核侧 |
| --- | --- | --- | --- |
| 文件描述符 | `open`、`openat`、`close`、`dup`、`dup2`、`fcntl` | 参数转换后直接陷入内核 | [3.1 文件描述符操作](../syscall/arm64-syscall-table.md) |
| 文件 I/O | `read`、`write`、`pread`、`pwrite`、`readv`、`writev`、`lseek` | 无用户态缓冲 | [3.2 文件 I/O](../syscall/arm64-syscall-table.md) |
| 文件元数据 | `stat`、`fstat`、`access`、`chmod`、`chown`、`truncate`、`unlink`、`rename` | 结构体布局与 64 位 ABI 转换是主要工作 | [3.3 文件元数据](../syscall/arm64-syscall-table.md) |
| 目录 | `mkdir`、`rmdir`、`chdir`、`getcwd`、`link`、`symlink`、`readlink` | 路径解析由内核完成 | [3.3](../syscall/arm64-syscall-table.md)、[3.6](../syscall/arm64-syscall-table.md) |
| 内存映射 | `mmap`、`munmap`、`mprotect`、`madvise`、`mlock`、`msync` | 只管参数与标志位 | [3.7 内存管理](../syscall/arm64-syscall-table.md) |
| 进程/凭证 | `getpid`、`getppid`、`getuid`、`geteuid`、`setuid`、`setgid`、`umask` | 结果来自内核 | [3.8](../syscall/arm64-syscall-table.md)、[3.10](../syscall/arm64-syscall-table.md) |
| 调度 | `sched_yield`、`sched_setaffinity`、`sched_setscheduler` | 位图转换后直接调用 | [3.9 进程调度](../syscall/arm64-syscall-table.md) |
| 信号发送 | `kill`、`raise`、`tgkill`、`pthread_kill` | 语义简单，复杂的是信号处理机制本身 | [3.11 信号处理](../syscall/arm64-syscall-table.md) |
| 时间 | `nanosleep`、`clock_nanosleep`、`settimeofday`、`adjtimex` | 结构体转换；读完时间可能走 vDSO | [3.12 定时器与时间](../syscall/arm64-syscall-table.md) |
| 文件事件 | `inotify_*`、`fanotify_*` | 参数打包 | [3.13](../syscall/arm64-syscall-table.md) |
| epoll | `epoll_create1`、`epoll_ctl`、`epoll_wait` | 事件数组转换 | [3.14 epoll](../syscall/arm64-syscall-table.md) |
| socket | `socket`、`bind`、`listen`、`accept`、`connect`、`send`、`recv`、`setsockopt` | 名字解析除外 | [3.17 网络与 Socket](../syscall/arm64-syscall-table.md) |
| IPC | `pipe`、`shmget`、`shmat`、`semop`、`msgget` | 传统 IPC 由内核实现 | [3.18 IPC](../syscall/arm64-syscall-table.md) |
| 杂项 | `uname`、`getrlimit`、`prlimit`、`getrusage`、`sysinfo` | 结构体填充 | [3.30 其他](../syscall/arm64-syscall-table.md) |

**但"薄"不等于"可以忽略"**：这些函数仍然可能叠加 `errno` 语义、取消点、64 位时间/偏移 ABI、`EINTR` 与自动重启。这些共性机制统一放在 [11-syscall-errno-cancel](11-syscall-errno-cancel.md)。

---

## 3. 需要单独文档的复杂机制

| 主题 | 核心问题 | 文档 |
| --- | --- | --- |
| 堆管理 | 用户态如何用 `brk`/`mmap` 批量化拿内存，并管理 chunk 与多线程 arena | [01-malloc](01-malloc.md) |
| 流与缓冲 | `FILE` 如何在 fd 之上做读/写缓冲、行缓冲与定位 | [02-stdio](02-stdio.md) |
| 格式化 I/O | `printf`/`scanf` 如何解析格式串、读取可变参数、做浮点转换 | [03-printf-scanf](03-printf-scanf.md) |
| 动态链接 | ELF 如何被加载、重定位、延迟绑定、TLS 如何初始化 | [04-dynamic-linker](04-dynamic-linker.md) |
| 线程 | `pthread_create` 如何映射到 `clone`，栈/TLS/取消如何实现 | [05-threads](05-threads.md) |
| 同步原语 | mutex/rwlock/barrier 如何用原子操作 + futex 实现快慢路径 | [06-futex-sync](06-futex-sync.md) |
| 条件变量 | 等待序列、G1/G2 分组信号、超时、取消与销毁 | [06a-condvar](06a-condvar.md) |
| 信号 | 信号帧、`sigreturn`、`SA_RESTART`、多线程投递 | [07-signals](07-signals.md) |
| 名字解析 | NSS 模块、`nsswitch.conf`、DNS 解析与 `getaddrinfo` | [08-nss-resolver](08-nss-resolver.md) |
| 字符集 | locale 分类、多字节/宽字符、`iconv` gconv 框架 | [09-locale-iconv](09-locale-iconv.md) |
| 启动与退出 | `__libc_start_main`、构造/析构、`atexit`、vDSO 时间 | [10-startup-exit-time](10-startup-exit-time.md) |
| 系统调用封装 | `errno`、取消点、`EINTR`、64 位 ABI 兼容、`posix_spawn` | [11-syscall-errno-cancel](11-syscall-errno-cancel.md) |
| 字符串/内存 | 向量化实现、重叠语义、页边界安全、IFUNC/CPU 分派 | [12-string-memory](12-string-memory.md) |
| 非局部跳转 | setjmp/longjmp、信号掩码、与取消/C++ 展开交互 | [13-setjmp](13-setjmp.md) |
| libm/浮点环境 | errno 与 fenv 双通道、舍入模式、精度、fast-math 陷阱 | [14-libm-fenv](14-libm-fenv.md) |
| 模式匹配 | fnmatch/glob/regex、BRE/ERE、leftmost-longest、locale | [15-regex-glob](15-regex-glob.md) |

---

## 4. 版本差异提示

不绑定版本不等于忽略演进。以下几处差异会显著影响行为，阅读后续文档时需要留意：

- **tcache**：按线程缓存小 chunk，显著减少锁竞争，但也改变了"free 后内存是否立刻可合并"的直觉。
- **safe-linking**：对空闲链表指针做地址混淆，缓解堆漏洞利用；调试器里看到的 `next` 不再是原始指针。
- **libpthread / libdl / librt 合并**：新版本并入 libc，但 `-lpthread` 等链接参数与符号版本仍兼容。
- **malloc hooks 移除**：旧的 `__malloc_hook` 机制已删除，替代方案是 `LD_PRELOAD` 或分配器自身的观测接口。
- **locale archive**：locale 数据可以打包成单一 archive，也可以按目录散放；`LOCPATH` 会改变查找路径。
- **NSS 后端**：`nscd` 逐步退出，systemd-resolved、sssd 等成为常见后端，但 `nsswitch.conf` 的调度模型不变。

---

## 5. 阅读路线

- **关注性能**：先读 [01-malloc](01-malloc.md)、[02-stdio](02-stdio.md)、[06-futex-sync](06-futex-sync.md)，再看 [10-startup-exit-time](10-startup-exit-time.md) 里的 vDSO。
- **关注启动与链接**：先读 [04-dynamic-linker](04-dynamic-linker.md)，再读 [10-startup-exit-time](10-startup-exit-time.md)。
- **关注多线程**：按 [05-threads](05-threads.md) → [06-futex-sync](06-futex-sync.md) → [06a-condvar](06a-condvar.md) → [07-signals](07-signals.md) 的顺序。
- **关注网络/服务**：先读 [08-nss-resolver](08-nss-resolver.md)，再回到内核的 [3.17 网络与 Socket](../syscall/arm64-syscall-table.md)。
- **关注国际化**：读 [09-locale-iconv](09-locale-iconv.md)，它与 `printf` 的数字/日期格式相互引用。
- **关注底层数据搬运/控制流/数值/匹配**：读补充四篇 [12-string-memory](12-string-memory.md)、[13-setjmp](13-setjmp.md)、[14-libm-fenv](14-libm-fenv.md)、[15-regex-glob](15-regex-glob.md)。

本章与内核章节的分工：**内核章节回答"系统调用做了什么"，本章回答"glibc 在调用前后做了什么、为什么需要这些状态"**。两者对照阅读，才能解释诸如"为什么 `printf` 之后 `write` 的顺序不对"、"为什么 `free` 了 RSS 不降"、"为什么 `pthread_cancel` 没有立即生效"这类实际问题。
