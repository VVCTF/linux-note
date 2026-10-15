# 1 i.MX6ULL U-Boot（2017 NXP 分支）以太网初始化全过程

本文分析对象是 `uboot-imx-nxp-imx_v2017.03_4.9.11_1.0.0_ga`，覆盖以太网从设备树绑定、`initr_dm()`/`initr_net()` 探测网卡，到 PHY 完成链路协商、网卡可以收发数据为止的完整过程。

**重要说明**：当前工作区里 `drivers/net/fec_mxc.c`、`drivers/net/fec_mxc.h`、`arch/arm/dts/imx6ull-alientek.dts`、`arch/arm/dts/imx6ull-alientek-emmc.dts`、`include/configs/mx6ull_alientek_emmc.h` 已被本地修改过（`git status` 可见）。本文第 2～7 章只分析这些文件**未被修改前的原始版本**（等价于 `git show HEAD:<path>`），也就是 NXP 官方发布时的行为；第 8 章再单独分析“如何在这份原始代码基础上，参照已经验证可用的 2016 版配置，让同一块硬件在 2017 版上跑通”，那里才会讲到需要新增哪些代码和设备树内容。

分析基于：

- 板级配置头 [include/configs/mx6ull_alientek_emmc.h](include/configs/mx6ull_alientek_emmc.h)
- 板级设备树 [arch/arm/dts/imx6ull-alientek.dts](arch/arm/dts/imx6ull-alientek.dts)、公共 SoC 设备树 [arch/arm/dts/imx6ull.dtsi](arch/arm/dts/imx6ull.dtsi)
- 通用初始化序列 [common/board_r.c](common/board_r.c)
- DM 网络框架 [net/eth-uclass.c](net/eth-uclass.c)
- FEC 控制器驱动 [drivers/net/fec_mxc.c](drivers/net/fec_mxc.c)、[drivers/net/fec_mxc.h](drivers/net/fec_mxc.h)
- DM 核心 [drivers/core/root.c](drivers/core/root.c)、[drivers/core/device.c](drivers/core/device.c)、[drivers/core/lists.c](drivers/core/lists.c)

# 2 先确定编译分支：这是 DM_ETH + 设备树驱动模型

与 `uboot-2016.03` 那份传统平台数据版本完全不同，这个 2017 分支的以太网**走 Driver Model + 设备树**这条路：

```text
u-boot.cfg（原始配置对应的关键宏）:
  CONFIG_DM=y
  CONFIG_DM_ETH=y          -> 网卡是 UCLASS_ETH 下的 udevice，由 fdt 绑定
  CONFIG_OF_CONTROL=y      -> U-Boot 自身运行时解析设备树
  CONFIG_FEC_MXC=y
  CONFIG_PHYLIB=y
  CONFIG_FEC_ENET_DEV=1
  CONFIG_FEC_MXC_PHYADDR=0x1   /* CONFIG_FEC_ENET_DEV==1 分支对应的值 */
  CONFIG_FEC_MXC_MDIO_BASE=ENET2_BASE_ADDR
  CONFIG_PHY_MICREL            /* 注意：原始版本是 Micrel，不是 Realtek */
```

原始 [include/configs/mx6ull_alientek_emmc.h](include/configs/mx6ull_alientek_emmc.h) 里网络相关部分：

```c
#ifdef CONFIG_CMD_NET
#define CONFIG_CMD_MII
#define CONFIG_FEC_MXC
#define CONFIG_MII
#define CONFIG_FEC_ENET_DEV             1

#if (CONFIG_FEC_ENET_DEV == 0)
#define IMX_FEC_BASE                    ENET_BASE_ADDR
#define CONFIG_FEC_MXC_PHYADDR          0x2
#define CONFIG_FEC_XCV_TYPE             RMII
...
#elif (CONFIG_FEC_ENET_DEV == 1)
#define IMX_FEC_BASE                    ENET2_BASE_ADDR
#define CONFIG_FEC_MXC_PHYADDR          0x1
#define CONFIG_FEC_XCV_TYPE             RMII
...
#endif

#define CONFIG_PHYLIB
#define CONFIG_PHY_MICREL          /* 原始值：期望板上是 Micrel 系列 PHY */
#define CONFIG_FEC_MXC_MDIO_BASE ENET2_BASE_ADDR
#endif
```

这里最值得留意的一点：`CONFIG_FEC_ENET_DEV` 在这份 DM 驱动里其实**只用来决定 `IMX_FEC_BASE`/`CONFIG_FEC_MXC_PHYADDR` 这两个宏给谁用**——而在 DM_ETH 模式下，两个 FEC 控制器（`fec1`、`fec2`）都会被设备树扫描到并各自 `probe`，不再像非 DM 模式那样只初始化 `CONFIG_FEC_ENET_DEV` 指定的那一个。真正决定每个 FEC 用哪个 PHY 地址的，是设备树里 `ethphy0`/`ethphy1` 节点的 `reg` 属性和 `&fec1`/`&fec2` 的 `phy-handle`（见第 3 章），`CONFIG_FEC_MXC_PHYADDR` 这个宏在 DM_ETH 分支的 `fec_phy_init()` 里仍会被用到（见 4.2.3 节），但只对其中一个 FEC 实例生效。

# 3 设备树：fec1/fec2、pinctrl、PHY 节点

## 3.1 SoC 级 fec1/fec2 节点

[arch/arm/dts/imx6ull.dtsi](arch/arm/dts/imx6ull.dtsi) 定义了两个 FEC 控制器，默认都是 `disabled`：

```dts
fec1: ethernet@02188000 {
    compatible = "fsl,imx6ul-fec", "fsl,imx6q-fec";
    reg = <0x02188000 0x4000>;
    interrupts = <GIC_SPI 118 IRQ_TYPE_LEVEL_HIGH>,
                 <GIC_SPI 119 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&clks IMX6UL_CLK_ENET>,
             <&clks IMX6UL_CLK_ENET_AHB>,
             <&clks IMX6UL_CLK_ENET_PTP>,
             <&clks IMX6UL_CLK_ENET_REF>,
             <&clks IMX6UL_CLK_ENET_REF>;
    clock-names = "ipg", "ahb", "ptp", "enet_clk_ref", "enet_out";
    status = "disabled";
};

fec2: ethernet@020b4000 {
    compatible = "fsl,imx6ul-fec", "fsl,imx6q-fec";
    reg = <0x020b4000 0x4000>;
    clocks = <&clks IMX6UL_CLK_ENET>,
             <&clks IMX6UL_CLK_ENET_AHB>,
             <&clks IMX6UL_CLK_ENET_PTP>,
             <&clks IMX6UL_CLK_ENET2_REF_125M>,
             <&clks IMX6UL_CLK_ENET2_REF_125M>;
    clock-names = "ipg", "ahb", "ptp", "enet_clk_ref", "enet_out";
    status = "disabled";
};
```

`compatible` 写了两级：`"fsl,imx6ul-fec"` 是精确型号，`"fsl,imx6q-fec"` 是兼容型号。第 4 章会看到，[drivers/net/fec_mxc.c](drivers/net/fec_mxc.c) 里注册的 `of_match` 表实际只列出了 `"fsl,imx6q-fec"` 等几个旧型号，并没有 `"fsl,imx6ul-fec"`；U-Boot 的绑定逻辑会依次尝试每个 `compatible` 字符串，第一个精确型号找不到驱动时，会退到第二个兼容型号继续匹配，最终仍能匹配上同一个 `fecmxc_gem` 驱动。

`clocks`/`clock-names` 属性在这里只是**描述性信息**，本驱动版本并不使用 U-Boot 通用 clock 框架去 `clk_get_by_name()`/`clk_enable()` 这些时钟（这与 MMC 篇分析 USDHC 时的结论一致）；实际时钟使能仍由 SoC 早期初始化代码完成，FEC 驱动只是直接操作寄存器。

## 3.2 板级覆盖：pinctrl、phy-mode、phy-handle

原始 [arch/arm/dts/imx6ull-alientek.dts](arch/arm/dts/imx6ull-alientek.dts)：

```dts
&fec1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_enet1>;
    phy-mode = "rmii";
    phy-handle = <&ethphy0>;
    status = "okay";
};

&fec2 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_enet2>;
    phy-mode = "rmii";
    phy-handle = <&ethphy1>;
    status = "okay";

    mdio {
        #address-cells = <1>;
        #size-cells = <0>;

        ethphy0: ethernet-phy@2 {
            compatible = "ethernet-phy-ieee802.3-c22";
            reg = <2>;
        };

        ethphy1: ethernet-phy@1 {
            compatible = "ethernet-phy-ieee802.3-c22";
            reg = <1>;
        };
    };
};
```

几个关键点：

- `phy-mode = "rmii"`：两个 FEC 都工作在 RMII 电气模式，对应 `fec_reg_setup()` 里的 `FEC_RCNTRL_RMII` 位（见 4.2.4 节）。
- `mdio` 子节点挂在 `&fec2` 下面：说明 MDIO/MDC 这两根管理总线信号只连到了 FEC2 的引脚上，`ethphy0`（PHY 地址 2，对应 fec1 用的 PHY）和 `ethphy1`（PHY 地址 1，对应 fec2 用的 PHY）虽然分属两个网口，但物理上都要通过 FEC2 控制器的 MII 管理寄存器去访问；这与配置头里固定写死的 `CONFIG_FEC_MXC_MDIO_BASE ENET2_BASE_ADDR` 完全对应。
- `phy-handle = <&ethphy0>` / `<&ethphy1>`：分别把 fec1、fec2 与设备树里描述的 PHY 节点关联起来，`reg` 属性就是该 PHY 在 MDIO 总线上的地址（2 和 1），与配置头里 `CONFIG_FEC_ENET_DEV==0` 分支写的 `PHYADDR=0x2`、`==1` 分支写的 `PHYADDR=0x1` 一一对应。
- 原始版本里，`&fec1`/`&fec2` **没有** `phy-reset-gpios`、`phy-reset-duration` 这类属性；`pinctrl-0` 也只引用了一个组（`pinctrl_enet1`/`pinctrl_enet2`），不包含任何与 PHY 复位有关的引脚组。这一点在第 8 章会是关键差异点。

`pinctrl_enet1`/`pinctrl_enet2` 组本身（TX/RX 数据线、参考时钟、MDIO/MDC）与硬件走线相关，和 2016 版 `fec1_pads[]`/`fec2_pads[]` 描述的是同一组物理引脚，含义相同，此处不重复展开。

## 3.3 没有 /aliases，dev->seq 由绑定顺序决定

与 MMC 使用 `/aliases` 的 `mmc0`/`mmc1` 固定编号不同，本设备树没有给 `ethernet0`/`ethernet1` 配置别名。这意味着 `fec1`、`fec2` 对应的 `udevice->seq` 由 DM 扫描设备树时的绑定顺序决定，不是靠某个固定编号强制指定；U-Boot 打印 `eth0`/`eth1` 时看到的编号，实际取决于这次扫描的结果顺序。

# 4 initr_dm 与 initr_net：从设备树绑定到网卡可用

## 4.1 initr_dm：仅完成绑定，不触碰任何寄存器

与 MMC 篇的结论一致，`initr_dm()`（[common/board_r.c](common/board_r.c)）只是调用 `dm_init_and_scan(false)`，让 `dm_scan_fdt()` 遍历设备树、对每个 `status != "disabled"` 的节点调用 `lists_bind_fdt()`。`fec1`、`fec2` 节点在板级 dts 里都被覆盖为 `status = "okay"`，因此都会在这一步被创建为 `udevice`，但仅仅是“已绑定”（`DM_FLAG_BOUND`），既不会访问 FEC 寄存器，也不会做任何 PHY 相关的操作。

`lists_bind_fdt()` 依次用 `"fsl,imx6ul-fec"`、`"fsl,imx6q-fec"` 两个 compatible 字符串去匹配驱动表，最终命中：

```c
static const struct udevice_id fecmxc_ids[] = {
    { .compatible = "fsl,imx6q-fec" },
    { .compatible = "fsl,imx6sl-fec" },
    { .compatible = "fsl,imx6sx-fec" },
    { .compatible = "fsl,imx7d-fec" },
    { }
};

U_BOOT_DRIVER(fecmxc_gem) = {
    .name   = "fecmxc",
    .id     = UCLASS_ETH,
    .of_match = fecmxc_ids,
    .ofdata_to_platdata = fecmxc_ofdata_to_platdata,
    .probe  = fecmxc_probe,
    .remove = fecmxc_remove,
    .ops    = &fecmxc_ops,
    .priv_auto_alloc_size = sizeof(struct fec_priv),
    .platdata_auto_alloc_size = sizeof(struct eth_pdata),
};
```

## 4.2 initr_net：eth_initialize 触发第一次 probe

`init_sequence_r[]` 中的顺序仍然是：

```text
initr_dm      # fec1/fec2 被绑定为 udevice，尚未 probe
...
initr_env     # 加载持久化环境变量
board_late_init
initr_net     # 真正探测网卡
```

`initr_net()` 调用 `eth_initialize()`（[net/eth-uclass.c](net/eth-uclass.c)），DM 版本的实现和 2016 legacy 版本形态不同：

```c
int eth_initialize(void)
{
    int num_devices = 0;
    struct udevice *dev;

    eth_common_init();

    uclass_first_device(UCLASS_ETH, &dev);   /* 触发对第一个 ETH 设备的 probe */
    if (!dev) {
        printf("No ethernet found.\n");
    } else {
        char *ethprime = getenv("ethprime");
        ...
        do {
            printf("eth%d: %s", dev->seq, dev->name);
            eth_write_hwaddr(dev);
            uclass_next_device(&dev);        /* 逐个 probe 剩下的 ETH 设备 */
            num_devices++;
        } while (dev);
        putc('\n');
    }
    return num_devices;
}
```

`uclass_first_device()`/`uclass_next_device()` 在返回设备指针之前会自动调用 `device_probe()`。也就是说，这个循环会把 `UCLASS_ETH` 下**所有**已绑定的设备都探测一遍——本板即 `fec1` 和 `fec2` 都会被 `probe`，不像 2016 legacy 版本只由 `CONFIG_FEC_ENET_DEV` 决定初始化哪一个。

### 4.2.1 fecmxc_ofdata_to_platdata：从设备树读取地址和 PHY 模式

`device_probe()` 在调用 `.probe` 之前，会先调用 `.ofdata_to_platdata`：

```c
static int fecmxc_ofdata_to_platdata(struct udevice *dev)
{
    struct eth_pdata *pdata = dev_get_platdata(dev);
    struct fec_priv *priv = dev_get_priv(dev);
    const char *phy_mode;

    pdata->iobase = (phys_addr_t)dev_get_addr(dev);   /* 读 reg，得到 0x02188000 或 0x020b4000 */
    priv->eth = (struct ethernet_regs *)pdata->iobase;

    pdata->phy_interface = -1;
    phy_mode = fdt_getprop(gd->fdt_blob, dev_of_offset(dev), "phy-mode", NULL);
    if (phy_mode)
        pdata->phy_interface = phy_get_interface_by_name(phy_mode); /* "rmii" -> PHY_INTERFACE_MODE_RMII */
    if (pdata->phy_interface == -1) {
        debug("%s: Invalid PHY interface '%s'\n", __func__, phy_mode);
        return -EINVAL;
    }

    /* TODO
     * Need to get the reset-gpio and related properties from DT
     * and implemet the enet reset code on .probe call
     */

    return 0;
}
```

原始版本里那条 `TODO` 注释是关键证据：**这一版驱动压根没有实现从设备树读取 PHY 复位 GPIO、也没有在 `.probe` 里执行复位动作**。`pdata->iobase` 决定了后面所有寄存器访问的基址；`pdata->phy_interface` 决定了 `fec_phy_init()` 传给 `phy_find_by_mask()` 的接口类型。

### 4.2.2 fecmxc_probe：分配资源、建立 MDIO、复位控制器

```c
static int fecmxc_probe(struct udevice *dev)
{
    struct eth_pdata *pdata = dev_get_platdata(dev);
    struct fec_priv *priv = dev_get_priv(dev);
    struct mii_dev *bus = NULL;
    uint32_t start;
    int ret;

    if (mx6_enet_fused((uint32_t)priv->eth)) {
        printf("Ethernet@0x%x is fused, disable it\n", (uint32_t)priv->eth);
        return -ENODEV;
    }

    ret = fec_alloc_descs(priv);      /* 见 4.2.5 节 */

#ifdef CONFIG_FEC_MXC_MDIO_BASE
    bus = fec_get_miibus((uint32_t)CONFIG_FEC_MXC_MDIO_BASE, dev->seq); /* 固定用 ENET2_BASE_ADDR */
#else
    bus = fec_get_miibus((uint32_t)priv->eth, dev->seq);
#endif

    priv->bus = bus;
    priv->xcv_type = CONFIG_FEC_XCV_TYPE;      /* RMII */
    priv->interface = pdata->phy_interface;    /* 来自 phy-mode，本板同样是 RMII */
    ret = fec_phy_init(priv, dev);              /* 见 4.2.3 节，原始版本没有复位动作，直接开始探测 */
    if (ret)
        goto err_phy;

    /* 复位 FEC 控制器 */
    writel(readl(&priv->eth->ecntrl) | FEC_ECNTRL_RESET, &priv->eth->ecntrl);
    start = get_timer(0);
    while (readl(&priv->eth->ecntrl) & FEC_ECNTRL_RESET) {
        if (get_timer(start) > (CONFIG_SYS_HZ * 5)) {
            printf("FEC MXC: Timeout reseting chip\n");
            goto err_timeout;
        }
        udelay(10);
    }

    fec_reg_setup(priv);          /* 见 4.2.4 节 */
    priv->dev_id = dev->seq;      /* fec1、fec2 各自的 DM 序号 */

    return 0;
    ...
}
```

注意执行顺序：**`fec_phy_init()`（探测 PHY）先于 FEC 控制器的软复位**。这个顺序在原始版本里没有问题，因为它完全没有对 PHY 做任何硬件复位控制，只是直接尝试通过 MDIO 读取 PHY ID；如果板子的 PHY 芯片在上电后需要额外的复位脉冲才能响应 MDIO，这个顺序就会导致探测失败（第 8 章详细展开）。

### 4.2.3 fec_phy_init：按 CONFIG_FEC_MXC_PHYADDR 查找并匹配 PHY 驱动

```c
static int fec_phy_init(struct fec_priv *priv, struct udevice *dev)
{
    struct phy_device *phydev;
    int mask = 0xffffffff;

#ifdef CONFIG_PHYLIB
    mask = 1 << CONFIG_FEC_MXC_PHYADDR;
#endif

    phydev = phy_find_by_mask(priv->bus, mask, priv->interface);
    if (!phydev)
        return -ENODEV;

    phy_connect_dev(phydev, dev);
    priv->phydev = phydev;
    phy_config(phydev);

    return 0;
}
```

这里有一个容易忽视的问题：**不管当前 probe 的是 `fec1` 还是 `fec2`，`mask` 都固定用同一个全局宏 `CONFIG_FEC_MXC_PHYADDR`**，而这个宏在编译期只能取一个值（由 `CONFIG_FEC_ENET_DEV` 这个宏决定，本板固定是 `0x1`）。也就是说，`fec1` 探测时同样传入 `mask = 1 << 0x1`，理论上会去找地址为 1 的 PHY——但设备树里 `fec1` 真正搭配的是 `ethphy0`（地址 2）。这是这份 DM 驱动版本的一个已知限制：`CONFIG_FEC_MXC_PHYADDR` 没有跟着 `dev->seq`／设备树的 `phy-handle` 走，只对其中一个 FEC 实例是准确的。第 8 章会具体分析这一点在双网口场景下需要如何处理。

`phy_find_by_mask()` 内部按标准 MII `MII_PHYSID1`/`MII_PHYSID2` 寄存器读出 PHY ID，再拿这个 ID 去匹配已注册的 `phy_driver` 链表（与 2016 legacy 版本的匹配算法完全一样，参见 [Uboot-ETH初始化.md](../uboot-2016.03/Uboot-ETH初始化.md) 的 5.3.6 节）。原始配置里只编译了 `CONFIG_PHY_MICREL`（Micrel 系列驱动），并没有 `CONFIG_PHY_REALTEK`；如果板上实际焊接的是 Realtek RTL8211 系列 PHY，其 ID 无法匹配任何 Micrel 驱动的 `uid/mask`，`get_phy_driver()` 会退回到通用 `genphy_driver`——依然能完成基本的自动协商和链路状态读取，但享受不到厂商专用寄存器（如 RTL8211F 的页选择状态寄存器）带来的更准确的速率/双工解析。

### 4.2.4 fec_reg_setup：与 2016 版完全一致的 R_CNTRL 配置

```c
static void fec_reg_setup(struct fec_priv *fec)
{
    uint32_t rcntrl;

    writel(0x00000000, &fec->eth->imask);
    writel(0xffffffff, &fec->eth->ievent);

    rcntrl = PKTSIZE << FEC_RCNTRL_MAX_FL_SHIFT;
    if (fec->xcv_type != SEVENWIRE)
        rcntrl |= FEC_RCNTRL_FCE | FEC_RCNTRL_MII_MODE;
    if (fec->xcv_type == RGMII)
        rcntrl |= FEC_RCNTRL_RGMII;
    else if (fec->xcv_type == RMII)
        rcntrl |= FEC_RCNTRL_RMII;    /* 本板命中 */

    writel(rcntrl, &fec->eth->r_cntrl);
}
```

这段代码与 2016 legacy 版一字不差，因为 `fec_mxc.c` 是同一份源码通过 `#ifdef CONFIG_DM_ETH` 区分两条路径，寄存器操作层面的函数（`fec_reg_setup`、`fec_mdio_read/write`、`fec_mii_setspeed`、`fec_alloc_descs`、`fec_rbd_init`、`fec_tbd_init`）在两个版本里逻辑完全相同。

### 4.2.5 fec_alloc_descs：与 2016 版相同的描述符/缓冲区预分配

同样直接复用 2016 篇里的分析结论：这一步只申请 TX（2 个）、RX（`FEC_RBD_NUM` 个）描述符和对应的 DMA 对齐缓冲区，把 RX 描述符标记为 `FEC_RBD_EMPTY`，此时还没有告诉 FEC 控制器这些地址在哪里（那是 `fecmxc_init()` 里 `etdsr`/`erdsr` 寄存器要做的事）。

## 4.3 eth_write_hwaddr 与 fecmxc_read_rom_hwaddr：MAC 地址来源

`eth_initialize()` 循环里对每个探测成功的设备调用 `eth_write_hwaddr(dev)`；如果环境变量里还没有有效 MAC，`eth_common_init()`/框架会先尝试 `read_rom_hwaddr`：

```c
static int fecmxc_read_rom_hwaddr(struct udevice *dev)
{
    struct fec_priv *priv = dev_get_priv(dev);
    struct eth_pdata *pdata = dev_get_platdata(dev);

    return fec_get_hwaddr(priv->dev_id, pdata->enetaddr);
}
```

```c
static int fec_get_hwaddr(int dev_id, unsigned char *mac)
{
    imx_get_mac_from_fuse(dev_id, mac);
    return !is_valid_ethaddr(mac);
}
```

`imx_get_mac_from_fuse()` 的实现与 2016 版完全相同：按 `dev_id`（这里是 `dev->seq`，即 0 或 1）从 OCOTP 熔丝的 `bank4` 里拼出 MAC，`dev_id==1` 时使用 `mac_addr1`/`mac_addr2` 字段。

```c
#ifdef CONFIG_DM_ETH
static int fecmxc_set_hwaddr(struct udevice *dev)
{
    struct fec_priv *fec = dev_get_priv(dev);
    struct eth_pdata *pdata = dev_get_platdata(dev);
    uchar *mac = pdata->enetaddr;

    writel(0, &fec->eth->iaddr1);
    writel(0, &fec->eth->iaddr2);
    writel(0, &fec->eth->gaddr1);
    writel(0, &fec->eth->gaddr2);

    writel((mac[0] << 24) + (mac[1] << 16) + (mac[2] << 8) + mac[3], &fec->eth->paddr1);
    writel((mac[4] << 24) + (mac[5] << 16) + 0x8808, &fec->eth->paddr2);
    return 0;
}
```

`.write_hwaddr = fecmxc_set_hwaddr` 挂在 `fecmxc_ops` 里，被 `eth_write_hwaddr()` 调用，把最终确定的 MAC（环境变量优先，否则用熔丝值）写进 `PADDR1/PADDR2` 硬件地址过滤寄存器。

到 `initr_net()` 结束时：`fec1`、`fec2` 都已经完成 `ofdata_to_platdata` + `probe`，各自的 PHY 已经开始自动协商（`phy_config()` 内部的 `genphy_config_aneg()`），但 FEC 控制器的收发通路仍未打开。

# 5 第一次用网络命令时：eth_init 与 fecmxc_init

与 2016 版规律相同：真正让网卡可以收发数据，发生在用户第一次执行 `dhcp`/`ping`/`tftp`/`nfs` 等命令、`NetLoop()` 调用 `eth_init()`（[net/eth-uclass.c](net/eth-uclass.c)）的时候：

```c
int eth_init(void)
{
    struct udevice *current = eth_get_dev();
    ...
    if (device_active(current)) {
        ret = eth_get_ops(current)->start(current);  /* 即 fecmxc_init() */
        ...
    }
}
```

`fecmxc_init()`（对应 `.start = fecmxc_init`）与 2016 legacy 版的 `fec_init()` 逻辑完全一致，只是用 `struct udevice *dev` 代替了 `struct eth_device *dev`：

```c
static int fecmxc_init(struct udevice *dev)
{
    struct fec_priv *fec = dev_get_priv(dev);
    ...
    fecmxc_set_hwaddr(dev);              /* 把最终 MAC 写进 PADDR1/PADDR2 */
    fec_tbd_init(fec);
    fec_rbd_init(fec, FEC_RBD_NUM, FEC_MAX_PKT_SIZE);
    fec_reg_setup(fec);

    if (fec->xcv_type != SEVENWIRE)
        fec_mii_setspeed(fec->bus->priv);

    writel(0x00010020, &fec->eth->op_pause);
    writel(0x2, &fec->eth->x_wmrk);
    writel(0x00000000, &fec->eth->gaddr1);
    writel(0x00000000, &fec->eth->gaddr2);

    writel(FEC_MAX_PKT_SIZE, &fec->eth->emrbr);
    writel((uint32_t)fec->tbd_base, &fec->eth->etdsr);   /* 告诉 DMA 发送描述符基址 */
    writel((uint32_t)fec->rbd_base, &fec->eth->erdsr);   /* 告诉 DMA 接收描述符基址 */

    fec_open(dev);
    return 0;
}
```

`fec_open()` 同样与 2016 版完全一致：打开 `ECNTRL_ETHER_EN`，调用 `phy_startup(fec->phydev)` 等待并解析 PHY 链路状态，按 `FEC_QUIRK_ENET_MAC` 调整 `ECNTRL_SPEED`/`R_CNTRL_RMII_10T`，最后 `fec_rx_task_enable()` 打开接收 DMA：

```c
#ifdef CONFIG_PHYLIB
    {
        int ret = phy_startup(fec->phydev);
        if (ret) {
            printf("Could not initialize PHY %s\n", fec->phydev->dev->name);
            return ret;
        }
        speed = fec->phydev->speed;
    }
#endif
    ...
    fec_rx_task_enable(fec);
```

如果匹配到的是 Micrel 专用驱动，`phy_startup()` 里调用的就是该驱动的 `.startup`（读取 Micrel 专用状态寄存器解析速率/双工）；如果退回到通用驱动，则走标准 `genphy_update_link()` + `genphy_parse_link()`（循环读 `MII_BMSR`/`MII_LPA` 判断链路和协商结果）。

# 6 完整路径回顾

```text
initr_dm
  -> dm_scan_fdt(): fec1/fec2 status="okay"，按 compatible 匹配 fecmxc_gem 驱动并绑定
     (仅创建 udevice，不访问任何寄存器)

initr_net
  -> eth_initialize()
     -> uclass_first_device(UCLASS_ETH, &dev)  # 触发 fec1 的 probe
        -> fecmxc_ofdata_to_platdata(): 读 reg 得到寄存器基址；读 phy-mode 得到 RMII
        -> fecmxc_probe():
           -> fec_alloc_descs(): 预分配 TX/RX 描述符和缓冲区
           -> fec_get_miibus(CONFIG_FEC_MXC_MDIO_BASE=ENET2_BASE_ADDR): 建 MDIO 总线
           -> fec_phy_init(mask=1<<CONFIG_FEC_MXC_PHYADDR): 按 PHY ID 匹配驱动
              (原始版本这里不做任何 GPIO 复位)
           -> ECNTRL_RESET: 软复位 FEC 控制器
           -> fec_reg_setup(): R_CNTRL 按 RMII 配置
     -> uclass_next_device(&dev)  # 触发 fec2 的 probe，过程相同
     -> 对每个探测成功的设备: eth_write_hwaddr() (必要时先 fecmxc_read_rom_hwaddr 读熔丝)

(首次执行 dhcp/ping/tftp/nfs 等命令时)
NetLoop() -> eth_init() -> eth_get_ops(dev)->start(dev)
  -> fecmxc_init():
     -> fecmxc_set_hwaddr(): 写 PADDR1/PADDR2
     -> fec_tbd_init()/fec_rbd_init(): 整理描述符环
     -> etdsr/erdsr: 把描述符环基址告诉 DMA
     -> fec_open():
        -> ECNTRL_ETHER_EN: 打开控制器
        -> phy_startup(): 等待自动协商完成，读出 link/speed/duplex
        -> 按协商结果调整 ECNTRL_SPEED / R_CNTRL_RMII_10T
        -> fec_rx_task_enable(): 接收 DMA 正式开始工作
```

# 7 与 2016 legacy 版本的关键差异小结

| 维度 | 2016（uboot-2016.03） | 2017（本仓库，原始版本） |
| --- | --- | --- |
| 驱动模型 | 传统平台数据，`board_eth_init()` 手写调用链 | Driver Model，设备树绑定 + `.ofdata_to_platdata`/`.probe` |
| 网卡发现方式 | `CONFIG_FEC_ENET_DEV` 只初始化一个 FEC | 设备树里 `status="okay"` 的 `fec1`/`fec2` 都会被探测 |
| 引脚复用 | C 代码里的 `iomux_v3_cfg_t` 数组 + `imx_iomux_v3_setup_multiple_pads()` | 设备树 `pinctrl_enet1`/`pinctrl_enet2` + pinctrl 驱动自动应用 |
| PHY 复位 | `setup_iomux_fec()` 里用 GPIO 显式拉低/拉高复位 | 原始版本完全没有实现（`fecmxc_ofdata_to_platdata()` 里只有 TODO 注释） |
| PHY 驱动 | `CONFIG_PHY_REALTEK` | `CONFIG_PHY_MICREL`（原始值） |
| MDIO 物理承载 | 固定通过 FEC2 寄存器（`CONFIG_FEC_MXC_MDIO_BASE`） | 同样固定通过 FEC2（与 2016 版一致） |
| PHY 地址 | fec1(dev0)→0x2，fec2(dev1)→0x1，取决于 `CONFIG_FEC_ENET_DEV` 分支 | 设备树 `ethphy0`(reg=2)/`ethphy1`(reg=1) 分别配给 fec1/fec2；但 `fec_phy_init()` 里的 `mask` 仍固定用同一个 `CONFIG_FEC_MXC_PHYADDR` |
| MAC 地址来源 | OCOTP 熔丝 `bank4`，逻辑相同 | OCOTP 熔丝 `bank4`，逻辑相同 |
| FEC 寄存器操作层 | `fec_reg_setup`/`fec_mdio_*`/`fec_alloc_descs` 等 | 同一份代码，逻辑完全相同 |

可以看到，两份代码在“FEC 硬件寄存器怎么被驱动”这一层几乎没有区别，真正的差异集中在“谁负责把 PHY 从硬件复位状态里拉出来”和“PHY 驱动选型是否匹配板上芯片”这两点上——这正是第 8 章要解决的问题。

# 8 如何把 2016 版能跑通的以太网配置搬到 2017 版

已知条件：硬件完全相同（两颗 RTL8211 系列 PHY，NRST 分别接在 `GPIO5_IO07`、`GPIO5_IO08`，MDIO/MDC 只走 FEC2），2016 legacy 版按下列组合已验证可以正常工作：

```text
CONFIG_PHY_REALTEK
ENET1_RESET = IMX_GPIO_NR(5, 7)
ENET2_RESET = IMX_GPIO_NR(5, 8)
PHY 复位序列：拉高 -> 拉低(进复位) -> 延时20ms -> 拉高(释放复位) -> 再延时150ms
```

要在 2017 DM/DT 版本上复现同样的效果，需要按以下顺序改动：

## 8.1 第一步：确认并解除 GPIO5_IO07/IO08 的引脚冲突

原始 2017 板级 dts 里，`pinctrl_spi4` 分组把这两个引脚配置成了 SPI 功能，并被 `spi-gpio` 节点的 `cs-gpios`、`pinctrl-assert-gpios` 占用：

```dts
pinctrl_spi4: spi4grp {
    fsl,pins = <
        MX6ULL_PAD_BOOT_MODE0__GPIO5_IO10        0x70a1
        MX6ULL_PAD_BOOT_MODE1__GPIO5_IO11        0x70a1
        MX6ULL_PAD_SNVS_TAMPER7__GPIO5_IO07      0x70a1   /* 与 ENET1 复位脚重叠 */
        MX6ULL_PAD_SNVS_TAMPER8__GPIO5_IO08      0x80000000 /* 与 ENET2 复位脚重叠 */
    >;
};
```

必须先把这两行从 `pinctrl_spi4` 里删掉，并去掉 `spi-gpio` 节点上占用同一 GPIO 的 `cs-gpios`/`pinctrl-assert-gpios` 属性（或者把 SPI 那边改配到板上确实空闲的其它引脚）。如果不解决这个冲突，即使后面加上了 PHY 复位代码，这两个引脚在系统上电阶段仍可能先被 SPI 驱动复用成别的功能，复位电平/时序就不可控。

## 8.2 第二步：为两个 PHY 复位脚新增专用 pinctrl 组

```dts
pinctrl_enet1_reset: enet1resetgrp {
    fsl,pins = <
        /* used for enet1 reset */
        MX6ULL_PAD_SNVS_TAMPER7__GPIO5_IO07 0x10B0
    >;
};

pinctrl_enet2_reset: enet2resetgrp {
    fsl,pins = <
        /* used for enet2 reset */
        MX6ULL_PAD_SNVS_TAMPER8__GPIO5_IO08 0x10B0
    >;
};
```

`0x10B0` 是普通 GPIO 输出场景常用的 PAD 配置（无内部上下拉干扰、适度驱动能力），与之前作为 SPI 功能时的 `0x70a1`/`0x80000000` 不同，需要按“这两个引脚现在是纯 GPIO”的用途重新选取。

## 8.3 第三步：在 &fec1/&fec2 节点声明复位 GPIO 并引用新 pinctrl 组

```dts
&fec1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_enet1
                 &pinctrl_enet1_reset>;
    phy-mode = "rmii";
    phy-handle = <&ethphy0>;
    phy-reset-gpios = <&gpio5 7 GPIO_ACTIVE_LOW>;
    phy-reset-duration = <200>;
    status = "okay";
};

&fec2 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_enet2
                 &pinctrl_enet2_reset>;
    phy-mode = "rmii";
    phy-handle = <&ethphy1>;
    phy-reset-gpios = <&gpio5 8 GPIO_ACTIVE_LOW>;
    phy-reset-duration = <200>;
    status = "okay";
    ...
};
```

`phy-reset-gpios` 是 Linux/U-Boot 里描述 PHY 复位脚的标准属性名，`GPIO_ACTIVE_LOW` 表示“有效电平是低”，即“把这个 GPIO 驱动为低电平”对应 PHY 处于复位状态。`phy-reset-duration` 单位是毫秒，表示释放复位后需要额外等待的稳定时间。

## 8.4 第四步：让驱动认识 `phy_reset_gpio`（fec_mxc.h）

```c
#include <asm-generic/gpio.h>

struct fec_priv {
    ...
#ifdef CONFIG_DM_ETH
    u32 interface;
    struct gpio_desc phy_reset_gpio;   /* 新增：保存从 DT 解析出的复位 GPIO 描述符 */
#endif
};
```

## 8.5 第五步：在 fecmxc_ofdata_to_platdata 里解析 phy-reset-gpios

```c
static int fecmxc_ofdata_to_platdata(struct udevice *dev)
{
    ...
    int ret;

    ...
    ret = gpio_request_by_name(dev, "phy-reset-gpios", 0,
                               &priv->phy_reset_gpio, GPIOD_IS_OUT);
    if (ret && ret != -ENOENT) {
        printf("%s: PHY reset GPIO request failed: %d\n", dev->name, ret);
        return ret;
    }

    return 0;
}
```

`gpio_request_by_name()` 会按属性名从设备树里查找 `phy-reset-gpios`，如果节点根本没写这个属性就返回 `-ENOENT`（这里选择忽略、不当成错误，兼容没有复位脚的板子/网口）；如果写了但请求失败（比如引脚被别的驱动占用——正是 8.1 节要先解决的冲突）才真正报错。

## 8.6 第六步：在 fecmxc_probe 里、探测 PHY 之前先做复位

```c
priv->xcv_type = CONFIG_FEC_XCV_TYPE;
priv->interface = pdata->phy_interface;

if (dm_gpio_is_valid(&priv->phy_reset_gpio)) {
    ret = dm_gpio_set_value(&priv->phy_reset_gpio, 1);  /* 逻辑“有效”=进入复位，因 ACTIVE_LOW 对应引脚拉低 */
    if (ret)
        goto err_phy;
    mdelay(30);
    ret = dm_gpio_set_value(&priv->phy_reset_gpio, 0);  /* 逻辑“无效”=释放复位，对应引脚拉高 */
    if (ret)
        goto err_phy;
    mdelay(200);                                        /* 对应 dts 里的 phy-reset-duration */
}

ret = fec_phy_init(priv, dev);   /* 复位释放之后才开始 MDIO 探测 */
if (ret)
    goto err_phy;
```

`dm_gpio_set_value()` 操作的是“逻辑值”：由于 `phy-reset-gpios` 在设备树里带了 `GPIO_ACTIVE_LOW` 标志，传入 `1` 表示让这个信号进入“有效”状态，对应实际引脚电平是低（PHY 处于复位）；传入 `0` 表示让信号变为“无效”，对应引脚变高（复位释放）。这与 2016 legacy 版直接操作物理电平（先拉高、再拉低进复位、再拉高释放）在效果上是等价的，只是 DM GPIO API 把极性通过设备树属性抽象掉了，代码里只需要关心“有效/无效”而不用关心具体电平方向。

**执行顺序是这一步的核心**：必须先完成“进入复位 → 保持一段时间 → 释放复位 → 等待稳定”，再调用 `fec_phy_init()` 去做 MDIO 探测。如果顺序反过来（像原始代码那样直接探测），当 PHY 上电后默认处于复位状态、且没有外部电阻把它自动拉出复位时，MDIO 读到的 PHY ID 会是全 1（`0x1fffffff`），`fec_phy_init()` 直接返回 `-ENODEV`，网口探测失败。

## 8.7 第七步：错误路径和 remove 路径记得释放 GPIO

```c
err_timeout:
    free(priv->phydev);
err_phy:
    dm_gpio_free(dev, &priv->phy_reset_gpio);
    mdio_unregister(bus);
    free(bus);
```

```c
static int fecmxc_remove(struct udevice *dev)
{
    struct fec_priv *priv = dev_get_priv(dev);

    dm_gpio_free(dev, &priv->phy_reset_gpio);
    free(priv->phydev);
    fec_free_descs(priv);
    mdio_unregister(priv->bus);
    ...
}
```

这一步不影响功能是否能跑通，但是良好的资源管理习惯：请求过的 GPIO 描述符在探测失败或设备被移除时应当释放，避免重复 `probe` 时报“GPIO 已被占用”之类的错误。

## 8.8 第八步：把 PHY 驱动换成实际焊接的型号

```c
#define CONFIG_PHYLIB
#define CONFIG_PHY_REALTEK          /* 原始是 CONFIG_PHY_MICREL，需要改成实际芯片对应的驱动 */
#define CONFIG_FEC_MXC_MDIO_BASE ENET2_BASE_ADDR
```

这一步单独拿出来，是因为即使前面的 GPIO 复位全部正确，如果 PHY 驱动选型和板上实际芯片不匹配，`get_phy_driver()` 仍然只能退回通用 `genphy_driver`：能完成最基础的自动协商，但享受不到厂商专用寄存器带来的更快速、更准确的链路状态解析（参考同一驱动源码里 Realtek 部分的页选择寄存器机制）。是否必须换成 `CONFIG_PHY_REALTEK`，取决于板上两颗 PHY 芯片的真实型号——2016 legacy 版本已经用 `CONFIG_PHY_REALTEK` 验证过可以工作，这是最直接的证据来源。

## 8.9 第九步（可选）：双 FEC 场景下 PHY 地址的精确匹配

第 4.2.3 节已经指出，`fec_phy_init()` 里的 `mask = 1 << CONFIG_FEC_MXC_PHYADDR` 对两个 FEC 实例用的是同一个编译期常量，只对其中一个网口是准确的。如果只使用 `CONFIG_FEC_ENET_DEV` 对应的那一个网口，这一步可以不用改；但如果像本板一样两个网口都要用（`ethphy0`@2 给 fec1、`ethphy1`@1 给 fec2），更稳妥的做法是让 `mask` 改为从设备树 `phy-handle` 指向的 PHY 节点的 `reg` 属性读取，而不是继续依赖这个全局宏——这样 `fec_phy_init()` 才能对 `fec1`、`fec2` 分别用正确的 PHY 地址去做 MDIO 探测，不会出现某一路探测到错误地址、或者两路探测到同一个地址的情况。

## 8.10 完整改动顺序小结

```text
1. 从 pinctrl_spi4 及 spi-gpio 节点移除对 GPIO5_IO07/IO08 的占用
2. 新增 pinctrl_enet1_reset / pinctrl_enet2_reset 两个纯 GPIO pinctrl 组
3. &fec1/&fec2 增加 phy-reset-gpios、phy-reset-duration，pinctrl-0 引用新增的 reset 组
4. fec_mxc.h: struct fec_priv 新增 phy_reset_gpio 字段，引入 <asm-generic/gpio.h>
5. fec_mxc.c: fecmxc_ofdata_to_platdata() 用 gpio_request_by_name() 解析 phy-reset-gpios
6. fec_mxc.c: fecmxc_probe() 在 fec_phy_init() 之前，先按 30ms 复位 + 200ms 稳定的时序切换 GPIO
7. fec_mxc.c: 出错路径与 fecmxc_remove() 里 dm_gpio_free() 释放该 GPIO
8. include/configs/mx6ull_alientek_emmc.h: CONFIG_PHY_MICREL 改为 CONFIG_PHY_REALTEK（或实际芯片对应驱动）
9.（可选）若两个 FEC 都要用，PHY 地址匹配从依赖全局 CONFIG_FEC_MXC_PHYADDR 改为按每个设备的 phy-handle 单独确定
```

按这个顺序改完后，2017 DM/DT 版本在同一块硬件上的行为就能对齐 2016 legacy 版本已验证工作的效果：上电后先释放两颗 PHY 的硬件复位，再用正确的驱动和地址完成 MDIO 探测、自动协商，最终两个网口都能进入可收发状态。
