# 1 i.MX6ULL U-Boot 从 initr_dm 到 eMMC 环境加载

本文只沿本仓库 Alientek eMMC 目标的真实执行顺序分析 MMC。起点是重定位后的 `initr_dm()`，终点是 `initr_env()` 通过 `mmc_init()` 初始化 eMMC，并读取其中的环境变量。

分析对象是 `mx6ull_alientek_emmc_defconfig` 生成的构建配置、[common/board_r.c](common/board_r.c)、[drivers/core/root.c](drivers/core/root.c)、[drivers/core/device.c](drivers/core/device.c)、[drivers/mmc/fsl_esdhc.c](drivers/mmc/fsl_esdhc.c)、[drivers/mmc/mmc.c](drivers/mmc/mmc.c) 与 [common/env_mmc.c](common/env_mmc.c)。

本文的主线只有一条：

```text
initr_dm()
  -> 绑定 usdhc2 为 UCLASS_MMC 设备，尚未初始化硬件
initr_mmc()
  -> device_probe(usdhc2)
  -> 配置 USDHC2 引脚
  -> fsl_esdhc_probe() 创建 MMC 主机对象
initr_env()
  -> find_mmc_device(1)
  -> mmc_init()
  -> CMD0 / CMD1 / CMD2 / CMD3 / CMD9 / CMD7 / CMD8 / CMD6
  -> 从 eMMC 用户区读取环境块
  -> CRC 校验并导入环境变量
```

# 2 先确定本构建会走哪些分支

以下配置决定本文的控制流：

| 配置 | 当前状态 | 本文中的实际效果 |
| --- | --- | --- |
| `CONFIG_DM` | 启用 | 使用 Driver Model，USDHC2 是 `udevice`。 |
| `CONFIG_OF_CONTROL` | 启用 | 从控制 FDT 扫描并绑定 USDHC2。 |
| `CONFIG_OF_PLATDATA` | 未启用 | 走 `dm_scan_fdt()`，不走 platdata 绑定路径。 |
| `CONFIG_DM_MMC` | 启用 | `mmc_initialize()` 通过 `UCLASS_MMC` 逐个 probe MMC 主机。 |
| `CONFIG_DM_MMC_OPS` | 未启用 | MMC 核心调用 `mmc->cfg->ops->send_cmd/set_ios/init`。 |
| `CONFIG_PINCTRL_FULL` / `CONFIG_PINCTRL_IMX6` | 启用 | `device_probe()` 自动选择 USDHC2 的 `pinctrl-0`。 |
| `CONFIG_FSL_ESDHC` / `CONFIG_FSL_USDHC` | 启用 | USDHC2 使用 `fsl_esdhc` 驱动。 |
| `CONFIG_ENV_IS_IN_MMC` | 启用 | `env_relocate_spec()` 由 `common/env_mmc.c` 提供。 |
| `CONFIG_SYS_MMC_ENV_DEV` | `1` | 环境设备是 `mmc1`，即 `usdhc2` eMMC。 |
| `CONFIG_SYS_MMC_ENV_PART` | `0` | 环境位于 eMMC user area。 |
| `CONFIG_ENV_OFFSET` | `0xE0000` | 环境数据起始字节偏移。 |
| `CONFIG_ENV_SIZE` | `0x2000` | 环境镜像长度为 8 KiB。 |
| `CONFIG_ENV_OFFSET_REDUND` | 未启用 | 只读取一份环境，不选择冗余副本。 |

设备树别名决定控制器编号：

```dts
aliases {
    mmc0 = &usdhc1;  /* SD 卡槽 */
    mmc1 = &usdhc2;  /* 板载 eMMC */
};
```

所以本文所说的 eMMC 主机始终是 `usdhc2`、`dev->seq=1`、环境设备号 1。

# 3 第一步：initr_dm 重新建立设备模型

## 3.1 init_sequence_r 中的真实顺序

`init_sequence_r[]` 的关键片段是：

```c
#ifdef CONFIG_DM
    initr_dm,
#endif
    ...
#ifdef CONFIG_GENERIC_MMC
    initr_mmc,
#endif
    initr_env,
```

这定义了三个边界：

1. `initr_dm()` 先让设备树节点变成 Driver Model 对象；
2. `initr_mmc()` 再让 USDHC 控制器真正执行 `probe`；
3. `initr_env()` 最后才因读取环境而初始化 eMMC 卡协议。

不能把三者混为同一个“MMC 初始化”。`initr_dm()` 没有读写 USDHC 寄存器，也没有发送 CMD；`initr_mmc()` 初始化的是**主机控制器**；`initr_env()` 触发的是**eMMC 卡**的协议初始化。

## 3.2 逐句分析 initr_dm

```c
static int initr_dm(void)
{
    int ret;

    gd->dm_root_f = gd->dm_root;
    gd->dm_root = NULL;
#ifdef CONFIG_TIMER
    gd->timer = NULL;
#endif
    ret = dm_init_and_scan(false);
    if (ret)
        return ret;
    return 0;
}
```

逐句效果如下：

- `gd->dm_root_f = gd->dm_root`：保存 relocation 前在 SRAM/早期阶段使用的精简 DM 根。
- `gd->dm_root = NULL`：告诉 DM 核心当前没有可用根设备，准备在 DDR 中重新建立完整设备树模型。
- `gd->timer = NULL`：本配置若启用 DM timer，需要丢弃前期设备对象对应的指针。
- `dm_init_and_scan(false)`：初始化新 root，并扫描全部 enabled FDT 节点。参数 `false` 表示不是 pre-relocation 限制扫描。

`initr_dm()` 执行结束时，`usdhc2` 已经在内存中有一个 `struct udevice`，但还只是被绑定，尚未激活：

```text
usdhc2 udevice
  driver       = fsl_esdhc
  uclass       = UCLASS_MMC
  of_offset    = usdhc2 的 FDT 节点
  req_seq      = 1
  seq          = -1 或尚未最终解析
  flags        = DM_FLAG_BOUND
  priv         = NULL
  uclass_priv  = NULL
```

此刻没有 `struct mmc`，因此也没有 OCR、CID、CSD、容量或卡时钟状态。

## 3.3 dm_init_and_scan 如何走到 usdhc2

调用顺序为：

```mermaid
graph LR
    A["initr_dm"] --> B["dm_init_and_scan(false)"]
    B --> C["dm_init: 创建并 probe root"]
    B --> D["dm_scan_platdata: 本构建不负责 FDT 设备"]
    B --> E["dm_scan_fdt"]
    E --> F["dm_scan_fdt_node(root)"]
    F --> G["绑定 soc/simple-bus"]
    G --> H["simple_bus post_bind"]
    H --> I["dm_scan_fdt_dev(soc)"]
    I --> J["绑定 usdhc1/usdhc2"]
```

`dm_scan_fdt_node()` 对每个子节点执行两个过滤：

```c
if (pre_reloc_only &&
    !fdt_getprop(blob, offset, "u-boot,dm-pre-reloc", NULL))
    continue;
if (!fdtdec_get_is_enabled(blob, offset))
    continue;
err = lists_bind_fdt(parent, blob, offset, NULL);
```

当前 `pre_reloc_only=false`，第一个过滤无效；第二个过滤要求节点状态不是 disabled。公共 `imx6ull.dtsi` 先把 `usdhc2` 写为 `status = "disabled"`，板级 [arch/arm/dts/imx6ull-alientek-emmc.dts](arch/arm/dts/imx6ull-alientek-emmc.dts) 覆盖为：

```dts
&usdhc2 {
    pinctrl-names = "default", "state_100mhz", "state_200mhz";
    pinctrl-0 = <&pinctrl_usdhc2_8bit>;
    pinctrl-1 = <&pinctrl_usdhc2_8bit_100mhz>;
    pinctrl-2 = <&pinctrl_usdhc2_8bit_200mhz>;
    bus-width = <8>;
    non-removable;
    no-1-8-v;
    status = "okay";
};
```

因此 `lists_bind_fdt()` 读取 `compatible = "fsl,imx6ul-usdhc"`，匹配：

```c
U_BOOT_DRIVER(fsl_esdhc) = {
    .name = "fsl-esdhc-mmc",
    .id = UCLASS_MMC,
    .of_match = fsl_esdhc_ids,
    .probe = fsl_esdhc_probe,
    .priv_auto_alloc_size = sizeof(struct fsl_esdhc_priv),
};
```

注意：此处仅保存 `.probe` 函数指针，**并没有调用** `fsl_esdhc_probe()`。

# 4 第二步：initr_mmc probe USDHC2 主机控制器

## 4.1 mmc_initialize 按别名顺序请求设备

`initr_mmc()` 很短：

```c
static int initr_mmc(void)
{
    puts("MMC:   ");
    mmc_initialize(gd->bd);
    return 0;
}
```

本构建进入 `mmc_initialize()` 的 `CONFIG_DM_MMC` 分支：

```c
for (i = 0; ; i++) {
    ret = uclass_get_device_by_seq(UCLASS_MMC, i, &dev);
    if (ret == -ENODEV)
        break;
}
uclass_foreach_dev(dev, uc)
    device_probe(dev);
```

第一次 `i=0` 请求 `mmc0/usdhc1`，第二次 `i=1` 请求 `mmc1/usdhc2`。`UCLASS_MMC` 启用了 `DM_UC_FLAG_SEQ_ALIAS`，所以 `uclass_resolve_seq()` 将绑定时从 `/aliases` 得到的 `req_seq=1` 固化为 `dev->seq=1`。

`dev->seq=1` 同时决定两件事：

- 后续 `mxc_get_clock(MXC_ESDHC_CLK + 1)` 读取 USDHC2 时钟；
- `find_mmc_device(1)` 能取得本设备，用于读取环境变量。

## 4.2 device_probe 的顺序比 fsl_esdhc_probe 更早

对 `usdhc2` 调用 `device_probe()` 时，DM 核心先做通用准备：

```c
if (drv->priv_auto_alloc_size && !dev->priv)
    dev->priv = calloc(1, sizeof(struct fsl_esdhc_priv));

size = dev->uclass->uc_drv->per_device_auto_alloc_size;
if (size && !dev->uclass_priv)
    dev->uclass_priv = calloc(1, sizeof(struct mmc_uclass_priv));

ret = device_probe(dev->parent);
seq = uclass_resolve_seq(dev);
dev->seq = seq;
dev->flags |= DM_FLAG_ACTIVATED;
pinctrl_select_state(dev, "default");
...
ret = drv->probe(dev);
```

关键对象在进入 `fsl_esdhc_probe()` 前已经分配好：

```text
usdhc2->priv
  -> struct fsl_esdhc_priv

usdhc2->uclass_priv
  -> struct mmc_uclass_priv
  -> 初始 mmc 指针为 NULL
```

`device_probe()` 接着调用 `pinctrl_select_state(usdhc2, "default")`。这一步在 FSL 驱动 `.probe` 之前，因此硬件控制器开始工作之前，引脚已从 NAND 功能切换到 USDHC2。

## 4.3 pinctrl default 如何配置十根 eMMC 信号

`pinctrl-0 = <&pinctrl_usdhc2_8bit>` 指向的 `fsl,pins` 含十个六元组：

```text
mux_reg, conf_reg, input_reg, mux_mode, input_val, config_val
```

`imx_pinctrl_set_state()` 对每个引脚按同样顺序执行：

```c
writel(mux_mode,   iomuxc_base + mux_reg);
writel(input_val,  iomuxc_base + input_reg);
writel(config_val, iomuxc_base + conf_reg);
```

IOMUXC 基址是 `0x020E0000`。USDHC2 默认状态的十个实际写入如下：

| 信号 | 原始 PAD | MUX 寄存器/值 | 输入选择寄存器/值 | PAD 寄存器/值 |
| --- | --- | --- | --- | --- |
| CLK | `NAND_RE_B` | `0x020E0178 / 1` | `0x020E0670 / 2` | `0x020E0404 / 0x10069` |
| CMD | `NAND_WE_B` | `0x020E017C / 1` | `0x020E0678 / 2` | `0x020E0408 / 0x17059` |
| DATA0 | `NAND_DATA00` | `0x020E0180 / 1` | `0x020E067C / 2` | `0x020E040C / 0x17059` |
| DATA1 | `NAND_DATA01` | `0x020E0184 / 1` | `0x020E0680 / 2` | `0x020E0410 / 0x17059` |
| DATA2 | `NAND_DATA02` | `0x020E0188 / 1` | `0x020E0684 / 1` | `0x020E0414 / 0x17059` |
| DATA3 | `NAND_DATA03` | `0x020E018C / 1` | `0x020E0688 / 2` | `0x020E0418 / 0x17059` |
| DATA4 | `NAND_DATA04` | `0x020E0190 / 1` | `0x020E068C / 1` | `0x020E041C / 0x17059` |
| DATA5 | `NAND_DATA05` | `0x020E0194 / 1` | `0x020E0690 / 1` | `0x020E0420 / 0x17059` |
| DATA6 | `NAND_DATA06` | `0x020E0198 / 1` | `0x020E0694 / 1` | `0x020E0424 / 0x17059` |
| DATA7 | `NAND_DATA07` | `0x020E019C / 1` | `0x020E0698 / 1` | `0x020E0428 / 0x17059` |

`mux_mode=1` 选择 USDHC2 功能。`input_val` 是 daisy chain 输入选择，不能省略；它让 USDHC2 输入逻辑选择正确的物理 PAD。`0x17059` 比 `0x10069` 多出 CMD/DATA 所需的内部上拉相关配置；CLK 不使用该上拉组合。

设备树虽然还有 `state_100mhz` 与 `state_200mhz`，但当前 `fsl_esdhc.c` 没有调用 `pinctrl_select_state(dev, "state_100mhz")` 或 `pinctrl_select_state(dev, "state_200mhz")`。所以自动生效的是 `default`，即 `pinctrl-0`。

## 4.4 fsl_esdhc_probe：读取设备树并创建 struct mmc

完成 pinctrl 后才进入：

```c
static int fsl_esdhc_probe(struct udevice *dev)
{
    struct mmc_uclass_priv *upriv = dev_get_uclass_priv(dev);
    struct fsl_esdhc_priv *priv = dev_get_priv(dev);
    ...
}
```

`priv` 是前一节由 DM 分配的 `struct fsl_esdhc_priv`，内容会逐步填充：

```c
struct fsl_esdhc_priv {
    struct fsl_esdhc *esdhc_regs;
    unsigned int sdhc_clk;
    unsigned int bus_width;
    struct mmc_config cfg;
    struct mmc *mmc;
    struct udevice *dev;
    int non_removable;
    int wp_enable;
    int vs18_enable;
    struct gpio_desc cd_gpio;
    struct gpio_desc wp_gpio;
};
```

首先获取寄存器基址：

```c
addr = dev_get_addr(dev);
if (addr == FDT_ADDR_T_NONE)
    return -EINVAL;
priv->esdhc_regs = (struct fsl_esdhc *)addr;
```

`dev_get_addr()` 在本构建中读取设备树：

```dts
reg = <0x02194000 0x4000>;
```

并通过 `fdt_translate_address()` 沿父总线的 `ranges` 翻译地址。`soc` 地址空间与 CPU 物理地址空间一致，故结果仍为 `0x02194000`；大小为 `0x4000`。此后：

```text
priv->esdhc_regs = 0x02194000
&regs->cmdarg    = 0x02194008
&regs->xfertyp   = 0x0219400C
&regs->cmdrsp0   = 0x02194010
&regs->irqstat   = 0x02194030
&regs->proctl    = 0x02194028
&regs->sysctl    = 0x0219402C
&regs->mixctrl   = 0x02194048
```

驱动接着读取本节点的属性：

```c
val = fdtdec_get_int(fdt, node, "bus-width", -1);
if (val == 8)
    priv->bus_width = 8;

if (fdt_get_property(fdt, node, "non-removable", NULL))
    priv->non_removable = 1;
```

本板得到 `bus_width=8`、`non_removable=1`。后者使 `esdhc_getcd()` 直接返回 1，不依赖可移除 SD 卡的 CD GPIO。

# 5 第三步：USDHC 时钟如何得到并如何设置

## 5.1 先区分三种“USDHC 时钟”和两条总线关系

讨论 MMC 时钟时，不能把 CPU 访问寄存器的总线、USDHC 模块的功能时钟和最终输出给 eMMC 的 `SDCLK` 当作同一个时钟。本板 `usdhc2` 的设备树已经把模块需要的时钟命名为：

```dts
clocks = <&clks IMX6UL_CLK_USDHC2>,
         <&clks IMX6UL_CLK_USDHC2>,
         <&clks IMX6UL_CLK_USDHC2>;
clock-names = "ipg", "ahb", "per";
```

它们对应的硬件职责如下：

| 名称 | 时钟域/总线关系 | USDHC2 中的用途 | 是否等于 eMMC CLK 引脚频率 |
| --- | --- | --- | --- |
| `ipg` | i.MX6ULL 的 IPG 外设寄存器访问域 | CPU 通过 `readl/writel` 访问 USDHC 状态、命令、控制寄存器。 | 否。 |
| `ahb` | AHB 互连/主机数据访问域 | 支撑 USDHC 与内存/DMA 数据路径的总线侧访问。 | 否。 |
| `per` | USDHC 功能时钟根 | 进入 USDHC 的高频功能时钟，驱动代码中的 `priv->sdhc_clk` 对应这一层。 | 否，仍需 USDHC 内部分频。 |
| `SDCLK` | USDHC 输出到 eMMC 的 CLK PAD | 实际在板级 CLK 线上传输命令和数据的时钟。 | 是。 |

从地址映射角度看，USDHC2 的控制寄存器位于 AIPS2 外设区：

```text
AIPS2 地址空间: 0x02100000 ~ 0x021FFFFF
AIPS2_OFF_BASE : 0x02180000
USDHC2         : AIPS2_OFF_BASE + 0x14000 = 0x02194000
```

所以 CPU 写 `0x02194008` 的 `CMDARG`、写 `0x0219400C` 的 `XFERTYP` 是经 SoC 内部 AIPS2/IPG/AHB 外设访问路径完成的；这解释了 USDHC 在**哪条互连总线上被 CPU 访问**。但 eMMC 的 CLK/CMD/DATA 信号来自 USDHC 功能时钟树和 IOMUXC，不是由 AIPS2 地址总线直接产生。

当前 U-Boot `fsl_esdhc` 驱动没有使用通用 clock framework 去获取上述三个 FDT clock；它直接调用 `mxc_get_clock(MXC_ESDHC2_CLK)`。这些 FDT clock 名称仍然准确描述了硬件的 IPG/AHB/功能时钟关系，而本版本驱动以 i.MX6 专用 CCM 代码读取 `per` 层的频率。

## 5.2 i.MX6ULL USDHC2 的完整时钟树

USDHC2 从时钟源到引脚的路径如下：

```mermaid
graph LR
    X["24 MHz 外部晶振\nMXC_HCLK"] --> P["PLL2 / BUS PLL\n通常由 24 MHz 倍频"]
    P --> P0["PLL2 PFD0\nf = PLL2 x 18 / FRAC0"]
    P --> P2["PLL2 PFD2\nf = PLL2 x 18 / FRAC2"]
    P0 --> M["CCM CSCMR1\nUSDHC2_CLK_SEL"]
    P2 --> M
    M --> D["CCM CSCDR1\nUSDHC2_PODF + 1"]
    D --> G["CCM CCGR6\nUSDHC2 时钟门控"]
    G --> R["USDHC2 per/root clock\npriv->sdhc_clk"]
    R --> S["USDHC SYSCTL\nPRE_DIV x DIV"]
    S --> C["USDHC VENDORSPEC.CKEN\nSDCLK 输出使能"]
    C --> E["IOMUXC\nNAND_RE_B -> USDHC2_CLK"]
    E --> F["eMMC CLK 引脚"]
```

源码中的 `decode_pll(PLL_BUS, MXC_HCLK)` 给出 PLL2 的计算：

$$
f_{PLL2} = f_{osc} \times (20 + 2 \times DIV\_SELECT)
$$

其中 $f_{osc}=24\ \text{MHz}$。若运行时 `DIV_SELECT=1`，PLL2 即为常见的 $24\times22=528\ \text{MHz}$；实际值仍应以 ANATOP 的 PLL2 寄存器为准。

`mxc_get_pll_pfd(PLL_BUS, n)` 对 PLL2 PFD0/PFD2 的源码计算为：

$$
f_{PFDn} = \frac{f_{PLL2}\times18}{FRAC_n}
$$

例如 PLL2 为 528 MHz 时，若 `PFD0_FRAC=27`，则 PFD0 为 352 MHz；若 `PFD2_FRAC=24`，则 PFD2 为 396 MHz。这是常见配置举例，不是本板可在没有读寄存器时写死的结论。

CCM 再完成最后一层根时钟选择：

$$
f_{USDHC2-root} = \frac{f_{PLL2\_PFD0\ 或\ PLL2\_PFD2}}{USDHC2\_PODF+1}
$$

这一个 $f_{USDHC2-root}$ 才是后续 `priv->sdhc_clk`，也是 USDHC 内部分频器的输入。

## 5.3 CCM 根时钟：驱动读取，不在此处配置

`fsl_esdhc_probe()` 使用 `dev->seq=1`：

```c
init_clk_usdhc(dev->seq);
priv->sdhc_clk = mxc_get_clock(MXC_ESDHC_CLK + dev->seq);
```

在 i.MX6ULL 当前源码树中，`init_clk_usdhc()` 只有 `fsl_esdhc.c` 中的弱空实现，没有 i.MX6ULL 强实现覆盖。因此它不写任何寄存器。

`mxc_get_clock(MXC_ESDHC2_CLK)` 读取 CCM 当前状态：

```c
usdhc_podf = (cscdr1 & MXC_CCM_CSCDR1_USDHC2_PODF_MASK) >> 16;
clk_sel = cscmr1 & MXC_CCM_CSCMR1_USDHC2_CLK_SEL;
root_freq = clk_sel ? mxc_get_pll_pfd(PLL_BUS, 0) :
                      mxc_get_pll_pfd(PLL_BUS, 2);
return root_freq / (usdhc_podf + 1);
```

这表示：

$$
f_{USDHC2-root} = \frac{f_{PLL2\_PFD0\ 或\ PLL2\_PFD2}}{USDHC2\_PODF + 1}
$$

`CSCMR1` bit 17 选择 PFD0/PFD2；`CSCDR1` bit 18:16 记录后分频值。除此之外，`CCGR6` bit 5:4 是 USDHC2 的 CCM 时钟门控字段；该门控必须在更早阶段已允许模块得到时钟。当前树没有在 `initr_dm()`、`initr_mmc()` 或 `fsl_esdhc_probe()` 中写这些 CCM 字段。因此该根时钟、CCGR6 门控状态由更早的 ROM、SPL 或 SoC 启动阶段准备；本驱动只是读取根频率并记录为 `priv->sdhc_clk`。

精确 Hz 不能仅从 defconfig 推导，必须在实际板上读取 CCM/PLL 寄存器，或在 U-Boot 执行 `clocks` 查看 `USDHC2`。`clocks` 命令会调用 `do_mx6_showclocks()`，其最后几行直接打印 `mxc_get_clock(MXC_ESDHC2_CLK)` 的结果。这是源码事实，不应把常见频率误写为本板的固定值。

## 5.4 fsl_esdhc_init：复位主机、开内部时钟、创建 MMC 对象

有了 `priv->sdhc_clk` 后，驱动调用：

```c
ret = fsl_esdhc_init(priv);
...
upriv->mmc = priv->mmc;
priv->mmc->dev = dev;
```

核心动作是：

```c
esdhc_reset(regs);
esdhc_setbits32(&regs->vendorspec,
    VENDORSPEC_PEREN | VENDORSPEC_HCKEN |
    VENDORSPEC_IPGEN | VENDORSPEC_CKEN);

priv->cfg.name = "FSL_SDHC";
priv->cfg.ops = &esdhc_ops;
priv->cfg.f_min = 400000;
priv->cfg.f_max = min(priv->sdhc_clk, (u32)52000000);
priv->cfg.b_max = CONFIG_SYS_MMC_MAX_BLK_COUNT;
priv->mmc = mmc_create(&priv->cfg, priv);
```

含义依次为：

1. `esdhc_reset()` 设置 `SYSCTL.RSTA`，等待硬件清零该位，恢复 USDHC 控制器默认状态。
2. `VENDORSPEC_PEREN/HCKEN/IPGEN/CKEN` 打开 USDHC 内部的外设、AHB、IP 与卡时钟门控。这不是选择 CCM 根时钟，也不能替代 CCGR6；它是在 CCM 已为模块提供时钟的前提下，使根时钟进入 USDHC 内部并允许从 CLK 引脚输出。
3. `cfg.f_min=400000` 规定识别卡时的最低安全时钟为 400 kHz。
4. `cfg.f_max=min(sdhc_clk, 52 MHz)` 限制本驱动普通高速模式的上限。
5. `mmc_create()` 分配 `struct mmc`，并建立两条引用：

```text
priv->mmc -> struct mmc
mmc->cfg  -> &priv->cfg
mmc->priv -> priv
```

`mmc->priv` 看似是 `void *`，在这个驱动中实际就是 `struct fsl_esdhc_priv *`。所以通用 MMC 核心调用 `mmc_send_cmd()` 时，`esdhc_send_cmd()` 能由 `mmc->priv` 回到寄存器基址和时钟状态。

最后 `upriv->mmc = priv->mmc` 发布协议对象。随后 `find_mmc_device(1)` 才能找到 eMMC 对应的 `struct mmc`。

此时控制器已经可用，但 `mmc->has_init=0`：还没有识别 eMMC 卡，尚未发送 CMD0/CMD1。

# 6 第四步：initr_env 调用 mmc_init，开始初始化 eMMC 卡

## 6.1 initr_env 为什么此时才读 eMMC

早期 `env_init()` 只设置内建默认环境：

```c
gd->env_addr = (ulong)&default_environment[0];
gd->env_valid = 1;
```

它没有访问 eMMC。重定位后 `initr_env()` 才执行：

```c
static int initr_env(void)
{
    if (should_load_env())
        env_relocate();
    else
        set_default_env(NULL);
    return 0;
}
```

本配置启用 `CONFIG_OF_CONTROL`，`should_load_env()` 读取控制 FDT 的 `load-environment` 属性，属性缺失时默认允许加载。因此进入：

```text
initr_env
  -> env_relocate
  -> env_relocate_spec [common/env_mmc.c]
```

环境后端的实际非冗余分支为：

```c
int dev = mmc_get_env_dev();
mmc = find_mmc_device(dev);
errmsg = init_mmc_for_env(mmc);
...
read_env(mmc, CONFIG_ENV_SIZE, offset, buf);
env_import(buf, 1);
```

`mmc_get_env_dev()` 返回 `CONFIG_SYS_MMC_ENV_DEV=1`，故 `find_mmc_device(1)` 得到前一阶段 `usdhc2` 发布的 `struct mmc`。

## 6.2 init_mmc_for_env 第一次调用 mmc_init

```c
static const char *init_mmc_for_env(struct mmc *mmc)
{
    if (!mmc)
        return "!No MMC card found";
    if (mmc_init(mmc))
        return "!MMC init failed";
    if (mmc_set_env_part(mmc))
        return "!MMC partition switch failed";
    return NULL;
}
```

第一项确保 `mmc1` 的控制器 probe 成功；第二项才真正与 eMMC 卡通信。`mmc_init()` 的骨架是：

```c
if (mmc->has_init)
    return 0;
if (!mmc->init_in_progress)
    err = mmc_start_init(mmc);
if (!err)
    err = mmc_complete_init(mmc);
```

首次启动时 `has_init=0`、`init_in_progress=0`，所以先执行 `mmc_start_init()`。

# 7 第五步：mmc_start_init 复位、识别 eMMC、完成上电协商

## 7.1 设置初始总线宽度和 400 kHz 时钟

`mmc_start_init()` 先检查：

```c
no_card = mmc_getcd(mmc) == 0;
```

对本板，`priv->non_removable=1`，所以 `esdhc_getcd()` 直接返回 1，eMMC 被认为始终存在。

随后进入主机初始化：

```c
err = mmc->cfg->ops->init(mmc); /* esdhc_init */
mmc->ddr_mode = 0;
mmc_set_bus_width(mmc, 1);
mmc_set_clock(mmc, 1);
```

`esdhc_init()` 再次设置 `SYSCTL.RSTA` 复位控制器，并调用 `mmc_set_clock(mmc, 400000)`。随后 `mmc_set_bus_width(mmc, 1)` 清除 `PROCTL` 的 4-bit/8-bit 位；`mmc_set_clock(mmc, 1)` 会被 `f_min=400000` 钳制为 400 kHz。

`esdhc_set_ios()` 调用 `set_sysctl()`，搜索 `pre_div` 与 `div`，满足：

$$
f_{card} = \frac{priv->sdhc\_clk}{pre\_div \times div} \le 400000
$$

再把分频编码写入 USDHC `SYSCTL`。识别阶段强制使用 1-bit、低速时钟，是因为此时还不知道卡是否支持 4-bit/8-bit、DDR 或高速模式。

## 7.2 CMD0：让 eMMC 回到已知初始状态

```c
err = mmc_go_idle(mmc);
```

`mmc_go_idle()` 构造：

```c
cmd.cmdidx = MMC_CMD_GO_IDLE_STATE; /* CMD0 */
cmd.cmdarg = 0;
cmd.resp_type = MMC_RSP_NONE;
err = mmc_send_cmd(mmc, &cmd, NULL);
```

CMD0 的作用是让卡进入 Idle 状态，清除前一次会话遗留的协议状态。eMMC 每次收到 CMD0 后，当前硬件分区回到 user area，因此代码同步更新：

```c
mmc_get_blk_desc(mmc)->hwpart = 0;
```

CMD0 没有响应；USDHC 仍会等待命令完成中断，但不会读取响应寄存器。

## 7.3 为什么先尝试 SD 命令，再转为 eMMC CMD1

U-Boot 通用 MMC 核心同时支持 SD 和 MMC/eMMC，因此不知道卡类型前，先尝试 SD v2 的识别路径：

```c
err = mmc_send_if_cond(mmc); /* CMD8，SD SEND_IF_COND */
err = sd_send_op_cond(mmc);  /* CMD55 + ACMD41 */
if (err == -ETIMEDOUT)
    err = mmc_send_op_cond(mmc); /* CMD1，eMMC */
```

### 7.3.1 SD CMD8：SEND_IF_COND

```c
cmd.cmdidx = SD_CMD_SEND_IF_COND; /* 命令索引 8 */
cmd.cmdarg = ((mmc->cfg->voltages & 0xff8000) != 0) << 8 | 0xaa;
cmd.resp_type = MMC_RSP_R7;
```

参数通常为 `0x1AA`：bit 8 表示主机支持 2.7~3.6 V，低 8 位的 `0xAA` 是回显模式。SD v2 卡应返回 R7，低字节仍为 `0xAA`。本板的 eMMC 不走 SD CMD8 语义，所以这个结果只是一种探测，不是最终失败。

### 7.3.2 CMD55 + ACMD41：尝试获得 SD OCR

`sd_send_op_cond()` 每轮发两条命令：

```c
CMD55 APP_CMD, arg=0, response=R1
ACMD41 SD_APP_SEND_OP_COND,
       arg=OCR_HCS | (cfg->voltages & 0xff8000), response=R3
```

CMD55 的意思是通知 SD 卡：下一条是 application-specific command；ACMD41 的意思是询问 SD 卡的工作电压窗口和高容量支持，并重复轮询到 OCR 的 busy/ready 位有效。

对 eMMC，此 SD 路径无法完成；当前代码仅在返回 `-ETIMEDOUT` 时转到 MMC 路径。这个超时不是异常日志的必然含义，而是通用识别算法用来区分 SD 和 MMC/eMMC 的分支条件。

### 7.3.3 CMD1：eMMC SEND_OP_COND

转入 `mmc_send_op_cond()` 后，代码先再发一次 CMD0，然后调用 `mmc_send_op_cond_iter()`：

```c
cmd.cmdidx = MMC_CMD_SEND_OP_COND; /* CMD1 */
cmd.resp_type = MMC_RSP_R3;
cmd.cmdarg = 0;                    /* 第一轮 */
```

第一轮 CMD1 的参数为 0，目标是读取 eMMC 支持的 OCR。第二轮起带入主机和卡共同支持的电压位：

```c
cmd.cmdarg = OCR_HCS |
    (mmc->cfg->voltages & (mmc->ocr & OCR_VOLTAGE_MASK)) |
    (mmc->ocr & OCR_ACCESS_MODE);
```

CMD1 的作用是完成 eMMC 上电和电压协商。卡返回 R3/OCR；当 OCR 的 `OCR_BUSY` 位为 1 时，表示卡已经离开上电忙状态，可以继续识别。代码把 `mmc->op_cond_pending=1`，之后由 `mmc_complete_op_cond()` 继续轮询到 ready，并设置：

```c
mmc->version = MMC_VERSION_UNKNOWN;
mmc->high_capacity = (mmc->ocr & OCR_HCS) == OCR_HCS;
mmc->rca = 1;
```

eMMC 的 RCA 由主机使用固定值 1；SD 的 RCA 则在 CMD3 中由卡返回。

# 8 第六步：mmc_complete_init 与 mmc_startup 读取卡身份、能力并切换总线

CMD1 的 OCR 就绪后，`mmc_complete_init()` 调用 `mmc_startup(mmc)`。这一步仍由 `initr_env()` 发起，是 eMMC 变为可读块设备的核心过程。

## 8.1 CMD2：读取 CID，知道“哪一颗卡”

```c
cmd.cmdidx = MMC_CMD_ALL_SEND_CID; /* CMD2 */
cmd.cmdarg = 0;
cmd.resp_type = MMC_RSP_R2;
err = mmc_send_cmd(mmc, &cmd, NULL);
memcpy(mmc->cid, cmd.response, 16);
```

CMD2 是广播命令，卡返回 136-bit R2 响应。CID 包含厂商 ID、产品名、版本、序列号等身份信息。U-Boot 将其保存到 `mmc->cid[4]`，后面填入 block descriptor 的 `vendor/product/revision` 文本。

## 8.2 CMD3：设置 RCA，让卡有可寻址身份

```c
cmd.cmdidx = SD_CMD_SEND_RELATIVE_ADDR; /* 命令索引 3 */
cmd.cmdarg = mmc->rca << 16;            /* eMMC: 0x00010000 */
cmd.resp_type = MMC_RSP_R6;
```

CMD3 的作用是建立 Relative Card Address。eMMC 由主机指定 RCA=1，之后对这颗卡发 CMD7、CMD9、CMD13 等命令都以 `rca << 16` 作为参数；SD 卡则通过 R6 返回的 RCA 获得地址。

## 8.3 CMD9：读取 CSD，获得基本传输参数

```c
cmd.cmdidx = MMC_CMD_SEND_CSD; /* CMD9 */
cmd.cmdarg = mmc->rca << 16;
cmd.resp_type = MMC_RSP_R2;
```

CMD9 返回 136-bit CSD。代码从中解析：

- `mmc->tran_speed`：传统传输速率；
- `mmc->read_bl_len`、`mmc->write_bl_len`：读写块长度；
- `mmc->capacity_user`：在没有更可靠 EXT_CSD 容量时的基础容量；
- DSR 是否实现、擦除组大小等。

随后发送 CMD13 `SEND_STATUS` 等待卡完成内部状态转换。CMD13 不是重新识别卡，而是读取当前卡状态，确认上一条操作已经 ready。

## 8.4 CMD7：选中 RCA=1 的 eMMC，进入传输状态

```c
cmd.cmdidx = MMC_CMD_SELECT_CARD; /* CMD7 */
cmd.cmdarg = mmc->rca << 16;      /* 0x00010000 */
cmd.resp_type = MMC_RSP_R1;
```

CMD7 将指定 RCA 的卡从 Standby 切换到 Transfer 状态。只有进入该状态，后续才能读取 EXT_CSD、改变总线宽度或进行块读写。

## 8.5 CMD8：读取 eMMC EXT_CSD，不是前面的 SD CMD8

命令索引 8 有两种完全不同的用法：前面的 SD CMD8 是 `SEND_IF_COND`，没有数据块；此处是 eMMC CMD8 `SEND_EXT_CSD`，读取一个 512-byte 数据块：

```c
cmd.cmdidx = MMC_CMD_SEND_EXT_CSD; /* CMD8 */
cmd.cmdarg = 0;
cmd.resp_type = MMC_RSP_R1;

data.dest = ext_csd;
data.blocks = 1;
data.blocksize = 512;
data.flags = MMC_DATA_READ;
```

EXT_CSD 解决 CSD 无法完整描述现代 eMMC 的问题。代码从中读取：

- `EXT_CSD_REV`：确定 eMMC 4.1、4.5、5.0 或 5.1；
- `EXT_CSD_SEC_CNT`：大容量 eMMC 的可靠 user area 容量；
- `EXT_CSD_BOOT_MULT`、`EXT_CSD_RPMB_MULT`：boot/RPMB 容量；
- `EXT_CSD_PART_CONF`、分区支持位：确定可用硬件分区；
- `EXT_CSD_CARD_TYPE`：支持 26 MHz、52 MHz、DDR 等能力；
- `EXT_CSD_HS_TIMING`、`EXT_CSD_BUS_WIDTH`：后续 CMD6 要改写的字段。

## 8.6 CMD6：先切高速时序，再切 8-bit 总线宽度

### 8.6.1 CMD6 写 EXT_CSD[185]，选择 High Speed

`mmc_change_freq()` 先读一次 EXT_CSD 获得 `CARD_TYPE`，再调用：

```c
mmc_switch(mmc, EXT_CSD_CMD_SET_NORMAL,
           EXT_CSD_HS_TIMING, 1);
```

`mmc_switch()` 构造 CMD6：

```c
cmd.cmdidx = MMC_CMD_SWITCH; /* CMD6 */
cmd.resp_type = MMC_RSP_R1b;
cmd.cmdarg = (3 << 24) | (index << 16) | (value << 8);
```

这里 `index=185`、`value=1`，所以参数写操作的语义是：把 EXT_CSD[185] `HS_TIMING` 写为 1，要求卡进入 High Speed timing。R1b 中的 `b` 表示卡可能拉低 DAT0 处于 busy；驱动会用 CMD13 等待卡 ready。随后再次 CMD8 读 EXT_CSD，验证 `HS_TIMING` 确实已改变。

如果 `EXT_CSD_CARD_TYPE` 表示支持 52 MHz，代码设置 `MMC_MODE_HS_52MHz`；否则以 26 MHz 高速能力为准。

### 8.6.2 CMD6 写 EXT_CSD[183]，选择 8-bit/4-bit/1-bit

设备树 `bus-width=<8>` 使 `fsl_esdhc_init()` 在主机能力中保留 `MMC_MODE_8BIT`。随后 `mmc_startup()` 只会选择卡与主机都支持的宽度。候选顺序为：

```text
8-bit DDR -> 4-bit DDR -> 8-bit SDR -> 4-bit SDR -> 1-bit
```

每一项都调用 CMD6：

```c
mmc_switch(mmc, EXT_CSD_CMD_SET_NORMAL,
           EXT_CSD_BUS_WIDTH, extw);
```

当最终使用普通 8-bit SDR 时，`index=183`、`value=2`：即写 EXT_CSD[183] 为 `EXT_CSD_BUS_WIDTH_8`。卡侧总线宽度改变后，代码立即调用：

```c
mmc->ddr_mode = 0;
mmc_set_bus_width(mmc, 8);
```

它进一步进入 `esdhc_set_ios()`，在 USDHC `PROCTL` 中清除旧宽度位后置位：

```c
PROCTL_DTW_8
```

这一步必须在 CMD6 成功后才执行：先让卡和主机都约定 8-bit，再让硬件控制器以 8 条 DATA 线传输。每次尝试宽度后还会发送 CMD8 读 EXT_CSD，比较只读字段，验证链路没有因宽度错误而损坏数据。

## 8.7 最终频率和块设备状态

总线能力协商完成后：

```c
mmc_set_clock(mmc, mmc->tran_speed);
```

若卡和主机共同支持 52 MHz，`mmc->tran_speed=52000000`；否则可能为 26 MHz。`mmc_set_clock()` 仍会限制到 `cfg.f_max=min(sdhc_clk, 52 MHz)`，并由 `set_sysctl()` 重写 USDHC 分频参数。

最后填充：

```text
mmc->has_init = 1
block_desc->hwpart = 0
block_desc->blksz = 512
block_desc->lba = capacity / 512
```

到此 eMMC 从“USDHC 控制器已 probe、卡未知”变成“已识别、已经协商时序/宽度、可以进行块访问”。

# 9 第七步：环境后端选择 user area 并读取环境变量

## 9.1 选择环境硬件分区

`mmc_init()` 成功后，`init_mmc_for_env()` 调用：

```c
mmc_set_env_part(mmc);
```

本板配置 `CONFIG_SYS_MMC_ENV_PART=0`，最终执行：

```c
blk_select_hwpart_devnum(IF_TYPE_MMC, 1, 0);
```

0 表示 eMMC user area。代码先保存原 `hwpart`，读取结束后由 `fini_mmc_for_env()` 恢复，以免环境读取改变后续命令使用的硬件分区。

## 9.2 从字节偏移换算为 LBA

环境配置为：

```text
CONFIG_ENV_OFFSET = 0xE0000
CONFIG_ENV_SIZE   = 0x2000
read_bl_len       = 512
```

`read_env()` 的代码：

```c
blk_start = ALIGN(offset, mmc->read_bl_len) / mmc->read_bl_len;
blk_cnt   = ALIGN(size, mmc->read_bl_len) / mmc->read_bl_len;
n = blk_dread(desc, blk_start, blk_cnt, buffer);
```

实际结果为：

$$
blk\_start = 0xE0000 / 0x200 = 0x700 = 1792
$$

$$
blk\_cnt = 0x2000 / 0x200 = 0x10 = 16
$$

所以环境后端要读 eMMC user area 的 LBA 1792 起始的连续 16 个块。

## 9.3 CMD16、CMD18、CMD12：真正把环境读入 RAM

当前未启用 `CONFIG_BLK`，`blk_dread()` 经 `block_desc->block_read` 调用 `mmc_bread()`。对于 16 块读取，代码顺序是：

1. CMD16 `SET_BLOCKLEN`：参数 512，确保非 DDR 模式的块长度与 `read_bl_len` 一致。
2. CMD18 `READ_MULTIPLE_BLOCK`：参数为高容量 eMMC 的 LBA `0x700`，请求连续 16 个块。
3. USDHC 通过 DMA 将 16 × 512 字节写入 `buf`；`BLKATTR` 写入块数和块长，`CMDARG` 写入 `0x700`，`MIXCTRL/XFERTYP` 标记数据读、多块、DMA。
4. CMD12 `STOP_TRANSMISSION`：终止多块传输，响应类型 R1b，等待卡的 busy 状态释放。

CMD18 的代码形态为：

```c
cmd.cmdidx = MMC_CMD_READ_MULTIPLE_BLOCK; /* CMD18 */
cmd.cmdarg = start;                       /* 高容量卡: 0x700 */
cmd.resp_type = MMC_RSP_R1;

data.dest = dst;
data.blocks = 16;
data.blocksize = 512;
data.flags = MMC_DATA_READ;
mmc_send_cmd(mmc, &cmd, &data);
```

CMD12 的必要性来自多块传输不是固定长度后自动停止的协议语义；主机必须明确告知卡停止数据流。

## 9.4 CRC 校验后才替换默认环境

16 块数据读到 `buf` 后：

```c
env_import(buf, 1);
```

环境格式前部保存 CRC，数据区是以 NUL 分隔的 `key=value` 字符串。`env_import()` 执行：

```c
if (crc32(0, ep->data, ENV_SIZE) != ep->crc) {
    set_default_env("!bad CRC");
    return 0;
}

if (himport_r(&env_htab, ep->data, ENV_SIZE, '\0', 0, 0, 0, NULL))
    gd->flags |= GD_FLG_ENV_READY;
```

因此最终状态有两类：

- CMD、块读与 CRC 全部成功：eMMC 中的环境导入哈希表，`GD_FLG_ENV_READY` 置位；
- 控制器找不到、CMD1 初始化失败、EXT_CSD/宽度协商失败、读 LBA `0x700` 失败或 CRC 错误：调用 `set_default_env()`，仍可继续启动，但使用编译进镜像的默认环境。

# 10 整条代码路径回顾

```text
initr_dm
  -> 扫描 FDT
  -> bind usdhc2，req_seq=1，未读写硬件

initr_mmc
  -> uclass_get_device_by_seq(UCLASS_MMC, 1)
  -> device_probe(usdhc2)
  -> 分配 fsl_esdhc_priv/mmc_uclass_priv
  -> 解析 seq=1
  -> 配置 pinctrl_usdhc2_8bit 的十根引脚
  -> fsl_esdhc_probe
  -> dev_get_addr(reg)=0x02194000
  -> 读取 bus-width=8/non-removable
  -> 读取 CCM USDHC2 根时钟
  -> 复位 USDHC、打开内部时钟门控
  -> 创建 struct mmc，尚未初始化卡

initr_env
  -> find_mmc_device(1)
  -> mmc_init
  -> 1-bit、400 kHz
  -> CMD0: 复位卡
  -> CMD8/CMD55/ACMD41: SD 探测
  -> CMD1: eMMC OCR 上电与电压协商
  -> CMD2: CID
  -> CMD3: RCA=1
  -> CMD9: CSD
  -> CMD7: 选卡并进入传输状态
  -> CMD8: EXT_CSD
  -> CMD6: HS_TIMING
  -> CMD6: BUS_WIDTH，优先 8-bit
  -> 改 USDHC PROCTL 和 SYSCTL
  -> 选择 eMMC user area
  -> CMD16 + CMD18(LBA 0x700, 16 blocks) + CMD12
  -> CRC 校验并导入环境
```
