# 1 先看懂 Pinctrl：它解决什么问题

学习 Pinctrl 时，最容易混淆的是：设备树中的引脚组、控制器驱动、状态映射和实际寄存器写入不是同一件事。读代码前先用一个熟悉的例子建立整体图景，再分别追踪每个阶段。

本文以正点原子 i.MX6ULL ALPHA 板和指定 BSP 的 Linux 4.1.15 为准。除非特别说明，源码路径均相对于：

```text
\\wsl.localhost\Ubuntu-26.04\home\ctf\linux\imx6ull\kernel\imx-kernel-4.1.15
```

设备树基础和 Platform 驱动模型分别参见[设备树章节](./02_device_tree.md)与[Platform 章节](./03_platform.md)。

## 1.1 一个具体问题：UART 如何连到芯片引脚

CPU 内部的 UART1 产生 TX、RX 信号，但 UART1 信号不会天然连到板上的某两个 PAD。芯片上的 PAD 可复用到多个内部模块，启动时必须设置 IOMUXC，才能把 PAD 接到 UART1。

以 UART1 TX PAD 为例，需要区分三个操作：

1. **选复用功能**：让这个 PAD 连接 UART1 TX，而不是 GPIO 或其他功能。
2. **设置 PAD 电气属性**：例如上拉、驱动能力、迟滞和转换速率。
3. **操作外设或 GPIO**：UART 驱动发送数据；若 PAD 复用为 GPIO，则 GPIO 驱动设置方向和电平。

前两项属于 Pinctrl/IOMUXC；第三项由 UART 或 GPIO 子系统负责。把三件事分开，是读懂后续代码的关键。

## 1.2 先认识常用名词

| 名词 | 简单解释 | UART1 例子 |
| --- | --- | --- |
| PAD / pin | 芯片引脚或可复用的引脚单元 | `UART1_TX_DATA` |
| pin controller | 管理一组引脚的硬件及驱动 | i.MX6ULL 的 IOMUXC |
| function | 一类复用功能的名字 | 本 BSP 解析出的父节点名 `imx6ul-evk` |
| group | 一组一起配置的 pin | `uart1grp`，包含 TX 和 RX |
| pinmux | 选择 PAD 的信号复用连接 | TX PAD 连接 UART1 TX |
| pinconf | 设置 PAD 的电气属性 | `0x1b0b1` |
| state | 一套命名配置 | `default` 或 `sleep` |
| map | 设备树配置转成的框架映射条目 | “UART1 的 default 状态使用哪个组” |
| setting | map 被核心解析后形成的待执行操作 | 已找到具体 IOMUXC、group selector 或 pin number |

`function`、`group`、`pin` 的编号与 Linux GPIO 编号不是一回事。名称相近不表示对象相同。

## 1.3 一个记忆用的比喻

可以把 Pinctrl 流程想成点餐，但要记住它只是帮助理解对象关系：

- `pinctrl_dev`：掌管 IOMUXC 的“厨师”，是注册到核心的 provider。
- `pinctrl_map`：运行时生成的“配置清单条目”。
- `struct pinctrl`：UART1 消费者持有的“状态册”。
- `pinctrl_state`：状态册里的 `default` 或 `sleep` 套餐。
- `pinctrl_setting`：套餐中的一张具体操作单，已经说明找哪个控制器、配置哪个组或引脚。
- `pinctrl_select_state()`：选择一套状态，并让核心逐项执行。

重点：DTS/DTB 本身不是一份已经生成好的全局 `pinctrl_map` 表。设备请求 Pinctrl 句柄时，内核才根据设备树动态转换并登记映射。

## 1.4 用一张图记住整体过程

```text
板级 DTS 写明 UART1 使用哪些 PAD
    ↓ 编译
DTB 中保存节点、属性和 phandle
    ↓ Linux 启动，创建设备树节点
IOMUXC provider probe
    ├── 解析 function/group/fsl,pins
    └── pinctrl_register() 注册 pinctrl_dev
    ↓ UART1 准备 probe
really_probe()
    └── pinctrl_bind_pins()
          └── devm_pinctrl_get()
                └── create_pinctrl()
                      ├── pinctrl_dt_to_map()：设备树 → map
                      └── add_setting()：map → state/setting
          └── pinctrl_select_state(default)：setting → 寄存器
    ↓
UART 驱动 probe
```

这条图是后续章节的路线图。出现不熟悉的函数名时，先判断它属于“解析设备树”“建立软件对象”还是“写硬件”阶段。

# 2 从 ALPHA 板 DTS 看引脚配置

## 2.1 SoC `.dtsi` 与板级 `.dts`

芯片级 `.dtsi` 通常描述 SoC 内部控制器和资源，例如 IOMUXC 的 `compatible`、寄存器地址，以及 GPIO/UART 控制器节点。板级 `.dts` 根据原理图选择实际启用的外设、引脚组、电气配置和 GPIO 连接。

这种分工是“可复用 SoC 硬件”与“具体板卡连线”的分工，不是文件作者身份的绝对规则。BSP 也可能使用板级 `.dtsi`，原厂也可能提供参考板 `.dts`。

本 BSP 的相关关系：

```text
imx6ull-alientek-emmc.dts
    └── include imx6ull.dtsi
            ├── include imx6ull-pinfunc.h
            │       └── include imx6ul-pinfunc.h
            └── include imx6ull-pinfunc-snvs.h
```

`imx6ull.dtsi` 自身定义 i.MX6ULL 的 SoC 节点；它不是通过 include `imx6ul.dtsi` 来继承所有设备。部分 PAD 宏复用 `MX6UL_PAD_*` 命名，是该 BSP 的设备树头文件组织方式。

## 2.2 Provider 与 Consumer 节点

### 2.2.1 IOMUXC provider

SoC `.dtsi` 中的 IOMUXC 节点描述引脚控制器硬件：

```dts
iomuxc: iomuxc@020e0000 {
    compatible = "fsl,imx6ul-iomuxc";
    reg = <0x020e0000 0x4000>;
};
```

- `iomuxc:` 是供其他节点引用的 label。
- `compatible` 用来匹配 i.MX pinctrl Platform 驱动。
- `reg` 描述 IOMUXC 的物理寄存器资源。

GPIO1 是另一个控制器，不是 IOMUXC 的子节点：

```dts
gpio1: gpio@0209c000 {
    compatible = "fsl,imx6ul-gpio", "fsl,imx35-gpio";
    reg = <0x0209c000 0x4000>;
    gpio-controller;
    #gpio-cells = <2>;
};
```

`gpio-controller;` 是标识属性，不是子节点。IOMUXC 选择 PAD 的复用连接；GPIO 控制器在 PAD 已配置为 GPIO 后，负责 GPIO 方向和数据。

### 2.2.2 Pinctrl 配置组

本 BSP 的 i.MX 驱动使用“控制器 → function 容器 → group”层次：

```dts
&iomuxc {
    imx6ul-evk {
        pinctrl_uart1: uart1grp {
            fsl,pins = <
                MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
                MX6UL_PAD_UART1_RX_DATA__UART1_DCE_RX 0x1b0b1
            >;
        };
    };
};
```

四种名字的用途不同：

- `iomuxc`：已定义的控制器。
- `imx6ul-evk`：此驱动解析出的 function 名，取自 group 的直接父节点。
- `uart1grp`：group 节点名。
- `pinctrl_uart1`：phandle label，供 UART 节点引用。

`pinctrl_uart1` 不是 `pinctrl_dev`。真正的控制器对象由 IOMUXC Platform 驱动调用 `pinctrl_register()` 创建。

### 2.2.3 UART 消费者引用状态

ALPHA 板当前 DTS 中，UART1 默认状态写法为：

```dts
&uart1 {
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_uart1>;
    status = "okay";
};
```

- `pinctrl-names`：给状态编号命名。
- `pinctrl-0`：第 0 个状态所引用的配置组列表。
- `&pinctrl_uart1`：引用 IOMUXC 下定义的组。
- `status = "okay"`：启用 UART 设备，不负责本身的引脚复用设置。

以下片段仅用于说明 default/sleep 两状态的写法；实际板级配置应核对原理图并修改已有节点，避免重复 label：

```dts
&iomuxc {
    imx6ul-evk {
        pinctrl_uart1_sleep: uart1sleepgrp {
            fsl,pins = <
                MX6UL_PAD_UART1_TX_DATA__GPIO1_IO16 0x1b0b0
                MX6UL_PAD_UART1_RX_DATA__GPIO1_IO17 0x1b0b0
            >;
        };
    };
};

&uart1 {
    pinctrl-names = "default", "sleep";
    pinctrl-0 = <&pinctrl_uart1>;
    pinctrl-1 = <&pinctrl_uart1_sleep>;
};
```

定义 sleep 状态只提供状态数据；不会自动切换，也不会自动配置 GPIO 方向或输出电平。

## 2.3 `fsl,pins` 一行代表什么

### 2.3.1 引脚功能宏和配置值

一行通常是：

```dts
MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
```

功能宏展开为五个 32 位单元，后面的数值是第六个 PAD 配置单元：

```text
<mux_reg conf_reg input_reg mux_mode input_val CONFIG>
```

| 单元 | 意义 |
| --- | --- |
| `mux_reg` | MUX 寄存器偏移 |
| `conf_reg` | PAD 电气配置寄存器偏移 |
| `input_reg` | 输入选择寄存器偏移，0 通常表示无须该选择 |
| `mux_mode` | ALT 复用模式 |
| `input_val` | 输入选择值 |
| `CONFIG` | PAD 电气配置及 i.MX 绑定标志 |

例如本 BSP 中：

```text
MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX
    → 0x0084 0x0310 0x0000 0x0 0x0
```

尾部 `0x1b0b1` 是 CONFIG，不是 GPIO 编号，也不是 ALT 值。

### 2.3.2 `CONFIG`、`SION` 与 `NO_PAD_CTL`

i.MX 绑定规定两个软件标志：

- bit 31，`NO_PAD_CTL`：不为这个 PAD 生成电气配置映射。
- bit 30，`SION`：强制使能所选复用模式的输入路径。

驱动解析时把 `SION` 转换到 MUX 模式，再从 PAD 配置值中移除该标志。其他 CONFIG 位按具体芯片的 PAD 寄存器定义解释。

本例值需要依据 i.MX6ULL 参考手册、原理图和电气要求选择。不能只根据其他引脚上的数值照抄。

## 2.4 GPIO 与 Pinctrl 如何配合

假设 UART1 TX PAD 在 sleep 状态切为 GPIO：

1. Pinctrl 将 PAD 复用模式改为 `GPIO1_IO16`。
2. GPIO 控制器设置该线为输入或输出。
3. 若为输出，再由 GPIO 控制器设置高低电平。

只有第 1 步由 pinmux 完成。sleep 配置中写了 GPIO 复用，不意味着步骤 2、3 自动发生。

# 3 框架对象与三类操作集

## 3.1 先分清三个核心对象

### 3.1.1 `pinctrl_dev`：引脚控制器对象

**主要功能：** 代表已经注册的 pin controller provider，保存描述符、操作函数和驱动私有数据。

对于本板，IOMUXC 驱动在 `pinctrl_register()` 成功后得到一个 `pinctrl_dev`。回调通过它找到 `ipctl` 和 SoC group 数据。

### 3.1.2 `struct pinctrl`：消费者句柄

**主要功能：** 代表某个设备持有的 Pinctrl 句柄，内部保存该设备有哪些状态以及每个状态对应的 setting。

例如 UART1 获取句柄后，会有 `"default"` 和可选的 `"sleep"` 状态。它与 IOMUXC 的 `pinctrl_dev` 不是同一个对象。

### 3.1.3 `pinctrl_state` 与 `pinctrl_setting`

**主要功能：** `pinctrl_state` 按状态名组织配置；`pinctrl_setting` 表示某一条具体 MUX 或 pinconf 操作。

以 UART1 为例：

```text
struct pinctrl（UART1 句柄）
├── state "default"
│   ├── setting：MUX group
│   ├── setting：TX PAD config
│   └── setting：RX PAD config
└── state "sleep"
    ├── setting：MUX group
    ├── setting：TX PAD config
    └── setting：RX PAD config
```

## 3.2 `pinctrl_desc` 与引脚描述

### 3.2.1 控制器描述符

**主要功能：** 告诉核心控制器管理哪些引脚、支持哪些操作，以及是否提供自定义 pinconf 参数。

定义于 `include/linux/pinctrl/pinctrl.h`：

```c
struct pinctrl_desc {
    const char *name;
    struct pinctrl_pin_desc const *pins;
    unsigned int npins;
    const struct pinctrl_ops *pctlops;
    const struct pinmux_ops *pmxops;
    const struct pinconf_ops *confops;
    struct module *owner;
#ifdef CONFIG_GENERIC_PINCONF
    unsigned int num_custom_params;
    const struct pinconf_generic_params *custom_params;
    const struct pin_config_item *custom_conf_items;
#endif
};
```

- `name`：控制器名称。
- `pins`、`npins`：引脚描述数组及数量，不是系统全部 pin 数。
- `pctlops`：group 查询和 DT 转换操作集。
- `pmxops`：复用操作集。
- `confops`：PAD 电气配置操作集。
- `owner`：所属模块，通常为 `THIS_MODULE`。
- custom 字段：generic pinconf 控制器可选提供的自定义参数、数量和调试显示信息。

### 3.2.2 单引脚描述

**主要功能：** 给控制器管理的单个 pin 分配编号和可读名称，并可附带驱动私有数据。

```c
struct pinctrl_pin_desc {
    unsigned number;
    const char *name;
    void *drv_data;
};
```

- `number`：控制器范围内的引脚编号。
- `name`：可读名称。
- `drv_data`：可选私有数据，核心不解释或释放其内容。

`number` 不等于 GPIO 编号。i.MX 的引脚宏描述表中，UART1 TX 的 pin number 为 33。

### 3.2.3 注册和注销控制器

**主要功能：** `pinctrl_register()` 将控制器注册给核心；`pinctrl_unregister()` 在移除时注销；`pinctrl_dev_get_drvdata()` 在回调中取回私有数据。

```c
struct pinctrl_dev *pinctrl_register(struct pinctrl_desc *pctldesc,
                                    struct device *dev,
                                    void *driver_data);
void pinctrl_unregister(struct pinctrl_dev *pctldev);
void *pinctrl_dev_get_drvdata(struct pinctrl_dev *pctldev);
```

在本 4.1.15 源码中，`pinctrl_register()` 失败返回 `NULL`，不是 `ERR_PTR()`。该接口和消费者的 `devm_pinctrl_get()` 使用不同的错误表示。

## 3.3 Generic Pinconf 是什么

### 3.3.1 标准配置编码

**主要功能：** 把电气属性表示为通用参数和值，例如 bias、drive strength，而不是直接在框架接口中传芯片寄存器位域。

启用 `CONFIG_GENERIC_PINCONF` 会提供通用 pinconf 参数与解析/显示辅助机制，但不会自动让所有控制器支持所有属性。驱动仍需解析并实现硬件转换。

4.1.15 的通用参数编码为：

```c
unsigned long pinconf_to_config_packed(enum pin_config_param param,
                                      u16 argument);
enum pin_config_param pinconf_to_config_param(unsigned long config);
u16 pinconf_to_config_argument(unsigned long config);
```

低 16 位保存参数类型，接下来的 16 位保存参数值。packed 配置不是通用寄存器值。

### 3.3.2 自定义参数字段

当控制器采用 generic pinconf，又需要额外设备树属性时：

```c
struct pinconf_generic_params {
    const char * const property;
    enum pin_config_param param;
    u32 default_value;
};
```

- `num_custom_params`：自定义参数数量。
- `custom_params`：属性名到参数 ID/默认值的解析表。
- `custom_conf_items`：debugfs 中显示这些自定义配置的信息。
- `default_value`：属性出现但没有数值时使用；属性不存在时不会仅因该值而生成配置。

本 BSP 的 i.MX 路径使用 `fsl,pins` 的原始 PAD 配置，并未将 `imx_pinconf_ops` 声明为 generic，也不靠 custom 字段解释 `0x1b0b1`。

### 3.3.3 自定义参数的调试显示

**主要功能：** `pin_config_item` 描述 debugfs 如何显示一个配置参数；它只影响可读输出，不负责解析设备树或写硬件。

在启用 `CONFIG_DEBUG_FS` 时，4.1.15 定义的字段为：

```c
struct pin_config_item {
    const enum pin_config_param param;
    const char * const display;
    const char * const format;
    bool has_arg;
};
```

- `param`：对应的参数 ID。
- `display`：调试显示名称。
- `format`：参数格式字符串。
- `has_arg`：是否显示该参数的值。

它与 `custom_params` 需要相互对应：`custom_params` 让框架识别设备树属性，`custom_conf_items` 让调试输出能够显示参数名称和值。硬件如何处理该参数仍由控制器回调决定。

### 3.3.4 generic pinconf 设备树解析示例

**主要功能：** `pinconf_generic_parse_dt_config()` 把配置节点中的通用或自定义属性转换为配置数组，供 map/setting 使用；它本身不操作寄存器。

```c
int pinconf_generic_parse_dt_config(struct device_node *np,
                                   struct pinctrl_dev *pctldev,
                                   unsigned long **configs,
                                   unsigned int *nconfigs);
```

- `np`：带有 pinconf 属性的设备树节点。
- `pctldev`：控制器描述符，自定义参数从这里读取；仅解析标准参数时可为 `NULL`。
- `configs`、`nconfigs`：输出配置数组及元素数量。
- 成功返回 `0`；失败返回负错误码。没有匹配配置时，输出数组为 `NULL`、数量为 `0`。

例如 generic 驱动可把 `bias-pull-up` 解析为 `PIN_CONFIG_BIAS_PULL_UP` 加参数值，再由自己的 `pin_config_set()` 转换为硬件位域。i.MX 本例不通过这条通用解析路径解释 `fsl,pins` 中的 `0x1b0b1`。

## 3.4 三类操作集如何分工

### 3.4.1 `pinctrl_ops`：枚举组和转换 DT

**主要功能：** 让核心查询控制器有多少组、组中有哪些 pin，并把控制器私有格式的配置节点转换成 `pinctrl_map`。

```c
struct pinctrl_ops {
    int (*get_groups_count)(struct pinctrl_dev *pctldev);
    const char *(*get_group_name)(struct pinctrl_dev *pctldev,
                                  unsigned selector);
    int (*get_group_pins)(struct pinctrl_dev *pctldev,
                          unsigned selector,
                          const unsigned **pins,
                          unsigned *num_pins);
    void (*pin_dbg_show)(struct pinctrl_dev *pctldev,
                         struct seq_file *s,
                         unsigned offset);
    int (*dt_node_to_map)(struct pinctrl_dev *pctldev,
                          struct device_node *np_config,
                          struct pinctrl_map **map,
                          unsigned *num_maps);
    void (*dt_free_map)(struct pinctrl_dev *pctldev,
                        struct pinctrl_map *map,
                        unsigned num_maps);
};
```

函数用途：

- `get_groups_count()`：返回组总数。例如 i.MX 返回 `info->ngroups`。
- `get_group_name()`：selector → 组名，例如 `uart1grp`。
- `get_group_pins()`：selector → pin number 数组及数量，供核心申请组内 pin。
- `pin_dbg_show()`：输出控制器相关调试信息，不负责配置。
- `dt_node_to_map()`：配置节点 → map 数组。例如 i.MX 生成一条组 MUX map 和每 PAD 一条配置 map。
- `dt_free_map()`：释放 `dt_node_to_map()` 创建的 map；不是撤销寄存器配置。

### 3.4.2 `pinmux_ops`：选择复用功能

**主要功能：** 让核心查询 function/group 关系、申请引脚并调用控制器将 PAD 接到指定信号。

Linux 4.1.15 中的结构体：

```c
struct pinmux_ops {
    int (*request)(struct pinctrl_dev *pctldev, unsigned offset);
    int (*free)(struct pinctrl_dev *pctldev, unsigned offset);
    int (*get_functions_count)(struct pinctrl_dev *pctldev);
    const char *(*get_function_name)(struct pinctrl_dev *pctldev,
                                     unsigned selector);
    int (*get_function_groups)(struct pinctrl_dev *pctldev,
                               unsigned selector,
                               const char * const **groups,
                               unsigned * const num_groups);
    int (*set_mux)(struct pinctrl_dev *pctldev,
                   unsigned func_selector,
                   unsigned group_selector);
    int (*gpio_request_enable)(struct pinctrl_dev *pctldev,
                               struct pinctrl_gpio_range *range,
                               unsigned offset);
    void (*gpio_disable_free)(struct pinctrl_dev *pctldev,
                              struct pinctrl_gpio_range *range,
                              unsigned offset);
    int (*gpio_set_direction)(struct pinctrl_dev *pctldev,
                              struct pinctrl_gpio_range *range,
                              unsigned offset,
                              bool input);
};
```

- `request()` / `free()`：允许驱动实现额外的单 pin 申请/释放动作。
- `get_functions_count()`：function 数量。
- `get_function_name()`：function selector → 名称。
- `get_function_groups()`：function 可用的 group 名称数组。
- `set_mux()`：应用某 function 和 group 的复用设置；i.MX 在此写 MUX/输入选择寄存器。
- `gpio_request_enable()` / `gpio_disable_free()`：控制器特定的 GPIO 复用申请和释放。
- `gpio_set_direction()`：硬件需要时通知方向，以调整 pinmux 相关输入/输出缓冲。

指定版本的结构体没有 `strict` 成员。新版本中的字段不能无条件用于该 BSP。i.MX 共用代码里两个 GPIO 回调仅支持特定共享寄存器布局，i.MX6ULL 主域不会因为操作表里有回调就自动走该路径。

### 3.4.3 `pinconf_ops`：设置电气属性

**主要功能：** 读取或设置单个 pin/整个 group 的电气配置，并提供可选调试接口。

```c
struct pinconf_ops {
#ifdef CONFIG_GENERIC_PINCONF
    bool is_generic;
#endif
    int (*pin_config_get)(struct pinctrl_dev *pctldev,
                          unsigned pin, unsigned long *config);
    int (*pin_config_set)(struct pinctrl_dev *pctldev,
                          unsigned pin, unsigned long *configs,
                          unsigned num_configs);
    int (*pin_config_group_get)(struct pinctrl_dev *pctldev,
                                unsigned selector,
                                unsigned long *config);
    int (*pin_config_group_set)(struct pinctrl_dev *pctldev,
                                unsigned selector,
                                unsigned long *configs,
                                unsigned num_configs);
    int (*pin_config_dbg_parse_modify)(struct pinctrl_dev *pctldev,
                                       const char *arg,
                                       unsigned long *config);
    void (*pin_config_dbg_show)(struct pinctrl_dev *pctldev,
                                struct seq_file *s,
                                unsigned offset);
    void (*pin_config_group_dbg_show)(struct pinctrl_dev *pctldev,
                                      struct seq_file *s,
                                      unsigned selector);
    void (*pin_config_config_dbg_show)(struct pinctrl_dev *pctldev,
                                       struct seq_file *s,
                                       unsigned long config);
};
```

函数用途：

- `pin_config_get/set()`：查询或设置一个 pin。
- `pin_config_group_get/set()`：查询或设置整个 group；i.MX 4.1.15 实现没有提供这两个回调。
- `pin_config_dbg_parse_modify()`：可选 debugfs 文本解析入口，不是普通 DT 解析入口。
- `pin_config_dbg_show()`：显示一个 pin 的配置。
- `pin_config_group_dbg_show()`：显示一个 group 的配置；i.MX 通过遍历组内 pin 实现。
- `pin_config_config_dbg_show()`：按驱动约定显示单个配置值。
- `is_generic`：仅在 generic 参数语义适用时置为 `true`，不会自动把原始寄存器编码转换为通用格式。

# 4 Provider：i.MX6ULL 控制器 Probe

## 4.1 从 Platform 驱动进入

### 4.1.1 `imx6ul_pinctrl_probe()`

**主要功能：** 按照 IOMUXC 节点的 `compatible` 找到对应 SoC 引脚表，再调用共用初始化函数。

```c
static int imx6ul_pinctrl_probe(struct platform_device *pdev)
{
    const struct of_device_id *match;
    struct imx_pinctrl_soc_info *pinctrl_info;

    match = of_match_device(imx6ul_pinctrl_of_match, &pdev->dev);
    if (!match)
        return -ENODEV;

    pinctrl_info = (struct imx_pinctrl_soc_info *)match->data;
    return imx_pinctrl_probe(pdev, pinctrl_info);
}
```

例如主 IOMUXC 使用 `"fsl,imx6ul-iomuxc"`，匹配 `imx6ul_pinctrl_info`；ULL SNVS 控制器使用 `"fsl,imx6ull-iomuxc-snvs"`，匹配另一份引脚数据。

`platform_driver_register()` 注册 Platform 驱动；`pinctrl_register()` 注册 pinctrl 控制器。这是两种不同的注册。

## 4.2 `imx_pinctrl_probe()` 做什么

**主要功能：** 准备 SoC 数据、描述符、寄存器映射和设备树 group，然后将 provider 注册给 pinctrl 核心。

主流程：

```text
校验 info/pins
    ↓
分配 pinctrl_desc、ipctl、pin_regs
    ↓
映射 IOMUXC 主寄存器
    ↓
填充三类 ops
    ↓
解析 function/group/fsl,pins
    ↓
设置 driver data
    ↓
pinctrl_register()
```

常见内部对象：

- `ipctl`：控制器私有对象，含主寄存器基址、SoC 信息及 `pinctrl_dev`。
- `info->groups[]`：解析后的 group 和 PAD 数据。
- `info->functions[]`：解析后的 function 与组名。
- `info->pin_regs[]`：以 pin number 索引的 MUX/PAD 偏移表。

这些对象使后续 ops 能根据 selector 或 pin number 定位寄存器。

### 4.2.1 主寄存器映射

**主要功能：** 将设备树 `reg` 描述的物理 IOMUXC 区域映射成内核可访问的 I/O 虚拟地址。

```c
res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
ipctl->base = devm_ioremap_resource(&pdev->dev, res);
if (IS_ERR(ipctl->base))
    return PTR_ERR(ipctl->base);
```

主域基址由 `iomuxc@020e0000` 的资源提供。后续 `writel()` 用 `ipctl->base + offset` 访问寄存器。这里使用 devm API，资源随设备解绑自动释放。

共用代码还支持可选 `fsl,input-sel` 独立输入选择基址。但 4.1.15 的实现使用 `IS_ERR()` 检查 `of_iomap()` 结果；`of_iomap()` 失败返回 `NULL`，所以该检查不能识别失败。另外它不是 devm API，当前路径没有显式 `iounmap()`。ALPHA 主 IOMUXC 不走此可选分支。

### 4.2.2 填充描述符并注册

**主要功能：** 把引脚描述和共用操作函数交给核心，生成之后可被消费者引用的 `pinctrl_dev`。

```c
imx_pinctrl_desc->name = dev_name(&pdev->dev);
imx_pinctrl_desc->pins = info->pins;
imx_pinctrl_desc->npins = info->npins;
imx_pinctrl_desc->pctlops = &imx_pctrl_ops;
imx_pinctrl_desc->pmxops = &imx_pmx_ops;
imx_pinctrl_desc->confops = &imx_pinconf_ops;
imx_pinctrl_desc->owner = THIS_MODULE;

ipctl->info = info;
ipctl->dev = info->dev;
platform_set_drvdata(pdev, ipctl);
ipctl->pctl = pinctrl_register(imx_pinctrl_desc, &pdev->dev, ipctl);
```

最后的 `ipctl` 参数是操作集回调以后通过 `pinctrl_dev_get_drvdata()` 取回的私有数据。注册失败在本版本表现为 `NULL`。

## 4.3 Probe 中解析控制器 DTS

### 4.3.1 `imx_pinctrl_probe_dt()`

**主要功能：** 统计 IOMUXC 下的 function/group 节点，为它们分配数组，再调用子函数填充内容。

本 BSP 采用：

```text
iomuxc
    └── function 容器
            └── group
                    └── fsl,pins
```

函数把 IOMUXC 的子节点数作为 `nfunctions`，累计 function 子节点数作为 `ngroups`，然后分配 `info->functions` 与 `info->groups`。

### 4.3.2 `imx_pinctrl_parse_functions()`

**主要功能：** 记录 function 名和其 group 名，并逐个请求解析 group 的 PAD 属性。

例如父节点 `imx6ul-evk` 成为 function 名；子节点 `uart1grp` 成为组名。组名数组保存节点名指针，随后调用 `imx_pinctrl_parse_groups()`。

### 4.3.3 `imx_pinctrl_parse_groups()`

**主要功能：** 读取一个 group 的 `fsl,pins`，把宏展开的偏移、复用模式、输入选择和 PAD 配置保存到驱动数据结构。

i.MX6ULL 主域每条 `fsl,pins` 为 6 个 `u32`，即 24 字节：

```text
mux_reg, conf_reg, input_reg, mux_mode, input_val, config
```

解析后保存到 `struct imx_pin` 和 `info->pin_regs[]`。例如 UART1 RX 宏中的 `input_reg=0x0624`、`input_val=3` 会被保存，之后由 `imx_pmx_set()` 使用。

**源码注意：** 当前 4.1.15 代码中，`imx_pinctrl_parse_functions()` 没有检查 `func->groups` 分配结果，也忽略 `imx_pinctrl_parse_groups()` 返回值；`imx_pinctrl_probe_dt()` 又忽略 `imx_pinctrl_parse_functions()` 的返回值。因此错误的组属性未必能正确传回 probe。设备树数据必须与 SoC 引脚表严格匹配。

# 5 Consumer：`pinctrl_bind_pins()` 调用链

## 5.1 为什么设备核心先绑定引脚

### 5.1.1 `really_probe()`

**主要功能：** 驱动和设备匹配后，设备核心在调用设备驱动 `probe()` 前先尝试绑定 pinctrl 状态。

`drivers/base/dd.c` 的顺序可简化为：

```c
dev->driver = drv;

ret = pinctrl_bind_pins(dev);
if (ret)
    goto probe_failed;

/* 之后才执行 bus->probe() 或 drv->probe() */
```

所以 UART 驱动开始 probe 前，设备核心已经尝试选择 default 引脚状态。

## 5.2 `dev->pins` 保存什么

### 5.2.1 `struct dev_pin_info`

**主要功能：** 在 `struct device` 中保存 Pinctrl 句柄和常用状态句柄。

`include/linux/device.h` 中，`dev->pins` 是 `struct dev_pin_info *`。4.1.15 的结构定义为：

```c
struct dev_pin_info {
    struct pinctrl *p;
    struct pinctrl_state *default_state;
#ifdef CONFIG_PM
    struct pinctrl_state *sleep_state;
    struct pinctrl_state *idle_state;
#endif
};
```

这个版本没有 `init_state` 成员。

以 UART1 为例：

- `p`：UART1 的状态册。
- `default_state`：状态册中 `"default"` 的状态句柄。
- `sleep_state`、`idle_state`：启用 PM 时找到的可选状态句柄。

**保存句柄不等于选择状态。** 此函数会选择 default；sleep 和 idle 只查找、保存，不自动切换。

## 5.3 `pinctrl_bind_pins()`

### 5.3.1 主要功能

**主要功能：** 为设备申请 Pinctrl 句柄，找出 default 状态并选择它；之后缓存可选 sleep/idle 状态。

简化流程：

```text
分配 dev->pins
    ↓
devm_pinctrl_get(dev)
    ↓
lookup "default"
    ↓
select default（真正应用 MUX 和 PAD 设置）
    ↓
lookup "sleep" 和 "idle"（不在此处应用）
```

### 5.3.2 逐步理解获取句柄

源码核心：

```c
dev->pins->p = devm_pinctrl_get(dev);
if (IS_ERR(dev->pins->p)) {
    ret = PTR_ERR(dev->pins->p);
    goto cleanup_alloc;
}
```

用 UART1 举例：`dev` 是 UART1 的设备对象；`devm_pinctrl_get()` 的任务是拿到该设备对应的 `struct pinctrl *`。`devm_` 表示句柄由设备资源管理机制跟踪，探测失败或设备解绑时可以自动释放。

消费者 API 失败用 `ERR_PTR()`，因此代码使用 `IS_ERR()` / `PTR_ERR()`。不要和 `pinctrl_register()` 失败返回 `NULL` 的规则混淆。

### 5.3.3 查找 default 并执行

源码核心：

```c
dev->pins->default_state = pinctrl_lookup_state(dev->pins->p,
                                                PINCTRL_STATE_DEFAULT);
if (IS_ERR(dev->pins->default_state)) {
    ret = 0;
    goto cleanup_get;
}

ret = pinctrl_select_state(dev->pins->p,
                           dev->pins->default_state);
```

对 DTS 的 `pinctrl-names = "default"`，`pinctrl_lookup_state()` 找到对应状态对象。接下来 `pinctrl_select_state()` 才会应用它的 setting。

若没有 default 状态或选择失败，该实现会清理句柄，但除了 `-EPROBE_DEFER` 外，其余错误最终被转成 `0` 返回。因此外设驱动 probe 成功本身不能证明 pinctrl 设置成功，应结合日志和硬件状态判断。

### 5.3.4 查找 sleep/idle

**主要功能：** 在 PM 开启时保存可选状态，留给后续电源管理代码使用。

`pinctrl_bind_pins()` 对 sleep/idle 调用 `pinctrl_lookup_state()`，不调用 `pinctrl_select_state()`。需要切换时，应由相关 suspend/resume 或驱动代码显式选择状态。

# 6 句柄、Map、State 与 Setting 如何建立

## 6.1 `devm_pinctrl_get()` 到 `create_pinctrl()`

### 6.1.1 主要功能

**主要功能：** 若设备已有 Pinctrl 句柄，则增加其引用计数；否则创建句柄，解析映射，并生成状态及 setting。

调用关系：

```text
devm_pinctrl_get(dev)
    └── pinctrl_get(dev)
          ├── find_pinctrl(dev)：找到则复用
          └── create_pinctrl(dev)：未找到则创建
```

### 6.1.2 `create_pinctrl()`

**主要功能：** 分配消费者的 `struct pinctrl`，调用 `pinctrl_dt_to_map()`，再把匹配消费者的 map 转换成状态和 setting。

这个函数返回 `struct pinctrl *`：

- 成功：返回新句柄。
- 失败：返回 `ERR_PTR(error)`。

执行顺序：

1. 分配 `struct pinctrl` 并初始化 state、DT map 链表。
2. 调用 `pinctrl_dt_to_map(p)` 解析设备树状态并登记映射。
3. 遍历核心映射表，按 `dev_name` 找到属于当前设备的 map。
4. 逐条调用 `add_setting()`。
5. 全部成功后把句柄加入全局 pinctrl handle 列表并返回。

这里的“map 表全局可查找”指运行时核心中的列表，不是 DTB 编译产物中已经有一个 `struct pinctrl_map` 数组。

## 6.2 `pinctrl_dt_to_map()`

### 6.2.1 主要功能

**主要功能：** 从消费者设备树节点读取 `pinctrl-N` 和 `pinctrl-names`，解析 phandle 并调用对应控制器的回调生成 map。

对 UART1：

```dts
pinctrl-names = "default", "sleep";
pinctrl-0 = <&pinctrl_uart1>;
pinctrl-1 = <&pinctrl_uart1_sleep>;
```

函数遍历 `pinctrl-0`、`pinctrl-1`，将索引分别关联到 default/sleep，再对每个 phandle 调用转换路径。

函数返回 `int`，不是 `struct pinctrl *`。成功返回 `0`；失败返回负错误码。`create_pinctrl()` 才将该错误包装为 `ERR_PTR()`。

### 6.2.2 如何找到控制器并调用驱动

每个 phandle 对应一个 pin 配置节点。`dt_to_map_one_config()` 从该节点向上找已经注册的控制器，接着调用：

```c
pctldev->desc->pctlops->dt_node_to_map(...)
```

对本板的 `uart1grp`，最终进入 `imx_dt_node_to_map()`。若 provider 还未注册，消费者路径可返回 `-EPROBE_DEFER`，设备核心稍后重试。

### 6.2.3 `add_setting()`：map 变成可执行项

**主要功能：** 按照 map 中的状态名建立/查找 state，找到对应 provider，并把 map 的字符串转换为 selector 或 pin number。

例如：

- `function = "imx6ul-evk"` → function selector。
- `group = "uart1grp"` → group selector。
- `"MX6UL_PAD_UART1_TX_DATA"` → 控制器 pin number。

若 map 的控制器名尚无对应 `pinctrl_dev`，普通消费者路径返回 `-EPROBE_DEFER`。

setting 创建成功时仍只是建立软件对象。硬件要等状态被选择后才应用。

## 6.3 `pinctrl_select_state()`：什么时候真的写硬件

### 6.3.1 主要功能

**主要功能：** 遍历所选状态中的 setting，按类型调用 pinmux 或 pinconf 核心，最终进入控制器回调。

```text
PIN_MAP_TYPE_MUX_GROUP
    → pinmux_enable_setting()
        → 申请组内 pin
        → imx_pmx_set()
            → 写 MUX 和输入选择寄存器

PIN_MAP_TYPE_CONFIGS_PIN
    → pinconf_apply_setting()
        → imx_pinconf_set()
            → 写该 PAD 的电气配置寄存器
```

应用所有 setting 成功后，核心才把该状态记录为当前状态。如果中途失败，核心会执行有限回滚；寄存器写入不是原子事务，不应假设所有旧值都能还原。

# 7 深入理解 `imx_dt_node_to_map()`

## 7.1 先用一句话理解

**主要功能：** 把一个 i.MX group 转换为 pinctrl 核心使用的数组：固定一条“整组复用” map，再为每个需要 PAD 配置的引脚各增加一条“单引脚配置” map。

该函数只生成软件映射，不写寄存器。

## 7.2 函数参数与返回值

```c
static int imx_dt_node_to_map(struct pinctrl_dev *pctldev,
                              struct device_node *np,
                              struct pinctrl_map **map,
                              unsigned *num_maps);
```

| 参数 | 含义 |
| --- | --- |
| `pctldev` | 调用该回调的 IOMUXC 控制器 |
| `np` | 当前配置组节点，例如 `uart1grp` |
| `map` | 二级指针，用来把新分配数组的地址返回给调用者 |
| `num_maps` | 输出数组中的 map 数量 |

成功返回 `0`；找不到组或父节点时返回 `-EINVAL`；分配失败返回 `-ENOMEM`。

### 7.2.1 为什么 `map` 是二级指针

调用方持有一个 map 指针变量，需要回调把新数组首地址写回该变量，因此传 `&map`：

```text
调用方的 map 变量 ──┐
                    └── 回调通过 *map 写入数组首地址
```

这不是二维数组。二级指针是 C 函数返回“指针和数量”时常见的输出参数形式。

## 7.3 输入组来自哪里

**主要功能：** 说明回调拿到的是已经解析的组节点，并复用 provider probe 阶段保存的数据。

UART1 的 `pinctrl-0` phandle 指向 `uart1grp`，所以回调的 `np->name` 是 `"uart1grp"`。provider probe 早先已把 `fsl,pins` 解析进 `info->groups[]`。

回调通过 `imx_pinctrl_find_group_by_name(info, np->name)` 在已解析数组里查找 group。匹配的是节点名，不是 label `pinctrl_uart1`，也不是完整节点路径。

```text
provider probe：DTS fsl,pins → info->groups[]
consumer 获取句柄：phandle → np=uart1grp → 查找 info->groups[]
```

## 7.4 数一数要生成几个 Map

### 7.4.1 为什么从 1 开始

**主要功能：** 先为整组复用操作预留一条 map，再按需要为 PAD 配置增加条目。

源码的逻辑为：

```c
map_num = 1;
for (i = 0; i < grp->npins; i++) {
    if (!(grp->pins[i].config & IMX_NO_PAD_CTL))
        map_num++;
}
```

公式：

```text
map 数量 = 1 条 MUX_GROUP + 需要 PAD 配置的 pin 数
```

UART1 组有 TX、RX 两个 pin，二者都需要配置：

```text
map_num = 1 + 2 = 3
```

即使所有引脚都有 `NO_PAD_CTL`，也仍然有一条 MUX map。

### 7.4.2 i.MX 实际生成的是 `CONFIGS_PIN`

本驱动每个需要配置的 PAD 都生成：

```c
PIN_MAP_TYPE_CONFIGS_PIN
```

不是一条 `PIN_MAP_TYPE_CONFIGS_GROUP`。某些其他驱动/手工映射可以使用 group pinconf，但不能把它说成此 i.MX 回调的行为。

## 7.5 分配数组并填写第一条 MUX Map

### 7.5.1 分配和输出地址

**主要功能：** 一次分配连续的 map 数组，并通过输出参数返回数组首地址和元素数量。

```c
new_map = kmalloc(sizeof(struct pinctrl_map) * map_num, GFP_KERNEL);
if (!new_map)
    return -ENOMEM;

*map = new_map;
*num_maps = map_num;
```

`kmalloc()` 不清零内存，因此回调应只读取明确填写过的字段；调用者根据返回码判断输出是否有效。

### 7.5.2 MUX map 内容

**主要功能：** 为整组建立一条 MUX 映射，描述 function 和 group 的关系。

回调取得配置节点的直接父节点，并填写：

```c
new_map[0].type = PIN_MAP_TYPE_MUX_GROUP;
new_map[0].data.mux.function = parent->name;
new_map[0].data.mux.group = np->name;
```

UART1 例子中：

```text
function = "imx6ul-evk"
group    = "uart1grp"
```

`of_get_parent()` 取得的节点引用使用完后通过 `of_node_put()` 释放。map 保存节点名称指针，不复制名称文本。

## 7.6 填写每个 PAD 的配置 Map

### 7.6.1 `new_map++`：移动写入游标

**主要功能：** 让局部游标跳过第 0 项 MUX map，准备从第 1 项开始填写配置 map。

```c
new_map++;
```

这只移动局部 `new_map`，调用方的 `*map` 仍指向数组首元素：

```text
*map → [0: MUX] [1: 配置] [2: 配置]
                    ↑
                 new_map
```

### 7.6.2 `i` 和 `j` 分别遍历什么

**主要功能：** 用 `i` 遍历所有 PAD，用 `j` 连续写入实际生成的配置 map。

- 遇到 `NO_PAD_CTL`：`i` 前进，跳过配置 map，`j` 不变。
- 需要 PAD 配置：写入 `new_map[j]`，然后 `j++`。

因此被跳过的 PAD 不会在 map 数组中留下空洞。

### 7.6.3 配置 Map 的内容

**主要功能：** 把一个 PAD 的 pin name 和原始配置值放入一个单引脚 pinconf map。

关键赋值：

```c
new_map[j].type = PIN_MAP_TYPE_CONFIGS_PIN;
new_map[j].data.configs.group_or_pin =
        pin_get_name(pctldev, grp->pins[i].pin);
new_map[j].data.configs.configs = &grp->pins[i].config;
new_map[j].data.configs.num_configs = 1;
```

对 UART1 TX：

```text
group_or_pin = "MX6UL_PAD_UART1_TX_DATA"
configs      = 指向 TX 组数据里的 config
num_configs  = 1
```

`configs` 没有复制；它借用长期存在的 `info->groups` 数据。`NO_PAD_CTL` 只跳过 pinconf，不会把 PAD 从 MUX group 中移除。

## 7.7 UART1 的完整 Map 示例

### 7.7.1 输入 DTS 配置

```dts
pinctrl_uart1: uart1grp {
    fsl,pins = <
        MX6UL_PAD_UART1_TX_DATA__UART1_DCE_TX 0x1b0b1
        MX6UL_PAD_UART1_RX_DATA__UART1_DCE_RX 0x1b0b1
    >;
};
```

### 7.7.2 回调输出

**主要功能：** 把“两个 PAD 的 DTS 行”转换成核心可分别执行的三条映射。

```text
map[0]：PIN_MAP_TYPE_MUX_GROUP
        function = "imx6ul-evk"
        group    = "uart1grp"

map[1]：PIN_MAP_TYPE_CONFIGS_PIN
        pin      = "MX6UL_PAD_UART1_TX_DATA"
        config   = TX 的 0x1b0b1

map[2]：PIN_MAP_TYPE_CONFIGS_PIN
        pin      = "MX6UL_PAD_UART1_RX_DATA"
        config   = RX 的 0x1b0b1
```

这只是结构示意。map 的 `dev_name`、状态名和控制器名随后由 `dt_remember_or_free_map()` 补充。

## 7.8 返回后谁负责什么

### 7.8.1 注册 Map 与创建 Setting

**主要功能：** 说明 i.MX 回调返回后，核心怎样把映射变成 UART1 的状态和 setting。

调用链：

```text
imx_dt_node_to_map()
    返回 map 数组
        ↓
dt_remember_or_free_map()
    补 dev_name/state/ctrl_dev_name，并登记 map
        ↓
create_pinctrl() 遍历匹配 UART1 的 map
        ↓
add_setting()
    map 名称 → provider、selector、pin number
        ↓
default state 的 settings 链表
```

在 `add_setting()` 中，MUX map 由 `pinmux_map_to_setting()` 将 function/group 名称转换为 selector；CONFIGS_PIN map 由 `pinconf_map_to_setting()` 将 pin name 转为 pin number。

### 7.8.2 选择 default 后才写寄存器

**主要功能：** 将 map/setting 的软件准备阶段与实际硬件配置阶段分开。

`pinctrl_bind_pins()` 选择 default 后：

```text
MUX_GROUP setting
    → pinmux_enable_setting()
        → imx_pmx_set()
            → 写 MUX 和输入选择寄存器

每条 CONFIGS_PIN setting
    → pinconf_apply_setting()
        → imx_pinconf_set()
            → 写对应 PAD 配置寄存器
```

因此：

- DTS 编译不会调用 `imx_dt_node_to_map()`。
- `imx_dt_node_to_map()` 不写寄存器。
- `create_pinctrl()` 建立 setting，但不等于选择 default。
- `pinctrl_select_state()` 才使相应 setting 生效。

## 7.9 错误和内存管理

### 7.9.1 回调内错误

**主要功能：** 区分 map 转换各步骤的失败点。

| 失败位置 | 返回值 | 资源处理 |
| --- | --- | --- |
| 找不到 group | `-EINVAL` | 尚未分配 map |
| `kmalloc()` 失败 | `-ENOMEM` | 无 map 可释放 |
| 找不到父节点 | `-EINVAL` | 释放刚分配的顶层 map |

父节点失败发生在输出地址已写入之后，但当前调用方发现负返回值就返回，不会使用这些输出。调用约定仍是仅在成功时接管输出。

### 7.9.2 谁释放什么

**主要功能：** 明确顶层 map 与组数据中被借用的指针由谁管理。

| 对象 | 分配/所有者 | 释放方式 |
| --- | --- | --- |
| 顶层 `pinctrl_map[]` | `imx_dt_node_to_map()` | 核心调用 `imx_dt_free_map()`，内部 `kfree(map)` |
| `configs` 指针所指的 PAD 成员 | i.MX group 数据 | 随控制器私有数据生命周期管理，不单独释放 |
| function/group 名称 | 设备树节点 | 不由 `dt_free_map()` 释放 |
| map 管理链表节点 | pinctrl DT 核心 | `pinctrl_dt_free_maps()` 清理 |

`dt_free_map()` 不是把 PAD 恢复到旧状态；释放 map 只是回收软件映射内存。

# 8 三个操作集在 UART1 例子中的执行

## 8.1 `pinctrl_ops`：查询组与转换设备树

**主要功能：** 提供核心建立和检查映射所需的 group 数据。

i.MX 实现：

- `imx_get_groups_count()`：返回 `info->ngroups`。
- `imx_get_group_name()`：根据 selector 返回 group 名。
- `imx_get_group_pins()`：返回 group 的 pin number 数组和数量。
- `imx_pin_dbg_show()`：输出控制器设备名。
- `imx_dt_node_to_map()`：把 group 转为 map。
- `imx_dt_free_map()`：释放 map 数组。

示例：核心收到 group selector 后调用 `imx_get_group_pins()`，得到 UART1 TX/RX 的内部 pin number，随后 pinmux 核心申请这些 pin。

### 8.1.1 组查询回调示例

**主要功能：** 将核心传入的组 selector 转换成组信息，供后续申请引脚或显示调试状态。

```c
static int imx_get_group_pins(struct pinctrl_dev *pctldev,
                              unsigned selector,
                              const unsigned **pins,
                              unsigned *npins)
{
    struct imx_pinctrl *ipctl = pinctrl_dev_get_drvdata(pctldev);
    const struct imx_pinctrl_soc_info *info = ipctl->info;

    if (selector >= info->ngroups)
        return -EINVAL;

    *pins = info->groups[selector].pin_ids;
    *npins = info->groups[selector].npins;
    return 0;
}
```

以 UART1 为例，成功后 `*pins` 指向保存 TX/RX pin number 的数组，`*npins` 为 2。函数不复制或释放该数组，也不写 MUX 寄存器；它只是回答“这个组里有哪些 pin”。

`imx_get_groups_count()` 与 `imx_get_group_name()` 分别回答“有多少组”和“给定索引叫什么”。其中 `imx_get_group_name()` 没有独立越界检查，核心应传入有效 selector。

### 8.1.2 设备树转换和释放

**主要功能：** `imx_dt_node_to_map()` 生成 map；`imx_dt_free_map()` 释放这个数组。这对函数操作的是软件内存，不负责应用或撤销硬件状态。

例如 UART1 两个 PAD 都需要配置时，转换产生 3 条 map：一条组 MUX map 加两条单 pin 配置 map。核心使用完映射后调用释放回调；i.MX 实现只需 `kfree(map)`，因为配置值和名称是借用的长期数据。

## 8.2 `pinmux_ops`：选择复用功能

**主要功能：** 描述可用复用功能，并在状态应用时将 group 设为指定复用模式。

i.MX 实现：

- `imx_pmx_get_funcs_count()`：返回 `info->nfunctions`。
- `imx_pmx_get_func_name()`：selector → function name。
- `imx_pmx_get_groups()`：返回该 function 的 group 名列表。
- `imx_pmx_set()`：遍历组内 PAD，写 MUX 和必要的输入选择寄存器。
- `imx_pmx_gpio_request_enable()`：仅特定共享寄存器布局可用。
- `imx_pmx_gpio_set_direction()`：特定共享布局的缓冲方向控制。

本版没有实现 `request`、`free`、`gpio_disable_free`。核心仍然管理软件 pin 所有权；未实现意味着驱动不提供额外回调。

UART1 例子：TX 的 MUX offset 为 `0x0084`，RX 为 `0x0088`；RX 的输入选择 offset 为 `0x0624`，值为 `3`。这里不走共享寄存器 GPIO 辅助分支。

### 8.2.1 `imx_pmx_set()` 示例

**主要功能：** 核心选择 MUX setting 时，按组内保存的数据逐个设置 PAD 的复用模式，并连接需要的输入选择路径。

```c
static int imx_pmx_set(struct pinctrl_dev *pctldev,
                       unsigned selector,
                       unsigned group);
```

- `selector`：function 索引。
- `group`：group 索引。
- 返回 `0` 表示设置成功；遇到不支持复用的引脚时返回 `-EINVAL`。

例如 UART1 TX 在宏中保存 MUX 偏移 `0x0084`、模式 `0`，RX 保存偏移 `0x0088`、模式 `0`。i.MX6ULL 主域写入 MUX 寄存器；RX 还会向输入选择寄存器偏移 `0x0624` 写入 `3`。

该函数可以在循环中已经写入部分引脚后才遇到错误，源码没有保存所有旧寄存器值用于完整回滚，所以整组操作不是原子事务。

### 8.2.2 GPIO 辅助回调的适用范围

**主要功能：** 说明 `gpio_request_enable()` 和 `gpio_set_direction()` 是控制器特定的 GPIO/pinctrl 协同回调，并不是任意芯片 GPIO 操作都会执行的通用寄存器接口。

i.MX 共用实现要求 `SHARE_MUX_CONF_REG` 标志：

- `imx_pmx_gpio_request_enable()` 查找该引脚的 GPIO 模式并设置共享寄存器。
- `imx_pmx_gpio_set_direction()` 调整特定硬件的输入/输出缓冲位。
- `gpio_disable_free()` 在 i.MX 操作表中未实现。

i.MX6ULL 主 IOMUXC 没有该共享寄存器标志，调用这些实现会返回 `-EINVAL`。因此本板常规 GPIO 复用应由正确的 `fsl,pins` GPIO 宏描述，GPIO 方向和数据再由 GPIO 控制器管理。

## 8.3 `pinconf_ops`：PAD 电气属性

**主要功能：** 读写 PAD 电气配置，并提供调试显示。

i.MX 实现：

- `imx_pinconf_get()`：读取指定 PAD 的 conf 寄存器。
- `imx_pinconf_set()`：将原始配置写入 conf 寄存器。
- `imx_pinconf_dbg_show()`：读取单 pin 配置并十六进制显示。
- `imx_pinconf_group_dbg_show()`：遍历 group 并显示每个 PAD。

未实现 group get/set、debug parse/modify 或 `is_generic`。`imx_pinconf_set()` 在 UART1 TX 上写 `base + 0x0310`，RX 上写 `base + 0x0314`。

### 8.3.1 `imx_pinconf_set()` 示例

**主要功能：** 把一个 PAD 的原始配置值写入它的配置寄存器。该接口控制电气属性，不负责把 PAD 复用到 UART 或 GPIO。

```c
static int imx_pinconf_set(struct pinctrl_dev *pctldev,
                           unsigned pin_id,
                           unsigned long *configs,
                           unsigned num_configs);
```

通过 UART1 TX 举例，setting 给出 pin number 和指向 `0x1b0b1` 的单项配置数组；回调查找 `conf_reg=0x0310`，然后写到 `ipctl->base + 0x0310`。UART1 RX 对应偏移为 `0x0314`。

在 i.MX6ULL 主域，配置数组是该驱动约定的原始 PAD 值，不是多个 generic pinconf 参数的打包列表。正常映射每个 PAD 只有一个配置项。

### 8.3.2 读回和调试显示

**主要功能：** `imx_pinconf_get()` 读取当前配置；两个 debug show 回调把读取结果转为调试文本。

- `imx_pinconf_get()`：读取 `conf_reg`，将值写入 `*config`；没有有效配置寄存器时返回 `-EINVAL`。
- `imx_pinconf_dbg_show()`：单 pin 读取并输出十六进制值或 `N/A`。
- `imx_pinconf_group_dbg_show()`：遍历组内 pin，逐个调用读取路径后显示名称和值。

这些回调不修改硬件。该版本的 group debug 回调有一个边界判断 `group > ngroups`，没有排除 `group == ngroups`；核心正常传有效 selector，但这个检查不适合作为新代码的完整边界验证范例。

## 8.4 状态切换的执行顺序

**主要功能：** 把三类操作集按发生时机串起来，避免误以为全部函数都会在 probe 时依次调用。

```text
解析 group：
    pctlops 的 DT 转换与查询函数

建立 MUX setting：
    pinmux 名称解析、group/pin 查询

应用 default：
    pinmux_enable_setting → imx_pmx_set
    pinconf_apply_setting → imx_pinconf_set

查看 debugfs：
    按读取的 debug 文件调用对应显示函数
```

操作表里列出的函数有不同触发条件。比如 `pin_dbg_show()` 和 `imx_pinconf_dbg_show()` 是调试读取时使用，不是 UART 每次 probe 都必然调用。

# 9 调试、常见误区与学习路线

## 9.1 常见误区

1. **把 `pinctrl_uart1` 当成控制器。** 它只是 phandle label；provider 是 IOMUXC。
2. **认为 DTB 编译时生成了 `struct pinctrl_map`。** map 在内核运行时获取 Pinctrl 句柄时转换生成。
3. **认为生成 map 就写了寄存器。** map/setting 是软件数据；状态选择才调用硬件回调。
4. **把 `pinctrl_dev` 和 `struct pinctrl` 混为一谈。** 前者代表 provider，后者是 consumer 句柄。
5. **认为一个 group 只有一条 config map。** i.MX 4.1.15 对每个 PAD 分别生成 `CONFIGS_PIN`。
6. **认为 sleep 状态会自动应用。** 本版本 bind 时只 lookup sleep/idle，不选择它们。
7. **认为 GPIO mux 等于 GPIO 已可输出。** 还需 GPIO 控制器设置方向和电平。
8. **认为 probe 成功证明 pinctrl 默认配置成功。** `pinctrl_bind_pins()` 会把多数错误处理成继续探测。
9. **把新版 `strict` 或 `init_state` 直接套进 4.1.15。** 应以目标源码为准。

## 9.2 在目标板上查看状态

启用并挂载 debugfs 后，可检查：

```sh
ls /sys/kernel/debug/pinctrl
cat /sys/kernel/debug/pinctrl/pinctrl-devices
cat /sys/kernel/debug/pinctrl/pinctrl-maps
cat /sys/kernel/debug/pinctrl/pinctrl-handles
```

控制器目录下通常还有 `pins`、`pingroups`、`pinmux-functions`、`pinmux-pins` 和 pinconf 显示文件；具体内容取决于内核配置与驱动实现。这些命令在目标 Linux 系统运行，不是在 Windows 笔记仓库中运行。

排查顺序：

1. 确认启动时加载的是更新后的 DTB。
2. 确认 IOMUXC provider 已匹配并注册。
3. 确认消费者的 `pinctrl-names` 与 `pinctrl-N` 对应关系正确。
4. 检查 map/handle 中的状态、group 和 pin。 
5. 检查引脚是否被其他功能占用。
6. 对照参考手册检查 MUX、input select 和 PAD conf 寄存器。
7. 最后检查 UART 配置、原理图和板上信号。

## 9.3 新手建议阅读顺序

先掌握以下四句话，再读具体回调：

1. DTS 说“设备想用哪些 pin”，SoC 驱动说“这些 pin 的寄存器在哪里”。
2. IOMUXC provider probe 先准备 group/function 数据并注册控制器。
3. 消费者获取句柄时，内核把设备树配置转换成 map 和 setting。
4. 选择 default/sleep 等状态时，核心才按 setting 调用 mux 和 pinconf 回调写寄存器。

遇到陌生函数，先问三个问题：

- 它是在读配置、组织软件对象，还是写硬件？
- 它操作的是 provider 还是 consumer？
- 以 UART1 为例，它拿到的对象是 `uart1grp`、`pinctrl_map`、`pinctrl_state`，还是寄存器地址？

按这个顺序阅读，`pinctrl_bind_pins()` 就不再是孤立函数名，而是“驱动 probe 前获取状态册、查找 default、选择并应用 default”的一段明确流程。

## 9.4 版本和资料范围

本文重点对应：

- Linux 4.1.15。
- `drivers/pinctrl/freescale/pinctrl-imx6ul.c`。
- `drivers/pinctrl/freescale/pinctrl-imx.c`。
- `drivers/pinctrl/core.c`、`devicetree.c`、`drivers/base/pinctrl.c` 与 `drivers/base/dd.c`。
- 正点原子 i.MX6ULL ALPHA 板 `imx6ull-alientek-emmc.dts`。

其他版本可能改变结构体字段、状态绑定顺序、错误处理和设备树绑定方式；跨版本使用时应重新对照目标版本源码。
