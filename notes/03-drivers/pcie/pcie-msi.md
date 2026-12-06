# MSI/MSI-X 中断：从原理到代码实现

> 代码基线：Linux 7.2.0（`Makefile` 中 VERSION/PATCHLEVEL/SUBLEVEL），ARM64 + GICv3 ITS。
>
> 当前 `.config` 关键项：`CONFIG_PCI_MSI=y`、`CONFIG_GENERIC_MSI_IRQ=y`、
> `CONFIG_IRQ_DOMAIN_HIERARCHY=y`、`CONFIG_ARM_GIC_V3_ITS=y`、
> `CONFIG_IRQ_MSI_IOMMU=y`、`CONFIG_PCI_MSI_ARCH_FALLBACKS` 未启用、
> `CONFIG_GENERIC_IRQ_RESERVATION_MODE` 未启用、`CONFIG_GENERIC_IRQ_DEBUGFS` 未启用。

## 目录

- [1. 从 INTx 到 MSI](#1-从-intx-到-msi)
- [2. MSI 协议原理](#2-msi-协议原理)
- [3. MSI-X 协议原理](#3-msi-x-协议原理)
- [4. Linux 软件架构](#4-linux-软件架构)
- [5. 核心数据结构](#5-核心数据结构)
- [6. 初始化与 IRQ domain 建立](#6-初始化与-irq-domain-建立)
- [7. 驱动 API](#7-驱动-api)
- [8. MSI 使能代码走读](#8-msi-使能代码走读)
- [9. MSI-X 使能代码走读](#9-msi-x-使能代码走读)
- [10. 消息合成与写硬件](#10-消息合成与写硬件)
- [11. 中断触发与处理路径](#11-中断触发与处理路径)
- [12. 掩码、多向量与亲和性](#12-掩码多向量与亲和性)
- [13. 生命周期、PM 与恢复](#13-生命周期pm-与恢复)
- [14. 虚拟化与 IOMMU](#14-虚拟化与-iommu)
- [15. 调试与常见问题](#15-调试与常见问题)
- [16. 当前配置差异](#16-当前配置差异)
- [17. 关键文件清单](#17-关键文件清单)

---

## 1. 从 INTx 到 MSI

### 1.1 INTx 的局限

传统 PCI 中断（INTx）使用 `INTA#`～`INTD#` 四根**电平触发、共享**的边带信号：

- 一条 PCI 总线上的多个设备共享中断线，Linux 必须用 `IRQF_SHARED` 把多个
  handler 挂在同一个 `irqaction` 链表上；
- 中断处理函数必须先读设备寄存器确认“是不是我”，不是则返回
  `IRQ_NONE`，由 `note_interrupt()` 统计；
- 电平信号需要设备在 handler 中清除，清除时序错误会导致中断风暴；
-  IRQ 路由依赖平台中断表（PCI IRQ link、swizzle），固件/ACPI 配置复杂；
- 无法从中断本身区分是哪个设备、哪个队列，天生缺少“向量身份”。

### 1.2 MSI 的思路

MSI（Message Signaled Interrupt，PCI 2.2 引入）把“拉中断线”改成**设备向一个
平台约定的地址写一个 DWORD**：

```text
设备 --PCIe MemWr TLP--> 中断控制器映射的地址
                         └─ 写数据中携带向量号/事件号
```

这个写请求是 posted write，不占用 INTx 线，也不需要目标设备回读。中断控制器
把这次写翻译成一个中断，送给某个 CPU。

MSI-X（PCI 3.0 引入）在此基础上把“一个功能一组消息”扩展为**一张最多 2048 项的
消息表**，每一项都有自己的地址、数据和掩码位。

### 1.3 INTx / MSI / MSI-X 对比

| 特性 | INTx | MSI | MSI-X |
| --- | --- | --- | --- |
| 信号形式 | 电平边带线 | 内存写（MemWr TLP） | 内存写（MemWr TLP） |
| 向量数量 | 1（每功能） | 1～32（2 的幂） | 1～2048 |
| 消息地址 | 无 | 所有向量共用一个地址 | 每个表项独立 |
| 消息数据 | 无 | 基值 + 向量索引 | 每个表项独立 |
| 每向量掩码 | 无 | 可选（Mask 寄存器） | 每表项 Mask 位 |
| 共享 | 必须共享 | 不共享 | 不共享 |
| 配置位置 | 配置空间/平台路由 | 配置空间 Capability | 配置空间 + MMIO BAR 表 |
| 触发语义 | 电平 | 边沿（消息） | 边沿（消息） |
| 典型问题 | 共享、风暴、路由 | 向量少、不能独立寻址 | 表映射失败、BAR 未分配 |

[![INTx 与 MSI / MSI-X 信号路径对比](images/msi-01-signal-path.svg)](images/msi-01-signal-path.svg)

---

## 2. MSI 协议原理

### 2.1 Capability 结构布局

MSI 能力是 PCI 配置空间标准 Capability，Capability ID 为 `0x05`。寄存器偏移
相对于 Capability 起始地址：

```text
32 位地址格式                          64 位地址格式
0x00  Cap ID(0x05) | Next              0x00  Cap ID(0x05) | Next
0x02  Message Control                  0x02  Message Control
0x04  Message Address [31:0]           0x04  Message Address [31:0]
0x08  Message Data [15:0]              0x08  Message Address [63:32]
0x0a  Reserved                         0x0c  Message Data [15:0]
0x0c  Mask [31:0]        （可选）       0x10  Mask [31:0]        （可选）
0x10  Pending [31:0]     （可选）       0x14  Pending [31:0]     （可选）
```

寄存器定义见 [pci_regs.h:315](file:///home/louis/code/linux/include/uapi/linux/pci_regs.h#L315-L329)：

| 宏 | 偏移 | 含义 |
| --- | --- | --- |
| `PCI_MSI_FLAGS` | `0x02` | Message Control |
| `PCI_MSI_FLAGS_ENABLE` | bit 0 | MSI 使能 |
| `PCI_MSI_FLAGS_QMASK` | bits 3:1 | 设备支持的最大向量数（log2） |
| `PCI_MSI_FLAGS_QSIZE` | bits 6:4 | 软件配置的向量数（log2） |
| `PCI_MSI_FLAGS_64BIT` | bit 7 | 支持 64 位消息地址 |
| `PCI_MSI_FLAGS_MASKBIT` | bit 8 | 支持每向量掩码 |
| `PCI_MSI_ADDRESS_LO/HI` | `0x04/0x08` | 消息地址低/高 32 位 |
| `PCI_MSI_DATA_32/64` | `0x08/0x0c` | 消息数据（通常 16 位） |
| `PCI_MSI_MASK_32/64` | `0x0c/0x10` | 每向量掩码 |
| `PCI_MSI_PENDING_32/64` | `0x10/0x14` | 每向量挂起位 |

[![MSI / MSI-X 寄存器与表结构](images/msi-02-register-layout.svg)](images/msi-02-register-layout.svg)

### 2.2 Message Control 的语义

`Message Control` 里有三组容易混淆的字段：

1. **Multiple Message Capable（bits 3:1）**：设备硬件能力，表示最多支持
   `2^value` 个向量。例如值为 5 表示最多 32 个。Linux 用
   `pci_msi_vec_count()` 读取，返回 `1 << QMASK`
   （[msi.c:493](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L493-L505)）。
2. **Multiple Message Enable（bits 6:4）**：软件实际配置的向量数，同样是
   log2 编码，且不能超过 Capable。Linux 在
   [msi_setup_msi_desc()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L294-L328)
   中计算：

   ```c
   desc.pci.msi_attrib.multiple = ilog2(__roundup_pow_of_two(nvec));
   ```

   真正写入硬件发生在
   [pci_write_msg_msi()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L197-L216)：

   ```c
   FIELD_MODIFY(PCI_MSI_FLAGS_QSIZE, &msgctl, desc->pci.msi_attrib.multiple);
   ```

   因此 MSI 的实际向量数总是 2 的幂，驱动请求 6 个向量会得到 8 个。
3. **Enable（bit 0）**：功能级总开关。MSI 使能后设备不再发 INTx；关闭后如果
   设备不支持 INTx Disable，可能重新拉电平线。

### 2.3 消息格式

MSI 的消息由“地址 + 数据”组成，格式由中断控制器体系结构定义。

#### x86 LAPIC

x86 的 MSI 地址通常落在 `0xFEE00000` 段，数据中编码向量号、投递模式、电平/
边沿等：

```text
address_lo = 0xFEE00000 | (dest_apicid << 12) | (RH << 3) | (DM << 2)
address_hi = 0
data       = vector[7:0] | (delivery_mode[2:0] << 8) |
             (dest_mode_logical << 11) | (active_low << 14) | (is_level << 15)
```

Linux 的位域定义在
[arch/x86/include/asm/msi.h:14](file:///home/louis/code/linux/arch/x86/include/asm/msi.h#L14-L60)，
消息合成在
[__irq_msi_compose_msg()](file:///home/louis/code/linux/arch/x86/kernel/apic/apic.c#L2292-L2320)。

#### ARM64 GICv3 ITS

GICv3 的 MSI 由 ITS（Interrupt Translation Service）翻译：

```text
address = ITS 物理基地址 + GITS_TRANSLATER（偏移 0x10040）
data    = EventID（设备事件号）
```

关键点：

- 消息地址不是“CPU 地址”，而是 **ITS 的翻译窗口**；
- 消息里**没有 DeviceID**。ITS 从 PCIe TLP 的 Requester ID（RID）推导
  DeviceID，再用 `(DeviceID, EventID)` 查 ITS 翻译表（ITT），得到 LPI；
- 驱动/PCI 核心只负责把 `address/data` 写进设备，真正建立
  `(DeviceID, EventID) -> LPI` 映射的是 ITS 驱动。

对应代码：

- 消息地址计算：
  [its_irq_get_msi_base()](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L1807-L1812)
- 消息合成：
  [its_irq_compose_msi_msg()](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L1814-L1821)
- `GITS_TRANSLATER` 定义：
  [arm-gic-v3.h:380](file:///home/louis/code/linux/include/linux/irqchip/arm-gic-v3.h#L380)
- RID 获取：
  [pci_msi_domain_get_msi_rid()](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L364-L376)
- ITS 准备阶段把 RID 放进 scratchpad：
  [its_pci_msi_prepare()](file:///home/louis/code/linux/drivers/irqchip/irq-gic-its-msi-parent.c#L67-L109)
- ITS 建立 `(DeviceID, EventID)` 映射：
  [its_send_mapti()](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L1327-L1336)

[![x86 LAPIC 与 ARM64 GICv3 ITS 的 MSI 消息格式](images/msi-03-message-format.svg)](images/msi-03-message-format.svg)

### 2.4 Multiple MSI

MSI 允许一个功能申请多个向量，但所有向量共用同一个消息地址，数据值按向量
索引递增：

```text
向量 0：address = A, data = D + 0
向量 1：address = A, data = D + 1
...
```

设备通过 `Multiple Message Enable` 知道应该发几个数据值。Linux 侧对应关系：

- 一个 `msi_desc` 描述整个 MSI 功能，`nvec_used = N`；
- `desc->irq` 是第一个 Linux virq，后续 virq 为 `desc->irq + i`；
- 每向量掩码位为 `BIT(irq - desc->irq)`。

因为多个向量共享地址，**MSI 通常不能把不同向量独立定向到不同 CPU**；是否
可以单独 steering 取决于平台（见 `MSI_FLAG_NO_AFFINITY`）。GICv3 ITS 通过
EventID + MOVI 可以做到逐 LPI 迁移，这是 ITS 相对传统 MSI 的一个优势。

### 2.5 MSI 的固有限制

- 最多 32 个向量；
- 所有向量共用一个地址（传统平台），不能像 MSI-X 一样每向量独立编程；
- 每向量掩码是可选能力，早期设备可能没有；
- 没有 MSI-X 的 PBA 那样的独立挂起位图（MSI 有 Pending 寄存器，但 Linux
  正常路径不使用）；
- 功能级 Enable，配置期间必须保证不会产生杂散中断；
- 某些设备谎报 Mask 能力，Linux 用 `PCI_DEV_FLAGS_HAS_MSI_MASKING` 修正
  （[quirks.c:6269](file:///home/louis/code/linux/drivers/pci/quirks.c#L6269)）。

---

## 3. MSI-X 协议原理

### 3.1 Capability 结构

MSI-X 的 Capability ID 为 `0x11`：

```text
0x00  Cap ID(0x11) | Next
0x02  Message Control
        bits 10:0  Table Size（N-1，最大 2047，即 2048 项）
        bit 14     MASKALL（屏蔽整张表）
        bit 15     ENABLE
0x04  Table Offset
        bits 2:0   BIR（使用哪个 BAR）
        bits 31:3  Offset（8 字节对齐）
0x08  PBA Offset
        bits 2:0   BIR
        bits 31:3  Offset
```

定义见
[pci_regs.h:332](file:///home/louis/code/linux/include/uapi/linux/pci_regs.h#L332-L352)。

与 MSI 不同，MSI-X 的消息表放在 **设备 BAR 的 MMIO 空间** 里，而不是配置空间。
每个表项 16 字节：

```text
MSI-X Table Entry（16 字节）
+0x00  Message Address [31:0]
+0x04  Message Address [63:32]
+0x08  Message Data [31:0]
+0x0c  Vector Control
         bit 0       Mask
         bits 31:16  Steering Tag（TPH，可选）
```

PBA（Pending Bit Array）是一个只读位图，每个向量一位，记录被 mask 期间到达的
消息。Linux 常规路径不读取 PBA，但硬件用它实现“先挂起、后投递”。

### 3.2 MSI 与 MSI-X 的差异

| 维度 | MSI | MSI-X |
| --- | --- | --- |
| 最大向量 | 32 | 2048 |
| 消息地址 | 所有向量共用 | 每表项独立 |
| 消息数据 | 基值 + 索引 | 每表项独立 |
| 向量掩码 | 可选 Mask 寄存器 | 每表项 Mask 位 |
| 挂起位图 | Pending 寄存器（可选） | PBA（必有） |
| 表位置 | 配置空间 | MMIO BAR |
| 使能 | MSI Enable | MSI-X Enable + MASKALL |
| 描述符模型 | 一个 `msi_desc` 管 N 个向量 | 每个表项一个 `msi_desc` |
| 独立定向 | 通常不行 | 可以（每表项地址可不同） |

### 3.3 MSI-X 编程规则

MSI-X 规范要求：**修改表项的 Address/Data 时必须保证该表项处于 mask 状态**，
否则行为未定义。Linux 在
[pci_write_msg_msix()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L218-L246)
中严格遵守：

```c
if (unmasked)
    pci_msix_write_vector_ctrl(desc, ctrl | PCI_MSIX_ENTRY_CTRL_MASKBIT);

writel(msg->address_lo, base + PCI_MSIX_ENTRY_LOWER_ADDR);
writel(msg->address_hi, base + PCI_MSIX_ENTRY_UPPER_ADDR);
writel(msg->data,       base + PCI_MSIX_ENTRY_DATA);

if (unmasked)
    pci_msix_write_vector_ctrl(desc, ctrl);

/* Ensure that the writes are visible in the device */
readl(base + PCI_MSIX_ENTRY_DATA);
```

其他规则：

- 使能 MSI-X 时先置 `MASKALL`，所有表项编程完成后再清 `MASKALL`
  （[msix_capability_init()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L722-L776)）；
- 表项 mask 后，消息会进入 PBA，不会丢失；
- 写表项后需要一次 read back 作为 flush（PCIe posted write）；
- 表偏移必须 8 字节对齐，BAR 必须已经分配，否则 `ioremap` 失败。

---

## 4. Linux 软件架构

MSI 在 Linux 中跨了四层：

```text
设备驱动
  │  pci_alloc_irq_vectors() / pci_irq_vector() / pci_free_irq_vectors()
  ▼
PCI/MSI 核心（drivers/pci/msi/）
  │  msi_desc 管理、Capability 编程、MSI/MSI-X irq_chip
  ▼
通用 MSI 核心（kernel/irq/msi.c + include/linux/msi.h）
  │  MSI irq_domain、描述符 xarray、分配/激活/释放
  ▼
MSI 父域（GICv3 ITS / x86 vector / 平台 MSI 控制器）
  │  msi_parent_ops，提供 DeviceID/EventID 翻译与 LPI 分配
  ▼
中断控制器域（GICv3 LPI / APIC）
  │
  ▼
硬件
```

几个关键概念：

1. **MSI parent domain（父域）**：由中断控制器驱动创建，例如 ITS 在
   [its_init_domain()](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L5129-L5152)
   中通过 `msi_create_parent_irq_domain()` 创建，带
   `IRQ_DOMAIN_FLAG_MSI_PARENT`。
2. **Per-device MSI domain（设备域）**：每个 PCI 设备第一次使能 MSI/MSI-X 时
   动态创建，带 `IRQ_DOMAIN_FLAG_MSI_DEVICE`，负责该设备的
   mask/unmask 和 `irq_write_msi_msg`。
3. **消息合成**：设备域激活中断时，沿 `parent_data` 向上找到能
   `irq_compose_msi_msg` 的 chip（ITS），合成消息，再由设备域的
   `irq_write_msi_msg` 写入 PCI 配置空间或 MSI-X 表。
4. **hwirq 的含义**：设备域的 hwirq 是 MSI 索引（MSI-X 为表项号；
   MSI 为从 0 开始的向量序号），
   父域 ITS 的 hwirq 才是 LPI 号。

`/proc/interrupts` 中能看到这种层次命名：

```text
ITS-PCI-MSIX-0000:01:00.0   0-edge  ...
ITS-PCI-MSIX-0000:01:00.0   1-edge  ...
ITS-PCI-MSI-0000:00:1c.0    0-edge  ...
```

`ITS-` 前缀来自 `gic_v3_its_msi_parent_ops.prefix`
（[irq-gic-its-msi-parent.c:321](file:///home/louis/code/linux/drivers/irqchip/irq-gic-its-msi-parent.c#L321-L329)），
后面的 `0-edge` 是设备域 hwirq，即 MSI-X 表项索引。

---

## 5. 核心数据结构

### 5.1 `struct msi_msg`

[include/linux/msi.h:61](file:///home/louis/code/linux/include/linux/msi.h#L61-L74)：

```c
struct msi_msg {
    union {
        u32 address_lo;
        arch_msi_msg_addr_lo_t arch_addr_lo;
    };
    union {
        u32 address_hi;
        arch_msi_msg_addr_hi_t arch_addr_hi;
    };
    union {
        u32 data;
        arch_msi_msg_data_t arch_data;
    };
};
```

体系结构可以定义自己的位域（x86 就是如此），但 PCI 核心只把它当成三个 32
位值写入硬件。`msi_desc::msg` 会缓存最后一次写入的消息，用于电源恢复和
`pci_restore_msi_state()`。

### 5.2 `struct pci_msi_desc`

[include/linux/msi.h:108](file:///home/louis/code/linux/include/linux/msi.h#L108-L126)：

| 字段 | 作用 |
| --- | --- |
| `msi_mask` / `msix_ctrl` | MSI 掩码寄存器缓存 / MSI-X 向量控制缓存（union） |
| `is_msix` | 是否 MSI-X |
| `multiple` | 已配置向量数的 log2 |
| `multi_cap` | 硬件支持向量数的 log2 |
| `can_mask` | 是否支持每向量掩码 |
| `is_64` | 是否 64 位消息地址 |
| `is_virtual` | 虚拟 MSI-X 表项（XEN 等） |
| `default_irq` | 使能 MSI 前的 INTx IRQ |
| `mask_pos` | MSI Mask 寄存器在配置空间的偏移 |
| `mask_base` | MSI-X 表在 MMIO 中的基址 |

注意 `msi_mask` 与 `msix_ctrl` 是 union：MSI 用 32 位掩码数组，MSI-X 用 32 位
向量控制字。它们分别对应两种硬件的不同语义，不会同时使用。

### 5.3 `struct msi_desc`

[include/linux/msi.h:183](file:///home/louis/code/linux/include/linux/msi.h#L183-L206)：

| 字段 | 作用 |
| --- | --- |
| `irq` | MSI 功能的第一个 virq（MSI-X 每个描述符一个 virq） |
| `nvec_used` | 该描述符使用的向量数（MSI 可 > 1） |
| `dev` | 所属 device |
| `msg` | 最后一次写入的消息缓存 |
| `affinity` | 可选的亲和性描述数组 |
| `iommu_msi_iova/shift` | IOMMU 覆盖 MSI 地址时使用 |
| `write_msi_msg` | 写消息后的回调（VFIO/IMS 等） |
| `msi_index` | MSI-X 表项索引；MSI 通常为 0 |
| `pci` | PCI 私有数据（`pci_msi_desc`） |

MSI 与 MSI-X 的描述符模型不同：

- **MSI**：一个 `msi_desc`，`nvec_used = N`，`irq` 是第一个 virq，
  `msi_index = 0`；N 个 virq 共享同一描述符，靠 `irq - desc->irq` 定位
  掩码位。
- **MSI-X**：每个表项一个 `msi_desc`，`nvec_used = 1`，
  `msi_index = 表项号`，`desc->irq == irq_data->irq`。

### 5.4 MSI domain 结构

| 结构 | 位置 | 作用 |
| --- | --- | --- |
| `struct msi_domain_ops` | [msi.h:452](file:///home/louis/code/linux/include/linux/msi.h#L452-L477) | `get_hwirq/msi_init/msi_free/msi_prepare/msi_teardown/prepare_desc/set_desc/domain_alloc_irqs/domain_free_irqs/msi_translate` |
| `struct msi_domain_info` | [msi.h:497](file:///home/louis/code/linux/include/linux/msi.h#L497-L510) | domain 的 flags、bus_token、hwsize、ops、chip、handler |
| `struct msi_domain_template` | [msi.h:520](file:///home/louis/code/linux/include/linux/msi.h#L520-L526) | 设备域模板：chip + ops + info + alloc_info |
| `struct msi_parent_ops` | [msi.h:617](file:///home/louis/code/linux/include/linux/msi.h#L617-L627) | 父域能力：`supported_flags/required_flags/chip_flags/init_dev_msi_info` |
| `struct msi_dev_domain` | [msi.h:226](file:///home/louis/code/linux/include/linux/msi.h#L226-L229) | 每设备的管理结构：xarray + domain |

`msi_domain_info` 的 flags 分两类（[msi.h:538](file:///home/louis/code/linux/include/linux/msi.h#L538-L591)）：

- bit 0～15：通用 MSI 能力，如 `MSI_FLAG_USE_DEF_DOM_OPS`、
  `MSI_FLAG_ACTIVATE_EARLY`、`MSI_FLAG_DEV_SYSFS`、`MSI_FLAG_FREE_MSI_DESCS`；
- bit 16～31：与父域相关的能力，如 `MSI_FLAG_MULTI_PCI_MSI`、
  `MSI_FLAG_PCI_MSIX`、`MSI_FLAG_PCI_MSIX_ALLOC_DYN`、
  `MSI_FLAG_NO_MASK`、`MSI_FLAG_NO_AFFINITY`。

父域通过 `msi_parent_ops.supported_flags` 裁剪设备域能力，通过
`required_flags` 强制某些能力；`msi_lib_init_dev_msi_info()` 完成合并
（[irq-msi-lib.c:26](file:///home/louis/code/linux/drivers/irqchip/irq-msi-lib.c#L26-L133)）。

### 5.5 MSI irq_chip

PCI/MSI 设备域使用两份模板：

- MSI：`pci_msi_template`，chip 名为 `"PCI-MSI"`
  （[irqdomain.c:125](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L125-L144)）；
- MSI-X：`pci_msix_template`，chip 名为 `"PCI-MSIX"`
  （[irqdomain.c:179](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L179-L200)）。

chip 回调：

| 回调 | MSI | MSI-X |
| --- | --- | --- |
| `irq_startup` | `pci_irq_startup_msi()` | `pci_irq_startup_msix()` |
| `irq_shutdown` | `pci_irq_shutdown_msi()` | `pci_irq_shutdown_msix()` |
| `irq_mask` | `pci_irq_mask_msi()` | `pci_irq_mask_msix()` |
| `irq_unmask` | `pci_irq_unmask_msi()` | `pci_irq_unmask_msix()` |
| `irq_write_msi_msg` | `pci_msi_domain_write_msg()` | 同左 |

两者的 `flags` 都有 `IRQCHIP_ONESHOT_SAFE`。

### 5.6 `struct pci_dev` 中的 MSI 字段

[include/linux/pci.h:380](file:///home/louis/code/linux/include/linux/pci.h#L380-L394)、
[469](file:///home/louis/code/linux/include/linux/pci.h#L469-L478)、
[532](file:///home/louis/code/linux/include/linux/pci.h#L532-L533)：

| 字段 | 作用 |
| --- | --- |
| `msi_cap` | MSI Capability 偏移（0 表示不支持） |
| `msix_cap` | MSI-X Capability 偏移 |
| `msi_enabled` | MSI 已使能 |
| `msix_enabled` | MSI-X 已使能 |
| `msi_addr_mask` | 设备可寻址的 MSI 地址位掩码（32 位设备） |
| `msix_base` | MSI-X 表在 MMIO 中的映射基址 |
| `msi_lock` | 保护 MSI 掩码寄存器读改写 |
| `is_msi_managed` | 是否由 devres 自动释放 |

[![Linux MSI 对象模型与 IRQ domain 层次](images/msi-04-object-model.svg)](images/msi-04-object-model.svg)

---

## 6. 初始化与 IRQ domain 建立

### 6.1 启动时发现能力

PCI 设备枚举时，`pci_device_add()` 调用 `pci_init_capabilities()`
（[probe.c:2656](file:///home/louis/code/linux/drivers/pci/probe.c#L2656-L2686)），其中：

- `pci_msi_init()`：查找 `PCI_CAP_ID_MSI`，如果固件留了 Enable 位则关闭，
  并根据是否 64 位地址设置 `msi_addr_mask`
  （[pcidev_msi.c:12](file:///home/louis/code/linux/drivers/pci/msi/pcidev_msi.c#L12-L28)）；
- `pci_msix_init()`：查找 `PCI_CAP_ID_MSIX`，关闭遗留的 Enable 位
  （[pcidev_msi.c:30](file:///home/louis/code/linux/drivers/pci/msi/pcidev_msi.c#L30-L43)）。

这一步只“关闭并记录”，不分配中断。

### 6.2 给设备绑定 MSI domain

`pci_device_add()` 末尾调用 `pci_set_msi_domain()`
（[probe.c:2716](file:///home/louis/code/linux/drivers/pci/probe.c#L2716-L2730)）：

```text
pci_dev_msi_domain()
├─ dev_get_msi_domain(dev)           平台在 pcibios_device_add() 中设置
├─ pci_msi_get_device_domain(dev)    IORT / DT 的 msi-parent 映射
└─ dev_get_msi_domain(&dev->bus->dev) 继承 host bridge 的默认 domain
```

ARM64 上通常由 ACPI IORT 或设备树 `msi-parent` 指向 ITS，因此设备拿到的
是 **ITS 的 MSI parent domain**。

### 6.3 ITS 父域的创建

ITS 驱动 probe 时调用
[its_init_domain()](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L5129-L5152)：

```c
struct irq_domain_info dom_info = {
    .fwnode       = its->fwnode_handle,
    .ops          = &its_domain_ops,        /* alloc/free/activate/deactivate */
    .domain_flags = its->msi_domain_flags,
    .parent       = its_parent,             /* GICv3 LPI domain */
};
...
msi_create_parent_irq_domain(&dom_info, &gic_v3_its_msi_parent_ops);
```

父域能力由 `gic_v3_its_msi_parent_ops` 描述
（[irq-gic-its-msi-parent.c:321](file:///home/louis/code/linux/drivers/irqchip/irq-gic-its-msi-parent.c#L321-L329)）：

```c
.supported_flags = MSI_GENERIC_FLAGS_MASK |
                   MSI_FLAG_PCI_MSIX |
                   MSI_FLAG_MULTI_PCI_MSI,
.required_flags  = MSI_FLAG_USE_DEF_DOM_OPS |
                   MSI_FLAG_USE_DEF_CHIP_OPS |
                   MSI_FLAG_PCI_MSI_MASK_PARENT,
.chip_flags      = MSI_CHIP_FLAG_SET_EOI,
.bus_select_token = DOMAIN_BUS_NEXUS,
.prefix          = "ITS-",
.init_dev_msi_info = its_init_dev_msi_info,
```

`prefix` 决定 `/proc/interrupts` 里的 `ITS-` 前缀；
`MSI_FLAG_PCI_MSI_MASK_PARENT` 表示运行时 mask/unmask 优先交给父域
（ITS 的 LPI 配置），而不是每次都写 PCI 配置空间。

### 6.4 每设备 MSI domain 的创建

第一次调用 `pci_alloc_irq_vectors()` 时，PCI/MSI 核心会创建设备域：

```text
pci_setup_msi_device_domain() / pci_setup_msix_device_domain()
  [irqdomain.c:239 / 272]
    └─ msi_create_device_irq_domain()
         [kernel/irq/msi.c:1029]
       ├─ kmemdup(pci_msi_template / pci_msix_template)
       ├─ 生成 fwnode 名字（"ITS-PCI-MSI-0000:xx:xx.x"）
       ├─ msi_setup_device_data(dev)          初始化 xarray/lock
       ├─ pops->init_dev_msi_info()           合并父域能力
       │    └─ its_init_dev_msi_info()
       │       └─ msi_lib_init_dev_msi_info()
       ├─ __msi_create_irq_domain(... IRQ_DOMAIN_FLAG_MSI_DEVICE, parent)
       └─ msi_domain_prepare_irqs()           预留 ITS 资源
```

形成的 domain 栈：

```text
GICv3 LPI domain（irq-gic-v3.c，handle_fasteoi_irq）
  └─ ITS MSI parent domain（IRQ_DOMAIN_FLAG_MSI_PARENT，its_domain_ops）
       └─ per-device PCI-MSIX domain（IRQ_DOMAIN_FLAG_MSI_DEVICE，msi_domain_ops）
            └─ 每个 MSI-X 表项一个 virq
```

---

## 7. 驱动 API

### 7.1 推荐 API

| API | 位置 | 说明 |
| --- | --- | --- |
| `pci_alloc_irq_vectors()` | [api.c:232](file:///home/louis/code/linux/drivers/pci/msi/api.c#L232-L238) | 申请 1～N 个向量，自动按 MSI-X → MSI → INTx 回退 |
| `pci_alloc_irq_vectors_affinity()` | [api.c:252](file:///home/louis/code/linux/drivers/pci/msi/api.c#L252-L297) | 带亲和性要求 |
| `pci_irq_vector()` | [api.c:311](file:///home/louis/code/linux/drivers/pci/msi/api.c#L311-L321) | 由设备相对索引取 Linux virq |
| `pci_irq_get_affinity()` | [api.c:340](file:///home/louis/code/linux/drivers/pci/msi/api.c#L340-L364) | 取向量亲和性掩码 |
| `pci_free_irq_vectors()` | [api.c:379](file:///home/louis/code/linux/drivers/pci/msi/api.c#L379-L384) | 释放所有向量 |
| `pci_restore_msi_state()` | [api.c:394](file:///home/louis/code/linux/drivers/pci/msi/api.c#L394-L399) | 恢复缓存的 MSI/MSI-X 状态 |

`flags`：

- `PCI_IRQ_MSIX`：允许 MSI-X；
- `PCI_IRQ_MSI`：允许 MSI；
- `PCI_IRQ_INTX`：仅当 `min_vecs == 1` 时允许 INTx；
- `PCI_IRQ_AFFINITY`：自动把向量分散到 CPU，并生成亲和性描述。

`pci_irq_vector()` 的 `nr` 在不同模式下含义不同：

- MSI-X：表项索引；
- MSI：已使能向量的索引；
- INTx：必须为 0。

### 7.2 传统 API

| API | 位置 | 说明 |
| --- | --- | --- |
| `pci_enable_msi()` | [api.c:30](file:///home/louis/code/linux/drivers/pci/msi/api.c#L30-L37) | 申请 1 个 MSI 向量，结果放 `dev->irq` |
| `pci_disable_msi()` | [api.c:51](file:///home/louis/code/linux/drivers/pci/msi/api.c#L51-L60) | 关闭 MSI 并恢复 INTx |
| `pci_enable_msix_range()` | [api.c:107](file:///home/louis/code/linux/drivers/pci/msi/api.c#L107-L112) | 申请指定范围的 MSI-X 向量 |
| `pci_disable_msix()` | [api.c:193](file:///home/louis/code/linux/drivers/pci/msi/api.c#L193-L202) | 关闭 MSI-X |
| `pci_msix_vec_count()` | [api.c:70](file:///home/louis/code/linux/drivers/pci/msi/api.c#L70-L80) | 读取 MSI-X 表大小 |

新驱动应优先使用 `pci_alloc_irq_vectors*()`。

### 7.3 动态 MSI-X 分配

MSI-X 使能后仍可动态申请/释放表项：

| API | 位置 | 说明 |
| --- | --- | --- |
| `pci_msix_alloc_irq_at()` | [api.c:148](file:///home/louis/code/linux/drivers/pci/msi/api.c#L148-L161) | 在指定索引或任意空闲索引分配一个向量 |
| `pci_msix_free_irq()` | [api.c:171](file:///home/louis/code/linux/drivers/pci/msi/api.c#L171-L179) | 释放动态向量 |
| `pci_msix_can_alloc_dyn()` | [api.c:122](file:///home/louis/code/linux/drivers/pci/msi/api.c#L122-L129) | 查询父域是否支持 `MSI_FLAG_PCI_MSIX_ALLOC_DYN` |

该能力由 MSI-X 设备域模板的 `MSI_FLAG_PCI_MSIX_ALLOC_DYN` 声明
（[irqdomain.c:196](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L195-L199)）。

### 7.4 驱动示例

以 NVMe 为例（[nvme/host/pci.c:2928](file:///home/louis/code/linux/drivers/nvme/host/pci.c#L2928)）：

```c
nvec = pci_alloc_irq_vectors_affinity(pdev, 1, nr_queues,
                                      PCI_IRQ_MSIX | PCI_IRQ_AFFINITY,
                                      &affd);
if (nvec < 0)
    return nvec;

for (i = 0; i < nvec; i++) {
    virq = pci_irq_vector(pdev, i);
    ret = request_irq(virq, handler, 0, name, data);
}

/* 清理 */
pci_free_irq_vectors(pdev);
```

NVMe 在
[nvme/host/pci.c:1663](file:///home/louis/code/linux/drivers/nvme/host/pci.c#L1663)
用 `pci_irq_vector()` 取队列中断，也可以用 `pci_request_irq()` 简化注册。

---

## 8. MSI 使能代码走读

### 8.1 总流程

```text
pci_alloc_irq_vectors_affinity()             api.c:252
├─ __pci_enable_msix_range()                 msi.c:801   （先试 MSI-X）
└─ __pci_enable_msi_range()                  msi.c:422
   ├─ pci_msi_supported()                    msi.c:29
   ├─ pci_msi_vec_count()                    msi.c:493
   ├─ pci_setup_msi_context()                msi.c:110
   │  └─ msi_setup_device_data()             kernel/irq/msi.c:310
   ├─ pci_setup_msi_device_domain()          irqdomain.c:239
   │  └─ msi_create_device_irq_domain()      kernel/irq/msi.c:1029
   ├─ msi_capability_init()                  msi.c:402
   │  ├─ pci_msi_set_enable(dev, 0)          msi.c:283
   │  ├─ irq_create_affinity_masks()
   │  └─ __msi_capability_init()             msi.c:349
   │     ├─ msi_setup_msi_desc()             msi.c:294
   │     │  └─ msi_insert_msi_desc()
   │     ├─ pci_msi_mask(all)                msi.h:14
   │     ├─ pci_msi_setup_msi_irqs()         irqdomain.c:11
   │     │  └─ msi_domain_alloc_irqs_all_locked()  kernel/irq/msi.c:1465
   │     │     └─ __msi_domain_alloc_irqs()  kernel/irq/msi.c:1292
   │     │        ├─ __irq_domain_alloc_irqs()
   │     │        │  └─ msi_domain_alloc()   kernel/irq/msi.c:701
   │     │        │     └─ its_irq_domain_alloc()  its.c:3682
   │     │        └─ msi_init_virq()         kernel/irq/msi.c:1235
   │     │           └─ msi_domain_activate()  kernel/irq/msi.c:681
   │     │              ├─ irq_chip_compose_msi_msg()
   │     │              │  └─ its_irq_compose_msi_msg()
   │     │              └─ __pci_write_msi_msg()  msi.c:248
   │     ├─ msi_verify_entries()             msi.c:330
   │     └─ 使能 MSI、关闭 INTx              msi.c:377-379
   └─ 若多 MSI 不被支持，回退到 1 个向量     msi.c:463-480
```

> 注：`its_pci_msi_prepare()` 在设备域创建阶段（8.3 节的
> `msi_create_device_irq_domain()` 末尾）由 `msi_domain_prepare_irqs()` 调用，
> 用于填充 domain 的 `alloc_info`；分配阶段只是复制该模板。

[![MSI / MSI-X 使能流程](images/msi-05-enable-flow.svg)](images/msi-05-enable-flow.svg)

### 8.2 入口检查

`__pci_enable_msi_range()`（[msi.c:422](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L422-L481)）
先做一系列检查：

- `pci_msi_supported()`：全局 `pci_msi_enable`、`dev->no_msi`、父总线
  `PCI_BUS_FLAGS_NO_MSI`；
- 设备必须处于 `PCI_D0`；
- 不能已经使能 MSI-X 或 MSI；
- 设备必须有 MSI Capability，且 `pci_msi_vec_count()` 至少满足 `minvec`；
- 检查父域是否支持 MSI（`pci_msi_domain_supports(dev, 0, ALLOW_LEGACY)`）。

### 8.3 建立每设备上下文与 domain

`pci_setup_msi_context()`（[msi.c:110](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L110-L118)）
做两件事：

1. `msi_setup_device_data()`：为 `dev->msi.data` 分配 per-device xarray、
   mutex、锁等；
2. 如果设备是 `pcim_enable_device()` 管理的，安装 devres 释放动作。

随后 `pci_setup_msi_device_domain()` 创建（或复用）MSI 设备域。注意传入的
`hwsize` 是 **硬件能力上限**，不是本次请求的 `nvec`。

### 8.4 描述符准备

[msi_setup_msi_desc()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L294-L328)：

```c
pci_read_config_word(dev, dev->msi_cap + PCI_MSI_FLAGS, &control);
if (dev->dev_flags & PCI_DEV_FLAGS_HAS_MSI_MASKING)
    control |= PCI_MSI_FLAGS_MASKBIT;
if (pci_msi_domain_supports(dev, MSI_FLAG_NO_MASK, DENY_LEGACY))
    control &= ~PCI_MSI_FLAGS_MASKBIT;

desc.nvec_used            = nvec;
desc.pci.msi_attrib.is_64 = !!(control & PCI_MSI_FLAGS_64BIT);
desc.pci.msi_attrib.can_mask = !!(control & PCI_MSI_FLAGS_MASKBIT);
desc.pci.msi_attrib.multi_cap = FIELD_GET(PCI_MSI_FLAGS_QMASK, control);
desc.pci.msi_attrib.multiple  = ilog2(__roundup_pow_of_two(nvec));
...
desc.pci.mask_pos = dev->msi_cap +
        (control & PCI_MSI_FLAGS_64BIT ? PCI_MSI_MASK_64 : PCI_MSI_MASK_32);
```

要点：

- `PCI_DEV_FLAGS_HAS_MSI_MASKING` 用于修正“设备实际有 Mask 能力但没报”的
  硬件；
- `MSI_FLAG_NO_MASK` 用于父域明确禁止使用 Mask 的情况（例如某些虚拟化
  平台），此时即使 Capability 有 Mask 位也不使用；
- `multiple` 是向上取整到 2 的幂后的 log2；
- 描述符通过 `msi_insert_msi_desc()` 插入 `dev->msi.data` 的 xarray，
  索引为 `msi_index`（MSI 为 0）。

### 8.5 分配 Linux IRQ（含 ITS 翻译）

`__msi_capability_init()`（[msi.c:349](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L349-L388)）
先屏蔽所有 MSI 向量，然后调用 `pci_msi_setup_msi_irqs()`：

```c
entry = msi_first_desc(&dev->dev, MSI_DESC_ALL);
pci_msi_mask(entry, msi_multi_mask(entry));
...
ret = pci_msi_setup_msi_irqs(dev, nvec, PCI_CAP_ID_MSI);
```

`pci_msi_setup_msi_irqs()`（[irqdomain.c:11](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L11-L20)）
判断设备是否有层次化 MSI domain：

```c
domain = dev_get_msi_domain(&dev->dev);
if (domain && irq_domain_is_hierarchy(domain))
    return msi_domain_alloc_irqs_all_locked(&dev->dev, MSI_DEFAULT_DOMAIN, nvec);

return pci_msi_legacy_setup_msi_irqs(dev, nvec, type);
```

当前配置没有 `CONFIG_PCI_MSI_ARCH_FALLBACKS`，所以实际不会走 legacy 路径。

`msi_domain_alloc_irqs_all_locked()`（[kernel/irq/msi.c:1465](file:///home/louis/code/linux/kernel/irq/msi.c#L1465-L1475)）
把 `ctrl.first/last` 设为整个硬件索引空间，然后调用
`__msi_domain_alloc_irqs()`（[kernel/irq/msi.c:1292](file:///home/louis/code/linux/kernel/irq/msi.c#L1292-L1357)）：

```c
ret = populate_alloc_info(domain, dev, ctrl->nirqs, &arg);
...
if (info->flags & MSI_FLAG_ACTIVATE_EARLY)
    vflags |= VIRQ_ACTIVATE;

xa_for_each_range(xa, idx, desc, ctrl->first, ctrl->last) {
    if (!msi_desc_match(desc, MSI_DESC_NOTASSOCIATED))
        continue;

    if (ops->prepare_desc)
        ops->prepare_desc(domain, &arg, desc);
    ops->set_desc(&arg, desc);

    virq = __irq_domain_alloc_irqs(domain, -1, desc->nvec_used,
                                   dev_to_node(dev), &arg, false,
                                   desc->affinity);
    ...
    for (i = 0; i < desc->nvec_used; i++) {
        irq_set_msi_desc_off(virq, i, desc);
        msi_init_virq(domain, virq + i, vflags);
    }
}
```

在 ITS 场景下：

1. 设备域创建时，`msi_create_device_irq_domain()` 末尾的
   `msi_domain_prepare_irqs()` 调用 `its_pci_msi_prepare()`，把 RID 写入
   `info->scratchpad[0].ul`，并调用 ITS 父域的 `its_msi_prepare()`；
2. `its_msi_prepare()`（[its.c:3570](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L3570-L3627)）
   创建/复用 `its_device`，分配 ITT；
3. 分配阶段 `populate_alloc_info()` 直接复制 domain 创建时保存的
   `alloc_data`（[kernel/irq/msi.c:1274-1290](file:///home/louis/code/linux/kernel/irq/msi.c#L1274-L1290)），
   不会再次调用 prepare；
4. `__irq_domain_alloc_irqs()` 进入设备域的 `msi_domain_alloc()`
   （[kernel/irq/msi.c:701](file:///home/louis/code/linux/kernel/irq/msi.c#L701-L731)），
   它先 `irq_domain_alloc_irqs_parent()`，再 `msi_init()`；
5. 父域 `its_irq_domain_alloc()`（[its.c:3682](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L3682-L3718)）
   - `its_alloc_device_irq()` 在 LPI bitmap 中分配连续 LPI；
   - `iommu_dma_prepare_msi()` 为 IOMMU 场景准备 MSI IOVA；
   - `its_irq_gic_domain_alloc()` 向 GIC LPI domain 申请 virq；
   - `irq_domain_set_hwirq_and_chip()` 把 ITS chip 和 LPI hwirq 挂到父
     irq_data 上。

所以设备域中 `hwirq` 是 MSI 索引（MSI 从 0 开始，MSI-X 为表项号），ITS
父域中 `hwirq` 是 LPI 号，两者通过
`irq_data::parent_data` 串联。

### 8.6 提前激活与消息写入

`MSI_FLAG_ACTIVATE_EARLY` 让 `msi_init_virq()` 在设备真正 Enable MSI 之前
就激活中断：

```text
msi_init_virq()                       kernel/irq/msi.c:1235
└─ irq_domain_activate_irq()
   └─ msi_domain_activate()           kernel/irq/msi.c:681
      ├─ irq_chip_compose_msi_msg()   kernel/irq/chip.c:1524
      │  └─ its_irq_compose_msi_msg()
      └─ irq_chip_write_msi_msg()     kernel/irq/msi.c:634
         └─ pci_msi_domain_write_msg()
            └─ __pci_write_msi_msg()
               └─ pci_write_msg_msi()
```

原因写在 `__msi_domain_alloc_irqs()` 的注释里：必须在 PCI 层使能 MSI 之前把
消息写进设备，否则设备可能锁存一个随机消息。

### 8.7 使能设备

`__msi_capability_init()` 最后：

```c
msi_verify_entries(dev);       /* 检查消息地址是否超出设备位宽 */
dev->msi_enabled = 1;
pci_intx_for_msi(dev, 0);      /* 关闭 INTx */
pci_msi_set_enable(dev, 1);    /* 置 MSI Enable */
pcibios_free_irq(dev);
dev->irq = entry->irq;         /* 传统字段指向第一个 virq */
```

`msi_verify_entries()`（[msi.c:330](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L330-L347)）
会检查 `entry->msg` 的地址是否落在 `dev->msi_addr_mask` 内，防止 32 位设备
拿到高于 4 GB 的 MSI 地址。

### 8.8 多 MSI 回退

如果父域不支持 `MSI_FLAG_MULTI_PCI_MSI`，`msi_capability_init()` 直接返回 1
（[msi.c:405-407](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L405-L407)），
`__pci_enable_msi_range()` 的循环会把 `nvec` 降到 1 后重试。这就是为什么
某些平台上驱动请求多个 MSI 向量最终只拿到 1 个。

---

## 9. MSI-X 使能代码走读

### 9.1 总流程

```text
__pci_enable_msix_range()                    msi.c:801
├─ 检查 msi_enabled/msix_enabled
├─ pci_msi_domain_supports(MSI_FLAG_PCI_MSIX)
├─ pci_msi_supported() / PCI_D0
├─ pci_msix_vec_count()                      api.c:70
├─ pci_msix_validate_entries()               msi.c:778
├─ pci_setup_msi_context()                   msi.c:110
├─ pci_setup_msix_device_domain()            irqdomain.c:272
└─ msix_capability_init()                    msi.c:722
   ├─ 置 MASKALL | ENABLE                    msi.c:733
   ├─ msix_map_region()                      msi.c:572
   │  └─ ioremap(BAR + table_offset, tsize * 16)
   ├─ msix_setup_interrupts()                msi.c:701
   │  ├─ irq_create_affinity_masks()
   │  └─ __msix_setup_interrupts()           msi.c:678
   │     ├─ msix_setup_msi_descs()           msi.c:632
   │     │  └─ msix_prepare_msi_desc()       msi.c:611
   │     ├─ pci_msi_setup_msi_irqs()         irqdomain.c:11
   │     └─ msi_verify_entries()             msi.c:330
   ├─ pci_intx_for_msi(dev, 0)
   ├─ msix_mask_all()                        msi.c:667
   └─ 清 MASKALL                             msi.c:766
```

### 9.2 检查表大小与表项

`__pci_enable_msix_range()`（[msi.c:801](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L801-L867)）
先读取硬件表大小：

```c
hwsize = pci_msix_vec_count(dev);
...
if (hwsize < nvec) {
    if (flags & PCI_IRQ_VIRTUAL)
        hwsize = nvec;
    else
        nvec = hwsize;
}
if (nvec < minvec)
    return -ENOSPC;
```

`pci_msix_vec_count()`（[api.c:70](file:///home/louis/code/linux/drivers/pci/msi/api.c#L70-L80)）
返回 `(Message Control & 0x7ff) + 1`，即表项数。

如果驱动传入了 `entries[]` 数组，`pci_msix_validate_entries()` 会检查：

- 是否有重复表项号；
- 父域要求连续（`MSI_FLAG_MSIX_CONTIGUOUS`）时，表项号是否从 0 连续。

### 9.3 建立 MSI-X 设备域

`pci_setup_msix_device_domain()` 与 MSI 类似，只是模板换成
`pci_msix_template`，`hwsize` 是 MSI-X 表大小。它同样通过
`msi_create_device_irq_domain()` 创建层次 domain，并调用
`pci_msix_prepare_desc()` 作为 `prepare_desc` 回调。

### 9.4 映射 MSI-X 表

[msix_map_region()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L572-L591)：

```c
pci_read_config_dword(dev, dev->msix_cap + PCI_MSIX_TABLE, &table_offset);
bir = (u8)(table_offset & PCI_MSIX_TABLE_BIR);
flags = pci_resource_flags(dev, bir);
if (!flags || (flags & IORESOURCE_UNSET))
    return NULL;

table_offset &= PCI_MSIX_TABLE_OFFSET;
phys_addr = pci_resource_start(dev, bir) + table_offset;
return ioremap(phys_addr, nr_entries * PCI_MSIX_ENTRY_SIZE);
```

要点：

- MSI-X 表在某个 BAR 内，BAR 未分配/未映射时直接失败；
- 偏移按 8 字节对齐（`PCI_MSIX_TABLE_OFFSET = 0xfffffff8`）；
- 只映射表，不映射 PBA；Linux 常规路径不读 PBA；
- 返回的 `dev->msix_base` 用于后续所有表项访问。

### 9.5 准备描述符

`msix_setup_msi_descs()`（[msi.c:632](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L632-L653)）
为每个表项分配一个描述符：

```c
for (i = 0, curmsk = masks; i < nvec; i++, curmsk++) {
    desc.msi_index = entries ? entries[i].entry : i;
    desc.affinity  = masks ? curmsk : NULL;
    desc.pci.msi_attrib.is_virtual = desc.msi_index >= vec_count;
    msix_prepare_msi_desc(dev, &desc);
    ret = msi_insert_msi_desc(&dev->dev, &desc);
}
```

`msix_prepare_msi_desc()`（[msi.c:611](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L611-L630)）
设置：

- `is_msix = 1`、`is_64 = 1`、`mask_base = dev->msix_base`；
- 如果父域不禁止 Mask，则 `can_mask = 1`；
- 读取该表项的 Vector Control，缓存到 `desc->pci.msix_ctrl`；
- 对 SUN NIU 这类“必须先写再读”的设备做 workaround。

每个描述符后续会独立分配一个 virq，因此 `desc->irq` 与 `irq_data->irq`
相等。

### 9.6 分配 IRQ 与全掩码

`__msix_setup_interrupts()` 先准备描述符，再走与 MSI 相同的
`pci_msi_setup_msi_irqs()` → `msi_domain_alloc_irqs_all_locked()` 路径。
区别是 xarray 中有 N 个描述符，每个 `nvec_used = 1`，因此会分配 N 个 virq。

分配完成后：

```c
pci_intx_for_msi(dev, 0);

if (!pci_msi_domain_supports(dev, MSI_FLAG_NO_MASK, DENY_LEGACY))
    msix_mask_all(dev->msix_base, tsize);

pci_msix_clear_and_set_ctrl(dev, PCI_MSIX_FLAGS_MASKALL, 0);
```

`msix_mask_all()` 在硬件表里把所有表项 mask 掉，防止 crash kernel 残留的
旧表项触发中断；接着清 `MASKALL`，允许后续 `request_irq()` 逐个解掩码。

### 9.7 运行时解掩码

驱动 `request_irq()` 后，IRQ core 调用 chip 的 `irq_startup`：

- MSI-X：`pci_irq_startup_msix()`（[irqdomain.c:152](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L152-L158)）
  → `pci_msix_unmask()`；
- `pci_msix_unmask()` 清 `PCI_MSIX_ENTRY_CTRL_MASKBIT`，写回
  `desc->pci.msix_ctrl`（[msi.h:51](file:///home/louis/code/linux/drivers/pci/msi/msi.h#L51-L55)）。

`free_irq()` 或 `disable_irq()` 时对应 `pci_irq_shutdown_msix()` /
`pci_irq_mask_msix()`，重新置 mask 位。

---

## 10. 消息合成与写硬件

### 10.1 消息合成路径

`msi_domain_activate()`（[kernel/irq/msi.c:681](file:///home/louis/code/linux/kernel/irq/msi.c#L681-L690)）：

```c
struct msi_msg msg[2] = { [1] = { }, };

BUG_ON(irq_chip_compose_msi_msg(irq_data, msg));
msi_check_level(irq_data->domain, msg);
irq_chip_write_msi_msg(irq_data, msg);
```

`irq_chip_compose_msi_msg()`（[kernel/irq/chip.c:1524](file:///home/louis/code/linux/kernel/irq/chip.c#L1524-L1538)）
沿 `parent_data` 向上找第一个提供 `irq_compose_msi_msg` 的 chip：

```c
for (pos = NULL; !pos && data; data = irqd_get_parent_data(data)) {
    if (data->chip && data->chip->irq_compose_msi_msg)
        pos = data;
}
```

在 ITS 场景中，找到的是父域的 `its_irq_chip`：

```c
static void its_irq_compose_msi_msg(struct irq_data *d, struct msi_msg *msg)
{
    struct its_device *its_dev = irq_data_get_irq_chip_data(d);

    msg->data = its_get_event_id(d);
    msi_msg_set_addr(irq_data_get_msi_desc(d), msg,
                     its_dev->its->get_msi_base(its_dev));
}
```

- `msg->data`：EventID = `d->hwirq - lpi_base`；
- `address`：ITS 物理基址 + `GITS_TRANSLATER`；
- `msi_msg_set_addr()`：如果 IOMMU 要求替换地址，使用
  `desc->iommu_msi_iova`（[msi.h:316](file:///home/louis/code/linux/include/linux/msi.h#L316-L336)）。

### 10.2 写入 PCI 硬件

`irq_chip_write_msi_msg()` 调用**设备域** chip 的 `irq_write_msi_msg`：

```c
static inline void irq_chip_write_msi_msg(struct irq_data *data,
                                          struct msi_msg *msg)
{
    data->chip->irq_write_msi_msg(data, msg);
}
```

MSI/MSI-X 设备域的这个回调都是
`pci_msi_domain_write_msg()`（[irqdomain.c:40](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L40-L50)）：

```c
static void pci_msi_domain_write_msg(struct irq_data *irq_data,
                                     struct msi_msg *msg)
{
    struct msi_desc *desc = irq_data_get_msi_desc(irq_data);

    /* MSI 只有第一个向量写配置空间；MSI-X 每个表项都写 */
    if (desc->irq == irq_data->irq)
        __pci_write_msi_msg(desc, msg);
}
```

`__pci_write_msi_msg()`（[msi.c:248](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L248-L264)）：

```c
if (dev->current_state != PCI_D0 || pci_dev_is_disconnected(dev)) {
    /* 设备不在 D0，先只缓存，恢复时再写 */
} else if (entry->pci.msi_attrib.is_msix) {
    pci_write_msg_msix(entry, msg);
} else {
    pci_write_msg_msi(dev, entry, msg);
}

entry->msg = *msg;                 /* 缓存，供恢复使用 */
if (entry->write_msi_msg)
    entry->write_msi_msg(entry, entry->write_msi_msg_data);
```

#### MSI 写法

[pci_write_msg_msi()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L197-L216)：

1. 读 Message Control，写入 `QSIZE`（向量数 log2）；
2. 写 Address Low；
3. 64 位设备写 Address High 和 Data（`PCI_MSI_DATA_64`），否则只写
   `PCI_MSI_DATA_32`；
4. 读回 Message Control 作为 flush。

#### MSI-X 写法

[pci_write_msg_msix()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L218-L246)
严格按“先 mask、改地址/数据、再恢复 mask”的顺序，并在最后 `readl()` flush。
具体规则见 3.3 节。

### 10.3 MSI-X 的 mask 缓存

MSI-X 的 Vector Control 不是每次 mask 都从硬件读回，而是缓存在
`desc->pci.msix_ctrl`：

```c
static inline void pci_msix_mask(struct msi_desc *desc)
{
    desc->pci.msix_ctrl |= PCI_MSIX_ENTRY_CTRL_MASKBIT;
    pci_msix_write_vector_ctrl(desc, desc->pci.msix_ctrl);
    readl(desc->pci.mask_base);       /* flush */
}

static inline void pci_msix_unmask(struct msi_desc *desc)
{
    desc->pci.msix_ctrl &= ~PCI_MSIX_ENTRY_CTRL_MASKBIT;
    pci_msix_write_vector_ctrl(desc, desc->pci.msix_ctrl);
}
```

见 [msi.h:35-55](file:///home/louis/code/linux/drivers/pci/msi/msi.h#L35-L55)。
缓存保证 TPH Steering Tag 等其他位不会被误改。

### 10.4 恢复

`pci_restore_msi_state()`（[api.c:394](file:///home/louis/code/linux/drivers/pci/msi/api.c#L394-L399)）
同时恢复 MSI 和 MSI-X：

- MSI：`__pci_restore_msi_state()`（[msi.c:517](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L517-L537)）
  重新写消息、Mask 和 Enable；
- MSI-X：`__pci_restore_msix_state()`（[msi.c:869](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L869-L893)）
  先置 Enable|MASKALL，遍历所有描述符重写消息和 Vector Control，最后清
  MASKALL。

---

## 11. 中断触发与处理路径

### 11.1 硬件路径（ARM64 + ITS）

```text
设备驱动写 doorbell
  │
  ▼
设备发起 MSI 写：address = ITS GITS_TRANSLATER, data = EventID
  │  PCIe MemWr TLP，携带 Requester ID
  ▼
PCIe Root Complex / ITS
  ├─ 从 TLP 取 RID -> DeviceID
  └─ 查 (DeviceID, EventID) -> LPI
  │
  ▼
GIC Redistributor：LPI pending
  │
  ▼
CPU 取中断，异常入口
  └─ gic_handle_irq()                 irq-gic-v3.c:915
     └─ __gic_handle_irq()            irq-gic-v3.c:818
        ├─ gic_complete_ack(irqnr)
        └─ generic_handle_domain_irq(gic_data.domain, irqnr)
           └─ handle_irq_desc()
              └─ handle_fasteoi_irq()  （LPI 的 flow handler）
                 └─ handle_irq_event()
                    └─ 驱动 handler
```

LPI 在 GIC domain 中的 flow handler 是 `handle_fasteoi_irq`
（[irq-gic-v3.c:1573-1577](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3.c#L1573-L1577)）：

```c
case LPI_RANGE:
    if (!gic_dist_supports_lpis())
        return -EPERM;
    irq_domain_set_info(d, irq, hw, chip, d->host_data,
                        handle_fasteoi_irq, NULL, NULL);
    break;
```

ITS 的 `irq_eoi` 委托给父 GIC：

```c
static struct irq_chip its_irq_chip = {
    .name             = "ITS",
    .irq_mask         = its_mask_irq,
    .irq_unmask       = its_unmask_irq,
    .irq_eoi          = irq_chip_eoi_parent,
    .irq_set_affinity = its_set_affinity,
    .irq_compose_msi_msg = its_irq_compose_msi_msg,
    ...
};
```

（[its.c:2068](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L2068-L2078)）

[![MSI 中断的触发与处理路径](images/msi-06-runtime-path.svg)](images/msi-06-runtime-path.svg)

### 11.2 软件层次

```text
LPI irq_desc（hwirq = LPI 号，chip = GIC/ITS）
  └─ parent_data
       └─ 设备域 irq_desc（hwirq = MSI-X 表项号，chip = PCI-MSIX）
            └─ irqaction（驱动 handler）
```

`/proc/interrupts` 显示的是设备域名称和索引（`ITS-PCI-MSIX-... 0-edge`），
LPI 号只在内部使用。这也解释了为什么 MSI-X 表项号和 `/proc/interrupts`
中的硬件号一致，但不是 GIC 的 INTID。

### 11.3 与传统 INTx 处理的差异

- MSI 是边沿消息，不需要在 handler 里清除电平；
- 不会出现共享中断链表（除非驱动自己用 `IRQF_SHARED`，但 MSI 本身不要求）；
- 没有 `IRQ_NONE` 的“误报”问题（消息是设备主动发的，除非设备 bug）；
- 但仍可能有 spurious：例如设备在消息写入前被使能、mask 位失效、MSI-X
  表项被错误修改；
- `handle_fasteoi_irq` 在 LPI 上不做 mask/ack，依赖 GIC 的 EOI 和 LPI 配置。

---

## 12. 掩码、多向量与亲和性

### 12.1 MSI 的每向量掩码

MSI 的 Mask 寄存器是一个 32 位位图（如果设备支持）。Linux 的操作：

```c
void pci_msi_mask_irq(struct irq_data *data)
{
    struct msi_desc *desc = irq_data_get_msi_desc(data);

    __pci_msi_mask_desc(desc, BIT(data->irq - desc->irq));
}
```

（[msi.c:144](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L144-L150)）

在层次化设备域中，实际挂到 chip 上的是 `pci_irq_mask_msi()`
（[irqdomain.c:100](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L100-L105)），
逻辑相同；`pci_msi_mask_irq()` 主要给旧式全局 MSI domain 使用。

`data->irq - desc->irq` 得到向量索引，`BIT(...)` 得到掩码位。
`pci_msi_update_mask()`（[msi.c:124](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L124-L138)）
在 `dev->msi_lock` 保护下读改写 `desc->pci.msi_mask`，再写入
`desc->pci.mask_pos`。

`msi_multi_mask()`（[msi.h:79](file:///home/louis/code/linux/drivers/pci/msi/msi.h#L79-L85)）
返回硬件支持的全部向量掩码，用于初始化时“全部屏蔽”和关闭时“全部恢复”：

```c
if (desc->pci.msi_attrib.multi_cap >= 5)
    return 0xffffffff;
return (1 << (1 << desc->pci.msi_attrib.multi_cap)) - 1;
```

### 12.2 MSI-X 的每表项掩码

MSI-X 每个表项一个 mask 位，没有共享掩码寄存器。Linux 直接缓存整个
Vector Control（`msix_ctrl`），mask/unmask 只改 bit 0。好处是：

- 不需要读改写全局寄存器；
- 每个向量独立；
- 可以保留 TPH Steering Tag 等其他位。

### 12.3 mask 在父域还是 PCI 层

这是当前内核比较微妙的一点。ITS 父域的 `required_flags` 包含
`MSI_FLAG_PCI_MSI_MASK_PARENT`，`msi_lib_init_dev_msi_info()` 会把设备域
chip 的 `irq_mask/irq_unmask` 替换成 `irq_chip_mask_parent/unmask_parent`
（[irq-msi-lib.c:119-130](file:///home/louis/code/linux/drivers/irqchip/irq-msi-lib.c#L119-L130)）：

```c
if (info->flags & MSI_FLAG_PCI_MSI_MASK_PARENT) {
    chip->irq_mask   = irq_chip_mask_parent;
    chip->irq_unmask = irq_chip_unmask_parent;
}
```

效果：

- 运行时 `disable_irq()/enable_irq()` 主要操作 ITS 的 LPI 配置，不写 PCI
  配置空间，速度快；
- `irq_startup` 仍会调用 `pci_msi_unmask()` / `pci_msix_unmask()`，确保
  PCI 层也解除 mask；
- `irq_shutdown` 会同时 mask PCI 层和父域，防止驱动释放中断后设备继续发
  消息。

这是一种“父域负责快速 mask，PCI 层负责生命周期安全”的分工。

### 12.4 多向量 MSI 的分配

- 请求 N 个向量，实际拿到 `roundup_pow_of_two(N)`，且不超过硬件
  `multi_cap`；
- 所有向量共用一个消息地址，消息数据基值由第一个向量决定；
- ITS 会为 N 个向量分配连续 LPI，并映射到连续 EventID，使设备的
  `data = base + i` 能正确落到对应 LPI；
- 如果父域不支持 `MSI_FLAG_MULTI_PCI_MSI`，内核回退到 1 个向量。

### 12.5 亲和性

`pci_alloc_irq_vectors_affinity()` 的 `PCI_IRQ_AFFINITY` 会调用
`irq_create_affinity_masks()` 生成每个向量的 CPU 掩码，并把描述符
`affinity[]` 传给 `__irq_domain_alloc_irqs()`。

运行时修改亲和性：

```text
irq_set_affinity()
└─ chip->irq_set_affinity = msi_domain_set_affinity()   kernel/irq/msi.c:664
   ├─ parent->chip->irq_set_affinity(parent, mask, force)
   └─ 如果返回值不是 IRQ_SET_MASK_OK_DONE：
      ├─ irq_chip_compose_msi_msg()   重新合成消息
      └─ irq_chip_write_msi_msg()     写入设备
```

ITS 的 `its_set_affinity()`（[its.c:1767](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L1767-L1805)）
通过发送 `MOVI` 命令把 EventID 迁移到目标 CPU 的 collection，并返回
`IRQ_SET_MASK_OK_DONE`，因此不需要重写 MSI 消息：

```c
target_col = &its_dev->its->collections[cpu];
its_send_movi(its_dev, target_col, id);
its_dev->event_map.col_map[id] = cpu;
irq_data_update_effective_affinity(d, cpumask_of(cpu));
return IRQ_SET_MASK_OK_DONE;
```

这也是 ITS 能对 MSI 向量做独立 CPU 定向的关键。

`pci_irq_get_affinity()`（[api.c:340](file:///home/louis/code/linux/drivers/pci/msi/api.c#L340-L364)）
有一个 MSI 特殊处理：

```c
/* MSI has a mask array in the descriptor.
 * MSI-X has a single mask. */
idx = dev->msi_enabled ? nr : 0;
return &desc->affinity[idx].mask;
```

因为 MSI 一个描述符对应 N 个向量，亲和性数组按向量索引存放；MSI-X 每个
描述符只有一个向量，索引固定为 0。

---

## 13. 生命周期、PM 与恢复

### 13.1 申请与释放

| 操作 | MSI | MSI-X |
| --- | --- | --- |
| 申请向量 | `pci_enable_msi()` / `pci_alloc_irq_vectors()` | `pci_enable_msix_range()` / `pci_alloc_irq_vectors()` |
| 驱动注册 handler | `request_irq()` / `pci_request_irq()` | 同左 |
| 释放 handler | `free_irq()` | 同左 |
| 关闭 | `pci_disable_msi()` | `pci_disable_msix()` |
| 统一释放 | `pci_free_irq_vectors()` | 同左 |

`pci_disable_msi()`（[api.c:51](file:///home/louis/code/linux/drivers/pci/msi/api.c#L51-L60)）：

```c
guard(msi_descs_lock)(&dev->dev);
pci_msi_shutdown(dev);
pci_free_msi_irqs(dev);
```

`pci_disable_msix()` 类似，只是调用 `pci_msix_shutdown()`。

### 13.2 shutdown 做了什么

[pci_msi_shutdown()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L539-L558)：

1. 清 MSI Enable；
2. 重新打开 INTx；
3. `dev->msi_enabled = 0`；
4. 把所有 MSI 向量恢复为未 mask 初始状态；
5. `dev->irq` 恢复为 `default_irq`；
6. `pcibios_alloc_irq()` 重新分配传统 IRQ。

[pci_msix_shutdown()](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L895-L915)：

1. 遍历所有表项，置 mask；
2. 清 MSI-X Enable；
3. 打开 INTx；
4. `dev->msix_enabled = 0`；
5. 恢复传统 IRQ。

`pci_free_msi_irqs()`（[msi.c:919](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L919-L927)）
负责 teardown 中断并 `iounmap(dev->msix_base)`。

### 13.3 电源管理与恢复

设备进入 D3 后，MSI 配置可能丢失。`__pci_write_msi_msg()` 在
`dev->current_state != PCI_D0` 时只缓存消息，不写硬件
（[msi.c:252](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L252-L258)）。

恢复时：

- 驱动或 PCI core 调用 `pci_restore_msi_state()`；
- MSI：重写 Address/Data、Mask、Enable；
- MSI-X：置 Enable|MASKALL，重写每个表项的消息和 Vector Control，最后清
  MASKALL。

### 13.4 devres 自动管理

使用 `pcim_enable_device()` 的设备，在第一次分配向量时，
`pci_setup_msi_context()` 会安装 `pcim_msi_release()` devres 动作
（[msi.c:69-104](file:///home/louis/code/linux/drivers/pci/msi/msi.c#L69-L104)），
设备释放时自动 `pci_free_irq_vectors()`。因此使用 `pcim_enable_device()` 的
驱动不要手动再调 `pci_free_irq_vectors()`，否则可能 double free。

---

## 14. 虚拟化与 IOMMU

### 14.1 KVM 与 MSI

对虚拟机来说，MSI 仍然是一次内存写：

- Guest 设备写 MSI 地址/数据；
- KVM 根据 MSI 路由表把这次写翻译成 guest 中断；
- ARM64 上由 vGIC/ITS 模拟或 GICv4 VLPI 直接注入。

GICv4 的 VLPI 允许把虚拟 LPI 直接映射到 vPE，避免 VM exit。ITS 驱动中的
`its_irq_set_vcpu_affinity()`（[its.c:2037](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c#L2037-L2066)）
和 `its_vlpi_map()` 就是为这个场景服务的。

### 14.2 IOMMU 与中断重映射

MSI 是 DMA 写，因此天然受 IOMMU 约束：

- x86 使用 Interrupt Remapping，把 MSI 地址/数据翻译成 IRTE；
- ARM64 使用 IORT/SMMU 的 RID 映射，ITS 根据 Requester ID 取 DeviceID；
- Linux 的 `pci_msi_domain_get_msi_rid()` 会处理 PCI 到 PCIe 的 DMA alias
  （[irqdomain.c:343-376](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L343-L376)）；
- `CONFIG_IRQ_MSI_IOMMU=y` 时，`msi_msg_set_addr()` 可以用 IOMMU 提供的
  IOVA 覆盖物理地址（[msi.h:316](file:///home/louis/code/linux/include/linux/msi.h#L316-L336)）。

### 14.3 VFIO

VFIO 把设备交给用户态时，MSI/MSI-X 的配置和注入由 VFIO 管理：

- VFIO 通过 MSI/MSI-X 中断使能和 eventfd/irqfd 把中断投递给用户态或 guest；
- 设备直通时，MSI 消息仍然写到物理 ITS/APIC，但受 IOMMU 和中断重映射
  保护；
- 虚拟 MSI-X 表项（`is_virtual`）用于软件模拟设备。

---

## 15. 调试与常见问题

### 15.1 查看设备能力

```bash
lspci -vv -s 0000:01:00.0
```

关注：

```text
Capabilities: [50] MSI: Enable+ Count=1/8 Maskable+ 64bit+
Capabilities: [70] MSI-X: Enable+ Count=8 Masked-
        Vector table: BAR=0 offset=00002000
        PBA: BAR=0 offset=00003000
```

- `Enable+`：当前已使能；
- `Count=1/8`：配置 1 个，硬件最多 8 个；
- `Maskable+`：支持每向量掩码；
- MSI-X 的 Table/PBA 位置。

### 15.2 查看 Linux 中断

```bash
cat /proc/interrupts
```

典型输出：

```text
           CPU0       CPU1       CPU2       CPU3
 45:          0          0          0          0   ITS-PCI-MSIX-0000:01:00.0   0-edge
 46:       1234          0          0          0   ITS-PCI-MSIX-0000:01:00.0   1-edge
```

- 名称由父域 prefix + chip 名 + 设备名组成；
- `0-edge` 是设备域 hwirq（MSI-X 表项号）；
- 计数为 0 可能是向量未使用、被 mask、或设备未发消息。

### 15.3 sysfs

`MSI_FLAG_DEV_SYSFS` 会为每个中断创建
`/sys/bus/pci/devices/.../msi_irqs/<n>`（[kernel/irq/msi.c:492-499](file:///home/louis/code/linux/kernel/irq/msi.c#L492-L499)）。
可以查看每个向量的模式（MSI/MSI-X）和亲和性。

### 15.4 内核参数与开关

- `pci=nomsi`：全局关闭 MSI/MSI-X
  （[pci.c:6752-6753](file:///home/louis/code/linux/drivers/pci/pci.c#L6752-L6753)）；
- 设备 `dev->no_msi`：驱动/quirks 可设置；
- 总线 `PCI_BUS_FLAGS_NO_MSI`：桥不转发 MSI 时设置；
- `CONFIG_GENERIC_IRQ_DEBUGFS=n`：当前没有 `/sys/kernel/debug/irq` 逐
  IRQ 视图。

### 15.5 常见错误

| 现象 | 可能原因 | 排查方向 |
| --- | --- | --- |
| `pci_alloc_irq_vectors()` 返回 `-ENOSPC` | 请求向量数超过硬件/ITS 可用 LPI | 降低 `min_vecs`，看 `lspci` 的 Count |
| 返回 `-ENOTSUPP` | 没有层次化 MSI domain / 父域不支持 | 检查 IORT/DT `msi-parent`、`pci_msi_domain_supports()` |
| 返回 `-EINVAL` | 设备不在 D0、已使能另一种模式、entries 非法 | 检查驱动状态和 `pci_enable_msix_range()` 参数 |
| MSI-X 表映射失败 | BAR 未分配或 `IORESOURCE_UNSET` | `lspci -vv` 看 BAR，检查资源分配 |
| 中断不来 | mask 位未清、消息地址错误、ITS 映射未建立 | 看 `/proc/interrupts` 计数、`lspci` Enable、ftrace |
| 中断风暴 | 设备在消息写入前被使能、mask 位失效 | 检查 `MSI_FLAG_ACTIVATE_EARLY`、quirk |
| 32 位设备收不到 | MSI 地址超过 4 GB | 检查 `msi_addr_mask`、`msi_verify_entries()` 日志 |
| MSI-X 表项被破坏 | 驱动直接写 BAR 表 | 禁止驱动直接改表，使用 MSI API |

### 15.6 跟踪

没有专门的 MSI tracepoint，但可以组合：

- `irq_handler_entry/exit`：确认 handler 是否被调用；
- `irq_softirq_*`：确认下半部；
- `ftrace` function graph：跟踪 `pci_msi_setup_msi_irqs`、
  `msi_domain_alloc_irqs_all_locked`、`its_irq_domain_alloc`；
- `perf probe`：在 `__pci_write_msi_msg`、`msi_domain_activate` 上加
  探针，观察消息地址/数据。

---

## 16. 当前配置差异

| 配置 | 值 | 影响 |
| --- | --- | --- |
| `CONFIG_PCI_MSI` | y | 编译 PCI/MSI 核心 |
| `CONFIG_GENERIC_MSI_IRQ` | y | 编译通用 MSI 核心 |
| `CONFIG_IRQ_DOMAIN_HIERARCHY` | y | 支持 ITS/LPI 层次 domain |
| `CONFIG_ARM_GIC_V3_ITS` | y | ITS 驱动与 PCI MSI parent |
| `CONFIG_IRQ_MSI_IOMMU` | y | IOMMU 可覆盖 MSI 地址 |
| `CONFIG_PCI_MSI_ARCH_FALLBACKS` | 未启用 | 没有 `arch_setup_msi_irq()` 旧路径，必须走 irqdomain |
| `CONFIG_GENERIC_IRQ_RESERVATION_MODE` | 未启用 | 没有向量预留/延迟激活模式，`MSI_REACTIVATE=0` |
| `CONFIG_GENERIC_IRQ_DEBUGFS` | 未启用 | 无 `/sys/kernel/debug/irq` |
| `CONFIG_SYSFS` | y | 有 `/sys/.../msi_irqs/` |

`CONFIG_PCI_MSI_ARCH_FALLBACKS` 未启用意味着
`pci_msi_domain_supports()` 在没有层次 domain 时直接返回 false
（[irqdomain.c:302-306](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L302-L306)），
不会再有架构私有的 MSI 分配路径。

`CONFIG_GENERIC_IRQ_RESERVATION_MODE` 未启用意味着
`MSI_REACTIVATE` 为空（[irqdomain.c:114-118](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c#L114-L118)），
每次 `irq_startup()` 都会重新 unmask，而不是使用预留的 dummy vector。

---

## 17. 关键文件清单

| 文件 | 作用 |
| --- | --- |
| [include/linux/msi.h](file:///home/louis/code/linux/include/linux/msi.h) | MSI 核心数据结构、`msi_domain_*` 接口、消息地址 helper |
| [include/linux/msi_api.h](file:///home/louis/code/linux/include/linux/msi_api.h) | 驱动可见的 `msi_map`、`msi_get_virq()` |
| [kernel/irq/msi.c](file:///home/louis/code/linux/kernel/irq/msi.c) | MSI 描述符 xarray、domain 创建、分配/激活/释放 |
| [kernel/irq/chip.c](file:///home/louis/code/linux/kernel/irq/chip.c) | `irq_chip_compose_msi_msg()` |
| [drivers/pci/msi/api.c](file:///home/louis/code/linux/drivers/pci/msi/api.c) | 驱动 API：`pci_alloc_irq_vectors*()`、`pci_irq_vector()` |
| [drivers/pci/msi/msi.c](file:///home/louis/code/linux/drivers/pci/msi/msi.c) | MSI/MSI-X 使能、消息写入、shutdown、restore |
| [drivers/pci/msi/irqdomain.c](file:///home/louis/code/linux/drivers/pci/msi/irqdomain.c) | 设备域模板、`pci_msi_setup_msi_irqs()`、RID 映射 |
| [drivers/pci/msi/pcidev_msi.c](file:///home/louis/code/linux/drivers/pci/msi/pcidev_msi.c) | 启动时发现并关闭 MSI/MSI-X |
| [drivers/pci/msi/legacy.c](file:///home/louis/code/linux/drivers/pci/msi/legacy.c) | 旧架构 fallback（当前未启用） |
| [drivers/pci/probe.c](file:///home/louis/code/linux/drivers/pci/probe.c) | `pci_init_capabilities()`、`pci_set_msi_domain()` |
| [include/uapi/linux/pci_regs.h](file:///home/louis/code/linux/include/uapi/linux/pci_regs.h) | MSI/MSI-X 寄存器定义 |
| [drivers/irqchip/irq-gic-v3-its.c](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3-its.c) | ITS 父域、LPI 分配、消息合成、MOVI |
| [drivers/irqchip/irq-gic-its-msi-parent.c](file:///home/louis/code/linux/drivers/irqchip/irq-gic-its-msi-parent.c) | ITS 的 `msi_parent_ops` 与 PCI 准备 |
| [drivers/irqchip/irq-msi-lib.c](file:///home/louis/code/linux/drivers/irqchip/irq-msi-lib.c) | 父域能力合并到设备域 |
| [drivers/irqchip/irq-gic-v3.c](file:///home/louis/code/linux/drivers/irqchip/irq-gic-v3.c) | GICv3 异常入口、LPI flow handler |
| [drivers/pci/quirks.c](file:///home/louis/code/linux/drivers/pci/quirks.c) | `PCI_DEV_FLAGS_HAS_MSI_MASKING` 等 MSI quirk |

---

## 附：一句话总结

MSI/MSI-X 的本质是“设备用一次 DMA 写来发中断”：地址选中断控制器，数据携带
向量身份。Linux 把这套硬件模型抽象成 `msi_desc + MSI irq_domain + irq_chip`，
PCI 层负责 Capability 编程和描述符管理，MSI 核心负责 domain 分配/激活，ITS
等父域负责把 `(DeviceID, EventID)` 翻译成 LPI。理解“设备域负责写消息、父域
负责翻译消息”这条主线，就能把 `pci_alloc_irq_vectors()` 到 GIC 中断入口的
整条路径串起来。
