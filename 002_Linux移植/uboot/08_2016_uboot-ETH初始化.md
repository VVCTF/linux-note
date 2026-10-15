# 1 i.MX6ULL U-Boot 从 board_init 到网卡可用的完整过程

本文分析对象是 `uboot-2016.03`（NXP i.MX6ULL Alientek 板级分支），追踪以太网从 `board_init()` 配置时钟、`initr_net()` 探测网卡，一直到 PHY 完成链路协商、网卡可以收发数据为止的完整代码路径。分析基于：

- 目标板配置头 [include/configs/mx6ull_alientek_emmc.h](include/configs/mx6ull_alientek_emmc.h)
- 板级代码 [board/freescale/mx6ull_alientek_emmc/mx6ull_alientek_emmc.c](board/freescale/mx6ull_alientek_emmc/mx6ull_alientek_emmc.c)
- 通用初始化序列 [common/board_r.c](common/board_r.c)
- 传统（非 DM）网络框架 [net/eth_legacy.c](net/eth_legacy.c)
- FEC 控制器驱动 [drivers/net/fec_mxc.c](drivers/net/fec_mxc.c)
- PHY 框架 [drivers/net/phy/phy.c](drivers/net/phy/phy.c) 与 Realtek PHY 驱动 [drivers/net/phy/realtek.c](drivers/net/phy/realtek.c)
- SoC 时钟与熔丝代码 [arch/arm/cpu/armv7/mx6/clock.c](arch/arm/cpu/armv7/mx6/clock.c)、[arch/arm/cpu/armv7/mx6/soc.c](arch/arm/cpu/armv7/mx6/soc.c)

# 2 先确定编译分支：这不是设备树驱动模型

在深入代码之前必须先弄清楚一件容易被想当然的事：**这份 `uboot-2016.03` 里，网卡驱动完全不依赖设备树**。证据如下：

```text
.config:
  CONFIG_DM=y            # Driver Model 核心存在
  # CONFIG_DM_ETH is not set     -> 网络设备不走 DM uclass
  # CONFIG_PHYLIB is not set     -> 由板级配置头单独重新定义为启用（见下）
  # CONFIG_OF_CONTROL is not set -> U-Boot 自身不解析设备树来绑定驱动
```

`.config` 里 `CONFIG_PHYLIB`、`CONFIG_FEC_MXC`、`CONFIG_MII` 这些 Kconfig 未显示为 `y`，是因为它们不是通过 `menuconfig`/Kconfig 选中的，而是在传统头文件里直接 `#define` 出来的：

```c
/* include/configs/mx6ull_alientek_emmc.h */
#ifdef CONFIG_CMD_NET
#define CONFIG_CMD_PING
#define CONFIG_CMD_DHCP
#define CONFIG_CMD_MII
#define CONFIG_FEC_MXC
#define CONFIG_MII
#define CONFIG_FEC_ENET_DEV        1

#if (CONFIG_FEC_ENET_DEV == 0)
#define IMX_FEC_BASE            ENET_BASE_ADDR
#define CONFIG_FEC_MXC_PHYADDR          0x2
#define CONFIG_FEC_XCV_TYPE             RMII
#elif (CONFIG_FEC_ENET_DEV == 1)
#define IMX_FEC_BASE            ENET2_BASE_ADDR
#define CONFIG_FEC_MXC_PHYADDR      0x1
#define CONFIG_FEC_XCV_TYPE     RMII
#endif
#define CONFIG_ETHPRIME         "FEC"

#define CONFIG_PHYLIB
#define CONFIG_PHY_REALTEK
#endif
```

这几行直接决定了本文后续所有分析的分支：

| 宏 | 值 | 含义 |
| --- | --- | --- |
| `CONFIG_FEC_ENET_DEV` | `1` | 使用第二个 FEC 控制器（FEC2）。 |
| `IMX_FEC_BASE` | `ENET2_BASE_ADDR` | FEC2 寄存器基址，`fecmxc_initialize()` 会用它。 |
| `CONFIG_FEC_MXC_PHYADDR` | `0x1` | 板上 PHY 芯片的 MDIO 地址是 1。 |
| `CONFIG_FEC_XCV_TYPE` | `RMII` | MAC 与 PHY 之间使用 RMII 接口，不是 MII/RGMII。 |
| `CONFIG_PHYLIB` | 启用 | 使用标准 PHY 驱动框架（`phy_connect`/`phy_startup`），不是位带 MII。 |
| `CONFIG_PHY_REALTEK` | 启用 | 编译 Realtek PHY 驱动（RTL8211B/E/DN/F）。 |

再次强调：本仓库 `arch/arm/dts/` 目录里**没有任何 i.MX6/i.MX6ULL 的设备树文件**，`CONFIG_OF_CONTROL` 也未启用。这意味着 U-Boot 自身在这条路径上完全不读取、不解析设备树；所有引脚、时钟、PHY 地址都是 C 代码里的静态表和宏。设备树只会在启动 Linux 内核时（`bootm`/`bootz`）被间接用到——U-Boot 会把自己已经确定的 MAC 地址写进传给内核的 dtb，这是第 8 章要讲的内容，和探测网卡本身无关。

# 3 board_init：让 FEC2 的参考时钟先能工作

## 3.1 board_init 在整体序列中的位置

`init_sequence_r[]`（[common/board_r.c](common/board_r.c)）中与网络相关的函数按此顺序出现：

```text
initr_dm            # 建立 DM 核心（本板 DM_ETH 未启用，不影响网卡）
board_init          # 芯片相关早期初始化，其中包含 setup_fec()
...
initr_env           # 加载持久化环境变量（可能含 ethaddr）
initr_ethaddr       # 把环境变量中的 MAC 同步进 bd_t
board_late_init     # 板级晚期初始化（与网卡无关的杂项）
initr_net           # 真正探测并注册网卡
```

`board_init` 在 `initr_net` 之前很早就执行，这决定了网卡时钟必须由它提前打开，否则后面 `fec_probe()` 复位寄存器时会没有响应。

## 3.2 board_init 中的 FEC 部分

```c
int board_init(void)
{
    gd->bd->bi_boot_params = PHYS_SDRAM + 0x100;

#ifdef CONFIG_SYS_I2C_MXC
    setup_i2c(0, CONFIG_SYS_I2C_SPEED, 0x7f, &i2c_pad_info1);
#endif

#ifdef  CONFIG_FEC_MXC
    setup_fec(CONFIG_FEC_ENET_DEV);   /* 只做时钟使能，不做引脚复用 */
#endif
    ...
    return 0;
}
```

`setup_fec()` 只处理时钟，引脚复用留到 `board_eth_init()` 阶段（第 5 章）才做，两者是分开的两步：

```c
static int setup_fec(int fec_id)
{
    struct iomuxc *const iomuxc_regs = (struct iomuxc *)IOMUXC_BASE_ADDR;
    int ret;

    if (fec_id == 0) {
        /* 用 50MHz anatop 环回时钟给 ENET1 */
        clrsetbits_le32(&iomuxc_regs->gpr[1], IOMUX_GPR1_FEC1_MASK,
                IOMUX_GPR1_FEC1_CLOCK_MUX1_SEL_MASK);
    } else {
        /* 用 50MHz anatop 环回时钟给 ENET2 */
        clrsetbits_le32(&iomuxc_regs->gpr[1], IOMUX_GPR1_FEC2_MASK,
                IOMUX_GPR1_FEC2_CLOCK_MUX1_SEL_MASK);
    }

    ret = enable_fec_anatop_clock(fec_id, ENET_50MHZ);
    if (ret)
        return ret;

    enable_enet_clk(1);

    return 0;
}
```

本板 `fec_id = CONFIG_FEC_ENET_DEV = 1`，所以走的是 `else` 分支，操作对象是 FEC2。

### 3.2.1 IOMUXC_GPR1：选择 ENET2 参考时钟来源

```c
#define IOMUX_GPR1_FEC2_CLOCK_MUX1_SEL_MASK (0x1 << 18)
#define IOMUX_GPR1_FEC2_CLOCK_MUX2_SEL_MASK (0x1 << 14)
#define IOMUX_GPR1_FEC2_MASK    (IOMUX_GPR1_FEC2_CLOCK_MUX1_SEL_MASK \
                | IOMUX_GPR1_FEC2_CLOCK_MUX2_SEL_MASK)
```

`IOMUXC_GPR1` 位于 IOMUXC 的通用配置寄存器（GPR），第 18 位是 ENET2 参考时钟第一级选择位。`clrsetbits_le32(...MASK, MUX1_SEL_MASK)` 的效果是：先清掉 MUX1、MUX2 两个选择位，再只置位 `MUX1_SEL`。含义是让 ENET2 的 50 MHz 参考时钟来自芯片内部 ANATOP 环回（loopback），而不是外部晶振直接输入到 `ENET2_TX_CLK` 引脚。这一步决定的是“时钟从哪根线/哪个内部通路进入 FEC2”，属于时钟树的选路（mux），不是产生时钟本身。

### 3.2.2 enable_fec_anatop_clock：让 ANATOP 里的 ENET PLL 真正出频率

```c
int enable_fec_anatop_clock(int fec_id, enum enet_freq freq)
{
    struct anatop_regs __iomem *anatop = (struct anatop_regs __iomem *)ANATOP_BASE_ADDR;
    u32 reg = readl(&anatop->pll_enet);

    if (fec_id == 1) {
        reg &= ~BM_ANADIG_PLL_ENET2_DIV_SELECT;
        reg |= BF_ANADIG_PLL_ENET2_DIV_SELECT(freq); /* freq = ENET_50MHZ */
    }

    if ((reg & BM_ANADIG_PLL_ENET_POWERDOWN) || !(reg & BM_ANADIG_PLL_ENET_LOCK)) {
        reg &= ~BM_ANADIG_PLL_ENET_POWERDOWN;
        writel(reg, &anatop->pll_enet);
        while (timeout--) {
            if (readl(&anatop->pll_enet) & BM_ANADIG_PLL_ENET_LOCK)
                break;      /* 等待 PLL 锁定 */
        }
    }

    reg |= BM_ANADIG_PLL_ENET2_ENABLE;
    reg &= ~BM_ANADIG_PLL_ENET_BYPASS;
    writel(reg, &anatop->pll_enet);
    return 0;
}
```

这是真正“产生频率”的一步：`pll_enet` 寄存器控制芯片模拟锚点（ANATOP）里专门给以太网用的 PLL。`ENET_50MHZ` 决定分频比，让该 PLL 为 ENET2 输出 50 MHz；随后代码退出上电关断（POWERDOWN）、等待锁定（LOCK）、最后使能输出并取消旁路（BYPASS）。这个 50 MHz 正是 RMII 接口所需的参考时钟频率。

### 3.2.3 enable_enet_clk：CCM 侧的模块时钟门控

```c
void enable_enet_clk(unsigned char enable)
{
    u32 mask, *addr;

    if (is_cpu_type(MXC_CPU_MX6ULL)) {
        mask = MXC_CCM_CCGR0_ENET_CLK_ENABLE_MASK;
        addr = &imx_ccm->CCGR0;
    } else if (is_cpu_type(MXC_CPU_MX6UL)) {
        mask = MXC_CCM_CCGR3_ENET_MASK;
        addr = &imx_ccm->CCGR3;
    } else {
        mask = MXC_CCM_CCGR1_ENET_MASK;
        addr = &imx_ccm->CCGR1;
    }

    if (enable)
        setbits_le32(addr, mask);
    else
        clrbits_le32(addr, mask);
}
```

i.MX6ULL 命中第一个分支，操作的是 CCM 的 `CCGR0` 寄存器。这一步与前面的 ANATOP PLL 无关，它是 CCM 对 FEC/ENET 模块本身的时钟门控（类似 MMC 文档中 USDHC 的 `CCGR6`）：只有这一位打开，CPU 访问 FEC 寄存器和 FEC 内部逻辑运行才有时钟。

至此，`board_init()` 结束时，FEC2 已经具备参考时钟和模块时钟，但**尚未做任何引脚复用，也没有创建任何 `struct eth_device`**。

# 4 initr_ethaddr：环境变量里的 MAC 地址先同步进 bd_t

`initr_net()` 之前还有一步容易被忽略：

```c
#ifdef CONFIG_CMD_NET
    initr_ethaddr,
#endif
```

`initr_ethaddr()` 的作用是把环境变量 `ethaddr`（以及 `eth1addr` 等）解析后写入 `gd->bd->bi_enetaddr`，供还没有走驱动模型、只认 `bd_t` 的老代码使用。它本身不访问任何网卡寄存器，只是把“环境变量里保存的 MAC 字符串”转成二进制形式，放到全局数据里备用；真正决定网卡最终 MAC 的逻辑在 `fec_probe()` 和 `eth_write_hwaddr()`（第 5.5、5.6 节）。

# 5 initr_net：从探测控制器到注册网卡设备

## 5.1 initr_net 只是入口

```c
#ifdef CONFIG_CMD_NET
static int initr_net(void)
{
    puts("Net:   ");
    eth_initialize();
#if defined(CONFIG_RESET_PHY_R)
    debug("Reset Ethernet PHY\n");
    reset_phy();
#endif
    return 0;
}
#endif
```

真正的工作都在 `eth_initialize()`（[net/eth_legacy.c](net/eth_legacy.c)）里。

## 5.2 eth_initialize：调用 board_eth_init，再逐个登记网卡

```c
int eth_initialize(void)
{
    int num_devices = 0;

    eth_devices = NULL;
    eth_current = NULL;
    eth_common_init();

    if (board_eth_init != __def_eth_init) {
        if (board_eth_init(gd->bd) < 0)
            printf("Board Net Initialization Failed\n");
    } else if (cpu_eth_init != __def_eth_init) {
        if (cpu_eth_init(gd->bd) < 0)
            printf("CPU Net Initialization Failed\n");
    } else {
        printf("Net Initialization Skipped\n");
    }

    if (!eth_devices) {
        puts("No ethernet found.\n");
    } else {
        struct eth_device *dev = eth_devices;
        char *ethprime = getenv("ethprime");

        do {
            if (dev->index)
                puts(", ");
            printf("%s", dev->name);
            if (ethprime && strcmp(dev->name, ethprime) == 0) {
                eth_current = dev;
                puts(" [PRIME]");
            }
            eth_write_hwaddr(dev, "eth", dev->index);
            dev = dev->next;
            num_devices++;
        } while (dev != eth_devices);

        eth_current_changed();
        putc('\n');
    }
    return num_devices;
}
```

`board_eth_init` 和 `cpu_eth_init` 都是弱符号（weak alias），默认实现 `__def_eth_init()` 直接返回 `-1`：

```c
static int __def_eth_init(bd_t *bis) { return -1; }
int cpu_eth_init(bd_t *bis) __attribute__((weak, alias("__def_eth_init")));
int board_eth_init(bd_t *bis) __attribute__((weak, alias("__def_eth_init")));
```

板级文件里定义了自己的 `board_eth_init()`，链接时会覆盖弱符号，所以 `board_eth_init != __def_eth_init` 成立，进入板级实现。

## 5.3 board_eth_init：先配引脚，再交给 FEC 通用驱动

```c
int board_eth_init(bd_t *bis)
{
    setup_iomux_fec(CONFIG_FEC_ENET_DEV);

    return fecmxc_initialize_multi(bis, CONFIG_FEC_ENET_DEV,
                                   CONFIG_FEC_MXC_PHYADDR, IMX_FEC_BASE);
}
```

本板 `CONFIG_FEC_ENET_DEV=1`，走 FEC2 引脚表；`CONFIG_FEC_MXC_PHYADDR=0x1`，`IMX_FEC_BASE=ENET2_BASE_ADDR`。

### 5.3.1 setup_iomux_fec：配置 MDIO/MDC/TX/RX 引脚并复位 PHY

```c
static void setup_iomux_fec(int fec_id)
{
    if (fec_id == 0) {
        imx_iomux_v3_setup_multiple_pads(fec1_pads, ARRAY_SIZE(fec1_pads));
        gpio_direction_output(ENET1_RESET, 1);
        gpio_set_value(ENET1_RESET, 0);
        mdelay(20);
        gpio_set_value(ENET1_RESET, 1);
    } else {
        imx_iomux_v3_setup_multiple_pads(fec2_pads, ARRAY_SIZE(fec2_pads));
        gpio_direction_output(ENET2_RESET, 1);
        gpio_set_value(ENET2_RESET, 0);
        mdelay(20);
        gpio_set_value(ENET2_RESET, 1);
    }
    mdelay(150); /* 复位结束后至少延时 150ms 才能正常使用*/
}
```

`fec2_pads[]` 数组把 `GPIO1_IO06/07` 复用为 `ENET2_MDIO/MDC`，把 `ENET2_TX_DATA0/1`、`ENET2_TX_EN`、`ENET2_TX_CLK`（走 `REF_CLK2`）、`ENET2_RX_DATA0/1`、`ENET2_RX_EN`、`ENET2_RX_ER` 都配置为 ENET2 专用功能；`ENET2_TX_CLK__ENET2_REF_CLK2` 这一项正是消费第 3.2.1 节里选好的那路 50 MHz 参考时钟。

PHY 硬件复位由 GPIO 完成：先把复位脚拉高、再拉低（进入复位）、保持 20 ms，再拉高（释放复位），随后固定等待 150 ms，让 PHY 内部时钟和状态机稳定，这是 PHY 硬件手册通常要求的最短复位后等待时间。**这一步复位的是 PHY 芯片本身**，与后面 `phy_reset()`（软件层面写 `BMCR_RESET`）分属两次不同的复位。

### 5.3.2 fecmxc_initialize_multi：注册 MDIO 总线、发现 PHY、探测控制器

```c
int fecmxc_initialize_multi(bd_t *bd, int dev_id, int phy_id, uint32_t addr)
{
    uint32_t base_mii;
    struct mii_dev *bus = NULL;
    struct phy_device *phydev = NULL;
    int ret;

    if (mx6_enet_fused(addr)) {
        printf("Ethernet@0x%x is fused, disable it\n", addr);
        return -2;
    }

#ifdef CONFIG_FEC_MXC_MDIO_BASE
    base_mii = CONFIG_FEC_MXC_MDIO_BASE;
#else
    base_mii = addr;   /* 本板未定义该宏，MDIO 复用同一个 FEC2 寄存器块 */
#endif

    bus = fec_get_miibus(base_mii, dev_id);
    if (!bus)
        return -ENOMEM;

    phydev = phy_find_by_mask(bus, 1 << phy_id, PHY_INTERFACE_MODE_RGMII);
    if (!phydev) {
        mdio_unregister(bus);
        free(bus);
        return -ENOMEM;
    }

    ret = fec_probe(bd, dev_id, addr, bus, phydev);
    if (ret) {
        free(phydev);
        mdio_unregister(bus);
        free(bus);
    }
    return ret;
}
```

注意 `phy_find_by_mask()` 传入的 `interface` 参数写的是 `PHY_INTERFACE_MODE_RGMII`，但本板 `CONFIG_FEC_XCV_TYPE` 实际是 `RMII`。这个参数只在找不到匹配的专用驱动时，用来选一个通用 PHY 驱动的默认接口类型；本板会被 RTL8211F 专用驱动接管（见 5.4.4 节），所以这里的 RGMII 只是上游代码遗留的默认值，不代表最终电气接口是 RGMII——真正的电气接口类型由 `fec->xcv_type = CONFIG_FEC_XCV_TYPE`（第 5.4.2 节）在 FEC 侧决定。

### 5.3.3 fec_get_miibus：搭建软件层面的 MDIO 总线对象

```c
struct mii_dev *fec_get_miibus(uint32_t base_addr, int dev_id)
{
    struct ethernet_regs *eth = (struct ethernet_regs *)base_addr;
    struct mii_dev *bus = mdio_alloc();

    bus->read = fec_phy_read;
    bus->write = fec_phy_write;
    bus->priv = eth;
    fec_set_dev_name(bus->name, dev_id);

    mdio_register(bus);
    fec_mii_setspeed(eth);
    return bus;
}
```

`bus->priv = eth` 把 MDIO 总线和 FEC2 寄存器块绑在一起；`bus->read/write` 指向 `fec_phy_read/fec_phy_write`，它们最终调用 `fec_mdio_read/fec_mdio_write`（第 5.3.4 节），也就是说“MDIO 总线”实际上就是复用 FEC 控制器自带的 MII 管理接口，不是一条独立的总线控制器。`fec_mii_setspeed()` 在这里先被调用一次，为的是让 MDIO 时钟先能正常工作，才能后续读取 PHY ID。

### 5.3.4 fec_mdio_read/write：MDIO 帧如何通过 FEC 寄存器发出

```c
static int fec_mdio_read(struct ethernet_regs *eth, uint8_t phyAddr, uint8_t regAddr)
{
    uint32_t reg = regAddr << FEC_MII_DATA_RA_SHIFT;
    uint32_t phy = phyAddr << FEC_MII_DATA_PA_SHIFT;

    writel(FEC_IEVENT_MII, &eth->ievent);          /* 先清掉旧的 MII 完成标志 */
    writel(FEC_MII_DATA_ST | FEC_MII_DATA_OP_RD | FEC_MII_DATA_TA | phy | reg,
           &eth->mii_data);                        /* 一次写入即发起一次 MDIO 读事务 */

    while (!(readl(&eth->ievent) & FEC_IEVENT_MII)) {
        if (超时) return -1;                        /* 等待 FEC 把 MDIO 帧发完并收到应答 */
    }
    writel(FEC_IEVENT_MII, &eth->ievent);           /* 清中断标志 */
    return (unsigned short)readl(&eth->mii_data);   /* 读回 PHY 寄存器的值 */
}
```

`mii_data` 寄存器一次写入就把“起始位、操作码（读/写）、PHY 地址、寄存器地址、数据/turnaround”全部打包，由 FEC 硬件自动按 MDIO 时序在 `MDIO/MDC` 两根线上串行发出；软件只需要轮询 `ievent` 里的 `MII` 完成位。写操作 `fec_mdio_write()` 结构相同，只是操作码换成写、并把要写的 16-bit 数据一起打包进 `mii_data`。

### 5.3.5 fec_mii_setspeed：MDIO 时钟由 IPG 时钟换算而来

```c
static void fec_mii_setspeed(struct ethernet_regs *eth)
{
    u32 pclk = imx_get_fecclk();                 /* 实际返回 MXC_IPG_CLK */
    u32 speed = DIV_ROUND_UP(pclk, 5000000);     /* 目标 MDIO 时钟 ≤ 2.5MHz，这里除以 2*2.5MHz */
    u32 hold = DIV_ROUND_UP(pclk, 100000000) - 1;

    writel(speed << 1 | hold << 8, &eth->mii_speed);
}
```

`imx_get_fecclk()` 直接返回 `mxc_get_clock(MXC_IPG_CLK)`，即 IPG 总线时钟，不是第 3 章那条给收发数据用的 50 MHz RMII 参考时钟；MDIO 管理接口和实际收发数据路径使用两条不同的时钟。`speed` 字段决定 FEC 内部把 IPG 时钟再分频多少倍得到 MDIO 时钟，`hold` 字段决定 MDIO 输出保持时间，二者一起写入 `MSCR`（`mii_speed`）寄存器。

### 5.3.6 PHY 探测：先读 ID，再匹配驱动

`phy_find_by_mask()` 先复位总线（此处 `bus->reset` 未设置，跳过），再调用 `get_phy_device_by_mask() -> create_phy_by_mask()`：

```c
static struct phy_device *create_phy_by_mask(struct mii_dev *bus,
        unsigned phy_mask, int devad, phy_interface_t interface)
{
    u32 phy_id = 0xffffffff;
    while (phy_mask) {
        int addr = ffs(phy_mask) - 1;             /* 本板只有地址 1 这一位 */
        int r = get_phy_id(bus, addr, devad, &phy_id);
        if (r == 0 && (phy_id & 0x1fffffff) != 0x1fffffff)
            return phy_device_create(bus, addr, phy_id, interface);
        phy_mask &= ~(1 << addr);
    }
    return NULL;
}
```

```c
int __weak get_phy_id(struct mii_dev *bus, int addr, int devad, u32 *phy_id)
{
    int phy_reg = bus->read(bus, addr, devad, MII_PHYSID1); /* 寄存器 0x2 */
    *phy_id = (phy_reg & 0xffff) << 16;
    phy_reg = bus->read(bus, addr, devad, MII_PHYSID2);     /* 寄存器 0x3 */
    *phy_id |= (phy_reg & 0xffff);
    return 0;
}
```

`MII_PHYSID1`、`MII_PHYSID2` 是 IEEE 802.3 clause 22 规定的标准 PHY ID 寄存器，任何厂商的 PHY 都实现了它们；拼出的 32-bit `phy_id` 里包含厂商 OUI 和型号信息。`phy_device_create()` 再拿这个 ID 去匹配已注册的 PHY 驱动：

```c
static struct phy_driver *get_phy_driver(struct phy_device *phydev, phy_interface_t interface)
{
    list_for_each(entry, &phy_drivers) {
        drv = list_entry(entry, struct phy_driver, list);
        if ((drv->uid & drv->mask) == (phy_id & drv->mask))
            return drv;
    }
    return generic_for_interface(interface); /* 找不到专用驱动就退回通用 PHY 驱动 */
}
```

[drivers/net/phy/realtek.c](drivers/net/phy/realtek.c) 注册了四个 Realtek 驱动，其中：

```c
static struct phy_driver RTL8211F_driver = {
    .name = "RealTek RTL8211F",
    .uid = 0x1cc916,
    .mask = 0xffffff,
    .features = PHY_GBIT_FEATURES,
    .config = &rtl8211f_config,
    .startup = &rtl8211f_startup,
    .shutdown = &genphy_shutdown,
};
```

若板上贴的是 RTL8211F，其 ID 与 `0x1cc916`（掩码 `0xffffff`）匹配，`phydev->drv` 就指向这个专用驱动；后续 `.config`、`.startup` 都会走 RTL8211F 专用实现，而不是通用 `genphy_driver`。

## 5.4 fec_probe：真正创建 eth_device、复位控制器、连上 PHY

```c
int fec_probe(bd_t *bd, int dev_id, uint32_t base_addr,
        struct mii_dev *bus, struct phy_device *phydev)
{
    struct eth_device *edev = malloc(sizeof(struct eth_device));
    struct fec_priv *fec = malloc(sizeof(struct fec_priv));

    memset(edev, 0, sizeof(*edev));
    memset(fec, 0, sizeof(*fec));

    fec_alloc_descs(fec);              /* 见 5.4.1 节 */

    edev->priv = fec;
    edev->init = fec_init;              /* 真正的数据路径初始化，留到 eth_init() 才调用 */
    edev->send = fec_send;
    edev->recv = fec_recv;
    edev->halt = fec_halt;
    edev->write_hwaddr = fec_set_hwaddr;

    fec->eth = (struct ethernet_regs *)base_addr;   /* ENET2_BASE_ADDR */
    fec->bd = bd;
    fec->xcv_type = CONFIG_FEC_XCV_TYPE;             /* RMII */

    /* 软复位 FEC 控制器 */
    writel(readl(&fec->eth->ecntrl) | FEC_ECNTRL_RESET, &fec->eth->ecntrl);
    while (readl(&fec->eth->ecntrl) & FEC_ECNTRL_RESET) {
        if (超时) goto err4;
        udelay(10);
    }

    fec_reg_setup(fec);                 /* 见 5.4.2 节，此处只是预置一次 */
    fec_set_dev_name(edev->name, dev_id); /* "FEC1" */
    fec->dev_id = dev_id;
    fec->bus = bus;
    fec_mii_setspeed(bus->priv);

    fec->phydev = phydev;
    phy_connect_dev(phydev, edev);      /* 见 5.4.3 节 */
    phy_config(phydev);                 /* 见 5.4.4 节 */

    eth_register(edev);                 /* 挂进全局网卡链表 */

    if (fec_get_hwaddr(edev, dev_id, ethaddr) == 0) {   /* 见 5.4.5 节 */
        memcpy(edev->enetaddr, ethaddr, 6);
        if (!getenv("ethaddr"))
            eth_setenv_enetaddr("ethaddr", ethaddr);
    }
    return 0;
}
```

### 5.4.1 fec_alloc_descs：提前分配好收发描述符环和接收缓冲区

```c
static int fec_alloc_descs(struct fec_priv *fec)
{
    size = roundup(2 * sizeof(struct fec_bd), ARCH_DMA_MINALIGN);
    fec->tbd_base = memalign(ARCH_DMA_MINALIGN, size);   /* 发送描述符：只有 2 个 */

    size = roundup(FEC_RBD_NUM * sizeof(struct fec_bd), ARCH_DMA_MINALIGN);
    fec->rbd_base = memalign(ARCH_DMA_MINALIGN, size);   /* 接收描述符：FEC_RBD_NUM 个 */

    for (i = 0; i < FEC_RBD_NUM; i++) {
        data = memalign(FEC_DMA_RX_MINALIGN, size);      /* 每个 RX 描述符对应一块接收缓冲区 */
        fec->rbd_base[i].data_pointer = (uint32_t)data;
        fec->rbd_base[i].status = FEC_RBD_EMPTY;
        flush_dcache_range(...);                          /* 保证 DMA 看到的是最新内容 */
    }
    fec->rbd_base[i - 1].status = FEC_RBD_WRAP | FEC_RBD_EMPTY; /* 标记环形队列的最后一项 */
    return 0;
}
```

这一步只是给 DMA 描述符和缓冲区申请内存、做基本清零，此时 FEC 控制器还没有被告知这些地址（那是 `fec_init()` 里 `etdsr`/`erdsr` 寄存器要做的事，见第 6 章）。

### 5.4.2 fec_reg_setup：按 xcv_type 决定 MAC 工作在哪种模式

```c
static void fec_reg_setup(struct fec_priv *fec)
{
    uint32_t rcntrl;

    writel(0x00000000, &fec->eth->imask);   /* 先关闭所有中断 */
    writel(0xffffffff, &fec->eth->ievent);  /* 清空历史中断状态 */

    rcntrl = PKTSIZE << FEC_RCNTRL_MAX_FL_SHIFT;   /* 最大帧长 1518 字节 */
    if (fec->xcv_type != SEVENWIRE)
        rcntrl |= FEC_RCNTRL_FCE | FEC_RCNTRL_MII_MODE;
    if (fec->xcv_type == RGMII)
        rcntrl |= FEC_RCNTRL_RGMII;
    else if (fec->xcv_type == RMII)
        rcntrl |= FEC_RCNTRL_RMII;              /* 本板命中这一支 */

    writel(rcntrl, &fec->eth->r_cntrl);
}
```

本板 `xcv_type == RMII`，所以 `R_CNTRL` 里同时设置了 `MII_MODE`（使用 MII 管理接口）和 `RMII`（数据线按 RMII 电气规范收发），并允许流控帧（`FCE`）。这是决定 FEC MAC 在电气层面如何解释 TX/RX 数据线的关键寄存器。

### 5.4.3 phy_connect_dev：只做软件层面的关联和一次 PHY 软复位

```c
void phy_connect_dev(struct phy_device *phydev, struct eth_device *dev)
{
    phy_reset(phydev);       /* 写 BMCR_RESET，等待其自清 */
    phydev->dev = dev;       /* 让 PHY 对象反向指向所属网卡 */
}
```

`phy_reset()` 是对 PHY 芯片发出的**第二次**复位，这次是标准 MII 寄存器层面的软复位（写 `MII_BMCR` 的 `BMCR_RESET` 位），与 5.3.1 节 GPIO 层面的硬件复位是两回事、发生在两个不同阶段。

### 5.4.4 phy_config 与 board_phy_config：先做厂商定制，再走驱动的标准配置

```c
int phy_config(struct phy_device *phydev)
{
    board_phy_config(phydev);   /* 板级函数，若板子未定义则回退到 phy.c 里的弱实现 */
    return 0;
}
```

本板在 [board/freescale/mx6ull_alientek_emmc/mx6ull_alientek_emmc.c](board/freescale/mx6ull_alientek_emmc/mx6ull_alientek_emmc.c) 里覆盖了它：

```c
int board_phy_config(struct phy_device *phydev)
{
    phy_write(phydev, MDIO_DEVAD_NONE, 0x1f, 0x8190);  /* 切到厂商测试/扩展寄存器页 */

    if (phydev->drv->config)
        phydev->drv->config(phydev);                   /* 再调用驱动自身的标准配置 */

    return 0;
}
```

寄存器 `0x1f` 是 Realtek PHY 上常见的“页选择”寄存器，写入 `0x8190` 把后续寄存器访问切换到某个厂商扩展页（用于抑制特定型号在此板走线下的干扰或调整驱动能力），属于板级硬件适配，不是标准 MII 寄存器行为。写完这一条厂商寄存器后，代码显式调用 `phydev->drv->config(phydev)`，也就是 RTL8211F 驱动自己的 `rtl8211f_config()`：

```c
static int rtl8211f_config(struct phy_device *phydev)
{
    phy_write(phydev, MDIO_DEVAD_NONE, MII_BMCR, BMCR_RESET);

    if (phydev->interface == PHY_INTERFACE_MODE_RGMII) {
        /* 本板是 RMII，不会进入这段 TXDLY 延时调整 */
    }

    /* 设置绿灯=Link、黄灯=Active 的 LED 行为 */
    phy_write(phydev, MDIO_DEVAD_NONE, MIIM_RTL8211F_PAGE_SELECT, 0xd04);
    phy_write(phydev, MDIO_DEVAD_NONE, 0x10, 0x617f);
    phy_write(phydev, MDIO_DEVAD_NONE, MIIM_RTL8211F_PAGE_SELECT, 0x0);

    genphy_config_aneg(phydev);   /* 见下 */

    return 0;
}
```

`genphy_config_aneg()`（[drivers/net/phy/phy.c](drivers/net/phy/phy.c)）按标准 clause 22 流程配置自协商能力寄存器（`MII_ADVERTISE` 等），然后写 `MII_BMCR` 的 `ANENABLE | ANRESTART` 位，让 PHY 立即重新开始自动协商速率和双工模式。**此时只是“告诉 PHY 开始协商”，还没有等待协商完成**，等待和读取协商结果在第 6.4 节的 `phy_startup()` 里才发生。

### 5.4.5 fec_get_hwaddr：从熔丝里取 MAC，环境变量优先级更高

```c
static int fec_get_hwaddr(struct eth_device *dev, int dev_id, unsigned char *mac)
{
    imx_get_mac_from_fuse(dev_id, mac);
    return !is_valid_ethaddr(mac);
}
```

```c
void imx_get_mac_from_fuse(int dev_id, unsigned char *mac)
{
    struct fuse_bank4_regs *fuse = ...;

    if ((is_cpu_type(MXC_CPU_MX6UL) || is_cpu_type(MXC_CPU_MX6ULL)) && dev_id == 1) {
        u32 value = readl(&fuse->mac_addr2);
        mac[0] = value >> 24; mac[1] = value >> 16;
        mac[2] = value >> 8;  mac[3] = value;
        value = readl(&fuse->mac_addr1);
        mac[4] = value >> 24; mac[5] = value >> 16;
    } else {
        /* dev_id == 0 走另一组熔丝字段 */
    }
}
```

i.MX6ULL 出厂时在 OCOTP（片上一次性可编程熔丝）里烧录了唯一 MAC 地址；`dev_id==1`（对应 FEC2）时从 `mac_addr1`/`mac_addr2` 两个熔丝字段拼出 6 字节 MAC。`fec_probe()` 拿到这个熔丝 MAC 后，只有在环境变量里还没有 `ethaddr` 时才会写回环境变量；如果用户已经设置过 `ethaddr`，环境变量的值优先，稍后 `eth_write_hwaddr()`（第 5.2 节的循环里调用）会再做一次仲裁并打印告警。

至此，`fec_probe()` 结束时：一个 `struct eth_device`（名字类似 `"FEC1"`）已经通过 `eth_register()` 挂进全局链表，`phydev->drv` 已确定为某个 Realtek 型号，PHY 已经被要求开始自动协商——但 FEC 控制器的收发功能仍未打开，网卡还不能收发一个字节。

# 6 第一次用到网络时才发生：eth_init 与 fec_init

`initr_net()` 只是完成探测和注册。**真正让网卡可以收发数据**，是在用户第一次执行 `dhcp`、`ping`、`tftp`、`nfs` 等命令、`net.c` 里的 `NetLoop()` 调用 `eth_init()` 的时候才发生：

```c
int eth_init(void)
{
    if (eth_current->init(eth_current, gd->bd) >= 0) { /* 即调用 fec_init() */
        eth_current->state = ETH_STATE_ACTIVE;
        return 0;
    }
    return -ETIMEDOUT;
}
```

## 6.1 fec_init：把 MAC 地址、描述符环、控制寄存器都实际写入硬件

```c
static int fec_init(struct eth_device *dev, bd_t *bd)
{
    struct fec_priv *fec = (struct fec_priv *)dev->priv;

    fec_set_hwaddr(dev);           /* 见 6.2 节 */
    fec_tbd_init(fec);             /* 重新整理发送描述符环 */
    fec_rbd_init(fec, FEC_RBD_NUM, FEC_MAX_PKT_SIZE);  /* 重新整理接收描述符环 */
    fec_reg_setup(fec);            /* 再次按 xcv_type 设置 R_CNTRL（幂等） */

    if (fec->xcv_type != SEVENWIRE)
        fec_mii_setspeed(fec->bus->priv);

    writel(0x00010020, &fec->eth->op_pause);   /* 使能 Pause 帧、设置暂停时长 */
    writel(0x2, &fec->eth->x_wmrk);            /* 发送 FIFO 水位线 */
    writel(0x00000000, &fec->eth->gaddr1);
    writel(0x00000000, &fec->eth->gaddr2);     /* 组播过滤表先清空 */

    if (!is_cpu_type(MXC_CPU_MX6UL) && !is_cpu_type(MXC_CPU_MX6ULL)) {
        /* i.MX6UL/ULL 没有这段 MIB RAM/接收 FIFO 起始寄存器，直接跳过 */
    }

    writel(FEC_MAX_PKT_SIZE, &fec->eth->emrbr);    /* 每个接收缓冲区大小 */
    writel((uint32_t)fec->tbd_base, &fec->eth->etdsr);  /* 告诉硬件发送描述符基址 */
    writel((uint32_t)fec->rbd_base, &fec->eth->erdsr);  /* 告诉硬件接收描述符基址 */

    fec_open(dev);      /* 见 6.3 节 */
    return 0;
}
```

`etdsr`/`erdsr` 这两行是关键：只有写了它们，FEC 的 DMA 引擎才知道去哪里找发送/接收描述符环；在这之前，第 5.4.1 节分配的内存只是软件侧的普通缓冲区。

## 6.2 fec_set_hwaddr：把最终 MAC 写进硬件地址过滤寄存器

```c
static int fec_set_hwaddr(struct eth_device *dev)
{
    uchar *mac = dev->enetaddr;

    writel(0, &fec->eth->iaddr1);
    writel(0, &fec->eth->iaddr2);
    writel(0, &fec->eth->gaddr1);
    writel(0, &fec->eth->gaddr2);

    writel((mac[0] << 24) + (mac[1] << 16) + (mac[2] << 8) + mac[3], &fec->eth->paddr1);
    writel((mac[4] << 24) + (mac[5] << 16) + 0x8808, &fec->eth->paddr2);

    return 0;
}
```

`PADDR1/PADDR2` 是 FEC 硬件用来做“目的地址是否是本机”过滤的寄存器，写入后网卡才会在硬件层面识别发给自己的单播帧；`0x8808` 是以太类型字段的固定填充，与 PAUSE 帧格式相关，不是地址的一部分。

## 6.3 fec_open：使能控制器、等待 PHY 完成协商、打开接收

```c
static int fec_open(struct eth_device *edev)
{
    writel(1 << 2, &fec->eth->x_cntrl);   /* 全双工，关闭心跳检测 */

    for (i = 0; i < FEC_RBD_NUM - 1; i++)
        fec_rbd_clean(0, &fec->rbd_base[i]);
    fec_rbd_clean(1, &fec->rbd_base[i]);   /* 把所有 RX 描述符标记为“空、可用于接收” */
    flush_dcache_range(...);               /* 确保 DMA 看到的是刚写好的描述符 */

    writel(readl(&fec->eth->ecntrl) | FEC_ECNTRL_ETHER_EN, &fec->eth->ecntrl);
    /* 打开 FEC 控制器主开关，此后它才会真正驱动收发状态机 */

    int ret = phy_startup(fec->phydev);    /* 见 6.4 节，等待链路和速率协商完成 */
    if (ret)
        return ret;
    speed = fec->phydev->speed;

#ifdef FEC_QUIRK_ENET_MAC
    u32 ecr = readl(&fec->eth->ecntrl) & ~FEC_ECNTRL_SPEED;
    u32 rcr = readl(&fec->eth->r_cntrl) & ~FEC_RCNTRL_RMII_10T;
    if (speed == _1000BASET)
        ecr |= FEC_ECNTRL_SPEED;
    else if (speed != _100BASET)
        rcr |= FEC_RCNTRL_RMII_10T;       /* 10M 速率时需要在 RMII 模式下特殊标记 */
    writel(ecr, &fec->eth->ecntrl);
    writel(rcr, &fec->eth->r_cntrl);
#endif

    fec_rx_task_enable(fec);   /* 见下，真正让接收 DMA 开始工作 */
    udelay(100000);
    return 0;
}
```

```c
static int fec_rx_task_enable(struct fec_priv *fec)
{
    writel(FEC_R_DES_ACTIVE_RDAR, &fec->eth->r_des_active);
    return 0;
}
```

写 `R_DES_ACTIVE` 是 FEC 的“SmartDMA”接收任务启动位，等价于告诉硬件：“接收描述符环已经准备好，请开始把收到的帧写进环里”。在此之前，即使物理链路已经 up，FEC 也不会把收到的数据放进内存。

## 6.4 phy_startup 与 rtl8211f_startup：真正等待并读出链路状态

```c
int phy_startup(struct phy_device *phydev)
{
    if (phydev->drv->startup)
        return phydev->drv->startup(phydev);
    return 0;
}
```

RTL8211F 的实现：

```c
static int rtl8211f_startup(struct phy_device *phydev)
{
    genphy_update_link(phydev);
    rtl8211f_parse_status(phydev);
    return 0;
}
```

`genphy_update_link()`（[drivers/net/phy/phy.c](drivers/net/phy/phy.c)）循环读取标准寄存器 `MII_BMSR`，直到 `BMSR_ANEGCOMPLETE` 置位或超时（`PHY_ANEG_TIMEOUT`），这一步对应第 5.4.4 节里 `genphy_config_aneg()` 发起的那次自动协商——现在才真正等待它结束。

```c
static int rtl8211f_parse_status(struct phy_device *phydev)
{
    phy_write(phydev, MDIO_DEVAD_NONE, MIIM_RTL8211F_PAGE_SELECT, 0xa43);
    mii_reg = phy_read(phydev, MDIO_DEVAD_NONE, MIIM_RTL8211F_PHY_STATUS); /* 寄存器 0x1a */

    phydev->link = 1;
    while (!(mii_reg & MIIM_RTL8211F_PHYSTAT_LINK)) {
        if (超时) { phydev->link = 0; break; }
        udelay(1000);
        mii_reg = phy_read(...);
    }

    phydev->duplex = (mii_reg & MIIM_RTL8211F_PHYSTAT_DUPLEX) ? DUPLEX_FULL : DUPLEX_HALF;

    switch (mii_reg & MIIM_RTL8211F_PHYSTAT_SPEED) {
    case MIIM_RTL8211F_PHYSTAT_GBIT: phydev->speed = SPEED_1000; break;
    case MIIM_RTL8211F_PHYSTAT_100:  phydev->speed = SPEED_100;  break;
    default:                        phydev->speed = SPEED_10;
    }
    return 0;
}
```

寄存器 `0x1a` 是 RTL8211F 的厂商扩展“PHY 状态寄存器”，先切到扩展页 `0xa43`（与 5.4.4 节切到的 `0x8190`、`0xd04` 是不同用途的独立页），一次性读出链路是否 up、双工模式、协商出的速率，不需要再单独查询 `MII_BMSR`/`MII_LPA` 拼凑结果。`phydev->speed`、`phydev->duplex` 更新后，`fec_open()` 里的 `FEC_QUIRK_ENET_MAC` 分支据此把 MAC 侧的 `ECNTRL_SPEED`、`R_CNTRL_RMII_10T` 调整到与协商结果一致的速率位。

# 7 从 board_init 到可收发数据的完整路径

```text
board_init()
  -> setup_fec(1)
     -> IOMUXC_GPR1: 选择 ENET2 参考时钟来自 ANATOP 环回
     -> enable_fec_anatop_clock(1, ENET_50MHZ): PLL_ENET2 输出 50MHz 并锁定
     -> enable_enet_clk(1): CCM CCGR0 打开 ENET 模块时钟

initr_env / initr_ethaddr
  -> 加载持久化环境变量，ethaddr 同步进 bd_t（若存在）

initr_net
  -> eth_initialize()
     -> board_eth_init()
        -> setup_iomux_fec(1): 复用 MDIO/MDC/TX/RX 引脚；GPIO 复位 PHY 芯片
        -> fecmxc_initialize_multi()
           -> fec_get_miibus(): 建立基于 FEC 寄存器的 MDIO 总线
           -> phy_find_by_mask(): 读 MII_PHYSID1/2，匹配 RTL8211F 专用驱动
           -> fec_probe():
              -> 分配 eth_device / fec_priv / TX-RX 描述符与缓冲区
              -> 软复位 FEC 控制器 (ECNTRL_RESET)
              -> fec_reg_setup(): R_CNTRL 按 RMII 配置
              -> phy_connect_dev(): 软件关联 + PHY 软复位 (BMCR_RESET)
              -> phy_config()
                 -> board_phy_config(): 写厂商测试页 0x1f=0x8190
                 -> rtl8211f_config(): LED 页配置 + genphy_config_aneg() 启动自动协商
              -> eth_register(): 网卡加入全局链表
              -> fec_get_hwaddr(): 从 OCOTP 熔丝取 MAC，必要时写回环境变量
     -> eth_write_hwaddr(): 环境变量与熔丝 MAC 做最终仲裁
     -> 打印探测到的网卡名，标记 ethprime

(首次执行 dhcp/ping/tftp/nfs 等命令时)
NetLoop() -> eth_init()
  -> fec_init()
     -> fec_set_hwaddr(): 把最终 MAC 写入 PADDR1/PADDR2
     -> fec_tbd_init()/fec_rbd_init(): 整理描述符环
     -> etdsr/erdsr: 把描述符环基址告诉 DMA 引擎
     -> fec_open():
        -> ECNTRL_ETHER_EN: 打开控制器
        -> phy_startup() -> rtl8211f_startup()
           -> genphy_update_link(): 等待自动协商完成
           -> rtl8211f_parse_status(): 读厂商状态寄存器，得到 link/speed/duplex
        -> 按协商结果调整 ECNTRL_SPEED / R_CNTRL_RMII_10T
        -> fec_rx_task_enable(): R_DES_ACTIVE，接收 DMA 正式开始工作
```

# 8 与设备树唯一的交集：内核 DTB 的 MAC 地址回填

本仓库这条路径完全没有用设备树来探测或配置网卡，但为了让 Linux 内核拿到正确的 MAC 地址，`bootm`/`bootz` 在真正跳转内核之前会调用一次：

```c
/* common/image-fdt.c */
fdt_fixup_ethernet(blob);
```

```c
/* common/fdt_support.c */
void fdt_fixup_ethernet(void *fdt)
{
    node = fdt_path_offset(fdt, "/aliases");

    for (每个以 "ethernet" 开头的 alias 属性) {
        i = trailing_strtol(name);            /* 取别名末尾的数字，如 ethernet0 -> 0 */
        tmp = getenv(i == 0 ? "ethaddr" : "eth%daddr");
        if (!tmp) continue;

        /* 把 "aa:bb:cc:dd:ee:ff" 解析成 6 字节 */
        do_fixup_by_path(fdt, path, "mac-address", &mac_addr, 6, 0);
        do_fixup_by_path(fdt, path, "local-mac-address", &mac_addr, 6, 1);
    }
}
```

它只是把 U-Boot 环境变量里的 `ethaddr`（也就是第 5.4.5 节从熔丝取到、或用户手动设置的那个 MAC）写进即将传给内核的设备树 `/aliases` 对应网卡节点的 `mac-address`/`local-mac-address` 属性，供 Linux 内核里的网卡驱动使用。这一步和本文第 3～6 章描述的 U-Boot 自身探测、初始化网卡的过程是完全独立的两件事：U-Boot 侧用的是纯 C 平台数据驱动，内核侧才会用设备树。
