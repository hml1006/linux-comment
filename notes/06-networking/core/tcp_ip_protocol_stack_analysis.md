# Linux 内核 TCP/IP 协议栈分析

## 目录

1. [概述](#1-概述)
2. [TCP/IP 协议栈架构](#2-tcpip-协议栈架构)
3. [TCP 核心数据结构](#3-tcp-核心数据结构)
   - 3.1 [struct tcp_sock](#31-struct-tcp_sock)
   - 3.2 [struct tcp_options_received](#32-struct-tcp_options_received)
   - 3.3 [struct tcp_congestion_ops](#33-struct-tcp_congestion_ops)
   - 3.4 [struct tcp_skb_cb](#34-struct-tcp_skb_cb)
   - 3.5 [struct tcp_request_sock](#35-struct-tcp_request_sock)
4. [TCP 连接管理](#4-tcp-连接管理)
   - 4.1 [三次握手流程](#41-三次握手流程)
   - 4.2 [四次挥手流程](#42-四次挥手流程)
   - 4.3 [连接状态转换](#43-连接状态转换)
5. [TCP 数据发送路径](#5-tcp-数据发送路径)
   - 5.1 [tcp_sendmsg 发送入口](#51-tcp_sendmsg-发送入口)
   - 5.2 [__tcp_transmit_skb 发送核心](#52-__tcp_transmit_skb-发送核心)
   - 5.3 [发送路径完整调用链](#53-发送路径完整调用链)
6. [TCP 数据接收路径](#6-tcp-数据接收路径)
   - 6.1 [tcp_v4_rcv 接收入口](#61-tcp_v4_rcv-接收入口)
   - 6.2 [tcp_v4_do_rcv 接收分派](#62-tcp_v4_do_rcv-接收分派)
   - 6.3 [tcp_rcv_established 快速路径](#63-tcp_rcv_established-快速路径)
   - 6.4 [tcp_data_queue 数据入队](#64-tcp_data_queue-数据入队)
   - 6.5 [接收路径完整调用链](#65-接收路径完整调用链)
7. [TCP 拥塞控制](#7-tcp-拥塞控制)
   - 7.1 [拥塞控制框架](#71-拥塞控制框架)
   - 7.2 [RTT 估计与拥塞窗口调整](#72-rtt-估计与拥塞窗口调整)
   - 7.3 [慢启动与拥塞避免](#73-慢启动与拥塞避免)
   - 7.4 [快速重传与快速恢复](#74-快速重传与快速恢复)
8. [TCP 定时器](#8-tcp-定时器)
   - 8.1 [重传定时器](#81-重传定时器)
   - 8.2 [延迟 ACK 定时器](#82-延迟-ack-定时器)
   - 8.3 [保活定时器](#83-保活定时器)
   - 8.4 [TLP 定时器](#84-tlp-定时器)
9. [IPv4 协议层](#9-ipv4-协议层)
   - 9.1 [IP 层接收路径](#91-ip-层接收路径)
   - 9.2 [IP 层发送路径](#92-ip-层发送路径)
10. [UDP 协议实现](#10-udp-协议实现)
    - 10.1 [UDP 核心数据结构](#101-udp-核心数据结构)
    - 10.2 [UDP 发送与接收](#102-udp-发送与接收)
11. [关键函数接口](#11-关键函数接口)
    - 11.1 [TCP 协议操作函数](#111-tcp-协议操作函数)
    - 11.2 [INET 连接操作函数](#112-inet-连接操作函数)
12. [TCP RFC 规范与 Linux 内核实现对照](#12-tcp-rfc-规范与-linux-内核实现对照)
    - 12.1 [RFC 文档全景与版本关系](#121-rfc-文档全景与版本关系)
    - 12.2 [RFC 9293 核心规范摘要](#122-rfc-9293-核心规范摘要)
    - 12.3 [连接管理实现对照](#123-连接管理实现对照)
    - 12.4 [序列号与 ISN 实现](#124-序列号与-isn-实现)
    - 12.5 [TCP 选项与窗口缩放](#125-tcp-选项与窗口缩放)
    - 12.6 [MSS、PMTU、Nagle、SWS 与延迟 ACK](#126-msspmtunaglesws-与延迟-ack)
    - 12.7 [RTO 与重传](#127-rto-与重传)
    - 12.8 [拥塞控制](#128-拥塞控制)
    - 12.9 [SACK、D-SACK 与丢包恢复](#129-sackd-sack-与丢包恢复)
    - 12.10 [时间戳、PAWS 与 RTTM](#1210-时间戳paws-与-rttm)
    - 12.11 [ECN 与 AccECN](#1211-ecn-与-accecn)
    - 12.12 [RACK-TLP](#1212-rack-tlp)
    - 12.13 [TCP Fast Open](#1213-tcp-fast-open)
    - 12.14 [安全机制与 TCP-AO](#1214-安全机制与-tcp-ao)
    - 12.15 [TCP 控制块共享](#1215-tcp-控制块共享)
    - 12.16 [RFC 要求覆盖总表](#1216-rfc-要求覆盖总表)
    - 12.17 [RFC 下载清单](#1217-rfc-下载清单)
13. [附录：关键文件列表](#13-附录关键文件列表)

---

## 1. 概述

TCP/IP 协议栈是 Linux 网络子系统的核心，实现了传输层（TCP/UDP）和网络层（IPv4/IPv6）协议。本分析基于内核源码 `net/ipv4/` 目录，涵盖 TCP 协议的状态机、数据发送/接收路径、拥塞控制、定时器管理以及 IPv4 协议层。

TCP/IP 协议栈在整体网络架构中的位置：

```
用户空间 (socket API)
    ↓
VFS Socket 层 (net/socket.c)
    ↓
Socket 核心层 (net/core/sock.c)
    ↓
协议族层 (net/ipv4/af_inet.c)  ← TCP/IP 协议栈入口
    ↓
传输层 (net/ipv4/tcp.c / udp.c)  ← TCP/UDP 协议实现
    ↓
网络层 (net/ipv4/ip_input.c / ip_output.c)  ← IP 协议实现
    ↓
邻居子系统 (net/core/neighbour.c)
    ↓
网络设备层 (net/core/dev.c)
    ↓
网卡驱动
```

---

## 2. TCP/IP 协议栈架构

TCP/IP 协议栈在内核中采用分层实现，各层通过函数调用和回调机制交互：

```
┌─────────────────────────────────────────────────────┐
│                 用户空间应用程序                       │
│    socket(AF_INET, SOCK_STREAM, 0)                  │
│    connect() / send() / recv() / close()            │
└──────────────┬──────────────────────────────────────┘
               │ 系统调用
┌──────────────▼──────────────────────────────────────┐
│          VFS Socket 层 (net/socket.c)                │
│    __sys_socket → sock_alloc → __sock_create        │
│    __sys_connect → inet_stream_connect              │
└──────────────┬──────────────────────────────────────┘
               │ proto_ops 操作向量
┌──────────────▼──────────────────────────────────────┐
│         INET 协议族层 (net/ipv4/af_inet.c)           │
│    inet_create → 绑定 inet_stream_ops + tcp_prot    │
│    inet_sendmsg → tcp_sendmsg                       │
│    inet_recvmsg → tcp_recvmsg                       │
└──────────────┬──────────────────────────────────────┘
               │ prot 操作向量
┌──────────────▼──────────────────────────────────────┐
│          TCP 传输层 (net/ipv4/tcp_*.c)               │
│    ┌───────────────┐  ┌───────────────┐             │
│    │  tcp_input.c  │  │ tcp_output.c │             │
│    │  tcp_rcv_*    │  │ tcp_sendmsg   │             │
│    │  tcp_data_*   │  │ tcp_transmit  │             │
│    └───────┬───────┘  └───────┬───────┘             │
│            │                  │                      │
│    ┌───────▼───────┐  ┌───────▼───────┐             │
│    │  tcp_timer.c  │  │ tcp_cong.c   │             │
│    │  定时器管理    │  │ 拥塞控制      │             │
│    └───────────────┘  └───────────────┘             │
└──────────────┬──────────────────────────────────────┘
               │ icsk_af_ops->queue_xmit / ip_local_deliver
┌──────────────▼──────────────────────────────────────┐
│          IP 网络层 (net/ipv4/ip_*.c)                 │
│    ip_queue_xmit → ip_local_out → ip_output         │
│    ip_rcv → ip_rcv_finish → ip_local_deliver        │
└──────────────┬──────────────────────────────────────┘
               │ netif_receive_skb / dev_queue_xmit
┌──────────────▼──────────────────────────────────────┐
│          网络设备层 (net/core/dev.c)                  │
│    __netif_receive_skb_core → 协议分派              │
│    dev_queue_xmit → __dev_xmit_skb                 │
└─────────────────────────────────────────────────────┘
```

---

## 3. TCP 核心数据结构

### 3.1 struct tcp_sock

定义在 [include/linux/tcp.h](file:///home/louis/code/linux/include/linux/tcp.h) 中，是 TCP 协议的核心结构体，继承自 `inet_connection_sock`。包含连接状态、序列号、窗口、拥塞控制、SACK 等所有 TCP 协议状态。

```c
struct tcp_sock {
    /* inet_connection_sock 必须是 tcp_sock 的第一个成员 */
    struct inet_connection_sock    inet_conn;

    /* TX 读多写少热路径缓存行 */
    __cacheline_group_begin(tcp_sock_read_tx);
    u32    max_window;      /* 从对端看到的最大窗口 */
    u32    rcv_ssthresh;    /* 当前窗口阈值 */
    u32    reordering;      /* 数据包乱序度量 */
    u32    notsent_lowat;   /* TCP_NOTSENT_LOWAT */
    u16    gso_segs;        /* 每个 GSO 包的最大段数 */
    struct sk_buff *retransmit_skb_hint; /* 重传队列提示 */
    __cacheline_group_end(tcp_sock_read_tx);

    /* TXRX 读多写少热路径缓存行 */
    __cacheline_group_begin(tcp_sock_read_txrx);
    u32    tsoffset;        /* 时间戳偏移 */
    u32    snd_wnd;         /* 期望接收的窗口 */
    u32    mss_cache;       /* 缓存的 MSS，不含 SACK */
    u32    snd_cwnd;        /* 发送拥塞窗口 */
    u32    lost_out;        /* 丢失的数据包数 */
    u32    sacked_out;      /* 被 SACK 确认的数据包数 */
    u16    tcp_header_len;  /* TCP 头部字节数 */
    u8     scaling_ratio;   /* 窗口缩放比例 */
    __cacheline_group_end(tcp_sock_read_txrx);

    /* RX 读多写少热路径缓存行 */
    __cacheline_group_begin(tcp_sock_read_rx);
    u32    copied_seq;      /* 已读数据的头部 */
    u32    snd_wl1;         /* 窗口更新序列号 */
    u32    rttvar_us;       /* RTT 方差 */
    u32    retrans_out;     /* 重传数据包数 */
    u16    advmss;          /* 通告的 MSS */
    struct rb_root out_of_order_queue; /* 乱序数据包红黑树 */
    __cacheline_group_end(tcp_sock_read_rx);

    /* TX 读写热路径缓存行 */
    __cacheline_group_begin(tcp_sock_write_tx);
    u32    write_seq;       /* 发送缓冲区中数据的尾部(+1) */
    u32    pushed_seq;      /* 最后一次推送的序列号 */
    u32    lsndtime;        /* 最后发送数据包的时间戳 */
    struct list_head tsorted_sent_queue; /* 按时间排序的已发送未 SACK 队列 */
    struct sk_buff *highest_sack;        /* 最高 SACK 的 skb */
    __cacheline_group_end(tcp_sock_write_tx);

    /* TXRX 读写热路径缓存行 */
    __cacheline_group_begin(tcp_sock_write_txrx);
    u32    rcv_nxt;         /* 期望接收的下一个序列号 */
    u32    snd_nxt;         /* 发送的下一个序列号 */
    u32    snd_una;         /* 等待 ACK 的第一个字节 */
    u32    window_clamp;    /* 通告的最大窗口 */
    u32    srtt_us;         /* 平滑 RTT (微秒 << 3) */
    u32    packets_out;     /* 已发送但未确认的数据包数 */
    u32    delivered;       /* 已递送的数据包总数 */
    u32    app_limited;     /* 应用层受限，直到 delivered 达到此值 */
    u32    rcv_wnd;         /* 当前接收窗口 */
    struct tcp_options_received rx_opt;  /* 接收到的选项 */
    __cacheline_group_end(tcp_sock_write_txrx);

    /* RX 读写热路径缓存行 */
    __cacheline_group_begin(tcp_sock_write_rx);
    u32    rcv_wup;         /* 上次窗口更新时的 rcv_nxt */
    u32    max_packets_out; /* 上次窗口中的最大 packets_out */
    struct {
        u32    rtt_us;
        u32    seq;
        u64    time;
    } rcv_rtt_est;          /* 接收端 RTT 估计 */
    __cacheline_group_end(tcp_sock_write_rx);

    /* --- 以下为慢路径字段 --- */

    /* RFC793 标准变量 */
    u32    dsack_dups;      /* DSACK 块计数 */
    struct list_head tsq_node;  /* tsq_tasklet 链表锚点 */

    /* RACK (Recent ACKnowledgment) 检测 */
    struct tcp_rack {
        u64 mstamp;         /* 发送/重传时间戳 */
        u32 rtt_us;         /* 关联 RTT */
        u32 end_seq;        /* 结束序列号 */
        u8  reo_wnd_steps;  /* 允许的乱序窗口步数 */
    } rack;

    /* 慢启动和拥塞控制 */
    u32    snd_cwnd_cnt;    /* 线性递增计数器 */
    u32    snd_cwnd_clamp;  /* snd_cwnd 上限 */
    u32    prior_cwnd;      /* 进入恢复前的 cwnd */

    /* SACK 数据 */
    struct tcp_sack_block duplicate_sack[1];  /* D-SACK 块 */
    struct tcp_sack_block selective_acks[4];  /* SACK 块 */
    struct tcp_sack_block recv_sack_cache[4]; /* SACK 缓存 */

    u32    high_seq;        /* 拥塞发送时的 snd_nxt */
    u32    retrans_stamp;   /* 最后重传的时间戳 */

    /* 定时器 */
    struct hrtimer pacing_timer;           /* 调速定时器 */
    struct hrtimer compressed_ack_timer;   /* 压缩 ACK 定时器 */

    /* TCP 快速打开 */
    struct tcp_fastopen_request *fastopen_req;
    struct request_sock __rcu *fastopen_rsk;
};
```

**关键字段说明：**

| 字段 | 说明 |
|------|------|
| `snd_una` | 最早未确认的序列号，发送窗口的左边界 |
| `snd_nxt` | 下一个要发送的序列号 |
| `rcv_nxt` | 期望接收的下一个序列号，接收窗口左边界 |
| `snd_wnd` | 对端通告的接收窗口大小 |
| `rcv_wnd` | 本端接收窗口大小 |
| `snd_cwnd` | 拥塞窗口，控制发送速率 |
| `srtt_us` | 平滑 RTT，用于 RTO 计算 |
| `packets_out` | 网络中正在传输的包数 |
| `out_of_order_queue` | 乱序数据包的红黑树根 |
| `write_seq` | 发送缓冲区中数据的尾部 |

### 3.2 struct tcp_options_received

定义在 [include/linux/tcp.h](file:///home/louis/code/linux/include/linux/tcp.h) 中，记录接收到的 TCP 选项信息。

```c
struct tcp_options_received {
    int    ts_recent_stamp;  /* 存储 ts_recent 的时间（用于老化） */
    u32    ts_recent;        /* 要回显的时间戳 */
    u32    rcv_tsval;        /* 收到的时间戳值 */
    u32    rcv_tsecr;        /* 收到的时间戳回显 */
    u16    saw_tstamp : 1,   /* 上一个包中看到 TIMESTAMP */
           tstamp_ok : 1,    /* SYN 包中看到 TIMESTAMP */
           wscale_ok : 1,    /* SYN 包中看到 Wscale */
           sack_ok : 3,      /* SYN 包中看到 SACK */
           snd_wscale : 4,   /* 发送方窗口缩放因子 */
           rcv_wscale : 4;   /* 接收方窗口缩放因子 */
    u8     num_sacks;        /* SACK 块数量 */
    u16    user_mss;         /* 用户通过 ioctl 请求的 MSS */
    u16    mss_clamp;        /* 协商的最大 MSS */
};
```

### 3.3 struct tcp_congestion_ops

定义在 [include/net/tcp.h](file:///home/louis/code/linux/include/net/tcp.h) 中，TCP 拥塞控制算法的操作接口。

```c
struct tcp_congestion_ops {
    /* 快速路径字段放在最前面以填满一个缓存行 */

    /* (a) "经典"响应：计算新的 cwnd */
    void (*cong_avoid)(struct sock *sk, u32 ack, u32 acked);

    /* (b) "自定义"响应：数据包递送时更新 cwnd 和速率 */
    void (*cong_control)(struct sock *sk, u32 ack, int flag,
                         const struct rate_sample *rs);

    /* 返回慢启动阈值（必需） */
    u32 (*ssthresh)(struct sock *sk);

    /* 状态转换前调用（可选） */
    void (*set_state)(struct sock *sk, u8 new_state);

    /* cwnd 事件发生时调用（可选） */
    void (*cwnd_event)(struct sock *sk, enum tcp_ca_event ev);

    /* ACK 到达时调用（可选） */
    void (*in_ack_event)(struct sock *sk, u32 flags);

    /* 数据包 ACK 记账（可选） */
    void (*pkts_acked)(struct sock *sk, const struct ack_sample *sample);

    /* 丢失后新 cwnd 值（必需） */
    u32 (*undo_cwnd)(struct sock *sk);

    /* 慢路径 */
    size_t (*get_info)(struct sock *sk, u32 ext, int *attr,
                       union tcp_cc_info *info);
    char name[TCP_CA_NAME_MAX];  /* 算法名称 */
    struct module *owner;
    struct list_head list;       /* 链表 */
    u32 key;                     /* 用于 bpf 查找 */
};
```

### 3.4 struct tcp_skb_cb

TCP 协议的控制块，存储在 `sk_buff->cb[]` 数组中，通过 `TCP_SKB_CB(skb)` 宏访问。

```c
#define TCP_SKB_CB(__skb)  ((struct tcp_skb_cb *)&((__skb)->cb[0]))
```

`struct tcp_skb_cb` 包含 TCP 协议处理所需的字段：
- `seq` / `end_seq`：数据包的序列号范围
- `tcp_flags`：TCP 标志位（SYN、FIN、ACK、PSH 等）
- `sacked`：SACK 状态位（如 `TCPCB_SACKED_ACKED`、`TCPCB_SACKED_RETRANS`、`TCPCB_LOST`）
- `txstamp_ack` / `sacked`：与发送时间戳和 SACK 相关的状态
- `tcp_gso_size`：GSO 段大小

### 3.5 struct tcp_request_sock

定义在 [include/linux/tcp.h](file:///home/louis/code/linux/include/linux/tcp.h) 中，用于三次握手过程中的请求 socket 结构。

```c
struct tcp_request_sock {
    struct inet_request_sock     req;        /* 继承 INET 请求 sock */
    const struct tcp_request_sock_ops *af_specific; /* AF 特定操作 */
    u64                          snt_synack; /* 首次 SYNACK 发送时间 */
    bool                         tfo_listener;
    bool                         is_mptcp;
    u32                          txhash;
    u32                          rcv_isn;    /* 接收的初始序列号 */
    u32                          snt_isn;    /* 发送的初始序列号 */
    u32                          ts_off;     /* 时间戳偏移 */
    u32                          rcv_nxt;    /* 收到的 ACK 序列号 */
    u8                           syn_tos;
    u32                          last_oow_ack_time; /* 最后 SYNACK 时间 */
};
```

---

## 4. TCP 连接管理

### 4.1 三次握手流程

```
CLOSED                              LISTEN
   |                                  |
   |  connect()                       |  accept() 阻塞等待
   |  tcp_connect()                   |
   ▼                                  ▼
SYN_SENT ── send SYN ──────────────► SYN_RCVD
   │                                  │
   │  ◄─── recv SYN+ACK ─────────────│
   │                                  │
   ▼                                  ▼
   │  tcp_rcv_synsent_state_process() │
   │  send ACK ───────────────────────┤
   │                                  │
   ▼                                  ▼
ESTABLISHED                      ESTABLISHED
```

**客户端调用链：**

```
tcp_connect()  [tcp_output.c:4296]
  │
  ├── tcp_connect_init() → 初始化序列号、窗口、MSS
  ├── tcp_send_synack() → 分配 skb，填充 TCP 选项
  ├── __tcp_transmit_skb() → 构建并发送 SYN 包
  └── inet_csk_reset_xmit_timer() → 启动 SYN 超时定时器

收到 SYN+ACK 后：
tcp_rcv_synsent_state_process()  [tcp_input.c]
  │
  ├── tcp_ack() → 处理 ACK
  ├── tcp_finish_connect() → 设置 snd_una = snd_nxt
  └── tcp_init_transfer() → 初始化拥塞控制状态

tcp_send_ack() → 发送最后的 ACK
```

**服务端调用链：**

```
tcp_v4_do_rcv(sk, skb)  [tcp_ipv4.c:1859]
  │
  ├── sk->sk_state == TCP_LISTEN
  │
  └── tcp_v4_cookie_check() → tcp_check_req()
      │
      ├── tcp_conn_request()  [tcp_input.c]
      │   ├── tcp_parse_options() → 解析 SYN 选项
      │   ├── reqsk_alloc() → 分配 request_sock
      │   ├── tcp_openreq_init_rwin() → 初始化窗口
      │   └── tcp_v4_send_synack() → 发送 SYN+ACK
      │
      └── tcp_child_process() → 处理最后的 ACK
          └── tcp_rcv_state_process() → 建立连接
```

### 4.2 四次挥手流程

```
ESTABLISHED                    ESTABLISHED
   |                               |
   |  close()                       |
   |  tcp_close() → tcp_send_fin()  |
   |  send FIN ────────────────────► |
   ▼                               ▼
FIN_WAIT1                     CLOSE_WAIT
   |                               |
   |  ◄─── recv ACK ───────────────|
   |                               |
   ▼                               ▼
FIN_WAIT2                     (继续发送数据)
   |                               |
   |  ◄─── recv FIN ───────────────┤  close()
   |                               |  tcp_send_fin()
   ▼                               ▼
TIME_WAIT ── send ACK ──────────► LAST_ACK
   │                               │
   │  (2MSL 超时)                  │  ◄─── recv ACK
   ▼                               ▼
CLOSED                         CLOSED
```

### 4.3 连接状态转换

TCP 连接状态定义在 [include/net/tcp_states.h](file:///home/louis/code/linux/include/net/tcp_states.h) 中，共 11 种状态：

```c
typedef __u8 __bitwise tcp_state_t;
enum {
    TCP_ESTABLISHED = 1,    // 连接已建立
    TCP_SYN_SENT,           // 主动连接：已发送 SYN，等待 SYN+ACK
    TCP_SYN_RECV,           // 被动连接：已收到 SYN，发送 SYN+ACK，等待 ACK
    TCP_FIN_WAIT1,          // 主动关闭：已发送 FIN，等待 ACK
    TCP_FIN_WAIT2,          // 主动关闭：已收到 FIN 的 ACK，等待 FIN
    TCP_TIME_WAIT,          // 主动关闭：收到 FIN，等待 2MSL
    TCP_CLOSE,              // 无连接状态
    TCP_CLOSE_WAIT,         // 被动关闭：收到 FIN，等待应用层 close
    TCP_LAST_ACK,           // 被动关闭：应用层 close 后发送 FIN，等待 ACK
    TCP_LISTEN,             // 等待连接请求
    TCP_CLOSING,            // 同时关闭：FIN 已发且已收，等待 ACK
};
```

#### 4.3.1 完整状态变迁图

```
                                   ┌──────────────────────────────────────────────────┐
                                   │                                                  │
                                   ▼                                                  │
 ┌───────────┐   passive open   ┌───────────┐   ┌────── recv SYN ──────┐             │
 │   CLOSED   │ ───────────────► │  LISTEN   │   │    send SYN+ACK      │             │
 └─────┬─────┘                  └───────────┘   │                      ▼             │
       │                                         │                  ┌──────────┐      │
       │  active open                            │                  │ SYN_RCVD │      │
       │  send SYN                               │                  └────┬─────┘      │
       ▼                                        │                       │            │
 ┌───────────┐   ◄──── recv SYN+ACK ────────────┘                       │            │
 │ SYN_SENT  │ ──── send ACK ────────────────┐                         │            │
 └─────┬─────┘                               │                         │            │
       │                                     │                         │            │
       │  recv SYN (同时打开)                 │                         │            │
       │  send SYN+ACK                       │                         │            │
       ▼                                     ▼                         ▼            │
 ┌───────────┐                           ┌──────────────┐                          │
 │ SYN_RCVD  │                           │ ESTABLISHED  │  ◄── recv ACK ────────────┘
 └─────┬─────┘                           └──────┬───────┘
       │                                        │
       │  recv RST                              │  close()
       │                                        │  send FIN
       ▼                                        ▼
 ┌───────────┐                           ┌──────────────┐
 │  LISTEN   │                           │  FIN_WAIT1   │
       └─────────────── recv RST ────────┘              │
                                         └──────────────┘
                                               │      │
                                    recv ACK   │      │  recv FIN
                                    (被动FIN已收)│      │  send ACK
                                               │      ▼
                                               │  ┌──────────────┐
                                               │  │  CLOSING     │
                                               │  └──────┬───────┘
                                               │         │
                                               ▼         │  recv ACK
                                         ┌──────────────┐ │
                                         │  FIN_WAIT2   │ │
                                         └──────┬───────┘ │
                                                │         │
                                    recv FIN    │         │
                                    send ACK    │         │
                                                ▼         ▼
                                          ┌──────────────────┐
                                          │   TIME_WAIT       │
                                          └────────┬─────────┘
                                                   │
                                         2MSL 超时 │
                                                   ▼
                                            ┌───────────┐
                                            │   CLOSED   │
                                            └───────────┘


 ESTABLISHED ──── recv FIN ────► ┌──────────────┐
                                 │ CLOSE_WAIT    │
                                 └──────┬───────┘
                                        │
                                        │  close()
                                        │  send FIN
                                        ▼
                                 ┌──────────────┐
                                 │  LAST_ACK     │
                                 └──────┬───────┘
                                        │
                                        │  recv ACK
                                        ▼
                                 ┌──────────────┐
                                 │   CLOSED      │
                                 └──────────────┘
```

**图例说明：**
- `CLOSED → LISTEN`：被动打开（服务器），send 无
- `CLOSED → SYN_SENT`：主动打开（客户端），send SYN
- `LISTEN → SYN_RCVD`：收到 SYN，send SYN+ACK
- `SYN_SENT → ESTABLISHED`：收到 SYN+ACK，send ACK
- `SYN_SENT → SYN_RCVD`：同时打开，收到 SYN，send SYN+ACK
- `SYN_RCVD → ESTABLISHED`：收到 ACK（三次握手完成）
- `SYN_RCVD → LISTEN`：收到 RST（连接被拒绝）
- `ESTABLISHED → FIN_WAIT1`：主动关闭，send FIN
- `ESTABLISHED → CLOSE_WAIT`：被动关闭，收到 FIN
- `FIN_WAIT1 → FIN_WAIT2`：收到 FIN 的 ACK
- `FIN_WAIT1 → CLOSING`：收到 FIN（同时关闭），send ACK
- `FIN_WAIT1 → TIME_WAIT`：收到 FIN+ACK，send ACK
- `FIN_WAIT2 → TIME_WAIT`：收到 FIN，send ACK
- `CLOSE_WAIT → LAST_ACK`：应用层 close，send FIN
- `CLOSING → TIME_WAIT`：收到 ACK
- `LAST_ACK → CLOSED`：收到 ACK
- `TIME_WAIT → CLOSED`：2MSL 超时

#### 4.3.2 状态变迁与数据包收发关系

每种状态变迁都对应特定数据包的发送或接收，下表总结了所有变迁与数据包的关系：

| 变迁 | 触发动作 | 发送包 | 接收包 | 方向 | 内核处理函数 |
|------|---------|--------|--------|------|-------------|
| CLOSED → LISTEN | 应用调用 `listen()` | — | — | 服务端 | `inet_listen()` → `tcp_set_state(sk, TCP_LISTEN)` |
| CLOSED → SYN_SENT | 应用调用 `connect()` | SYN | — | 客户端 | `tcp_connect()` → `tcp_transmit_skb()` |
| LISTEN → SYN_RCVD | 收到 SYN 包 | SYN+ACK | SYN | 服务端 | `tcp_conn_request()` → `tcp_v4_send_synack()` |
| SYN_SENT → ESTABLISHED | 收到 SYN+ACK | ACK | SYN+ACK | 客户端 | `tcp_rcv_synsent_state_process()` → `tcp_send_ack()` |
| SYN_SENT → SYN_RCVD | 收到 SYN（同时打开） | SYN+ACK | SYN | 双方 | `tcp_rcv_synsent_state_process()` → `tcp_send_synack()` |
| SYN_RCVD → ESTABLISHED | 收到 ACK | — | ACK | 服务端 | `tcp_rcv_state_process()` → `tcp_child_process()` |
| SYN_RCVD → LISTEN | 收到 RST | — | RST | 服务端 | `tcp_rcv_state_process()` → 重置到 LISTEN |
| ESTABLISHED → FIN_WAIT1 | 应用调用 `close()` | FIN | — | 主动方 | `tcp_close()` → `tcp_send_fin()` |
| ESTABLISHED → CLOSE_WAIT | 收到 FIN | ACK | FIN | 被动方 | `tcp_rcv_state_process()` → `tcp_data_queue()` |
| FIN_WAIT1 → FIN_WAIT2 | 收到 FIN 的 ACK | — | ACK | 主动方 | `tcp_rcv_state_process()` → `tcp_ack()` |
| FIN_WAIT1 → CLOSING | 收到 FIN（同时关闭） | ACK | FIN | 双方 | `tcp_rcv_state_process()` → `tcp_send_ack()` |
| FIN_WAIT1 → TIME_WAIT | 收到 FIN+ACK | ACK | FIN+ACK | 主动方 | `tcp_rcv_state_process()` → `tcp_time_wait()` |
| FIN_WAIT2 → TIME_WAIT | 收到 FIN | ACK | FIN | 主动方 | `tcp_rcv_state_process()` → `tcp_time_wait()` |
| CLOSE_WAIT → LAST_ACK | 应用调用 `close()` | FIN | — | 被动方 | `tcp_close()` → `tcp_send_fin()` |
| CLOSING → TIME_WAIT | 收到 ACK | — | ACK | 双方 | `tcp_rcv_state_process()` → `tcp_time_wait()` |
| LAST_ACK → CLOSED | 收到 ACK | — | ACK | 被动方 | `tcp_rcv_state_process()` → `tcp_done()` |
| TIME_WAIT → CLOSED | 2MSL 超时 | — | — | — | `tcp_time_wait()` → `inet_twsk_deschedule()` |
| ESTABLISHED → CLOSED | 收到 RST | — | RST | 任意 | `tcp_rcv_state_process()` → `tcp_done()` |
| SYN_RCVD → CLOSED | 收到 RST | — | RST | 服务端 | `tcp_rcv_state_process()` → `tcp_done()` |

#### 4.3.3 内核状态转换函数调用链

TCP 状态转换的核心入口函数是 [tcp_rcv_state_process()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L7170)，它通过 switch 语句分发到各子状态处理函数：

```
tcp_v4_rcv()                  ←  TCP 包接收入口
  │
  ├── __inet_lookup_skb()     ← 查找对应的 sock
  │
  └── tcp_v4_do_rcv()         ← 根据 socket 状态分派
        │
        ├── sk->sk_state == TCP_LISTEN
        │     └── tcp_v4_cookie_check() → tcp_check_req()
        │           └── tcp_conn_request() → 创建 request_sock，发 SYN+ACK
        │
        └── tcp_rcv_state_process(sk, skb)    ← 处理非 ESTABLISHED 状态
              │
              └── switch (sk->sk_state) {
                    │
                    case TCP_SYN_SENT:
                    │   └── tcp_rcv_synsent_state_process()
                    │         ├── 收到 SYN+ACK → tcp_finish_connect() → ESTABLISHED
                    │         └── 收到 SYN（同时打开）→ 发 SYN+ACK → SYN_RCVD
                    │
                    case TCP_SYN_RECV:
                    │   └── tcp_rcv_synrecv_state_process()
                    │         ├── 收到 ACK → tcp_init_transfer() → ESTABLISHED
                    │         └── 收到 RST → LISTEN
                    │
                    case TCP_FIN_WAIT1:
                    │   ├── 收到 ACK → FIN_WAIT2
                    │   ├── 收到 FIN（同时关闭）→ CLOSING
                    │   └── 收到 FIN+ACK → TIME_WAIT
                    │
                    case TCP_FIN_WAIT2:
                    │   └── 收到 FIN → TIME_WAIT
                    │
                    case TCP_CLOSE_WAIT:
                    │   └── 收到 FIN → 处理带外数据
                    │
                    case TCP_CLOSING:
                    │   └── 收到 ACK → TIME_WAIT
                    │
                    case TCP_LAST_ACK:
                    │   └── 收到 ACK → tcp_done() → CLOSED
                    │
                    case TCP_TIME_WAIT:
                    │   └── 收到 ACK → 重传 TIME_WAIT 的 ACK
                    │
                    case TCP_LISTEN:
                    │   └── 收到 SYN → tcp_conn_request()
                    │
                    default:
                    │   └── tcp_send_ack() → 发送确认
                    }

tcp_close()                   ← 应用层调用 close() 时触发
  │
  ├── tcp_send_fin()          ← 发送 FIN 包
  │
  └── tcp_set_state(sk, TCP_FIN_WAIT1)
        │
        └── 收到 ACK 后 → FIN_WAIT2
              │
              └── 收到 FIN 后 → TIME_WAIT
```

#### 4.3.4 关键数据包与状态变迁的对应关系

每个 TCP 数据包类型都会触发不同的状态变迁，内核通过 `tcp_rcv_state_process()` 中的 switch 语句统一处理：

```
SYN 包  ───► LISTEN 状态下收到 → SYN_RCVD（被动打开）
       ───► SYN_SENT 状态下收到 → SYN_RCVD（同时打开）

SYN+ACK ───► SYN_SENT 状态下收到 → ESTABLISHED（主动打开成功）

ACK 包  ───► SYN_RCVD 状态下收到 → ESTABLISHED（三次握手完成）
       ───► FIN_WAIT1 状态下收到 → FIN_WAIT2
       ───► CLOSING 状态下收到 → TIME_WAIT
       ───► LAST_ACK 状态下收到 → CLOSED

FIN 包  ───► ESTABLISHED 状态下收到 → CLOSE_WAIT（被动关闭）
       ───► FIN_WAIT1 状态下收到 → CLOSING（同时关闭）
       ───► FIN_WAIT2 状态下收到 → TIME_WAIT

RST 包  ───► SYN_RCVD 状态下收到 → LISTEN（连接被拒绝）
       ───► ESTABLISHED 状态下收到 → CLOSED（连接重置）
       ───► 任何非同步状态收到 → 释放连接
```

#### 4.3.5 特殊状态说明

**TIME_WAIT 状态（2MSL 等待）：**
- **持续时间**：2 × MSL（Maximum Segment Lifetime），通常为 60 秒
- **目的**：确保被动关闭方收到最后的 ACK（若丢失则重传 FIN）；防止旧连接数据包干扰新连接
- **内核实现**：`tcp_time_wait()` 创建 `struct inet_timewait_sock`，`tcp_twsk_destructor()` 释放

**CLOSING 状态（同时关闭）：**
- 双方同时调用 `close()`，各自发送 FIN 并收到对方的 FIN
- 此时双方都处于 CLOSING 状态，收到 ACK 后进入 TIME_WAIT
- 这是 RFC 793 定义的对称关闭场景

**状态转换验证宏：**
```c
// include/net/tcp_states.h
#define TCP_ACTION_FIN  (1 << TCP_CLOSE)  // FIN 动作掩码

// 用于快速判断状态是否可发送/接收数据的位图
enum {
    TCPF_ESTABLISHED = (1 << TCP_ESTABLISHED),
    TCPF_SYN_SENT    = (1 << TCP_SYN_SENT),
    TCPF_SYN_RECV    = (1 << TCP_SYN_RECV),
    TCPF_FIN_WAIT1   = (1 << TCP_FIN_WAIT1),
    TCPF_FIN_WAIT2   = (1 << TCP_FIN_WAIT2),
    TCPF_TIME_WAIT   = (1 << TCP_TIME_WAIT),
    TCPF_CLOSE       = (1 << TCP_CLOSE),
    TCPF_CLOSE_WAIT  = (1 << TCP_CLOSE_WAIT),
    TCPF_LAST_ACK    = (1 << TCP_LAST_ACK),
    TCPF_LISTEN      = (1 << TCP_LISTEN),
    TCPF_CLOSING     = (1 << TCP_CLOSING),
};
```

---

## 5. TCP 数据发送路径

### 5.1 tcp_sendmsg 发送入口

定义在 [net/ipv4/tcp.c](file:///home/louis/code/linux/net/ipv4/tcp.c) 中，是 TCP 发送系统调用的最终入口。

```c
int tcp_sendmsg(struct sock *sk, struct msghdr *msg, size_t size)
```

**发送流程：**

```
tcp_sendmsg()
  │
  ├── tcp_sendmsg_locked()  [tcp.c]
  │   │
  │   └── while (msg_data_left(msg)) 循环
  │       │
  │       ├── sk_stream_alloc_skb() → 分配 skb
  │       │
  │       ├── skb_add_data_nocache() → 从用户空间拷贝数据
  │       │
  │       └── tcp_push() → 决定是否立即发送
  │           │
  │           ├── __tcp_push_pending_frames()
  │           │   │
  │           │   └── tcp_write_xmit()  [tcp_output.c]
  │           │       │
  │           │       ├── while (true) 循环发送
  │           │       │   │
  │           │       │   ├── tcp_snd_test() → 检查发送条件
  │           │       │   │   ├── 拥塞窗口检查 (cwnd)
  │           │       │   │   ├── 接收窗口检查 (snd_wnd)
  │           │       │   │   └── Nagle 算法检查
  │           │       │   │
  │           │       │   ├── tcp_mss_split_point() → TSO 分段
  │           │       │   │
  │           │       │   ├── __tcp_transmit_skb() → 发送单个 skb
  │           │       │   │
  │           │       │   └── tcp_event_new_data_sent() → 更新状态
  │           │       │
  │           │       └── tcp_cwnd_validate() → 验证 cwnd 限制
  │           │
  │           └── tcp_schedule_loss_probe() → 调度 TLP 探测
  │
  └── tcp_push_pending_frames() → 推送所有待发帧
```

### 5.2 __tcp_transmit_skb 发送核心

定义在 [net/ipv4/tcp_output.c](file:///home/louis/code/linux/net/ipv4/tcp_output.c) 中，是 TCP 数据包发送的核心函数，构建 TCP 头部并调用 IP 层发送。

```c
static int __tcp_transmit_skb(struct sock *sk, struct sk_buff *skb,
                              int clone_it, gfp_t gfp_mask, u32 rcv_nxt)
{
    struct inet_sock *inet;
    struct tcp_sock *tp;
    struct tcp_skb_cb *tcb;
    struct tcphdr *th;

    // 1. 克隆 skb（重传时）
    if (clone_it) {
        oska = skb;
        skb = skb_clone(oskb, gfp_mask);
    }

    // 2. 构建 TCP 选项
    tcp_options_size = tcp_established_options(sk, skb, &opts, &key);
    tcp_header_size = tcp_options_size + sizeof(struct tcphdr);

    // 3. 构建 TCP 头部
    __skb_push(skb, tcp_header_size);
    th = (struct tcphdr *)skb->data;
    th->source  = inet->inet_sport;
    th->dest    = inet->inet_dport;
    th->seq     = htonl(tcb->seq);
    th->ack_seq = htonl(rcv_nxt);
    th->window  = htons(tcp_select_window(sk));

    // 4. 写入 TCP 选项
    tcp_options_write(th, tp, NULL, &opts, &key);

    // 5. 计算校验和
    INDIRECT_CALL_INET(icsk->icsk_af_ops->send_check,
                       tcp_v6_send_check, tcp_v4_send_check, sk, skb);

    // 6. 调用 IP 层发送
    err = INDIRECT_CALL_INET(icsk->icsk_af_ops->queue_xmit,
                             inet6_csk_xmit, ip_queue_xmit,
                             sk, skb, &inet->cork.fl);
    return err;
}
```

### 5.3 发送路径完整调用链

```
用户空间: write() / send() / sendmsg()
    │
    ▼
系统调用: __sys_sendto() → sock_sendmsg()
    │
    ▼
VFS: sock_write_iter() → __sock_sendmsg()
    │
    ▼
proto_ops: inet_sendmsg() → tcp_sendmsg()
    │
    ▼
TCP: tcp_sendmsg_locked() → tcp_push()
    │
    ▼
TCP: __tcp_push_pending_frames() → tcp_write_xmit()
    │
    ▼
TCP: __tcp_transmit_skb() → 构建 TCP 头部
    │
    ▼
INET: icsk_af_ops->queue_xmit → ip_queue_xmit()  [net/ipv4/ip_output.c]
    │
    ▼
IP: ip_local_out() → __ip_local_out() → dst_output()
    │
    ▼
IP: ip_output() → dev_queue_xmit()  [net/core/dev.c]
    │
    ▼
设备层: __dev_queue_xmit() → dev_hard_start_xmit()
    │
    ▼
驱动: e1000_xmit_frame() → 写入硬件 TX 描述符
```

---

## 6. TCP 数据接收路径

### 6.1 tcp_v4_rcv 接收入口

定义在 [net/ipv4/tcp_ipv4.c](file:///home/louis/code/linux/net/ipv4/tcp_ipv4.c) 中，是 TCP 数据包从 IP 层递送后的入口函数。

```c
int tcp_v4_rcv(struct sk_buff *skb)
{
    struct net *net = dev_net_rcu(skb->dev);
    const struct iphdr *iph;
    const struct tcphdr *th;
    struct sock *sk = NULL;
    bool refcounted;
    int ret;

    // 1. 基本校验
    if (skb->pkt_type != PACKET_HOST)
        goto discard_it;
    __TCP_INC_STATS(net, TCP_MIB_INSEGS);

    // 2. 校验 TCP 头部长度
    if (!pskb_may_pull(skb, sizeof(struct tcphdr)))
        goto discard_it;
    th = (const struct tcphdr *)skb->data;
    if (unlikely(th->doff < sizeof(struct tcphdr) / 4))
        goto bad_packet;

    // 3. 校验和检查
    if (skb_checksum_init(skb, IPPROTO_TCP, inet_compute_pseudo))
        goto csum_error;

    // 4. 查找 socket
lookup:
    sk = __inet_lookup_skb(skb, __tcp_hdrlen(th), th->source,
                           th->dest, sdif, &refcounted);
    if (!sk)
        goto no_tcp_socket;  // 无对应 socket，发送 RST

    // 5. 处理 TIME_WAIT 状态
    if (sk->sk_state == TCP_TIME_WAIT)
        goto do_time_wait;

    // 6. 处理 TCP_NEW_SYN_RECV 状态
    if (sk->sk_state == TCP_NEW_SYN_RECV) {
        // 从 request_sock 获取 listener
        // 调用 tcp_check_req() 完成握手
    }

    // 7. 安全检查（防火墙、min_ttl、xfrm）
process:
    if (tcp_filter(sk, skb, &drop_reason))
        goto discard_and_relse;

    // 8. 填充 TCP 控制块
    tcp_v4_fill_cb(skb, iph, th);

    // 9. 分派处理
    if (sk->sk_state == TCP_LISTEN) {
        ret = tcp_v4_do_rcv(sk, skb);  // 监听 socket 处理
    } else {
        bh_lock_sock_nested(sk);
        if (!sock_owned_by_user(sk)) {
            ret = tcp_v4_do_rcv(sk, skb);  // 快速路径
        } else {
            tcp_add_backlog(sk, skb, &drop_reason);  // backlog 排队
        }
        bh_unlock_sock(sk);
    }
    return 0;
}
```

### 6.2 tcp_v4_do_rcv 接收分派

定义在 [net/ipv4/tcp_ipv4.c](file:///home/louis/code/linux/net/ipv4/tcp_ipv4.c) 中，根据 socket 状态分派到不同的处理路径。

```c
int tcp_v4_do_rcv(struct sock *sk, struct sk_buff *skb)
{
    if (sk->sk_state == TCP_ESTABLISHED) {
        /* 快速路径：已建立连接 */
        tcp_rcv_established(sk, skb);
        return 0;
    }

    // 校验和检查
    if (tcp_checksum_complete(skb))
        goto csum_err;

    if (sk->sk_state == TCP_LISTEN) {
        // 处理 SYN 包，创建新连接
        struct sock *nsk = tcp_v4_cookie_check(sk, skb);
        if (nsk != sk) {
            reason = tcp_child_process(sk, nsk, skb);
        }
    } else {
        // 其他状态（SYN_SENT, CLOSE_WAIT, FIN_WAIT 等）
        reason = tcp_rcv_state_process(sk, skb);
    }
    return 0;
}
```

### 6.3 tcp_rcv_established 快速路径

定义在 [net/ipv4/tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) 中，是 TCP 快速路径处理函数，采用 Van Jacobson 头部预测算法。

```c
void tcp_rcv_established(struct sock *sk, struct sk_buff *skb)
{
    struct tcp_sock *tp = tcp_sk(sk);
    const struct tcphdr *th = (const struct tcphdr *)skb->data;
    unsigned int len = skb->len;

    // 头部预测检查
    if ((tcp_flag_word(th) & TCP_HP_BITS) == tp->pred_flags &&
        TCP_SKB_CB(skb)->seq == tp->rcv_nxt &&
        !after(TCP_SKB_CB(skb)->ack_seq, tp->snd_nxt)) {

        /* 快速路径：头部预测命中 */
        if (len <= tcp_header_len) {
            // 纯 ACK 包
            tcp_ack(sk, skb, flag);
            __kfree_skb(skb);
            tcp_data_snd_check(sk);
            return;
        } else {
            /* 数据包 */
            if (tcp_header_len == sizeof(struct tcphdr) + TCPOLEN_TSTAMP_ALIGNED) {
                // 时间戳检查
                if (!tcp_parse_aligned_timestamp(tp, th))
                    goto slow_path;
            }
            // 直接接收数据
            tcp_data_queue(sk, skb);
        }
    } else {
slow_path:
        /* 慢速路径：头部预测失败 */
        tcp_ack(sk, skb, FLAG_SLOWPATH);
        tcp_data_queue(sk, skb);
    }
}
```

### 6.4 tcp_data_queue 数据入队

定义在 [net/ipv4/tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) 中，处理数据包的入队和重组。

```c
static void tcp_data_queue(struct sock *sk, struct sk_buff *skb)
{
    struct tcp_sock *tp = tcp_sk(sk);

    if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt) {
        /* 有序数据：直接入队 */
        if (tcp_try_rmem_schedule(sk, skb, skb->truesize)) {
            // 内存不足，触发零窗口通告
            inet_csk(sk)->icsk_ack.pending |= (ICSK_ACK_NOMEM | ICSK_ACK_NOW);
            return;
        }

        eaten = tcp_queue_rcv(sk, skb, &fragstolen);
        if (TCP_SKB_CB(skb)->tcp_flags & TCPHDR_FIN)
            tcp_fin(sk);  // 处理 FIN 标志

        // 处理乱序队列中的新数据
        if (!RB_EMPTY_ROOT(&tp->out_of_order_queue)) {
            tcp_ofo_queue(sk);
        }
    } else if (after(TCP_SKB_CB(skb)->seq, tp->rcv_nxt)) {
        /* 乱序数据：插入乱序红黑树 */
        tcp_data_queue_ofo(sk, skb);
    } else {
        /* 重复包或窗口外数据 */
        tcp_data_queue_ofo(sk, skb);  // 或直接丢弃
    }
}
```

### 6.5 接收路径完整调用链

```
网卡硬件 → DMA 写入 RX 环
    │
    ▼
e1000_intr() → napi_schedule() → e1000_clean()  [中断处理]
    │
    ▼
e1000_clean_rx_irq() → e1000_receive_skb() → napi_gro_receive()
    │
    ▼
GRO 处理 → netif_receive_skb()  [net/core/dev.c]
    │
    ▼
__netif_receive_skb_core() → ip_rcv()  [协议分派]
    │
    ▼
ip_rcv_finish() → ip_local_deliver() → ip_local_deliver_finish()
    │
    ▼
tcp_v4_rcv()  [net/ipv4/tcp_ipv4.c:2147]
    │
    ├── __inet_lookup_skb() → 查找 socket
    ├── tcp_filter() → BPF 过滤
    │
    ▼
tcp_v4_do_rcv()  [tcp_ipv4.c:1859]
    │
    ├── [ESTABLISHED] → tcp_rcv_established()  [tcp_input.c:6519]
    │   │
    │   ├── 头部预测命中 → 快速路径
    │   │   ├── 纯 ACK → tcp_ack() → tcp_data_snd_check()
    │   │   └── 数据包 → tcp_data_queue()
    │   │
    │   └── 头部预测未命中 → 慢速路径
    │       ├── tcp_ack() with FLAG_SLOWPATH
    │       └── tcp_data_queue()
    │
    ├── [LISTEN] → tcp_v4_cookie_check() → tcp_check_req()
    │
    └── [其他状态] → tcp_rcv_state_process()
        │
        ├── SYN_SENT → tcp_rcv_synsent_state_process()
        ├── FIN_WAIT1 → tcp_rcv_state_process()
        ├── CLOSE_WAIT → tcp_rcv_state_process()
        └── LAST_ACK → tcp_rcv_state_process()
```

---

## 7. TCP 拥塞控制

### 7.1 拥塞控制框架

TCP 拥塞控制通过可插拔的 `tcp_congestion_ops` 结构实现。内核提供多种算法：
- **CUBIC**：默认算法，适合高带宽长距离网络
- **BBR**：基于瓶颈带宽和 RTT 的模型
- **Reno**：传统算法
- **DCTCP**：数据中心 TCP

**拥塞控制状态机：**

```
    ┌──────────────────────────────────────────────────┐
    │                                                   │
    ▼                                                   │
  Open ──(丢包/ECN)──► Disorder ──(3个重复ACK)──► Recovery
    ▲                                                   │
    │                                                   │
    └───────────────────(恢复完成)───────────────────────┘
                                                         │
    Loss ────(RTO超时)───────────────────────────────────┘
```

**拥塞状态定义：**

```c
enum tcp_ca_state {
    TCP_CA_Open     = 0,  // 正常状态
    TCP_CA_Disorder = 1,  // 乱序（可能丢包）
    TCP_CA_CWR      = 2,  // 拥塞窗口缩减
    TCP_CA_Recovery = 3,  // 快速恢复
    TCP_CA_Loss     = 4,  // 超时恢复
};
```

### 7.2 RTT 估计与拥塞窗口调整

RTT 估计由 `tcp_ack()` 处理过程中调用 `tcp_rcv_rtt_measure_ts()` 更新：

```c
// tcp_input.c 中的 RTT 采样
// srtt_us = 平滑 RTT (微秒 << 3)
// mdev_us = 平均偏差
// rttvar_us = RTT 方差

// RTO 计算：RTO = srtt + max(G, 4 * rttvar)
// 其中 G 是时钟粒度
```

### 7.3 慢启动与拥塞避免

**慢启动阶段：**
- 每收到一个 ACK，`snd_cwnd` 增加 1 个 MSS
- 指数增长，直到达到 `snd_ssthresh`

**拥塞避免阶段：**
- CUBIC：使用三次函数模型，在丢包附近保持保守，在带宽探测时积极增长
- 每收到一个 ACK，`snd_cwnd` 增加 `MSS * (MSS / cwnd)` (Reno 风格)

### 7.4 快速重传与快速恢复

当收到 3 个重复 ACK 时触发快速重传：

```
tcp_ack() → tcp_fastretrans_alert()
  │
  ├── tcp_time_to_recover() → 判断是否进入恢复
  │
  ├── tcp_enter_recovery() → 进入 Recovery 状态
  │   ├── ssthresh = cwnd / 2
  │   ├── cwnd = ssthresh + 3  (Reno 风格)
  │   └── tcp_reset_reno_sack() → 重置 SACK 计数
  │
  ├── tcp_retransmit_skb() → 重传丢失的数据包
  │
  └── tcp_try_undo_recovery() → 退出恢复
```

---

## 8. TCP 定时器

### 8.1 重传定时器

定义在 `inet_connection_sock->icsk_retransmit_timer`，使用 `tcp_write_timer()` 处理。

- RTO 计算：`RTO = srtt + max(G, 4*rttvar)`；超时后指数退避 `RTO <<= backoff`，上限 `tcp_rto_max`（默认 120s），最小 `TCP_RTO_MIN`（默认 200ms）
- 达到 `tcp_retries1` 时通知 IP 层更新路由
- 达到 `tcp_retries2` 时断开连接
- 与 RFC 6298 的详细对照见 12.7 节

### 8.2 延迟 ACK 定时器

定义在 `inet_connection_sock->icsk_delack_timer`，使用 `tcp_delack_timer()` 处理。

- 默认延迟 40ms 发送 ACK
- 收到第二个数据包时立即发送 ACK (pingpong 模式)
- 定时器到期时强制发送 ACK

### 8.3 保活定时器

定义在 `sock->sk_timer`，使用 `tcp_keepalive_timer()` 处理。

- `tcp_keepalive_time` (默认 7200s) 无数据后启动
- `tcp_keepalive_intvl` (默认 75s) 探测间隔
- `tcp_keepalive_probes` (默认 9) 失败后断开

### 8.4 TLP 定时器

Tail Loss Probe (TLP) 使用 `tcp_schedule_loss_probe()` 调度。

- 在发送窗口空闲时发送最后一个数据的探测包
- 通过 RACK 机制检测是否丢包

---

## 9. IPv4 协议层

### 9.1 IP 层接收路径

```
ip_rcv()  [net/ipv4/ip_input.c]
  │
  ├── skb_checksum_simple_validate() → 校验和检查
  ├── ip_rcv_finish_core() → 路由查找
  └── ip_rcv_finish()
      │
      ├── dst_input(skb) → ip_local_deliver()
      │   │
      │   └── ip_local_deliver_finish()
      │       │
      │       ├── ip_protocol_deliver_rcu() → 按协议分派
      │       │   ├── IPPROTO_TCP → tcp_v4_rcv()
      │       │   ├── IPPROTO_UDP → udp_rcv()
      │       │   └── IPPROTO_ICMP → icmp_rcv()
      │       │
      │       └── RAW socket 递送
      │
      └── ip_forward() → 转发
```

### 9.2 IP 层发送路径

```
ip_queue_xmit()  [net/ipv4/ip_output.c]
  │
  ├── ip_local_out() → __ip_local_out()
  │   │
  │   └── dst_output() → ip_output()
  │       │
  │       └── ip_finish_output()
  │           │
  │           ├── ip_finish_output2() → 邻居子系统
  │           │   └── neigh_output() → dev_queue_xmit()
  │           │
  │           └── ip_fragment() → 分片（如果需要）
  │
  └── 路由缓存更新
```

---

## 10. UDP 协议实现

### 10.1 UDP 核心数据结构

UDP 使用 `struct udp_sock` (定义在 `include/linux/udp.h`)，继承自 `struct inet_sock`。

```c
struct udp_sock {
    struct inet_sock    inet;          /* 继承 INET sock */
    int                 pending;       /* 待发送的任何帧 */
    __u8                corkflag;      /* UDP_CORK 标志 */
    __u8                encap_type;    /* 封装类型 */
    __u16               len;           /* 总长度 */
    // ... 其他字段
};
```

### 10.2 UDP 发送与接收

**发送：** `udp_sendmsg()` → `udp_push_pending_frames()`
**接收：** `udp_rcv()` → `__udp4_lib_rcv()` → `udp_queue_rcv_skb()`

---

## 11. 关键函数接口

### 11.1 TCP 协议操作函数

定义在 `net/ipv4/tcp_ipv4.c` 中的 `tcp_prot` 结构：

```c
struct proto tcp_prot = {
    .name           = "TCP",
    .owner          = THIS_MODULE,
    .close          = tcp_close,
    .connect        = tcp_v4_connect,
    .disconnect     = tcp_disconnect,
    .accept         = inet_csk_accept,
    .ioctl          = tcp_ioctl,
    .init           = tcp_v4_init_sock,
    .destroy        = tcp_v4_destroy_sock,
    .shutdown       = tcp_shutdown,
    .setsockopt     = tcp_setsockopt,
    .getsockopt     = tcp_getsockopt,
    .keepalive      = tcp_set_keepalive,
    .recvmsg        = tcp_recvmsg,
    .sendmsg        = tcp_sendmsg,
    .splice_read    = tcp_splice_read,
    .read_sock      = tcp_read_sock,
    .read_skb       = tcp_read_skb,
    .sendpage       = tcp_sendpage,
    .backlog_rcv    = tcp_v4_do_rcv,
    .release_cb     = tcp_release_cb,
    .hash           = inet_hash,
    .unhash         = inet_unhash,
    .get_port       = inet_csk_get_port,
    // ... 其他字段
};
```

### 11.2 INET 连接操作函数

定义在 `net/ipv4/af_inet.c` 中的 `inet_stream_ops` 结构：

```c
const struct proto_ops inet_stream_ops = {
    .family     = PF_INET,
    .owner      = THIS_MODULE,
    .release    = inet_release,          // close 系统调用
    .bind       = inet_bind,             // bind 系统调用
    .connect    = inet_stream_connect,   // connect 系统调用
    .accept     = inet_accept,           // accept 系统调用
    .listen     = inet_listen,           // listen 系统调用
    .poll       = tcp_poll,              // poll/select/epoll
    .sendmsg    = inet_sendmsg,          // send/sendto/sendmsg
    .recvmsg    = inet_recvmsg,          // recv/recvfrom/recvmsg
    .mmap       = tcp_mmap,              // mmap 零拷贝
    .splice_read = tcp_splice_read,      // splice 零拷贝
};
```

---

## 12. TCP RFC 规范与 Linux 内核实现对照

本章以 RFC Editor 在 2026-12-04 发布的 RFC 索引为准，梳理当前有效的 TCP 协议标准文档，并逐项对照本内核源码树（Linux 7.2.0）的实现。截至该索引快照：

- **TCP 基础规范**为 RFC 9293（2022-08，Internet Standard，STD 7），取代 RFC 793、879、2873、6093、6429、6528、6691，并更新 RFC 1011、1122、5961。
- **最新的 TCP 协议扩展**为 RFC 9768（2026-04，Proposed Standard，更新 RFC 3168），定义 AccECN（Accurate ECN）反馈机制。
- 截至快照，**没有 RFC 更新 RFC 9293**；RFC 9293 已将 RFC 6528 的 ISN 安全生成要求并入 §3.4.1。
- RFC 9293 只规定互操作所需的共同基础；拥塞控制、SACK、时间戳、ECN 等由配套 RFC 定义，本章一并梳理。
- 本章配有 6 张 SVG 示意图，位于 `notes/06-networking/core/images/`，分别对应 RFC 体系、状态机、拥塞窗口、SACK、ECN/AccECN 与 RTO/RACK-TLP。

### 12.1 RFC 文档全景与版本关系

| RFC | 主题 | 发布时间 | 状态 | 取代/更新关系 | 内核对应模块 |
|-----|------|---------|------|--------------|-------------|
| [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.txt) | Transmission Control Protocol (TCP) | 2022-08 | Internet Standard (STD 7) | 取代 RFC 793/879/2873/6093/6429/6528/6691；更新 RFC 1011/1122/5961 | `net/ipv4/tcp_*.c` |
| [RFC 7323](https://www.rfc-editor.org/rfc/rfc7323.txt) | TCP Extensions for High Performance（WS/TS/PAWS/RTTM） | 2014-09 | Standards Track | 取代 RFC 1323 | [tcp_output.c](file:///home/louis/code/linux/net/ipv4/tcp_output.c)、[tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 2018](https://www.rfc-editor.org/rfc/rfc2018.txt) | TCP Selective Acknowledgment Options | 1996-10 | Standards Track | — | [tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 2883](https://www.rfc-editor.org/rfc/rfc2883.txt) | An Extension to SACK for TCP（D-SACK） | 2000-07 | Standards Track | — | [tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 6675](https://www.rfc-editor.org/rfc/rfc6675.txt) | SACK-based Loss Recovery for TCP | 2012-08 | Standards Track | 取代 RFC 3517 | [tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 6582](https://www.rfc-editor.org/rfc/rfc6582.txt) | The NewReno Modification | 2012-04 | Standards Track | 取代 RFC 3782 | [tcp_recovery.c](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c) |
| [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681.txt) | TCP Congestion Control | 2009-09 | Standards Track | 取代 RFC 2581 | [tcp_cong.c](file:///home/louis/code/linux/net/ipv4/tcp_cong.c) |
| [RFC 6298](https://www.rfc-editor.org/rfc/rfc6298.txt) | Computing TCP's Retransmission Timer | 2011-06 | Standards Track | 取代 RFC 2988；更新 RFC 1122 | [tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 3168](https://www.rfc-editor.org/rfc/rfc3168.txt) | The Addition of ECN to IP | 2001-09 | Standards Track | 更新 RFC 2474/2401/793；取代 RFC 2481 | [tcp_ecn.h](file:///home/louis/code/linux/include/net/tcp_ecn.h) |
| [RFC 9768](https://www.rfc-editor.org/rfc/rfc9768.txt) | More Accurate ECN Feedback in TCP（AccECN） | 2026-04 | Proposed Standard | 更新 RFC 3168 | [tcp_ecn.h](file:///home/louis/code/linux/include/net/tcp_ecn.h)、[tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 7413](https://www.rfc-editor.org/rfc/rfc7413.txt) | TCP Fast Open | 2014-12 | Experimental | — | [tcp_fastopen.c](file:///home/louis/code/linux/net/ipv4/tcp_fastopen.c) |
| [RFC 8985](https://www.rfc-editor.org/rfc/rfc8985.txt) | RACK-TLP Loss Detection | 2021-02 | Standards Track | — | [tcp_recovery.c](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c)、[tcp_output.c](file:///home/louis/code/linux/net/ipv4/tcp_output.c) |
| [RFC 9438](https://www.rfc-editor.org/rfc/rfc9438.txt) | CUBIC for Fast and Long-Distance Networks | 2023-08 | Standards Track | 取代 RFC 8312；更新 RFC 5681 | [tcp_cubic.c](file:///home/louis/code/linux/net/ipv4/tcp_cubic.c) |
| [RFC 9406](https://www.rfc-editor.org/rfc/rfc9406.txt) | HyStart++ | 2023-05 | Standards Track | — | 本内核树未实现（仅经典 HyStart） |
| [RFC 5961](https://www.rfc-editor.org/rfc/rfc5961.txt) | Improving TCP's Robustness to Blind In-Window Attacks | 2010-08 | Standards Track | 被 RFC 9293 更新 | [tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| [RFC 5925](https://www.rfc-editor.org/rfc/rfc5925.txt) | TCP Authentication Option (TCP-AO) | 2010-06 | Standards Track | 取代 RFC 2385 | [tcp_ao.c](file:///home/louis/code/linux/net/ipv4/tcp_ao.c) |
| [RFC 5926](https://www.rfc-editor.org/rfc/rfc5926.txt) | Cryptographic Algorithms for TCP-AO | 2010-06 | Standards Track | — | [tcp_ao.c](file:///home/louis/code/linux/net/ipv4/tcp_ao.c) |
| [RFC 9040](https://www.rfc-editor.org/rfc/rfc9040.txt) | TCP Control Block Interdependence | 2021-07 | Informational | 取代 RFC 2140 | [tcp_metrics.c](file:///home/louis/code/linux/net/ipv4/tcp_metrics.c) |
| [RFC 6928](https://www.rfc-editor.org/rfc/rfc6928.txt) | Increasing TCP's Initial Window | 2013-04 | Experimental | — | `TCP_INIT_CWND = 10` |
| [RFC 6528](https://www.rfc-editor.org/rfc/rfc6528.txt) | Defending against Sequence Number Attacks | 2012-02 | Standards Track（已并入 RFC 9293） | 被 RFC 9293 取代 | [secure_seq.c](file:///home/louis/code/linux/net/core/secure_seq.c) |

> 说明：RFC 9840（2025-09，Experimental，rLEDBAT）是较新的接收端驱动拥塞控制提案，本内核树未实现；RFC 9648（TCP YANG 模型）、RFC 9740（TCP 选项的 IPFIX IE）属于管理与测量模型，不属于内核协议实现范畴。

![TCP RFC 文档体系与内核实现映射](images/tcp_rfc_family.svg)

*图 12-1：TCP RFC 文档体系与内核实现映射。左侧为 RFC 9293 基础规范，右侧按主题分组；红色标注为内核尚未实现的 RFC 9406。*

### 12.2 RFC 9293 核心规范摘要

RFC 9293 的主体改写自 RFC 793 §3 "FUNCTIONAL SPECIFICATION"，并把此前分散的规范性更新合并进来。其结构可以归纳为以下几个部分。

#### 12.2.1 报文格式与选项（§3.1、§3.2）

- TCP 固定头部 20 字节，包含源/目的端口、32 位序列号、32 位确认号、Data Offset、4 位保留、8 个控制位（CWR、ECE、URG、ACK、PSH、RST、SYN、FIN）、16 位窗口、16 位校验和、16 位紧急指针。
- 保留位在发送时必须置零，接收时若未实现对应扩展则应忽略（RFC 9293 §3.1）。
- 选项区必须按 32 位对齐；强制选项只有 EOL（kind 0）、NOP（kind 1）和 MSS（kind 2）。SACK（kind 4/5）、Timestamp（kind 8）、Window Scale（kind 3）由 RFC 2018/RFC 7323 定义，属于高性能推荐选项。
- MSS 选项只能出现在 SYN 中（MUST-65）；未收到 MSS 时，IPv4 默认发送 MSS 为 536（576−40），IPv6 为 1220（1280−60）（MUST-15）。
- 紧急指针指向紧急数据之后的第一个非紧急字节（MUST-62）；RFC 9293 同时建议新应用不要使用 URG 机制（SHLD-13）。

#### 12.2.2 序列号与接收窗口（§3.4）

- 序列号空间为 0～2^32−1，所有比较必须按模 2^32 进行；SYN 和 FIN 各占用一个序列号，SEG.LEN 包含数据以及 SYN/FIN。
- 发送侧使用 `SND.UNA`（最早未确认）、`SND.NXT`（下一个待发送）；接收侧使用 `RCV.NXT`（期望的下一个序列号）和 `RCV.WND`（接收窗口）。
- 一个 ACK 是"可接受的"当且仅当 `SND.UNA < SEG.ACK =< SND.NXT`；接收窗口的可接受性则按段长和窗口是否为零分四种情况判断（RFC 9293 Table 5）。零窗口下仍必须处理 RST 和 URG 字段（MUST-66）。
- ISN 必须由"时钟"驱动生成（MUST-8），并推荐使用 `ISN = M + F(localip, localport, remoteip, remoteport, secretkey)`（SHLD-1），其中 `F()` 必须无法被外部计算（MUST-9）。RFC 6528 的 ISN 安全要求已被并入本节；Linux 用 SipHash-2-4 实现该 PRF。

#### 12.2.3 连接建立、复位与关闭（§3.5、§3.6、§3.10.7）

- 三次握手通过 SYN/SYN+ACK/ACK 交换并同步 ISN；允许在 SYN 中携带数据（TFO 即依赖此能力），也允许同时打开（双方同时发送 SYN）。
- RST 生成分三类（§3.5.2）：
  1. **CLOSED**：对任何非 RST 入段回 RST；若入段带 ACK，则 RST 的 SEQ 取入段 ACK，否则 SEQ=0、ACK=SEG.SEQ+SEG.LEN。
  2. **非同步状态**（LISTEN、SYN-SENT、SYN-RECEIVED）：收到不可接受的 ACK 时回 RST，连接状态不变。
  3. **同步状态**（ESTABLISHED、FIN-WAIT-1/2、CLOSE-WAIT、CLOSING、LAST-ACK、TIME-WAIT）：对不可接受段回空 ACK，而不是 RST。
- RST 的有效性由 SEQ 是否落在窗口内判断（§3.5.3）；RFC 5961 进一步要求：窗口外静默丢弃，窗口内但不精确等于 `RCV.NXT` 时回 challenge ACK，只有精确匹配才复位。
- 关闭连接通过 FIN 完成；主动关闭方经历 FIN-WAIT-1/FIN-WAIT-2/TIME-WAIT，被动关闭方经历 CLOSE-WAIT/LAST-ACK；双方同时关闭时进入 CLOSING。TIME-WAIT 持续 2MSL，用于保证最后的 ACK 可靠到达并防止旧连接报文干扰新连接。

#### 12.2.4 分段、MSS 与 PMTU（§3.7）

- 有效发送 MSS 取"对端通告的 MSS"与"IP 层允许的最大传输尺寸"的较小值，并扣除 TCP/IP 选项长度（MUST-16）。
- MSS 选项的值应等于有效 MTU 减去固定 IP/TCP 头，不考虑选项；因此带选项的报文必须相应减少数据量（RFC 6691，已被 RFC 9293 吸收）。
- 推荐实现 PMTUD（RFC 1191/RFC 8201 的 PLPMTUD）；PMTUD 依赖 DF 位和 ICMP 差错，PLPMTUD 通过探测报文自行发现路径 MTU，对 ICMP 丢失更健壮。
- Nagle 算法（§3.7.4）：存在未确认数据时，缓存小段数据，直到收到 ACK 或能发送满 MSS；实现应提供逐连接关闭 Nagle 的手段（MUST-17，即 `TCP_NODELAY`）。
- IPv6 Jumbogram 场景下，MSS 值 65535 视为无穷大，由 PMTUD 决定实际 MSS。

#### 12.2.5 数据传输（§3.8）

- **RTO**：必须按 RFC 6298 计算，包括 Karn 算法（MUST-18）。
- **拥塞控制**：必须实现慢启动、拥塞避免和 RTO 指数退避（MUST-19）；RFC 5681 和 RFC 6298 是当前 Standards Track 基础；可替换算法必须符合 RFC 2914/RFC 5033/RFC 8961 的约束（MAY-18）。ECN 为 SHOULD（SHLD-8，RFC 3168）。
- **连接失败**：R1 阈值（至少 3 次重传）用于向 IP 层报告网关可能失效；R2 阈值（至少 100 秒）用于关闭连接；SYN 的 R2 必须至少 3 分钟（MUST-20～MUST-23）。应用必须能设置 R2（MUST-21）。
- **Keepalive**：MAY；默认必须关闭（MUST-25），逐连接可开关（MUST-24）；仅在无未确认数据且长时间无收包时发送（MUST-26）；间隔可配置且默认不小于 2 小时（MUST-27/28）；不能因单个探测无响应就判定连接死亡（MUST-29）。
- **紧急数据**：必须支持 URG 指针（MUST-30），指针指向紧急数据之后的第一个字节（MUST-62）；新应用 SHOULD NOT 使用（SHLD-13）。
- **窗口管理**（§3.8.6）：
  - 接收方 SHOULD NOT 收缩窗口（SHLD-14），发送方 MUST 能容忍窗口收缩（MUST-34）。
  - 必须支持零窗口探测（MUST-36）；接收方可以无限期保持零窗口（MAY-8），发送方在收到探测 ACK 时必须允许连接保持（MUST-37）。
  - 发送方和接收方都必须实现 SWS（Silly Window Syndrome）避免算法（MUST-38/MUST-39）。
  - 延迟 ACK：SHOULD 实现（SHLD-18），但延迟必须小于 0.5 秒（MUST-40）；至少每两个满长段或 2×RMSS 字节确认一次（SHLD-19）；乱序段、填洞段应立即 ACK。

#### 12.2.6 事件处理与要求汇总（§3.10、Appendix B）

- §3.10.7 按状态给出 `SEGMENT ARRIVES` 的处理顺序：LISTEN 状态先查 RST/ACK/SYN；SYN-SENT 状态先查 ACK/RST/SYN；其他状态依次做序列号检查、RST 检查、安全/优先级检查、SYN 检查、ACK 处理、FIN 处理、数据入队。
- Appendix B 汇总了全部 MUST/SHOULD/MAY 要求（如 MUST-1～MUST-69、SHLD-1～SHLD-31），可作为一致性测试的检查表。
- Linux 内核覆盖了 RFC 9293 的绝大多数 MUST 级互操作要求；已知差异（如初始窗口、最小 RTO、默认 SYN 重传时长）在 12.16 节汇总。

### 12.3 连接管理实现对照

| RFC 9293 规则 | Linux 内核实现 | 位置 |
|--------------|---------------|------|
| LISTEN 收到 SYN，创建请求块并回 SYN+ACK | `tcp_conn_request()` → `tcp_v4_send_synack()` | [tcp_input.c:7620](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L7620) |
| SYN-SENT 收到 SYN+ACK，进入 ESTABLISHED | `tcp_rcv_synsent_state_process()` | [tcp_input.c:6852](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L6852) |
| SYN-RECEIVED 收到 ACK，完成握手 | `tcp_check_req()` / `tcp_child_process()` / `tcp_rcv_state_process()` | [tcp_minisocks.c:687](file:///home/louis/code/linux/net/ipv4/tcp_minisocks.c#L687)、[tcp_minisocks.c:998](file:///home/louis/code/linux/net/ipv4/tcp_minisocks.c#L998)、[tcp_input.c:7152](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L7152) |
| 非同步状态收到不可接受 ACK，回 RST | `tcp_rcv_state_process()` 中 `tcp_ack()` 返回错误后发送 RST（LISTEN 由 `tcp_v4_do_rcv()` 处理） | [tcp_input.c:7152](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L7152) |
| 同步状态收到不可接受段，回空 ACK | `tcp_validate_incoming()` → `tcp_send_dupack()` / `tcp_send_challenge_ack()` | [tcp_input.c:6322](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L6322) |
| RST 有效性检查 | `tcp_reset_check()`；RFC 5961 扩展为精确匹配 `RCV.NXT`、FIN 后 `RCV.NXT-1` 或最高 SACK 边界 | [tcp_input.c:6310](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L6310) |
| `close()` 发送 FIN，进入 FIN-WAIT-1 | `tcp_close()` → `tcp_send_fin()` → `tcp_set_state()` | [tcp.c:3308](file:///home/louis/code/linux/net/ipv4/tcp.c#L3308)、[tcp_output.c:3801](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L3801)、[tcp.c:2960](file:///home/louis/code/linux/net/ipv4/tcp.c#L2960) |
| 收到 FIN，进入 CLOSE-WAIT 或 TIME-WAIT | `tcp_fin()` / `tcp_time_wait()` | [tcp_input.c:4926](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L4926)、[tcp_minisocks.c:326](file:///home/louis/code/linux/net/ipv4/tcp_minisocks.c#L326) |
| TIME-WAIT 持续 2MSL | `TCP_TIMEWAIT_LEN = 60s`，由 `inet_timewait_sock` 承载 | [tcp.h:140](file:///home/louis/code/linux/include/net/tcp.h#L140) |
| 同时关闭进入 CLOSING | `tcp_rcv_state_process()` 的 FIN_WAIT1 分支 | [tcp_input.c:7152](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L7152) |
| SYN/FIN 占用序列号，数据/控制统一按序列空间校验 | `tcp_sequence()` 与 `TCP_SKB_CB(skb)->seq/end_seq` | [tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) |
| 零窗口仍处理 RST 和 URG | `tcp_validate_incoming()` 先处理 RST/SYN，`tcp_urg()` 独立处理 URG | [tcp_input.c:6277](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L6277) |

Linux 在 RFC 5961 基础上做了扩展：RST 的 SEQ 除精确等于 `RCV.NXT` 外，还接受 FIN 之后的 `RCV.NXT-1` 以及最高 SACK 边界；对于窗口内的非精确匹配 RST，发送 challenge ACK：

```c
/* net/ipv4/tcp_input.c: tcp_validate_incoming() */
if (th->rst) {
    /* RFC 5961 3.2 (extend to match against (RCV.NXT - 1) after a
     * FIN and SACK too if available) */
    if (TCP_SKB_CB(skb)->seq == tp->rcv_nxt ||
        tcp_reset_check(sk, skb))
        goto reset;

    if (tcp_is_sack(tp) && tp->rx_opt.num_sacks > 0) {
        struct tcp_sack_block *sp = &tp->selective_acks[0];
        int max_sack = sp[0].end_seq;
        int this_sack;

        for (this_sack = 1; this_sack < tp->rx_opt.num_sacks; ++this_sack)
            max_sack = after(sp[this_sack].end_seq, max_sack) ?
                       sp[this_sack].end_seq : max_sack;

        if (TCP_SKB_CB(skb)->seq == max_sack)
            goto reset;
    }
    tcp_send_challenge_ack(sk, false);
    goto discard;
}
```

![TCP 状态机与 Linux 内核函数映射](images/tcp_state_kernel.svg)

*图 12-2：TCP 状态机与 Linux 内核函数映射。编号对应图例中的状态迁移和内核函数；虚线为 2MSL 超时路径。*

### 12.4 序列号与 ISN 实现

RFC 9293 §3.4.1 要求 ISN 由时钟驱动，并与四元组和密钥的伪随机函数绑定。Linux 的实现位于 [secure_seq.c](file:///home/louis/code/linux/net/core/secure_seq.c)：

```c
/* net/core/secure_seq.c */
static u32 seq_scale(u32 seq)
{
    /* RFC 793 建议 250 kHz 时钟；现代实现可用更高频率，
     * 但要保证 u32 序列号在 MSL 内重叠不超过一次。
     * Linux 选择 64 ns 时钟（周期约 274 秒）。
     */
    return seq + (ktime_get_real_ns() >> 6);
}

union tcp_seq_and_ts_off
secure_tcp_seq_and_ts_off(const struct net *net, __be32 saddr, __be32 daddr,
                          __be16 sport, __be16 dport)
{
    u32 ports = (__force u32)sport << 16 | (__force u32)dport;
    union tcp_seq_and_ts_off st;

    net_secret_init();

    st.hash64 = siphash_3u32((__force u32)saddr, (__force u32)daddr,
                             ports, &net_secret);

    if (READ_ONCE(net->ipv4.sysctl_tcp_timestamps) != 1)
        st.ts_off = 0;

    st.seq = seq_scale(st.seq);
    return st;
}
```

IPv4 请求块通过 `tcp_request_sock_ops.init_seq_and_ts_off` 回调进入该函数：

```c
/* net/ipv4/tcp_ipv4.c */
INDIRECT_CALLABLE_SCOPE union tcp_seq_and_ts_off
tcp_v4_init_seq_and_ts_off(const struct net *net, const struct sk_buff *skb)
{
    return secure_tcp_seq_and_ts_off(net,
                                     ip_hdr(skb)->daddr,
                                     ip_hdr(skb)->saddr,
                                     tcp_hdr(skb)->dest,
                                     tcp_hdr(skb)->source);
}

const struct tcp_request_sock_ops tcp_request_sock_ipv4_ops = {
    /* ... */
    .init_seq_and_ts_off = tcp_v4_init_seq_and_ts_off,
};
```

对照要点：

| RFC 要求 | Linux 实现 |
|---------|-----------|
| ISN 必须含时钟分量（MUST-8） | `seq_scale()` 使用 `ktime_get_real_ns() >> 6`，约 64 ns 粒度 |
| `F()` 必须是带密钥的 PRF，外部不可计算（MUST-9） | SipHash-2-4，密钥为 per-net `net_secret`，输入为四元组 |
| 时钟回绕周期应大于 MSL | 64 ns 时钟的 u32 回绕约 274 秒；TIME-WAIT 60 秒，满足约束 |
| 时间戳随机偏移（RFC 7323 隐私建议） | 同一 SipHash 结果同时给出 `ts_off`，`tsoffset` 用于 TSval 偏移 |
| 新连接不得复用旧连接序列号 | TIME-WAIT + 上述 ISN 生成共同保证 |

### 12.5 TCP 选项与窗口缩放

Linux 的选项解析入口为 [tcp_parse_options()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L4565)，选项构造入口为 [tcp_established_options()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L1151) 与 [tcp_options_write()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L653)。主要选项的对应关系如下：

| 选项 | Kind | RFC | Linux 处理 |
|------|------|-----|-----------|
| End of Option List | 0 | RFC 9293 | 解析时结束选项循环 |
| No-Operation | 1 | RFC 9293 | 跳过，用于对齐 |
| Maximum Segment Size | 2 | RFC 9293 | `tp->rx_opt.user_mss/mss_clamp`、`tp->advmss`、`tp->mss_cache` |
| Window Scale | 3 | RFC 7323 | `rx_opt.wscale_ok/snd_wscale/rcv_wscale`，最大 shift 14 |
| SACK Permitted | 4 | RFC 2018 | `rx_opt.sack_ok`，仅在 SYN 中协商 |
| SACK | 5 | RFC 2018/2883 | `rx_opt.num_sacks`、`selective_acks[]`、`duplicate_sack[]` |
| Timestamp | 8 | RFC 7323 | `rx_opt.saw_tstamp/tstamp_ok/ts_recent`，`tp->tsoffset` |
| TCP-MD5 | 19 | RFC 2385（被 RFC 5925 取代） | `tcp_md5sig` 兼容支持 |
| TCP-AO | 29 | RFC 5925 | `tcp_ao.c`，`OPTION_AO` |
| Fast Open Cookie | 34 | RFC 7413 | `tcp_fastopen.c`，`OPTION_FASTOPEN_COOKIE` |
| AccECN | 172/174 | RFC 9768 | `TCPOPT_ACCECN0/1`，`tp->rx_opt.accecn` |
| MPTCP | 30 | RFC 8684 | `mptcp_established_options()` |
| BPF 自定义 | — | — | `BPF_SOCK_OPS_WRITE_HDR_OPT_CB` |

**窗口缩放（RFC 7323 §2）：**

- WS 选项只能出现在 SYN/SYN+ACK 中，双方都发送才生效；shift 取值范围 0～14（`TCP_MAX_WSCALE`），Linux 在 [tcp_output.c:263](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L263) 处限制。
- 发送窗口按 `snd_wscale` 左移，接收窗口按 `rcv_wscale` 右移后再写入 16 位窗口字段。
- Linux 的 `tcp_select_window()` 负责计算通告窗口并按 `rcv_wscale` 缩放；`tp->window_clamp`、`tp->rcv_ssthresh` 共同限制窗口增长，避免 SWS。

```c
/* net/ipv4/tcp_output.c: tcp_select_window() 片段 */
new_win = __tcp_select_window(sk);
if (new_win < cur_win) {
    /* 默认不收缩已通告窗口（RFC 9293 SHLD-14） */
    if (!READ_ONCE(net->ipv4.sysctl_tcp_shrink_window) ||
        !tp->rx_opt.rcv_wscale) {
        if (new_win == 0)
            NET_INC_STATS(net, LINUX_MIB_TCPWANTZEROWINDOWADV);
        new_win = ALIGN(cur_win, 1 << tp->rx_opt.rcv_wscale);
    }
}
tp->rcv_wnd = new_win;
tp->rcv_wup = tp->rcv_nxt;

/* RFC1323 scaling applied */
new_win >>= tp->rx_opt.rcv_wscale;
```

**MSS 相关字段：**

- `tp->advmss`：本端在 SYN 中通告的 MSS，通常由出口 MTU 和路由 MTU 推导。
- `tp->mss_cache`：当前有效发送 MSS（不含 SACK 选项），由 `tcp_sync_mss()` / `tcp_current_mss()` 维护。
- `tp->rx_opt.mss_clamp`：对端通告的 MSS 上限；`tp->rx_opt.user_mss` 来自 `TCP_MAXSEG`。
- `tcp_mtu_to_mss()` / `tcp_mss_to_mtu()` 在 [tcp_output.c:2021](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L2021) 与 [tcp_output.c:2029](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L2029) 完成 MTU/MSS 换算。

### 12.6 MSS、PMTU、Nagle、SWS 与延迟 ACK

**MSS 与 PMTU：**

- Linux 在连接建立时通过 `tcp_mtu_to_mss()` / `tcp_mss_to_mtu()` 把路由 MTU 换算成 MSS，并缓存到 `tp->mss_cache`；`tcp_current_mss()` 根据当前是否带时间戳/SACK 等选项重新计算实际数据长度。
- PMTUD 由 IP 层完成（`ip_finish_output()`/分片路径与 ICMP Fragmentation Needed）；PLPMTUD 由 TCP 的 MTU 探测机制完成：
  - `tcp_mtu_probing = 0`：关闭（默认）。
  - `tcp_mtu_probing = 1`：默认关闭，检测到 ICMP 黑洞后启用。
  - `tcp_mtu_probing = 2`：始终启用，从 `tcp_base_mss` 开始探测。
  - 探测间隔由 `tcp_probe_interval` 控制，默认 10 分钟；探测阈值由 `tcp_probe_threshold` 控制。
- 这与 RFC 9293 §3.7.2 "PMTUD/PLPMTUD 强烈推荐"一致，但 Linux 默认不主动做 PLPMTUD，而是先依赖 PMTUD。

**Nagle 算法：**

Linux 在 [tcp_nagle_check()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L2234) 和 [tcp_nagle_test()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L2358) 中实现 Nagle：

- 默认开启；`TCP_NODELAY` 关闭，`TCP_CORK` 进一步聚合。
- 当存在未确认数据且当前段不是满 MSS 时，推迟发送，直到收到 ACK 或可以发送满 MSS。
- 对端通告窗口较小时，Linux 还会结合 `tcp_snd_wnd_test()` 判断是否值得发送，避免在窗口边缘发送小段。

**SWS 避免：**

- 发送侧：`tcp_snd_wnd_test()` 检查"可用窗口是否足够发送当前段"；`tcp_write_xmit()` 结合 Nagle 判定、窗口检查和 `TCP_NAGLE_PUSH`，避免在窗口边缘发送小段。
- 接收侧：`__tcp_select_window()` 使用 `tp->rcv_ssthresh`、`tp->window_clamp` 和接收缓冲区空间计算窗口；`tcp_select_window()` 默认避免收缩已通告窗口，并通过 `rcv_ssthresh` 控制窗口增长节奏，避免小增量窗口更新。
- Linux 还提供 `tcp_shrink_window` 控制是否允许窗口收缩；默认行为遵循 RFC 9293 "接收方不应收缩窗口"的建议。

**零窗口探测：**

- [tcp_probe_timer()](file:///home/louis/code/linux/net/ipv4/tcp_timer.c#L391) 处理持续零窗口场景，通过 [tcp_write_wakeup()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L4558) 发送 1 字节探测或重传。
- 内核注释明确引用 RFC 1122 4.2.2.17：接收方持续回应探测时，`icsk_probes_out` 会被 ACK 重置，连接可保持；若长期无响应，达到 `tcp_retries2`（orphan 套接字使用 `tcp_orphan_retries`）或 `TCP_USER_TIMEOUT` 后放弃。

**延迟 ACK：**

- [tcp_delack_timer()](file:///home/louis/code/linux/net/ipv4/tcp_timer.c#L363) 处理延迟 ACK；`icsk_ack.ato` 为当前 ACK 超时，`icsk_ack.quick` 为快速 ACK 配额。
- Linux 常量：`TCP_DELACK_MAX = HZ/5`（HZ=1000 时 200 ms），`TCP_DELACK_MIN = HZ/25`（HZ=1000 时 40 ms；HZ<100 时为 4 个 jiffy），均小于 RFC 9293 MUST-40 的 0.5 秒上限。
- 收到乱序段、填洞段、或者每两个满长段时，Linux 会进入 quickack 模式立即发送 ACK，符合 RFC 5681 §4.2 的建议。

### 12.7 RTO 与重传

RFC 6298 的算法要点：

```text
首次测量 R：
    SRTT   = R
    RTTVAR = R/2
    RTO    = SRTT + max(G, 4*RTTVAR)

后续测量 R'：
    RTTVAR = (1 - beta) * RTTVAR + beta * |SRTT - R'|   (beta = 1/4)
    SRTT   = (1 - alpha) * SRTT + alpha * R'             (alpha = 1/8)
    RTO    = SRTT + max(G, 4*RTTVAR)

约束：
    初始 RTO 建议 1 秒；RTO 小于 1 秒时 SHOULD 向上取整到 1 秒
    RTO 上限至少 60 秒；超时后 RTO 加倍（指数退避）
    RTT 采样必须使用 Karn 算法（重传段不采样，除非使用时间戳）
```

Linux 的实现：

```c
/* include/net/tcp.h */
static inline u32 __tcp_set_rto(const struct tcp_sock *tp)
{
    return usecs_to_jiffies((tp->srtt_us >> 3) + tp->rttvar_us);
}

/* net/ipv4/tcp_input.c: tcp_rtt_estimator() 首个样本 */
srtt = m << 3;              /* srtt_us 为微秒 << 3 的定点数 */
tp->mdev_us = m << 1;       /* mdev_us 存放 4*RTTVAR（首个样本为 2*R） */
tp->rttvar_us = max(tp->mdev_us, tcp_rto_min_us(sk));
```

其中 `rttvar_us` 存放的是 `4 * RTTVAR`，因此 `__tcp_set_rto()` 直接计算 `SRTT + 4*RTTVAR`。后续样本按 7/8、1/8 更新 SRTT，按 3/4、1/4 更新 mdev；`mdev_max_us` 和 `rttvar_us` 在每一轮 RTT 结束时调整，以抑制 RTT 下降时的方差过冲（类似 Eifel 的处理）。

| 参数 | RFC 6298 | Linux 实现 | 说明 |
|------|----------|-----------|------|
| 初始 RTO | SHOULD 1 秒 | `TCP_TIMEOUT_INIT = 1s` | 一致 |
| 最小 RTO | SHOULD 向上取整到 1 秒 | `TCP_RTO_MIN = 200ms` | 更激进；可按路由/套接字调整 |
| 最大 RTO | 至少 60 秒 | `TCP_RTO_MAX = 120s` | 满足下限 |
| 重传退避 | RTO × 2 | `icsk_backoff`，`tcp_bound_rto()` 限幅 | 一致 |
| RTT 采样 | Karn 算法 | 重传段默认不采样；带时间戳时可按 TSval/TSecr 采样 | 一致，时间戳消除歧义 |
| SYN 重传 | SYN 的 R2 至少 3 分钟（MUST-23） | `tcp_syn_retries = 6`（约 127 秒） | 默认低于 3 分钟；可用 `TCP_SYNCNT` 调高 |
| 数据重传上限 | R2 至少 100 秒 | `tcp_retries2 = 15` | 满足 |

关键函数：

- [tcp_rtt_estimator()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L1070)：SRTT/RTTVAR 更新。
- [tcp_set_rto()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L1175)：计算未退避的 RTO。
- [tcp_retransmit_timer()](file:///home/louis/code/linux/net/ipv4/tcp_timer.c#L537)：RTO 超时后的重传、退避、`tcp_retries1/2` 判定。
- [tcp_write_timer_handler()](file:///home/louis/code/linux/net/ipv4/tcp_timer.c#L697)：写定时器统一分派（重传、TLP、零窗口探测、RACK 重排序超时）；keepalive 使用独立的 `icsk_keepalive_timer`。
- `tcp_clean_rtx_queue()` 在 ACK 处理时更新 RTT 样本并清除重传标记。

RTO 与 RACK-TLP 在尾部丢包场景下的时间线对比见图 12-6。

### 12.8 拥塞控制

#### 12.8.1 RFC 5681 与 Linux Reno

RFC 5681 定义四个基本算法：

1. **慢启动**：`cwnd < ssthresh` 时，每个 ACK 使 cwnd 增加至多 1 个 SMSS，呈指数增长。
2. **拥塞避免**：`cwnd >= ssthresh` 时，每个 RTT 使 cwnd 增加约 1 个 SMSS（加性增）。
3. **快速重传**：收到 3 个重复 ACK 后立即重传丢失段。
4. **快速恢复**：`ssthresh = max(FlightSize/2, 2*SMSS)`，`cwnd = ssthresh + 3*SMSS`，每收到一个额外重复 ACK 再增加 1 个 SMSS，直到收到新 ACK 后"放气"到 ssthresh。

Linux 的 Reno 实现在 [tcp_cong.c](file:///home/louis/code/linux/net/ipv4/tcp_cong.c)：

```c
/* net/ipv4/tcp_cong.c */
__bpf_kfunc u32 tcp_slow_start(struct tcp_sock *tp, u32 acked)
{
    u32 cwnd = min(tcp_snd_cwnd(tp) + acked, tp->snd_ssthresh);

    acked -= cwnd - tcp_snd_cwnd(tp);
    tcp_snd_cwnd_set(tp, min(cwnd, tp->snd_cwnd_clamp));

    return acked;
}

__bpf_kfunc void tcp_reno_cong_avoid(struct sock *sk, u32 ack, u32 acked)
{
    struct tcp_sock *tp = tcp_sk(sk);

    if (!tcp_is_cwnd_limited(sk))
        return;

    if (tcp_in_slow_start(tp)) {
        acked = tcp_slow_start(tp, acked);
        if (!acked)
            return;
    }
    tcp_cong_avoid_ai(tp, tcp_snd_cwnd(tp), acked);
}
```

- Linux 的 `snd_cwnd` 以"包"为单位（每个包按 MSS 计），而不是字节；这使实现更高效，但语义与 RFC 的字节窗口等价。
- `tcp_slow_start()` 对 stretch ACK 做特殊处理：一次 ACK 确认 N 个段时，按 N 个段增加 cwnd，但受 `ssthresh` 和 `snd_cwnd_clamp` 限制。
- `tcp_cong_avoid_ai()` 实现加性增：每确认 `w` 个包增加 1 个包，避免浮点运算。
- `tcp_reno_ssthresh()` 返回 `max(cwnd/2, 2)`，与 RFC 5681 的乘性减一致。

**初始窗口（IW）：**

| 条件 | RFC 5681 上限 | Linux |
|------|--------------|-------|
| SMSS > 2190 | 2 个 SMSS | `TCP_INIT_CWND = 10` 个包 |
| 1095 < SMSS <= 2190 | 3 个 SMSS | 同上 |
| SMSS <= 1095 | 4 个 SMSS | 同上 |

Linux 自 3.x 起采用 RFC 6928 的 IW10（10 个 MSS），这超出了 RFC 5681 的上限，但 RFC 6928 是 Experimental 且已被广泛部署。`tcp_init_cwnd()` 位于 [tcp_input.c:1202](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L1202)。

#### 12.8.2 RFC 6582 NewReno

- NewReno 通过 `recover` 变量区分"完整 ACK"和"部分 ACK"：部分 ACK（未覆盖 recover）时重传下一个未确认段，并做部分窗口放气，避免多次进入快速恢复。
- Linux 在无 SACK 时使用 NewReno 逻辑：
  - [tcp_newreno_mark_lost()](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c#L143) 在收到足够重复 ACK 或部分 ACK 时标记丢失。
  - `tcp_fastretrans_alert()` 处理 `TCP_CA_Recovery` 状态下的部分 ACK、窗口放气和退出恢复。
- 由于 Linux 默认启用 SACK，NewReno 主要用于对端不支持 SACK 或显式关闭 SACK 的场景。

#### 12.8.3 RFC 9438 CUBIC

RFC 9438 是当前 CUBIC 的标准文档，取代 RFC 8312。核心公式：

```text
W_cubic(t) = C * (t - K)^3 + W_max

K = cbrt((W_max - cwnd_epoch) / C)
C = 0.4
beta_cubic = 0.7
```

- **Reno-friendly 区域**：同时计算 `W_est`（Reno 等效窗口），取 `max(W_cubic, W_est)`，保证在短 RTT/小 BDP 下不劣于 Reno。
- **凹区/凸区**：`cwnd < W_max` 为凹区，`cwnd > W_max` 为凸区。
- **快速收敛**：当发生拥塞且 `cwnd < W_max` 时，把 `W_max` 下调为 `cwnd * (1+beta)/2`，加速新流加入时的带宽释放。
- **超时**：RTO 后 `cwnd` 降为 1，进入慢启动；`ssthresh` 按 beta 更新。

Linux 的 CUBIC 实现在 [tcp_cubic.c](file:///home/louis/code/linux/net/ipv4/tcp_cubic.c)：

- `beta = 717/1024 ≈ 0.700`，对应 RFC 9438 的 `beta_cubic = 0.7`。
- `bic_scale = 41`、`cube_rtt_scale = 410`、`cube_factor = 2^40`，用定点数近似 `C=0.4` 的三次函数。
- `fast_convergence = 1`，默认开启快速收敛。
- `tcp_friendliness = 1`，默认开启 Reno-friendly 区域。
- `bictcp_update()` 计算 `bic_target` 和每个 ACK 的 cwnd 增量；`cubictcp_recalc_ssthresh()` 实现乘性减和 `W_max` 更新；`cubictcp_cong_avoid()` 在慢启动后调用 CUBIC 更新。

```c
/* net/ipv4/tcp_cubic.c: bictcp_update() 片段 */
t = (s32)(tcp_jiffies32 - ca->epoch_start);
t += usecs_to_jiffies(ca->delay_min);
t <<= BICTCP_HZ;
do_div(t, HZ);

if (t < ca->bic_K)        /* t - K */
    offs = ca->bic_K - t;
else
    offs = t - ca->bic_K;

delta = (cube_rtt_scale * offs * offs * offs) >> (10 + 3*BICTCP_HZ);
if (t < ca->bic_K)
    bic_target = ca->bic_origin_point - delta;
else
    bic_target = ca->bic_origin_point + delta;
```

![TCP 拥塞窗口演化](images/tcp_cc_cwnd.svg)

*图 12-3：慢启动、拥塞避免、快速恢复与 CUBIC 凹区/凸区的理想化 cwnd 演化；蓝色虚线为 Reno 对比。*

#### 12.8.4 RFC 9406 HyStart++ 与 Linux 的差距

- RFC 9406 在经典 HyStart 基础上增加 **CSS（Conservative Slow Start）** 阶段：检测到 RTT 上升后不立即退出慢启动，而是以 `cwnd + min(N, L*SMSS)/CSS_GROWTH_DIVISOR` 的速率继续增长若干轮，以确认是否真的到达拥塞点。
- Linux 7.2 的 `tcp_cubic.c` **只实现经典 HyStart**（`HYSTART_ACK_TRAIN` 和 `HYSTART_DELAY`），没有 CSS 阶段、`cssBaselineMinRtt` 和 `CSS_ROUNDS` 逻辑。因此 RFC 9406 在本内核树中属于**未实现**。
- 经典 HyStart 的调节参数：`hystart=1`、`hystart_detect=ACK_TRAIN|DELAY`、`hystart_low_window=16`、`hystart_ack_delta_us=2000`。

#### 12.8.5 内核支持的其他拥塞控制算法

| 算法 | 文件 | 说明 |
|------|------|------|
| Reno | [tcp_cong.c](file:///home/louis/code/linux/net/ipv4/tcp_cong.c) | 基础算法/回退算法 |
| CUBIC | [tcp_cubic.c](file:///home/louis/code/linux/net/ipv4/tcp_cubic.c) | 多数发行版默认 |
| BBR | [tcp_bbr.c](file:///home/louis/code/linux/net/ipv4/tcp_bbr.c) | 基于带宽/RTT 模型，非 RFC |
| DCTCP | [tcp_dctcp.c](file:///home/louis/code/linux/net/ipv4/tcp_dctcp.c) | 数据中心 ECN，RFC 8257 |
| BIC/HTCP/Vegas/Westwood 等 | `tcp_bic.c` 等 | 可插拔实验算法 |

默认算法由 `CONFIG_DEFAULT_TCP_CONG` 决定，通常为 `cubic`；可通过 `net.ipv4.tcp_congestion_control` 或 `TCP_CONGESTION` 套接字选项切换。

### 12.9 SACK、D-SACK 与丢包恢复

#### 12.9.1 RFC 2018 SACK

- SACK 选项 kind 5，格式为 `kind(1) + length(1) + n × (left_edge(4) + right_edge(4))`，最多 4 个块；带时间戳时通常只剩 3 个块。
- 接收方必须在 SYN 中先收到 SACK Permitted（kind 4）才能发送 SACK；第一个 SACK 块应包含触发该 ACK 的段，除非该段推进了累计 ACK。
- SACK 是"建议性"的：接收方可以后续丢弃已 SACK 的数据（reneging），发送方必须能处理。

Linux 实现：

- 解析/协商：`tcp_parse_options()` 设置 `tp->rx_opt.sack_ok`。
- 接收侧：`tcp_sack_extend()`、`tcp_sack_maybe_coalesce()`、`tcp_sack_new_ofo_skb()` 维护 `struct tcp_sack_block selective_acks[4]`。
- 发送侧：[tcp_sacktag_write_queue()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L2220) 遍历重传队列，标记 `TCPCB_SACKED_ACKED`、`TCPCB_LOST`、`TCPCB_SACKED_RETRANS`，并更新 `sacked_out`、`lost_out`、`retrans_out`。
- 结构体字段见 `struct tcp_sock` 的 `selective_acks[4]`、`recv_sack_cache[4]`、`duplicate_sack[1]`。

![SACK/D-SACK 记分板与丢包恢复](images/tcp_sack_scoreboard.svg)

*图 12-4：SACK/D-SACK 记分板示例。绿色为累计 ACK，蓝色为 SACK 块，红色为空洞，琥珀色为 D-SACK 重复段。*

#### 12.9.2 RFC 2883 D-SACK

- D-SACK 复用 SACK 选项：第一个块报告"重复收到的数据"，其左边界小于累计 ACK；后续块报告正常的乱序块。
- Linux 用 `tcp_check_dsack()` 识别 D-SACK，用 `tcp_dsack_set()` 在接收侧设置 `duplicate_sack`，用 `tp->dsack_dups` 统计重复块。
- D-SACK 的用途：
  - 检测虚假重传（spurious retransmit），配合 Eifel/RACK 撤销拥塞窗口。
  - 调整 RACK 的重排序窗口（`tp->rack.dsack_seen`）。
  - 判断网络是否在复制数据包。

关键函数：

- [tcp_check_dsack()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L1484)
- [tcp_dsack_set()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L5007)
- `tcp_try_undo_dsack()` 在恢复阶段根据 D-SACK 撤销拥塞窗口。

#### 12.9.3 RFC 6675 SACK 丢包恢复

RFC 6675 引入 scoreboard、`IsLost()`、`NextSeg()`、`pipe` 等概念：

- `HighACK`：最高累计确认；`HighData`：最高已发送；`HighRxt`：最高已重传；`RecoveryPoint`：恢复结束点。
- `pipe`：估计仍在网络中的字节数；仅当 `cwnd - pipe >= 1 SMSS` 时才发送/重传。
- 恢复结束时以 `RecoveryPoint` 为界，避免误清后续 SACK 信息。

Linux 的对应关系：

| RFC 6675 概念 | Linux 实现 |
|--------------|-----------|
| scoreboard | 重传队列 `sk->tcp_rtx_queue` + `TCP_SKB_CB(skb)->sacked` 标志 |
| `IsLost()` | `tcp_mark_skb_lost()`、`tcp_time_to_recover()`、`tcp_rack_detect_loss()` |
| `pipe` | `tcp_packets_in_flight()` 作为在途包估计；`tcp_is_cwnd_limited()` 控制发送 |
| `NextSeg()` | `tcp_xmit_retransmit_queue()` 选择下一个重传段 |
| `RecoveryPoint` | `tp->high_seq`、`tp->snd_una` 与 `TCP_CA_Recovery` 状态 |
| 部分 ACK | `tcp_fastretrans_alert()` 的 `FLAG_...` 分支 |

Linux 使用以 skb 为单位的记账，而不是 RFC 6675 建议的逐字节 scoreboard；RFC 允许具体数据结构自由实现，只要行为等价。

### 12.10 时间戳、PAWS 与 RTTM

RFC 7323 定义了三个相关机制：

1. **Timestamp 选项（kind 8）**：`TSval` 为发送方时间戳，`TSecr` 为回显的最近接收时间戳；SYN 中携带则全连接启用。
2. **RTTM（Round-Trip Time Measurement）**：发送方用 `TSecr` 与本地发送时间计算 RTT，避免 Karn 算法对重传段的限制。
3. **PAWS（Protection Against Wrapped Sequences）**：接收方维护 `ts_recent`，拒绝时间戳明显过旧的段，防止序列号回绕后的旧报文被误收。

Linux 实现：

- 选项构造：[tcp_established_options()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L1151) 在 `tp->rx_opt.tstamp_ok` 为真时加入 `OPTION_TS`：

  ```c
  opts->tsval = skb ? tcp_skb_timestamp_ts(tp->tcp_usec_ts, skb) +
                      tp->tsoffset : 0;
  opts->tsecr = tp->rx_opt.ts_recent;
  ```

- 选项解析：[tcp_parse_options()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L4565) 读取 `TSval/TSecr`，更新 `rx_opt.rcv_tsval/rcv_tsecr`。
- 发送时间戳偏移 `tsoffset` 在 `tcp_timestamps=1`（默认）时来自 `secure_tcp_seq_and_ts_off()` 的 SipHash 结果，使每个连接的时间戳基线随机化，降低指纹识别和盲注入风险。
- PAWS：[tcp_paws_check()](file:///home/louis/code/linux/include/net/tcp.h#L1899) 判断 `ts_recent - rcv_tsval` 是否在允许窗口内；`tcp_validate_incoming()` 在序列号检查之前先做 PAWS 检查（RFC 7323 §5.2 要求 PAWS 优先）。
- 时间戳老化：`TCP_PAWS_WRAP = INT_MAX / USEC_PER_SEC`（约 2147 秒）用于避免 32 位时间戳溢出，超过该时间后 PAWS 检查会放宽；`tcp_paws_reject()` 对 RST 段额外使用 `TCP_PAWS_MSL`（60 秒）的宽限，以兼容对端重启后的 RST 清理。
- Header Prediction：`tcp_rcv_established()`（[tcp_input.c:6500](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L6500)）使用 `tp->pred_flags` 和 `tcp_parse_aligned_timestamp()` 走快速路径，这与 RFC 7323 §5.6 的头部预测建议一致。

配置项：`tcp_timestamps` 取值 0/1/2（默认 1：启用并带随机偏移；2：启用但不加随机偏移）。

### 12.11 ECN 与 AccECN

#### 12.11.1 RFC 3168 经典 ECN

RFC 3168 在 IP 层使用 2 位 ECN 字段：

| 编码 | 名称 | 含义 |
|------|------|------|
| 00 | Not-ECT | 不支持 ECN |
| 01 | ECT(0) | 支持 ECN，通常使用 |
| 10 | ECT(1) | 支持 ECN（L4S 等使用） |
| 11 | CE | 路由器标记拥塞 |

TCP 层使用两个标志：

- **ECE（ECN-Echo）**：接收方在 ACK 中回显"收到了 CE"。
- **CWR（Congestion Window Reduced）**：发送方在减小 cwnd 后通知接收方。

协商过程：

- 发起方在 SYN 中同时置 ECE 和 CWR，表示"ECN-setup SYN"。
- 响应方在 SYN+ACK 中只置 ECE，表示"ECN-setup SYN-ACK"。
- 双方都看到 ECN-setup 后，发送方才可以在新数据包上设置 ECT；SYN/SYN+ACK 本身不得设置 ECT。
- 接收方收到 CE 后持续在 ACK 中置 ECE，直到收到发送方的 CWR。
- 发送方收到 ECE 后按一次拥塞事件处理：cwnd 减半、ssthresh 下调，并在第一个新数据包上置 CWR；每个窗口最多响应一次。Linux 的 CUBIC 按 `beta≈0.7` 缩减，而不是严格减半。
- **重传数据包不得设置 ECT**（RFC 3168 §6.1.5 MUST），以避免重传被 CE 标记后无法可靠反馈，并防止盲注入攻击。

Linux 实现位于 [tcp_ecn.h](file:///home/louis/code/linux/include/net/tcp_ecn.h)：

- `tcp_ecn_send()`（[tcp_output.c:342](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L342)）：仅对非重传的新数据设置 ECT，处理 CWR/ECE。
- `tcp_ecn_send_syn()` / `tcp_ecn_send_synack()`：协商 SYN/SYN+ACK 的 ECE/CWR。
- `tcp_ecn_rcv_syn()` / `tcp_ecn_rcv_synack()`：记录对端 ECN 能力并选择模式。
- `tcp_ecn_accept_cwr()` / `tcp_ecn_queue_cwr()`：接收 CWR、排队发送 CWR。
- `tcp_ca_needs_ecn()`：DCTCP 等算法可要求 ECN。

`tcp_ecn` sysctl 取值：

| 值 | 入连接 | 出连接 | 说明 |
|----|--------|--------|------|
| 0 | 不启用 | 不启用 | 完全关闭 |
| 1 | ECN | ECN | 经典 ECN |
| 2 | ECN | 不启用 | 默认值；接受对端发起的 ECN，但本端不主动请求 |
| 3 | AccECN | AccECN | AccECN 双向 |
| 4 | AccECN | ECN | 入 AccECN，出经典 ECN |
| 5 | AccECN | 不启用 | 入 AccECN，出不请求 |

对应常量在 [tcp_ecn.h:14](file:///home/louis/code/linux/include/net/tcp_ecn.h#L14) 定义，默认值 `sysctl_tcp_ecn = TCP_ECN_IN_ECN_OUT_NOECN`（即 2）在 [tcp_ipv4.c:3440](file:///home/louis/code/linux/net/ipv4/tcp_ipv4.c#L3440) 设置。

#### 12.11.2 RFC 9768 AccECN

RFC 9768（2026-04，更新 RFC 3168）定义 Accurate ECN：

- 在 AccECN 连接中，TCP 头的 AE/CWR/ECE 三个标志被重定义为一个 **3 位 ACE 字段**，承载 CE 包计数器的低 3 位。
- 接收方维护四个计数器：
  - `r.cep`：收到 CE 标记的包数（含无载荷控制包）。
  - `r.ceb`：CE 标记的载荷字节数。
  - `r.e1b`：ECT(1) 标记的载荷字节数。
  - `r.e0b`：ECT(0) 标记的载荷字节数。
- 发送方维护对应的四个计数器，通过 ACK 中的 ACE 字段和可选的 AccECN 选项同步。
- AccECN 选项（TCP option kind 172/174，对应 AccECN Order 0/1）可携带 24 位字节计数器，提高精度和对 ACK 丢失的韧性；即使选项被中间盒剥离，仅靠 ACE 字段也能工作。
- AccECN 不再使用 RFC 3168 的 CWR 停止机制；接收方持续回显计数器低 3 位，发送方根据增量推断。
- SYN/SYN+ACK 仍使用 RFC 3168 的协商编码；在 SYN=1 的段上 ACE 字段不按计数器解释。

![ECN 与 AccECN 交互对比](images/tcp_ecn_accecn.svg)

*图 12-5：经典 ECN 与 AccECN 的交互对比。左侧为 RFC 3168 的 ECE/CWR 单比特反馈，右侧为 RFC 9768 的 3-bit ACE 字段与可选 AccECN 选项。*

Linux 7.2 已实现 AccECN，代码分布：

- 模式与计数器定义：[tcp_ecn.h](file:///home/louis/code/linux/include/net/tcp_ecn.h)，包括 `TCP_ECN_MODE_ACCECN`、`TCP_ACCECN_OPT_*` 和 `tcp_accecn_set_ace()`；`tcp_accecn_process()` 位于 [tcp_input.c:581](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L581)。
- 接收处理：[tcp_input.c:581](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L581) `tcp_accecn_process()`，在 ACK 处理路径中更新 `received_ce`、`received_ce_pending` 和字节计数器。
- 发送处理：[tcp_output.c:356](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L356) 调用 [tcp_accecn_set_ace()](file:///home/louis/code/linux/include/net/tcp_ecn.h#L425)，并在 `tcp_established_options()` 中按 `tcp_ecn_option` 配置决定是否携带 AccECN 选项。
- 失败回退：`tp->accecn_fail_mode`、`tp->saw_accecn_opt` 记录中间盒剥离/损坏选项的情况，必要时回退到经典 ECN 或关闭 ECN。
- GSO：`SKB_GSO_TCP_ACCECN` 标识 AccECN 包，保证分段/聚合时 ACE 字段和选项正确。

```c
/* net/ipv4/tcp_output.c: tcp_ecn_send() AccECN 分支 */
if (tcp_ecn_mode_accecn(tp)) {
    if (!tcp_accecn_ace_fail_recv(tp) &&
        !tcp_accecn_ace_fail_send(tp))
        INET_ECN_xmit(sk);
    else
        INET_ECN_dontxmit(sk);
    tcp_accecn_set_ace(tp, skb, th);
    skb_shinfo(skb)->gso_type |= SKB_GSO_TCP_ACCECN;
} else {
    /* 经典 RFC 3168 ECN 处理 */
}
```

配置项：

- `tcp_ecn`：0～5，见上表；3/4/5 启用 AccECN。
- `tcp_ecn_option`：0 不发送 AccECN 选项；1 最小发送；2 每个可容纳的包都发送（默认）；3 即使回退也发送。
- `tcp_ecn_option_beacon`：控制周期性发送 AccECN 选项的间隔。

RFC 9768 是当前最新的 TCP 协议 RFC，Linux 7.2 的实现与其核心机制对应，是本内核树中"最新 RFC + 内核实现"最典型的对照点。

### 12.12 RACK-TLP（RFC 8985）

RFC 8985 定义两种互补机制：

- **RACK（Recent ACKnowledgment）**：基于时间而非重复 ACK 计数推断丢包。发送方记录每个段的最后发送时间 `xmit_ts` 和结束序列号 `end_seq`；当某个更晚发送的段被 SACK/ACK 确认后，如果较早发送的段在"最近 RTT + 重排序窗口"内仍未确认，则标记为丢失。
- **TLP（Tail Loss Probe）**：当尾部丢包导致 ACK 稀疏时，在 PTO（约 2×RTT）后发送一个探测段（新数据或重传最后一段），触发 ACK，使 RACK 能快速检测尾部丢失，避免 RTO 将 cwnd 重置为 1。

![RTO、RACK 与 TLP 的时间线对比](images/tcp_rto_rack_tlp.svg)

*图 12-6：尾部丢包场景下经典 RTO 与 RACK-TLP 的时间线对比。RTO 路径将 cwnd 重置为 1；RACK-TLP 通过探测 ACK 触发快速恢复。*

Linux 实现：

| RFC 8985 概念 | Linux 实现 |
|--------------|-----------|
| `Segment.xmit_ts/end_seq` | `tcp_skb_cb` 中的发送时间戳与 `end_seq`；`tp->tsorted_sent_queue` 按时间排序 |
| `RACK.xmit_ts/end_seq` | `tp->rack.mstamp`、`tp->rack.end_seq`、`tp->rack.rtt_us` |
| 重排序窗口 | `tcp_rack_reo_wnd()`：通常为 `min_rtt/4 * reo_wnd_steps`，上限为 `srtt` |
| RACK 丢失检测 | [tcp_rack_detect_loss()](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c#L58)、[tcp_rack_mark_lost()](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c#L95) |
| 重排序超时 | [tcp_rack_reo_timeout()](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c#L117) |
| TLP 调度 | [tcp_schedule_loss_probe()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L3099) |
| TLP 发送 | [tcp_send_loss_probe()](file:///home/louis/code/linux/net/ipv4/tcp_output.c#L3170) |
| TLP 状态 | `tp->tlp_high_seq`、`tp->tlp_retrans` |

关键代码注释直接标明 RFC 8985：

```c
/* net/ipv4/tcp_recovery.c */
/* RACK loss detection (IETF RFC8985):
 *
 * Marks a packet lost, if some packet sent later has been (s)acked.
 * ...
 * RACK: sent time delta to the latest delivered packet (time domain)
 */
```

配置项：

- `tcp_recovery`：位图；RACK 默认开启（`TCP_RACK_LOSS_DETECTION`，值为 1），`0x2` 静态重排序窗口，`0x4` 禁用 DUPACK 阈值启发式。当前内核中 RACK 是唯一支持的丢包检测算法。
- `tcp_early_retrans`：默认 3，启用 TLP；0 关闭。
- TLP 只对 SACK 连接、且不在恢复状态时生效（`tcp_schedule_loss_probe()` 的前置检查）。

### 12.13 TCP Fast Open（RFC 7413）

RFC 7413 允许在 SYN 中携带数据，减少一次 RTT：

1. 客户端首次连接时发送带空 Fast Open 选项的 SYN，请求 cookie。
2. 服务端在 SYN+ACK 中返回 cookie（MAC，绑定客户端 IP）。
3. 后续连接中，客户端在 SYN 中携带数据和 cookie。
4. 服务端校验 cookie：有效则确认 SYN+数据并尽早把数据交给应用；无效则只确认 SYN，丢弃数据，回退到普通握手。
5. 服务端可在握手完成前发送响应数据，但受拥塞控制限制。

Linux 实现：

- 客户端：[tcp_fastopen.c](file:///home/louis/code/linux/net/ipv4/tcp_fastopen.c) 处理 `MSG_FASTOPEN`；服务端：[tcp_try_fastopen()](file:///home/louis/code/linux/net/ipv4/tcp_fastopen.c#L438) 在 `tcp_conn_request()` 中校验 cookie 并创建子 socket。
- Cookie 生成：对源/目的 IP 做 SipHash-2-4，输出 64 位 cookie；密钥由 `tcp_fastopen_reset_cipher()` 管理，支持轮换。

```c
/* net/ipv4/tcp_fastopen.c: cookie 生成 */
foc->val[0] = cpu_to_le64(siphash(&iph->saddr,
                                  sizeof(iph->saddr) +
                                  sizeof(iph->daddr),
                                  key));
foc->len = TCP_FASTOPEN_COOKIE_SIZE;
```

- 配置：`net.ipv4.tcp_fastopen` 位图：
  - `0x1`：客户端启用（默认开启）。
  - `0x2`：服务端启用（默认关闭）。
  - `0x4`：客户端不等待 cookie 直接发送数据（需应用显式使用）。
  - `0x400`：对所有监听套接字启用服务端 TFO。
  - 也可用 `TCP_FASTOPEN` 套接字选项为单个 listener 设置 SYN 数据队列长度。
- 安全：cookie 绑定客户端 IP，定期轮换；服务端可限制 SYN 数据队列；重复 SYN 的数据可能被重放，应用层需具备幂等性（RFC 7413 §6.1）。

### 12.14 安全机制与 TCP-AO

#### 12.14.1 RFC 5961 盲攻击防护

RFC 5961 定义以下防护：

1. **RST 盲复位**：RST 的 SEQ 必须精确等于 `RCV.NXT` 才能复位；窗口内但不精确匹配时回 challenge ACK。
2. **SYN 盲复位**：同步状态收到 SYN 时，不论 SEQ 是否在窗口内，都回 challenge ACK，而不是直接回 RST。
3. **数据盲注入**：ACK 必须落在 `[SND.UNA - MAX.SND.WND, SND.NXT]` 范围内，否则丢弃并回 ACK。
4. **ACK 限流**：限制单位时间内发送的 challenge ACK 数量，防止被利用作为反射放大。

Linux 实现：

- [tcp_validate_incoming()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L6322) 实现 RST/SYN 检查；RST 精确匹配或 FIN 后 `RCV.NXT-1`、最高 SACK 边界时复位，窗口内但不精确匹配时回 challenge ACK，窗口外静默丢弃。
- [tcp_send_challenge_ack()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L4069) 同时受 per-socket 限流（`tp->last_oow_ack_time`）和 per-netns 限流（`tcp_challenge_ack_limit`）约束。
- [tcp_ack()](file:///home/louis/code/linux/net/ipv4/tcp_input.c#L4276) 对过旧 ACK 使用 `max_window = min(tp->max_window, tp->bytes_acked)` 做范围检查，对应 RFC 5961 §5.2。
- `tcp_challenge_ack_limit` 默认 `INT_MAX`（per-netns 不限制），但 per-socket 仍有限流；文档提示该 per-netns 限制可能引入侧信道，建议保持默认或按需开启。

#### 12.14.2 RFC 6528 与 ISN 安全

RFC 6528 的 ISN 生成要求已并入 RFC 9293 §3.4.1；Linux 用 SipHash-2-4 代替早期基于 MD5 的方案，见 12.4 节。时间戳偏移 `tsoffset` 也由同一 PRF 生成，避免攻击者通过时间戳推断序列号。

#### 12.14.3 TCP-AO（RFC 5925/RFC 5926）

TCP-AO 用更强的 MAC 取代 TCP-MD5：

- 选项 kind 29，携带 KeyID、RNextKeyID 和 MAC。
- 支持密钥轮换：发送方可在同一连接中切换密钥，接收方按 KeyID 查找。
- 提供重放保护：接收方维护序列号窗口，拒绝重复的 TCP-AO 段。
- 强制算法（RFC 5926）：HMAC-SHA-1-96、AES-128-CMAC-96；Linux 还扩展支持 HMAC-SHA256 和任意合法 MAC 长度。

Linux 实现：

- 编译选项 `CONFIG_TCP_AO`（[Kconfig:744](file:///home/louis/code/linux/net/ipv4/Kconfig#L744)）。
- 主要文件 [tcp_ao.c](file:///home/louis/code/linux/net/ipv4/tcp_ao.c)，核心入口 `tcp_ao_add_cmd()`、`tcp_ao_del_cmd()`、`tcp_ao_info_cmd()`。
- 套接字选项：`TCP_AO_ADD_KEY`、`TCP_AO_DEL_KEY`、`TCP_AO_INFO`、`TCP_AO_GET_INFO`、`TCP_AO_GET_KEYS`。
- 算法注册：`hmac(sha1)`、`hmac(sha256)`、`cmac(aes128)`；文档见 [tcp_ao.rst](file:///home/louis/code/linux/Documentation/networking/tcp_ao.rst)。
- TIME-WAIT 状态保留 AO 密钥信息（`tcp_ao_time_wait()`），以便正确处理迟到的 AO 段。
- 兼容性：`CONFIG_TCP_MD5SIG` 仍保留 RFC 2385 的 MD5 支持，但同一连接只能使用 MD5 或 AO 之一。

### 12.15 TCP 控制块共享（RFC 9040）

RFC 9040（Informational，取代 RFC 2140）定义两类 TCB 信息共享：

- **Temporal sharing（时间共享）**：用已关闭连接的 TCB 缓存初始化同一主机的新连接。
- **Ensemble sharing（并发共享）**：用当前活跃连接的信息初始化到同一主机的其他并发连接。

可缓存的参数包括：MMS_S/MMS_R、sendMSS、PMTU、RTT、RTTVAR、ssthresh、cwnd、选项信息（TFO cookie 等）；更新时机为 OPEN、MSS 选项、PMTUD、CLOSE、ESTAB 等。

Linux 实现位于 [tcp_metrics.c](file:///home/louis/code/linux/net/ipv4/tcp_metrics.c)：

- `struct tcp_metrics_block`（[tcp_metrics.c:41](file:///home/louis/code/linux/net/ipv4/tcp_metrics.c#L41)）以 `(saddr, daddr)` 为键，存放在 per-netns 哈希表中。
- `tcpm_vals[TCP_METRIC_MAX_KERNEL + 1]` 缓存 RTT、RTTVAR、ssthresh、cwnd、reordering 等；`tcp_fastopen_metrics` 缓存 TFO cookie 和失败信息。
- [tcp_init_metrics()](file:///home/louis/code/linux/net/ipv4/tcp_metrics.c#L464) 在新连接建立时读取缓存：设置 `snd_ssthresh`、`snd_cwnd_clamp`、`reordering`，并用缓存 RTT 初始化首个 RTO。
- [tcp_update_metrics()](file:///home/louis/code/linux/net/ipv4/tcp_metrics.c#L340) 在连接关闭时更新缓存，使用 EWMA/保守合并策略（RTT 取较大值，避免低估）。
- 配置：`tcp_no_metrics_save` 禁止保存；`tcp_no_ssthresh_metrics_save` 禁止保存 ssthresh；`tcp_metrics` 可通过 netlink 查看/清理。
- 与 RFC 9040 的差异：Linux 只缓存该 RFC 列举的一个子集，并非所有实现都做 ensemble sharing；缓存键为地址对，不区分端口，遵循 RFC 9040 对"同一路径"的讨论。

### 12.16 RFC 要求覆盖总表

| 主题 | RFC 要求 | Linux 实现 | 结论 |
|------|---------|-----------|------|
| 头部与选项 | RFC 9293 §3.1/§3.2 MUST | `tcp_parse_options()`、`tcp_established_options()` | 完全实现 |
| 序列号与 ISN | RFC 9293 §3.4 MUST-8/9 | `secure_tcp_seq_and_ts_off()`、`tcp_sequence()` | 完全实现 |
| 三次握手/状态机 | RFC 9293 §3.5/§3.10.7 | `tcp_rcv_state_process()`、`tcp_check_req()` | 完全实现 |
| RST 生成/校验 | RFC 9293 §3.5.2/§3.5.3 + RFC 5961 | `tcp_validate_incoming()`、`tcp_reset_check()` | 完全实现，有扩展 |
| 关闭与 TIME-WAIT | RFC 9293 §3.6 | `tcp_close()`、`tcp_time_wait()` | 完全实现（60 秒） |
| MSS | RFC 9293 §3.7.1 MUST-14/15/16 | `tcp_mtu_to_mss()`、`tp->mss_cache` | 完全实现 |
| PMTUD/PLPMTUD | RFC 9293 §3.7.2 SHOULD | IP PMTUD + `tcp_mtu_probing` | 部分实现（PLPMTUD 默认关闭） |
| Nagle | RFC 9293 §3.7.4 SHOULD | `tcp_nagle_check()`、`TCP_NODELAY` | 完全实现 |
| SWS 避免 | RFC 9293 §3.8.6.2 MUST-38/39 | `tcp_snd_wnd_test()`、`tcp_select_window()` | 完全实现 |
| 零窗口探测 | RFC 9293 §3.8.6.1 MUST-36 | `tcp_probe_timer()`、`tcp_write_wakeup()` | 完全实现 |
| 延迟 ACK | RFC 9293 §3.8.6.3 SHOULD/<0.5s MUST | `tcp_delack_timer()`，最大 200 ms | 完全实现 |
| RTO | RFC 6298 MUST | `tcp_rtt_estimator()`、`tcp_set_rto()` | 完全实现；最小 RTO 200 ms 属 SHOULD 偏离 |
| SYN 重传 | RFC 9293 MUST-23（SYN 的 R2 至少 3 分钟） | `tcp_syn_retries = 6`（约 127 秒） | 默认偏离，可经 `TCP_SYNCNT` 调高 |
| 慢启动/拥塞避免 | RFC 5681 MUST | `tcp_slow_start()`、`tcp_cong_avoid_ai()` | 完全实现 |
| 快速重传/快速恢复 | RFC 5681 | `tcp_fastretrans_alert()` | 完全实现 |
| 初始窗口 | RFC 5681 上限 2/3/4 MSS；RFC 6928 IW10 | `TCP_INIT_CWND = 10` | 采用实验性 RFC 6928，超出 RFC 5681 上限 |
| NewReno | RFC 6582 | `tcp_newreno_mark_lost()` | 完全实现（SACK 关闭时） |
| CUBIC | RFC 9438 | `tcp_cubic.c`，beta=0.7，C≈0.4 | 完全实现 |
| HyStart++ | RFC 9406 | 仅经典 HyStart，无 CSS | 未实现 |
| SACK | RFC 2018 | `tcp_sacktag_write_queue()` | 完全实现 |
| D-SACK | RFC 2883 | `tcp_check_dsack()`、`tcp_dsack_set()` | 完全实现 |
| SACK 丢包恢复 | RFC 6675 | `tcp_fastretrans_alert()`、skb 记账 | 完全实现（数据结构不同） |
| 窗口缩放 | RFC 7323 §2 | `tcp_select_window()`、`TCP_MAX_WSCALE=14` | 完全实现 |
| 时间戳/PAWS/RTTM | RFC 7323 §3～§5 | `tcp_established_options()`、`tcp_paws_check()` | 完全实现 |
| ECN | RFC 3168 SHOULD | `tcp_ecn.h`，默认 `tcp_ecn=2` | 完全实现 |
| AccECN | RFC 9768 | `tcp_accecn_*`、`tcp_ecn=3/4/5` | 已实现（可配置） |
| RACK-TLP | RFC 8985 | `tcp_rack_*`、`tcp_schedule_loss_probe()` | 完全实现，默认开启 |
| TFO | RFC 7413 Experimental | `tcp_fastopen.c` | 完全实现；服务端默认关闭 |
| Keepalive | RFC 9293 §3.8.4 MAY | `tcp_keepalive_timer()`，7200/75/9 | 完全实现，默认关闭 |
| URG | RFC 9293 §3.8.5 MUST-30/62 | `tcp_urg()` | 完全实现 |
| RFC 5961 防护 | RFC 5961 | `tcp_validate_incoming()`、challenge ACK 限流 | 完全实现，有扩展 |
| TCP-AO | RFC 5925/5926 | `tcp_ao.c`，需 `CONFIG_TCP_AO` | 可选实现 |
| TCB 共享 | RFC 9040 Informational | `tcp_metrics.c` | 部分实现（子集） |
| IW10 | RFC 6928 Experimental | `TCP_INIT_CWND=10` | 已实现 |
| rLEDBAT | RFC 9840 Experimental | 无 | 未实现 |

### 12.17 RFC 下载清单

本文分析的 RFC 文本下载自 RFC Editor（[https://www.rfc-editor.org/](https://www.rfc-editor.org/)），索引快照日期为 2026-12-04。核心清单：

```bash
mkdir -p /tmp/tcp-rfc && cd /tmp/tcp-rfc
for n in 9293 7323 2018 2883 6675 6582 5681 6298 3168 9768 \
         7413 8985 9438 9406 5961 5925 5926 9040 6928 6528 9840; do
    curl -sS -O "https://www.rfc-editor.org/rfc/rfc${n}.txt"
done
```

| 主题 | RFC | 本地文件（下载后） |
|------|-----|------------------|
| TCP 基础规范 | RFC 9293 | `rfc9293.txt` |
| 窗口缩放/时间戳/PAWS | RFC 7323 | `rfc7323.txt` |
| SACK | RFC 2018 | `rfc2018.txt` |
| D-SACK | RFC 2883 | `rfc2883.txt` |
| SACK 丢包恢复 | RFC 6675 | `rfc6675.txt` |
| NewReno | RFC 6582 | `rfc6582.txt` |
| 拥塞控制 | RFC 5681 | `rfc5681.txt` |
| RTO | RFC 6298 | `rfc6298.txt` |
| ECN | RFC 3168 | `rfc3168.txt` |
| AccECN | RFC 9768 | `rfc9768.txt` |
| TFO | RFC 7413 | `rfc7413.txt` |
| RACK-TLP | RFC 8985 | `rfc8985.txt` |
| CUBIC | RFC 9438 | `rfc9438.txt` |
| HyStart++ | RFC 9406 | `rfc9406.txt` |
| TCP 安全 | RFC 5961 | `rfc5961.txt` |
| TCP-AO | RFC 5925/5926 | `rfc5925.txt`、`rfc5926.txt` |
| TCB 共享 | RFC 9040 | `rfc9040.txt` |
| IW10 | RFC 6928 | `rfc6928.txt` |
| ISN 安全（已并入 9293） | RFC 6528 | `rfc6528.txt` |
| rLEDBAT（未实现） | RFC 9840 | `rfc9840.txt` |

## 13. 附录：关键文件列表

| 文件路径 | 说明 |
|---------|------|
| [net/ipv4/tcp.c](file:///home/louis/code/linux/net/ipv4/tcp.c) | TCP 核心协议实现（sendmsg、recvmsg、setsockopt 等） |
| [net/ipv4/tcp_input.c](file:///home/louis/code/linux/net/ipv4/tcp_input.c) | TCP 输入处理（tcp_rcv_established、tcp_data_queue 等） |
| [net/ipv4/tcp_output.c](file:///home/louis/code/linux/net/ipv4/tcp_output.c) | TCP 输出处理（tcp_write_xmit、__tcp_transmit_skb 等） |
| [net/ipv4/tcp_ipv4.c](file:///home/louis/code/linux/net/ipv4/tcp_ipv4.c) | TCP/IPv4 协议处理（tcp_v4_rcv、tcp_v4_connect 等） |
| [net/ipv4/tcp_timer.c](file:///home/louis/code/linux/net/ipv4/tcp_timer.c) | TCP 定时器管理 |
| [net/ipv4/tcp_cong.c](file:///home/louis/code/linux/net/ipv4/tcp_cong.c) | TCP 拥塞控制框架 |
| [net/ipv4/tcp_fastopen.c](file:///home/louis/code/linux/net/ipv4/tcp_fastopen.c) | TCP 快速打开 |
| [net/ipv4/udp.c](file:///home/louis/code/linux/net/ipv4/udp.c) | UDP 协议实现 |
| [net/ipv4/ip_input.c](file:///home/louis/code/linux/net/ipv4/ip_input.c) | IP 层输入处理 |
| [net/ipv4/ip_output.c](file:///home/louis/code/linux/net/ipv4/ip_output.c) | IP 层输出处理 |
| [include/linux/tcp.h](file:///home/louis/code/linux/include/linux/tcp.h) | tcp_sock 等核心数据结构定义 |
| [include/net/tcp.h](file:///home/louis/code/linux/include/net/tcp.h) | TCP 协议头文件（拥塞控制、函数声明等） |
| [include/net/tcp_ecn.h](file:///home/louis/code/linux/include/net/tcp_ecn.h) | ECN/AccECN 协议实现（RFC 3168/9768） |
| [include/net/inet_connection_sock.h](file:///home/louis/code/linux/include/net/inet_connection_sock.h) | 面向连接 INET socket 结构 |
| [include/net/tcp_states.h](file:///home/louis/code/linux/include/net/tcp_states.h) | TCP 状态机定义 |
| [include/uapi/linux/tcp.h](file:///home/louis/code/linux/include/uapi/linux/tcp.h) | TCP 头部结构 (tcphdr) 和用户空间 API 定义 |
| [net/ipv4/tcp_cubic.c](file:///home/louis/code/linux/net/ipv4/tcp_cubic.c) | CUBIC 拥塞控制（RFC 9438）与经典 HyStart |
| [net/ipv4/tcp_recovery.c](file:///home/louis/code/linux/net/ipv4/tcp_recovery.c) | RACK-TLP/NewReno 恢复（RFC 8985/6582） |
| [net/ipv4/tcp_metrics.c](file:///home/louis/code/linux/net/ipv4/tcp_metrics.c) | TCB 指标缓存（RFC 9040） |
| [net/ipv4/tcp_ao.c](file:///home/louis/code/linux/net/ipv4/tcp_ao.c) | TCP-AO 认证（RFC 5925/5926） |
| [net/ipv4/tcp_minisocks.c](file:///home/louis/code/linux/net/ipv4/tcp_minisocks.c) | 请求块、TIME_WAIT 与握手辅助 |
| [net/core/secure_seq.c](file:///home/louis/code/linux/net/core/secure_seq.c) | ISN/时间戳偏移的 SipHash 生成（RFC 9293/6528） |
| `notes/06-networking/core/images/` | 本章 6 张 SVG 示意图（RFC 体系、状态机、cwnd、SACK、ECN/AccECN、RTO/RACK-TLP） |