# pthread 条件变量：等待序列、分组信号与唤醒

条件变量（condition variable）是最容易被"简化理解"的同步原语：很多人把它当成"可以唤醒等待者的信号量"，结果写出丢失唤醒、惊群或死锁的代码。实际上它没有计数、没有所有权，`signal` 在没有等待者时会直接丢失；glibc 的实现也不是"一个 futex 字"，而是一套 **64 位等待序列 + 两组等待者 + 每组独立 futex 字** 的机制。本文讲通用原理，不绑定版本。

---

## 1. 语义：条件变量不是信号量

条件变量只做三件事：

- `wait`：原子地释放互斥锁并睡眠，被唤醒后重新获取锁再返回；
- `signal`：唤醒至多一个等待者；
- `broadcast`：唤醒所有等待者。

它**不保存状态**：如果调用 `signal` 时没有等待者，这次信号就丢失了。因此条件变量必须与"谓词（predicate）"和互斥锁配合使用：

```c
pthread_mutex_lock(&m);
while (!condition)                 /* 必须用 while */
    pthread_cond_wait(&cv, &m);
/* 此时持有锁，condition 为真 */
pthread_mutex_unlock(&m);
```

对应地，修改条件的线程：

```c
pthread_mutex_lock(&m);
condition = true;
pthread_cond_signal(&cv);
pthread_mutex_unlock(&m);
```

关键点：

- **谓词由用户维护**，condvar 不知道"条件"是什么；
- 等待必须放在 `while` 循环里，因为允许**虚假唤醒**（spurious wakeup）；
- 修改谓词与 `signal` 通常应在同一把锁内，建立"修改 → 通知"的顺序，避免丢失唤醒；
- `signal` 不要求在持锁时调用，但持锁调用更容易保证正确性。

---

## 2. 为什么不能只用一个 futex 字

最朴素的想法是：condvar 里放一个 32 位计数，`wait` 对它做 `futex_wait`，`signal` 做 `futex_wake`。这行不通：

1. **futex 唤醒不保证 FIFO**：`futex_wake` 唤醒哪个等待者由内核决定，无法保证"先等待的人先被唤醒"。
2. **32 位会 ABA**：等待者需要"确定自己的位置"和"开始阻塞"原子完成；如果只用 32 位计数，回绕后可能误判。
3. **signal 必须只唤醒"有资格"的等待者**：在 `signal` 之后才进入 `wait` 的线程不应消费这次信号，否则会破坏"信号只给已等待者"的语义。
4. **broadcast 与 signal 要能区分组**：否则一次 broadcast 可能唤醒之后才到达的线程，造成不必要的惊群。

glibc 的解法是：用 **64 位等待序列**给每个等待者编号，用 **两个等待者组（G1/G2）** 把"当前可被唤醒"和"新到达"分开，每组有自己的 futex 字。

---

## 3. 数据结构

```plantuml
@startuml
title pthread_cond_t 的核心字段（glibc 典型布局）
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

class "pthread_cond_t" as cv #FFF3E0 {
  __wseq（64 位等待序列；LSB 选当前 G2 槽位）
  __g1_start（G1 的起始位置）
  __g1_orig_size（G1 初始大小；低 2 位是内部锁）
  __g_size[2]（两组各自未发信号的等待者数）
  __g_signals[2]（两组各自可消费的信号数；futex 字）
  __wrefs（等待者引用计数 + 时钟/进程共享/销毁标志）
}
@enduml
```

*图 3-1：两个组各有自己的 `__g_signals` futex 字与 `__g_size`；`__wseq` 与 `__g1_start` 共同决定"谁有资格消费信号"。*

字段含义：

| 字段 | 作用 |
| --- | --- |
| `__wseq` | 等待序列。每个等待者 `fetch_add(2)` 取得一个序号，低位选择 G2 槽位 |
| `__g1_start` | 当前 G1 的起始序号；等待者用它判断自己的组是否已经关闭 |
| `__g1_orig_size` | G1 的初始等待者数；低 2 位复用为 condvar 内部锁 |
| `__g_size[2]` | 每组"尚未被 signal 的等待者数"；signal 时递减 |
| `__g_signals[2]` | 每组"可被消费的信号数"；等待者用它做 futex 字 |
| `__wrefs` | 等待者引用计数；低位编码时钟类型、进程共享、销毁唤醒请求 |

注意：这些字段是 glibc 的实现细节，不是 POSIX 接口的一部分；应用不应直接访问。

---

## 4. wait 的路径

```plantuml
@startuml
title pthread_cond_wait 的等待路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "等待线程" as t
participant "condvar" as cv
participant "mutex" as m
participant "内核 futex" as k

t -> m : 持锁检查谓词
t -> cv : pthread_cond_wait(cv, m)
cv -> cv : __wseq += 2\n登记等待者（__wrefs++）\n确定组 g 与序号 seq
cv -> m : 释放 mutex
loop 直到取到信号或组关闭
  cv -> cv : 读 __g_signals[g] 与 __g1_start
  alt 组已关闭（seq ＜ g1_start）
    cv -> cv : 视为已获得信号
  else 有可用信号
    cv -> cv : CAS 递减 __g_signals[g]
  else 没有信号
    cv -> k : futex_wait(__g_signals[g], 期望值)
    k --> cv : 被 signal/broadcast 唤醒，或超时
  end
end
cv -> cv : 注销等待者（__wrefs--）
cv -> m : 重新获取 mutex
cv --> t : 返回（仍持锁）
@enduml
```

*图 4-1：登记等待者发生在释放 mutex **之前**，这是"检查谓词 → 睡眠"不丢唤醒的关键；唤醒后先重新拿锁，再返回给调用者。*

几个细节：

- `wait` 内部使用"不改变 mutex 用户计数"的解锁/加锁变体，以便检测"condvar 仍与某个 mutex 关联"的情况。
- 取信号前会先自旋尝试 CAS；只有确实没有信号时才进入 futex。
- 超时或被取消时，等待者需要"注销"自己的等待；如果它已经消费了一个信号，还要补发一个信号，避免其他等待者永久睡眠。
- 被取消时，mutex 会在运行用户 cleanup handler 之前重新获取（POSIX 要求）。
- `pthread_cond_wait` 是取消点（见 [05-threads](05-threads.md) §5）。

---

## 5. signal 与 broadcast

```plantuml
@startuml
title pthread_cond_signal / broadcast 的唤醒路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "通知线程" as s
participant "condvar" as cv
participant "内核 futex" as k
participant "等待线程" as w

s -> cv : pthread_cond_signal()
cv -> cv : 采样 __wseq\n判断是否有等待者
alt G1 中还有未发信号的等待者
  cv -> cv : __g_signals[g1]++\n__g_size[g1]--
  cv -> k : futex_wake(__g_signals[g1], 1)
  k --> w : 唤醒一个等待者
else G1 已全部有信号
  cv -> cv : 下一次 signal 时\n把 G2 提升为新的 G1
end
w -> w : 醒来后重新检查谓词\n（可能再次 wait）
@enduml
```

*图 5-1：`signal` 只向当前 G1 填入一个信号；当 G1 的等待者全部被覆盖后，下一次信号会把 G2 提升为 G1。*

### 5.1 分组（G1/G2）的意义

- **G1**：当前"有资格消费信号"的等待者集合；
- **G2**：在 G1 尚未被处理完时新到达的等待者；
- `signal` 总是先填满 G1；G1 全部被 signal 后，下一次 `signal` 才把 G2 提升为 G1；
- 这样，`signal` 之后才进入 `wait` 的线程不会"偷走"这次信号；
- `broadcast` 等价于"给所有未发信号的等待者各发一个信号"，并关闭当前组，让新等待者进入新组。

这种设计不需要 `wait morphing`，也避免了"一个 futex 无法保证 FIFO"的问题。

### 5.2 signal 与 broadcast 的选择

| 场景 | 选择 |
| --- | --- |
| 每次状态变化只允许一个等待者前进（生产者/消费者队列） | `signal` |
| 状态变化影响所有等待者（关闭标志、配置更新、屏障） | `broadcast` |
| 多个谓词共用一个 condvar | 通常应拆分 condvar，或一律 `broadcast` 并在循环中重新检查 |

`signal` 可能唤醒"错误的"等待者（如果多个条件共用 condvar），所以共用时通常需要 `broadcast`。

---

## 6. 超时、时钟与取消

| 接口 | 说明 |
| --- | --- |
| `pthread_cond_timedwait` | 绝对时间；默认 `CLOCK_REALTIME` |
| `pthread_condattr_setclock` | 创建时指定 `CLOCK_MONOTONIC` 等 |
| `pthread_cond_clockwait` | 每次等待显式指定时钟（GNU 扩展） |
| `pthread_cond_wait` | 无限等待 |

超时语义：

- 超时是**绝对时间**，不是相对时长；
- 超时返回 `ETIMEDOUT`，并且已经重新持有 mutex；
- 超时与信号竞争时，可能"超时但信号也到了"；实现会在超时路径上做注销，必要时补发信号；
- 使用 `CLOCK_REALTIME` 会被系统时间调整影响，长等待建议用单调时钟。

取消语义：

- `pthread_cond_wait` 是取消点；
- 取消发生后，等待者注销、必要时补发信号、重新获取 mutex，然后运行 cleanup handler；
- 因此 cleanup handler 里可以安全地假设 mutex 已持有。

---

## 7. 销毁与进程共享

`pthread_cond_destroy`：

- 要求没有等待者；
- 内部通过 `__wrefs` 等待所有等待者注销；销毁请求会设置标志并唤醒相关 futex；
- 在仍有等待者时销毁是未定义行为，通常表现为崩溃或永久阻塞。

进程共享：

- `pthread_condattr_setpshared(PTHREAD_PROCESS_SHARED)` 后，condvar 可放在共享内存中跨进程使用；
- 必须与同样 `PTHREAD_PROCESS_SHARED` 的 mutex 配合；
- futex 使用共享变体，地址必须在所有进程中一致；
- 进程崩溃后没有 robust 语义；需要应用层恢复协议。

一个 condvar 同一时刻只应与一把 mutex 关联使用。让多个 mutex 同时等待同一个 condvar 是未定义行为；顺序地更换 mutex 也不推荐。

---

## 8. 与 semaphore、futex 的对比

| 维度 | 条件变量 | 信号量 `sem_t` | 裸 futex |
| --- | --- | --- | --- |
| 是否保存计数 | 否；无等待者时 signal 丢失 | 是；`sem_post` 增加计数 | 否；只是等待/唤醒 |
| 是否绑定额外状态 | 需要 mutex + 谓词 | 自身计数即状态 | 需要用户自己维护状态 |
| 虚假唤醒 | 允许 | 通常不允许 | 可能 |
| 典型用途 | 等待复杂谓词 | 资源计数、生产者/消费者 | 实现同步原语的底层 |
| 唤醒语义 | signal 至多一个，broadcast 全部 | post 增加一个许可 | wake 至多 n 个 |

因此：**不要用条件变量实现"事件计数"**（那会丢事件）；也不要只用 futex 写业务同步（谓词、内存序、唤醒丢失都要自己处理）。

---

## 9. 常见错误

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `wait` 提前返回 | 虚假唤醒 | 用 `while` 重新检查谓词 |
| 等待者永远不醒 | signal 发生在 wait 之前且无等待者 | 在持锁状态下修改谓词并 signal |
| 多个消费者只有一个被唤醒 | 对"每个消费者都能处理"的事件用了 `signal` | 用 `broadcast` |
| 惊群/CPU 抖动 | 对单事件用 `broadcast` | 改用 `signal`，拆分 condvar |
| 唤醒后条件仍不成立 | 多个谓词共用一个 condvar | 拆 condvar，或循环 + broadcast |
| `destroy` 卡住/崩溃 | 仍有等待者 | 先确保所有等待者退出 |
| 等待时死锁 | `wait` 未持锁，或持锁顺序不一致 | 严格按同一顺序加锁，`wait` 必须持锁调用 |
| 取消后锁未释放 | 取消点未用 cleanup 处理 | cleanup handler 中解锁 |
| 条件变量与多个 mutex 混用 | 未定义行为 | 一个 condvar 对应一把 mutex |

---

## 10. 小结

pthread 条件变量的本质是"**用等待序列给等待者排序，用两组 futex 字把可唤醒者与新到达者分开**"。它不保存状态，所以必须与 mutex 和谓词循环一起使用；`signal` 不是"发事件"，而是"在当前可唤醒组里放一个许可"。理解这一点，就能解释丢失唤醒、惊群、虚假唤醒以及 `broadcast` 的适用场景。

与 [06-futex-sync](06-futex-sync.md) 的关系：那一篇讲 mutex/rwlock/barrier 等原语的快慢路径，本文是其中条件变量的深入展开；下一级实现仍然是 futex，但多了分组与序列的协调。
