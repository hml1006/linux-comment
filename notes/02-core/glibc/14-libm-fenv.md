# libm 与浮点环境：错误报告、舍入与精度

数学函数（`sin`、`exp`、`sqrt`、`pow`…）住在 `libm.so.6`，链接时需要 `-lm`。它们不是系统调用，而是纯用户态的数值算法；但它们的**错误报告**和**舍入行为**由浮点环境（fenv）与 `errno` 共同决定，容易被忽视。本文讲通用原理，不绑定版本。

---

## 1. libm 的定位

- 独立共享库 `libm.so.6`；部分函数（如某些简单运算）也可能在 libc 中提供。
- 链接：`gcc ... -lm`；忘记 `-lm` 会出现 `undefined reference to 'sin'`。
- 实现是精心设计的数值算法：范围归约、多项式/极小极大逼近、查表、特殊值处理；目标是高精度与可预测的舍入，而非"随便算个近似"。
- 与 [03-printf-scanf](03-printf-scanf.md) 的浮点格式化共享"舍入模式"这一环境因素。

---

## 2. 错误报告：双通道

libm 的错误通过**两个独立通道**报告，由 `math_errhandling` 宏声明支持哪些：

| 通道 | 机制 | 查询 |
| --- | --- | --- |
| errno | 设置线程局部 `errno`（`EDOM`/`ERANGE`） | 调用后读 `errno` |
| 浮点异常 | 置位 fenv 异常标志（FE_INVALID/FE_DIVBYZERO/FE_OVERFLOW/FE_UNDERFLOW） | `fetestexcept` |

glibc 通常两者都支持（`MATH_ERRNO | MATH_ERREXCEPT`）。

错误类型：

| 类型 | 例子 | errno | 异常 |
| --- | --- | --- | --- |
| 定义域错误 | `sqrt(-1)`、`log(-1)`、`asin(2)` | `EDOM` | FE_INVALID |
| 极点错误 | `log(0)`、`1/0` 形式的除零 | `ERANGE` | FE_DIVBYZERO |
| 溢出 | `exp(1000)` | `ERANGE` | FE_OVERFLOW |
| 下溢 | 极小结果 | `ERANGE`（可能） | FE_UNDERFLOW |

要点：

- **调用前清零**：`errno` 不会被成功调用清零（见 [11](11-syscall-errno-cancel.md)），检查前应 `errno = 0`。
- 异常标志是**粘滞**的：一旦置位保持到 `feclearexcept`；适合"一批计算后统一检查"。
- 特殊值（NaN/Inf）参与运算通常不置 errno，而是按 IEEE 传播并可能置 FE_INVALID。

```plantuml
@startuml
title libm 错误的双通道报告
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "应用" as app
participant "libm 函数" as m
participant "errno（线程局部）" as e
participant "fenv 异常标志" as f

app -> m : sqrt(-1)
m -> e : errno = EDOM
m -> f : 置位 FE_INVALID
m --> app : 返回 NaN
app -> e : 读 errno（需先清零）
app -> f : fetestexcept(FE_INVALID)
@enduml
```

*图 2-1：同一次错误同时走 errno 与 fenv 两条通道；两者独立，需分别检查/清除。*

---

## 3. fenv.h：浮点环境控制

| 接口 | 作用 |
| --- | --- |
| `feclearexcept(mask)` | 清除异常标志 |
| `fetestexcept(mask)` | 查询异常标志 |
| `feraiseexcept(mask)` | 软件置位异常 |
| `fegetround()` / `fesetround(mode)` | 读/设舍入模式 |
| `fegetenv` / `fesetenv` | 保存/恢复整个环境 |
| `feholdexcept` / `feupdateenv` | 暂存环境并屏蔽陷阱 / 恢复并重新抛出 |

舍入模式：

| 常量 | 含义 |
| --- | --- |
| `FE_TONEAREST` | 就近舍入（默认，ties-to-even） |
| `FE_DOWNWARD` | 向 −∞ |
| `FE_UPWARD` | 向 +∞ |
| `FE_TOWARDZERO` | 向 0 |

舍入模式影响：libm 结果、`printf` 浮点输出、`strtod` 解析、以及普通浮点运算。修改它是**线程局部**的（fenv  per-thread），但会影响该线程后续所有浮点操作。

---

## 4. 特殊值与分类

- `isnan` / `isinf` / `isfinite` / `fpclassify` / `signbit`：分类宏/函数，不置异常。
- NaN 有符号与 payload；比较 NaN 总为 false（`x != x` 为真）。
- Inf 参与运算按 IEEE 规则传播；`Inf - Inf`、`0 * Inf` 产生 NaN 并置 FE_INVALID。
- `nan("")` / `nanf` / `nanl` 构造 NaN；`strtod("nan")` 亦可。
- 不要依赖 NaN 的 payload 跨平台一致。

---

## 5. 精度与类型

- `float` / `double` / `long double` 各有对应函数后缀（`sinf`/`sin`/`sinl`）。
- `long double` 的宽度与精度随架构变化（x86 80-bit、arm64 通常 128-bit quad 或 double-double）。
- libm 不保证所有函数"正确舍入"（correctly-rounded），但 glibc 力求接近；不同版本/架构末位可能差 1 ulp。
- 需要可复现的精确结果时，不要假设跨平台逐位一致。

---

## 6. 编译器选项的陷阱

- `-ffast-math` / `-Ofast`：允许重结合、忽略 NaN/Inf 语义、忽略 errno/异常、假设无符号零等。**会破坏** `isnan` 检查、errno 检查与舍入语义。
- 需要 IEEE 语义与错误检查时不要开 fast-math；或对关键文件单独关闭。
- `-fno-math-errno`：只关闭 errno 通道（保留异常），可提升性能但失去 errno 检查。
- 浮点收缩（FMA）可能改变末位结果；`-ffp-contract=off` 可禁用。

---

## 7. 常见错误

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `undefined reference to sin` | 未链接 `-lm` | 加 `-lm` |
| 检查 errno 误报 | 未先清零，残留上次错误 | 调用前 `errno = 0` |
| 异常标志一直为真 | 粘滞标志未清 | `feclearexcept` |
| `isnan` 在 -ffast-math 下失效 | 编译器假设无 NaN | 关闭 fast-math |
| 结果末位跨平台不一致 | 精度/舍入/FMA 差异 | 不假设逐位一致 |
| 舍入结果与预期不符 | 当前舍入模式非默认 | `fegetround` 检查 |
| 下溢被忽略 | 未检查 FE_UNDERFLOW/errno | 按需检查 |

---

## 8. 小结

libm 的复杂性在**数值算法 + 双通道错误报告 + 浮点环境**：errno 与 fenv 异常独立、粘滞异常需手动清、舍入模式影响全线程浮点行为、fast-math 会破坏语义。理解这些，才能解释"为什么 sqrt(-1) 返回 NaN 且 errno=EDOM"、"为什么 isnan 在优化后失效"、"为什么同一公式在不同机器末位不同"。它与 [03-printf-scanf](03-printf-scanf.md) 的浮点格式化、[11](11-syscall-errno-cancel.md) 的 errno 语义相互引用。
