# 动态链接器 ld.so：加载、重定位与符号解析

一个动态可执行文件并不是内核直接"运行"的：内核只负责把 ELF 映射进内存，然后跳到 `PT_INTERP` 指定的解释器——`ld.so`。真正的库加载、符号解析、重定位、TLS 初始化、构造函数调用，都由动态链接器完成。理解 `ld.so` 之后，`undefined symbol`、`version 'GLIBC_2.xx' not found`、`dlopen` 后符号找不到、`LD_PRELOAD` 为什么能生效，都会有清晰的解释。

---

## 1. 启动链路

```plantuml
@startuml
title 动态可执行文件的启动链路
top to bottom direction
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
skinparam rectangle {
  RoundCorner 12
  BackgroundColor #F8F9FA
  BorderColor #666666
}

rectangle "内核 execve\n读取 ELF 头" as k1 #FCE4EC
rectangle "映射主程序 PT_LOAD\n读取 PT_INTERP" as k2 #FCE4EC
rectangle "映射 ld.so\n跳到 ld.so 入口" as k3 #FFEBEE
rectangle "ld.so 自举\n自身重定位" as l1 #FFF3E0
rectangle "加载 DT_NEEDED\n构建 link_map 依赖图" as l2 #FFF3E0
rectangle "符号解析 + 重定位\n（GOT/PLT/TLS/RELRO）" as l3 #E3F2FD
rectangle "运行 init_array\n（依赖优先）" as l4 #E8F5E9
rectangle "跳转主程序入口\n_start → __libc_start_main → main" as l5 #F3E5F5

k1 --> k2
k2 --> k3
k3 --> l1
l1 --> l2
l2 --> l3
l3 --> l4
l4 --> l5
@enduml
```

*图 1-1：内核只做"映射 + 跳转"；`ld.so` 自己也是一个被映射的 ELF，它必须先完成自举重定位，才能加载其他库。*

关键点：

- `PT_INTERP` 写的是解释器路径（如 `/lib/ld-linux-aarch64.so.1`）；静态链接程序没有这一项。
- `ld.so` 不能依赖其他库，必须自包含。
- 主程序的入口不是 `main`，而是 `_start`；`main` 由 libc 的启动代码调用（见 [10-startup-exit-time](10-startup-exit-time.md)）。

---

## 2. ELF 加载

`ld.so` 按程序头（program header）处理：

| 段 | 作用 |
| --- | --- |
| `PT_LOAD` | 可加载段：映射文件内容，`.bss` 部分清零，按 `p_flags` 设置读/写/执行 |
| `PT_DYNAMIC` | 动态链接信息：`DT_NEEDED`、`DT_SYMTAB`、`DT_STRTAB`、`DT_RELA`、`DT_JMPREL`、`DT_INIT` 等 |
| `PT_TLS` | 线程局部存储模板，用于初始化 TLS 块 |
| `PT_GNU_RELRO` | 重定位完成后改为只读的区域（GOT、部分数据） |
| `PT_GNU_STACK` | 栈是否可执行（现代程序应为不可执行） |
| `PT_INTERP` | 解释器路径 |

映射时注意：

- 段按页对齐；同一页可能被多个段共享，权限取并集后再收紧。
- `.bss` 不对应文件内容，映射后清零。
- 映射完成后才做重定位；重定位会写入 GOT/数据段，因此这些页在重定位期间必须是可写的。
- 重定位完成后，`PT_GNU_RELRO` 区域用 `mprotect` 改为只读。

---

## 3. 依赖图与库搜索

`DT_NEEDED` 记录直接依赖的 soname，`ld.so` 递归加载，形成 `link_map` 依赖图：

```text
主程序
 ├── libfoo.so.1
 │    ├── libbar.so.2
 │    └── libc.so.6
 └── libc.so.6
```

加载顺序通常是广度优先：先满足主程序的直接依赖，再处理它们的依赖。这个顺序会影响符号查找的优先级。

### 3.1 搜索路径

查找一个 soname 时，典型顺序是：

1. `DT_RPATH`（仅当没有 `DT_RUNPATH` 时生效）；
2. `LD_LIBRARY_PATH`；
3. `DT_RUNPATH`；
4. `/etc/ld.so.cache`（由 `ldconfig` 生成）；
5. 默认目录（`/lib`、`/usr/lib` 等，随发行版与架构而变）。

注意 `RPATH` 与 `RUNPATH` 的区别：

- `RPATH` 会传递给依赖库的查找（对整棵依赖树生效）；
- `RUNPATH` 只对当前对象生效，不传递给子依赖；
- 两者同时存在时，`RUNPATH` 优先，`RPATH` 被忽略。

`AT_SECURE`（setuid/setgid 程序）会忽略 `LD_LIBRARY_PATH`、`LD_PRELOAD` 等不安全变量，防止提权。

### 3.2 ld.so.cache

`ldconfig` 扫描库目录，把 soname → 路径的映射写入缓存。缓存的作用是避免每次启动都遍历目录。新增库后没有运行 `ldconfig`，可能出现"文件存在但找不到库"。

---

## 4. 符号解析

### 4.1 作用域

每个 `link_map` 有一个查找作用域：

- **全局作用域**：主程序及其依赖（启动时加载的库），按广度优先顺序查找。
- **局部作用域**：`dlopen` 打开的库，默认只对自身及其依赖可见（`RTLD_LOCAL`）；`RTLD_GLOBAL` 会加入全局作用域。

查找规则：

- 强符号优先于弱符号；
- 先找到的定义生效（因此 `LD_PRELOAD` 的库排在前面就能覆盖）；
- 未定义弱符号可以解析为 0；
- `STB_GNU_UNIQUE` 符号有特殊语义（C++ 内联静态成员等），会影响 `dlclose` 能否卸载。

### 4.2 符号版本

ELF 支持符号版本（`.gnu.version`、`.gnu.version_r`、`.gnu.version_d`）：

- 依赖库记录"我需要 `memcpy@GLIBC_2.17`"；
- 提供方可能同时导出多个版本，保证旧二进制仍能运行；
- 版本不匹配时启动失败，典型错误是 `version 'GLIBC_2.xx' not found`。

这就是"新 glibc 编译的程序不能在旧系统运行"的根本原因：不是符号名缺失，而是所需版本不存在。

### 4.3 保护符号与拷贝重定位

- `STV_PROTECTED` 符号在本模块内引用时不能被外部同名符号覆盖。
- 非 PIC 可执行文件对共享库变量的引用可能使用 **copy relocation**：把变量复制到主程序 `.bss`，动态库内部也改为引用这份副本。它会影响符号地址一致性与安全加固。

---

## 5. 重定位

重定位是"把符号地址填进指令/数据"的过程，常见类型：

| 类型 | 作用 |
| --- | --- |
| `RELATIVE` | 基址 + 偏移，用于本模块内部指针 |
| `GLOB_DAT` | 全局数据符号地址，写入 GOT |
| `JUMP_SLOT` | 函数符号地址，写入 GOT 的 PLT 槽位 |
| `IRELATIVE` | 调用 IFUNC resolver，把返回值写入 GOT |
| TLS 重定位 | `DTPMOD`/`DTPOFF`/`TPOFF` 等，填充 TLS 模块号与偏移 |

`ld.so` 在加载时处理 `RELATIVE`/`GLOB_DAT`/TLS 等重定位；`JUMP_SLOT` 可以延迟到第一次调用（见下一节）。

---

## 6. PLT/GOT 与延迟绑定

```plantuml
@startuml
title 惰性绑定：第一次调用 foo()
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "主程序 PLT" as plt
participant "GOT" as got
participant "ld.so 解析器" as ld
participant "libfoo" as foo

plt -> got : jmp *GOT[foo]
got --> plt : 初始指向 PLT 的下一条指令
plt -> ld : push 重定位索引\njmp PLT0
ld -> ld : 查符号、计算地址
ld -> got : 写入 foo 的真实地址
ld --> foo : 跳转执行
note over got : 后续调用直接命中，不再进 ld.so
@enduml
```

*图 6-1：未绑定前，GOT 槽位指回 PLT 的解析桩；解析器找到符号后回填 GOT，之后调用直接跳转。*

要点：

- `PLT0` 使用 `GOT[1]`（`link_map`）和 `GOT[2]`（解析器）完成通用解析。
- 延迟绑定减少启动时的符号解析开销，但第一次调用会有额外延迟，且 GOT 在运行期仍可写。
- `LD_BIND_NOW=1`、`DF_BIND_NOW`、链接时 `-z now` 会改为启动时全部绑定。
- 全 RELRO（`-z relro -z now`）让 GOT 在重定位后只读，显著提高利用难度；部分 RELRO 只保护 `.got` 的一部分。

---

## 7. dlopen / dlsym / dlclose

| 接口 | 作用 |
| --- | --- |
| `dlopen(path, flags)` | 加载库（或返回已加载句柄），执行重定位与构造函数 |
| `dlsym(handle, name)` | 查找符号地址 |
| `dlclose(handle)` | 减少引用计数，可能触发析构与卸载 |
| `dlerror()` | 取最近一次错误 |
| `dladdr(addr, info)` | 反查地址所属的库与符号 |
| `dlvsym()` | 按版本查符号 |

常用标志：

- `RTLD_LAZY` / `RTLD_NOW`：函数符号延迟/立即绑定。
- `RTLD_LOCAL` / `RTLD_GLOBAL`：符号是否加入全局作用域。
- `RTLD_NODELETE`：即使引用计数归零也不卸载。
- `RTLD_NOLOAD`：只查询是否已加载。
- `RTLD_DEEPBIND`：本库及其依赖优先于全局作用域（可改变符号解析结果，需谨慎）。

`dlsym` 的两个伪句柄：

- `RTLD_DEFAULT`：按**默认全局搜索顺序**查找符号（等价于普通链接时的解析），用于"找当前进程里最终生效的那个定义"。
- `RTLD_NEXT`：从**当前库之后**的搜索顺序查找，用于包装/拦截：在 `LD_PRELOAD` 的 wrapper 里调用 `dlsym(RTLD_NEXT, "malloc")` 拿到"真正的"下一个实现，避免递归调用自己。

二者都不是真实 `dlopen` 句柄，不能 `dlclose`。`RTLD_NEXT` 只在动态加载的库中有意义（主可执行文件里行为不同）。

`dlclose` 不一定真的卸载：

- 库被标记 `NODELETE`；
- 库定义了 `STB_GNU_UNIQUE` 符号；
- 库使用了静态 TLS（`initial-exec`），卸载会使 TLS 偏移失效；
- 仍有其他引用。

因此"`dlclose` 后内存没降"是正常现象。

---

## 8. 初始化与析构顺序

- `DT_PREINIT_ARRAY`：只对主可执行文件生效，在依赖库初始化之前运行。
- `DT_INIT` / `DT_INIT_ARRAY`：按依赖顺序执行，**被依赖者先初始化**。
- `DT_FINI` / `DT_FINI_ARRAY`：按相反顺序执行。
- `__attribute__((constructor))` / `((destructor))` 会被编译进 init/fini 数组。
- C++ 全局对象的构造/析构通过 `__cxa_atexit` 注册，保证 `exit` 时按逆序执行，并在 DSO 卸载时处理。

构造函数里不要假设其他库已经初始化完毕；跨库依赖应显式表达为 `DT_NEEDED`。

---

## 9. TLS：线程局部存储的链接视角

TLS 有三种典型访问模型：

| 模型 | 代码 | 特点 |
| --- | --- | --- |
| 局部执行（LE） | 编译器直接算偏移 | 仅可执行文件自身，最快 |
| 初始执行（IE） | 链接时确定模块偏移 | 共享库常用，要求模块在启动时已加载 |
| 通用动态（GD） | 调用 `__tls_get_addr` | 支持 `dlopen` 的库，开销较大 |
| 局部动态（LD） | 先取模块基址再算偏移 | 折中 |

实现要点：

- 每个线程有一个 TLS 块，TCB（线程控制块）与 TLS 块相邻；`TP` 寄存器指向 TCB。
- 静态 TLS 在 `pthread_create` 时按各模块 `PT_TLS` 的 `memsz` 分配。
- 动态加载的模块通过 DTV（dynamic thread vector）按模块 ID 查找。
- `dlopen` 一个使用 IE 模型的库可能失败（静态 TLS 空间不足），可通过 tunables 预留 surplus。
- `__thread` / `_Thread_local` 变量的初始化由加载器与线程启动代码共同完成。

---

## 10. IFUNC：加载时的函数选择

IFUNC（`STT_GNU_IFUNC`）允许一个符号在加载时由 resolver 返回实际函数地址：

- 典型用途：`memcpy`、`strlen` 等按 CPU 特性选择 AVX/NEON 实现。
- 重定位类型为 `IRELATIVE`：`ld.so` 调用 resolver，把结果写入 GOT。
- resolver 在加载阶段运行，不能依赖尚未初始化的状态。
- 调试时看到的函数地址可能不是源码里的名字，而是 resolver 返回的实现。

---

## 11. 观测与调试

```text
LD_DEBUG=libs ./app          # 库搜索与加载
LD_DEBUG=bindings ./app      # 符号绑定
LD_DEBUG=reloc ./app         # 重定位
LD_DEBUG=symbols ./app       # 符号查找
ldd ./app                    # 依赖列表（注意 ldd 会执行目标）
readelf -d ./app             # 动态段
readelf -V ./app             # 符号版本
objdump -T libfoo.so         # 动态符号表
LD_PRELOAD=./wrap.so ./app   # 覆盖符号
LD_AUDIT=./audit.so ./app    # 审计加载/绑定过程
```

---

## 12. 常见问题

| 现象 | 根因 | 排查 |
| --- | --- | --- |
| `error while loading shared libraries: libxxx.so` | 搜索路径/cache 缺失 | `ldd`、`LD_DEBUG=libs`、`ldconfig` |
| `version 'GLIBC_2.xx' not found` | 运行环境 glibc 过旧 | 查符号版本，换构建环境或升级 |
| `undefined symbol` | 依赖未链接、符号被隐藏或版本不匹配 | `nm -D`、`LD_DEBUG=symbols` |
| `dlopen` 失败 | 依赖缺失、TLS 不足、路径错误 | `dlerror()` 的具体信息 |
| `dlclose` 不卸载 | NODELETE/unique/静态 TLS | 检查库标志与 TLS 模型 |
| `LD_PRELOAD` 不生效 | setuid/secure mode 忽略 | 检查 `AT_SECURE` |
| 构造顺序错误 | 依赖未声明或跨 DSO 循环依赖 | 补 `DT_NEEDED`，避免循环 |

---

## 13. 小结

`ld.so` 是程序启动前真正的"运行时链接器"：它把 ELF 映射、依赖图、符号版本、GOT/PLT、TLS、IFUNC 组合在一起。它的行为主要由 ELF 动态段与加载顺序决定，而不是由源码里的调用关系决定。下一篇 [05-threads](05-threads.md) 进入另一个"由 libc 而不是内核定义语义"的领域：pthread 线程模型。
