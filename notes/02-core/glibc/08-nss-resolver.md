# NSS 与名字解析：从 getpwnam 到 getaddrinfo

`getpwnam()` 看起来是"读 `/etc/passwd`"，`getaddrinfo()` 看起来是"发 DNS 请求"。实际上它们都走 **NSS（Name Service Switch）**：glibc 按 `/etc/nsswitch.conf` 的顺序调用一组可插拔模块，模块可能是文件、DNS、systemd、SSSD 或企业目录服务。名字解析慢、结果与预期不符、`getaddrinfo` 卡住，通常不是"某个函数有 bug"，而是这条调度链的某一段在等待。

---

## 1. NSS 的定位

NSS 是 glibc 内部的一个**数据库查找框架**，覆盖的不只是主机名：

| 数据库 | 典型接口 | 常见后端 |
| --- | --- | --- |
| `passwd` | `getpwnam`、`getpwuid`、`getpwent` | `files`、`sss`、`systemd` |
| `group` | `getgrnam`、`getgrgid` | `files`、`sss` |
| `shadow` | `getspnam` | `files` |
| `hosts` | `gethostbyname`、`getaddrinfo` | `files`、`dns`、`mdns`、`myhostname`、`resolve` |
| `services` | `getservbyname` | `files` |
| `protocols` | `getprotobyname` | `files` |
| `networks`、`ethers`、`rpc` | 对应查询函数 | `files` |
| `netgroup` | `innetgr` | `files`、`nis` |
| `initgroups` | `getgrouplist` | `files`、`sss` |

NSS 的核心价值是：**调用者只面向 POSIX 接口，后端可替换**。同一条 `getpwnam("alice")` 可以在不同机器上落到本地文件、LDAP 或 systemd 动态用户。

---

## 2. nsswitch.conf 与调度

典型配置：

```text
passwd:  files sss
group:   files sss
hosts:   files mdns4_minimal [NOTFOUND=return] dns myhostname
services: files
```

语法要点：

- 冒号后是**服务顺序**；
- 方括号是**状态到动作的映射**：`[STATUS=ACTION]`；
- 状态：`SUCCESS`、`NOTFOUND`、`UNAVAIL`、`TRYAGAIN`；
- 动作：`continue`（继续下一个服务）、`return`（立即返回当前结果）、`merge`（合并结果）。

示例解读：

- `hosts: files dns`：先查 `/etc/hosts`，未命中再查 DNS。
- `[NOTFOUND=return]`：如果前一个服务明确回答"不存在"，就停止，不再问 DNS。
- `UNAVAIL=continue`：后端不可用时继续尝试下一个。

调度流程：

```plantuml
@startuml
title NSS 数据库查找流程
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
start
:读取 nsswitch.conf 中该数据库的服务链;
:选择下一个服务;
:dlopen libnss_<service>.so.2\n查找约定命名的函数;
if (模块可用?) then (否)
  :按 UNAVAIL 规则处理;
else (是)
  :调用模块的查询函数;
  :得到 SUCCESS / NOTFOUND / UNAVAIL / TRYAGAIN;
  :按 action 决定 continue / return / merge;
endif
if (还有服务且动作为 continue?) then (是)
  :选择下一个服务;
else (否)
  :返回结果或错误;
  stop
endif
@enduml
```

*图 2-1：NSS 调度是"顺序尝试 + 状态机"；每个模块只负责自己的后端，不关心其他模块。*

---

## 3. NSS 模块的形态

一个 NSS 模块通常是一个共享库：

- 文件名：`libnss_<service>.so.2`；
- 导出符号按数据库与函数命名，例如 `_nss_files_gethostbyname4_r`、`_nss_dns_gethostbyname3_r`；
- 模块通过 `dlopen` 加载，并做接口/版本检查；
- 模块之间不直接调用，全部由 glibc 调度。

常见模块：

| 模块 | 作用 |
| --- | --- |
| `files` | 读取 `/etc/passwd`、`/etc/group`、`/etc/hosts` 等 |
| `dns` | 通过 resolver 查询 DNS |
| `mdns`/`mdns4_minimal` | 组播 DNS（`.local`），常由 nss-mdns 提供 |
| `myhostname` | 返回本机主机名与地址（systemd） |
| `resolve` | 通过 systemd-resolved 查询（D-Bus/varlink 或 stub resolver） |
| `systemd` | 动态用户、容器用户等 |
| `sss` | SSSD，连接 LDAP/AD/IPA |
| `compat` | 兼容旧的 `+`/`-` 语法 |
| `nis` | 传统 NIS |

注意：NSS 模块是**受信任的本地代码**，以调用进程的权限运行；不要在不可信路径放置模块，也不要把 `nsswitch.conf` 交给非 root 修改。

---

## 4. passwd/group 查找

`getpwnam()`/`getpwuid()` 的典型路径：

1. 按 `nsswitch.conf` 选择 `passwd` 服务；
2. `files` 模块读取 `/etc/passwd`，逐行解析；
3. 未命中则交给下一个服务（如 `sss`）；
4. 结果填入 `struct passwd`。

可重入版本 `getpwnam_r()` 需要调用者提供缓冲区；缓冲区不足时返回 `ERANGE`，调用者应扩大后重试。非 `_r` 版本使用内部/线程局部缓冲区，**不适合长期保存指针**，也不保证跨调用稳定。

`getpwent()`/`setpwent()`/`endpwent()` 是遍历接口，内部维护枚举状态；多线程同时遍历同一数据库需要外部同步。

`getgrouplist()`/`initgroups()` 可能跨多个后端合并组列表，是 NSS 中少数需要 **merge** 语义的场景。

---

## 5. getaddrinfo：名字到地址

`getaddrinfo()` 是推荐的主机名解析接口，返回 `addrinfo` 链表：

```c
struct addrinfo {
    int              ai_flags;
    int              ai_family;
    int              ai_socktype;
    int              ai_protocol;
    socklen_t        ai_addrlen;
    struct sockaddr *ai_addr;
    char            *ai_canonname;
    struct addrinfo *ai_next;
};
```

典型流程：

```plantuml
@startuml
title getaddrinfo 的解析路径
skinparam defaultFontName WenQuanYi Zen Hei
skinparam defaultFontSize 12
skinparam ArrowColor #444444
participant "应用" as app
participant "getaddrinfo" as gai
participant "NSS hosts" as nss
participant "resolver / DNS" as dns

app -> gai : node, service, hints
alt node 是数字地址
  gai -> gai : 直接构造 sockaddr
else 需要名字解析
  gai -> nss : gethostbyname4_r / gethostbyname3_r
  nss -> dns : 未命中 files 时查询
  dns --> nss : A/AAAA 记录
  nss --> gai : 地址列表
end
gai -> gai : 按 hints 过滤/排序\n（AI_ADDRCONFIG、RFC 6724）
gai --> app : addrinfo 链表
@enduml
```

*图 5-1：`getaddrinfo` 先处理数字地址，再走 NSS；DNS 只是 NSS 的一个后端。*

常用 `hints.ai_flags`：

| 标志 | 作用 |
| --- | --- |
| `AI_PASSIVE` | node 为 NULL 时返回通配地址，供 `bind` 使用 |
| `AI_CANONNAME` | 返回规范主机名 |
| `AI_NUMERICHOST` | node 必须是数字地址，不做解析 |
| `AI_NUMERICSERV` | service 必须是数字端口 |
| `AI_ADDRCONFIG` | 只返回本机已配置的地址族（常见"IPv6 不返回"的原因） |
| `AI_V4MAPPED` / `AI_ALL` | 与 IPv6 配合，返回 v4-mapped 地址 |

返回值：

- 成功返回 0，链表由 `freeaddrinfo()` 释放；
- 失败返回 `EAI_*` 错误码，用 `gai_strerror()` 解释；
- `EAI_AGAIN` 表示临时失败（如 DNS 超时），`EAI_NONAME` 表示名字不存在。

`getnameinfo()` 是反向操作：把 `sockaddr` 转成主机名/服务名；它同样可能触发 NSS/DNS。

---

## 6. DNS 解析器

`nss_dns` 模块内部使用 resolver，读取 `/etc/resolv.conf`：

```text
nameserver 192.168.1.1
search example.com corp.example.com
options ndots:2 timeout:3 attempts:2 rotate
```

关键语义：

- **search 列表**：名字点数少于 `ndots` 时，先尝试拼接 search 域；`ndots:5` 会让 `www` 先尝试 `www.example.com` 等。
- **timeout/attempts**：每个 nameserver 的超时与重试次数；最坏延迟 ≈ nameserver 数 × attempts × timeout。
- **rotate**：轮询 nameserver，避免总是打第一个。
- **EDNS0**：扩展 UDP 报文大小；响应被截断（TC 标志）时改用 TCP 重试。
- **DNSSEC**：resolver 可检查 AD 位，但验证通常由本地验证器（如 unbound）完成。

resolver 接口：

| 接口 | 作用 |
| --- | --- |
| `res_init()` | 初始化 resolver 状态（通常自动完成） |
| `res_query()` | 查询指定类型/类 |
| `res_search()` | 按 search 列表查询 |
| `res_send()` | 直接发送已构造的 DNS 报文 |
| `dn_comp()`/`dn_expand()` | 域名压缩/解压 |

`resolv.conf` 变化后，glibc 会检查 mtime 并重新加载；但 `res_init()` 的显式调用在长驻进程中仍有助于确保状态更新。

---

## 7. gethostbyname：遗留接口

`gethostbyname()` 只支持 IPv4，返回 `struct hostent *`：

- 返回值指向**静态/线程局部缓冲区**，下一次调用可能覆盖；
- 错误通过 `h_errno`（`HOST_NOT_FOUND`、`TRY_AGAIN`、`NO_RECOVERY`、`NO_DATA`）报告，而不是 `errno`；
- 多线程下应使用 `gethostbyname_r()`，新代码应直接用 `getaddrinfo()`。

`gethostbyname_r()` 的调用者需要提供 `hostent`、缓冲区与 `hostent_data`，缓冲区不足返回 `ERANGE`，需要扩大重试。

---

## 8. 缓存与常见后端

| 机制 | 说明 |
| --- | --- |
| `nscd` | 传统 NSS 缓存守护进程，缓存 passwd/group/hosts/services；逐步被淘汰 |
| systemd-resolved | 提供 stub resolver（常见 `127.0.0.53`）与 `resolve` NSS 模块 |
| `nss-myhostname` | 保证本机主机名总可解析 |
| SSSD | 缓存企业目录查询，提供 `sss` 模块 |
| `systemd` 模块 | 动态用户/组、容器内用户映射 |

缓存的副作用：

- 修改 `/etc/hosts` 或用户数据库后，结果可能不会立即生效；
- `nscd -i hosts` 等命令可失效缓存；
- `systemd-resolved` 有单独的缓存与统计接口（`resolvectl`）。

---

## 9. 线程安全与安全边界

- `getaddrinfo()` 是可重入的；`freeaddrinfo()` 释放整条链表。
- `gethostbyname()` 不可重入；`getpwnam()` 的返回指针也不应长期保存。
- `setpwent()`/`getpwent()` 的枚举状态是进程级/线程局部的，取决于实现；并发遍历需要外部同步。
- NSS 模块以调用者权限运行，模块路径受信任；`AT_SECURE` 下会忽略 `LD_LIBRARY_PATH` 等变量，但 NSS 仍从系统目录加载。
- DNS 本身没有认证（除非 DNSSEC/DoT/DoH），解析结果可被中间人污染；安全敏感场景应使用可信解析器或本地验证。

---

## 10. 常见问题

| 现象 | 根因 | 排查 |
| --- | --- | --- |
| 解析很慢 | nameserver 不可达，`timeout × attempts × nameserver` 叠加 | `resolvectl status`、`dig`、检查 `resolv.conf` |
| 名字先被拼上 search 域 | `ndots` 设置导致 | 调整 `ndots` 或使用 FQDN（末尾加点） |
| `/etc/hosts` 不生效 | `nsswitch.conf` 顺序、缓存、或 `AI_NUMERICHOST` | `getent hosts`、检查 nsswitch、清缓存 |
| 不返回 IPv6 | `AI_ADDRCONFIG` 且本机无全局 IPv6 | 去掉标志或检查地址配置 |
| `EAI_AGAIN` | 临时 DNS 失败/超时 | 重试、检查网络与 resolver |
| `ERANGE` | 缓冲区不足（`_r` 接口） | 扩大缓冲区重试 |
| `getpwnam` 结果被覆盖 | 返回内部缓冲区 | 使用 `_r` 版本或立即拷贝 |
| 容器内用户解析异常 | 缺少 NSS 模块/`nsswitch.conf` | 安装模块、检查镜像配置 |

---

## 11. 小结

NSS 把"名字到对象"的查询抽象成可插拔后端：`nsswitch.conf` 决定顺序与状态机，模块决定数据来源，resolver 只是 `hosts` 数据库的一个后端。`getaddrinfo` 的复杂度不在于系统调用，而在于 NSS 调度、DNS 超时/重试、地址过滤与排序。下一篇 [09-locale-iconv](09-locale-iconv.md) 讨论另一类"数据驱动"的 libc 功能：locale 与字符集转换。
