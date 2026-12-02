# 信号封装：sigaction、信号帧与 EINTR

信号是内核向用户态投递的异步事件。libc 在它之上提供了 `signal`、`sigaction`、`sigprocmask`、`sigwait` 等接口，并负责在用户栈上构造/恢复上下文。很多"系统调用被信号打断"、"信号处理函数里不能 `printf`"、"多线程里 `sigwait` 收不到信号"的问题，都来自这一层的语义。

---

## 1. 基本模型

每个信号在进程/线程上有三种状态：

| 状态 | 含义 |
| --- | --- |
| 产生（generated） | 内核或硬件触发了信号 |
| 阻塞（blocked） | 信号进入 pending，但暂不投递；每个线程有独立屏蔽字 |
| 投递（delivered） | 选择目标线程，执行 handler 或默认动作 |

关键区别：

- **信号处置**（handler、忽略、默认）是进程级共享的。
- **信号屏蔽字**是每线程独立的。
- 进程级信号（如 `kill(getpid(), sig)`）会投递给"任意一个未阻塞该信号的线程"；线程级信号（`tgkill`、`pthread_kill`）指定目标线程。

---

## 2. libc 接口分层

| 接口 | 作用 |
| --- | --- |
| `signal(sig, handler)` | 历史接口；glibc 采用 BSD 语义（`SA_RESTART`，不自动重置） |
| `sigaction(sig, act, oldact)` | 完整接口：handler、屏蔽字、标志、`siginfo` |
| `sigprocmask` / `pthread_sigmask` | 修改调用线程的屏蔽字 |
| `sigpending` | 查询当前 pending 的信号 |
| `sigsuspend` | 原子地替换屏蔽字并挂起，直到信号到达 |
| `sigwait` / `sigtimedwait` / `sigwaitinfo` | 同步等待信号，不执行 handler |
| `sigqueue` | 发送带 `sigval` 的实时信号 |
| `raise` / `kill` / `tgkill` / `pthread_kill` | 发送信号 |
| `sigaltstack` | 指定信号处理栈 |
| `siginterrupt` | 控制被中断的系统调用是否重启（等价于改 `SA_RESTART`） |

`signal()` 与 `sigaction()` 的语义差异曾经是移植性问题的来源；新代码应统一用 `sigaction()`。

---

## 3. 投递路径与信号帧

```plantuml
@startuml
title 信号从内核到用户态的往返
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "内核" as k
participant "用户栈" as s
participant "libc handler" as h
participant "restorer" as r

k -> k : 选择目标线程\n检查屏蔽字与处置
k -> s : 构造信号帧\n（saved regs、siginfo、ucontext、mask）
k -> h : 返回到用户态执行 handler
h -> h : 用户代码
h -> r : handler return
r -> k : rt_sigreturn
k -> k : 恢复寄存器、屏蔽字、栈
@enduml
```

*图 3-1：handler 不是被普通 `call` 调用的，而是内核在用户栈上伪造了一帧；handler 返回后跳到 restorer，再由 restorer 执行 `rt_sigreturn` 恢复现场。*

要点：

- 信号帧包含被中断的寄存器、`siginfo_t`、`ucontext_t`、被阻塞的信号掩码。
- restorer 的提供方式与架构相关：有的架构由 libc 提供 trampoline，有的依赖内核/vDSO 的 sigreturn 入口。
- `sa_mask` 在 handler 执行期间自动阻塞（在原有屏蔽字之上）；`SA_NODEFER` 可以取消对当前信号的自动阻塞。
- `SA_RESETHAND` 让 handler 执行前重置为默认动作（一次性）。
- `SA_SIGINFO` 决定 handler 是 `void (*)(int)` 还是 `void (*)(int, siginfo_t *, void *)`。

---

## 4. 信号栈与 SIGSEGV

默认情况下 handler 运行在当前线程栈上。如果栈已经溢出，handler 本身也会失败：

- `sigaltstack()` 设置一块备用栈；
- `sigaction` 加 `SA_ONSTACK`，handler 在备用栈上运行；
- 备用栈大小至少 `MINSIGSTKSZ`（实际应更大）；
- 这是捕获栈溢出导致的 `SIGSEGV` 的标准做法。

`SIGSEGV` handler 的注意事项：

- 从 handler 正常 `return` 会回到出错指令，再次触发信号，形成死循环；
- 通常用 `siglongjmp()` 跳出，但这只适用于可恢复的错误；
- 对野指针/栈破坏，最安全的做法是记录信息后终止进程。

---

## 5. EINTR、SA_RESTART 与自动重启

当信号打断一个阻塞的系统调用时：

- 若 handler 设置了 `SA_RESTART`，内核会在 handler 返回后**自动重启**该调用（并非所有调用都支持重启）；
- 否则系统调用返回 `-EINTR`，libc 封装返回 -1 并设置 `errno = EINTR`；
- libc 通常**不会**在封装层自动重试，调用者需要自己判断。

典型需要处理 `EINTR` 的调用：

```c
ssize_t n;
do {
    n = read(fd, buf, sizeof(buf));
} while (n == -1 && errno == EINTR);
```

注意：

- `SA_RESTART` 不是万能的：`poll`、`select`、`epoll_wait`、`nanosleep` 等有各自的超时语义；
- 带超时的调用被中断后，剩余时间可能已经消耗；
- 用 `siginterrupt(sig, 1)` 可以清除 `SA_RESTART`；
- 某些函数（如 `sem_wait`）会返回 `EINTR`，需要显式处理。

---

## 6. 异步信号安全

handler 可能在任何指令处打断主流程，因此只能调用**异步信号安全（async-signal-safe）**函数。POSIX 给出了清单，典型安全函数包括：

- `write`、`read`（对已打开 fd）、`close`、`_exit`、`abort`；
- `sigaction`、`sigprocmask`、`sigreturn`；
- `kill`、`raise`；
- 一部分字符串/内存函数（实现相关）。

**不安全**的典型：

- `printf`/`fprintf`（stdio 锁与缓冲区可能处于中间状态）；
- `malloc`/`free`（分配器锁可能被中断线程持有）；
- `pthread_mutex_lock`（可能死锁）；
- `strerror`、`getpwnam`、`localtime` 等有内部静态状态的函数；
- `exit`（会 flush stdio、运行 atexit，可能死锁）。

实践建议：

- handler 只做最少的事：置 `volatile sig_atomic_t` 标志、写管道/eventfd、调用 `_exit`；
- 主循环检查标志后再做复杂处理；
- 需要保存/恢复 `errno`，避免 handler 覆盖主流程的 `errno`；
- 用 `sig_atomic_t` 保证读写原子性。

---

## 7. 多线程下的信号

| 场景 | 行为 |
| --- | --- |
| `sigaction` | 进程级，影响所有线程 |
| `sigprocmask` | 只改调用线程（多线程中应使用 `pthread_sigmask`） |
| 进程级信号 | 投递给任意未阻塞该信号的线程 |
| `pthread_kill(tid, sig)` | 投递给指定线程 |
| `raise(sig)` | 投递给调用线程（底层 `tgkill`） |
| `sigwait` | 从调用线程的 pending 集合同步取信号，不执行 handler |

**`sigwait` 收不到信号的常见原因**：

- 信号没有在所有线程中阻塞；进程级信号被其他线程的 handler 消费；
- 信号处置不是"忽略"或"默认"，而是安装了 handler——`sigwait` 要求信号被阻塞，且不应有会消费它的 handler；
- 使用了 `sigprocmask` 而不是 `pthread_sigmask`，只阻塞了主线程。

典型模式：所有线程启动时都 `pthread_sigmask(SIG_BLOCK, ...)`，再由专门的信号线程 `sigwait()`。

### 7.1 内部信号

glibc/NPTL 使用保留的实时信号做内部同步：

- **`SIGCANCEL`**：线程取消时唤醒目标线程（见 [05-threads](05-threads.md) §5）；
- **`SIGSETXID`**：多线程 `setuid`/`setgid` 时，通知所有线程更新凭证。

应用不应占用这两个信号（通常位于 `SIGRTMIN` 附近）；使用 `SIGRTMIN+n` 前应确认库的保留范围。

---

## 8. 特殊信号与常见用法

| 信号 | 典型用途 | 注意 |
| --- | --- | --- |
| `SIGCHLD` | 子进程退出通知 | 可 `SA_NOCLDWAIT` 自动回收；需 `waitpid` 防僵尸 |
| `SIGPIPE` | 写已关闭管道/socket | 默认终止进程；网络程序常忽略并检查 `EPIPE` |
| `SIGALRM` | `alarm`/`setitimer` 超时 | 与 `sleep`、`nanosleep` 交互复杂 |
| `SIGSEGV`/`SIGBUS` | 非法内存访问 | 需 `sigaltstack`，通常只记录后终止 |
| `SIGABRT` | `abort()` | 先解阻、再 `raise`；handler 返回会再次触发 |
| `SIGSYS` | seccomp 拦截 | 可用于审计非法系统调用 |
| 实时信号 | 带值通知、排队 | `sigqueue` + `SA_SIGINFO`；数量有上限 |

`abort()` 的行为值得单独说明：它解除 `SIGABRT` 的阻塞、触发信号；如果 handler 返回，`abort` 会恢复默认处置并再次触发，确保进程最终终止（通常产生 core）。

---

## 9. 安全视角

- **SROP（sigreturn-oriented programming）**：攻击者伪造信号帧并触发 `rt_sigreturn`，可控制全部寄存器。缓解手段包括 seccomp 过滤 `rt_sigreturn`、控制信号入口。
- **handler 中的竞态**：handler 与主流程共享数据时，必须用 `sig_atomic_t` 或阻塞信号保护临界区。
- **信号帧在用户栈上**：栈溢出可能覆盖信号帧；`SA_ONSTACK` 是防御手段之一。
- **`SA_RESTART` 掩盖超时**：长期阻塞的调用可能因自动重启而不返回，需结合超时机制。

---

## 10. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 系统调用返回 `EINTR` | 未设置 `SA_RESTART` 或该调用不可重启 | 循环重试或改用可重启接口 |
| handler 里 `printf` 卡死 | stdio 锁不可重入/非异步安全 | 只写 `write` 或置标志 |
| `sigwait` 永远不返回 | 信号未在所有线程阻塞，或被 handler 消费 | 统一 `pthread_sigmask`，移除 handler |
| 多线程 `setuid` 后部分线程凭证未变 | 未理解 `SIGSETXID` 同步 | 使用 libc 接口，勿自行发信号 |
| 栈溢出时 handler 也崩 | handler 使用已溢出的栈 | `sigaltstack` + `SA_ONSTACK` |
| 捕获 `SIGSEGV` 后死循环 | handler 返回回到出错指令 | 记录后终止，或 `siglongjmp` |
| 信号丢失 | 信号不排队（非实时信号） | 用实时信号或 eventfd/管道 |

---

## 11. 小结

信号是"内核在用户栈上伪造一次函数调用"的机制：libc 负责注册处置、构造/恢复上下文，内核负责选择线程与投递。`SA_RESTART`、`EINTR`、异步信号安全、多线程屏蔽字，都是这套机制的直接后果。下一篇 [08-nss-resolver](08-nss-resolver.md) 转向另一个"libc 代内核完成"的领域：名字解析。
