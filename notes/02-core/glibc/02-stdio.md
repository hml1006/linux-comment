# stdio：FILE 流、缓冲与文件描述符

`read()`/`write()` 是无缓冲的原始系统调用；`fread()`/`fwrite()`/`printf()` 则在它们之上加了三层东西：**用户态缓冲区、流状态（EOF/错误/定位）和并发锁**。理解 `FILE` 之后，"为什么 `printf` 的日志没出来"、"为什么 fork 后输出重复"、"为什么 `fflush` 不等于 `fsync`"这类问题就不需要靠猜。

---

## 1. FILE 是什么

`FILE`（内部称 `_IO_FILE`）不是文件描述符的薄包装，而是一个带函数表的流对象：

```plantuml
@startuml
title FILE（_IO_FILE）的核心字段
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

class "FILE" as f #FFF3E0 {
  _flags（只读/只写/行缓冲/EOF/错误…）
  _fileno（底层 fd）
  _IO_read_base / ptr / end
  _IO_write_base / ptr / end
  _IO_buf_base / buf_end
  _chain（所有打开的流）
  _lock（递归锁）
  _offset（逻辑文件位置）
  _codecvt / _wide_data
  vtable（_IO_file_jumps）
}
class "内核文件描述符" as fd #E3F2FD {
  file 对象
  偏移量
  状态标志
}
class "用户态缓冲区" as buf #E8F5E9 {
  buf_base … buf_end
  读窗口 / 写窗口
}

f --> fd : _fileno
f --> buf : _IO_buf_base
@enduml
```

*图 2-1：`FILE` 自己维护读/写窗口和逻辑偏移；`_fileno` 只是底层入口。`vtable` 决定这是普通文件流、字符串流还是自定义 cookie 流。*

关键点：

- **读窗口**由 `_IO_read_base.._IO_read_end` 表示，`_IO_read_ptr` 是当前消费位置。
- **写窗口**由 `_IO_write_base.._IO_write_end` 表示，`_IO_write_ptr` 是当前填充位置。
- `_offset` 是库层记录的逻辑位置，`ftell()` 不完全等于 `lseek(fd, 0, SEEK_CUR)`。
- `_flags` 同时承载"是否可读/可写/行缓冲/无缓冲/已见 EOF/已出错"等状态。
- `_chain` 把所有 `FILE` 串起来，`exit()` 才能统一 flush。

---

## 2. 三种缓冲模式

| 模式 | 常量 | 行为 | 典型对象 |
| --- | --- | --- | --- |
| 全缓冲 | `_IOFBF` | 缓冲区满、`fflush`、`fclose`、`exit` 时写出 | 普通文件、重定向到管道的 stdout |
| 行缓冲 | `_IOLBF` | 遇到换行、缓冲区满或 flush 时写出 | 终端上的 stdin/stdout |
| 无缓冲 | `_IONBF` | 每次写都直接调用 `write` | stderr |

默认规则：

- `stdin`/`stdout` 连接到终端时是行缓冲，否则全缓冲。
- `stderr` 始终无缓冲。
- `setvbuf()`/`setbuf()` 必须在任何 I/O 之前调用；`setvbuf` 可以指定用户提供的缓冲区。

这解释了两个常见现象：

1. `printf("hello\n")` 在终端立刻可见；重定向到文件或管道后，可能直到缓冲区满或进程退出才出现。
2. 崩溃/`_exit()` 时日志丢失——全缓冲的数据还在用户态，没来得及 `write`。

---

## 3. 读路径：fread / fgetc / getline

```plantuml
@startuml
title fread 的读路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
skinparam sequence {
  ArrowColor #444444
}
participant "应用" as app
participant "FILE" as f
participant "用户缓冲区" as buf
participant "内核（read）" as k

app -> f : fread(ptr, size, n, fp)
f -> buf : 从读窗口拷贝已有数据
alt 窗口不足
  f -> k : read(fd, buf, block)
  k --> f : 字节数 / 0 / -1
  f -> buf : 填充新数据
end
f --> app : 返回完整元素个数
@enduml
```

*图 3-1：`fread` 先消费用户态缓冲；只有缓冲耗尽才调用 `read`。返回值是"完整元素个数"，短读可能来自 EOF 或错误，需要 `feof`/`ferror` 区分。*

- `fgetc()` 是逐字节版本，通常实现为宏/内联，仍有缓冲。
- `getline()` 会循环读取直到换行，必要时 `realloc` 扩大缓冲区；返回长度包含换行，缓冲区以 `\0` 结尾。
- `getdelim(&line, &cap, delim, fp)` 是 `getline` 的泛化：以任意分隔符 `delim` 切分；`getline` 等价于 `getdelim(..., '\n', ...)`。两者都返回含分隔符的长度，缓冲区由调用者 `free`。
- `ungetc(c, fp)` 把字符退回读窗口；标准只保证回退一个字符，实现可能支持更多。
- 读操作遇到 EOF 会置 `_IO_EOF_SEEN`，后续读直接返回 0；`clearerr()` 清除。

---

## 4. 写路径：fwrite / printf / fflush

```plantuml
@startuml
title fwrite 与 fflush
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "应用" as app
participant "FILE" as f
participant "用户缓冲区" as buf
participant "内核（write）" as k

app -> f : fwrite(ptr, size, n, fp)
f -> buf : 拷贝到写窗口
alt 缓冲区满 / 行缓冲遇到换行
  f -> k : write(fd, buf, used)
  k --> f : 写入字节数
  f -> buf : 重置写窗口
end
f --> app : 返回元素个数
app -> f : fflush(fp)
f -> k : write(fd, buf, used)
k --> f : 结果
@enduml
```

*图 4-1：`fwrite` 通常只是拷贝到用户缓冲区；错误可能延迟到 flush 才暴露。因此 `fwrite` 成功不代表数据已进入内核。*

- `fflush(fp)` 把用户态写缓冲推给内核；`fflush(NULL)` 刷新所有输出流。
- **`fflush` 不是 `fsync`**：它只保证数据离开用户态，进入内核页缓存；落盘需要 `fsync`/`fdatasync`。
- 对输入流调用 `fflush` 的语义由 POSIX 规定：可 seek 的流丢弃未读缓冲并调整文件偏移；glibc 也按此处理。
- 行缓冲的 flush 条件是"写入换行"，不是"读到换行"。
- `fclose()` 会先 flush 再 `close(fd)`；flush 失败会返回 `EOF`，但 fd 仍会关闭。

---

## 5. 定位、追加与混用

- `fseek()`/`fseeko()`：先 flush 输出、丢弃输入缓冲，再 `lseek`；`SEEK_CUR` 基于逻辑位置。
- `ftell()`/`ftello()`：逻辑位置 = 内核偏移 − 未消费的读缓冲 + 未写出的写缓冲。
- 以 `O_APPEND` 打开时，每次 `write` 都由内核追加到文件末尾；`fseek` 不会改变这一点，`ftell` 可能落后于实际末尾。
- **stdio 与 `read`/`write` 混用同一 fd**：必须先 `fflush`（写）或 `fseek`（读）对齐位置，否则缓冲区与内核偏移不一致。
- `freopen()` 可以换文件/模式，常用于把 `stdout` 重定向到文件。
- `fileno(fp)` 取 fd；`fdopen(fd, mode)` 把已有 fd 包成 `FILE`。两者共享同一个文件描述符，关闭时要避免双重 `close`。

---

## 6. 锁与多线程

每个 `FILE` 自带一把递归锁：

- 普通 `fread`/`fwrite`/`printf` 会在内部加锁，保证单次调用的原子性。
- 需要"多次调用作为一个整体"时，用 `flockfile(fp)` / `funlockfile(fp)` 包住；`ftrylockfile()` 非阻塞。
- 锁是递归的，信号处理函数里对同一 `FILE` 加锁仍可能死锁——**信号处理函数不应使用 stdio**。
- 不同 `FILE` 之间没有全局顺序保证；两个线程分别写两个流，输出交错是正常的。

---

## 7. fork、exit 与缓冲区

这是 stdio 最容易踩的坑：

```text
父进程 printf("x\n") 到全缓冲流（未 flush）
        │ fork()
        ├── 子进程复制整个用户态缓冲区
        └── 父进程保留同一份缓冲区
两个进程各自 exit() → 同一行输出两次
```

- `fork()` 复制的是用户态缓冲区；`exec()` 会丢弃旧地址空间，未 flush 的数据直接丢失。
- `exit()` 会按 `_chain` 刷新所有流；`_exit()`/`_Exit()` 不会；`abort()` 也不会。
- 因此：fork 前 `fflush(NULL)`；需要确保日志落盘时，`fflush` 之后还要 `fsync`；崩溃路径不要依赖 stdio。
- 多线程程序 `fork()` 后，子进程只有调用线程存活，stdio 锁可能处于"被其他线程持有"的状态；`fork` 后立即 `exec` 是最安全的。

---

## 8. 内存流与自定义流

stdio 并不要求底层一定是 fd：

| 接口 | 用途 |
| --- | --- |
| `fmemopen(buf, size, mode)` | 在固定内存缓冲区上读/写，超出容量后写失败 |
| `open_memstream(&ptr, &size)` | 动态增长的内存流，flush/close 时更新指针与长度 |
| `fopencookie(cookie, mode, io_funcs)` | 自定义 read/write/seek/close 回调，构造任意流 |

它们的价值在于：**格式化逻辑（printf/scanf）可以复用，而不必先落到文件**。`open_memstream` 常用于"先算出总长度再分配"的场景。

### 8.1 临时文件

| 接口 | 行为 | 注意 |
| --- | --- | --- |
| `tmpfile()` | 创建匿名临时文件，返回 `FILE*`，关闭/退出时自动删除 | 无需名字，最安全 |
| `mkstemp(template)` | 就地替换模板末尾 `XXXXXX` 为唯一名，返回 fd | 原子创建，防竞态；需自行 `close`/`unlink` |
| `tmpnam(buf)` | 只生成一个"可能唯一"的名字，不创建 | 有竞态，已不推荐 |

要点：`tmpfile` 适合"用完即弃"的中间数据；需要名字时用 `mkstemp`（原子占位），不要用 `tmpnam` + `fopen` 的两步组合（存在符号链接/抢占竞态）。`mkstemp` 返回的是 fd，可用 `fdopen` 包成 `FILE*`。

---

## 9. 宽字符与流方向

- 流有"字节方向"与"宽字符方向"，由第一次操作（`fgetc` 或 `fgetwc`）决定，之后不能混用。
- `fwide(fp, mode)` 可查询/设置方向；`mode > 0` 尝试设为宽字符，`< 0` 设为字节，`0` 只查询。
- 宽字符流内部经过 `codecvt` 做多字节转换，转换状态与 locale 相关（见 [09-locale-iconv](09-locale-iconv.md)）。
- 大多数程序不需要宽字符流；直接使用 UTF-8 字节流 + `printf` 更常见。

---

## 10. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 日志"丢了" | 全缓冲未 flush，进程崩溃/`_exit` | 关键日志后 `fflush`，或 stderr/无缓冲 |
| fork 后输出重复 | 子进程复制了未 flush 的缓冲区 | fork 前 `fflush(NULL)` |
| `printf` 与 `write` 顺序错乱 | stdio 有用户态缓冲 | 混用前 `fflush(stdout)` |
| `fwrite` 成功但文件不完整 | 数据还在用户缓冲，后续崩溃 | `fflush` + `fsync`，检查 `fclose` 返回值 |
| 多线程输出交错 | 单次调用原子、多次调用不原子 | `flockfile` 包住整段 |
| `feof` 提前为真 | 上一次读已碰到 EOF | 读后判断返回值，必要时 `clearerr` |
| 关闭 fd 后 stdio 出错 | `close(fd)` 与 `fclose(fp)` 重复关闭 | 只关闭一次，明确所有权 |

---

## 11. 小结

`FILE` 是"fd + 缓冲 + 状态 + 锁"的组合。它把大量小 I/O 合并成块 I/O，提高吞吐，但也引入了延迟可见、fork 复制、崩溃丢数据等行为。下一篇 [03-printf-scanf](03-printf-scanf.md) 进入 stdio 内部最复杂的部分：格式串解析与可变参数处理。
