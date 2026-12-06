# NVMe PCIe Host 驱动与 NVMe 协议层深度分析

> 分析对象：Linux 7.2.0 内核 `drivers/nvme/host/` 及 `include/linux/nvme.h`
>
> 核心源码规模：`pci.c` 4347 行，`core.c` 5543 行，`nvme.h` 1309 行，`include/linux/nvme.h` 2355 行
>
> 本文分两条线展开：
>
> 1. **NVMe 协议层**：BAR0 寄存器、SQ/CQ、命令/完成格式、PRP/SGL、Admin/NVM 命令集、Identify/Feature/Log、AEN、复位与错误码。
> 2. **Linux PCIe Host 驱动实现**：数据结构、probe/复位/移除、I/O 提交与完成、中断、超时恢复、CMB/HMB/SDBB/APST 等特性如何落到协议动作上。

> 配套 SVG 图示位于 `images/`：架构与数据路径、SQ/CQ 队列、SQE/CQE 位布局、PRP/SGL、控制器状态机、I/O 路径、超时复位、CMB/HMB/SDBB。文中对应章节已内嵌。

---

## 目录

- [1. 概述](#1-概述)
- [2. NVMe 寄存器接口（BAR0）](#2-nvme-寄存器接口bar0)
- [3. 队列机制](#3-队列机制)
- [4. 命令与完成格式](#4-命令与完成格式)
- [5. 数据描述符：PRP 与 SGL](#5-数据描述符prp-与-sgl)
- [6. Admin 命令集](#6-admin-命令集)
- [7. NVM 命令集](#7-nvm-命令集)
- [8. 驱动核心数据结构](#8-驱动核心数据结构)
- [9. 控制器状态机](#9-控制器状态机)
- [10. 初始化流程](#10-初始化流程)
- [11. I/O 提交与完成路径](#11-io-提交与完成路径)
- [12. 中断与队列映射](#12-中断与队列映射)
- [13. 超时、复位与错误恢复](#13-超时复位与错误恢复)
- [14. 高级特性](#14-高级特性)
- [15. 用户接口与调试](#15-用户接口与调试)
- [16. 模块参数与 quirk](#16-模块参数与-quirk)
- [17. 协议与驱动映射速查](#17-协议与驱动映射速查)
- [18. 文件清单](#18-文件清单)
- [19. 附录：原文档缺口检查与勘误](#19-附录原文档缺口检查与勘误)
- [20. 扩展主题补全](#20-扩展主题补全)

---

## 1. 概述

### 1.1 NVMe 的基本模型

NVMe（Non-Volatile Memory Express）是面向非易失性存储的寄存器级命令接口。一个 NVMe 控制器至少包含：

- **Admin Submission Queue / Admin Completion Queue（qid 0）**：承载 Identify、Create/Delete Queue、Set/Get Features、Get Log Page、Abort、Async Event、Keep Alive 等管理命令。
- **1 到 N 个 I/O Submission Queue / Completion Queue（qid 1..N）**：承载 Read/Write/Flush/DSM/Write Zeroes/Zone 等 I/O 命令。
- **一组控制器寄存器（BAR0）**：CAP、VS、CC、CSTS、AQA/ASQ/ACQ、Doorbell 等。
- **Doorbell 寄存器**：主机写入 SQ tail / CQ head，通知控制器队列变化。

PCIe 传输的典型交互：

```text
主机                                                        控制器
 │  1. 在主机内存中构造 64B SQE                               │
 │  2. 将 SQE 拷贝到 SQ                                     │
 │  3. 写 SQ Tail Doorbell ───────────────────────────────▶ │
 │                                                          │ 4. 读取 SQ 条目
 │                                                          │ 5. 执行命令
 │                                                          │ 6. 写 16B CQE 到 CQ
 │ ◀───────────────────────────── MSI-X 中断（或轮询发现）    │
 │  7. 读取 CQE，按 command_id 找到请求                       │
 │  8. 写 CQ Head Doorbell ───────────────────────────────▶ │ 9. 回收 CQ 槽位
 │                                                          │
```

### 1.2 Linux NVMe 子系统分层

```text
┌──────────────────────────────────────────────────────────┐
│                     Block Layer / blk-mq                 │
│   submit_bio → blk_mq → queue_rq → tagset/tags            │
└──────────────────────────┬───────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────┐
│                 nvme-core（core.c / ioctl.c）              │
│  命令构造、状态机、Identify、Namespace、AEN、错误处理        │
│  nvme_ctrl_ops 抽象：reg_read32/64、submit_async_event…    │
└──────────────────────────┬───────────────────────────────┘
                           │  nvme_ctrl_ops
┌──────────────────────────▼───────────────────────────────┐
│           nvme-pci transport（drivers/nvme/host/pci.c）    │
│  BAR 映射、Admin/I/O 队列、Doorbell、PRP/SGL、MSI-X、复位   │
└──────────────────────────┬───────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────┐
│                   PCIe Bus / NVMe Controller              │
└──────────────────────────────────────────────────────────┘
```

`nvme_core` 不直接假设传输介质；通过 `struct nvme_ctrl_ops` 把寄存器访问、异步事件提交、子系统复位、地址格式化等操作下放给 transport。PCIe transport 的实现位于 `pci.c` 末尾：

```c
static const struct nvme_ctrl_ops nvme_pci_ctrl_ops = {
    .name               = "pcie",
    .module             = THIS_MODULE,
    .flags              = NVME_F_METADATA_SUPPORTED,
    .dev_attr_groups    = nvme_pci_dev_attr_groups,
    .reg_read32         = nvme_pci_reg_read32,
    .reg_write32        = nvme_pci_reg_write32,
    .reg_read64         = nvme_pci_reg_read64,
    .free_ctrl          = nvme_pci_free_ctrl,
    .submit_async_event = nvme_pci_submit_async_event,
    .subsystem_reset    = nvme_pci_subsystem_reset,
    .get_address        = nvme_pci_get_address,
    .print_device_info  = nvme_pci_print_device_info,
    .supports_pci_p2pdma= nvme_pci_supports_pci_p2pdma,
    .get_virt_boundary  = nvme_pci_get_virt_boundary,
};
```

![NVMe PCIe 分层与数据路径](images/nvme-pcie-architecture.svg)

*图 1：NVMe PCIe Host 驱动分层、队列/寄存器、DMA 与 CMB 数据路径。*

### 1.3 模块组成

依据 `drivers/nvme/host/Makefile`：

| 模块 | 组成 | 说明 |
| --- | --- | --- |
| `nvme-core.o` | `core.o ioctl.o sysfs.o pr.o` | NVMe 通用核心层 |
| `nvme-core.o`（可选） | `constants.o` | 状态码/opcode 字符串（`CONFIG_NVME_VERBOSE_ERRORS`） |
| `nvme-core.o`（可选） | `trace.o` | ftrace tracepoint（`CONFIG_TRACING`） |
| `nvme-core.o`（可选） | `multipath.o` | ANA 多路径（`CONFIG_NVME_MULTIPATH`） |
| `nvme-core.o`（可选） | `zns.o` | Zoned Namespace（`CONFIG_BLK_DEV_ZONED`） |
| `nvme-core.o`（可选） | `fault_inject.o` | 故障注入（`CONFIG_FAULT_INJECTION_DEBUG_FS`） |
| `nvme-core.o`（可选） | `hwmon.o` | 硬件监控（`CONFIG_NVME_HWMON`） |
| `nvme-core.o`（可选） | `auth.o` | DH-HMAC-CHAP 认证（`CONFIG_NVME_HOST_AUTH`） |
| `nvme.o` | `pci.o` | PCIe transport |
| `nvme-fabrics.o` | `fabrics.o` | NVMe-oF 公共层 |
| `nvme-rdma.o` / `nvme-fc.o` / `nvme-tcp.o` / `nvme-apple.o` | 对应 transport | 其他传输方式 |

### 1.4 关键数据流

| 路径 | 入口 | 关键动作 |
| --- | --- | --- |
| 探测 | `nvme_probe()` | BAR 映射 → Admin 队列 → Identify → I/O 队列 → LIVE |
| 提交 | `nvme_queue_rq()` / `nvme_queue_rqs()` | 构造命令 → DMA 映射 → 拷贝 SQE → 写 SQ tail doorbell |
| 完成 | `nvme_irq()` / `nvme_poll()` | 读 CQE → phase 校验 → 找 tag → 完成请求 → 写 CQ head doorbell |
| 超时 | `nvme_timeout()` | 检查 CSTS/PCIe 状态 → 轮询 CQ → Abort 或复位 |
| 复位 | `nvme_reset_work()` | 关队列 → 重新 enable → Identify → 重建 I/O 队列 → LIVE |
| 移除 | `nvme_remove()` | DELETING → 停控制器 → 删 namespace → 释放队列/内存 |

### 1.5 NVMe 子系统模型

NVMe 不是“一个 PCI 设备对应一个裸盘”这么简单，协议定义了 NVM Subsystem、Controller、Namespace 三层：

| 概念 | 协议标识 | Linux 抽象 | 说明 |
| --- | --- | --- | --- |
| NVM Subsystem | `subnqn`（NQN） | `struct nvme_subsystem` | 一个或多个 controller 共享的存储子系统 |
| Controller | `cntlid`（1..0xffef，0xffff 动态） | `struct nvme_ctrl` | 主机与子系统的一个连接实例 |
| Namespace | `nsid` | `struct nvme_ns_head` / `struct nvme_ns` | 逻辑存储单元；可被多个 controller 共享 |
| Path | controller + namespace | `struct nvme_ns` | 一个 controller 到 namespace 的访问路径 |

关键协议字段：

- Identify Controller `cmic`：bit0 Multi-Port，bit1 Multi-Controller，bit3 ANA。
- Identify Controller `cntrltype`：1=I/O Controller，2=Discovery Controller，3=Administrative Controller。
- Identify Controller `dctype`：0=未报告，1=Direct Discovery Controller，2=Central Discovery Controller。
- Identify Namespace `nmic` bit0：namespace 可被多个 controller 共享。
- `NVME_NSID_ALL = 0xffffffff`：广播/所有 namespace。
- `NVME_DISC_SUBSYS_NAME = "nqn.2014-08.org.nvmexpress.discovery"`：Discovery 子系统 NQN。

Linux 的模型：

```text
nvme_subsystem (subnqn)
 ├── nvme_ctrl (cntlid)  ← 每个 PCI function / fabrics connection
 ├── nvme_ctrl
 └── nvme_ns_head (nsid)
      ├── nvme_ns (path A, ctrl 1)
      └── nvme_ns (path B, ctrl 2)
```

- 私有 namespace：`nvme_ns_head` 下只有一个 `nvme_ns`。
- 共享 namespace + ANA：`multipath.c` 通过 `nvme_ns_head` 把多个路径聚合成一个块设备。
- PCIe transport 通常枚举的是 I/O Controller；Discovery Controller 主要出现在 NVMe-oF。

---

## 2. NVMe 寄存器接口（BAR0）

### 2.1 寄存器映射总表

定义于 `include/linux/nvme.h`，PCIe transport 通过 `dev->bar` 访问：

| 偏移 | 名称 | 宽度 | 作用 | 驱动使用 |
| --- | --- | --- | --- | --- |
| `0x0000` | CAP | 64-bit | Controller Capabilities | `nvme_pci_enable()` / `nvme_enable_ctrl()` |
| `0x0008` | VS | 32-bit | Version | `nvme_init_ctrl_finish()` / admin queue 配置 |
| `0x000C` | INTMS | 32-bit | Interrupt Mask Set | 未使用 |
| `0x0010` | INTMC | 32-bit | Interrupt Mask Clear | 未使用 |
| `0x0014` | CC | 32-bit | Controller Configuration | `nvme_enable_ctrl()` / `nvme_disable_ctrl()` |
| `0x001C` | CSTS | 32-bit | Controller Status | `nvme_wait_ready()` / timeout / remove |
| `0x0020` | NSSR | 32-bit | NVM Subsystem Reset | `nvme_pci_subsystem_reset()` |
| `0x0024` | AQA | 32-bit | Admin Queue Attributes | `nvme_pci_configure_admin_queue()` |
| `0x0028` | ASQ | 64-bit | Admin SQ Base Address | 同上 |
| `0x0030` | ACQ | 64-bit | Admin CQ Base Address | 同上 |
| `0x0038` | CMBLOC | 32-bit | CMB Location | `nvme_map_cmb()` |
| `0x003C` | CMBSZ | 32-bit | CMB Size | `nvme_map_cmb()` |
| `0x0040` | BPINFO | 32-bit | Boot Partition Information | 未使用 |
| `0x0044` | BPRSEL | 32-bit | Boot Partition Read Select | 未使用 |
| `0x0048` | BPMBL | 64-bit | Boot Partition Memory Buffer Location | 未使用 |
| `0x0050` | CMBMSC | 64-bit | CMB Memory Space Control | `nvme_map_cmb()`（NVMe 1.4+） |
| `0x0068` | CRTO | 32-bit | Controller Ready Timeouts | `nvme_enable_ctrl()` |
| `0x0E00` | PMRCAP | 32-bit | Persistent Memory Region Caps | 未使用 |
| `0x0E04` | PMRCTL | 32-bit | PMR Control | 未使用 |
| `0x0E08` | PMRSTS | 32-bit | PMR Status | 未使用 |
| `0x0E0C` | PMREBS | 32-bit | PMR Elasticity Buffer Size | 未使用 |
| `0x0E10` | PMRSWTP | 32-bit | PMR Sustained Write Throughput | 未使用 |
| `0x1000` | SQ0TDBL | 32-bit | SQ 0 Tail Doorbell | `nvme_write_sq_db()` |
| `0x1000 + ...` | 各队列 Doorbell | 32-bit | SQ/CQ Doorbell | 见 2.8 |

### 2.2 CAP 寄存器

| 位域 | 名称 | 含义 | 驱动处理 |
| --- | --- | --- | --- |
| `[15:0]` | MQES | Maximum Queue Entries Supported，0-based | `q_depth = min(MQES + 1, io_queue_depth)` |
| `[16]` | CQR | Contiguous Queues Required | 驱动始终分配物理连续队列 |
| `[18:17]` | AMS | Arbitration Mechanism Supported | 驱动写 CC.AMS=RR（Round Robin） |
| `[31:24]` | TO | Timeout，单位 500ms | `nvme_wait_ready()` 超时基数 |
| `[35:32]` | DSTRD | Doorbell Stride，doorbell 步长为 `4 << DSTRD` 字节 | `db_stride = 1 << DSTRD` |
| `[36]` | NSSRS | NVM Subsystem Reset Supported | 决定 `dev->subsystem` |
| `[44:37]` | CSS | Command Set Supported | 决定 CC.CSS |
| `[45]` | BPS | Boot Partition Support | 未使用 |
| `[47:46]` | CPS | Controller Power Scope | 未使用 |
| `[51:48]` | MPSMIN | Memory Page Size Minimum（2^(12+MPSMIN)） | `nvme_enable_ctrl()` 校验 |
| `[55:52]` | MPSMAX | Memory Page Size Maximum | 未使用 |
| `[56]` | PMRS | PMR Supported | 未使用 |
| `[57]` | CMBS | CMB Supported | `nvme_map_cmb()` 选择 CMBMSC 方案 |
| `[58]` | NSSS | NVM Subsystem Shutdown Supported | 未使用 |
| `[60:59]` | CRMS | Controller Ready Modes Supported | 见 CRTO |
| bit 59 | CRWMS | Controller Ready With Media Support | 读取 CRTO.CRWMT |
| bit 60 | CRIMS | Controller Ready Independent of Media Support | 驱动未启用 |

### 2.3 VS 寄存器

`VS` 编码为 `major << 16 | minor << 8 | tertiary`。驱动在以下位置使用：

- `nvme_pci_configure_admin_queue()`：`VS >= 1.1` 时才允许 `CAP.NSSRS` 生效。
- `nvme_init_ctrl_finish()`：读取并保存到 `ctrl->vs`。
- `nvme_identify_ns_descs()`：`VS >= 1.3` 或支持多 CSI 时，才发送 CNS=NS_DESC_LIST。
- `nvme_update_disk_info()`：`VS >= 2.1` 时使用扩展的 OPTPERF 位定义。

### 2.4 INTMS / INTMC

- `INTMS`：写 1 屏蔽对应中断向量；`INTMC`：写 1 解除屏蔽。
- 这两个寄存器属于控制器级中断屏蔽，Linux 驱动**不使用**：PCIe transport 依赖 MSI-X 的 per-vector masking 与 IRQ core 的 `disable_irq()`。

### 2.5 CC 寄存器

| 位域 | 名称 | 驱动写入值 |
| --- | --- | --- |
| bit 0 | EN | 1 使能控制器；0 禁用 |
| `[6:4]` | CSS | 控制器支持 CSI 时写 `0b110`（CSI），否则 `0b000`（NVM） |
| `[10:7]` | MPS | `NVME_CTRL_PAGE_SHIFT - 12`（Linux 页 4K 时为 0） |
| `[13:11]` | AMS | `NVME_CC_AMS_RR`（Round Robin） |
| `[15:14]` | SHN | `NONE` / `NORMAL` / `ABRUPT` |
| `[19:16]` | IOSQES | 6（64 字节 SQE） |
| `[23:20]` | IOCQES | 4（16 字节 CQE） |
| bit 24 | CRIME | 驱动显式清零 |

驱动在 `nvme_enable_ctrl()` 中的关键逻辑：

```c
if (NVME_CAP_CSS(ctrl->cap) & NVME_CAP_CSS_CSI)
    ctrl->ctrl_config = NVME_CC_CSS_CSI;
else
    ctrl->ctrl_config = NVME_CC_CSS_NVM;

ctrl->ctrl_config &= ~NVME_CC_CRIME;
ctrl->ctrl_config |= (NVME_CTRL_PAGE_SHIFT - 12) << NVME_CC_MPS_SHIFT;
ctrl->ctrl_config |= NVME_CC_AMS_RR | NVME_CC_SHN_NONE;
ctrl->ctrl_config |= NVME_CC_IOSQES | NVME_CC_IOCQES;
...
ctrl->ctrl_config |= NVME_CC_ENABLE;
ret = ctrl->ops->reg_write32(ctrl, NVME_REG_CC, ctrl->ctrl_config);
return nvme_wait_ready(ctrl, NVME_CSTS_RDY, NVME_CSTS_RDY,
                       (timeout + 1) / 2, "initialisation");
```

要点：

- `IOSQES=6`、`IOCQES=4` 是 NVM 命令集的固定值；Apple 128 字节 SQE quirk 不会更新 CC.IOSQES（驱动注释说明控制器忽略该字段）。
- `CRIME` 被禁用：如果置位，CSTS.RDY 会在介质就绪前置位，介质相关命令可能返回 `NVME_SC_ADMIN_COMMAND_MEDIA_NOT_READY`，当前驱动未处理该重试语义。
- 使能超时：默认 `(CAP.TO + 1) / 2` 秒（约 `CAP.TO * 500ms`）；若 `CAP.CRMS.CRWMS`，改用 `(CRTO.CRWMT + 1) / 2` 秒，取二者较大值。

### 2.6 CSTS 寄存器

| 位域 | 名称 | 含义 | 驱动处理 |
| --- | --- | --- | --- |
| bit 0 | RDY | Controller Ready | `nvme_wait_ready()` 轮询 |
| bit 1 | CFS | Controller Fatal Status | `nvme_should_reset()` 触发复位 |
| `[3:2]` | SHST | Shutdown Status：0=normal，1=occurring，2=complete | `nvme_disable_ctrl(shutdown=true)` 等待 CMPLT |
| bit 4 | NSSRO | NVM Subsystem Reset Occurred | 清除或触发复位 |
| bit 5 | PP | Processing Paused | 固件激活流程检查 |

### 2.7 AQA / ASQ / ACQ

Admin Queue 固定使用 qid 0：

```c
aqa = nvmeq->q_depth - 1;        /* ASQS[11:0] */
aqa |= aqa << 16;                /* ACQS[27:16] */
writel(aqa, dev->bar + NVME_REG_AQA);
lo_hi_writeq(nvmeq->sq_dma_addr, dev->bar + NVME_REG_ASQ);
lo_hi_writeq(nvmeq->cq_dma_addr, dev->bar + NVME_REG_ACQ);
```

- `NVME_AQ_DEPTH = 32`。
- AQA 深度字段均为 **0-based**。
- Admin SQ/CQ 必须位于主机内存且物理连续（驱动用 `dma_alloc_coherent()`）。
- 写完 AQA/ASQ/ACQ 后才置 CC.EN。

### 2.8 Doorbell 寄存器

队列 q 的两个 doorbell：

| Doorbell | 偏移 | 写入值 |
| --- | --- | --- |
| SQ q Tail | `0x1000 + (2*q) * (4 << DSTRD)` | 下一个待写 SQE 的槽位索引（0-based） |
| CQ q Head | `0x1000 + (2*q+1) * (4 << DSTRD)` | 下一个待处理 CQE 的槽位索引（0-based） |

驱动用 u32 指针数组简化访问：

```c
dev->db_stride = 1 << NVME_CAP_STRIDE(dev->ctrl.cap); /* 单位：u32 */
dev->dbs = dev->bar + NVME_REG_DBS;                   /* 0x1000 */

/* nvme_alloc_queue() */
nvmeq->q_db = &dev->dbs[qid * 2 * dev->db_stride];

/* SQ tail */
writel(nvmeq->sq_tail, nvmeq->q_db);

/* CQ head */
writel(head, nvmeq->q_db + nvmeq->dev->db_stride);
```

注意：

- 规范中 doorbell 的步长是字节，驱动以 u32 为单位索引，所以 `db_stride = 1 << DSTRD` 正好对应“每个 doorbell 占 `4 << DSTRD` 字节”。
- 写 doorbell 前必须先完成 SQE 写入与必要的内存屏障；驱动在批处理路径用 `spin_lock` 串行化。
- CQ head doorbell 只在本次 poll 真正收到 CQE 后才写（`nvme_poll_cq()` 中 `if (found)`）。

### 2.9 NSSR 与子系统复位

- `NSSR` 写入魔数 `0x4E564D65`（ASCII "NVMe"）触发 NVM Subsystem Reset。
- 驱动入口是 `nvme_pci_subsystem_reset()`：

```c
mutex_lock(&dev->shutdown_lock);
if (!dev->bar_mapped_size) { ret = -ENODEV; goto unlock; }
if (!nvme_change_ctrl_state(ctrl, NVME_CTRL_RESETTING)) { ret = -EBUSY; goto unlock; }

writel(NVME_SUBSYS_RESET, dev->bar + NVME_REG_NSSR);

if (!nvme_change_ctrl_state(ctrl, NVME_CTRL_CONNECTING) ||
    !nvme_change_ctrl_state(ctrl, NVME_CTRL_LIVE))
    goto unlock;

readl(dev->bar + NVME_REG_CSTS); /* flush 写，触发可能的 PCIe 读错误 */
```

该路径用于 `NVME_IOCTL_SUBSYS_RESET`。与普通控制器复位不同，它不重新走 `nvme_reset_work()`，而是直接把状态切回 LIVE，并通过读 CSTS 刷新 PCIe posted write。

### 2.10 CMB / CRTO / PMR 寄存器

| 寄存器 | 位域 | 说明 |
| --- | --- | --- |
| CMBLOC | `[2:0]` BIR，`[31:12]` OFST | CMB 所在 BAR 与偏移 |
| CMBSZ | bit0 SQS，bit1 CQS，bit2 LISTS，bit3 RDS，bit4 WDS，`[11:8]` SZU，`[31:12]` SZ | 能力与大小 |
| CMBMSC | bit0 CRE，bit1 CMSE，`[63:12]` CBA | CMB 内存空间控制（NVMe 1.4+） |
| CRTO | `[15:0]` CRWMT，`[31:16]` CRIMT | Controller Ready With/Independent Media Timeout |

驱动计算 CMB 大小与偏移：

```c
static u64 nvme_cmb_size_unit(struct nvme_dev *dev)
{
    u8 szu = (dev->cmbsz >> NVME_CMBSZ_SZU_SHIFT) & NVME_CMBSZ_SZU_MASK;
    return 1ULL << (12 + 4 * szu);
}

size   = nvme_cmb_size_unit(dev) * nvme_cmb_size(dev);
offset = nvme_cmb_size_unit(dev) * NVME_CMB_OFST(dev->cmbloc);
```

随后：

- 校验 `offset <= bar_size`；
- 将 size 截断到 `bar_size - offset`；
- 校验 `memremap_compat_align()` 对齐；
- 若 `CAP.CMBS`，写 `CMBMSC = CRE | CMSE | (bus_addr + offset)`；
- 用 `pci_p2pdma_add_resource()` 注册为 P2P DMA 资源；
- 若 `CMBSZ` 同时支持 RDS/WDS，调用 `pci_p2pmem_publish()` 对外发布。

---

## 3. 队列机制

### 3.1 SQ/CQ 配对

- 每个 SQ 必须在创建时绑定一个 CQ（Create SQ 的 CQID 字段）。
- Admin 队列固定 qid 0；I/O 队列 qid 从 1 开始。
- 驱动为每个 I/O 队列分配一对 SQ/CQ，且 qid 相同（`adapter_alloc_sq()` 中 `c.create_sq.cqid = qid`）。
- `NVME_QUEUE_PHYS_CONTIG`：驱动始终置位，要求队列内存物理连续。
- `NVME_CQ_IRQ_ENABLED`：非 poll 队列置位；poll 队列不产生中断。

### 3.2 队列深度与满队列

- 所有协议字段（AQA、Create CQ/SQ 的 QSIZE）都是 **0-based**。
- 控制器 CAP.MQES 也是 0-based，`q_depth = MQES + 1`。
- 规范要求 SQ 不能完全填满（保留一个空槽以区分满/空）；内核通过 tagset 深度实现：

```c
/* pci.c */
dev->ctrl.sqsize = dev->q_depth - 1;      /* 0-based SQ size */

/* core.c nvme_alloc_io_tag_set() */
set->queue_depth = min_t(unsigned, ctrl->sqsize, BLK_MQ_MAX_DEPTH - 1);
```

因此 blk-mq 最多下发 `q_depth - 1` 个未完成请求，SQ 永远保留一个空槽。

### 3.3 指针语义

| 指针 | 维护者 | 含义 |
| --- | --- | --- |
| SQ Tail | 主机 | 下一个写入位置；写 doorbell 告知控制器 |
| SQ Head | 控制器 | 已回收位置；通过 CQE 的 `sq_head` 字段返回 |
| CQ Tail | 控制器 | 控制器下一个写 CQE 的位置（主机不可见） |
| CQ Head | 主机 | 下一个读取位置；写 doorbell 告知控制器可回收 |

驱动不在软件中维护 SQ head，因为 blk-mq 的 tag 机制已经限制未完成请求数；`sq_head` 只用于 trace。

### 3.4 Phase bit 与 CQE 有效性

CQ 是一个环形缓冲区，初始化时 `cq_phase = 1`。控制器每写完一轮 CQ 并回绕时翻转 phase：

```c
static inline bool nvme_cqe_pending(struct nvme_queue *nvmeq)
{
    struct nvme_completion *hcqe = &nvmeq->cqes[nvmeq->cq_head];
    return (le16_to_cpu(READ_ONCE(hcqe->status)) & 1) == nvmeq->cq_phase;
}

static inline void nvme_update_cq_head(struct nvme_queue *nvmeq)
{
    u32 tmp = nvmeq->cq_head + 1;
    if (tmp == nvmeq->q_depth) {
        nvmeq->cq_head = 0;
        nvmeq->cq_phase ^= 1;
    } else {
        nvmeq->cq_head = tmp;
    }
}
```

`nvme_poll_cq()` 在读取 phase 之后调用 `dma_rmb()`，保证 CQE 其余字段在 phase 判定后可见。

![SQ/CQ 环形队列与 Doorbell](images/nvme-queue-mechanism.svg)

*图 2：SQ tail / CQ head、phase bit、doorbell 与控制器 DMA 的交互。*

### 3.5 Command ID 与 tag

SQE 的 CID 是 16 位。内核编码为：

```text
| 15..12 | 11..0 |
| genctr |  tag  |
```

```c
static inline u16 nvme_cid(struct request *rq)
{
    return nvme_cid_install_genctr(nvme_req(rq)->genctr) | rq->tag;
}

static inline struct request *nvme_find_rq(struct blk_mq_tags *tags, u16 command_id)
{
    u8 genctr = nvme_genctr_from_cid(command_id);
    u16 tag = nvme_tag_from_cid(command_id);
    struct request *rq = blk_mq_tag_to_rq(tags, tag);
    ...
}
```

- 低 12 位是 blk-mq tag，因此单队列最大 tag 数为 4096。
- 高 4 位是 generation counter，防止陈旧 CQE 误匹配到复用 tag 的新请求。
- `NVME_QUIRK_SKIP_CID_GEN` 的控制器不递增 genctr。
- Admin 队列保留 CID 31 给 AEN：

```c
#define NVME_AQ_DEPTH          32
#define NVME_NR_AEN_COMMANDS   1
#define NVME_AQ_BLK_MQ_DEPTH   (NVME_AQ_DEPTH - NVME_NR_AEN_COMMANDS)  /* 31 */
#define NVME_AQ_MQ_TAG_DEPTH   (NVME_AQ_BLK_MQ_DEPTH - 1)              /* 30 */

static inline bool nvme_is_aen_req(u16 qid, __u16 command_id)
{
    return !qid && nvme_tag_from_cid(command_id) >= NVME_AQ_BLK_MQ_DEPTH;
}
```

`nvme_pci_submit_async_event()` 用 CID 31 直接向 admin SQ 写 AEN 命令，不经过 blk-mq tag 分配。

### 3.6 队列创建协议

I/O 队列创建顺序：

1. `Set Features (Number of Queues)` 协商队列数。
2. 对每个队列发送 `Create I/O Completion Queue`。
3. 发送 `Create I/O Submission Queue`。
4. 初始化软件队列、注册中断、置 `NVMEQ_ENABLED`。

Create CQ（opcode 0x05，64 字节）：

| 字段 | 位置 | 驱动值 |
| --- | --- | --- |
| PRP1 | DW6-7 | CQ DMA 基地址 |
| CQID | CDW10 `[15:0]` | qid |
| QSIZE | CDW10 `[31:16]` | q_depth - 1 |
| PC | CDW11 bit0 | 1（物理连续） |
| IEN | CDW11 bit1 | 非 poll 队列为 1 |
| IV | CDW11 `[31:16]` | 中断向量号 |

Create SQ（opcode 0x01，64 字节）：

| 字段 | 位置 | 驱动值 |
| --- | --- | --- |
| PRP1 | DW6-7 | SQ DMA 基地址 |
| SQID | CDW10 `[15:0]` | qid |
| QSIZE | CDW10 `[31:16]` | q_depth - 1 |
| PC | CDW11 bit0 | 1 |
| QPRIO | CDW11 `[2:1]` | 通常 0（Urgent）；quirk 可设 Medium |
| CQID | CDW11 `[31:16]` | qid |

删除顺序相反：先 `Delete I/O SQ`，再 `Delete I/O CQ`。

---

## 4. 命令与完成格式

### 4.1 Submission Queue Entry（64 字节）

NVM 命令集 SQE 固定 64 字节：

| DW | 字节 | 字段 | 说明 |
| --- | --- | --- | --- |
| DW0 | 0-3 | OPC `[7:0]`、FUSE `[9:8]`、PSDT `[15:14]`、CID `[31:16]` | 命令码、融合操作、数据指针类型、命令 ID |
| DW1 | 4-7 | NSID | Namespace Identifier |
| DW2-3 | 8-15 | CDW2/CDW3 / 保留 | 命令相关 |
| DW4-5 | 16-23 | MPTR | Metadata Pointer |
| DW6-9 | 24-39 | DPTR | PRP1/PRP2 或 SGL 描述符 |
| DW10-15 | 40-63 | CDW10..CDW15 | 命令相关 |

内核通用结构：

```c
struct nvme_common_command {
    __u8            opcode;
    __u8            flags;      /* FUSE[1:0], PSDT[7:6] */
    __u16           command_id;
    __le32          nsid;
    __le32          cdw2[2];
    __le64          metadata;
    union nvme_data_ptr dptr;
    __le32          cdw10;
    __le32          cdw11;
    __le32          cdw12;
    __le32          cdw13;
    __le32          cdw14;
    __le32          cdw15;
};
```

PSDT 编码（对应 `flags[7:6]`）：

| PSDT | 含义 |
| --- | --- |
| `00b` | PRP |
| `01b` | SGL，MPTR 指向 metadata buffer |
| `10b` | SGL，MPTR 指向 metadata SGL segment |
| `11b` | 保留 |

FUSE 编码（对应 `flags[1:0]`）：

| FUSE | 含义 |
| --- | --- |
| `00b` | 普通命令 |
| `01b` | Fused Operation 第一条 |
| `10b` | Fused Operation 第二条 |
| `11b` | 保留 |

### 4.2 Completion Queue Entry（16 字节）

| DW | 字节 | 字段 | 说明 |
| --- | --- | --- | --- |
| DW0 | 0-3 | Result / DW0 | 命令返回值低 32 位 |
| DW1 | 4-7 | Result / DW1 | 命令返回值高 32 位 |
| DW2 | 8-11 | SQ Head `[15:0]`、SQ ID `[31:16]` | 已完成请求所在 SQ |
| DW3 | 12-15 | Command ID `[15:0]`、Status `[31:16]` | 命令 ID 与状态 |

Status 字段（16 位）位域：

| 位 | 名称 | 含义 |
| --- | --- | --- |
| 0 | P | Phase Tag |
| `[8:1]` | SC | Status Code |
| `[11:9]` | SCT | Status Code Type |
| `[13:12]` | CRD | Command Retry Delay |
| 14 | M | More |
| 15 | DNR | Do Not Retry |

内核结构：

```c
struct nvme_completion {
    union nvme_result result;  /* DW0-1 */
    __le16 sq_head;            /* DW2[15:0] */
    __le16 sq_id;              /* DW2[31:16] */
    __u16  command_id;         /* DW3[15:0] */
    __le16 status;             /* DW3[31:16] */
};
```

`nvme_try_complete_req()` 去掉 phase bit 后保存：

```c
rq->status = le16_to_cpu(status) >> 1;
```

因此内核 `nvme_req->status` 的位布局为：

| 位 | 含义 |
| --- | --- |
| `[7:0]` | SC |
| `[10:8]` | SCT |
| `[12:11]` | CRD |
| 13 | More |
| 14 | DNR |

对应常量：

```c
NVME_SC_MASK   = 0x00ff;
NVME_SCT_MASK  = 0x0700;
NVME_SCT_SC_MASK = 0x07ff;
NVME_STATUS_CRD  = 0x1800;
NVME_STATUS_MORE = 0x2000;
NVME_STATUS_DNR  = 0x4000;
```

![SQE 与 CQE 位布局](images/nvme-sqe-cqe.svg)

*图 3：64B SQE、DW0 位域、16B CQE 与 status 字段。*

### 4.3 状态码类型（SCT）

| SCT | 名称 | 说明 |
| --- | --- | --- |
| `0x0` | Generic Command Status | 通用命令错误 |
| `0x1` | Command Specific Status | 命令特定错误 |
| `0x2` | Media and Data Integrity Errors | 介质/数据完整性错误 |
| `0x3` | Path-related Status | 路径/多路径错误 |
| `0x7` | Vendor Specific | 厂商自定义 |

常见状态码（内核常量）：

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `NVME_SC_SUCCESS` | 0x00 | 成功 |
| `NVME_SC_INVALID_OPCODE` | 0x01 | 非法 opcode |
| `NVME_SC_INVALID_FIELD` | 0x02 | 非法字段 |
| `NVME_SC_CMDID_CONFLICT` | 0x03 | CID 冲突 |
| `NVME_SC_DATA_XFER_ERROR` | 0x04 | 数据传输错误 |
| `NVME_SC_INTERNAL` | 0x06 | 内部错误 |
| `NVME_SC_ABORT_REQ` | 0x07 | 命令被 Abort |
| `NVME_SC_INVALID_NS` | 0x0B | 非法 namespace |
| `NVME_SC_LBA_RANGE` | 0x80 | LBA 越界 |
| `NVME_SC_CAP_EXCEEDED` | 0x81 | 容量超限 |
| `NVME_SC_NS_NOT_READY` | 0x82 | namespace 未就绪 |
| `NVME_SC_RESERVATION_CONFLICT` | 0x83 | 预留冲突 |
| `NVME_SC_WRITE_FAULT` | 0x280 | 写故障 |
| `NVME_SC_READ_ERROR` | 0x281 | 读错误 |
| `NVME_SC_GUARD_CHECK` | 0x282 | PI Guard 校验失败 |
| `NVME_SC_APPTAG_CHECK` | 0x283 | PI App Tag 校验失败 |
| `NVME_SC_REFTAG_CHECK` | 0x284 | PI Ref Tag 校验失败 |
| `NVME_SC_COMPARE_FAILED` | 0x285 | Compare 失败 |
| `NVME_SC_UNWRITTEN_BLOCK` | 0x287 | 读取未写块 |
| `NVME_SC_ANA_PERSISTENT_LOSS` | 0x301 | ANA 永久丢失 |
| `NVME_SC_ANA_INACCESSIBLE` | 0x302 | ANA 不可访问 |
| `NVME_SC_ANA_TRANSITION` | 0x303 | ANA 状态切换中 |
| `NVME_SC_HOST_PATH_ERROR` | 0x370 | 主机路径错误 |
| `NVME_SC_HOST_ABORTED_CMD` | 0x371 | 主机主动中止 |

### 4.4 内核状态码到 blk_status 的映射

`nvme_error_status()`：

| NVMe 状态 | blk_status |
| --- | --- |
| SUCCESS | `BLK_STS_OK` |
| CAP_EXCEEDED | `BLK_STS_NOSPC` |
| LBA_RANGE / CMD_INTERRUPTED / NS_NOT_READY | `BLK_STS_TARGET` |
| BAD_ATTRIBUTES / INVALID_OPCODE / INVALID_FIELD / INVALID_NS | `BLK_STS_NOTSUPP` |
| WRITE_FAULT / READ_ERROR / UNWRITTEN_BLOCK / ACCESS_DENIED / READ_ONLY / COMPARE_FAILED | `BLK_STS_MEDIUM` |
| GUARD_CHECK / APPTAG_CHECK / REFTAG_CHECK / INVALID_PI | `BLK_STS_PROTECTION` |
| RESERVATION_CONFLICT | `BLK_STS_RESV_CONFLICT` |
| HOST_PATH_ERROR | `BLK_STS_TRANSPORT` |
| ZONE_TOO_MANY_ACTIVE | `BLK_STS_ZONE_ACTIVE_RESOURCE` |
| ZONE_TOO_MANY_OPEN | `BLK_STS_ZONE_OPEN_RESOURCE` |
| 其他 | `BLK_STS_IOERR` |

### 4.5 重试决策

`nvme_decide_disposition()`：

```text
if status == 0                              → COMPLETE
if blk_noretry_request(req)                 → COMPLETE
if status & DNR                             → COMPLETE
if retries >= nvme_max_retries              → COMPLETE
if status == AUTH_REQUIRED                  → AUTHENTICATE
if REQ_NVME_MPATH && path error             → FAILOVER
if queue dying                              → COMPLETE
否则                                         → RETRY
```

重试时：

- 读取 `CRD`（Command Retry Delay），按 `ctrl->crdt[crd-1] * 100ms` 延迟；
- `nvme_req->retries++`；
- `blk_mq_requeue_request()` 并延迟 kick 队列。

---

## 5. 数据描述符：PRP 与 SGL

### 5.0 DMA 映射基础

Linux 7.2 的 NVMe PCIe 驱动使用 blk-rq-dma 迭代器而不是直接 `dma_map_sg()`：

- `blk_rq_dma_map_iter_start()`：开始遍历请求的物理段；
- `blk_rq_dma_map_iter_next()`：移动到下一段；
- `blk_rq_dma_map_coalesce()`：判断本次映射是否已合并为单段；
- `blk_rq_dma_unmap()`：按 `struct dma_iova_state` 解除映射；
- `dma_use_iova()`：判断是否使用 IOVA（IOMMU）映射。

`struct nvme_iod` 中的 `dma_state` / `meta_dma_state` 保存这些映射状态，unmap 路径根据它们与 IOD 标志恢复。

### 5.1 PRP（Physical Region Page）

PRP 是 NVMe 最基础的数据描述方式：

- DPTR 由 PRP1、PRP2 两个 64 位物理地址组成。
- PRP1 可以带页内偏移；**只有 PRP1 允许非页对齐**。
- 如果数据传输跨两页且不超过两页，PRP2 直接指向第二页。
- 否则 PRP2 指向一个 PRP List；PRP List 是 64 位地址数组，最后一项指向下一个 PRP List。
- PRP List 本身必须页对齐。
- 每个 PRP 条目（除 PRP1 起始偏移外）必须页对齐。

驱动实现 `nvme_pci_setup_data_prp()`：

1. `prp1_dma = iter->addr`；
2. `prp_len = min(length, PAGE_SIZE - (addr & (PAGE_SIZE-1)))`，即 PRP1 覆盖到本页末；
3. 若剩余长度 ≤ 1 页，PRP2 直接指向数据；
4. 否则分配 PRP List，逐页填入 PRP 条目；
5. PRP List 填满（`PAGE_SIZE / 8` 项）时，最后一项指向新分配的下一个 PRP List，并把原最后一项搬到新表首项；
6. 写回 `cmd->common.dptr.prp1/prp2`。

常量：

```c
#define NVME_MAX_BYTES          SZ_8M      /* 单请求最大 8MiB */
#define NVME_MAX_NR_DESCRIPTORS 5          /* PRP List 页数上限 */
#define PRPS_PER_PAGE           (PAGE_SIZE / sizeof(__le64) - 1)  /* 511 */
```

`MAX_PRP_RANGE = NVME_MAX_BYTES + 2 * (PAGE_SIZE - 1)`，静态断言保证 1 个 PRP1 + 5 个 PRP List 足够覆盖最大请求。

### 5.2 SGL（Scatter Gather List）

SGL 描述符 16 字节：

```c
struct nvme_sgl_desc {
    __le64 addr;
    __le32 length;
    __u8   rsvd[3];
    __u8   type;
};
```

`type` 高 4 位为描述符类型，低 4 位为子类型：

| 类型值 | 名称 | 含义 |
| --- | --- | --- |
| `0x0` | Data Block | 指向数据块 |
| `0x2` | Segment Descriptor | 指向下一个 SGL 段 |
| `0x3` | Last Segment Descriptor | 最后一个 SGL 段 |
| `0x4` | Keyed Data Block | 带 key 的数据块（NVMe-oF） |
| `0x5` | Transport SGL Data Block | transport 自定义 |

| 子类型 | 含义 |
| --- | --- |
| `0x0` | 绝对地址 |
| `0x1` | 相对偏移（in-capsule） |
| `0xA` | transport 定义 |
| `0xF` | RDMA 远端失效 |

驱动规则：

- SQE 中 SGL 可以是单个 Data Block 描述符（内联），也可以是一个 Last Segment Descriptor，指向由 Data Block 描述符组成的 SGL 列表。
- 列表项数量上限：`NVME_MAX_SEGS = PAGE_SIZE / sizeof(struct nvme_sgl_desc)`（4096/16 = 256）。
- `nvme_pci_setup_data_sgl()`：
  - 物理段数为 1 或 DMA 可合并时，直接把一个 Data Block 描述符写入 `cmd->common.dptr.sgl`；
  - 否则分配 SGL 列表，逐段填 Data Block，并在 SQE 中写入 Last Segment Descriptor 指向该列表。

![PRP 与 SGL 数据描述](images/nvme-prp-sgl.svg)

*图 4：PRP1/PRP2、PRP List 链，以及 SGL Data Block / Segment / Last Segment 描述符。*

### 5.3 PRP 与 SGL 的选择

`nvme_pci_use_sgls()` 的判定：

```text
如果 qid == 0（Admin）                      → SGL_UNSUPPORTED
如果控制器不支持 SGL                        → SGL_UNSUPPORTED

强制 SGL（SGL_FORCED）：
  1. 请求存在页间隙（req_phys_gap_mask & (PAGE_SIZE-1)）
  2. 用户态 passthrough 命令（NVME_REQ_USERCMD）
  3. integrity segments > 1

否则 SGL_SUPPORTED：
  平均段大小 >= sgl_threshold（默认 32KiB）时使用 SGL
  否则使用 PRP
```

`nvme_map_data()` 的实际入口：

```c
if (blk_rq_nr_phys_segments(req) == 1) {
    ret = nvme_pci_setup_data_simple(req, use_sgl);
    if (ret != BLK_STS_AGAIN)
        return ret;
}
...
if (use_sgl == SGL_FORCED ||
    (use_sgl == SGL_SUPPORTED &&
     (sgl_threshold && nvme_pci_avg_seg_size(req) >= sgl_threshold)))
    return nvme_pci_setup_data_sgl(req, &iter);
return nvme_pci_setup_data_prp(req, &iter);
```

单段快速路径 `nvme_pci_setup_data_simple()`：

- `prp1_offset = bv_offset & (PAGE_SIZE - 1)`；
- `prp_possible = prp1_offset + bv_len <= PAGE_SIZE * 2`；
- 若 PRP 可行且不强制 SGL，直接填 PRP1/PRP2；
- 若强制 SGL 或 PRP 不可行，填一个 Data Block SGL 描述符；
- P2P 页走通用路径。

### 5.4 Metadata 与 PI

Metadata 有两种存放方式：

1. **独立 metadata buffer**：通过 MPTR（DW4-5）指向；
2. **扩展 LBA（extended LBA）**：metadata 与数据连续存放，LBA 大小包含 metadata。

驱动 `nvme_map_metadata()`：

```c
if ((iod->cmd.common.flags & NVME_CMD_SGL_METABUF) &&
    nvme_pci_metadata_use_sgls(req))
    return nvme_pci_setup_meta_iter(req);
return nvme_pci_setup_meta_mptr(req);
```

- 单段且非用户命令：直接使用 MPTR，依赖内核分配的固定长度。
- 多段、用户命令或 P2P：使用 `NVME_CMD_SGL_METASEG`，MPTR 指向一个只含 1 个描述符的 SGL 段；该描述符是 Data Block（单段）或 Last Segment（指向后续列表）。

PI（Protection Information）类型：

| 类型 | 说明 |
| --- | --- |
| Type 1 | 16 位 Guard + 32 位 Ref Tag + 16 位 App Tag |
| Type 2 | 16 位 Guard + 32 位 Ref Tag |
| Type 3 | 16 位 Guard |

相关 Identify Namespace 字段：

- `dpc`：Protection Information Capabilities；
- `dps`：Protection Information Type（低 3 位）与 PI First（bit3）；
- `mc`：Metadata Capabilities（bit0 extended LBA，bit1 separate metadata）；
- `flbas`：当前 LBA Format。

驱动根据 `ns->head->pi_type`、`guard_type` 设置读写命令的 PRINFO、PRACT、Guard/App/Ref 检查位与 reftag。

---

## 6. Admin 命令集

### 6.1 Admin opcode 表

| opcode | 内核常量 | 命令 |
| --- | --- | --- |
| 0x00 | `nvme_admin_delete_sq` | Delete I/O Submission Queue |
| 0x01 | `nvme_admin_create_sq` | Create I/O Submission Queue |
| 0x02 | `nvme_admin_get_log_page` | Get Log Page |
| 0x04 | `nvme_admin_delete_cq` | Delete I/O Completion Queue |
| 0x05 | `nvme_admin_create_cq` | Create I/O Completion Queue |
| 0x06 | `nvme_admin_identify` | Identify |
| 0x08 | `nvme_admin_abort_cmd` | Abort |
| 0x09 | `nvme_admin_set_features` | Set Features |
| 0x0A | `nvme_admin_get_features` | Get Features |
| 0x0C | `nvme_admin_async_event` | Async Event Request |
| 0x0D | `nvme_admin_ns_mgmt` | Namespace Management |
| 0x10 | `nvme_admin_activate_fw` | Firmware Activate |
| 0x11 | `nvme_admin_download_fw` | Firmware Image Download |
| 0x14 | `nvme_admin_dev_self_test` | Device Self-test |
| 0x15 | `nvme_admin_ns_attach` | Namespace Attachment |
| 0x18 | `nvme_admin_keep_alive` | Keep Alive |
| 0x19 | `nvme_admin_directive_send` | Directive Send |
| 0x1A | `nvme_admin_directive_recv` | Directive Receive |
| 0x1C | `nvme_admin_virtual_mgmt` | Virtualization Management |
| 0x1D | `nvme_admin_nvme_mi_send` | NVMe-MI Send |
| 0x1E | `nvme_admin_nvme_mi_recv` | NVMe-MI Receive |
| 0x7C | `nvme_admin_dbbuf` | Doorbell Buffer Config |
| 0x80 | `nvme_admin_format_nvm` | Format NVM |
| 0x81 | `nvme_admin_security_send` | Security Send |
| 0x82 | `nvme_admin_security_recv` | Security Receive |
| 0x84 | `nvme_admin_sanitize_nvm` | Sanitize |
| 0x86 | `nvme_admin_get_lba_status` | Get LBA Status |

### 6.2 关键 Admin 命令 CDW 布局

#### Delete I/O SQ（0x00）/ Delete I/O CQ（0x04）

| 字段 | 位置 |
| --- | --- |
| QID | CDW10 `[15:0]` |

#### Create I/O SQ（0x01）

| 字段 | 位置 |
| --- | --- |
| PRP1 | DW6-7，SQ 基地址 |
| SQID | CDW10 `[15:0]` |
| QSIZE | CDW10 `[31:16]` |
| PC | CDW11 bit0 |
| QPRIO | CDW11 `[2:1]` |
| CQID | CDW11 `[31:16]` |

#### Create I/O CQ（0x05）

| 字段 | 位置 |
| --- | --- |
| PRP1 | DW6-7，CQ 基地址 |
| CQID | CDW10 `[15:0]` |
| QSIZE | CDW10 `[31:16]` |
| PC | CDW11 bit0 |
| IEN | CDW11 bit1 |
| IV | CDW11 `[31:16]` |

#### Identify（0x06）

| 字段 | 位置 |
| --- | --- |
| CNS | CDW10 `[7:0]` |
| CNTID | CDW10 `[31:16]` |
| CNSSID | CDW11 `[15:0]` |
| CSI | CDW11 `[31:24]` |
| 数据缓冲区 | DPTR（PRP/SGL），4096 字节 |

Identify CNS 子命令：

| CNS | 内核常量 | 返回结构 |
| --- | --- | --- |
| 0x00 | `NVME_ID_CNS_NS` | Identify Namespace |
| 0x01 | `NVME_ID_CNS_CTRL` | Identify Controller |
| 0x02 | `NVME_ID_CNS_NS_ACTIVE_LIST` | 活跃 namespace 列表 |
| 0x03 | `NVME_ID_CNS_NS_DESC_LIST` | Namespace Identification Descriptor List |
| 0x05 | `NVME_ID_CNS_CS_NS` | 命令集特定 Namespace |
| 0x06 | `NVME_ID_CNS_CS_CTRL` | 命令集特定 Controller |
| 0x07 | `NVME_ID_CNS_NS_ACTIVE_LIST_CS` | 命令集特定活跃列表 |
| 0x08 | `NVME_ID_CNS_NS_CS_INDEP` | 命令集无关 Namespace |
| 0x10 | `NVME_ID_CNS_NS_PRESENT_LIST` | Present namespace 列表 |
| 0x11 | `NVME_ID_CNS_NS_PRESENT` | Present namespace |
| 0x12 | `NVME_ID_CNS_CTRL_NS_LIST` | Controller 可见 namespace 列表 |
| 0x13 | `NVME_ID_CNS_CTRL_LIST` | Controller 列表 |
| 0x15 | `NVME_ID_CNS_SCNDRY_CTRL_LIST` | Secondary Controller 列表 |
| 0x16 | `NVME_ID_CNS_NS_GRANULARITY` | Namespace Granularity |
| 0x17 | `NVME_ID_CNS_UUID_LIST` | UUID List |
| 0x19 | `NVME_ID_CNS_ENDGRP_LIST` | Endurance Group List |

#### Abort（0x08）

| 字段 | 位置 |
| --- | --- |
| SQID | CDW10 `[15:0]` |
| CID | CDW10 `[31:16]` |

#### Set Features（0x09）/ Get Features（0x0A）

| 字段 | 位置 |
| --- | --- |
| FID | CDW10 `[7:0]` |
| SV（Save） | CDW10 bit31（Set Features） |
| Feature 特定数据 | CDW11..CDW15 或数据缓冲区 |

内核 `struct nvme_features` 把 CDW10 称为 `fid`，CDW11-15 称为 `dword11..dword15`。

#### Async Event Request（0x0C）

无命令字段。控制器在事件发生时，用该命令的 CQE 返回 32 位 AER 结果。

#### Doorbell Buffer Config（0x7C）

| 字段 | 位置 |
| --- | --- |
| PRP1 | Doorbell buffer 基地址 |
| PRP2 | Event index buffer 基地址 |

#### Format NVM（0x80）

| 字段 | 位置 |
| --- | --- |
| LBAF | CDW10 `[3:0]` |
| MSET | CDW10 `[7:4]` |
| PI | CDW10 `[10:8]` |
| SES | CDW10 `[13:11]` |

#### Sanitize（0x84）

| 字段 | 位置 |
| --- | --- |
| SANACT | CDW10 `[2:0]` |
| AUSE | CDW10 bit3 |
| OIPBP | CDW10 bit4 |
| OVRPAT | CDW10 `[31:8]` |

#### Get Log Page（0x02）

| 字段 | 位置 |
| --- | --- |
| LID | CDW10 `[7:0]` |
| LSP | CDW10 `[11:8]` |
| NUMDL | CDW10 `[31:16]` |
| NUMDU | CDW11 `[15:0]` |
| LSI | CDW11 `[31:16]` |
| LPOL | CDW12 |
| LPOU | CDW13 |
| CSI | CDW14 `[31:24]` |

### 6.3 Feature ID

驱动使用或识别的 Feature：

| FID | 名称 | 用途 |
| --- | --- | --- |
| 0x01 | Arbitration | 未直接使用（CC.AMS=RR） |
| 0x02 | Power Management | suspend/resume 设置 PS |
| 0x03 | LBA Range Type | 未使用 |
| 0x04 | Temperature Threshold | hwmon 配置 |
| 0x05 | Error Recovery | 未使用 |
| 0x06 | Volatile Write Cache | 读取 VWC |
| 0x07 | Number of Queues | I/O 队列协商 |
| 0x08 | Interrupt Coalescing | 未使用 |
| 0x09 | Interrupt Vector Configuration | 未使用 |
| 0x0A | Write Atomicity | 未使用 |
| 0x0B | Async Event Configuration | AEN 订阅 |
| 0x0C | Autonomous Power State Transition | APST |
| 0x0D | Host Memory Buffer | HMB |
| 0x0E | Timestamp | 配置时间戳 |
| 0x0F | Keep Alive Timer | fabrics KATO |
| 0x10 | Host Controlled Thermal Management | 未使用 |
| 0x11 | Non-operational Power State Config | 未使用 |
| 0x12 | Read Recovery Level | 未使用 |
| 0x13 | Predictable Latency Mode Config | 未使用 |
| 0x14 | Predictable Latency Mode Window | 未使用 |
| 0x16 | Host Behavior Support | ACRE/LBAFEE |
| 0x17 | Sanitize Config | 未使用 |
| 0x1D | Flexible Data Placement | FDP |
| 0x80 | Software Progress Marker | 未使用 |
| 0x81 | Host Identifier | 未使用 |
| 0x82 | Reservation Notification Mask | PR |
| 0x83 | Reservation Persistence | PR |
| 0x84 | Write Protection | 未使用 |

### 6.4 Log Page ID

| LID | 名称 | 驱动使用 |
| --- | --- | --- |
| 0x00 | Supported Log Pages | 未使用 |
| 0x01 | Error Information | 未使用 |
| 0x02 | SMART / Health Information | hwmon |
| 0x03 | Firmware Slot Information | 固件激活 |
| 0x04 | Changed Namespace List | AEN 后清理 |
| 0x05 | Command Effects Log | 命令效果/队列冻结 |
| 0x06 | Device Self-test | 未使用 |
| 0x07 | Telemetry Host-Initiated | 未使用 |
| 0x08 | Telemetry Controller-Initiated | 未使用 |
| 0x09 | Endurance Group Information | 未使用 |
| 0x0C | Asymmetric Namespace Access | 多路径 |
| 0x12 | Features Supported | 未使用 |
| 0x16 | Replicated Namespace Information | 未使用 |
| 0x20 | FDP Configurations | FDP |
| 0x70 | Discovery | fabrics |
| 0x80 | Reservation Notification | PR |

### 6.5 Async Event（AEN）

AEN 命令（opcode 0x0C）常驻 Admin SQ。控制器在事件发生时完成该命令，CQE 的 Result 字段编码：

| 位 | 名称 | 含义 |
| --- | --- | --- |
| `[2:0]` | AER Type | 0=Error，1=SMART，2=Notice，6=I/O Command Set Specific，7=Vendor |
| `[15:8]` | AER Subtype / Info | 类型相关 |

Notice 子类型：

| 值 | 常量 | 含义 |
| --- | --- | --- |
| 0x00 | `NVME_AER_NOTICE_NS_CHANGED` | Namespace 属性变化 |
| 0x01 | `NVME_AER_NOTICE_FW_ACT_STARTING` | 固件激活开始 |
| 0x03 | `NVME_AER_NOTICE_ANA` | ANA 变化 |
| 0xF0 | `NVME_AER_NOTICE_DISC_CHANGED` | Discovery 日志变化 |

AEN 配置（Set Features FID=0x0B）订阅位：

| 位 | 事件 |
| --- | --- |
| 8 | Namespace Attribute Notices |
| 9 | Firmware Activation Notices |
| 11 | ANA Change Notices |
| 31 | Discovery Log Change Notices |

控制器通过 Identify Controller 的 `oaes` 声明支持哪些 AEN；驱动取交集后写入。

`nvme_complete_async_event()` 处理：

- `NVME_AER_NOTICE`：
  - NS_CHANGED → 设置事件位并 `nvme_queue_scan()`；
  - FW_ACT_STARTING → 状态切 RESETTING，调度 `fw_act_work`；
  - ANA → 调度 `ana_work`；
  - DISC_CHANGED → 记录 `aen_result`；
- `NVME_AER_ERROR` 且 subtype 为 persistent internal error → 直接复位控制器；
- SMART/CSS/VS → 记录结果并通过 uevent 通知用户态；
- 处理完后，若控制器仍 LIVE，重新提交 AEN 命令。

### 6.6 Keep Alive

- Keep Alive（opcode 0x18）是 Fabrics 必需、PCIe 可选的能力。
- 控制器 KAS（Identify Controller `kas`）表示支持；KATO（Set Features 0x0F）设置超时。
- PCIe transport 通常 `ctrl->kato == 0`，`nvme_start_keep_alive()` 直接返回，不发 KA 命令。
- 若用户通过 passthrough 设置 KATO，`nvme_passthru_end()` 会更新 keep-alive 周期。
- TBKAS（Traffic Based Keep Alive）置位时，工作周期减半。

### 6.7 固件下载与激活

- `Firmware Image Download`（0x11）：分片下载，CDW10=NUMD，CDW11=OFST。
- `Firmware Activate`（0x10）：CDW10 选择 slot 与 action。
- 控制器通过 AEN `FW_ACT_STARTING` 通知主机；驱动把状态切到 RESETTING 并调度 `fw_act_work`。
- 激活期间轮询 CSTS.PP（Processing Paused），超时则复位。
- 完成后读取 Firmware Slot Log 并清 AER。

### 6.8 Namespace 管理与 Attach

- `Namespace Management`（0x0D）：创建/删除 namespace，CDW10.SEL 选择操作。
- `Namespace Attachment`（0x15）：把 namespace 附加到 controller。
- 规范还定义了 Identify CNS=0x10/0x11（Present Namespace List）和 0x12（Controller Namespace List）等结构；Linux host 的扫描路径主要使用 CNS=0x02/0x03/0x08，这些管理命令通常由用户态 `nvme-cli` 通过 passthrough 发送。

---

## 7. NVM 命令集

### 7.1 I/O opcode 表

| opcode | 内核常量 | 命令 |
| --- | --- | --- |
| 0x00 | `nvme_cmd_flush` | Flush |
| 0x01 | `nvme_cmd_write` | Write |
| 0x02 | `nvme_cmd_read` | Read |
| 0x04 | `nvme_cmd_write_uncor` | Write Uncorrectable |
| 0x05 | `nvme_cmd_compare` | Compare |
| 0x08 | `nvme_cmd_write_zeroes` | Write Zeroes |
| 0x09 | `nvme_cmd_dsm` | Dataset Management |
| 0x0C | `nvme_cmd_verify` | Verify |
| 0x0D | `nvme_cmd_resv_register` | Reservation Register |
| 0x0E | `nvme_cmd_resv_report` | Reservation Report |
| 0x11 | `nvme_cmd_resv_acquire` | Reservation Acquire |
| 0x12 | `nvme_cmd_io_mgmt_recv` | I/O Management Receive |
| 0x15 | `nvme_cmd_resv_release` | Reservation Release |
| 0x79 | `nvme_cmd_zone_mgmt_send` | Zone Management Send |
| 0x7A | `nvme_cmd_zone_mgmt_recv` | Zone Management Receive |
| 0x7D | `nvme_cmd_zone_append` | Zone Append |

### 7.2 Read / Write 命令

```c
struct nvme_rw_command {
    __u8            opcode;
    __u8            flags;
    __u16           command_id;
    __le32          nsid;
    __le32          cdw2;
    __le32          cdw3;
    __le64          metadata;
    union nvme_data_ptr dptr;
    __le64          slba;      /* 起始 LBA */
    __le16          length;    /* NLB，0-based */
    __le16          control;   /* LR/FUA/PRINFO/DTYPE */
    __le32          dsmgmt;    /* 访问频率/顺序/压缩提示 */
    __le32          reftag;
    __le16          lbat;
    __le16          lbatm;
};
```

关键字段：

| 字段 | 说明 |
| --- | --- |
| NSID | 目标 namespace |
| SLBA | 64 位起始逻辑块地址 |
| NLB | 传输块数减 1；0 表示 1 块 |
| LR | Limited Retry，限制重试 |
| FUA | Force Unit Access，强制写穿 |
| PRINFO | PI 检查/处理信息 |
| DTYPE | Directive Type（Streams/Placement） |
| DSMGMT | 访问频率、延迟、顺序、压缩提示 |
| reftag/lbat/lbatm | PI Ref/App Tag |

驱动 `nvme_setup_rw()`：

- `REQ_FUA` → `NVME_RW_FUA`；
- `REQ_FAILFAST_DEV | REQ_RAHEAD` → `NVME_RW_LR`；
- `REQ_RAHEAD` → `NVME_RW_DSM_FREQ_PREFETCH`；
- 写流（Streams）→ DTYPE + DSMGMT 高位；
- PI → PRINFO 检查位、PRACT、reftag/app tag；
- `length = (bytes >> lba_shift) - 1`。

### 7.3 Flush

```c
cmnd->common.opcode = nvme_cmd_flush;
cmnd->common.nsid = nsid;
```

无数据缓冲区；用于把易失写缓存刷到介质。

### 7.4 Dataset Management（DSM / Discard）

```c
struct nvme_dsm_cmd {
    ...
    __le32 nr;          /* 范围数 - 1 */
    __le32 attributes;  /* bit2 = AD */
    ...
};

struct nvme_dsm_range {
    __le32 cattr;
    __le32 nlb;
    __le64 slba;
};
```

- 驱动设置 `nr = segments - 1`，`attributes = NVME_DSMGMT_AD`。
- 最多 `NVME_DSM_MAX_RANGES = 256` 个范围。
- 由于部分设备不检查 `nr` 而按最大长度 DMA，驱动总是分配 256 个范围的缓冲区。
- 分配失败时回退到 `ctrl->discard_page`（每控制器一页）。

### 7.5 Write Zeroes

```c
struct nvme_write_zeroes_cmd {
    ...
    __le64 slba;
    __le16 length;
    __le16 control;
    ...
};
```

- `NVME_WZ_DEAC`（bit9）表示允许控制器撤销映射（deallocate）。
- 若 namespace 支持 DEAC 且请求未设置 `REQ_NOUNMAP`，驱动置 DEAC。
- `NVME_QUIRK_DEALLOCATE_ZEROES` 的控制器直接用 DSM 代替 Write Zeroes。

### 7.6 Compare / Write Uncorrectable / Verify

- Compare（0x05）：比较设备数据与主机缓冲区，失败返回 `NVME_SC_COMPARE_FAILED`。
- Write Uncorrectable（0x04）：把指定 LBA 范围标记为不可纠正，用于测试。
- Verify（0x0C）：校验介质数据。
- 这三条命令复用 Read/Write 的 `nvme_rw_command` 布局（SLBA、NLB、control 等字段）。

### 7.7 持久化预留（Reservations）

| 命令 | 作用 |
| --- | --- |
| Reservation Register（0x0D） | 注册/取消注册预留键 |
| Reservation Acquire（0x11） | 获取预留 |
| Reservation Release（0x15） | 释放预留 |
| Reservation Report（0x0E） | 查询预留状态 |

由 `drivers/nvme/host/pr.c` 实现，支持 Type 1-6 预留。

### 7.8 Zoned Namespace 命令

| 命令 | opcode | 作用 |
| --- | --- | --- |
| Zone Management Send | 0x79 | Close/Finish/Open/Reset/Offline/Set Desc Ext |
| Zone Management Receive | 0x7A | Report Zones |
| Zone Append | 0x7D | 追加写，返回实际 LBA |

- Zone Management Send 的 `zsa` 字段选择动作（`NVME_ZONE_CLOSE` 等）。
- Zone Append 的 `control` 可带 `NVME_RW_APPEND_PIREMAP`。
- CDW 布局：
  - Zone Management Send：SLBA = CDW10-11，ZSA = CDW13 `[7:0]`，Select All = CDW13 `[15:8]`；
  - Zone Management Receive：NUMD = CDW12，ZRA = CDW13 `[7:0]`，ZRASF = CDW13 `[15:8]`，PR = CDW13 `[23:16]`；
  - Zone Append：复用 Read/Write 命令布局，SLBA 表示 zone 内追加位置，CQE Result 返回实际写入 LBA。
- 驱动从 Identify Controller ZNS（CNS=0x06 + CSI=ZNS）读取 `zasl`：
  - `zasl != 0`：`max_zone_append = 1 << (zasl + 3)`；
  - `zasl == 0`：`max_zone_append = max_hw_sectors`。
- `nvme_ns_report_zones()` 通过 Zone Management Receive 读取 zone descriptor。

### 7.9 FDP（Flexible Data Placement）

- `I/O Management Receive`（0x12）：获取 Reclaim Unit Handle 状态。
- Identify Controller / FDP Config Log 获取 FDP 配置。
- 驱动支持 FDP 的枚举与 sysfs 暴露。

---

## 8. 驱动核心数据结构

### 8.1 `struct nvme_dev`

PCIe transport 的私有设备，内嵌通用 `nvme_ctrl`：

```c
struct nvme_dev {
    struct nvme_queue *queues;
    struct blk_mq_tag_set tagset;
    struct blk_mq_tag_set admin_tagset;
    u32 __iomem *dbs;
    struct device *dev;
    unsigned online_queues;
    unsigned max_qid;
    unsigned io_queues[HCTX_MAX_TYPES];
    unsigned int num_vecs;
    u32 q_depth;
    int io_sqes;
    u32 db_stride;
    void __iomem *bar;
    unsigned long bar_mapped_size;
    struct mutex shutdown_lock;
    bool subsystem;
    u64 cmb_size;
    bool cmb_use_sqes;
    u32 cmbsz;
    u32 cmbloc;
    struct nvme_ctrl ctrl;
    u32 last_ps;
    bool hmb;
    struct sg_table *hmb_sgt;
    mempool_t *dmavec_mempool;

    /* shadow doorbell buffer support */
    __le32 *dbbuf_dbs;
    dma_addr_t dbbuf_dbs_dma_addr;
    __le32 *dbbuf_eis;
    dma_addr_t dbbuf_eis_dma_addr;

    /* host memory buffer support */
    u64 host_mem_size;
    u32 nr_host_mem_descs;
    u32 host_mem_descs_size;
    dma_addr_t host_mem_descs_dma;
    struct nvme_host_mem_buf_desc *host_mem_descs;
    void **host_mem_desc_bufs;

    unsigned int nr_allocated_queues;
    unsigned int nr_write_queues;
    unsigned int nr_poll_queues;
    struct nvme_descriptor_pools descriptor_pools[];
};
```

关键字段说明：

| 字段 | 说明 |
| --- | --- |
| `queues` | 所有队列数组，大小 `nr_allocated_queues` |
| `tagset` / `admin_tagset` | I/O / Admin blk-mq tag set |
| `dbs` | Doorbell 基址（BAR + 0x1000） |
| `online_queues` | 已创建成功的队列数（含 admin） |
| `max_qid` | 本次配置的最大 qid |
| `io_queues[]` | 按 HCTX 类型统计的 I/O 队列数 |
| `num_vecs` | MSI-X/MSI 向量数 |
| `q_depth` | I/O 队列深度 |
| `io_sqes` | I/O SQE 大小 log2（通常 6，Apple quirk 为 7） |
| `db_stride` | doorbell 步长，单位 u32 |
| `shutdown_lock` | 保护 BAR 映射与队列拆除 |
| `subsystem` | 支持 NSSR |
| `descriptor_pools[]` | per-NUMA 的 PRP/SGL descriptor dma_pool |
| `nr_allocated_queues` | 队列数组容量 |
| `nr_write_queues` / `nr_poll_queues` | 模块参数快照 |

### 8.2 `struct nvme_queue`

```c
struct nvme_queue {
    struct nvme_dev *dev;
    struct nvme_descriptor_pools descriptor_pools;
    spinlock_t sq_lock;
    void *sq_cmds;
    spinlock_t cq_poll_lock ____cacheline_aligned_in_smp;
    struct nvme_completion *cqes;
    dma_addr_t sq_dma_addr;
    dma_addr_t cq_dma_addr;
    u32 __iomem *q_db;
    u32 q_depth;
    u16 cq_vector;
    u16 sq_tail;
    u16 last_sq_tail;
    u16 cq_head;
    u16 qid;
    u8 cq_phase;
    u8 sqes;
    unsigned long flags;
    __le32 *dbbuf_sq_db;
    __le32 *dbbuf_cq_db;
    __le32 *dbbuf_sq_ei;
    __le32 *dbbuf_cq_ei;
    struct completion delete_done;
};
```

标志位：

| 标志 | 含义 |
| --- | --- |
| `NVMEQ_ENABLED` | 队列已启用，可提交请求 |
| `NVMEQ_SQ_CMB` | SQ 位于 CMB |
| `NVMEQ_DELETE_ERROR` | 删除队列时出错 |
| `NVMEQ_POLLED` | 轮询队列，无中断 |

### 8.3 `struct nvme_iod`

每个请求的私有数据，挂在 blk-mq 请求的 PDU 中：

```c
struct nvme_iod {
    struct nvme_request req;
    struct nvme_command cmd;
    u8 flags;
    u8 nr_descriptors;

    size_t total_len;
    struct dma_iova_state dma_state;
    void *descriptors[NVME_MAX_NR_DESCRIPTORS];
    struct nvme_dma_vec *dma_vecs;
    unsigned int nr_dma_vecs;

    dma_addr_t meta_dma;
    size_t meta_total_len;
    struct dma_iova_state meta_dma_state;
    struct nvme_sgl_desc *meta_descriptor;
};
```

`flags` 位：

| 位 | 含义 |
| --- | --- |
| `IOD_ABORTED` | 超时处理已 Abort 过 |
| `IOD_SMALL_DESCRIPTOR` | 使用 small dma_pool |
| `IOD_SINGLE_SEGMENT` | 单段 DMA 映射 |
| `IOD_DATA_P2P` | 数据是 P2P 内存 |
| `IOD_META_P2P` | Metadata 是 P2P 内存 |
| `IOD_DATA_MMIO` | 数据是 MMIO 内存 |
| `IOD_META_MMIO` | Metadata 是 MMIO |
| `IOD_SINGLE_META_SEGMENT` | Metadata 使用单段 MPTR |

### 8.4 `struct nvme_ctrl`

通用控制器，核心层与 transport 共享。重点字段分组：

| 分组 | 字段 |
| --- | --- |
| 状态/同步 | `state`、`lock`、`scan_lock`、`srcu`、`state_wq` |
| 队列/tag | `admin_q`、`tagset`、`admin_tagset`、`queue_count` |
| 设备 | `dev`、`device`、`ctrl_device`、`instance`、`numa_node` |
| 能力缓存 | `cap`、`vs`、`oacs`、`oncs`、`sgls`、`ctratt`、`oaes`、`vwc`、`npss`、`apsta`、`hmpre/hmmin/hmminds/hmmaxd` |
| 超时 | `admin_timeout`、`io_timeout`、`kato`、`shutdown_timeout` |
| 工作项 | `reset_work`、`scan_work`、`async_event_work`、`ka_work`、`fw_act_work`、`ana_work` |
| 电源 | `ps_max_latency_us`、`apst_enabled`、`psd[32]` |
| 多路径 | `anacap`、`anatt`、`ana_log_buf`、`ana_work` |
| 认证 | `dhchap_*`、`tls_*` |

### 8.5 其他结构

| 结构 | 作用 |
| --- | --- |
| `nvme_request` | 每个请求的通用部分：cmd 指针、result、status、retries、genctr |
| `nvme_ns` | 某个 controller 下的 namespace 实例 |
| `nvme_ns_head` | 子系统级 namespace 锚点，多路径共享 |
| `nvme_subsystem` | NVM Subsystem，共享 serial/model/firmware/CMIC |
| `nvme_ctrl_ops` | transport 回调表 |
| `nvme_descriptor_pools` | per-NUMA 的 large/small dma_pool |

### 8.6 队列与锁

- `sq_lock`：保护 SQ tail、SQ 拷贝与 doorbell 写。
- `cq_poll_lock`：保护 poll 队列的 CQ 收割。
- `shutdown_lock`：串行化 `nvme_dev_disable()`、`nvme_setup_io_queues()`、BAR remap 与 remove。
- `ctrl->lock`：保护状态机迁移。
- `namespaces_lock` / `scan_lock`：保护 namespace 列表与扫描。

---

## 9. 控制器状态机

### 9.1 状态定义

| 状态 | 含义 |
| --- | --- |
| `NVME_CTRL_NEW` | 刚分配，尚未连接 |
| `NVME_CTRL_LIVE` | 已连接，可处理 I/O |
| `NVME_CTRL_RESETTING` | 正在复位或已调度复位 |
| `NVME_CTRL_CONNECTING` | 正在重新初始化传输 |
| `NVME_CTRL_DELETING` | 正在删除，I/O 会失败 |
| `NVME_CTRL_DELETING_NOIO` | 删除中，异步事件处理完毕，等待 namespace 移除 |
| `NVME_CTRL_DEAD` | 设备不可达/无响应，终态 |

### 9.2 合法迁移

`nvme_change_ctrl_state()` 只允许以下迁移：

| 目标状态 | 允许的源状态 |
| --- | --- |
| LIVE | CONNECTING |
| RESETTING | NEW、LIVE |
| CONNECTING | NEW、RESETTING |
| DELETING | LIVE、RESETTING、CONNECTING |
| DELETING_NOIO | DELETING、DEAD |
| DEAD | DELETING |

注意：

- PCIe probe 走 `NEW → CONNECTING → LIVE`。
- 复位走 `LIVE → RESETTING → CONNECTING → LIVE`。
- 移除走 `LIVE/RESETTING/CONNECTING → DELETING → DEAD`。
- `DELETING_NOIO` 主要由 core 的 `nvme_remove_namespaces()` 使用，PCIe remove 不显式进入该状态。

### 9.3 状态迁移图

```text
                    nvme_probe
                        │
                        ▼
                    ┌───────┐
                    │  NEW  │
                    └───┬───┘
                        │ change(CONNECTING)
                        ▼
                  ┌────────────┐
       ┌─────────▶│ CONNECTING │──────────┐
       │          └─────┬──────┘          │
       │                │ change(LIVE)    │
       │                ▼                 │
       │          ┌───────────┐           │
       │          │   LIVE    │           │
       │          └─┬───────┬─┘           │
       │            │       │             │
       │   reset    │       │  remove     │
       │            ▼       ▼             │
       │      ┌───────────┐ ┌──────────┐  │
       └──────│ RESETTING │ │ DELETING │◀─┘
              └───────────┘ └────┬─────┘
                                 │
                                 ▼
                             ┌──────┐
                             │ DEAD │
                             └──────┘
```

---

![NVMe 控制器状态机](images/nvme-state-machine.svg)

*图 5：NEW / CONNECTING / LIVE / RESETTING / DELETING / DELETING_NOIO / DEAD 的合法迁移。*

## 10. 初始化流程

### 10.0 PCI 驱动注册与匹配

模块入口 `nvme_init()` 注册 `struct pci_driver nvme_driver`：

```c
static struct pci_driver nvme_driver = {
    .name        = "nvme",
    .id_table    = nvme_id_table,
    .probe       = nvme_probe,
    .remove      = nvme_remove,
    .shutdown    = nvme_shutdown,
    .driver      = {
        .probe_type = PROBE_PREFER_ASYNCHRONOUS,
#ifdef CONFIG_PM_SLEEP
        .pm         = &nvme_dev_pm_ops,
#endif
    },
    .sriov_configure = pci_sriov_configure_simple,
    .err_handler     = &nvme_err_handler,
};
```

匹配规则：

1. `nvme_id_table` 中的具体 `PCI_VDEVICE(vendor, device)` 条目，`driver_data` 携带该型号的 quirk 位图；
2. 表尾的 `PCI_DEVICE_CLASS(PCI_CLASS_STORAGE_EXPRESS, 0xffffff)` 作为兜底，匹配任何 NVMe PCI 类设备；
3. 匹配成功后 PCI core 调用 `nvme_probe()`；
4. 设备拔出/解绑调用 `nvme_remove()`，系统关机调用 `nvme_shutdown()`；
5. `nvme_exit()` 注销 PCI driver 并 `flush_workqueue(nvme_wq)`。

`probe_type = PROBE_PREFER_ASYNCHRONOUS` 允许多个 NVMe 设备并行 probe；`nvme_probe()` 中最后 `flush_work(&scan_work)` 保证 probe 返回前 namespace 已扫描完成。

### 10.1 `nvme_probe()` 总览

```text
nvme_probe(pdev, id)
│
├─ nvme_pci_alloc_dev()
│  ├─ kzalloc_node(struct_size(nvme_dev, descriptor_pools, nr_node_ids))
│  ├─ INIT_WORK(reset_work)
│  ├─ mutex_init(shutdown_lock)
│  ├─ nr_write_queues / nr_poll_queues = 模块参数
│  ├─ nr_allocated_queues = nvme_max_io_queues() + 1
│  ├─ kcalloc_node(queues)
│  ├─ get_device(&pdev->dev)
│  ├─ quirks = id->driver_data
│  │        | check_vendor_combination_bug()
│  │        | ACPI simple suspend
│  │        | detect_dynamic_quirks()
│  ├─ nvme_init_ctrl() → ctrl->state = NEW
│  ├─ dma_set_mask_and_coherent(64bit / 48bit quirk)
│  ├─ dma_set_min_align_mask(PAGE_SIZE-1)
│  ├─ ctrl->max_hw_sectors = min(8MiB>>9, dma_opt_mapping_size>>9)
│  ├─ ctrl->max_segments = NVME_MAX_SEGS
│  └─ ctrl->max_integrity_segments = 1
│
├─ nvme_add_ctrl()
├─ nvme_dev_map()
│  ├─ pci_request_mem_regions(pdev, "nvme")
│  └─ nvme_remap_bar(NVME_REG_DBS + 4096)   /* 0x2000 */
│
├─ nvme_pci_alloc_iod_mempool()             /* nvme_dma_vec mempool */
├─ nvme_pci_enable()
│  ├─ pci_enable_device_mem()
│  ├─ pci_set_master()
│  ├─ readl(CSTS) == -1 ? -ENODEV
│  ├─ pci_alloc_irq_vectors(pdev, 1, 1, ALL_TYPES)
│  ├─ ctrl->cap = readq(CAP)
│  ├─ q_depth = min(CAP.MQES + 1, io_queue_depth)
│  ├─ db_stride = 1 << CAP.DSTRD
│  ├─ dbs = bar + 0x1000
│  ├─ io_sqes = NVME_NVM_IOSQES (或 quirk 7)
│  ├─ q_depth quirks（QDEPTH_ONE/PM1725/SHARED_TAGS）
│  ├─ ctrl->sqsize = q_depth - 1
│  ├─ nvme_map_cmb()
│  ├─ pci_save_state()
│  └─ nvme_pci_configure_admin_queue()
│     ├─ nvme_remap_bar(db_bar_size(0))
│     ├─ subsystem = (VS >= 1.1) ? CAP.NSSRS : 0
│     ├─ if (subsystem && CSTS.NSSRO) writel(NSSRO, CSTS)  /* 清标志 */
│     ├─ nvme_disable_ctrl(shutdown=false)
│     │  └─ 失败时 pcie_reset_flr() + pci_restore_state() + 重试
│     ├─ nvme_alloc_queue(0, NVME_AQ_DEPTH=32)
│     ├─ AQA = (31) | (31 << 16)
│     ├─ ASQ = admin SQ DMA
│     ├─ ACQ = admin CQ DMA
│     ├─ nvme_enable_ctrl()
│     ├─ nvme_init_queue(admin)
│     └─ queue_request_irq(admin)
│
├─ nvme_alloc_admin_tag_set()
│  ├─ queue_depth = NVME_AQ_MQ_TAG_DEPTH = 30
│  ├─ nr_hw_queues = 1
│  └─ timeout = NVME_ADMIN_TIMEOUT = 60s
│
├─ nvme_change_ctrl_state(CONNECTING)
├─ nvme_init_ctrl_finish(false)
│  ├─ 读 VS
│  ├─ sqsize = min(CAP.MQES, sqsize)
│  ├─ nvme_init_identify()
│  │  ├─ Identify Controller (CNS=1)
│  │  ├─ core quirks、subsystem、effects log
│  │  ├─ 缓存 oacs/oncs/oaes/ctratt/sgls/mdts…
│  │  └─ 缓存 APST/HMB/CRDT/KAS…
│  ├─ nvme_configure_apst()
│  ├─ nvme_configure_timestamp()
│  ├─ nvme_configure_host_options()
│  ├─ nvme_configure_opal()
│  ├─ nvme_hwmon_init()
│  └─ nvme_start_keep_alive()
│
├─ max_integrity_segments = meta SGL ? NVME_MAX_META_SEGS : 1
├─ nvme_dbbuf_dma_alloc()
├─ nvme_setup_host_mem()
├─ nvme_update_attrs()
├─ nvme_setup_io_queues()
│  ├─ nvme_set_queue_count()                /* Set Features NUM_QUEUES */
│  ├─ nvme_setup_irqs()
│  ├─ nvme_create_io_queues()
│  │  ├─ nvme_alloc_queue(i, q_depth)
│  │  ├─ adapter_alloc_cq()
│  │  ├─ adapter_alloc_sq()
│  │  ├─ nvme_init_queue()
│  │  └─ queue_request_irq()
│  └─ 必要时降队列数重试
│
├─ if (online_queues > 1)
│  ├─ nvme_alloc_io_tag_set()
│  └─ nvme_dbbuf_set()
│
├─ nvme_change_ctrl_state(LIVE)
├─ pci_set_drvdata()
├─ nvme_start_ctrl()
│  ├─ nvme_enable_aen()
│  ├─ nvme_queue_scan()
│  └─ nvme_unquiesce_io_queues()
└─ nvme_put_ctrl(); flush_work(scan_work)
```

### 10.2 Admin 队列配置细节

`nvme_pci_configure_admin_queue()` 的几个协议要点：

1. **BAR 重映射**：admin 队列只需要 qid 0 的 doorbell，`db_bar_size(dev, 0) = 0x1000 + (0+1)*8*db_stride`。
2. **NSSRO 清除**：如果控制器支持 NSSR 且 CSTS.NSSRO 已置位，先写 1 清除，再禁用控制器。
3. **控制器禁用**：`nvme_disable_ctrl(shutdown=false)` 清除 CC.EN，等待 CSTS.RDY=0，超时为 `(CAP.TO + 1) / 2` 秒（`nvme_wait_ready()` 的单位是秒）。
4. **FLR 兜底**：若禁用等待 RDY 超时，调用 `pcie_reset_flr()`、`pci_restore_state()`，再次尝试禁用。
5. **AQA/ASQ/ACQ**：写寄存器后才置 CC.EN。
6. **中断**：admin CQ 使用 vector 0；即使稍后重新分配向量，admin 始终占用 vector 0（`pre_vectors=1`）。

### 10.3 Identify Controller

`nvme_init_identify()` 读取 4096 字节 `struct nvme_id_ctrl`，驱动的关键解析：

| 字段 | 用途 |
| --- | --- |
| `vid` / `ssvid` / `sn` / `mn` / `fr` | 设备标识、subsystem、core quirks 匹配 |
| `cntlid` | controller ID |
| `ver` | 控制器支持的最高 NVMe 版本 |
| `rtd3e` | D3 进入延迟 → shutdown_timeout |
| `oaes` | 异步事件支持 |
| `ctratt` | 128-bit ID、NVM Sets、ELBAS 等 |
| `oacs` | 可选 Admin 命令（Security、NS Management、DBBUF 等） |
| `acl` | Abort 命令上限 → `abort_limit = acl + 1` |
| `mdts` | 最大数据传输大小 |
| `lpa` | 是否支持 Command Effects Log |
| `npss` / `apsta` / `psd[32]` | 电源状态与 APST |
| `wctemp` / `cctemp` | 温度阈值 |
| `hmpre` / `hmmin` / `hmminds` / `hmmaxd` | HMB |
| `kas` | Keep Alive 支持 |
| `sanicap` | Sanitize 能力 |
| `sqes` / `cqes` | SQE/CQE 大小（驱动主要用 CAP/固定值） |
| `nn` | namespace 数量 |
| `oncs` | 可选 NVM 命令 |
| `vwc` | 易失写缓存 |
| `awun` / `awupf` | 原子写单元 |
| `sgls` | SGL 支持 |
| `mnan` | 最大 namespace 数 |
| `subnqn` | NQN |
| `ioccsz` / `iorcsz` / `icdoff` / `maxcmd` | Fabrics 字段 |
| `dctype` | Discovery Controller 类型 |

### 10.3.1 Identify Namespace 关键字段

`struct nvme_id_ns`（4096 字节，CNS=0x00）关键字段：

| 字段 | 含义 | 驱动用途 |
| --- | --- | --- |
| `nsze` | Namespace 总容量（LBA 数） | 块设备容量 |
| `ncap` | 可用容量 | 容量/只读判断 |
| `nuse` | 当前已使用 LBA 数 | sysfs `nuse` |
| `nsfeat` | 基础 Identify：bit0 Thin Provisioning，bit1 Atomic Writes，bits5:4 OPTPERF（2.1 起用两位，2.0 及以前仅 bit4）；CS-independent Identify：bit4 Rotational，bit5 VWC Not Present | 队列/IO 特性 |
| `nlbaf` | LBA Format 数量减 1 | 遍历 `lbaf[]` |
| `flbas` | 当前 LBA Format：`[3:0]` LBAF 低 4 位，`[6:5]` LBAF 高 2 位，bit4 Metadata 在扩展 LBA 内 | 解析 LBA 大小/metadata |
| `mc` | Metadata Capabilities：bit0 扩展 LBA，bit1 独立 metadata | PI/metadata 布局 |
| `dpc` | Protection Information Capabilities | PI Type 支持 |
| `dps` | `[2:0]` PI Type，bit3 PI First | PI 配置 |
| `nmic` | bit0 Namespace 可共享 | 多路径/共享 namespace |
| `rescap` | 预留能力 | PR |
| `dlfeat` | Deallocate 行为 | discard/write zeroes |
| `nawun` / `nawupf` / `nacwu` | 原子写/写边界 | 块层原子写限制 |
| `nabsn` / `nabo` / `nabspf` | 原子边界/最优边界 | 队列限制 |
| `noiob` | 最优 I/O 边界 | 队列限制 |
| `nvmcap` | NVM 容量（字节） | 容量展示 |
| `npwg` / `npwa` / `npdg` / `npda` / `nows` | 性能提示 | `io_min` / `io_opt` / discard 粒度 |
| `anagrpid` | ANA Group ID | 多路径 |
| `nsattr` | bit0 只读 | 只读标记 |
| `nvmsetid` | NVM Set ID | NVM Sets |
| `endgid` | Endurance Group ID | 耐久组 |
| `nguid` / `eui64` | 全局唯一标识 | `/dev/disk/by-id`、multipath |
| `lbaf[64]` | LBA Format 表 | `ms`/`ds`/`rp` |

`struct nvme_lbaf`：

| 字段 | 含义 |
| --- | --- |
| `ms` | Metadata 大小（字节） |
| `ds` | LBA 数据大小，`2^ds` 字节 |
| `rp` | Relative Performance：0 最好，3 最差 |

### 10.3.2 命令集特定 Identify 与 Effects Log

| 结构 | Identify 参数 | 关键字段 |
| --- | --- | --- |
| `nvme_id_ctrl_nvm` | CNS=0x06，CSI=NVM | `vsl`、`wzsl`、`wusl`、`dmrl`、`dmrsl`、`dmsl` |
| `nvme_id_ns_nvm` | CNS=0x05，CSI=NVM | `lbstm`、`pic`、`elbaf[64]`、`npdgl`、`nprg`、`npra`、`nors`、`npdal` |
| `nvme_id_ns_cs_indep` | CNS=0x08 | `nsfeat`、`nmic`、`rescap`、`anagrpid`、`nsattr`、`nvmsetid`、`endgid`、`nstat` |

- `nvme_id_ctrl_nvm` 的 `dmrl`/`dmrsl` 决定 DSM 范围数与单次 discard 大小；`wzsl` 决定 Write Zeroes 上限。
- Effects Log（LID=0x05）包含 `acs[256]`（Admin 命令效果）与 `iocs[256]`（I/O 命令效果）。位定义：
  - `CSUPP` bit0：支持该命令；
  - `LBCC` bit1：命令会改变逻辑块内容；
  - `NCC` bit2：命令会改变 namespace 能力；
  - `NIC` bit3：命令会改变 namespace 清单；
  - `CCC` bit4：命令会改变 controller 能力；
  - `CSE[18:16]`：Command Submission and Execution 约束（是否需要独占/冻结队列）。
- 驱动在 `nvme_init_effects()` 读取该日志，并在 `nvme_passthru_end()` 中根据 NIC/NCC 触发 namespace 重扫，根据 CSE 决定是否冻结 I/O 队列。

### 10.4 队列数量协商

`nvme_set_queue_count()`：

```c
u32 q_count = (*count - 1) | ((*count - 1) << 16);
status = nvme_set_features(ctrl, NVME_FEAT_NUM_QUEUES, q_count, NULL, 0, &result);
...
nr_io_queues = min(result & 0xffff, result >> 16) + 1;
*count = min(*count, nr_io_queues);
```

- CDW11 低 16 位是请求的 SQ 数减 1，高 16 位是 CQ 数减 1。
- 控制器返回实际分配的 SQ/CQ 数减 1。
- 若 Set Features 返回错误，`*count = 0`，驱动仍可保留 admin 队列用于修复设备。

### 10.5 I/O 队列与中断

`nvme_setup_io_queues()` 的过程：

1. 快照模块参数 `write_queues`、`poll_queues`。
2. 计算 `nr_io_queues = min(nvme_max_io_queues(), nr_allocated_queues - 1)`。
   - `nvme_max_io_queues()` = `blk_mq_num_possible_queues(0) + nr_write_queues + nr_poll_queues`；
   - `NVME_QUIRK_SHARED_TAGS` 时固定为 1（Admin 与 I/O 共享 tag 空间）。
3. 若已有 tagset，禁止在本次运行中增加不支持的特殊队列类型。
4. `nvme_set_queue_count()` 协商。
5. 如果结果为 0，直接返回（只有 admin）。
6. 释放 admin IRQ，以便重新分配完整向量集。
7. 如果使用 CMB SQ，根据 CMB 容量调整 `q_depth`；若调整后小于 64，放弃 CMB SQ。
8. 重新映射 BAR，覆盖所有队列 doorbell。
9. `nvme_setup_irqs()`：
   - `pre_vectors = 1`；
   - `nvme_calc_irq_sets()` 划分 default/read；
   - poll 队列不占中断；
   - `NVME_QUIRK_SINGLE_VECTOR` 时只申请 1 个向量（admin 与所有 I/O 队列共享 vector 0）；
   - `NVME_QUIRK_BROKEN_MSI` 时禁用 MSI，只用 MSI-X/INTx。
10. 重新注册 admin IRQ。
11. `nvme_create_io_queues()` 逐个创建。
12. 如果实际创建数少于 `max_qid`，删除已创建的队列，缩小队列数后重试。

### 10.6 Tagset

| Tagset | 深度 | 超时 | 说明 |
| --- | --- | --- | --- |
| Admin | `NVME_AQ_MQ_TAG_DEPTH = 30` | 60s | 1 个 hw queue |
| I/O | `min(ctrl->sqsize, BLK_MQ_MAX_DEPTH-1)` | 30s | `queue_count-1` 个 hw queue |

I/O tagset 的 `nr_maps`：

```c
static unsigned int nvme_pci_nr_maps(struct nvme_dev *dev)
{
    if (dev->io_queues[HCTX_TYPE_POLL])
        return 3;
    if (dev->io_queues[HCTX_TYPE_READ])
        return 2;
    return 1;
}
```

blk-mq 操作表：

```c
static const struct blk_mq_ops nvme_mq_admin_ops = {
    .queue_rq     = nvme_queue_rq,
    .complete     = nvme_pci_complete_rq,
    .commit_rqs   = nvme_commit_rqs,
    .init_hctx    = nvme_admin_init_hctx,
    .init_request = nvme_pci_init_request,
    .timeout      = nvme_timeout,
};

static const struct blk_mq_ops nvme_mq_ops = {
    .queue_rq     = nvme_queue_rq,
    .queue_rqs    = nvme_queue_rqs,
    .complete     = nvme_pci_complete_rq,
    .commit_rqs   = nvme_commit_rqs,
    .init_hctx    = nvme_init_hctx,
    .init_request = nvme_pci_init_request,
    .map_queues   = nvme_pci_map_queues,
    .timeout      = nvme_timeout,
    .poll         = nvme_poll,
};
```

### 10.7 Namespace 扫描

`nvme_start_ctrl()` 调度 `scan_work`。`nvme_scan_work()`：

1. 若状态不是 LIVE 或没有 tagset，直接返回。
2. `nvme_init_non_mdts_limits()`：读取 Identify Controller NVM（CNS=6，CSI=NVM），获取 `dmrl`、`dmrsl`、`wzsl`；用于 discard/write-zeroes 上限。
3. 若有 NS_CHANGED 事件，读取 Changed Namespace List 清除 AEN。
4. 扫描：
   - 若 `nvme_id_cns_ok(ctrl, CNS_NS_ACTIVE_LIST)` 不支持，按 `nn` 从 1 到 N 顺序扫描；
   - 否则发送 `Identify CNS=0x02`，NSID 作为起始值，每次最多 1024 个 namespace ID；
   - 对每个 ID 异步 `nvme_scan_ns()`；
   - 若返回 DNR，回退到顺序扫描。
5. 若扫描期间又收到 NS_CHANGED，重新排队扫描。

`nvme_scan_ns()` 对每个 namespace：

- `Identify CNS=0x00` 获取 `nvme_id_ns`；
- 若版本支持，`Identify CNS=0x03` 获取 namespace descriptor list（EUI64/NGUID/UUID/CSI）；
- 若 `CAP.CRIMS`、`ctrl->vs >= 2.0` 或 CSI 不是 NVM/ZNS，读取 CNS=0x08 命令集无关信息；否则回退到基础 Identify Namespace；
- 校验 LBA format、metadata、PI、容量；
- 创建/更新 block device（`nvme_alloc_ns()` / `nvme_update_ns_info()`）。

---

## 11. I/O 提交与完成路径

### 11.1 提交路径

```text
blk-mq → nvme_queue_rq(hctx, bd)
│
├─ !test_bit(NVMEQ_ENABLED) → BLK_STS_IOERR
├─ nvme_check_ready(ctrl, req, true)
│  └─ 非 LIVE → nvme_fail_nonready_command()
├─ nvme_prep_rq(req)
│  ├─ nvme_setup_cmd(q->queuedata, req)
│  │  ├─ FLUSH → nvme_setup_flush()
│  │  ├─ READ/WRITE → nvme_setup_rw()
│  │  ├─ DISCARD → nvme_setup_discard()
│  │  ├─ WRITE_ZEROES → nvme_setup_write_zeroes()
│  │  ├─ ZONE_* → nvme_setup_zone_mgmt_send()
│  │  └─ ZONE_APPEND → nvme_setup_rw(nvme_cmd_zone_append)
│  ├─ nvme_map_data(req)       /* PRP/SGL */
│  ├─ nvme_map_metadata(req)   /* PI */
│  └─ nvme_start_request(req)
├─ spin_lock(&nvmeq->sq_lock)
├─ nvme_sq_copy_cmd(nvmeq, &iod->cmd)
├─ nvme_write_sq_db(nvmeq, bd->last)
└─ spin_unlock(&nvmeq->sq_lock)
```

批处理路径 `nvme_queue_rqs()`：

- 按 `req->mq_hctx->driver_data`（nvmeq）分组；
- 对每个请求执行 `nvme_prep_rq_batch()`；
- 同一队列的请求批量 `nvme_submit_cmds()`：
  - 循环 `nvme_sq_copy_cmd()`；
  - 最后只写一次 SQ doorbell；
- 失败请求放回 `requeue_list`。

### 11.2 SQ 拷贝

```c
static inline void nvme_sq_copy_cmd(struct nvme_queue *nvmeq,
                                    struct nvme_command *cmd)
{
    memcpy(nvmeq->sq_cmds + (nvmeq->sq_tail << nvmeq->sqes),
           absolute_pointer(cmd), sizeof(*cmd));
    if (++nvmeq->sq_tail == nvmeq->q_depth)
        nvmeq->sq_tail = 0;
}
```

- `sqes = 6` 时每条 64 字节；Apple quirk `sqes = 7` 时 128 字节。
- `sq_tail` 回绕到 0。

### 11.3 Doorbell 策略

```c
static inline void nvme_write_sq_db(struct nvme_queue *nvmeq, bool write_sq)
{
    if (!write_sq) {
        u16 next_tail = nvmeq->sq_tail + 1;
        if (next_tail == nvmeq->q_depth)
            next_tail = 0;
        if (next_tail != nvmeq->last_sq_tail)
            return;
    }

    if (nvme_dbbuf_update_and_check_event(nvmeq->sq_tail,
            nvmeq->dbbuf_sq_db, nvmeq->dbbuf_sq_ei))
        writel(nvmeq->sq_tail, nvmeq->q_db);
    nvmeq->last_sq_tail = nvmeq->sq_tail;
}
```

- `bd->last == true`：立即写 doorbell。
- 非 last：仅当下一次 tail 将回绕时才写，减少 MMIO。
- 若启用 SDBB，先写影子 doorbell，再检查 event index 决定是否真的写 MMIO。

### 11.4 完成路径

```text
MSI-X → nvme_irq(irq, nvmeq)
│
├─ nvme_poll_cq(nvmeq, &iob)
│  ├─ while (nvme_cqe_pending(nvmeq))
│  │  ├─ dma_rmb()
│  │  ├─ nvme_handle_cqe(nvmeq, iob, cq_head)
│  │  │  ├─ AEN? → nvme_complete_async_event()
│  │  │  ├─ nvme_find_rq() 按 CID 找 request
│  │  │  ├─ nvme_try_complete_req() 设置 status/result
│  │  │  └─ blk_mq_add_to_batch() 或 nvme_pci_complete_rq()
│  │  └─ nvme_update_cq_head()
│  └─ nvme_ring_cq_doorbell()
└─ 若 iob 非空 → nvme_pci_complete_batch()
```

`nvme_irq()`：

```c
static irqreturn_t nvme_irq(int irq, void *data)
{
    struct nvme_queue *nvmeq = data;
    DEFINE_IO_COMP_BATCH(iob);

    if (nvme_poll_cq(nvmeq, &iob)) {
        if (!rq_list_empty(&iob.req_list))
            nvme_pci_complete_batch(&iob);
        return IRQ_HANDLED;
    }
    return IRQ_NONE;
}
```

线程化中断模式（`use_threaded_interrupts=1`）：

- 主 handler 为 `nvme_irq_check()`，只检查 CQ 是否有 pending；
- 线程 handler 为 `nvme_irq()`。

![NVMe I/O 提交与完成路径](images/nvme-io-path.svg)

*图 6：从 blk-mq 到 SQ/doorbell，再到控制器 CQE 与完成回调的全路径。*

### 11.5 请求完成

- `nvme_pci_complete_rq()`：先 `nvme_pci_unmap_rq()`（解 metadata/data DMA），再 `nvme_complete_rq()`。
- `nvme_complete_rq()` → `__nvme_complete_rq()`：
  - `nvme_cleanup_cmd()`：释放 discard 特殊 buffer；
  - 记录 keep-alive 活动；
  - `nvme_decide_disposition()` 决定 COMPLETE/RETRY/FAILOVER/AUTHENTICATE；
  - `nvme_end_req()` 把 NVMe 状态映射为 blk_status 并结束请求。
- 批量完成：`nvme_complete_batch(iob, nvme_pci_unmap_rq)`。

### 11.6 轮询 I/O

- `poll_queues` 模块参数创建 POLL 类型队列。
- 这些队列不注册中断，设置 `NVMEQ_POLLED`。
- 用户态通过 io_uring `IORING_SETUP_IOPOLL` 触发 `nvme_poll()`。
- `nvme_poll()` 只对 POLLED 队列工作，使用 `cq_poll_lock` 串行化。

---

## 12. 中断与队列映射

### 12.1 向量分配

`nvme_setup_irqs()`：

```c
struct irq_affinity affd = {
    .pre_vectors = 1,          /* vector 0 给 admin */
    .calc_sets   = nvme_calc_irq_sets,
    .priv        = dev,
};
unsigned int flags = PCI_IRQ_ALL_TYPES | PCI_IRQ_AFFINITY;

poll_queues = min(dev->nr_poll_queues, nr_io_queues - 1);
irq_queues = 1;
if (!(quirks & NVME_QUIRK_SINGLE_VECTOR))
    irq_queues += (nr_io_queues - poll_queues);
if (quirks & NVME_QUIRK_BROKEN_MSI)
    flags &= ~PCI_IRQ_MSI;

pci_alloc_irq_vectors_affinity(pdev, 1, irq_queues, flags, &affd);
```

### 12.2 队列到向量

```c
if (!polled)
    vector = dev->num_vecs == 1 ? 0 : qid;
else
    set_bit(NVMEQ_POLLED, &nvmeq->flags);
```

- 多向量时：I/O 队列 qid 使用同一编号的向量；admin 固定 vector 0。
- 单向量时：所有队列共享 vector 0。
- poll 队列不分配向量。

### 12.3 queue map

`nvme_pci_map_queues()`：

- `map->nr_queues = dev->io_queues[i]`；
- `queue_offset` 累加；
- 非 poll 类型使用 `blk_mq_map_hw_queues(map, dev->dev, offset)`，offset 跳过 admin 向量；
- poll 类型使用普通 `blk_mq_map_queues()`，因为没有 IRQ 亲和性。

### 12.4 中断合并

NVMe 协议支持：

- `Set Features Interrupt Coalescing`（FID 0x08）：按聚合阈值/时间合并中断；
- `Set Features Interrupt Vector Configuration`（FID 0x09）：配置向量合并。

Linux PCIe 驱动**未配置**这两个特性，依赖 MSI-X 与 blk-mq 批量完成。若需低延迟，应使用 poll 队列或 io_uring IOPOLL。

### 12.5 CQ polling 与超时协作

- `nvme_poll_irqdisable()`：`disable_irq()` → `nvme_poll_cq()` → `enable_irq()`，用于超时路径确认是否只是中断丢失。
- `nvme_reap_pending_cqes()`：设备禁用后、取消请求前，最后一次收割 I/O CQ。
- `nvme_poll()`：只处理 POLLED 队列，可在任意上下文调用。

### 12.6 SQ 仲裁与优先级

- CC.AMS 选择控制器内部的 SQ 仲裁机制：
  - `0b000`：Round Robin（RR）；
  - `0b001`：Weighted Round Robin with Urgent Priority（WRRU）；
  - `0b111`：Vendor Specific。
- PCIe 驱动固定写 `NVME_CC_AMS_RR`，即 Round Robin。
- Create SQ 的 `QPRIO` 字段（CDW11 `[2:1]`）：
  - `00b` Urgent；
  - `01b` High；
  - `10b` Medium；
  - `11b` Low。
- 驱动通常使用 Urgent（0）；`NVME_QUIRK_MEDIUM_PRIO_SQ` 的控制器改用 Medium，避免控制器在未设置 MEDIUM 时错误地自动启用 WRRU。
- 在 RR 模式下优先级字段不生效；WRRU 的权重（High/Medium/Low）通过 Set Features Arbitration（FID 0x01）配置，Linux 驱动未使用 WRRU。

---

## 13. 超时、复位与错误恢复

### 13.1 `nvme_timeout()`

```text
nvme_timeout(req)
│
├─ pci_dev_is_disconnected(pdev) → change(DELETING)
├─ nvme_state_terminal(ctrl) → goto disable
├─ mb(); pci_channel_offline(pdev) → BLK_EH_RESET_TIMER
├─ nvme_should_reset(dev, csts)
│  ├─ NSSRO（支持 subsystem 时）或 CFS
│  ├─ 状态不是 RESETTING/CONNECTING
│  └─ true → nvme_warn_reset() → goto disable
├─ 轮询 CQ
│  ├─ POLLED 队列 → nvme_poll()
│  └─ 中断队列 → nvme_poll_irqdisable()
├─ 请求已不在 IN_FLIGHT → BLK_EH_DONE
├─ 控制器状态:
│  ├─ CONNECTING → 先转 DELETING
│  ├─ DELETING → 标记 CANCELLED；nvme_dev_disable(dev, true)；BLK_EH_DONE
│  ├─ RESETTING → BLK_EH_RESET_TIMER
│  └─ LIVE → 继续
├─ 如果是 admin 队列（qid==0）或 IOD_ABORTED
│  └─ 标记 CANCELLED → goto disable
├─ abort_limit 递减:
│  ├─ < 0 → 回加；BLK_EH_RESET_TIMER
│  └─ 成功 → IOD_ABORTED；发送 Abort 命令
│     ├─ Abort(sqid, cid)
│     ├─ end_io = abort_endio（日志、恢复 abort_limit、释放请求）
│     └─ BLK_EH_RESET_TIMER
└─ disable:
   ├─ change(RESETTING) 失败:
   │  ├─ 终态 → nvme_dev_disable(true)
   │  └─ BLK_EH_DONE
   ├─ nvme_dev_disable(dev, false)
   └─ nvme_try_sched_reset()
```

关键点：

- **Admin 队列超时直接复位**，因为 Abort 自身也走 Admin 队列，可能同样卡住。
- **第二次超时（IOD_ABORTED）直接复位**。
- `abort_limit` 初始为 Identify Controller 的 `acl + 1`，防止无限 Abort。
- `pci_channel_offline` 时不能复位，避免破坏 PCIe 错误恢复。

![超时判定与复位流程](images/nvme-timeout-reset.svg)

*图 7：nvme_timeout() 的快速判定、CQ 轮询、Abort/复位分支，以及 nvme_reset_work() 的重建路径。*

### 13.2 `nvme_dev_disable()`

```text
nvme_dev_disable(dev, shutdown)
│
├─ mutex_lock(shutdown_lock)
├─ dead = nvme_pci_ctrl_is_dead(dev)
│  ├─ !pci_is_enabled / !pci_device_is_present
│  ├─ pdev->error_state != pci_channel_io_normal
│  └─ CSTS.CFS 或 !CSTS.RDY
├─ if (LIVE || RESETTING)
│  ├─ pci_is_enabled → nvme_start_freeze()
│  └─ !dead && shutdown → nvme_wait_freeze_timeout()
├─ nvme_quiesce_io_queues()
├─ if (!dead && queue_count > 0)
│  ├─ nvme_delete_io_queues()          /* Delete SQ → Delete CQ */
│  ├─ nvme_disable_ctrl(ctrl, shutdown)
│  │  └─ shutdown=true: CC.SHN=NORMAL，等待 CSTS.SHST=CMPLT
│  └─ nvme_poll_irqdisable(admin)
├─ nvme_suspend_io_queues()
├─ nvme_suspend_queue(admin)
├─ pci_free_irq_vectors()
├─ pci_disable_device()
├─ nvme_reap_pending_cqes()
├─ nvme_cancel_tagset() / nvme_cancel_admin_tagset()
├─ if (shutdown)
│  ├─ nvme_unquiesce_io_queues()
│  └─ nvme_unquiesce_admin_queue()
└─ mutex_unlock(shutdown_lock)
```

### 13.3 `nvme_reset_work()`

```text
nvme_reset_work(work)
│
├─ 状态必须为 RESETTING
├─ was_suspend = ctrl_config & CC.SHN_NORMAL
├─ if (ctrl_config & CC.ENABLE) nvme_dev_disable(dev, false)
├─ nvme_sync_queues()
├─ mutex_lock(shutdown_lock)
├─ nvme_pci_enable()
├─ nvme_unquiesce_admin_queue()
├─ mutex_unlock(shutdown_lock)
├─ change(CONNECTING)
├─ nvme_init_ctrl_finish(was_suspend)
├─ max_integrity_segments 更新
├─ nvme_dbbuf_dma_alloc()
├─ nvme_setup_host_mem()
├─ nvme_update_attrs()
├─ nvme_setup_io_queues()
├─ if (online_queues > 1)
│  ├─ nvme_dbbuf_set()
│  ├─ nvme_unquiesce_io_queues()
│  ├─ nvme_wait_freeze()
│  ├─ nvme_pci_update_nr_queues()
│  │  ├─ 首次：nvme_alloc_io_tag_set()
│  │  └─ 后续：blk_mq_update_nr_hw_queues() + nvme_free_queues()
│  └─ nvme_unfreeze()
├─ else
│  ├─ nvme_mark_namespaces_dead()
│  ├─ nvme_unquiesce_io_queues()
│  ├─ nvme_remove_namespaces()
│  └─ nvme_free_tagset()
├─ change(LIVE)
├─ nvme_start_ctrl()
└─ 失败路径:
   ├─ change(DELETING)
   ├─ nvme_dev_disable(dev, true)
   ├─ nvme_sync_queues()
   ├─ nvme_mark_namespaces_dead()
   ├─ nvme_unquiesce_io_queues()
   └─ change(DEAD)
```

### 13.4 `nvme_remove()`

```text
nvme_remove(pdev)
│
├─ change(DELETING)
├─ pci_set_drvdata(pdev, NULL)
├─ if (!pci_device_is_present(pdev))
│  ├─ change(DEAD)
│  └─ nvme_dev_disable(dev, true)
├─ flush_work(reset_work)
├─ nvme_stop_ctrl()
│  ├─ nvme_mpath_stop()
│  ├─ nvme_auth_stop()
│  ├─ nvme_stop_failfast_work()
│  ├─ flush_work(async_event_work)
│  └─ cancel_work_sync(fw_act_work)
├─ nvme_remove_namespaces()
├─ nvme_dev_disable(dev, true)
├─ nvme_free_host_mem()
├─ nvme_dev_remove_admin()
├─ nvme_dbbuf_dma_free()
├─ nvme_free_queues(dev, 0)
├─ mempool_destroy(dmavec_mempool)
├─ nvme_release_descriptor_pools()
├─ nvme_dev_unmap()
└─ nvme_uninit_ctrl()
```

### 13.5 关机与 suspend

- `nvme_shutdown()`：`nvme_disable_prepare_reset(dev, true)`。
  - `nvme_wait_reset()` 把状态切到 RESETTING；
  - `nvme_dev_disable(dev, true)` 发送 CC.SHN=NORMAL；
  - 等待 CSTS.SHST=CMPLT，超时 `ctrl->shutdown_timeout`（默认 5s，可根据 Identify `rtd3e` 调整，最大 60s）。
- `nvme_suspend()`：
  - 若不保留 PCI 上下文、无可用电源状态、ASPM 未启用或 `NVME_QUIRK_SIMPLE_SUSPEND`，走简单关停；
  - 否则冻结队列、关闭 HMB、读取当前 PS、保存 PCI 状态、设置到最低功耗状态；
  - 若设置失败则回退到控制器复位。
- `nvme_resume()`：
  - 恢复上次 PS；
  - 若 HMB 启用，重新 `nvme_setup_host_mem()`；
  - 失败则调度 reset。

### 13.6 PCIe 错误恢复（AER）

`nvme_err_handler`：

| 回调 | 行为 |
| --- | --- |
| `error_detected(normal)` | `PCI_ERS_RESULT_CAN_RECOVER` |
| `error_detected(frozen)` | 状态切 RESETTING，`nvme_dev_disable(false)`，返回 `NEED_RESET` |
| `error_detected(perm_failure)` | 返回 `DISCONNECT` |
| `slot_reset` | `pci_restore_state()`，调度 reset 或 unquiesce，返回 `RECOVERED` |
| `resume` | `flush_work(reset_work)` |
| `reset_prepare` | `nvme_disable_prepare_reset(false)` + `nvme_sync_queues()` |
| `reset_done` | 调度 reset，否则 flush |

`nvme_pci_subsystem_reset()` 与 `nvme_pci_enable()` 中的 FLR 兜底是另外两条独立复位路径。

---

## 14. 高级特性

### 14.1 Shadow Doorbell Buffer（SDBB）

- 需要 Identify Controller `oacs` 的 `NVME_CTRL_OACS_DBBUF_SUPP`（bit8）。
- 主机分配两块 DMA 内存：
  - doorbell buffer：记录影子 SQ tail / CQ head；
  - event index buffer：控制器写回事件索引。
- 大小：`nr_allocated_queues * 8 * db_stride` 字节。
- 通过 `Doorbell Buffer Config`（opcode 0x7C）把两块内存的 PRP 告诉控制器。
- 提交路径：

```c
if (dbbuf_db) {
    wmb();                          /* SQ 内容先可见 */
    old_value = *dbbuf_db;
    *dbbuf_db = value;
    mb();                           /* 影子 doorbell 先于读 event index */
    event_idx = *dbbuf_ei;
    if (!nvme_dbbuf_need_event(event_idx, value, old_value))
        return false;               /* 不需要 MMIO */
}
return true;                        /* 需要写真实 doorbell */
```

- `nvme_dbbuf_need_event()` 用 16 位回绕距离判断控制器是否已经看到新值。
- 若配置失败，驱动释放 dbbuf 并清空所有队列的 dbbuf 指针，不影响功能。

### 14.2 Controller Memory Buffer（CMB）

- 控制器在 BAR 中暴露的一段内存，可用于存放 SQ、CQ、PRP List 或数据。
- 驱动只使用 **SQ**：
  - `use_cmb_sqes` 模块参数（默认 true）；
  - `CMBSZ.SQS` 必须置位；
  - `qid != 0`（Admin SQ 不用 CMB）。
- 分配：

```c
if (qid && dev->cmb_use_sqes && (dev->cmbsz & NVME_CMBSZ_SQS)) {
    nvmeq->sq_cmds = pci_alloc_p2pmem(pdev, SQ_SIZE(nvmeq));
    if (nvmeq->sq_cmds) {
        nvmeq->sq_dma_addr = pci_p2pmem_virt_to_bus(pdev, nvmeq->sq_cmds);
        if (nvmeq->sq_dma_addr) {
            set_bit(NVMEQ_SQ_CMB, &nvmeq->flags);
            return 0;
        }
        pci_free_p2pmem(...);
    }
}
```

- 若 CMB 不能容纳所有队列的 SQ，`nvme_cmb_qdepth()` 会降低队列深度；降低后小于 64 则放弃 CMB。
- CMB 也可作为 P2P DMA 资源暴露给其他设备。

### 14.3 Host Memory Buffer（HMB）

- 主机把一段内存借给控制器（通常用于 FTL 映射表）。
- 控制器通过 Identify Controller 的 `hmpre`（preferred）、`hmmin`（minimum）、`hmminds`（min descriptor size）、`hmmaxd`（max descriptors）声明需求。
- `max_host_mem_size_mb` 模块参数限制上限（默认 128 MiB）。
- 分配策略：
  1. 若 IOMMU 支持合并，优先 `dma_alloc_noncontiguous()` 单段；
  2. 否则按 chunk size 从大到小尝试，chunk 最大 `PAGE_SIZE * MAX_ORDER_NR_PAGES`，最小 `max(hmminds*4096, 2*PAGE_SIZE)`；
  3. 段数受 `hmmaxd` 限制。
- 通过 Set Features（FID=0x0D）配置：
  - CDW11 bit0 = Enable，bit1 = Return；
  - CDW12 = host memory size / 4096；
  - CDW13/14 = descriptor 数组 DMA 地址；
  - CDW15 = descriptor 数量。
- descriptor 结构：

```c
struct nvme_host_mem_buf_desc {
    __le64 addr;
    __le32 size;   /* 4KiB 单位 */
    __u32  rsvd;
};
```

- sysfs `hmb` 可读写，用于运行时开关。

![CMB / HMB / Shadow Doorbell 内存布局](images/nvme-cmb-hmb-sdbb.svg)

*图 8：CMB 在 BAR 内承载 SQ、HMB 的描述符/chunk 分配，以及 SDBB 的 doorbell/event index 协作。*

### 14.4 APST（Autonomous Power State Transition）

- 控制器在空闲时自动进入低功耗状态。
- Identify Controller 提供 `apsta`、`npss`、`psd[32]`。
- 驱动构造 256 字节 APST 表（32 项 × 8 字节），每项：

```text
bits [7:3]  = 目标电源状态
bits [31:8] = 空闲时间（ms）
```

- `Set Features Auto PST`（FID=0x0C）：
  - CDW11 bit0 = APSTE（1 启用，0 禁用）；
  - 数据缓冲区 = APST 表。
- 策略：
  - `ps_max_latency_us`（默认 100000us）是允许的最大退出延迟；
  - 只使用非运营状态（`NVME_PS_FLAGS_NON_OP_STATE`）；
  - `NVME_QUIRK_NO_DEEPEST_PS` 跳过最深状态；
  - 默认参数（primary 100ms/15ms、secondary 2000ms/100ms）会构建最多两级非运营状态的目标；
  - 若 primary timeout 或 latency tolerance 参数被设为 0，则退化为启发式：`transition_ms = (exit_lat + entry_lat + 19) / 20`（约 2% 时间用于状态切换）；
  - 模块参数可指定 primary/secondary timeout 与 latency tolerance。
- `ps_max_latency_us=0` 关闭 APST。
- `force_apst` 可强制覆盖 quirk。

### 14.5 T10 PI / 端到端保护

- Namespace 通过 Identify Namespace 的 `dpc`、`dps`、`mc`、`flbas` 声明 PI 能力。
- 支持 Type 1/2/3，metadata 可在扩展 LBA 内或独立 buffer。
- 驱动为每个 PI 请求建立 metadata DMA 映射；读写命令设置：
  - `NVME_RW_PRINFO_PRCHK_GUARD`
  - `NVME_RW_PRINFO_PRCHK_APPTAG`
  - `NVME_RW_PRINFO_PRCHK_REF`
  - `NVME_RW_PRINFO_PRACT`
- `reftag` 由块层 `t10_pi_ref_tag()` 或扩展 PI 计算。
- NVMe 2.0 的扩展 LBA Format（ELBAF）支持 16B/32B/64B Guard：
  - 64B Guard 时，48 位 Ref Tag 拆分为 `reftag`（低 32 位）与 `cdw3`（高 16 位）；
  - 驱动通过 `ns->head->guard_type` 与 `pi_type` 选择编码。
- 校验失败映射为 `BLK_STS_PROTECTION`。

### 14.6 ANA 多路径

- 需要 `ctrl->cmic & NVME_CTRL_CMIC_ANA`。
- 控制器通过 Identify Controller 的 `anacap`、`anatt`、`anagrpmax`、`nanagrpid` 声明能力。
- 驱动读取 ANA Log Page（LID 0x0C），得到每个 ANA Group 的状态：

| 状态 | 含义 |
| --- | --- |
| Optimized | 最优路径 |
| Non-optimized | 可用但非最优 |
| Inaccessible | 当前不可访问 |
| Persistent Loss | 永久丢失 |

- 路径错误（SCT=0x3）触发 `nvme_failover_req()`，把请求切换到其他路径。
- ANA 变化通过 AEN（Notice 0x03）通知，驱动调度 `ana_work` 重新读取日志。

### 14.7 ZNS

- 仅对支持 Zoned Command Set 的 namespace 启用。
- Identify Controller ZNS（CNS=0x06，CSI=ZNS）提供 `zasl`。
- Identify Namespace ZNS（CNS=0x05，CSI=ZNS）提供 `zoc`、`ozcs`、`mar`、`mor`、`rrl`、`frl` 与 zone 大小。
- `zns.c` 实现：
  - Report Zones（Zone Management Receive）；
  - Zone Reset/Open/Close/Finish（Zone Management Send）；
  - Zone Append（写命令 + 返回实际 LBA）；
  - `max_zone_append` 限制。

### 14.8 认证与安全

- **DH-HMAC-CHAP**：`auth.c`，通过 Fabrics Authentication 命令（0x7F/0x05/0x06）实现；PCIe 通常不使用，但 core 保留框架。
- **OPAL**：`nvme_configure_opal()` 调用 `sed-opal` 框架；通过 Security Send/Receive（0x81/0x82）访问。
- **Sanitize**：`sanitize_nvm`（0x84），支持 Crypto Erase / Block Erase / Overwrite。
- **Format NVM**：`format_nvm`（0x80），可更改 LBA Format、metadata 设置、PI、Secure Erase Setting。
- **Write Protect**：Feature 0x84，支持 namespace 写保护状态。

### 14.9 P2P DMA

- 若 CMB 被发布为 P2P 内存，其他设备可经 PCIe 直接访问。
- 驱动在数据映射时识别 P2P 页：
  - `PCI_P2PDMA_MAP_BUS_ADDR` → `IOD_DATA_P2P`；
  - `PCI_P2PDMA_MAP_THRU_HOST_BRIDGE` → `IOD_DATA_MMIO`；
  - unmap 时使用对应属性。
- `nvme_ctrl_ops.supports_pci_p2pdma` 向块层声明支持。

### 14.10 SR-IOV

- `nvme_driver.sriov_configure = pci_sriov_configure_simple`。
- 通过 sysfs `sriov_numvfs` 创建 VF；每个 VF 作为独立 PCI function 走 `nvme_probe()`。

### 14.11 Streams / FDP / 原子写

**Directive Placement（FDP）**：

- Identify Controller `ctratt` bit19 `NVME_CTRL_ATTR_FDPS` 表示支持 FDP。
- 驱动 `nvme_query_fdp_info()`：
  - 通过 Get Log Page `NVME_LOG_FDP_CONFIGS`（LID 0x20）读取 FDP 配置；
  - 通过 Get Features `NVME_FEAT_FDP`（FID 0x1D）读取 Endurance Group 的 FDP 配置；
  - 通过 I/O Management Receive（0x12，MO=RUH Status）读取 Reclaim Unit Handle 状态；
  - 把 `pid` 保存到 `nvme_ns_head->plids[]`，数量为 `nr_plids`。
- 块层通过 `max_write_streams` 暴露该数量；写请求携带 `bi_write_stream` 时：
  - `control |= NVME_RW_DTYPE_DPLCMT`（DTYPE=Directive Placement）；
  - `dsmgmt` 高 16 位写入对应的 PLID。

**原子写**：

- NVMe 没有单独的“原子写命令”；原子性由 Identify Namespace 的 `nawun`/`nawupf`/`nacwu` 等参数与写命令本身的语义保证。
- 块层 `REQ_ATOMIC` 请求由 `nvme_valid_atomic_write()` 校验：
  - 请求大小不超过 `atomic_write_unit_max_bytes`；
  - 若存在 atomic boundary，不能跨越边界。
- 不满足时返回 `BLK_STS_INVAL`，不会下发到控制器。

**协议特性覆盖矩阵**：

| 特性 | 协议入口 | PCIe host 驱动支持 |
| --- | --- | --- |
| 基本 Read/Write/Flush | NVM 0x00-0x02 | 完整 |
| DSM / Discard | NVM 0x09 | 完整 |
| Write Zeroes | NVM 0x08 | 完整（含 DEAC） |
| Compare / Write Uncorrectable / Verify | NVM 0x04/0x05/0x0C | 用户态 passthrough |
| 持久化预留 | Admin/NVM PR 命令 | `pr.c` 完整 |
| ZNS | Zone Mgmt Send/Recv、Zone Append | `zns.c`（CONFIG_BLK_DEV_ZONED） |
| FDP / Directive Placement | Get Log 0x20、Feature 0x1D、I/O Mgmt 0x12 | 查询与写流支持 |
| NVM Sets / Endurance Groups | Identify 字段 | 仅识别/展示，无管理命令 |
| Sanitize / Format NVM | Admin 0x80/0x84 | 用户态 passthrough |
| Namespace Management / Attach | Admin 0x0D/0x15 | 用户态 passthrough |
| Firmware Download / Activate | Admin 0x10/0x11 | 下载/激活走 passthrough，AEN 由驱动处理 |
| SMART / Health | Log 0x02 | `hwmon.c` |
| Telemetry | Log 0x07/0x08 | 用户态 passthrough |
| PMR | PMRCAP/PMRCTL/... | 未实现 |
| Boot Partition | BPINFO/BPRSEL/BPMBL | 未实现 |
| NVMe-MI | Admin 0x1D/0x1E | 用户态 passthrough |
| Virtualization Management | Admin 0x1C | 用户态 passthrough |
| ANA 多路径 | Log 0x0C、AEN | `multipath.c` |
| PI / T10 保护 | RW 命令 PRINFO | 完整 |
| CMB / HMB / SDBB / APST | 寄存器/Feature | 完整 |
| P2P DMA | CMB + DMA 映射 | 完整 |
| SR-IOV | PCIe SR-IOV | `pci_sriov_configure_simple` |
| OPAL / Security Send/Recv | Admin 0x81/0x82 | `nvme_sec_submit()` |
| DH-HMAC-CHAP | Fabrics Authentication | `auth.c`（PCIe 不常用） |
| Discovery / Fabrics | Fabrics 命令 | 由 `nvme-fabrics`/各 transport 实现 |

---

## 15. 用户接口与调试

### 15.1 字符设备与 ioctl

| 接口 | 说明 |
| --- | --- |
| `/dev/nvme0` | controller 字符设备 |
| `/dev/nvme0n1` | namespace 块设备 |
| `/dev/ng0n1` | namespace 字符设备（`nvme_cdev_add()` 以 `ng%dn%d` 命名，用于 passthrough/uring_cmd） |

常用 ioctl：

| ioctl | 作用 |
| --- | --- |
| `NVME_IOCTL_ADMIN_CMD` | 提交 32 位 Admin 命令 |
| `NVME_IOCTL_ADMIN64_CMD` | 提交 64 位 Admin 命令 |
| `NVME_IOCTL_IO_CMD` | 提交 I/O 命令 |
| `NVME_IOCTL_SUBMIT_IO` | 提交传统读写 |
| `NVME_IOCTL_ID` | 返回 namespace ID |
| `NVME_IOCTL_RESET` | 控制器复位 |
| `NVME_IOCTL_SUBSYS_RESET` | NVM Subsystem Reset |
| `NVME_IOCTL_RESCAN` | 重新扫描 namespace |

### 15.2 io_uring passthrough

- 需要 128 字节 SQE + 32 字节 CQE（`IO_URING_F_SQE128 | IO_URING_F_CQE32`）。
- 命令码：
  - `NVME_URING_CMD_IO`
  - `NVME_URING_CMD_IO_VEC`
  - `NVME_URING_CMD_ADMIN`
  - `NVME_URING_CMD_ADMIN_VEC`
- 驱动把用户提供的 SQE 直接交给 blk-mq，仅做长度/权限校验。
- 用户命令使用 SGL（`NVME_REQ_USERCMD`），让控制器显式校验传输长度。

### 15.3 sysfs

controller 属性（`sysfs.c`）：

| 属性 | 说明 |
| --- | --- |
| `reset_controller` | 写触发控制器复位 |
| `rescan_controller` | 写触发 namespace 扫描 |
| `delete_controller` | 删除控制器 |
| `transport` | transport 名称（pcie） |
| `state` | 控制器状态 |
| `subsysnqn` / `hostnqn` / `hostid` | NQN/ID |
| `address` | PCIe 地址 |
| `cntlid` / `cntrltype` / `dctype` | Controller 信息 |
| `quirks` | 生效的 quirk 名称 |
| `admin_timeout` / `io_timeout` | 超时 |
| `reset_count` / `reconnect_count` | 统计 |
| `dhchap_secret` / `dhchap_ctrl_secret` | 认证密钥 |
| `tls_*` | TLS 配置（fabrics） |

PCIe 专有属性（`pci.c`）：

| 属性 | 说明 |
| --- | --- |
| `cmb` | 显示 CMBLOC/CMBSZ |
| `cmbloc` | CMBLOC |
| `cmbsz` | CMBSZ |
| `hmb` | HMB 开关/状态 |

namespace 属性：

| 属性 | 说明 |
| --- | --- |
| `wwid` / `nguid` / `uuid` / `eui` | 唯一标识 |
| `nsid` / `csi` | namespace ID / 命令集 |
| `metadata_bytes` | metadata 大小 |
| `nuse` | 已使用块数 |
| `ana_state` | ANA 状态 |

### 15.4 hwmon

- `hwmon.c` 使用 SMART/Health Log Page（LID 0x02）暴露温度、告警、寿命等。
- 支持 composite 与 per-channel 温度传感器（受 quirk 限制）。

SMART/Health Log 关键字段：

| 字段 | 含义 |
| --- | --- |
| `critical_warning` | bit0 spare、bit1 temperature、bit2 reliability、bit3 media、bit4 volatile memory |
| `temperature` | 复合温度（Kelvin） |
| `avail_spare` / `spare_thresh` | 可用备用块百分比/阈值 |
| `percent_used` | 寿命消耗百分比 |
| `data_units_read` / `data_units_written` | 读/写数据量（128 位计数） |
| `host_reads` / `host_writes` | 主机读/写命令数 |
| `ctrl_busy_time` | 控制器忙时间 |
| `power_cycles` / `power_on_hours` | 上电次数/小时 |
| `unsafe_shutdowns` | 非安全关机次数 |
| `media_errors` | 介质错误数 |
| `num_err_log_entries` | 错误日志条目数 |
| `warning_temp_time` / `critical_comp_time` | 警告温度时间/过热降频时间 |
| `temp_sensor[8]` | 各传感器温度 |

`hwmon` 将 `critical_warning`、`temperature`、`percent_used`、`media_errors` 等映射为 hwmon 属性；温度阈值通过 Set Features Temperature Threshold（FID 0x04）配置。

### 15.5 tracepoint

`trace.h` 定义 4 个 tracepoint：

- `nvme_setup_cmd`
- `nvme_complete_rq`
- `nvme_sq`
- `nvme_async_event`

可用 `trace-cmd` / `perf` 观察命令构造、SQ 状态与完成。

### 15.6 故障注入

- `fault_inject.c` 通过 debugfs 提供：
  - `times`、`probability`、`interval`、`space`；
  - `nvme_fault_inject` 可注入 status/DNR；
  - 需要 `CONFIG_FAULT_INJECTION_DEBUG_FS`。

---

## 16. 模块参数与 quirk

### 16.1 nvme 模块（pci.c）参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `use_threaded_interrupts` | 0 | 使用线程化中断 |
| `use_cmb_sqes` | 1 | 使用 CMB 存放 I/O SQ |
| `max_host_mem_size_mb` | 128 | HMB 上限（MiB） |
| `sgl_threshold` | 32KiB | 平均段大小达到该值使用 SGL；0 禁用 SGL |
| `io_queue_depth` | 1024 | I/O 队列深度，范围 2-4095 |
| `write_queues` | 0 | 专用写队列数 |
| `poll_queues` | 0 | 轮询队列数 |
| `noacpi` | 0 | 禁用 ACPI quirks |
| `quirks` | "" | 动态 quirk：`VID:DID:quirk1,quirk2`，`^quirk` 表示禁用 |

### 16.2 nvme-core 模块参数

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `admin_timeout` | 60 | Admin 命令超时（秒） |
| `io_timeout` | 30 | I/O 超时（秒） |
| `shutdown_timeout` | 5 | 关机等待时间（秒） |
| `max_retries` | 5 | 命令最大重试次数 |
| `default_ps_max_latency_us` | 100000 | APST 最大退出延迟 |
| `force_apst` | 0 | 强制启用 APST |
| `apst_primary_timeout_ms` | 100 | 主 APST 空闲时间 |
| `apst_secondary_timeout_ms` | 2000 | 次 APST 空闲时间 |
| `apst_primary_latency_tol_us` | 15000 | 主延迟容忍 |
| `apst_secondary_latency_tol_us` | 100000 | 次延迟容忍 |
| `disable_pi_offsets` | 0 | 禁用带偏移的 PI |

### 16.3 Quirk 列表

| Quirk | 位 | 作用 |
| --- | --- | --- |
| `NVME_QUIRK_STRIPE_SIZE` | 0 | 按厂商 stripe size 对齐 |
| `NVME_QUIRK_IDENTIFY_CNS` | 1 | 只支持部分 Identify CNS |
| `NVME_QUIRK_DEALLOCATE_ZEROES` | 2 | deallocate 后读返回 0 |
| `NVME_QUIRK_DELAY_BEFORE_CHK_RDY` | 3 | 检查 RDY 前延迟 2300ms |
| `NVME_QUIRK_NO_APST` | 4 | 禁用 APST |
| `NVME_QUIRK_NO_DEEPEST_PS` | 5 | 不使用最深电源状态 |
| `NVME_QUIRK_QDEPTH_ONE` | 6 | 并发命令问题，q_depth=2 |
| `NVME_QUIRK_MEDIUM_PRIO_SQ` | 7 | Create SQ 使用 Medium 优先级 |
| `NVME_QUIRK_IGNORE_DEV_SUBNQN` | 8 | 忽略设备 subnqn |
| `NVME_QUIRK_DISABLE_WRITE_ZEROES` | 9 | 禁用 Write Zeroes |
| `NVME_QUIRK_SIMPLE_SUSPEND` | 10 | 强制简单 suspend |
| `NVME_QUIRK_SINGLE_VECTOR` | 11 | 所有队列共享一个向量 |
| `NVME_QUIRK_128_BYTES_SQES` | 12 | 128 字节 SQE |
| `NVME_QUIRK_SHARED_TAGS` | 13 | Admin/I/O tag 不能重叠 |
| `NVME_QUIRK_NO_TEMP_THRESH_CHANGE` | 14 | 不修改温度阈值 |
| `NVME_QUIRK_NO_NS_DESC_LIST` | 15 | 不支持 NS Descriptor List |
| `NVME_QUIRK_DMA_ADDRESS_BITS_48` | 16 | DMA 地址限制 48 位 |
| `NVME_QUIRK_SKIP_CID_GEN` | 17 | 不生成 command ID generation |
| `NVME_QUIRK_BOGUS_NID` | 18 | namespace ID 不可信 |
| `NVME_QUIRK_NO_SECONDARY_TEMP_THRESH` | 19 | 无次级温度阈值 |
| `NVME_QUIRK_FORCE_NO_SIMPLE_SUSPEND` | 20 | 禁用简单 suspend |
| `NVME_QUIRK_BROKEN_MSI` | 21 | MSI 不工作 |
| `NVME_QUIRK_DMAPOOL_ALIGN_512` | 22 | dma_pool 对齐 512 字节 |

quirk 来源：

1. `nvme_id_table[].driver_data`（静态 PCI ID 表）；
2. `check_vendor_combination_bug()`（VID/DID + DMI 组合）；
3. ACPI `acpi_storage_d3()`；
4. `quirks=` 模块参数（动态覆盖）；
5. `core_quirks[]`（基于 Identify Controller 的 VID/SN/MN/FR 匹配）。

---

## 17. 协议与驱动映射速查

### 17.1 寄存器与函数

| 寄存器/动作 | 函数 |
| --- | --- |
| CAP 读取 | `nvme_pci_enable()`、`nvme_enable_ctrl()` |
| VS 读取 | `nvme_init_ctrl_finish()` |
| CC 写 | `nvme_enable_ctrl()`、`nvme_disable_ctrl()` |
| CSTS 轮询 | `nvme_wait_ready()` |
| NSSR 写 | `nvme_pci_subsystem_reset()` |
| AQA/ASQ/ACQ | `nvme_pci_configure_admin_queue()` |
| CMBLOC/CMBSZ/CMBMSC | `nvme_map_cmb()` |
| CRTO | `nvme_enable_ctrl()` |
| SQ tail doorbell | `nvme_write_sq_db()` |
| CQ head doorbell | `nvme_ring_cq_doorbell()` |

### 17.2 Admin 命令与函数

| 命令 | opcode | 函数 |
| --- | --- | --- |
| Delete I/O SQ | 0x00 | `adapter_delete_sq()` / `nvme_delete_queue()` |
| Create I/O SQ | 0x01 | `adapter_alloc_sq()` |
| Get Log Page | 0x02 | `nvme_get_log()` |
| Delete I/O CQ | 0x04 | `adapter_delete_cq()` |
| Create I/O CQ | 0x05 | `adapter_alloc_cq()` |
| Identify | 0x06 | `nvme_identify_ctrl()` / `nvme_identify_ns()` |
| Abort | 0x08 | `nvme_timeout()` |
| Set Features | 0x09 | `nvme_set_features()` |
| Get Features | 0x0A | `nvme_get_features()` |
| Async Event | 0x0C | `nvme_pci_submit_async_event()` |
| Namespace Management | 0x0D | 用户态 passthrough（host 无专用封装） |
| Firmware Activate | 0x10 | 用户态 passthrough；AEN 由 `nvme_fw_act_work()` 处理 |
| Firmware Download | 0x11 | 用户态 passthrough |
| Namespace Attachment | 0x15 | 用户态 passthrough |
| Keep Alive | 0x18 | `nvme_keep_alive_work()` |
| Doorbell Buffer | 0x7C | `nvme_dbbuf_set()` |
| Format NVM | 0x80 | 用户态 passthrough |
| Security Send/Recv | 0x81/0x82 | `nvme_sec_submit()`（OPAL） |
| Sanitize | 0x84 | 用户态 passthrough |

### 17.3 NVM 命令与函数

| 命令 | opcode | 构造函数 |
| --- | --- | --- |
| Flush | 0x00 | `nvme_setup_flush()` |
| Write | 0x01 | `nvme_setup_rw()` |
| Read | 0x02 | `nvme_setup_rw()` |
| Compare | 0x05 | 用户/内核直接构造 |
| Write Zeroes | 0x08 | `nvme_setup_write_zeroes()` |
| DSM | 0x09 | `nvme_setup_discard()` |
| Verify | 0x0C | 用户直接构造 |
| Reservation | 0x0D/0x0E/0x11/0x15 | `pr.c` |
| I/O Mgmt Recv | 0x12 | FDP |
| Zone Mgmt Send | 0x79 | `nvme_setup_zone_mgmt_send()` |
| Zone Mgmt Recv | 0x7A | `nvme_ns_report_zones()` |
| Zone Append | 0x7D | `nvme_setup_rw()` |

### 17.4 流程与函数

| 流程 | 关键函数 |
| --- | --- |
| 探测 | `nvme_probe()` → `nvme_pci_alloc_dev()` → `nvme_pci_enable()` → `nvme_init_ctrl_finish()` → `nvme_setup_io_queues()` → `nvme_start_ctrl()` |
| 提交 | `nvme_queue_rq()` / `nvme_queue_rqs()` → `nvme_prep_rq()` → `nvme_map_data()` → `nvme_sq_copy_cmd()` → `nvme_write_sq_db()` |
| 完成 | `nvme_irq()` / `nvme_poll()` → `nvme_poll_cq()` → `nvme_handle_cqe()` → `nvme_try_complete_req()` → `nvme_complete_rq()` |
| 超时 | `nvme_timeout()` → `nvme_poll_irqdisable()` → Abort/reset |
| 复位 | `nvme_reset_work()` → `nvme_dev_disable()` → `nvme_pci_enable()` → 重新初始化 |
| 移除 | `nvme_remove()` → `nvme_dev_disable()` → 释放 |
| 队列创建 | `nvme_set_queue_count()` → `nvme_setup_irqs()` → `adapter_alloc_cq()` → `adapter_alloc_sq()` |
| HMB | `nvme_setup_host_mem()` → `nvme_alloc_host_mem()` → `nvme_set_host_mem()` |
| SDBB | `nvme_dbbuf_dma_alloc()` → `nvme_dbbuf_set()` → `nvme_dbbuf_update_and_check_event()` |
| CMB | `nvme_map_cmb()` → `nvme_alloc_sq_cmds()` → `pci_alloc_p2pmem()` |
| APST | `nvme_configure_apst()` → `nvme_set_features(AUTO_PST)` |
| AEN | `nvme_enable_aen()` → `nvme_pci_submit_async_event()` → `nvme_complete_async_event()` |

---

## 18. 文件清单

| 文件 | 行数/说明 |
| --- | --- |
| `drivers/nvme/host/pci.c` | 4347 行，PCIe transport 主文件 |
| `drivers/nvme/host/nvme.h` | 1309 行，通用结构/状态/quirks/内联函数 |
| `drivers/nvme/host/core.c` | 5543 行，协议核心：Identify/命名空间/状态机/错误处理 |
| `drivers/nvme/host/ioctl.c` | 用户态 ioctl / io_uring passthrough |
| `drivers/nvme/host/sysfs.c` | controller/namespace sysfs |
| `drivers/nvme/host/pr.c` | 持久化预留 |
| `drivers/nvme/host/multipath.c` | ANA 多路径 |
| `drivers/nvme/host/zns.c` | Zoned Namespace |
| `drivers/nvme/host/hwmon.c` | 硬件监控 |
| `drivers/nvme/host/trace.c` / `trace.h` | ftrace tracepoint |
| `drivers/nvme/host/auth.c` | DH-HMAC-CHAP 认证 |
| `drivers/nvme/host/constants.c` | opcode/状态码字符串 |
| `drivers/nvme/host/fault_inject.c` | 故障注入 |
| `drivers/nvme/host/fabrics.c` / `fabrics.h` | NVMe-oF 公共层 |
| `drivers/nvme/host/apple.c` | Apple ANS NVMe transport |
| `drivers/nvme/host/rdma.c` / `fc.c` / `tcp.c` | NVMe-oF transport |
| `include/linux/nvme.h` | 2355 行，NVMe 协议定义（寄存器/命令/结构/状态码） |
| `drivers/nvme/host/Makefile` / `Kconfig` | 模块组成与配置 |

---

## 19. 附录：原文档缺口检查与勘误

### 19.1 原文档缺失内容（本次已补充）

| 类别 | 原文档状态 | 本次补充 |
| --- | --- | --- |
| BAR0 寄存器 | 仅提及 CAP | 完整寄存器表、CAP/CC/CSTS/AQA/ASQ/ACQ/CMB/CRTO 位域 |
| 队列机制 | 描述较浅 | SQ/CQ 指针、phase bit、0-based 深度、满队列、doorbell 公式 |
| SQE/CQE 格式 | 未覆盖 | 64B/16B 布局、PSDT/FUSE、status 位域 |
| 状态码 | 未覆盖 | SCT/SC/CRD/M/DNR、内核映射、重试决策 |
| Admin 命令集 | 仅提到少数 opcode | 完整 opcode 表与关键 CDW 布局 |
| NVM 命令集 | 仅 READ/WRITE/FLUSH/DSM | 完整 opcode 表、RW/DSM/Write Zeroes/Zone/Reservation |
| Identify | 仅概述 | CNS 表、字段用途、namespace 扫描流程 |
| Feature/Log | 未覆盖 | Feature ID/Log Page ID 表 |
| AEN | 仅提及 | AER 类型/子类型、配置位、处理流程 |
| PRP/SGL | 简表 | PRP 规则、PRP List 链、SGL 描述符类型、选择策略 |
| Metadata/PI | 仅提及 | MPTR/SGL、PI Type 1/2/3、PRCHK/PRACT |
| CMB/HMB/SDBB | 简述 | 协议字段、分配算法、doorbell buffer 算法 |
| APST | 仅提及 | 表格式、阈值策略、模块参数 |
| 中断 | 简述 | 向量分配、queue map、poll、中断合并缺失 |
| 超时/复位 | 有流程但不够细 | timeout 分支、dev_disable、reset_work、AER/FLR |
| PM suspend/resume | 未覆盖 | 简单/协议两种 suspend 路径 |
| 用户接口 | 未覆盖 | ioctl/io_uring/sysfs/hwmon/trace/fault injection |
| 模块参数/quirk | 部分 | 完整参数表与 23 个 quirk |
| 数据结构 | 简化/过时 | 按 7.2.0 源码补全字段 |
| NVMe 子系统模型 | 未覆盖 | NQN、CNTLID、CMIC、namespace 共享、Linux 抽象 |
| PCI 驱动注册与匹配 | 未覆盖 | `nvme_driver`、`nvme_id_table`、class 兜底、异步 probe |
| SQ 仲裁与优先级 | 未覆盖 | CC.AMS、QPRIO、RR/WRRU |
| Streams / FDP / 原子写 | 未覆盖 | FDP 查询、PLID、DTYPE、atomic 校验 |
| SMART / Health 日志 | 未覆盖 | 关键字段与 hwmon 映射 |
| DMA 映射 API | 旧版 `dma_map_sg` | blk-rq-dma 迭代器与 `dma_iova_state` |
| 文件清单 | 行数过时、缺文件 | 更新行数与完整列表 |

### 19.2 原文档勘误

| 原文档表述 | 实际情况 |
| --- | --- |
| `pci.c` 4307 行 | 实际 4347 行 |
| `nvme_dbbuf_set()` “发送 Set Features (Host Controlled Thermal)” | 实际发送 `Doorbell Buffer Config`（opcode 0x7C） |
| “nvme_map_cmb() → ioremap CMB 区域” | 实际是读取 CMBLOC/CMBSZ/CMBMSC，并通过 `pci_p2pdma_add_resource()` 注册，不做 ioremap |
| “CC.CSS=NVM” | 控制器支持 CSI 时驱动写 `CC.CSS=CSI (0b110)`，否则才写 NVM |
| `nvme_alloc_io_tag_set()` 在 `nvme_setup_io_queues()` 内 | probe 路径在 `nvme_setup_io_queues()` 之后调用；reset 路径由 `nvme_pci_update_nr_queues()` 首次分配 |
| 超时 LIVE 状态总是发送 ABORT | Admin 队列超时、或已 Abort 过的请求直接复位；仅 I/O 队列首次超时才发 Abort |
| 状态机 DELETING → DELETING_NOIO → DEAD | `DELETING_NOIO` 主要由 core 的 namespace 移除路径使用；PCIe remove 直接 DELETING → DEAD |
| `nvme_iod` 字段列表 | 缺少 `meta_total_len`、`meta_dma_state` 等 7.2.0 新增字段 |
| `nvme_queue` 字段列表 | 缺少 `cq_poll_lock`、`delete_done`、四个 dbbuf 指针 |
| “PRP 切换阈值 32KB” | 实际是平均段大小 >= `sgl_threshold`（默认 32KiB）才用 SGL，且存在强制 SGL 条件 |

### 19.3 剩余缺口与第 20 章索引

19.1 中的缺口已补入正文。原 19.3 列出的扩展主题现已展开到第 20 章：

| 主题 | 对应章节 |
| --- | --- |
| NVMe 2.x 能力与协议扩展 | 20.1 |
| `nvme-apple` transport | 20.2 |
| `nvme-fabrics` / NVMe-oF | 20.3 |
| 多路径 failover 细节 | 20.4 |
| blk-mq tag/hctx 映射 | 20.5 |
| 性能调优 | 20.6 |

---

## 20. 扩展主题补全

### 20.1 NVMe 2.x 能力与协议扩展

#### 20.1.1 Controller Attributes（`ctratt`）

Identify Controller 的 `ctratt`（Controller Attributes）声明控制器支持的 2.x 特性：

| bit | 内核常量 | 含义 | 驱动/内核使用 |
| --- | --- | --- | --- |
| 0 | `NVME_CTRL_CTRATT_128_ID` / `NVME_CTRL_ATTR_HID_128_BIT` | 128-bit Host Identifier | hostid 处理 |
| 1 | `NVME_CTRL_CTRATT_NON_OP_PSP` | Non-Operational Power State Permissive Mode | 电源管理 |
| 2 | `NVME_CTRL_CTRATT_NVM_SETS` | NVM Sets | Identify/展示 |
| 3 | `NVME_CTRL_CTRATT_READ_RECV_LVLS` | Read Recovery Levels | 未使用 |
| 4 | `NVME_CTRL_CTRATT_ENDURANCE_GROUPS` | Endurance Groups | Identify/展示 |
| 5 | `NVME_CTRL_CTRATT_PREDICTABLE_LAT` | Predictable Latency Mode | 未使用 |
| 6 | `NVME_CTRL_ATTR_TBKAS` | Traffic Based Keep Alive | keep-alive 周期减半 |
| 7 | `NVME_CTRL_CTRATT_NAMESPACE_GRANULARITY` | Namespace Granularity | 未使用 |
| 9 | `NVME_CTRL_CTRATT_UUID_LIST` | UUID List | 未使用 |
| 15 | `NVME_CTRL_ATTR_ELBAS` | Extended LBA Formats | ELBAF/PI |
| 18 | `NVME_CTRL_ATTR_RHII` | RHII（Host Identifier 相关能力） | hostid 处理 |
| 19 | `NVME_CTRL_ATTR_FDPS` | Flexible Data Placement | FDP |

#### 20.1.2 Controller Ready Modes 与 CRTO

NVMe 2.0 引入 Controller Ready Modes：

- `CAP.CRMS`（bits 60:59）：
  - bit59 `CRWMS`：Controller Ready With Media Support；
  - bit60 `CRIMS`：Controller Ready Independent of Media Support。
- `CRTO` 寄存器：
  - `CRWMT`：Controller Ready With Media Timeout；
  - `CRIMT`：Controller Ready Independent of Media Timeout。
- `CC.CRIME`：Controller Ready Independent of Media Enable。
- 驱动当前：
  - 读取 `CAP.CRMS.CRWMS`，用 `CRTO.CRWMT` 作为使能超时；
  - 显式清除 `CC.CRIME`，避免介质未就绪时 `CSTS.RDY` 提前置位导致 `NVME_SC_ADMIN_COMMAND_MEDIA_NOT_READY`。
- `CAP.CRIMS` 在 namespace 扫描路径中用于选择 CS-independent Identify（见 10.7）。

#### 20.1.3 Command Set Identifier（CSI）与多命令集

- `CAP.CSS` bits 44:37：
  - bit0 `NVME_CAP_CSS_NVM`：NVM Command Set；
  - bit6 `NVME_CAP_CSS_CSI`：多 Command Set（CSI）。
- 驱动在 `nvme_enable_ctrl()` 中：
  - 支持 CSI 时写 `CC.CSS = 0b110`；
  - 否则写 `CC.CSS = 0b000`。
- CSI 取值：
  - `NVME_CSI_NVM = 0`：NVM Command Set；
  - `NVME_CSI_ZNS = 2`：Zoned Namespace Command Set。
- 多命令集下的 Identify：
  - CNS=0x05 `NVME_ID_CNS_CS_NS`：命令集特定 Namespace；
  - CNS=0x06 `NVME_ID_CNS_CS_CTRL`：命令集特定 Controller；
  - CNS=0x08 `NVME_ID_CNS_NS_CS_INDEP`：命令集无关 Namespace。
- 驱动在 `nvme_init_non_mdts_limits()` 中用 CNS=0x06 + CSI=NVM 读取 `vsl/wzsl/wusl/dmrl/dmrsl/dmsl`；ZNS 用 CNS=0x06 + CSI=ZNS 读取 `zasl`。

#### 20.1.4 ELBAF 与 64B Guard

- NVMe 2.0 的 NVM Command Set Identify Namespace（`nvme_id_ns_nvm`）提供 `elbaf[64]`，描述扩展 LBA Format。
- `elbaf` 中的 Guard Type：
  - `NVME_NVM_NS_16B_GUARD`；
  - `NVME_NVM_NS_32B_GUARD`；
  - `NVME_NVM_NS_64B_GUARD`；
  - `NVME_NVM_NS_QTYPE_GUARD`。
- 64B Guard 时 Ref Tag 扩展到 48 位；驱动把低 32 位写入 `rw.reftag`，高 16 位写入 `rw.cdw3`（见 14.5）。

#### 20.1.5 其他 2.x / 扩展特性

| 特性 | 协议位置 | Linux 7.2 host 支持 |
| --- | --- | --- |
| FDP | `ctratt` bit19、Feature 0x1D、Log 0x20、I/O Mgmt 0x12 | 查询 + Placement ID 写流 |
| ZNS | CSI=ZNS、Zone Mgmt Send/Recv、Zone Append | `zns.c` |
| ZNS 后续扩展（如 ZNS+） | NVMe 后续规范 | 7.2 仅基础 ZNS |
| PMR | `PMRCAP/PMRCTL/PMRSTS/PMREBS/PMRSWTP`（0x0E00-0x0E10） | 仅寄存器定义，未实现 |
| Boot Partition | `BPINFO/BPRSEL/BPMBL`（0x0040-0x0048） | 未实现 |
| Telemetry | Log 0x07 Host-Initiated、0x08 Controller-Initiated | 用户态 passthrough |
| NVM Sets / Endurance Groups | Identify、Log 0x09 | Identify/展示 |
| KV Command Set | NVMe 2.x 独立命令集 | 本内核 host 未实现 |
| Subsystem Local Memory | NVMe 2.x 独立命令集 | 本内核 host 未实现 |

### 20.2 `nvme-apple` transport

`drivers/nvme/host/apple.c`（1720 行）是 Apple ANS2 NVMe 控制器的平台驱动，不走 PCIe：

- 匹配 `apple,t8015-nvme-ans2`、`apple,t8103-nvme-ans2`、`apple,nvme-ans2`；
- 使用两个 MMIO 区域：`mmio_coproc`（协处理器/RTKit）与 `mmio_nvme`（NVMe 寄存器）；
- 通过 `apple_rtkit` 与协处理器通信，通过 `apple_sart` 允许 DMA 区域；
- 使用 NVMMU（内嵌 IOMMU）为每个 tag 维护 TCB（Translation Control Block）；
- 只有一个中断。

硬件差异：

| 特性 | Apple ANS2 | 标准 PCIe NVMe |
| --- | --- | --- |
| 总线 | 平台设备 + MMIO | PCIe BAR0 |
| 队列 | 1 个 Admin + 1 个 I/O | 1 个 Admin + N 个 I/O |
| Admin 深度 | 2 | 32 |
| I/O 深度 | T8015=16，T8103=64 | 由 CAP.MQES/配置决定 |
| SQE 大小 | I/O 128 字节（`APPLE_NVME_IOSQES=7`），Admin 64 字节 | 64 字节 |
| Tag 空间 | Admin/I/O 共享，上限 0x40 | 每队列独立 CID |
| 提交方式 | T8015：SQ ring + tail doorbell；T8103：SQ 按 tag 索引 + NVMMU TCB，写 tag 到 MMIO 触发 | 写 SQ + tail doorbell |
| 完成 | 标准 16B CQE + phase，单中断轮询两个队列 | 每队列 CQE + MSI-X/轮询 |
| Async Event | 不支持 | 支持 |
| 数据描述 | 仅 PRP | PRP + SGL |

关键代码路径：

```text
apple_nvme_probe()
 ├─ devm_apple_rtkit_init() / devm_apple_sart_get()
 ├─ dma_set_mask_and_coherent()
 ├─ nvme_init_ctrl()
 ├─ 配置 MMIO、NVMMU、AQA/ASQ/ACQ
 ├─ nvme_enable_ctrl()
 ├─ nvme_init_ctrl_finish()
 ├─ apple_nvme_create_cq() / apple_nvme_create_sq()
 ├─ nvme_set_queue_count(1)
 └─ nvme_start_ctrl()

apple_nvme_queue_rq()
 ├─ nvme_setup_cmd()
 ├─ apple_nvme_map_data()（PRP）
 ├─ apple_nvme_submit_cmd_t8103()/t8015()
 └─ 触发 MMIO

apple_nvme_irq()
 ├─ apple_nvme_handle_cq(ioq)
 ├─ apple_nvme_handle_cq(adminq)
 └─ apple_nvme_complete_batch()
```

与 PCIe 驱动共享 `nvme-core`，但 transport 层完全独立；PCIe 侧的 Apple 控制器在 `nvme_id_table` 中使用 `NVME_QUIRK_128_BYTES_SQES`/`NVME_QUIRK_SHARED_TAGS`/`NVME_QUIRK_SINGLE_VECTOR` 等 quirk，ANS2 平台驱动则以自身代码处理类似限制。

### 20.3 `nvme-fabrics` 与 NVMe-oF

`drivers/nvme/host/fabrics.c`（1557 行）是 NVMe over Fabrics 的公共层，与 PCIe transport 的主要差异是“命令通过 capsule 传输，控制器寄存器通过 Property Get/Set 访问”。各 transport 通过 `nvmf_register_transport()` 注册 `nvmf_transport_ops`，由 `nvmf_create_ctrl()` 统一创建控制器。

Fabrics 命令：

- opcode `0x7F`（`nvme_fabrics_command`）；
- `fctype` 子类型：

| fctype | 命令 | 作用 |
| --- | --- | --- |
| 0x00 | Property Set | 写控制器寄存器 |
| 0x01 | Connect | 建立 Admin/I/O 队列连接 |
| 0x04 | Property Get | 读控制器寄存器 |
| 0x05 | Auth Send | DH-HMAC-CHAP 认证发送 |
| 0x06 | Auth Receive | DH-HMAC-CHAP 认证接收 |

Connect 命令：

- Admin 队列 connect：`qid=0`，`cntlid=0xffff`；
- I/O 队列 connect：指定 qid 与 `cntlid`；
- `nvmf_connect_data` 包含：
  - `hostid`；
  - `cntlid`；
  - `subsysnqn`；
  - `hostnqn`。
- `nvmf_connect_command` 包含 `qid`、`sqsize`、`cattr`、`kato`。

Property Get/Set：

- `nvmf_reg_read32/64()` 与 `nvmf_reg_write32()` 把 NVMe 寄存器访问转换为 Property 命令；
- `nvmf_subsystem_reset()` 通过 Property Set 写 NSSR。

Discovery：

- 子系统 NQN：`nqn.2014-08.org.nvmexpress.discovery`；
- Discovery Log Page：LID 0x70；
- `nvmf_disc_rsp_page_hdr`/`nvmf_disc_rsp_page_entry` 描述 transport、address、port、subnqn 等；
- `cntrltype`/`dctype` 区分 Discovery/Administrative Controller。

与 PCIe 的差异：

| 维度 | PCIe | NVMe-oF |
| --- | --- | --- |
| 命令传输 | SQ/CQ + doorbell | capsule（SQE + data） |
| 寄存器 | BAR0 MMIO | Property Get/Set |
| 队列建立 | Create CQ/SQ admin 命令 | Connect 命令 |
| Keep Alive | 可选 | 强制（fabrics） |
| 发现 | 无 | Discovery Log Page |
| 传输 | PCIe | RDMA/FC/TCP |
| 安全 | 可选 | TLS（TCP）/DH-HMAC-CHAP |

常用连接参数（`nvmf_parse_options()`）：

- `transport=`（rdma/fc/tcp）、`traddr=`、`trsvcid=`、`nqn=`；
- `hostnqn=`、`hostid=`；
- `queue_size=`、`nr_io_queues=`、`nr_write_queues=`、`nr_poll_queues=`；
- `keep_alive_tmo=`、`reconnect_delay=`、`ctrl_loss_tmo=`、`fast_io_fail_tmo=`；
- `tls`、`tls_key=`、`dhchap_secret=`、`dhchap_ctrl_secret=`。

### 20.4 多路径 failover 细节

多路径的核心对象是 `nvme_ns_head`：它拥有一个聚合块设备，`nvme_ns` 表示每条 controller 路径。

#### 20.4.1 提交路径

```text
submit_bio()
 → nvme_ns_head_submit_bio()
    ├─ bio_split_to_limits()
    ├─ nvme_find_path(head)
    │  ├─ NVME_IOPOLICY_NUMA（默认）→ nvme_numa_path()
    │  ├─ NVME_IOPOLICY_RR → nvme_round_robin_path()
    │  └─ NVME_IOPOLICY_QD → nvme_queue_depth_path()
    ├─ bio_set_dev(ns->disk->part0)
    ├─ bio->bi_opf |= REQ_NVME_MPATH
    └─ submit_bio_noacct()
```

路径选择规则：

- 跳过 controller 状态不是 LIVE/DELETING 的路径；
- 跳过 `NVME_NS_ANA_PENDING` 或未 `NVME_NS_READY` 的路径；
- ANA Optimized 优先，Non-optimized 作为 fallback；
- Inaccessible / Persistent Loss 不参与选择；
- NUMA 策略按 `node_distance()` 选择最近的优化路径；
- RR 策略在路径间轮转；
- QD 策略选择 `nr_active` 最小的路径；
- 选中的路径缓存到 `head->current_path[node]`（RCU 指针）。

无可用路径时：

- `nvme_available_path()` 为真：bio 放入 `head->requeue_list`，增加 `io_requeue_no_usable_path_count`；
- 否则直接 `bio_io_error()`，增加 `io_fail_no_available_path_count`。
- `delayed_removal_secs` 非 0 时，即使所有路径暂时不可用，也允许在窗口内 requeue，等待链路恢复。

#### 20.4.2 错误与 failover

- `nvme_decide_disposition()`：
  - `REQ_NVME_MPATH` 且 `nvme_is_path_error(status)`（SCT=0x3）→ `FAILOVER`；
  - 否则按普通重试/DNR 规则。
- `nvme_failover_req()`：
  - `nvme_mpath_clear_current_path()` 清除当前路径；
  - `ns->failover` 计数；
  - 若错误是 ANA 错误且存在 ANA log，设置 `NVME_NS_ANA_PENDING` 并调度 `ana_work`；
  - 把请求的 bio 移到 `head->requeue_list`；
  - 清零状态、结束原请求；
  - 调度 `requeue_work`。
- `nvme_requeue_work()` 重新把 bio 提交到 head，走路径选择。
- `nvme_mpath_start_request()`：
  - QD 策略下增加 `ctrl->nr_active`；
  - 记录 `bdev_start_io_acct()` 统计。
- `nvme_mpath_end_request()`：
  - 减少 `nr_active`；
  - 结束 I/O 统计。

#### 20.4.3 ANA 状态更新

- `ana_work` → `nvme_parse_ana_log()` 读取 ANA Log（LID 0x0C）；
- `nvme_update_ns_ana_state()` 更新 `ns->ana_state`；
- 从非 LIVE 变为 LIVE 时调用 `nvme_mpath_set_live()`，创建/恢复聚合磁盘；
- 状态变化后调度 `requeue_work`，让等待的 bio 重新选路。

sysfs：

| 属性 | 说明 |
| --- | --- |
| `ana_state` | 当前路径 ANA 状态 |
| `ana_grpid` | ANA Group ID |
| `iopolicy` | 子系统级路径策略 |
| `queue_depth` | 路径队列深度统计 |
| `numa_nodes` | 路径 NUMA 节点 |
| `multipath_failover_count` | failover 次数 |
| `io_requeue_no_usable_path_count` | 无可用路径导致 requeue 的次数 |
| `io_fail_no_available_path_count` | 无可用路径导致失败的次数 |

模块参数：

- `nvme_core.multipath=Y`：启用多路径；
- `nvme_core.iopolicy=numa|round-robin|queue-depth`（0644，可运行时修改）。

### 20.5 blk-mq tag / hctx 与 NVMe 队列映射

#### 20.5.1 Tagset 与 hctx

- Admin：
  - `admin_tagset.queue_depth = NVME_AQ_MQ_TAG_DEPTH = 30`；
  - `nr_hw_queues = 1`；
  - `timeout = NVME_ADMIN_TIMEOUT`。
- I/O：
  - `queue_depth = min(ctrl->sqsize, BLK_MQ_MAX_DEPTH - 1)`；
  - `nr_hw_queues = ctrl->queue_count - 1`；
  - `timeout = NVME_IO_TIMEOUT`；
  - `nr_maps = 1/2/3`（default/read/poll）。
- `nvme_init_hctx_common()`：
  - `qid = hctx_idx + 1`（I/O）或 0（admin）；
  - `hctx->driver_data = &dev->queues[qid]`；
  - `hctx->tags = dev->tagset.tags[qid-1]` 或 `admin_tagset.tags[0]`。

#### 20.5.2 tag → CID → request

```text
blk-mq 分配 tag
 → nvme_setup_cmd() 写 cmd->common.command_id = nvme_cid(req)
    └─ CID = (genctr << 12) | tag
 → 控制器执行，CQE 返回 command_id
 → nvme_handle_cqe()
    └─ nvme_find_rq(nvme_queue_tagset(nvmeq), command_id)
       ├─ 取 genctr 与 tag
       ├─ blk_mq_tag_to_rq(tags, tag)
       └─ 校验 genctr 匹配
```

- `nvme_queue_tagset(nvmeq)` 选择 admin 或 I/O tagset；
- `genctr` 防止陈旧 CQE 误匹配；
- Apple `NVME_QUIRK_SHARED_TAGS` 时 I/O tagset `reserved_tags = NVME_AQ_DEPTH`，避免与 Admin tag 冲突。

#### 20.5.3 queue map 与 CPU 亲和性

- `nvme_pci_map_queues()`：
  - `map->nr_queues = dev->io_queues[type]`；
  - `map->queue_offset` 累加；
  - 非 poll：`blk_mq_map_hw_queues(map, dev->dev, offset)`，offset 跳过 Admin vector；
  - poll：`blk_mq_map_queues(map)`。
- `blk_mq_update_nr_hw_queues()`：
  - 复位后队列数变化时更新；
  - 释放多余队列（`nvme_free_queues()`）；
  - 失败或收紧队列数时可能重试。

#### 20.5.4 队列深度与保留槽

- `dev->ctrl.sqsize = dev->q_depth - 1`；
- I/O tagset 深度不超过 `sqsize`，保证 SQ 始终留一个空槽；
- Admin 队列深度 32，AEN 占 CID 31，blk-mq tag 深度 30；
- 队列深度还受 `BLK_MQ_MAX_DEPTH` 与 `io_queue_depth` 限制。

### 20.6 性能调优

#### 20.6.1 队列与中断

| 参数/机制 | 默认 | 调整方向与代价 |
| --- | --- | --- |
| `nvme.io_queue_depth` | 1024 | 提高可增加未完成 I/O，受 CAP.MQES、blk-mq 深度、内存限制；降低可减少队列内存与尾延迟；下一次 reset/probe 生效 |
| `nvme.write_queues` | 0 | 设置专用写队列，隔离读写；受可用队列数限制，reset 时生效 |
| `nvme.poll_queues` | 0 | 低延迟轮询，消耗 CPU；至少保留 1 个非 poll 队列 |
| `nvme.use_threaded_interrupts` | 0 | 线程化完成处理，可能降低硬中断压力，但增加调度延迟 |
| IRQ affinity | 自动 | 每 I/O 队列一个向量；CPU/队列数不匹配时亲和性收益下降 |
| `nvme_core.io_timeout` | 30s | 超时检测与恢复激进度 |
| `nvme_core.admin_timeout` | 60s | Admin 命令超时 |

#### 20.6.2 数据路径

| 参数/机制 | 默认 | 说明 |
| --- | --- | --- |
| `nvme.sgl_threshold` | 32KiB | 平均段大小达到阈值用 SGL；0 禁用 SGL；页间隙/用户命令强制 SGL |
| `max_hw_sectors` | 8MiB 上限 | 受 `MDTS` 限制；大 I/O 提高吞吐但增加尾延迟 |
| `nvme.use_cmb_sqes` | 1 | SQ 放 CMB，减少 PCIe 读；CMB 容量可能降低队列深度，低于 64 时禁用 |
| `nvme.max_host_mem_size_mb` | 128 | HMB 大小；更多 FTL 缓存 vs 主机内存/功耗 |
| P2P DMA | 自动 | CMB 作为 P2P 资源；需设备与 IOMMU 支持 |
| poll 队列 + io_uring IOPOLL | 关闭 | 最低延迟路径，需要应用配合 |

#### 20.6.3 电源与 APST

- `nvme_core.default_ps_max_latency_us`（默认 100000）：
  - 提高允许进入更深电源状态，降低功耗但增加唤醒延迟；
  - 设为 0 关闭 APST。
- 每设备可通过 PM QoS `power/pm_qos_latency_tolerance_us` 调整；
- `nvme_core.apst_primary_timeout_ms` / `nvme_core.apst_secondary_timeout_ms` 与 latency tolerance 控制空闲进入策略；
- `NVME_QUIRK_NO_DEEPEST_PS` / `NVME_QUIRK_NO_APST` 用于问题设备。

#### 20.6.4 多路径与 NUMA

- `nvme_core.iopolicy=numa`（默认）优先本地 NUMA 路径；
- `round-robin` 适合多路径带宽聚合；
- `queue-depth` 适合避免单路径拥塞；
- 共享 namespace 需要 `nvme_core.multipath=Y`（boot 参数，0444）；
- `nvme_core.multipath_always_on`（boot 参数，0444）控制私有 namespace 是否也创建 multipath 节点。

#### 20.6.5 调优建议

1. 先确认队列数：`nvme.io_queue_depth`、`nvme.write_queues`、`nvme.poll_queues` 与 CPU 拓扑匹配；
2. 低延迟场景：减少中断开销，使用 poll 队列 + io_uring IOPOLL；
3. 高吞吐场景：提高队列深度、启用 SGL（降低 `sgl_threshold`）、确保 IRQ affinity；
4. 读多写少：设置 `write_queues=0` 共享队列；读写混合：拆分写队列；
5. CMB/HMB：确认硬件支持与容量，避免 CMB 降低队列深度、HMB 过大影响系统内存；
6. 功耗敏感：调整 APST/PS 最大延迟，避免 `nvme_core.default_ps_max_latency_us=0` 带来的功耗上升；
7. 多路径：共享 namespace + ANA 时启用 multipath，按负载选择 iopolicy。

#### 20.6.6 测量与验证方法

- 吞吐/延迟：`fio` 使用 `direct=1`、`io_uring`/`libaio`，扫描 `iodepth`、`numjobs`、`bs`；对比不同队列深度与 poll 队列配置。
- 中断/队列：`/proc/interrupts` 观察每队列中断分布；`mpstat -P ALL` 查看 CPU 占用；`perf stat` 观察上下文切换与 cache miss。
- 块层：`iostat -x` 查看 `aqu-sz`、`r_await`、`w_await`；`blktrace` + `btt` 分析队列延迟组成。
- 队列深度：`/sys/block/nvme0n1/queue/nr_requests`、`/sys/block/nvme0n1/queue/scheduler`。
- CMB/HMB：`/sys/class/nvme/nvme0/{cmb,cmbloc,cmbsz,hmb}`；`dmesg` 中 “allocated ... host memory buffer” 与 “default/read/poll queues”。
- APST：`nvme id-ctrl`、`nvme get-feature -f 0x0c`；`/sys/class/nvme/nvme0/power/pm_qos_latency_tolerance_us`。
- 多路径：`ana_state`、`iopolicy`、`multipath_failover_count`；`nvme ana-log`。
- PCIe 链路：`lspci -vv` 查看 LnkSta/Speed/Width；`dmesg` 查看 AER 与复位日志。

---

*文档基于 Linux 7.2.0 源码整理，协议字段以 `include/linux/nvme.h` 与 `drivers/nvme/host/pci.c` 的实现为准。*
