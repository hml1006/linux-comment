# 启动、退出与时间：__libc_start_main、atexit 与 vDSO

一个 C 程序从内核跳转到用户态，到 `main()` 被调用，中间还有一段 libc 代码；`main()` 返回后到进程真正结束，也还有一段。理解这两段，才能解释构造函数顺序、`atexit` 逆序、`_exit` 丢日志、`clock_gettime` 为什么不需要系统调用等问题。

---

## 1. 启动链路

```plantuml
@startuml
title 从 _start 到 main
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "内核" as k
participant "_start" as s
participant "__libc_start_main" as l
participant "main" as m
participant "exit" as e

k -> s : 设置栈上的 argc/argv/envp/auxv\n跳到 ELF 入口
s -> l : main, argc, argv,\ninit, fini, rtld_fini, stack_end
l -> l : 保存参数\n初始化 TLS、canary、线程环境\n设置 environ
l -> l : 运行 preinit_array / init_array\n（依赖优先）
l -> m : main(argc, argv, envp)
m --> l : 返回值
l -> e : exit(返回值)
e -> e : atexit 回调（逆序）\nflush stdio\n运行析构
e -> k : _exit（exit_group）
@enduml
```

*图 1-1：`_start` 是汇编入口，负责从内核栈读取参数；`__libc_start_main` 完成 libc 初始化并调用 `main`；`main` 返回后走 `exit`，而不是直接回到内核。*

`_start` 的关键工作：

- 读取内核放在栈顶的 `argc`、`argv`、`envp`、`auxv`；
- 把 `main`、`argc`、`argv`、`init`、`fini`、`rtld_fini`、`stack_end` 传给 `__libc_start_main`；
- 对齐栈、设置寄存器（架构相关）。

`__libc_start_main` 的关键工作：

- 保存 `__libc_stack_end`、`__libc_argv`，设置 `environ`；
- 初始化 TLS 与栈保护 canary；
- 初始化线程/信号相关的内部状态；
- 运行初始化数组；
- 调用 `main`，然后用返回值调用 `exit`。

---

## 2. 初始化与析构顺序

| 阶段 | 内容 | 顺序 |
| --- | --- | --- |
| `preinit_array` | 只对主可执行文件生效 | 在共享库初始化之前 |
| `init_array` | `__attribute__((constructor))`、C++ 全局构造 | 被依赖者先初始化 |
| `fini_array` | 析构函数 | 与 init 相反 |
| `atexit` | `atexit`/`__cxa_atexit` 注册的函数 | 注册顺序的逆序 |

要点：

- 构造函数里不要假设"其他库已经完全初始化"，依赖关系应由 `DT_NEEDED` 表达（见 [04-dynamic-linker](04-dynamic-linker.md)）。
- C++ 全局对象的析构通过 `__cxa_atexit` 注册，能感知 DSO 卸载；`atexit` 注册的函数在 DSO 卸载后可能指向已解除映射的代码。库代码应优先用 `__cxa_atexit`。
- `fork()` 后子进程不会重新运行构造函数；`exec()` 会重新走完整启动流程。

---

## 3. 退出的几种方式

| 接口 | 行为 |
| --- | --- |
| `return` from `main` | 等价于 `exit(status)` |
| `exit(status)` | 运行 `atexit`/`__cxa_atexit`、flush stdio、运行析构，然后 `_exit` |
| `_exit(status)` / `_Exit(status)` | 直接系统调用，不 flush、不运行回调 |
| `quick_exit(status)` | 只运行 `at_quick_exit` 注册的函数，不 flush stdio |
| `on_exit(func, arg)`（GNU） | 类似 atexit，但回调接收退出 status 与注册时的 arg；非 POSIX |
| `abort()` | 触发 `SIGABRT`，通常产生 core；不保证 flush |

`on_exit` 与 `atexit` 共用同一回调链（逆序执行），但签名不同：`void func(int status, void *arg)`。需要知道退出码或携带上下文时用 `on_exit`；跨平台代码应优先 `atexit`/`__cxa_atexit`。

常见后果：

- 崩溃/`abort`/`_exit` 时，全缓冲的 stdio 数据可能丢失（见 [02-stdio](02-stdio.md)）。
- `exit` 中再次调用 `exit` 是未定义行为；`atexit` 回调里再注册 `atexit` 也不可靠。
- 多线程程序调用 `exit` 会终止所有线程；其他线程可能正在持锁，flush 可能卡住。需要确保退出路径不依赖其他线程。

---

## 4. 环境变量

- `environ` 是 `char **` 全局变量，指向环境字符串数组。
- `getenv()` 返回内部指针，后续 `setenv`/`unsetenv` 可能使其失效。
- `setenv()` 复制字符串；`putenv()` 直接使用调用者提供的字符串（生命周期由调用者负责）。
- `clearenv()` 清空环境（GNU 扩展）。
- `AT_SECURE`（setuid/setgid）下，动态链接器会清理危险变量（`LD_PRELOAD` 等），但应用自己仍应谨慎处理环境输入。

---

## 5. fork 与 atfork

`pthread_atfork(prepare, parent, child)` 注册三个回调：

- `prepare`：fork 前调用，按注册**逆序**；
- `parent`：父进程返回前调用，按注册**顺序**；
- `child`：子进程返回前调用，按注册**顺序**。

典型用途：在 `prepare` 中获取库锁，在 `parent`/`child` 中释放，避免子进程继承"被其他线程持有"的锁。

但 atfork 只能处理显式注册的锁；malloc、stdio、NSS 等内部锁也可能处于不一致状态。最稳妥的规则仍是：**多线程程序 fork 后尽快 `exec`**。

---

## 6. vDSO：不必陷入内核的时间调用

内核在进程启动时映射一个 vDSO（virtual dynamic shared object），其中包含 `clock_gettime`、`gettimeofday`、`time`、`getcpu` 等快速实现：

```plantuml
@startuml
title clock_gettime 的 vDSO 快速路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "应用" as app
participant "vDSO 代码" as vdso
participant "vDSO 数据页" as data
participant "内核" as k

app -> vdso : clock_gettime(CLOCK_MONOTONIC, &ts)
vdso -> data : 读取 seq / clock_mode / cycles
alt 快速路径可用
  vdso -> vdso : cycles → 纳秒\n（mult/shift）
  vdso --> app : 返回时间
else 不可用
  vdso -> k : 系统调用 fallback
  k --> vdso : 时间
  vdso --> app : 返回时间
end
@enduml
```

*图 6-1：vDSO 代码读共享数据页，用内核维护的 `mult/shift` 把计数器换算成纳秒；只有数据页不可用或时钟不支持时才退化成系统调用。*

要点：

- vDSO 的地址通过 `AT_SYSINFO_EHDR` 辅助向量获得（`getauxval()`）。
- 数据页包含序列号、时钟模式、最后一次周期计数、换算参数；读取时需要处理"内核正在更新"的序列一致性。
- `CLOCK_REALTIME`、`CLOCK_MONOTONIC`、`CLOCK_BOOTTIME` 通常可走 vDSO；某些时钟（如 `CLOCK_MONOTONIC_RAW`、`CLOCK_TAI`）可能直接系统调用。
- `time()` 通常也走 vDSO；`gettimeofday()` 同理。
- vDSO 的代码由内核提供，不依赖 libc 版本；libc 只负责在启动时找到并调用它。
- 容器/虚拟化下，vDSO 的时钟源选择会影响精度与是否可迁移。

---

## 7. 日历时间与时区

| 接口 | 作用 |
| --- | --- |
| `time()` | 秒级时间戳 |
| `clock_gettime()` | 纳秒级，指定时钟 |
| `gettimeofday()` | 微秒级，历史接口 |
| `gmtime`/`gmtime_r` | UTC 分解 |
| `localtime`/`localtime_r` | 本地时间分解 |
| `mktime()` | 本地 `struct tm` → `time_t` |
| `strftime()`/`strptime()` | 格式化/解析 |
| `tzset()` | 重新读取时区 |

时区来源：

1. `TZ` 环境变量（如 `Asia/Shanghai`、`:/etc/localtime`、POSIX TZ 字符串）；
2. 未设置时读取 `/etc/localtime`（通常是 tzfile 或指向 zoneinfo 的符号链接）；
3. `tzset()` 会缓存结果；修改 `TZ` 后需要重新调用 `tzset()`。

注意：

- `localtime()` 返回静态缓冲区，不可重入；多线程用 `localtime_r()`。
- `mktime()` 处理 DST（夏令时）歧义，结果可能因时区数据库版本不同而变化。
- 32 位 `time_t` 存在 2038 问题；新代码应使用 64 位 `time_t`（`_TIME_BITS=64`，见 [11-syscall-errno-cancel](11-syscall-errno-cancel.md)）。
- 协议/日志中建议使用 UTC（`gmtime_r`），避免时区与 DST 影响。

---

## 8. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 构造函数顺序不对 | 依赖未声明/跨 DSO 循环依赖 | 用 `DT_NEEDED` 表达依赖，避免循环 |
| `exit` 时崩溃 | atexit 回调访问已卸载 DSO 的代码 | 库用 `__cxa_atexit`，避免裸 `atexit` |
| `_exit` 后日志缺失 | 未 flush stdio | 退出前 `fflush`/`fsync`，或用无缓冲日志 |
| `localtime` 结果被覆盖 | 使用静态缓冲区 | 用 `localtime_r` |
| 修改 `TZ` 不生效 | 未重新 `tzset` | 调用 `tzset()` |
| `clock_gettime` 仍很慢 | 时钟不支持 vDSO 或数据页异常 | 检查时钟类型，对比系统调用耗时 |
| 子进程 fork 后死锁 | 继承了其他线程的锁 | atfork 或 fork 后立即 exec |
| 2038 年溢出 | 32 位 `time_t` | 使用 64 位 time ABI |

---

## 9. 小结

启动与退出是 libc 生命周期的两端：`_start` 把内核传递的参数交给 `__libc_start_main`，初始化数组按依赖顺序运行，`main` 返回后由 `exit` 统一收尾。vDSO 则让时间读取绕开系统调用，但仍然是内核维护的数据。下一篇 [11-syscall-errno-cancel](11-syscall-errno-cancel.md) 回到最底层：libc 如何封装系统调用、处理 `errno`、取消点与 ABI 兼容。
