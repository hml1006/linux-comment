# 系统调用封装：errno、取消点与 ABI 兼容

glibc 里大量函数只是"系统调用的薄封装"：`read`、`write`、`open`、`close`、`mmap`……它们的语义由内核决定。但薄封装不等于简单——它们还要统一处理 **返回值与 errno**、**线程取消点**、**EINTR 与自动重启**、**32/64 位 ABI 兼容**、以及某些架构上的**系统调用复用**。这些共性机制是理解"为什么 `read` 会返回 `EINTR`"、"为什么取消没有立即生效"、"为什么旧二进制还能跑"的关键。

---

## 1. 一次系统调用的封装解剖

以 arm64 为例，一次 `read` 大致是：

```text
x8 = __NR_read
x0 = fd, x1 = buf, x2 = count
svc #0
检查 x0：若在 [-4095, -1] 范围内，说明失败
    设置 errno = -x0，返回 -1
否则直接返回 x0
```

抽象成流程：

```plantuml
@startuml
title libc 系统调用封装
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "应用" as app
participant "libc 封装" as w
participant "内核" as k

app -> w : read(fd, buf, n)
w -> w : 参数/ABI 转换\n（可能进入取消点）
w -> k : syscall 指令
k --> w : 返回值或 -errno
alt 返回值在 [-4095, -1]
  w -> w : errno = -返回值
  w --> app : -1
else 成功
  w --> app : 返回值
end
@enduml
```

*图 1-1：内核用"负 errno"表示失败；libc 把它翻译成"返回 -1 + 设置 errno"。*

`errno` 是**线程局部**的：

- `errno` 宏通常展开为 `(*__errno_location())`；
- 每个线程有独立的 errno，不会互相覆盖；
- 成功的调用**不会清零** errno，所以"调用成功后检查 errno"没有意义；
- 信号处理函数应保存/恢复 errno，避免打断主流程后污染它。

---

## 2. 取消点（cancellation points）

线程取消（见 [05-threads](05-threads.md)）不是异步杀死线程，而是依赖"取消点"：

- 取消点是一组可能阻塞的系统调用封装；
- 进入前检查取消标志，若已请求取消则开始退出；
- 若在阻塞期间收到 `SIGCANCEL`，系统调用被中断，封装层检查标志并触发取消。

典型取消点：

| 类别 | 函数 |
| --- | --- |
| 文件 I/O | `read`、`write`、`open`、`close`、`fsync`、`nanosleep` |
| 网络 | `accept`、`connect`、`recv`、`send`、`recvfrom`、`sendto` |
| 进程 | `wait`、`waitpid`、`system`、`popen` |
| 同步 | `sem_wait`、`pthread_cond_wait`、`pthread_cond_timedwait` |
| 其他 | `sleep`、`pause`、`sigsuspend`、`sigwait` |

实现方式（随版本演进）：

- 早期：`LIBC_CANCEL_ASYNC` / `LIBC_CANCEL_RESET` 宏包裹系统调用；
- 新版本：统一的 `__syscall_cancel` 入口，把"是否取消点"作为参数；
- 无论哪种，效果都是：**取消请求会在下一个取消点生效，而不是立刻生效**。

这解释了两个现象：

1. `pthread_cancel` 返回成功，但目标线程还在跑——它可能没有到达取消点。
2. 取消后锁没释放——取消发生在持锁的临界区内，且没有 cleanup handler。

---

## 3. EINTR 与自动重启

当信号打断阻塞的系统调用：

- 内核内部先尝试 `-ERESTARTSYS`；
- 如果 `sigaction` 设置了 `SA_RESTART`，内核在 handler 返回后重启该系统调用；
- 否则内核返回 `-EINTR`，libc 设置 `errno = EINTR`，返回 -1。

要点：

- **libc 不会自动循环重试**；`EINTR` 需要调用者处理。
- `SA_RESTART` 只对部分系统调用有效；`poll`/`select`/`epoll_wait`/`nanosleep` 等有超时语义的调用通常不会自动重启。
- `siginterrupt(sig, 1)` 可以清除 `SA_RESTART`。
- `read`/`write` 在部分数据已传输时可能返回短读/短写，而不是 `EINTR`；必须按返回值处理。

推荐写法：

```c
ssize_t ret;
do {
    ret = read(fd, buf, len);
} while (ret == -1 && errno == EINTR);
```

---

## 4. 32/64 位 ABI 兼容

### 4.1 大文件（LFS）

- 定义 `_FILE_OFFSET_BITS=64` 后，`off_t`、`stat`、`fstatat` 等接口会重定向到 64 位版本；
- 老二进制仍使用 32 位 `off_t`，由内核/glibc 提供兼容符号；
- 新代码默认应使用 64 位偏移，避免 2 GiB/4 GiB 限制。

### 4.2 64 位时间（time64）

- 32 位 `time_t` 在 2038 年溢出；
- `_TIME_BITS=64`（通常要求同时 `_FILE_OFFSET_BITS=64`）让 `time_t`、`struct timespec` 等使用 64 位；
- glibc 通过 `__clock_gettime64`、`__ppoll64`、`__utimensat64` 等符号与内核的 time64 系统调用对接；
- 老二进制继续走 32 位接口，由内核做转换或返回 `EOVERFLOW`。

### 4.3 结构体布局

- `struct stat`、`struct timespec`、`struct sockaddr` 的布局随架构/ABI 变化；
- 不要跨架构直接传递这些结构体；
- 新接口优先用 `statx`、`clock_gettime` 等定义更清晰的形式。

---

## 5. 架构相关的系统调用路径

| 机制 | 说明 |
| --- | --- |
| 通用 `syscall()` | 直接按系统调用号调用，绕过专用封装；仍会设置 errno，但可能不是取消点 |
| `socketcall` | 某些 32 位架构用一个系统调用复用所有 socket 操作 |
| `vsyscall` | x86-64 的遗留固定地址页，提供 `gettimeofday`/`time`/`getcpu`；现代系统多用 vDSO |
| `rseq` | 重启序列（restartable sequences），用于无锁 per-CPU 操作；glibc 在支持的架构上注册 |
| `clone3` | 新克隆接口；glibc 在不可用时回退到 `clone` |
| `futex_waitv` | 一次等待多个 futex；新同步实现可能使用 |

这些路径对应用通常透明，但会影响 strace 结果、seccomp 规则与性能分析。

---

## 6. posix_spawn / system / popen

### 6.1 posix_spawn

`posix_spawn()` 是 `fork + exec` 的可移植替代：

- `posix_spawn_file_actions_t`：在子进程 exec 前执行 `open`/`close`/`dup2` 等有限操作；
- `posix_spawnattr_t`：进程组、信号屏蔽字、默认信号处置、调度参数、`POSIX_SPAWN_RESETIDS` 等；
- 实现通常用 `clone(CLONE_VM | CLONE_VFORK)` + 子进程 exec，父进程阻塞到 exec 完成；
- 通过错误管道把 exec 失败报告给父进程，避免"fork 成功但 exec 失败"的静默问题；
- 相比裸 `fork`，它对多线程程序更安全（不运行 atfork 之外的复杂用户态代码）。

限制：file actions 只能表达有限操作；需要在子进程执行任意代码时仍要用 `fork`。

### 6.2 system

`system(cmd)` 的行为：

- 阻塞/忽略 `SIGCHLD`、`SIGINT`、`SIGQUIT`（POSIX 规定）；
- `fork` 子进程，执行 `/bin/sh -c cmd`；
- 父进程 `waitpid`，返回 shell 的退出状态；
- 期间信号处置被临时修改，多线程下需注意。

### 6.3 popen

`popen(cmd, "r"/"w")`：

- 创建管道，`fork` 子进程执行 shell；
- 父进程通过 `FILE *` 读写；
- `pclose()` 等待子进程并返回状态；
- 写端关闭时可能触发 `SIGPIPE`，网络/管道程序常忽略该信号。

### 6.4 errno 到字符串：strerror / strerror_r / perror

| 接口 | 线程安全 | 说明 |
| --- | --- | --- |
| `strerror(errnum)` | 否（返回静态/线程局部缓冲） | 返回描述串；指针可能被下次调用覆盖 |
| `strerror_r(errnum, buf, len)` | 是 | 写入调用者缓冲区；注意 GNU 与 XSI 两种签名差异 |
| `perror(msg)` | 否（内部用 strerror） | 向 stderr 打印 `msg: 描述` |

要点：

- `strerror_r` 有 **XSI 版本**（返回 int，写入 buf）与 **GNU 版本**（返回 char*，可能返回静态串）；由 `_GNU_SOURCE` 决定。跨平台代码应检查返回值类型或统一用 XSI 语义。
- 未知 errnum 返回 "Unknown error n" 之类，不崩溃。
- 信号 handler 中不要用 `strerror`/`perror`（非异步信号安全）；应预存描述或用 `write` 输出固定串。
- `strerror` 的描述受 locale 影响（`LC_MESSAGES`）。

---

## 7. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 调用成功却检查 errno | errno 只在失败时有效 | 先判断返回值，再看 errno |
| `read` 返回 -1/`EINTR` | 信号打断且未重启 | 循环重试或设 `SA_RESTART` |
| 取消不生效 | 目标线程未到取消点 | 用 `pthread_testcancel` 或选可取消的阻塞点 |
| 取消后死锁 | 取消点持锁且无 cleanup | 注册 cleanup handler 解锁 |
| 旧程序 2038 溢出 | 32 位 `time_t` | 启用 `_TIME_BITS=64` 重新编译 |
| `stat` 结果字段异常 | 32/64 位结构体/ABI 不匹配 | 统一 LFS/time64 宏，优先 `statx` |
| seccomp 拦截 `syscall` | 规则未覆盖新系统调用 | 检查 `strace`/审计日志，更新规则 |
| `posix_spawn` 失败但无输出 | exec 失败通过错误管道报告 | 检查返回值与 `errno`，不要假设 fork 成功即 exec 成功 |

---

## 8. 小结

薄封装的共同职责可以概括为四件事：**翻译返回值、维护 errno、标记取消点、适配 ABI**。它们不改变系统调用的语义，但决定了应用看到的行为。理解这一层后，再回看前面的 [05-threads](05-threads.md)、[06-futex-sync](06-futex-sync.md)、[07-signals](07-signals.md)，就能把"线程取消"、"锁等待被信号打断"、"64 位时间兼容"串成一条完整的链路。

至此，glibc 章节的主干结束：从堆、流、格式化、动态链接，到线程、同步、信号、名字解析、locale、启动退出，最后回到系统调用封装。它们共同构成了内核之上那层"有状态的用户态运行时"。

主干之外还有四篇补充深潜，覆盖同样"逻辑复杂但非系统调用"的领域：[12-string-memory](12-string-memory.md)（字符串/内存与 CPU 分派）、[13-setjmp](13-setjmp.md)（非局部跳转）、[14-libm-fenv](14-libm-fenv.md)（libm 与浮点环境）、[15-regex-glob](15-regex-glob.md)（正则/glob/fnmatch）。
