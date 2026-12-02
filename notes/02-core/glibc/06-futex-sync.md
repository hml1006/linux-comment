# futex 与 pthread 同步原语

pthread 的互斥锁、条件变量、读写锁、信号量、屏障看起来是"内核对象"，实际上大部分时间**根本不进内核**：它们只是用户态内存里的一个整数，先用原子指令尝试；只有发生竞争时才调用 `futex` 系统调用睡眠或唤醒。理解这条快慢路径，才能解释"为什么无竞争加锁几乎免费"、"为什么条件变量会虚假唤醒"、"为什么 robust mutex 能处理线程崩溃"。

---

## 1. futex 的基本模型

futex（fast userspace mutex）由两部分组成：

- **用户态**：一个 32 位对齐整数（futex word），所有状态变更都用原子指令完成。
- **内核态**：以该地址为键的等待队列（哈希桶），只在需要睡眠/唤醒时参与。

```plantuml
@startuml
title futex 快路径与慢路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "线程 A" as a
participant "futex word" as w
participant "内核等待队列" as k
participant "线程 B" as b

a -> w : 原子 CAS / 交换
alt 无竞争
  w --> a : 成功，直接返回
else 有竞争
  a -> k : futex_wait(uaddr, 期望值)
  k -> k : 再次检查 *uaddr == 期望值
  k --> a : 不相等 → EAGAIN\n相等 → 睡眠
  b -> w : 原子修改状态
  b -> k : futex_wake(uaddr, n)
  k --> a : 唤醒，重新检查
end
@enduml
```

*图 1-1：`futex_wait` 的"期望值"参数是关键：进入内核后会再检查一次，避免"检查后、睡眠前"状态被改掉的丢失唤醒。*

常用操作：

| 操作 | 作用 |
| --- | --- |
| `FUTEX_WAIT` | 若 `*uaddr == val` 则睡眠，否则返回 `EAGAIN` |
| `FUTEX_WAKE` | 唤醒最多 n 个等待者 |
| `FUTEX_REQUEUE` | 把等待者移到另一个 futex |
| `FUTEX_CMP_REQUEUE` | 带条件检查的 requeue |
| `FUTEX_WAIT_BITSET` / `WAKE_BITSET` | 按位选择唤醒目标 |
| `FUTEX_LOCK_PI` / `UNLOCK_PI` | 优先级继承互斥 |
| `FUTEX_WAIT_REQUEUE_PI` | 条件变量 + PI 组合 |
| `FUTEX_CLOCK_REALTIME` | 使用实时时钟超时 |

`PRIVATE` 变体用于进程内线程（避免跨进程查找），`SHARED` 变体用于进程间共享内存中的 futex。

---

## 2. mutex：三态与快慢路径

pthread mutex 的 `lock` 字段通常有三种状态：

| 值 | 含义 |
| --- | --- |
| 0 | 未锁定 |
| 1 | 已锁定，无等待者 |
| 2 | 已锁定，可能有等待者 |

加锁：

```text
CAS(0 -> 1) 成功 → 直接返回
否则：
  若当前值为 1，用交换设为 2
  若当前值为 2，说明已有等待者
  futex_wait(&lock, 2) 循环，直到成功 CAS 到 1
```

解锁：

```text
若 lock 从 1 换为 0 → 无等待者，直接返回
若 lock 从 2 换为 0 → 有等待者，futex_wake(1)
```

这就是"无竞争时只有一条原子指令"的原因。

### 2.1 mutex 类型

| 类型 | 行为 |
| --- | --- |
| `PTHREAD_MUTEX_NORMAL` | 不检查重复加锁/错误解锁，最快 |
| `PTHREAD_MUTEX_ERRORCHECK` | 记录 owner，重复加锁返回 `EDEADLK` |
| `PTHREAD_MUTEX_RECURSIVE` | 同一线程可重复加锁，维护递归计数 |
| `PTHREAD_MUTEX_ADAPTIVE_NP` | 短暂自旋后再睡眠，适合临界区极短的场景 |
| `PTHREAD_MUTEX_ROBUST` | 线程崩溃后，其他线程可接管并获知 `EOWNERDEAD` |

### 2.2 优先级继承（PI）

`PTHREAD_PRIO_INHERIT` 使用内核 futex PI：

- 高优先级线程等待锁时，内核临时提升持锁线程的优先级，避免优先级反转；
- 由 `FUTEX_LOCK_PI`/`FUTEX_UNLOCK_PI` 实现，等待链由内核 rtmutex 管理；
- PI 锁比普通 futex 锁贵，只在实时场景使用。

### 2.3 robust mutex

- 线程退出时，内核遍历它的 robust list（由 `set_robust_list` 注册）；
- 对仍持有的 robust mutex 置 `FUTEX_OWNER_DIED` 并唤醒等待者；
- 下一个加锁者得到 `EOWNERDEAD`，检查数据一致性后调用 `pthread_mutex_consistent()`，否则锁进入不可恢复状态；
- 这是"进程内线程崩溃后恢复共享数据"的标准机制。

---

## 3. 条件变量

条件变量解决"等待某个条件成立"的问题，但条件本身由用户维护，condvar 只负责等待/唤醒。

典型用法：

```c
pthread_mutex_lock(&m);
while (!condition)                 /* 必须用 while，防虚假唤醒 */
    pthread_cond_wait(&cv, &m);
/* 消费条件 */
pthread_mutex_unlock(&m);
```

`pthread_cond_wait` 的语义：

1. 释放 mutex；
2. 在 condvar 的内部序列上等待；
3. 被唤醒后重新获取 mutex 再返回。

实现要点：

- condvar 内部维护 64 位等待序列与两个等待组（G1/G2），每组有独立的信号计数与 futex 字；
- `signal` 只向 G1 填入一个信号并唤醒一个等待者；G1 被覆盖完后，下一次 `signal` 才把 G2 提升为 G1；
- 唤醒可能虚假发生，因此必须用 `while` 重新检查条件；
- `pthread_cond_signal` 不要求在持锁时调用；持锁调用保证"修改谓词 → signal"的顺序，避免丢失唤醒；
- `pthread_cond_broadcast` 等价于给所有未发信号的等待者各发一个信号；
- 带超时的 `pthread_cond_timedwait` 使用绝对时间（默认 CLOCK_REALTIME），可用 `pthread_condattr_setclock` 改为单调时钟。

等待序列、G1/G2 分组、超时与取消的完整机制见 [06a-condvar](06a-condvar.md)。

常见错误：

- 用 `if` 而不是 `while`；
- 修改条件后忘记 `signal`；
- `signal` 在锁外调用导致"信号早于等待"（丢失唤醒）；
- 多个条件共用一个 condvar，`broadcast` 造成惊群。

---

## 4. 读写锁

`pthread_rwlock_t` 允许"多读单写"：

- 读锁：递增读者计数；若无写者则成功；
- 写锁：等待读者计数归零，再独占；
- 解锁：唤醒等待的读者或写者。

实现细节：

- 读者计数、写者标志、等待者计数通常打包在一个或几个原子字中；
- 写者优先/读者优先由属性控制（如 `PTHREAD_RWLOCK_PREFER_WRITER_NONRECURSIVE_NP`）；
- 读者优先可能导致写者饥饿；写者优先可能降低读吞吐；
- rwlock 不是"免费"的：高竞争下仍会 futex 睡眠。

---

## 5. 其他同步原语

| 原语 | 实现要点 |
| --- | --- |
| `pthread_spinlock_t` | 纯用户态 CAS 自旋，不进内核；不适合长临界区 |
| `pthread_barrier_t` | 计数 + 代数（generation）+ futex；最后一个到达者唤醒所有人 |
| `sem_t` | 计数信号量；`sem_wait` 先原子减，减不了再 futex 等待；`sem_post` 加一并唤醒 |
| `pthread_once_t` | 三态（未运行/运行中/完成）+ futex；保证初始化函数只执行一次 |
| `pthread_cond_t` | 见 §3；与 mutex 配对使用 |

进程间同步：

- `pthread_mutex_t`/`sem_t` 放在共享内存并设置 `PTHREAD_PROCESS_SHARED` 后，futex 必须使用 `SHARED` 变体；
- 进程崩溃后的恢复依赖 robust mutex 或应用层协议；
- 共享 futex 的地址必须在所有进程中一致（通常通过 `mmap(MAP_SHARED)` 固定映射）。

### 5.1 pthread_once 的三态

`pthread_once_t` 用三个状态保证初始化函数全进程只跑一次：

| 状态 | 含义 |
| --- | --- |
| 0（未运行） | 第一个到达者 CAS 置为"运行中"并执行 init |
| 1（运行中） | 其他线程 futex 等待 |
| 2（完成） | 后续调用直接返回，无锁 |

init 函数若被取消或抛异常，glibc 会把状态回滚以便重试；因此 once 的 init 应是可重入安全的。`fork` 后子进程继承"完成"状态是安全的（init 已跑过），但继承"运行中"则可能死锁——这也是 fork 后尽快 exec 的理由之一。

### 5.2 命名信号量

`sem_t` 的匿名形式放在内存/共享内存；**命名信号量**则有文件系统名字：

| 接口 | 作用 |
| --- | --- |
| `sem_open(name, oflag, mode, value)` | 打开/创建 `/dev/shm/sem.<name>` 背后的信号量 |
| `sem_close(sem)` | 关闭本进程的引用 |
| `sem_unlink(name)` | 删除名字；已有引用仍可用直到全部 close |

命名信号量跨**无亲缘关系**的进程共享，靠名字而非共享内存指针；底层仍是 futex + 共享映射。`sem_unlink` 类似文件 unlink：名字消失但对象存活到引用归零。

### 5.3 futex 的扩展操作

| 操作/接口 | 作用 |
| --- | --- |
| `FUTEX_WAKE_OP` | 唤醒的同时对另一个 futex 字做原子运算并条件唤醒，减少往返 |
| `futex_waitv` | 一次等待多个 futex（向量），用于多锁/多条件 |
| `futex_wake` / `futex_requeue`（futex2 系统调用） | 新一代独立系统调用，支持不同字宽与 NUMA 感知 |

glibc 在支持的架构/内核上逐步采用这些新接口；对应用透明，但会影响 strace 看到的系统调用名与 seccomp 规则。

---

## 6. fork 与同步原语

`fork()` 只复制调用线程，其他线程消失，但它们持有的锁状态会被复制：

- 如果某个 mutex 在 fork 时被其他线程持有，子进程看到的是"已锁定但无人解锁"；
- 子进程对该 mutex 加锁会永久阻塞（普通 mutex），或得到 `EOWNERDEAD`（robust mutex）；
- `pthread_atfork` 的 prepare/parent/child 回调用于在 fork 前后加锁/解锁，保证状态一致；
- 更安全的做法是 fork 后立即 `exec`，避免在子进程使用复杂的库状态。

---

## 7. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `pthread_cond_wait` 提前返回 | 虚假唤醒/信号丢失 | 用 `while` 检查条件 |
| 等待者永远不醒 | signal 发生在 wait 之前，或未持锁修改条件 | 持锁修改条件并 signal，或使用序列号 |
| 高优先级线程被低优先级阻塞 | 优先级反转 | 使用 PI mutex |
| 线程崩溃后其他线程死锁 | 普通 mutex 未释放 | 使用 robust mutex 并处理 `EOWNERDEAD` |
| 自旋锁占用 CPU 过高 | 临界区过长/竞争激烈 | 改用 mutex 或缩短临界区 |
| fork 后子进程卡死 | 继承了被其他线程持有的锁 | atfork 处理或 fork 后立即 exec |
| `sem_wait` 返回 `EINTR` | 被信号中断 | 检查返回值并重试 |

---

## 8. 小结

pthread 同步原语的共同模式是：**用户态原子操作处理无竞争路径，futex 处理竞争路径**。mutex 用三态字，condvar 用序列/代数，rwlock 用计数位，barrier 用代数，sem 用计数；robust 与 PI 则把内核拉进来处理崩溃与优先级。理解了这一层，再看 [05-threads](05-threads.md) 的取消与 [07-signals](07-signals.md) 的信号中断，就能解释很多"锁没释放/等待没醒"的现场。
