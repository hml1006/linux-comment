# 正则、glob 与 fnmatch：模式匹配引擎

glibc 提供三套"模式匹配"接口，复杂度递增：`fnmatch`（shell 通配符）、`glob`（路径名展开）、`regex`（POSIX 正则）。它们都是纯用户态引擎，不涉及系统调用（glob 内部会读目录），但语义细节（BRE/ERE 差异、leftmost-longest、locale 排序、内存管理）容易出错。本文讲通用原理，不绑定版本。

---

## 1. 三套接口的分工

| 接口 | 模式语言 | 典型用途 |
| --- | --- | --- |
| `fnmatch(pattern, string, flags)` | shell 通配符 `* ? []` | 判断单个字符串是否匹配 |
| `glob(pattern, flags, errfunc, pglob)` | 通配符 + 路径展开 | 把 `src/*.c` 展开成文件列表 |
| `regcomp`/`regexec`/`regfree` | POSIX 正则（BRE/ERE） | 复杂文本匹配/捕获 |

`glob` 内部用 `fnmatch` 做匹配、用目录遍历（`readdir`）枚举候选、再排序；`regex` 是独立的编译+执行引擎。

---

## 2. fnmatch：shell 通配符

```c
int fnmatch(const char *pattern, const char *string, int flags);
/* 返回 0 匹配，FNM_NOMATCH 不匹配 */
```

通配符：`*`（任意串）、`?`（单字符）、`[abc]`/`[a-z]`/`[!abc]`（字符集）。

标志：

| 标志 | 作用 |
| --- | --- |
| `FNM_PATHNAME` | `*`/`?` 不跨越 `/` |
| `FNM_PERIOD` | 开头的 `.` 必须显式匹配 |
| `FNM_NOESCAPE` | 禁用 `\` 转义 |
| `FNM_CASEFOLD` | 忽略大小写 |
| `FNM_LEADING_DIR` | 匹配到目录前缀即可 |

`FNM_PATHNAME | FNM_PERIOD` 组合即 shell 的路径匹配语义。字符集范围 `[a-z]` 受 `LC_COLLATE` 影响（见 [09](09-locale-iconv.md)），在 non-C locale 下可能包含意外字符。

---

## 3. glob：路径展开

```c
glob_t g;
int r = glob("src/*.c", GLOB_MARK, NULL, &g);
/* g.gl_pathc 个结果，g.gl_pathv[i] */
globfree(&g);
```

流程：

```plantuml
@startuml
title glob 的展开流水线
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
start
:解析 pattern 中的通配符段;
:对含通配符的目录段 readdir 枚举;
:用 fnmatch 过滤候选;
:递归处理下一段;
if (GLOB_NOSORT?) then (否)
  :按 locale 排序结果;
else (是)
  :保持目录顺序;
endif
:填充 glob_t（gl_pathc/gl_pathv）;
stop
@enduml
```

*图 3-1：glob = 目录枚举 + fnmatch 过滤 + 可选排序；结果内存由 globfree 释放。*

常用标志：

| 标志 | 作用 |
| --- | --- |
| `GLOB_ERR` | 读目录出错即返回 |
| `GLOB_MARK` | 目录结果追加 `/` |
| `GLOB_NOSORT` | 不排序 |
| `GLOB_NOCHECK` | 无匹配时返回原 pattern |
| `GLOB_BRACE` | 支持 `{a,b}` 展开（GNU） |
| `GLOB_TILDE` | 展开 `~` |
| `GLOB_PERIOD` | 允许匹配开头 `.` |
| `GLOB_ONLYDIR` | 只返回目录 |

返回：0 成功；`GLOB_NOMATCH` 无匹配；`GLOB_ABORTED` 读错误；`GLOB_NOSPACE` 内存不足。多次调用可用 `GLOB_APPEND` 追加到同一 `glob_t`。

注意：glob 会触发真实目录 I/O；对不可信路径/超大目录要限制深度与数量，避免资源耗尽。

---

## 4. regex：POSIX 正则

```c
regex_t re;
regmatch_t m[10];
regcomp(&re, pattern, REG_EXTENDED);
int r = regexec(&re, subject, 10, m, 0);
/* r==0 匹配；m[i].rm_so/rm_eo 为第 i 组起止偏移 */
regfree(&re);
```

### 4.1 BRE vs ERE

| 特性 | BRE（默认） | ERE（`REG_EXTENDED`） |
| --- | --- | --- |
| `+ ? |` | 字面量（需 `\+` 等才特殊） | 特殊 |
| `{n,m}` | 需 `\{n,m\}` | 直接 `{n,m}` |
| 分组 `()` | 需 `\(\)` | 直接 `()` |
| 反向引用 | 支持 `\1` | 不支持 |

新代码通常用 ERE（`REG_EXTENDED`），语义更接近现代正则。

### 4.2 匹配语义

- **leftmost-longest**：POSIX 要求最左、且在该起点尽可能长的匹配（不同于 PCRE 的"最左优先/回溯序"）。
- `regexec` 的 `REG_NOTBOL`/`REG_NOTEOL` 控制 `^`/`$` 是否锚定。
- `REG_NOSUB`（regcomp）表示不需要捕获，可优化。
- `REG_NEWLINE` 改变 `.`/`^`/`$` 对换行的处理。
- 捕获偏移 `rm_so/rm_eo` 是相对 subject 的字节偏移；未参与匹配的组为 -1。

### 4.3 引擎与复杂度

- POSIX regex 实现倾向于 NFA/DFA 混合，保证 leftmost-longest，**不像 PCRE 那样容易灾难性回溯**；但某些模式仍可能慢。
- `regcomp` 编译一次、`regexec` 多次复用；**不要在循环里反复 regcomp**。
- 线程安全：同一 `regex_t` 可被多线程并发 `regexec`（只读）；`regcomp`/`regfree` 需外部同步。

### 4.4 错误与清理

- `regcomp`/`regexec` 返回错误码（`REG_NOMATCH`、`REG_BADPAT`、`REG_ESPACE`…），用 `regerror` 转字符串。
- `regfree` 释放编译产物；忘记会泄漏。
- 模式来自用户输入时仍需警惕资源消耗（虽比 PCRE 温和）。

---

## 5. locale 的影响

- 字符集范围 `[a-z]`、等价类、排序都依赖 `LC_COLLATE`/`LC_CTYPE`。
- 在 non-C locale 下 `[a-z]` 可能匹配重音字符或大小写混合；需要确定行为时设 `LC_COLLATE=C`。
- `REG_ICASE` 的大小写折叠也依赖 locale。

---

## 6. 常见错误

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `+`/`|` 不生效 | 用了 BRE 却写 ERE 语法 | 加 `REG_EXTENDED` |
| 捕获偏移错 | 误用 rm_so/rm_eo 或组号 | 检查 m[i]，-1 表示未参与 |
| 内存泄漏 | 忘记 regfree/globfree | 成对释放 |
| 循环里慢 | 反复 regcomp | 编译一次复用 |
| `[a-z]` 匹配意外字符 | non-C locale 排序 | 设 LC_COLLATE=C |
| glob 无匹配返回错误 | 未处理 GLOB_NOMATCH | 按返回值分支 |
| `^`/`$` 不锚定 | 传了 REG_NOTBOL/NOTEOL | 检查 flags |

---

## 7. 小结

三套匹配引擎各司其职：fnmatch 做通配符判断，glob 做路径展开（目录 I/O + fnmatch + 排序），regex 做编译型正则（BRE/ERE、leftmost-longest、捕获偏移）。它们的陷阱集中在语法变体、locale 排序、内存释放与编译复用。理解这些，才能解释"为什么 `+` 不生效"、"为什么 `[a-z]` 匹配了重音字符"、"为什么 glob 慢"。它们与 [09-locale-iconv](09-locale-iconv.md) 的排序规则、[08-nss-resolver](08-nss-resolver.md) 的路径/名字处理共同构成 libc 的文本与路径工具层。
