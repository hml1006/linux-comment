# locale 与 iconv：字符分类、排序与字符集转换

同一个 `printf("%f")`，在 `LC_NUMERIC=C` 下输出 `3.14`，在德语 locale 下可能输出 `3,14`；同一个 `sort`，在 `LC_COLLATE=C` 下按字节排序，在 `zh_CN` 下按拼音/笔画规则排序。这些行为由 **locale** 决定。字符集转换（`iconv`）则是另一套数据驱动机制：glibc 通过 gconv 模块把一种编码的字节流转换成另一种。两者都是"内核不关心、libc 用数据表实现"的典型。

---

## 1. locale 的模型

locale 名字的常见形式：

```text
language[_territory][.codeset][@modifier]
zh_CN.UTF-8
sr_RS.UTF-8@latin
en_US.ISO-8859-1
```

它被拆成若干**分类（category）**，可以分别设置：

| 分类 | 影响 |
| --- | --- |
| `LC_CTYPE` | 字符分类、大小写转换、多字节/宽字符转换 |
| `LC_NUMERIC` | 小数点、千分位、`printf`/`strtod` 的数字格式 |
| `LC_TIME` | 日期/时间格式、月份/星期名 |
| `LC_COLLATE` | 字符串排序规则（`strcoll`/`strxfrm`） |
| `LC_MONETARY` | 货币符号、货币小数位 |
| `LC_MESSAGES` | 消息翻译（gettext） |
| `LC_ALL` | 一次性设置所有分类 |

环境变量优先级：

```text
LC_ALL  >  LC_<CATEGORY>  >  LANG
```

`LANGUAGE` 只影响 gettext 的消息选择，不改变 locale 分类。

---

## 2. 设置与线程安全

| 接口 | 作用 |
| --- | --- |
| `setlocale(category, "")` | 按环境变量设置，返回当前 locale 名或 NULL |
| `setlocale(category, NULL)` | 查询当前设置 |
| `setlocale(category, "C")` | 切换到 C locale |
| `newlocale(category, name, base)` | 创建 locale 对象 |
| `uselocale(loc)` | 让当前线程使用指定 locale 对象 |
| `duplocale` / `freelocale` | 复制/释放 locale 对象 |
| `LC_GLOBAL_LOCALE` | 恢复使用全局 locale |

关键区别：

- `setlocale()` 修改的是**进程全局** locale，多线程同时调用是数据竞争；许多实现只保证单线程安全。
- `newlocale` + `uselocale` 提供**每线程 locale**，适合库代码或需要不同 locale 的线程。
- `C`/`POSIX` locale 是内置的，不依赖磁盘数据；`C.UTF-8` 常作为"最小但支持 UTF-8"的选择。

---

## 3. locale 数据从哪里来

locale 不是硬编码在 libc 里的（除了 `C`/`POSIX`），而是编译好的数据：

- 源文件：`/usr/share/i18n/locales/` 等；
- 编译工具：`localedef`；
- 产物：
  - 单一归档 `/usr/lib/locale/locale-archive`（常见），
  - 或按 locale 名分目录的文件；
- 查找路径可用 `LOCPATH` 覆盖（仅建议测试使用）。

如果系统没有安装对应 locale，`setlocale(LC_ALL, "zh_CN.UTF-8")` 会返回 `NULL`，程序往往静默退回 `C` locale——这是"中文日期/排序不生效"的常见原因。

---

## 4. LC_CTYPE：多字节与宽字符

`LC_CTYPE` 决定：

- `isalpha`/`isdigit`/`isspace` 等分类（按当前编码的字符集）；
- `tolower`/`toupper`；
- 多字节 ↔ 宽字符转换：
  - `mbrtowc`/`wcrtomb`（带状态，逐字符）；
  - `mbsrtowcs`/`wcsrtombs`（整串）；
  - `mbstowcs`/`wcstombs`（简化版）。

要点：

- `mbstate_t` 保存转换状态；有状态编码（如 ISO-2022-JP）不能跨状态随意拼接。
- 非法字节序列返回 `(size_t)-1` 并置 `errno = EILSEQ`；不完整序列返回 `(size_t)-2`。
- `MB_CUR_MAX` 是当前 locale 下单字符最大字节数，不能假设为 1。
- UTF-8 下宽字符是 Unicode 码点，但 `wchar_t` 的宽度与平台有关。
- 窄字符 API（`strlen`、`strchr`）按字节工作，不理解多字节字符；按"字符"处理应使用宽字符或多字节函数。

---

## 5. LC_COLLATE：排序

`strcmp()` 按无符号字节比较，与 locale 无关；`strcoll()` 按当前 locale 的排序规则比较：

```c
qsort(items, n, sizeof(*items), cmp);   /* cmp 内部用 strcoll */
```

- `strxfrm()` 把字符串转换成"排序键"，之后可用 `strcmp` 比较键，适合需要多次比较的场景；
- 排序规则可能包含多级权重（主/次/三级），例如大小写、重音、标点；
- `LC_COLLATE=C` 是字节序，可预测、性能好，脚本中常显式设置；
- 不同 locale 的排序结果可能让 `qsort` 的比较不满足严格弱序，需确保比较函数一致性。

---

## 6. LC_NUMERIC / LC_MONETARY / LC_TIME

### 6.1 数字

`localeconv()` 返回当前 locale 的格式信息：

```c
struct lconv {
    char *decimal_point;      /* "." 或 "," */
    char *thousands_sep;      /* "," 或 "." 或空 */
    char *grouping;           /* 分组规则 */
    char *currency_symbol;
    char *mon_decimal_point;
    ...
};
```

影响：

- `printf("%f")` 的小数点；
- `printf("%'d")` 的千分位；
- `strtod`/`scanf` 对小数点的识别。

`localeconv()` 返回的是静态结构，多线程修改 locale 时需外部同步。

### 6.2 时间

`strftime()`/`strptime()` 使用 `LC_TIME`：

| 格式 | 含义 |
| --- | --- |
| `%a`/`%A` | 缩写/完整星期名 |
| `%b`/`%B` | 缩写/完整月份名 |
| `%c` | locale 的日期时间格式 |
| `%x`/`%X` | locale 的日期/时间格式 |
| `%p` | AM/PM |
| `%Z` | 时区名（可能为空） |
| `%z` | 数值时区偏移 |

`nl_langinfo()` 可以取具体的日期/时间格式串与名称。

---

## 7. LC_MESSAGES 与 gettext

- 程序用 `gettext("message")` 标记可翻译字符串；
- `textdomain()` 设置域，`bindtextdomain()` 指定 `.mo` 文件目录；
- 运行时按 `LANGUAGE`、`LC_MESSAGES`、`LC_ALL` 的顺序选择翻译；
- `ngettext()` 处理复数形式，不同语言的复数规则不同；
- `.mo` 文件由 `msgfmt` 生成，`gettext` 工具链负责提取/合并。

gettext 只影响消息文本，不改变 `printf` 的数字/日期格式。

---

## 8. iconv：字符集转换

`iconv` 是用户态转换框架，不是系统调用：

```c
iconv_t cd = iconv_open("UTF-8", "GB18030");
size_t r = iconv(cd, &inbuf, &inleft, &outbuf, &outleft);
iconv_close(cd);
```

关键概念：

- **转换描述符**保存状态（尤其是 ISO-2022 等有状态编码）；
- 输入/输出缓冲区由调用者提供，`iconv` 原地更新指针与剩余长度；
- 错误：
  - `E2BIG`：输出空间不足；
  - `EILSEQ`：输入含非法序列；
  - `EINVAL`：输入结尾是不完整序列；
- **刷新状态**：`iconv(cd, NULL, NULL, &outbuf, &outleft)` 输出收尾序列（如切换回初始状态）；
- **`//TRANSLIT`**：无法表示时尝试近似音译；
- **`//IGNORE`**：跳过无法转换的字符（有损，慎用）。

gconv 框架：

- 转换实现位于 `gconv/` 模块（DSO），由 `gconv-modules` 配置；
- `iconvconfig` 生成缓存，加速模块查找；
- 模块名与别名（如 `UTF8`、`UTF-8`、`GBK`、`GB18030`）由配置映射；
- `iconv -l` 列出支持的编码；
- 转换质量取决于模块实现，`//TRANSLIT` 的结果不保证语言学正确。

---

## 9. locale 与 printf/scanf 的交互

- `%f` 的小数点、`%'d` 的千分位来自 `LC_NUMERIC`；
- `%s` 本身不做转换，但宽字符 `%ls` 依赖 `LC_CTYPE`；
- `scanf("%f")` 同样受 `LC_NUMERIC` 影响；
- `strftime` 的 `%c/%x/%X` 完全由 `LC_TIME` 决定；
- 服务端程序常显式 `setlocale(LC_ALL, "C")` 或只设置 `LC_CTYPE`，避免环境变量改变协议输出。

---

## 10. 常见问题

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `setlocale` 返回 NULL | locale 未安装/名字错误 | `locale -a` 检查，安装 `locales` 包 |
| 中文日期仍显示英文 | 只设置了 `LANG`，但 `LC_ALL` 覆盖 | 检查环境变量优先级 |
| 小数点变成逗号 | `LC_NUMERIC` 非 C | 对协议/配置输出显式设 `C` |
| `strcoll` 排序不符合预期 | locale 排序规则与直觉不同 | 用 `LC_COLLATE=C` 或明确排序键 |
| `mbrtowc` 返回 `EILSEQ` | 输入不是当前 locale 的合法编码 | 检查编码，使用 `iconv` 转换 |
| `iconv` 输出被截断 | `E2BIG` 未处理 | 扩大输出缓冲并循环 |
| `iconv` 结果尾部缺失 | 未刷新状态 | 用 NULL 输入调用一次收尾 |
| `//TRANSLIT` 结果奇怪 | 音译是近似且实现相关 | 不要用于必须保真的场景 |
| 多线程 locale 行为不一致 | `setlocale` 是全局的 | 用 `newlocale`/`uselocale` |

---

## 11. 小结

locale 是"用数据表描述语言/地区差异"的框架：分类决定字符分类、排序、数字/日期格式与消息翻译；`setlocale` 改全局，`uselocale` 改线程。`iconv` 则是"用可插拔模块描述字符集转换"的框架。两者都说明：**libc 的很多复杂性不是算法，而是数据与兼容性**。下一篇 [10-startup-exit-time](10-startup-exit-time.md) 回到程序生命周期的两端：启动、退出与 vDSO 时间。
