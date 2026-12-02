# 非局部跳转：setjmp/longjmp 与信号掩码

`setjmp`/`longjmp` 提供"跨函数返回"的能力：在一点保存执行上下文，之后从任意深度跳回该点。它不是系统调用，也不涉及内核调度，但语义陷阱极多——栈帧有效性、局部变量可见性、信号掩码、与取消/C++ 展开的交互。误用会导致静默的数据错乱或资源泄漏。本文讲通用原理，不绑定版本。

---

## 1. 基本模型

```c
jmp_buf env;

if (setjmp(env) == 0) {
    /* 第一次：正常执行 */
    deep_call();          /* 内部某处 longjmp(env, 1) */
} else {
    /* 从 longjmp 跳回这里 */
}
```

- `setjmp(env)` 保存**寄存器、栈指针、程序计数器**等到 `jmp_buf`（架构相关），第一次返回 0。
- `longjmp(env, val)` 恢复保存的上下文，使控制流回到对应 `setjmp` 处，并让该 `setjmp` 返回 `val`（若 `val==0` 则返回 1）。
- `jmp_buf` 只保存执行上下文，**不保存内存/堆/局部变量的值**。

```plantuml
@startuml
title setjmp / longjmp 的上下文恢复
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "f（setjmp 点）" as f
participant "g" as g
participant "h（longjmp 点）" as h

f -> f : setjmp(env) 保存 SP/PC/寄存器\n返回 0
f -> g : 调用
g -> h : 调用
h -> h : longjmp(env, 1)
h --> f : 恢复 SP/PC\n跳回 setjmp 处
f -> f : setjmp 返回 1\n走 else 分支
note over g, h : g/h 的栈帧被丢弃\n析构/cleanup 不会运行
@enduml
```

*图 1-1：longjmp 直接恢复栈指针，中间帧（g/h）被跳过；它们的局部清理逻辑不会执行。*

---

## 2. 三条硬约束

1. **setjmp 所在函数必须仍在栈上**。若该函数已返回，再 `longjmp` 到它的 `jmp_buf` 是未定义行为（栈帧已失效）。
2. **局部变量可见性**：在 `setjmp` 与 `longjmp` 之间被修改的**非 volatile 自动变量**，跳回后值不确定。需要保留的变量应声明为 `volatile`。
3. **不能跨线程**：`jmp_buf` 绑定保存它的线程栈；在另一线程 `longjmp` 是未定义行为。

第 2 条的原因：编译器可能把变量放在寄存器里，`longjmp` 恢复的是 `setjmp` 时的寄存器快照，中间修改丢失。`volatile` 强制每次读写内存，从而可见。

---

## 3. 信号掩码：setjmp vs sigsetjmp

| 接口 | 是否保存/恢复信号掩码 |
| --- | --- |
| `setjmp`/`longjmp` | 不保证（glibc 的 `setjmp` 不保存掩码） |
| `sigsetjmp(env, savemask)` / `siglongjmp` | `savemask!=0` 时保存并在跳回时恢复掩码 |

为什么重要：信号 handler 执行期间，当前信号（及 `sa_mask`）被阻塞。若从 handler 里用普通 `longjmp` 跳出，**掩码不会恢复**，该信号可能永久被阻塞。正确做法：

```c
sigjmp_buf env;
/* 主流程 */
if (sigsetjmp(env, 1) == 0) {
    /* 正常路径 */
} else {
    /* 从 handler 跳回，掩码已恢复 */
}
/* handler 内 */
siglongjmp(env, 1);
```

这与 [07-signals §4](07-signals.md) 的"捕获 SIGSEGV 后跳出"配合：用 `sigsetjmp(...,1)` + `siglongjmp` 才能既跳出又恢复掩码。

---

## 4. 与取消、C++ 展开的交互

- **跳过 cleanup**：`longjmp` 不运行 `pthread_cleanup_push` 注册的清理函数，也不运行 C++ 析构。若跳过的帧持有锁/内存/fd，会泄漏或死锁。
- **与取消竞争**：在取消点附近 `longjmp` 可能绕过取消检查；取消状态与跳转交织时行为难以预测。
- **C++ 中避免 longjmp**：应使用异常（会正确展开并运行析构）。`longjmp` 跨过 C++ 帧是未定义/危险行为。
- **信号 handler 中**：只能调用异步信号安全函数；`siglongjmp` 是安全的逃逸手段之一，但目标 `sigsetjmp` 必须仍有效。

因此 `longjmp` 适合"纯 C、无资源持有、错误恢复"的窄场景；不适合通用控制流。

---

## 5. 典型用途与替代

| 用途 | 说明 | 更现代的替代 |
| --- | --- | --- |
| 深层错误恢复 | 解析器/递归中出错跳回顶层 | 返回错误码 / 异常 |
| 从 SIGSEGV 逃逸 | 配合 sigaltstack + sigsetjmp | 通常记录后终止更安全 |
| 协程雏形 | 保存/恢复上下文切换 | 专用协程库 / ucontext（已废弃） |
| 超时跳出 | 信号 handler 中 siglongjmp | 带超时的 API / 取消 |

`ucontext`（`getcontext`/`makecontext`/`swapcontext`）曾提供更完整的上下文切换，但已被 POSIX 移除、glibc 不推荐；新代码不应依赖。

---

## 6. 常见错误

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 跳回后局部变量值错乱 | 非 volatile 变量在 setjmp/longjmp 间被改 | 声明 volatile |
| 跳回后崩溃 | setjmp 所在函数已返回 | 保证 jmp_buf 生命周期覆盖 longjmp |
| 信号永久被阻塞 | handler 中用普通 longjmp | 用 sigsetjmp(...,1)+siglongjmp |
| 锁/内存泄漏 | longjmp 跳过 cleanup/析构 | 避免跨资源帧跳转；用异常/错误码 |
| 跨线程跳转崩溃 | jmp_buf 绑定原线程栈 | 不跨线程 longjmp |
| C++ 对象未析构 | longjmp 不展开 C++ 帧 | 用异常 |

---

## 7. 小结

setjmp/longjmp 是"保存/恢复执行上下文"的底层原语：它快但危险，约束集中在栈帧有效性、volatile 可见性、信号掩码与资源清理。`sigsetjmp`/`siglongjmp` 补上了掩码这一环，使其能安全用于信号逃逸。理解这些约束，才能把它用在正确的窄场景，而不是当作通用 goto。它与 [07-signals](07-signals.md) 的信号帧、[05-threads](05-threads.md) 的取消机制相互交织，是 libc 控制流层最容易出错的部分。
