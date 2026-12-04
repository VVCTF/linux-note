# 1 输入子系统概述

本文以正点原子 i.MX6ULL ALPHA 板的 Linux 4.1.15 BSP 为源码背景。源码路径相对于内核源码根目录，不是本笔记仓库内的文件；其他内核版本和厂商 BSP 的实现可能不同。

输入子系统为按键、鼠标、触摸屏等设备提供统一的事件描述和传递机制。设备驱动负责与硬件交互，输入核心负责管理设备与处理器，事件处理层将事件提供给用户空间或内核中的消费者。

## 1.1 系统框架

```text
用户空间          应用程序 read()/poll() 等
    ↑
事件处理层        evdev、mousedev、joydev 等 input_handler
    ↑
input 核心层      管理设备、处理器、匹配关系和事件分发
    ↑
设备驱动层        按键、触摸屏、鼠标等具体设备驱动
    ↑
硬件设备          GPIO 按键、触摸控制器等
```

图中主要表示输入事件向上流动的方向；打开设备、配置 LED 等操作也可能向下传递。`evdev` 生成通用事件接口 `/dev/input/eventN`，并非所有事件处理器都使用同一种节点格式。

# 2 输入设备与节点

## 2.1 查看输入节点

目标 Linux 系统启用 input 核心、`CONFIG_INPUT_EVDEV` 和对应硬件驱动后，已匹配的输入设备通常会出现 `/dev/input/eventN`：

```sh
ls -l /dev/input
```

`eventN` 的编号由系统分配，可能随启动顺序、热插拔或配置变化，不能仅凭数字固定判断设备。节点还需要 devtmpfs、udev、mdev 或其他设备节点管理机制创建，且访问权限必须允许当前用户读取。

## 2.2 试探性读取节点

逐个选择候选节点，在读取时操作对应硬件，例如按下并释放板载按键：

```sh
cat /dev/input/event0
```

若操作该硬件时有输出，可初步判断该节点可能对应此设备；使用 `Ctrl+C` 结束。事件是二进制数据而非可读文本，可能出现乱码、终端控制字符，也可能因为没有事件而一直等待。对真实键盘输入的观察有隐私风险，不应在有敏感输入的环境下试探；必要时执行 `reset` 恢复终端。

这种方法只观察节点是否随操作产生数据，不能可靠解释事件内容；没有输出也不能单独证明节点不对应设备，还应检查权限、硬件和驱动状态。

## 2.3 使用 hexdump 查看二进制事件

```sh
hexdump -C /dev/input/event0
```

操作设备后观察十六进制输出，使用 `Ctrl+C` 结束。`-C` 以十六进制与字符列显示原始字节；节点仍是实时事件流，不是普通磁盘文件，显示也可能受工具缓冲影响。某些精简系统需要安装或启用支持 `-C` 的 `hexdump`。

evdev 要求单次读取缓冲区至少能容纳一条 `input_event`；不同 `hexdump` 实现及用户态 ABI 下，直接读取节点可能因读取长度或缓冲方式而失败、延迟输出。第 7.6 节介绍针对 i.MX6ULL 32 位环境先采集、再分析的方法。

在本 BSP 的 `include/uapi/linux/input.h` 中，用户空间事件的主要字段为：

```c
struct input_event {
    struct timeval time;
    __u16 type;
    __u16 code;
    __s32 value;
};
```

- `time`：事件时间，时间来源可受接口配置影响。
- `type`：事件类别，例如 `EV_KEY`。
- `code`：该类别下的具体编码，例如 `KEY_A`。
- `value`：事件值，例如按键的释放、按下或重复状态。

一次读取获得的是一个或多个结构体的字节。结构体长度、时间字段布局和字节序取决于目标架构及用户态 ABI，32 位与 64 位系统不能直接套用同一个字节偏移；在目标系统使用对应头文件编写程序解析更可靠。十六进制输出中的每一行也不必然对应一个事件。

## 2.4 使用 proc 信息确定对应关系

```sh
cat /proc/bus/input/devices
```

例如，某个系统可能显示：

```text
I: Bus=0019 Vendor=0000 Product=0000 Version=0000
N: Name="gpio-keys"
P: Phys=gpio-keys/input0
S: Sysfs=/devices/platform/gpio-keys/input/input1
H: Handlers=kbd event1
B: EV=3
B: KEY=10000000000000 0
```

各行的主要含义：

- `I`：总线、厂商、产品与版本标识；具体值由设备驱动填写。
- `N`：输入设备名称，对应 `input_dev->name`。
- `P`：物理路径标识；可能为空。
- `S`：设备在 sysfs 中的路径。
- `H`：已连接的处理器对应名称。此例中 `event1` 对应 `/dev/input/event1`，`kbd` 是另一个处理器的句柄名称，不是必须存在的 event 节点。
- `B`：能力位图，例如 `EV` 为事件类型，`KEY` 为按键编码；不同架构的位图显示分组可能不同。

先根据名称、物理路径和 sysfs 路径判断设备，再从同一记录的 `Handlers` 找到 `eventN`。示例不是固定板级输出。该文件依赖 procfs 和 `CONFIG_PROC_FS`；没有 `eventN` 时应检查 evdev 配置、处理器是否成功连接以及节点管理，而不是假定输入设备不存在。

# 3 input 核心数据结构与注册过程

## 3.1 三类对象

本 BSP 中，`include/linux/input.h` 定义了以下对象：

| 对象                     | 作用                         |
| ---------------------- | -------------------------- |
| `struct input_dev`     | 设备驱动向 input 核心描述一个输入设备及其能力 |
| `struct input_handler` | 描述一种事件处理接口及其匹配、连接和事件回调     |
| `struct input_handle`  | 描述一个已连接的设备与处理器之间的关系        |

一个设备可以连接多个处理器，一个处理器也可以连接多个设备；每个成功建立的连接分别有自己的 `input_handle`。匹配只是检查是否合适，成功执行 `connect` 并注册句柄后，连接关系才真正建立。

## 3.2 input_dev

`input_dev` 的 `name`、`id`、`evbit`、`keybit` 等字段描述设备名称、标识和能力；`h_list` 管理与此设备连接的句柄，`node` 用于加入全局设备链表 `input_dev_list`。能力位图及初始化方法见第 5 章。

## 3.3 input_handler

`input_handler` 的主要字段如下：

- `event`：接收一个事件，其参数为句柄、`type`、`code` 和 `value`。
- `events`：接收 `input_value` 数组和数量，批量处理事件。
- `filter`：可选事件过滤回调。
- `id_table`：设备标识及能力要求组成的匹配表。
- `match`：可选的进一步匹配回调；标识和位图检查通过后才调用。
- `connect`：匹配通过后建立连接。
- `disconnect`：撤销连接。
- `h_list`：此处理器关联的句柄链表；`node` 用于加入全局 `input_handler_list`。

本 BSP 的核心分发逻辑位于 `drivers/input/input.c` 的 `input_to_handler()`：存在 `events` 时优先批量调用；否则才逐个调用 `event`。`event` 和 `events` 回调执行时持有设备事件自旋锁且中断被禁用，不能睡眠。

## 3.4 evdev 通用事件处理器

`drivers/input/evdev.c` 实现通用事件接口。其 `evdev_handler` 设置了：

```text
event       → evdev_event
events      → evdev_events
connect     → evdev_connect
disconnect  → evdev_disconnect
id_table    → evdev_ids
```

该处理器没有设置 `match` 回调。`evdev_event()` 将单个事件包装后交给 `evdev_events()`；批量路径向打开该设备的客户端队列传递事件。一般情况下客户端各自接收事件，独占抓取时则受 grab 机制影响。

evdev 初始化和退出分别调用：

```c
input_register_handler(&evdev_handler);
input_unregister_handler(&evdev_handler);
```

注册 evdev 处理器不等于立即为所有可能的硬件创建节点。只有已有或后续注册的 `input_dev` 匹配并成功连接后，才会建立相应 evdev 设备。

## 3.5 input_register_handler 源码分析

本 BSP 的 `drivers/input/input.c` 中，接口为：

```c
int input_register_handler(struct input_handler *handler);
```

- `handler`：待注册的事件处理器，调用前须准备匹配表和必要回调。
- 返回 `0`：处理器注册成功；返回负错误码：注册过程中获取锁等操作失败。

按源码执行顺序整理：

1. `mutex_lock_interruptible(&input_mutex)` 获取 input 核心互斥锁；失败时直接返回错误。
2. `INIT_LIST_HEAD(&handler->h_list)` 初始化该处理器的句柄链表。
3. 把 `handler->node` 加入全局 `input_handler_list`。
4. 遍历全局 `input_dev_list`，对每个已注册设备调用 `input_attach_handler(dev, handler)`。
5. 调用 `input_wakeup_procfs_readers()`，随后释放互斥锁并返回。

第 4 步的每次连接尝试都独立进行：`input_attach_handler()` 先匹配，再调用 `connect`。本 BSP 的遍历不以单个设备连接失败作为整个 `input_register_handler()` 的返回错误；因此注册处理器返回成功不代表它已成功连接所有设备。非 `-ENODEV` 的连接错误由核心记录日志。

与之对称，后注册的设备在 `input_register_device()` 中遍历已有处理器，保证两种注册顺序都能尝试连接，具体见第 6 章。

## 3.6 input_handle 与双向链表

`input_handle` 的关键字段：

- `dev`：指向连接中的 `input_dev`。
- `handler`：指向连接中的 `input_handler`。
- `private`：供处理器保存自身数据；evdev 用它找到所属 `struct evdev`。
- `open`：句柄的打开计数，决定普通分发路径是否向该句柄传递事件。
- `d_node`：加入 **设备的** `dev->h_list`。
- `h_node`：加入 **处理器的** `handler->h_list`。

```text
input_dev A                         input_handler X
  h_list ── d_node [handle A-X] h_node ── h_list
                    │ dev → A
                    └ handler → X
```

从设备查其已连接处理器：遍历 `dev->h_list` 中的 `d_node`，再读取每个 `handle->handler`。从处理器查其已连接设备：遍历 `handler->h_list` 中的 `h_node`，再读取每个 `handle->dev`。不能交换这两个链表头；链表中存放的是句柄，不是直接存放另一端对象。

## 3.7 connect、句柄注册与断开

以本 BSP 的 `evdev_connect()` 为例，主要顺序为：

1. 分配输入字符设备次设备号，分配并初始化 `struct evdev`。
2. 设置 `eventN` 名称，填充内嵌 `evdev->handle` 的 `dev`、`handler` 和 `private`。
3. 调用 `input_register_handle()`，将句柄加入两端链表。
4. 初始化并添加字符设备，再通过 `device_add()` 注册对应的设备模型对象。
5. 失败时按已完成步骤逆序回滚；设备节点还依赖系统的节点管理机制。

`input_register_handle()` 在设备链表中通过 `d_node` 插入句柄，在处理器链表中通过 `h_node` 插入同一对象；过滤器句柄放在设备链表前部，普通处理器放在尾部。注册句柄本身并不等于已经打开：用户空间打开 evdev 后，evdev 才按需要打开 input 设备。

断开时 `evdev_disconnect()` 撤销设备、清理字符设备和次设备号，并调用 `input_unregister_handle()` 从两端链表移除句柄。该接口在移除后等待 RCU 读侧完成，再允许相关对象释放。链表访问受锁与 RCU 规则约束，不能在驱动中无保护地遍历或修改。

# 4 input 源码目录

## 4.1 按职责识别

本 BSP 的源码目录为 `drivers/input/`。判断文件属于哪一层应查看它注册的对象和功能，而不能仅凭文件名：

- 注册 `input_handler`、实现 `connect` 和事件回调：通常是事件处理层，例如 `evdev.c`。
- 申请、配置并注册 `input_dev`，同时操作硬件或接收硬件中断：通常是设备驱动层，例如 `keyboard/` 中的具体键盘驱动。
- 管理两类对象、匹配及分发：属于 input 核心，例如 `input.c`。
- 供设备驱动或核心调用的公共代码：属于辅助设施，不应强行归为具体硬件驱动或用户态事件处理器。

## 4.2 核心、处理器与辅助文件

| 文件                                  | 作用                                             |
| ----------------------------------- | ---------------------------------------------- |
| `input.c`                           | input 核心，负责设备和处理器注册、匹配、事件处理等                   |
| `evdev.c`                           | 通用事件处理器，提供 `eventN` 字符设备                       |
| `mousedev.c`                        | 鼠标兼容处理器，提供鼠标协议接口                               |
| `joydev.c`                          | 游戏杆兼容事件处理器                                     |
| `evbug.c`                           | 调试用 input handler，连接设备并记录事件；不是虚拟硬件生成器，可能记录敏感按键 |
| `input-compat.c`、`input-compat.h`   | 处理用户态 ABI 兼容，例如不同位宽进程的事件和位图转换                  |
| `input-mt.c`                        | 多点触控公共支持                                       |
| `input-polldev.c`                   | 为轮询式输入设备驱动提供辅助设施                               |
| `input-leds.c`                      | 部分较新版本提供 input 与 LED 子系统的桥接；本 BSP 的该目录中没有此文件   |
| `ff-core.c`                         | 力反馈核心支持                                        |
| `ff-memless.c`                      | 不在设备中保存效果的力反馈辅助实现；名称不表示不分配内存                   |
| `matrix-keymap.c`、`sparse-keymap.c` | 矩阵键盘和稀疏键码映射辅助代码                                |
| `apm-power.c`                       | 将特定输入电源事件桥接到旧式 APM 电源管理接口                      |

## 4.3 设备驱动子目录与构建文件

本 BSP 中，`keyboard/`、`mouse/`、`joystick/`、`tablet/`、`touchscreen/` 和 `misc/` 按设备类型组织驱动；`gameport/` 管理游戏端口相关支持，`serio/` 管理串行输入端口及相应驱动。其他内核版本还可能包含 `rmi4/`、`remotectl/` 等目录，实际内容以当前源码树为准。

`Kconfig` 定义配置选项，`Makefile` 根据配置选择编译目标。例如本 BSP 的 `CONFIG_INPUT_EVDEV` 选择 `evdev.o`，`CONFIG_INPUT_KEYBOARD` 选择 `keyboard/`。构建目录中的 `.o`、`.ko`、`modules.order` 和 `modules.builtin` 是编译产物或模块清单，不是与 `.c` 并列的独立源码功能；是否出现取决于构建状态和配置。

# 5 输入设备驱动编写步骤

本章先说明创建、初始化和注册 `input_dev`。示例只声明设备能力，不连接具体硬件，也不产生输入事件。GPIO 按键的引脚、资源和中断配置可结合 [GPIO 子系统](./08_gpio_subsystem.md)理解。

## 5.1 步骤一：分配 input_dev

```c
struct input_dev *input_allocate_device(void);
void input_free_device(struct input_dev *dev);
```

`input_allocate_device()` 分配并初始化 input 设备对象，成功返回指针，失败返回 `NULL`。尚未成功注册的设备由 `input_free_device()` 释放。

## 5.2 步骤二：初始化设备与能力

### 5.2.1 事件类型与具体编码

事件由 `type`、`code`、`value` 描述：`type` 表示类别，`code` 表示该类别中的具体项目，`value` 表示状态或数值。例如 `EV_KEY` 是按键类别，`KEY_A` 是该类别中的一个编码；只声明 `EV_KEY` 而没有声明具体按键，并不完整描述支持的按键能力。

本 BSP 的通用事件与编码定义位于 `include/uapi/linux/input.h`；不同版本可能拆分到 `input-event-codes.h`。设备树绑定头文件的组织随版本和厂商不同，不能将某个厂商专用的 `rk-input.h` 当作通用内核定义位置。

| 类型             | 值      | 作用                          |
| -------------- | ------ | --------------------------- |
| `EV_SYN`       | `0x00` | 同步事件，`SYN_REPORT` 标识一组事件的边界 |
| `EV_KEY`       | `0x01` | 按键和按钮的按下、释放及重复              |
| `EV_REL`       | `0x02` | 相对位移，如鼠标移动                  |
| `EV_ABS`       | `0x03` | 绝对坐标或轴值，如触摸位置               |
| `EV_MSC`       | `0x04` | 杂项事件，如扫描码                   |
| `EV_SW`        | `0x05` | 开关状态，如笔记本盖开合                |
| `EV_LED`       | `0x11` | LED 状态或控制                   |
| `EV_SND`       | `0x12` | 声音设备的控制                     |
| `EV_REP`       | `0x14` | 按键自动重复参数                    |
| `EV_FF`        | `0x15` | 力反馈控制                       |
| `EV_PWR`       | `0x16` | 电源相关事件类别                    |
| `EV_FF_STATUS` | `0x17` | 力反馈效果状态                     |

`EV_MAX` 为 `0x1f`，是类型编码范围上限；`EV_CNT` 为 `EV_MAX + 1`，表示位图可容纳的编码位置数，并非上述有效事件种类的数量。类别中间存在未使用的编码。

### 5.2.2 能力位图与状态位图

`struct input_dev` 通过 `BITS_TO_LONGS()` 分配足够的 `unsigned long` 数组保存位图：

- `propbit`：设备属性，例如触摸设备的属性，不是事件类别。
- `evbit`：支持的事件类别。
- `keybit`、`relbit`、`absbit`、`mscbit`：分别表示支持的按键、相对轴、绝对轴和杂项编码。
- `ledbit`、`sndbit`、`ffbit`、`swbit`：分别表示支持的 LED、声音、力反馈和开关编码。
- `key`、`led`、`snd`、`sw`：记录相应的当前状态，区别于上述声明能力的 `*bit`。

例如声明设备支持 `KEY_A`：

```c
__set_bit(EV_KEY, dev->evbit);
__set_bit(KEY_A, dev->keybit);
```

`__set_bit(nr, addr)` 将位图中的第 `nr` 位置 1，调用者应保证下标有效并满足并发要求；这里在注册前单线程初始化。也可使用 `input_set_capability(dev, EV_KEY, KEY_A)` 同时设置类别与编码。若使用 `EV_ABS`，还应通过 `input_set_abs_params()` 等设置对应轴的范围和属性，而不是只设置位图。

在本 BSP 中 `input_register_device()` 会自动设置 `EV_SYN`，清除 `KEY_RESERVED`，并清理未声明相应事件类别的能力位图。

## 5.3 步骤三：注册输入设备

```c
int input_register_device(struct input_dev *dev);
void input_unregister_device(struct input_dev *dev);
```

注册成功返回 `0`，失败返回负错误码。注册后设备进入 input 核心，并尝试连接已有处理器；单个处理器连接失败不一定导致设备注册失败。

对于本章使用 `input_allocate_device()` 分配的非 devres 管理对象：

- 注册失败：调用 `input_free_device()`。
- 注册成功后退出：调用 `input_unregister_device()`；它同时负责撤销注册并释放该对象，不再额外调用 `input_free_device()`，也不再访问该指针。
- 若驱动有 IRQ、定时器或工作队列，注销前应先停止并同步所有可能使用该对象的事件来源；资源按实际申请顺序逆序释放。

## 5.4 步骤四：上报事件

## 5.5 最小注册示例

以下示例基于 Linux 4.1.15 API，保留 `EV_KEY` 和 `KEY_A` 的手动位图设置。它仅创建一个逻辑输入设备，因没有采集硬件或上报事件，读取其节点会等待。

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/input.h>

static struct input_dev *my_input_dev;

static int __init input_dev_init(void)
{
    int ret;

    my_input_dev = input_allocate_device();
    if (!my_input_dev) {
        pr_err("Failed to allocate input device\n");
        return -ENOMEM;
    }

    my_input_dev->name = "my_input_dev";
    __set_bit(EV_KEY, my_input_dev->evbit);
    __set_bit(KEY_A, my_input_dev->keybit);

    ret = input_register_device(my_input_dev);
    if (ret) {
        pr_err("Failed to register input device: %d\n", ret);
        input_free_device(my_input_dev);
        return ret;
    }

    return 0;
}

static void __exit input_dev_exit(void)
{
    input_unregister_device(my_input_dev);
}

module_init(input_dev_init);
module_exit(input_dev_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("TF");
```

加载后可通过 `/proc/bus/input/devices` 查找 `Name="my_input_dev"` 和其 `Handlers`。能否看到 `eventN` 取决于 evdev 已启用且连接成功；卸载模块后，该输入设备及其关联的处理器连接被撤销。

# 6 设备与事件处理器的匹配

## 6.1 两个注册入口

设备和事件处理器无须按固定顺序注册。本 BSP 的两个入口都在持有 `input_mutex` 时尝试匹配：

```text
先有设备，后注册处理器：
input_register_handler(handler)
  → 加入 input_handler_list
  → 遍历 input_dev_list
  → input_attach_handler(dev, handler)

先有处理器，后注册设备：
input_register_device(dev)
  → 初始化设备并加入 input_dev_list
  → 遍历 input_handler_list
  → input_attach_handler(dev, handler)
```

这里“设备注册”是将 `input_dev` 注册到 input 核心，不等同于 Platform 总线的 `probe` 或设备树 `compatible` 匹配。`input_register_device()` 还会设置同步事件能力、准备事件缓冲并调用 `device_add()`，随后才进入全局链表和处理器连接流程。

## 6.2 input_device_id 匹配表

`struct input_device_id` 定义于 `include/linux/mod_devicetable.h`。其中：

- `flags` 指定需要比较的总线类型、厂商、产品和版本等标识。
- `bustype`、`vendor`、`product`、`version` 是与设备 `dev->id` 比较的标识值。
- `evbit`、`keybit`、`relbit`、`absbit`、`mscbit`、`ledbit`、`sndbit`、`ffbit`、`swbit` 表示匹配条目要求的能力。
- `driver_info` 是供处理器使用的条目附加信息，同时参与本 BSP 的表结束判断。

本 BSP 中 evdev 的匹配表使用一个 `.driver_info = 1` 且其他字段为零的条目，后接全零结束条目：

```c
static const struct input_device_id example_ids[] = {
    { .driver_info = 1 },
    { }
};
```

核心以 `flags` 或 `driver_info` 非零识别有效条目。这里的 `1` 使该条目不被误认为结束标记，而零标识约束和空能力位图使其不限制设备；它不是所有 input 匹配逻辑中通用的“匹配全部”魔法值。若条目还设置其他约束，仍需满足这些约束。

## 6.3 input_match_device 与能力子集

本 BSP 的 `input_attach_handler()` 先调用：

```c
static const struct input_device_id *
input_match_device(struct input_handler *handler, struct input_dev *dev);
```

它依次检查 `handler->id_table` 中的有效条目，找到第一个符合条件的条目并返回其指针；没有匹配项则返回 `NULL`。对每条记录：

1. 根据 `flags`，只比较被要求的 `bustype`、`vendor`、`product`、`version`；任一不相等则尝试下一条。
2. 对各类能力位图调用 `bitmap_subset()`，判断**被检查范围内条目要求的能力**是否为**设备实际声明能力**的子集。任一检查失败则尝试下一条。
3. 若处理器没有 `match` 回调，或 `match(handler, dev)` 返回真，则返回该条目；否则继续检查下一条。

子集示例：

```text
处理器要求：EV_KEY，KEY_A
设备提供：  EV_KEY，KEY_A，KEY_B   → 满足
设备提供：  EV_KEY，KEY_B          → 不满足 KEY_A
```

空要求位图是任意设备能力位图的子集。比较方向不能反过来，否则会错误地要求处理器列出设备的所有能力。本 BSP 代码在能力位图检查中直接传入 `EV_MAX`、`KEY_MAX` 等作为位数；`bitmap_subset` 检查从第 0 位起的指定数量位。例如传入 `EV_MAX` 时只检查第 `0` 至 `EV_MAX - 1` 位，不包含编号为 `EV_MAX` 的位。不能将被检查范围内的子集关系扩大为整个数组的保证，也不应将这些参数误写成源码中并不存在的 `*_CNT`。实际迁移时须以目标内核实现为准。

`flags` 中关于标识字段的标志控制相应标识比较；本 BSP 的运行时能力位图子集检查逐项执行，并不以能力位对应的 `flags` 作为跳过检查的条件。

## 6.4 input_match_device_id 的版本区别

本 BSP 的 `drivers/input/input.c` **没有**独立的 `input_match_device_id()` 函数：标识与位图规则直接写在 `input_match_device()` 内。因此分析此 BSP 时，应在该函数中逐项追踪比较，而不是假设存在另一个被调用的函数。

以 [Linux 6.1.4 的实现](https://sources.debian.org/data/main/l/linux/6.1.4-1/drivers/input/input.c)为例，单条记录的比较提取为：

```c
bool input_match_device_id(const struct input_dev *dev,
                           const struct input_device_id *id);
```

`dev` 是待检查设备，`id` 是一条匹配记录；返回 `true` 表示该记录的标识与位图条件均满足，`false` 表示至少一项不满足。它根据标识标志比较 ID，再逐项判断能力位图子集；该版本还检查 `propbit` 属性位图。本 BSP 的 `input_device_id` 和匹配逻辑没有这一项。

Linux 6.1.4 的 `input_match_device()` 遍历匹配表，对每条记录调用 `input_match_device_id()`，通过后再检查可选的 `handler->match`。因此单条规则通过不等于连接已经建立；后续仍需 `connect` 成功。其他版本应分别核对源码，不能将不同版本的函数调用关系混写。

## 6.5 以注册设备匹配 evdev 为例

假设 evdev 已注册，而第 5 章示例随后调用 `input_register_device()`：

1. 设备加入 `input_dev_list`，核心遍历 `input_handler_list`。
2. 遍历到 `evdev_handler` 时，`input_attach_handler()` 调用 `input_match_device()`。
3. evdev 的有效条目没有要求指定 ID 或能力；各空位图都是设备位图的子集，且 evdev 没有额外 `match` 回调，故返回该条目。
4. `input_attach_handler()` 调用 `evdev_connect(handler, dev, id)`。
5. `evdev_connect()` 成功分配资源、注册句柄及字符设备后，系统才可能创建相应 `/dev/input/eventN`。

匹配成功不保证 `connect` 一定成功，例如次设备号或内存分配可能失败；此时没有建立完整连接。反过来，若设备已先注册、evdev 后注册，`input_register_handler()` 遍历设备并走同一个匹配与连接流程。

## 6.6 通过打印信息观察匹配过程

在一套 RK356x 系统的实验中，对 input 匹配路径加入调试打印后，注册名为 `myinput_dev` 的设备，日志中出现多个处理器和多次判断。摘取并整理后的现象如下：

```text
input: myinput_dev as /devices/virtual/input/input4
handler is rfkill
input_dev is error  myinput_dev
...
handler is kbd
input_dev is ok     myinput_dev
handler is leds
input_dev is error  myinput_dev
handler is mousedev
input_dev is error  myinput_dev
...
handler is joydev
input_dev is error  myinput_dev
...
handler is evdev
input_dev is ok     myinput_dev
handler is cpufreq_interactive
...
input_dev is ok     myinput_dev
handler is dmcfreq
...
input_dev is ok     myinput_dev
```

这些 `handler is ...`、`input_dev is ok/error ...` 是实验中加入的调试信息，不是 input 子系统统一规定的日志格式。截图来自另一平台，处理器名称、顺序及匹配结果不能视为本章 i.MX6ULL BSP 的固定输出。

日志表明同一设备注册时，核心尝试将它与多个已注册的 handler 匹配；例如截图中的 `kbd` 和 `evdev` 都出现了 `ok`。某个 handler 下出现多条 `error`，也可能是其匹配表中多个条目分别被检查；具体一行代表单条规则失败、整个 handler 匹配失败，还是连接失败，取决于打印语句所在位置。没有原始插桩代码时，不能仅凭 `error` 推断注册出错，也不能仅凭 `ok` 推断 `connect()` 成功。

`input_match_device()` 成功时返回匹配条目的指针，失败时返回 `NULL`；`ok` 是示例打印的文字，不是该函数的返回值。只有在 `connect()` 返回 `0` 后，才能确认该次连接回调执行成功。

## 6.7 在源码中添加可区分阶段的打印

以下是针对本 BSP `drivers/input/input.c` 的临时调试方法，只说明插入位置，不改变原有匹配条件和返回路径。其他版本的函数和字段可能不同。

在 `input_match_device()` 遍历 `id_table` 的循环体开头，可记录当前条目的部分要求和位图比较结果：

```c
pr_info("match rule: handler=%s device=%s flags=%lx info=%lx "
        "EV_KEY: required=%d device=%d ev_subset=%d key_subset=%d\n",
        handler->name, dev->name ? dev->name : "(unnamed)",
        id->flags, id->driver_info,
        test_bit(EV_KEY, id->evbit), test_bit(EV_KEY, dev->evbit),
        bitmap_subset(id->evbit, dev->evbit, EV_MAX),
        bitmap_subset(id->keybit, dev->keybit, KEY_MAX));
```

其中 `required` 和 `device` 分别显示条目和设备的 `EV_KEY` 位；`ev_subset` 和 `key_subset` 分别显示事件类别、按键能力的子集检查结果。这只是规则的一部分：标识字段、其他能力位图和可选的 `handler->match` 仍须由原有代码检查。`flags`、`driver_info` 也仅用于辅助识别条目，不代表已经匹配成功。

在 `input_attach_handler()` 中，紧接 `input_match_device()` 调用之后、原有的 `if (!id)` 判断之前，可打印完整匹配结果：

```c
pr_info("match result: handler=%s device=%s %s\n",
        handler->name, dev->name ? dev->name : "(unnamed)",
        id ? "OK" : "NO MATCH");
```

保留原来的 `if (!id) return -ENODEV;`；在原有的 `handler->connect()` 调用之后，再打印连接回调结果：

```c
pr_info("connect result: handler=%s device=%s ret=%d\n",
        handler->name, dev->name ? dev->name : "(unnamed)", error);
```

这样每个 handler 的输出可以分为“逐条规则检查”“整个匹配结果”和“连接结果”。`NO MATCH` 不会执行后面的 `connect`；`OK` 后若 `ret` 为负，则匹配通过但连接未成功。规则打印在循环内，可能对同一个 handler 输出多行，而最终匹配结果针对该次设备与处理器的组合只输出一行。

插桩需要修改并重新构建、部署目标内核或相应模块；命令和构建目录须以目标 BSP 为准。批量打印会增加日志量并影响时序，应只在受控调试环境使用，完成后移除。设备名称、匹配能力等信息也可能暴露系统配置。

## 6.8 多个 OK 与设备节点数量

多个不同 handler 对同一 `input_dev` 输出 `OK`，体现的是 input 设备与事件处理器之间的**多对多关系**：一个设备可以被多个处理器匹配，一个处理器也可以匹配多个设备。对成功建立的每一组连接，处理器通常通过各自的 `input_handle` 保存关系：

```text
input_dev A ── handle A-kbd   ── kbd handler
            └─ handle A-evdev ── evdev handler

input_dev B ── handle B-kbd   ── kbd handler
            └─ handle B-evdev ── evdev handler
```

图中只表示可能的连接，并不表示任意设备都会同时匹配 `kbd` 和 `evdev`。键盘设备可能同时具有按键和 LED 能力：不同消费者可以根据各自需要处理设备能力；但 LED 控制不一定要求一个单独的 input handler，也可以经已有处理器向设备发送输出事件。是否连接取决于具体 handler 的匹配规则及运行配置。

匹配成功后执行的 `connect()` 由各处理器实现，**并非每个 `connect()` 都创建用户态字符设备节点**：

- 本 BSP 的 `drivers/input/evdev.c` 中，`evdev_connect()` 注册句柄、添加字符设备并注册 `eventN` 设备对象；节点还需要设备节点管理机制创建。
- 本 BSP 的 `drivers/tty/vt/keyboard.c` 中，`kbd_connect()` 分配并注册句柄，再打开 input 设备，供虚拟终端键盘处理使用；该函数不创建新的 `/dev/input/eventN`。其匹配表检查 `EV_KEY` 或 `EV_SND`，还要通过 `kbd_match()` 的进一步检查。
- 截图中的 `cpufreq_interactive`、`dmcfreq` 等处理器属于截图所示系统，其 `connect()` 的用途和是否创建设备节点应查看对应版本的实现，不能仅凭名称或 `OK` 判断。

因此，多次匹配成功并不意味着会出现同样数量的 `/dev/input/eventN`。若 `evdev` 连接成功，而其他连接只是供内核内部消费，通常可观察到该设备对应一个 evdev `eventN` 节点；同时仍需考虑其他处理器类型、错误路径和系统的节点管理情况。

# 7 完善输入设备驱动

第 5 章的驱动只注册输入设备，并未产生事件。本章继续完善事件类型、具体编码和事件值的描述，并使用定时器模拟按键事件。示例仍以 Linux 4.1.15 BSP 为准，不依赖实际 GPIO 按键。

## 7.1 事件类型、编码与值

输入设备能够产生的数据由事件类型、具体编码和事件值共同描述：

```text
input_dev
├── EV_KEY：按键事件
│   ├── KEY_1：value 为 1 表示按下，0 表示释放
│   └── KEY_2：value 为 1 表示按下，0 表示释放
└── EV_ABS：绝对坐标事件
    ├── ABS_X：value 表示 X 轴的当前值
    └── ABS_Y：value 表示 Y 轴的当前值
```

例如键盘主要产生按键事件，触摸屏可能产生绝对坐标和触摸状态事件。`EV_KEY` 的值 `2` 还用于表示按键自动重复。不同类型的 `value` 含义不同，不能将坐标值统一解释为按下或释放。

设备驱动应从目标内核定义的事件类型中选择，例如 `EV_KEY`、`EV_ABS`，再选择该类型中有规定含义的编码，例如 `KEY_1`、`ABS_X`；不能随意发明数值并假设核心及应用程序能够识别。各类型定义参见第 5.2 节，通用接口和编码必须以目标内核头文件为准。

需要区分“设备支持哪些事件”和“当前发生了哪个事件”：注册前设置能力位图用于声明支持范围；运行时上报的 `type`、`code`、`value` 描述一次具体状态变化。

## 7.2 用位图声明设备能力

### 7.2.1 evbit 与事件类型

本 BSP 的 `struct input_dev` 中，事件类型能力的存储形式为：

```c
unsigned long evbit[BITS_TO_LONGS(EV_CNT)];
```

`EV_CNT` 是事件类型编码可使用的**位数**，不是数组中 `unsigned long` 元素的数量。`BITS_TO_LONGS(EV_CNT)` 根据机器字长计算所需的数组元素数；数组中的每个**位**对应一个事件类型编码。某位为 1，表示设备声明支持该类型。

```text
事件类型编号： ...  3       2       1       0
对应编码：         EV_ABS  EV_REL  EV_KEY  EV_SYN
evbit 的位：       ...     ...      1       ...
```

例如：

```c
__set_bit(EV_KEY, my_input_dev->evbit);
```

`EV_KEY` 在本 BSP 中为 `1`，这条语句将 `evbit` 的第 1 位置 1，表示支持按键事件，并不表示当前按键处于按下状态。`input_register_device()` 会自动声明 `EV_SYN`；其余类型应由驱动根据实际设备能力设置。

### 7.2.2 keybit 与具体编码

同一事件类型下通常有多个具体编码。按键能力使用：

```c
unsigned long keybit[BITS_TO_LONGS(KEY_CNT)];
```

`KEY_CNT` 是按键编码范围对应的位数，`keybit` 数组的元素数量同样由 `BITS_TO_LONGS()` 决定。以下语句将 `KEY_1` 对应位置 1：

```c
__set_bit(KEY_1, my_input_dev->keybit);
```

本 BSP 中 `KEY_1` 的编码为 `2`，因此设置的是 `keybit` 的第 2 位，表示支持数字键 1；这不等于上报该键按下。完整声明通常需要同时设置类别和具体编码：

```c
__set_bit(EV_KEY, my_input_dev->evbit);
__set_bit(KEY_1, my_input_dev->keybit);
```

设备若支持多个按键，可以继续设置 `KEY_2` 等位。相对位移和绝对坐标分别通过 `relbit`、`absbit` 描述；绝对轴还需要设置范围等属性。能力位图与保存当前按键状态的 `dev->key` 不同。

`__set_bit()` 是非原子的位操作，适合此处注册前、无并发访问的初始化。对于常见事件能力，也可使用 `input_set_capability(my_input_dev, EV_KEY, KEY_1)` 同时声明事件类型和编码；该接口不发送事件。

### 7.2.3 能力位图与 handler 匹配

第 6 章中 `id->evbit` 表示某条 handler 匹配规则要求的事件类型，`dev->evbit` 表示设备声明支持的事件类型。本 BSP 使用 `bitmap_subset(id->evbit, dev->evbit, EV_MAX)` 判断前者在指定范围内是否为后者的子集：

```text
handler 要求：EV_KEY
设备声明：    EV_KEY、EV_ABS      → 事件类型条件通过

handler 要求：EV_KEY、EV_ABS
设备声明：    EV_KEY              → 缺少 EV_ABS，条件不通过
```

这一方向保证设备包含**被检查范围内**该条规则要求的能力；设备可以支持更多类型。这里传入的位数是 `EV_MAX`，所以检查范围为第 `0` 至 `EV_MAX - 1` 位，不包含编号为 `EV_MAX` 的位。上例的 `EV_KEY` 和 `EV_ABS` 均在检查范围内。事件类型条件通过只是匹配的一部分，具体编码位图、设备标识及可选 `match` 回调仍可能使匹配失败。反之，某个 handler 规则不匹配不表示设备注册失败或其他 handler 也无法连接。

## 7.3 上报事件

### 7.3.1 input_event

本 BSP 在 `include/linux/input.h` 中声明：

```c
void input_event(struct input_dev *dev, unsigned int type,
                 unsigned int code, int value);
```

参数说明：

- `dev`：已分配且仍有效的输入设备；向处理器传递事件时应已完成注册。
- `type`：事件类型，例如 `EV_KEY`。
- `code`：类型下的具体编码，例如 `KEY_A`。
- `value`：该事件的值，例如按键按下为 `1`、释放为 `0`。

该函数没有返回值。设备驱动根据硬件状态或模拟状态调用它；在本 BSP 中，核心先检查 `type` 是否被设备声明支持，再对 `EV_KEY` 等类型检查对应编码并处理状态。没有声明的类别或编码通常不会传递给 handler；重复上报未变化的普通按键状态也可能被过滤。上报并不意味着一定存在用户态读取者。

本 BSP 允许在设备分配后、注册前调用 `input_event()`，例如初始化开关状态或绝对轴的初始位置；相关能力和所需数据结构应事先配置好。此时事件不会送达 input handler，设备注册后才能向已连接且打开的处理器传递事件。

例如本章示例先声明 `EV_KEY` 和 `KEY_A`，之后才能上报：

```c
input_event(my_input_dev, EV_KEY, KEY_A, 1);
input_sync(my_input_dev);
input_event(my_input_dev, EV_KEY, KEY_A, 0);
input_sync(my_input_dev);
```

两次 `input_event()` 分别表示按下和释放，每次之后的 `input_sync()` 结束当前事件帧。按下与释放通常发生在不同时间，这里连续调用仅用于展示调用顺序。同步机制及等价写法见下一节。

### 7.3.2 同步一组事件

一个物理动作可能包含多个事件，例如触摸位置的 X、Y 坐标。`EV_SYN` 类型的 `SYN_REPORT` 标记当前一组事件结束，使处理器和用户空间能够识别事件帧的边界。

```c
input_event(my_input_dev, EV_KEY, KEY_A, 1);
input_event(my_input_dev, EV_SYN, SYN_REPORT, 0);
```

也可以使用等价的辅助接口：

```c
input_report_key(my_input_dev, KEY_A, 1);
input_sync(my_input_dev);
```

`input_sync(dev)` 在本 BSP 中封装了 `EV_SYN`、`SYN_REPORT`、值 `0` 的上报。`input_report_key()` 则将传入值规范化为 `0` 或 `1`；若需要明确上报按键重复值 `2`，不能依赖该封装保留 `2`。常见驱动只在一组相关事件结束时同步，不必在组内每个坐标之后都发送 `SYN_REPORT`。

## 7.4 定时模拟按键事件

### 7.4.1 示例流程

下面的模块每约 1 秒切换一次 `KEY_A` 状态，依次上报按下、释放，并在每次状态变化后发送 `SYN_REPORT`。定时器使用本 BSP 的旧版 `init_timer()` 和 `unsigned long` 回调参数；较新内核通常使用 `timer_setup()`，不能直接混用两种回调原型。更多定时器基础可参见[驱动基础中的定时器章节](./01_device_drivers.md)。

示例会产生真实的内核输入事件，并可能被虚拟终端等其他 handler 消费；应在隔离的测试环境中运行，避免干扰正在使用的终端或应用。

### 7.4.2 完整代码

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/input.h>
#include <linux/timer.h>
#include <linux/jiffies.h>
#include <linux/spinlock.h>

static struct input_dev *my_input_dev;
static struct timer_list my_timer;
static DEFINE_SPINLOCK(timer_lock);
static bool stopping;

static void my_timer_callback(unsigned long data)
{
    static int value;
    unsigned long flags;

    value = value ? 0 : 1;
    input_event(my_input_dev, EV_KEY, KEY_A, value);
    input_event(my_input_dev, EV_SYN, SYN_REPORT, 0);

    spin_lock_irqsave(&timer_lock, flags);
    if (!stopping)
        mod_timer(&my_timer, jiffies + msecs_to_jiffies(1000));
    spin_unlock_irqrestore(&timer_lock, flags);
}

static int __init input_dev_init(void)
{
    int ret;

    my_input_dev = input_allocate_device();
    if (!my_input_dev) {
        pr_err("Failed to allocate input device\n");
        return -ENOMEM;
    }

    my_input_dev->name = "my_input_dev";
    __set_bit(EV_KEY, my_input_dev->evbit);
    __set_bit(KEY_A, my_input_dev->keybit);

    ret = input_register_device(my_input_dev);
    if (ret) {
        pr_err("Failed to register input device: %d\n", ret);
        input_free_device(my_input_dev);
        return ret;
    }

    init_timer(&my_timer);
    my_timer.function = my_timer_callback;
    my_timer.data = 0;
    my_timer.expires = jiffies + msecs_to_jiffies(1000);
    add_timer(&my_timer);

    return 0;
}

static void __exit input_dev_exit(void)
{
    unsigned long flags;

    spin_lock_irqsave(&timer_lock, flags);
    stopping = true;
    spin_unlock_irqrestore(&timer_lock, flags);

    del_timer_sync(&my_timer);
    input_unregister_device(my_input_dev);
}

module_init(input_dev_init);
module_exit(input_dev_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("TF");
```

### 7.4.3 运行和事件顺序

成功注册后，定时器首次到期时静态变量 `value` 从 `0` 切换为 `1`，接着依次切换为 `0`、`1`。以事件的 `type`、`code`、`value` 表示，预期事件流为：

```text
EV_KEY  KEY_A       1    按下
EV_SYN  SYN_REPORT  0    本组结束
EV_KEY  KEY_A       0    释放
EV_SYN  SYN_REPORT  0    本组结束
...
```

`msecs_to_jiffies(1000)` 将 1000 毫秒转换为内核时钟节拍，`jiffies` 加上该间隔得到下次到期时间。定时器受节拍精度、系统负载和调度等影响，间隔约为 1 秒而不是严格实时周期。其回调运行于定时器软中断上下文，不得执行可能睡眠的操作。

在目标板加载模块后，按第 2 章通过 `/proc/bus/input/devices` 查找 `my_input_dev` 的 `eventN`，再对实际节点使用 `hexdump -C`。若系统提供 `evtest`，也可运行 `evtest /dev/input/eventN`，以解码后的事件类型、编码和值观察；`eventN` 应替换为实际编号。工具需要足够权限，事件节点依赖 evdev 已启用并连接成功。

### 7.4.4 退出与并发

定时器回调会自行调用 `mod_timer()`，因此卸载时不仅要等待回调结束，还必须阻止回调再次启动定时器。本例使用 `timer_lock` 保护 `stopping` 与重启操作：

1. 退出路径持锁设置 `stopping = true`，随后释放锁。
2. 回调在同一把锁下检查该标志；如果已经停止，则不再调用 `mod_timer()`。如果回调此前已重新启动，后续删除操作会撤销该定时器。
3. 不持有 `timer_lock` 调用 `del_timer_sync()`，删除待运行的定时器并等待正在运行的回调结束；否则持锁等待可能与回调形成死锁。
4. 所有回调结束后调用 `input_unregister_device()`，避免回调访问已释放的 `input_dev`。

退出开始后，一个已经执行中的回调仍可能完成本次事件上报；`del_timer_sync()` 返回后才保证本例定时器回调不再运行。若还存在 IRQ、工作队列或其他能重启定时器的路径，也必须分别停止并同步，单靠本例的标志不能替代对其他事件源的管理。

设备注册失败时尚未启动定时器，只需调用 `input_free_device()`；注册成功后通过 `input_unregister_device()` 撤销并释放设备，不再额外调用 `input_free_device()`。

## 7.5 应用程序读取输入事件

### 7.5.1 用户空间的 input_event 结构体

上一节中的 `input_event()` 是驱动调用的**函数**；用户空间读取到的 `struct input_event` 是描述一条事件的**结构体**。两者名称相同，但用途不同：驱动上报类型、编码和值，evdev 再附加时间戳并向打开的用户程序提供记录。

本 BSP 的 `include/uapi/linux/input.h` 定义为：

```c
struct input_event {
    struct timeval time;
    __u16 type;
    __u16 code;
    __s32 value;
};
```

可将一条记录分为两部分：

1. **时间戳**：`time.tv_sec` 是秒部分，`time.tv_usec` 是微秒部分。时间戳所使用的时钟由 evdev 接口及其配置决定，不能一律当作墙上时间或程序运行时间；同一帧中多个事件的时间戳也可能相同。
2. **事件内容**：`type` 是类别，`code` 是该类别下的具体编码，`value` 是有符号事件值。例如 `EV_KEY`、`KEY_A`、`1` 表示 A 键按下；`EV_SYN`、`SYN_REPORT`、`0` 表示一帧结束。

`struct input_event` 表示**一条事件记录**，不是一个完整事件帧。一次状态变化可能产生按键记录和同步记录两条数据；应用读取后应根据 `type` 和 `code` 区分，不能把同步记录当作按键。

### 7.5.2 读取 KEY_A 的示例

本章定时器驱动上报的是 `KEY_A`。设备节点编号不固定，示例从命令行接收节点路径，以只读方式打开并逐条读取：

```c
#include <errno.h>
#include <fcntl.h>
#include <linux/input.h>
#include <stdio.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
    struct input_event event;
    ssize_t ret;
    int fd;
    int status = 0;

    if (argc != 2) {
        fprintf(stderr, "Usage: %s /dev/input/eventN\n", argv[0]);
        return 1;
    }

    fd = open(argv[1], O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    for (;;) {
        ret = read(fd, &event, sizeof(event));
        if (ret < 0) {
            if (errno == EINTR)
                continue;
            perror("read");
            status = 1;
            break;
        }
        if (ret != (ssize_t)sizeof(event)) {
            fprintf(stderr, "Unexpected input event size: %zd\n", ret);
            status = 1;
            break;
        }

        if (event.type == EV_SYN && event.code == SYN_DROPPED) {
            fprintf(stderr, "Input events lost; restart and resynchronize\n");
            status = 1;
            break;
        }

        if (event.type == EV_KEY && event.code == KEY_A) {
            if (event.value == 1)
                printf("KEY_A pressed\n");
            else if (event.value == 0)
                printf("KEY_A released\n");
            else if (event.value == 2)
                printf("KEY_A repeated\n");
        }
    }

    if (close(fd) < 0) {
        perror("close");
        status = 1;
    }
    return status;
}
```

程序使用 `ssize_t` 保存 `read()` 返回值：负值表示错误，`EINTR` 表示调用被信号中断后重试；成功时必须得到完整记录，异常长度或零长度会报告错误并退出。阻塞读取在没有可用事件时等待；设备移除或其他错误可导致读取失败。

正常的 `SYN_REPORT` 在本例中不输出。`SYN_DROPPED` 表示事件流发生丢失或需要重新同步；例如客户端队列溢出，或本 BSP 在队列非空时更换事件时钟。此时不能继续假定之前的状态完整；示例选择报错退出。完整应用应忽略事件直到下一个 `SYN_REPORT`，然后通过相应 `EVIOCG*` ioctl 查询并重建所需状态。

应用通过 `open()` 获取自己的 evdev 客户端，通常只读取打开之后发生的事件，不会重放打开前的历史事件；独占抓取等情况可能影响事件分发。此程序只读取事件，因此使用 `O_RDONLY`，不需要 `O_RDWR`。

### 7.5.3 编译与运行

将上述程序保存为 `input_read.c`。在目标板上使用可用的 C 编译器，或使用与目标 rootfs 匹配的交叉工具链编译。例如在目标 Linux 系统中：

```sh
gcc -Wall -Wextra -o input_read input_read.c
cat /proc/bus/input/devices
./input_read /dev/input/event4
```

`event4` 仅为示例，实际应从 `my_input_dev` 记录的 `Handlers` 中确定。确保定时器驱动已加载、evdev 节点存在且当前用户具有读取权限；按 `Ctrl+C` 结束进程。设备事件可能先按下或先释放，取决于打开时定时器所处的阶段。

```text
KEY_A pressed
KEY_A released
KEY_A pressed
```

如果要使用 `KEY_1` 而不是 `KEY_A`，必须使驱动声明并上报的编码与程序检查的编码一致；仅修改应用程序并不会改变驱动上报的数据。

## 7.6 使用 hexdump 分析事件记录

### 7.6.1 采集和查看

在本节所述 i.MX6ULL 32 位旧版用户态 ABI 中，一条事件记录为 16 字节。确定节点后，可在目标板上采集四条记录到普通文件，再逐字节显示：

```sh
dd if=/dev/input/event4 of=input-events.bin bs=16 count=4
hexdump -C input-events.bin
```

将 `event4` 换成实际节点；`input-events.bin` 是目标系统当前目录中的输出文件，若已存在会被覆盖。示例每次读取一条 16 字节事件，采集四条后结束；定时器每次产生一条 `EV_KEY` 和一条 `SYN_REPORT`，因此通常需要等待约两次状态变化。若设备停止上报，`dd` 会等待；权限不足或设备移除会产生错误。首次事件可能是按下，也可能是释放。

`hexdump -C` 显示偏移、每字节的十六进制值和右侧字符列。它处理的是文件字节；行边界由显示格式决定，**不是普遍适用的事件边界**。在这里，每行 16 字节恰好等于一条 16 字节记录，因此从完整记录起始处显示时，一行恰好对应一条记录。时间戳字节不是文本，右侧字符列通常没有实际解释意义。

每次打开 evdev 都有独立的客户端队列；先运行应用程序、再采集文件时，两者展示的是各自打开后收到的事件，不一定是同一批时间戳。不同工具或架构可能以其他块大小读取；不能在未知事件记录大小时机械照搬 `bs=16`。

### 7.6.2 i.MX6ULL 的 32 位记录布局

以下布局针对本章 Linux 4.1.15 BSP，假定 i.MX6ULL 使用通常的小端、32 位用户空间，以及与该 BSP ABI 匹配的旧版头文件和 `timeval` 布局。此时 `tv_sec`、`tv_usec` 各占 4 字节：

| 偏移     | 长度    | 字段                   | 说明      |
| ------ | ----- | -------------------- | ------- |
| `0x00` | 4 字节  | `time.tv_sec`        | 时间戳秒部分  |
| `0x04` | 4 字节  | `time.tv_usec`       | 时间戳微秒部分 |
| `0x08` | 2 字节  | `type`               | 事件类型    |
| `0x0a` | 2 字节  | `code`               | 事件编码    |
| `0x0c` | 4 字节  | `value`              | 有符号事件值  |
| 合计     | 16 字节 | `struct input_event` | 一条事件记录  |

例如，下列内容是人为构造的两条完整记录，表示 A 键按下及其同步事件；时间戳取 `10` 秒、`123456` 微秒：

```text
00000000  0a 00 00 00 40 e2 01 00  01 00 1e 00 01 00 00 00  |....@...........|
00000010  0a 00 00 00 40 e2 01 00  00 00 00 00 00 00 00 00  |....@...........|
00000020
```

第一行从偏移 `0x00` 开始，字段解析如下：

- `0a 00 00 00`：小端 32 位值 `10`，即 `tv_sec`。
- `40 e2 01 00`：小端值 `0x0001e240`，即 `123456` 微秒。
- `01 00`：`type = 0x0001`，即 `EV_KEY`。
- `1e 00`：`code = 0x001e`，即 `KEY_A`；本 BSP 中 `KEY_1` 则为 `0x0002`。
- `01 00 00 00`：`value = 1`，表示按下；释放时为 `00 00 00 00`。

第二行从偏移 `0x10` 开始，是另一条记录；其 `type = 0`、`code = 0`、`value = 0`，即 `EV_SYN`、`SYN_REPORT`、`0`。最后的 `00000020` 只是文件结束偏移，不是一条新事件。小端表示低地址存放数值的低字节；`value` 为有符号 32 位数，不能把所有值都当作无符号数。

### 7.6.3 ABI 与显示格式的区别

不同架构、用户态 ABI、内核头文件和时间类型配置可能改变时间字段布局及记录长度；例如常见的 64 位用户态中，时间字段各为 8 字节，记录可能为 24 字节，不能按上面的 16 字节表切分。应使用目标工具链和头文件检查 `sizeof(struct input_event)` 及各字段的 `offsetof`，并确认它们与目标内核用户态 ABI 兼容。

截图中的 `hexdump` 未使用 `-C`，以两个字节一组显示，而不是逐字节显示。截图开头的内容与**小端、24 字节记录**的常见 64 位布局相符，可按下列方式理解：

```text
显示偏移    两字节一组的内容
00000000   4c5a 6515 0000 0000  4c5d 000d 0000 0000
00000010   0001 0002 0000 0000  4c5a 6515 0000 0000
00000020   4c5d 000d 0000 0000  0000 0000 0000 0000
```

按此布局，第一条记录从 `0x00` 到 `0x17`：前 8 字节的秒数为 `0x65154c5a`，接下来的 8 字节为 `0x000d4c5d`，即 `871517` 微秒；`0x10` 处的 `0001` 是 `EV_KEY`，`0x12` 处的 `0002` 是 `KEY_1`，`0x14` 处两个 `0000` 组成值 `0`，表示释放。第二条记录从 `0x18` 开始，跨越两行，后面的类型、编码和值均为零，对应 `EV_SYN`、`SYN_REPORT`。

这是根据截图的显示内容和假定 ABI 所作的解释，不足以单独证明目标系统的实际结构体布局。截图所示系统与本章 i.MX6ULL 32 位 BSP 不是同一环境，实际分析时应先确定记录长度、字段偏移、字节序及 `hexdump` 显示方式；连续的十六进制行是同一个事件字节流，不能直接把每行当作一个事件。

# 8 evdev_connect 源码分析

第 6 章介绍了 input 设备与事件处理器的匹配。当 `evdev_handler` 与某个 `input_dev` 匹配成功后，input 核心调用 `evdev_connect()` 建立连接。本章以本系列使用的 Linux 4.1.15 BSP 为准，分析 `drivers/input/evdev.c` 和 `drivers/input/input.c` 中的实现。

`evdev_connect()` 为一次设备与 evdev 处理器的连接分配数据结构、次设备号，注册 input 句柄、字符设备及设备模型对象。应用程序随后打开对应的 `eventN` 节点时，才创建各自的客户端。

## 8.1 struct evdev：一个 evdev 连接

### 8.1.1 结构体

本 BSP 在 `drivers/input/evdev.c` 中定义：

```c
struct evdev {
    int open;
    struct input_handle handle;
    wait_queue_head_t wait;
    struct evdev_client __rcu *grab;
    struct list_head client_list;
    spinlock_t client_lock;
    struct mutex mutex;
    struct device dev;
    struct cdev cdev;
    bool exist;
};
```

`struct evdev` 表示一个输入设备与 evdev 处理器建立的连接及其字符设备接口，不是每个应用程序各自拥有一份。一次成功的 `evdev_connect()` 创建一个 `evdev`，其上可以有多个客户端。

### 8.1.2 连接与设备成员

- `open`：evdev 打开计数，不只是布尔状态。第一个客户端打开时通过 `input_open_device()` 打开 input 句柄；最后一个客户端关闭时再关闭该句柄。
- `handle`：连接 `input_dev` 与 `evdev_handler` 的 input 句柄。`handle.private` 指回所属 `evdev`。
- `dev`：设备模型中的 `struct device`，保存设备名、设备号、class、父设备和释放回调等。
- `cdev`：字符设备对象，关联 `evdev_fops`，使用户态文件操作进入 evdev。
- `exist`：evdev 是否仍然可用；连接时设置为 `true`，断开清理时设置为 `false`。置为 `false` 后，已有打开文件也可能尚未关闭，不能据此认为对象已立即释放。

### 8.1.3 客户端与同步成员

- `wait`：等待队列。阻塞读取没有完整可读事件时在此等待；事件帧到达或设备断开时可唤醒等待者。
- `client_list`：此 evdev 的客户端链表，链表项是 `evdev_client` 的 `node`。
- `client_lock`：保护客户端链表的增删；事件分发时按源码使用 RCU 遍历，不能仅凭普通链表指针无保护地访问。
- `grab`：指向独占该 evdev 的客户端；无独占时为 `NULL`。设置独占时，evdev 还通过 input 核心抓取底层 input 设备，会影响其他 input handler 的事件分发，而不只是限制本链表中的其他客户端。
- `mutex`：保护 evdev 的打开计数、存活状态及打开、关闭、独占等需串行化的操作；不同于保护客户端链表的 `client_lock`。

## 8.2 struct evdev_client：一个打开实例

### 8.2.1 结构体与生命周期

本 BSP 的 `struct evdev_client` 定义为：

```c
struct evdev_client {
    unsigned int head;
    unsigned int tail;
    unsigned int packet_head;
    spinlock_t buffer_lock;
    struct fasync_struct *fasync;
    struct evdev *evdev;
    struct list_head node;
    int clk_type;
    bool revoked;
    unsigned int bufsize;
    struct input_event buffer[];
};
```

`evdev_client` 表示一个 evdev 打开实例及其独立事件队列。每次成功执行一次新的 `open()`，`evdev_open()` 都会分配客户端、挂入 `evdev->client_list`，并将其保存到 `file->private_data`。`dup()` 或 `fork()` 复制的是对同一打开文件描述的引用，不会因此再调用一次 `evdev_open()` 创建新客户端。

两个进程各自打开同一个节点时，各有一个客户端及队列；正常情况下 evdev 将事件分别放入各客户端队列。文件最后一个引用关闭后，`evdev_release()` 撤销客户端关联并释放客户端。客户端从链表移除后，源码使用 `synchronize_rcu()` 等待并发 RCU 读侧完成，再释放其内存。

### 8.2.2 环形缓冲区成员

- `buffer[]`：柔性数组，保存 `struct input_event` 事件记录；它紧随客户端结构体一起分配。
- `bufsize`：缓冲区能容纳的事件记录数量，不是字节数。本 BSP 按设备预估的每帧事件数量计算，至少为 64，再向上取到 2 的幂。
- `head`：下一条事件的写入位置。
- `tail`：下一条待取出事件的位置。
- `packet_head`：已完成事件帧的边界，指向最新完整帧最后一条记录之后的位置。
- `buffer_lock`：保护该客户端缓冲区及其索引的并发访问。

`head` 和 `tail` 是索引而不是事件计数，也不是固定不变的内存地址。写入时 `__pass_event()` 将事件存入 `buffer[head]` 并推进 `head`；读取时 `evdev_fetch_next_event()` 从 `buffer[tail]` 取出并推进 `tail`。位置通过 `bufsize - 1` 掩码回绕，因而要求 `bufsize` 为 2 的幂。

收到 `EV_SYN/SYN_REPORT` 时，`packet_head` 更新为当前 `head`，表示此前帧已经完成。读取端使用 `packet_head != tail` 判断是否有属于完整帧的记录可读。该字段在本 BSP 中实际参与读和唤醒流程，不是未使用的预留字段；事件逐条读取时也不要求一次 `read()` 必须读完整个帧。

队列满时，源码丢弃未消费的部分事件并插入 `SYN_DROPPED`，提示用户空间重新同步。各客户端队列独立，因此某个客户端读取过慢而丢失事件，不代表其他客户端也一定丢失相同事件。

### 8.2.3 其他成员

- `fasync`：异步通知信息；启用异步通知后，可在事件帧到达或设备断开时向进程发送相应信号。
- `evdev`：指向所属的 evdev 连接。
- `node`：将该客户端挂入 `evdev->client_list`。
- `clk_type`：客户端选择的事件时间戳时钟类型。
- `revoked`：客户端访问是否已被撤销；被撤销的客户端不能正常继续读取或接收事件。

对象关系如下：

```text
input_dev
    ↑
evdev.handle ──→ evdev_handler
    │
    └── 所属 evdev
          ├── cdev / dev：eventN 接口
          └── client_list
                ├── client A → 独立事件缓冲区 → 应用 A 的打开实例
                └── client B → 独立事件缓冲区 → 应用 B 的打开实例
```

## 8.3 evdev_connect 入口与整体过程

```c
static int evdev_connect(struct input_handler *handler,
                         struct input_dev *dev,
                         const struct input_device_id *id);
```

- `handler`：匹配成功的事件处理器，此处为 `evdev_handler`。
- `dev`：与该处理器匹配的输入设备。
- `id`：匹配成功的 ID 表条目；本 BSP 的 `evdev_connect()` 不使用该参数的具体内容。
- 返回 `0`：连接及字符设备、设备对象注册成功；返回负错误码：某一步失败，已申请资源按错误路径回滚。

主要执行顺序：

```text
input_attach_handler(dev, handler)
    ├── input_match_device()：匹配
    └── evdev_connect()
          ├── input_get_new_minor()：申请次设备号
          ├── kzalloc()：分配并初始化 evdev
          ├── 配置 eventN 名称、handle 和 device
          ├── input_register_handle()：连接 input 两端
          ├── cdev_init()、cdev_add()：添加字符设备
          └── device_add()：注册设备模型对象
```

input 核心对 `connect()` 和 `disconnect()` 调用进行串行化；但访问客户端列表、设备状态和事件缓冲区仍须遵守各自的锁及 RCU 规则。

## 8.4 分配主、次设备号

### 8.4.1 主设备号与 dev_t

`evdev_connect()` 使用：

```c
evdev->dev.devt = MKDEV(INPUT_MAJOR, minor);
```

本 BSP 的 `include/uapi/linux/major.h` 定义 `INPUT_MAJOR` 为 `13`；`minor` 是该次连接申请到的次设备号。`MKDEV()` 将两者组合成 `dev_t`，并保存到设备模型对象的 `devt` 字段；这一步本身只是构造和赋值，不会创建字符设备或 `/dev` 节点。

本 BSP 的 input 核心初始化时通过 `register_chrdev_region()` 预留主设备号 13 对应的 input 字符设备号范围。之后 evdev 申请其中的次设备号，并在 `cdev_add()` 时建立设备号到字符设备操作的关联。

### 8.4.2 input_get_new_minor

本 BSP 在 `drivers/input/input.c` 中定义：

```c
int input_get_new_minor(int legacy_base, unsigned int legacy_num,
                        bool allow_dynamic);
```

参数和返回值：

- `legacy_base`：传统次设备号范围的起点；为负时跳过传统范围。
- `legacy_num`：传统范围包含的号码数量，范围为 `[legacy_base, legacy_base + legacy_num)`。
- `allow_dynamic`：传统范围申请失败后是否允许尝试动态范围。
- 返回非负数：成功分配的次设备号；返回负错误码：分配失败。

本 BSP 的主要逻辑是：若 `legacy_base >= 0`，先调用 `ida_simple_get()` 从传统范围申请；成功则返回。申请失败且 `allow_dynamic` 为 `false` 时返回该错误；为 `true` 时继续尝试动态范围。注意源码对传统范围的**任何负返回值**都会在允许时尝试动态范围，不只针对号码耗尽。

evdev 的调用为：

```c
minor = input_get_new_minor(EVDEV_MINOR_BASE, EVDEV_MINORS, true);
```

其中 `EVDEV_MINOR_BASE` 为 `64`，`EVDEV_MINORS` 为 `32`，因此优先申请 `64` 至 `95`。如果传统范围申请失败，则尝试本 BSP 定义的动态范围 `256` 至 `1023`。两个范围都是运行时由 IDA 分配空闲号码；“传统范围”指预留的编号区间，并不是在源码中为某个设备固定分配次设备号。

### 8.4.3 ida_simple_get 与释放

本 BSP 在 `include/linux/idr.h` 中声明：

```c
int ida_simple_get(struct ida *ida, unsigned int start,
                   unsigned int end, gfp_t gfp_mask);
void ida_simple_remove(struct ida *ida, unsigned int id);
```

- `ida`：已初始化的 IDA 分配器。input 核心使用共享的 `input_ida` 管理次设备号。
- `start`：允许分配的最小 ID。
- `end`：非零时为范围的**排他上限**；`end == 0` 表示使用该接口支持的最大范围。
- `gfp_mask`：内存分配标志；本流程使用 `GFP_KERNEL`。
- 返回非负 ID 表示成功；负值表示失败，例如内存不足或指定范围没有空闲 ID。

本 BSP 实现通过 `ida_get_new_above()` 查找不小于 `start` 的可用 ID，并检查是否超过上限。IDA 跟踪的是当前已分配和空闲的 ID，并不保证永远沿用上一次分配结果递增：已释放的号码可以再次被分配，也不能假设首次调用一定得到起点，起点可能已被占用。

evdev 连接失败回滚或正常断开时调用 `input_free_minor(minor)`，该函数再通过 `ida_simple_remove(&input_ida, minor)` 释放编号。释放后该编号可以被后续设备复用，因此 `eventN` 不能作为长期固定身份。

### 8.4.4 minor 与 eventN 的关系

本 BSP 在得到次设备号后设置：

```c
dev_no = minor;
if (dev_no < EVDEV_MINOR_BASE + EVDEV_MINORS)
    dev_no -= EVDEV_MINOR_BASE;
dev_set_name(&evdev->dev, "event%d", dev_no);
```

在 evdev 的传统范围内，名称编号是 `minor - 64`；动态范围则直接使用 `minor`。例如：

| 主设备号 | 次设备号 | evdev 名称   |
| ---- | ---- | ---------- |
| 13   | 64   | `event0`   |
| 13   | 65   | `event1`   |
| 13   | 95   | `event31`  |
| 13   | 256  | `event256` |

上表针对本 BSP 的 evdev 实现；`eventN` 的 `N` 与次设备号不一定相同。最终节点是否出现在 `/dev/input/` 还取决于 devtmpfs、udev、mdev 等节点管理机制。

## 8.5 初始化 evdev 与 input_handle

成功取得次设备号后，`kzalloc()` 分配并清零 `struct evdev`。若分配失败，函数设置 `-ENOMEM` 并释放已申请的次设备号。

随后初始化客户端链表、自旋锁、互斥锁和等待队列，将 `exist` 置为 `true`，并设置 `eventN` 名称。这时只是准备 evdev 对象，尚没有应用客户端。

接着源码填充句柄：

```c
evdev->handle.dev = input_get_device(dev);
evdev->handle.name = dev_name(&evdev->dev);
evdev->handle.handler = handler;
evdev->handle.private = evdev;
```

`input_get_device(dev)` 获取对 input 设备的引用；`evdev_free()` 最终以 `input_put_device()` 释放该引用。句柄名称对应当前 `eventN`，`handler` 指向 evdev 处理器，`private` 使事件回调能从句柄找到 `evdev`。

设备模型对象还设置 `devt`、`input_class`、父设备 `&dev->dev` 和 `release = evdev_free`，然后调用 `device_initialize()`。初始化对象不等于已经通过 `device_add()` 注册到设备模型；释放回调在设备引用计数归零时执行。

## 8.6 注册句柄、字符设备和设备对象

### 8.6.1 input_register_handle

```c
error = input_register_handle(&evdev->handle);
```

该调用将同一个句柄的 `d_node` 加入设备的 `dev->h_list`，并将 `h_node` 加入处理器的 `handler->h_list`，建立第 3 章所述的双向关系。失败时执行对象释放和次设备号释放路径；成功只说明句柄已注册，不代表用户程序已经打开节点。

### 8.6.2 cdev_init 和 cdev_add

```c
cdev_init(&evdev->cdev, &evdev_fops);
evdev->cdev.kobj.parent = &evdev->dev.kobj;
error = cdev_add(&evdev->cdev, evdev->dev.devt, 1);
```

`evdev_fops` 提供 `open`、`read`、`poll`、`release`、`ioctl` 等文件操作。`cdev_init()` 初始化字符设备，`cdev_add()` 将一个设备号关联到该字符设备；它不负责创建 `/dev/input/eventN` 路径。

此后访问正确设备号的节点，字符设备层就能将打开操作分派到 `evdev_open()`。节点尚未出现并不必然表示字符设备对象不存在。

### 8.6.3 device_add

```c
error = device_add(&evdev->dev);
```

该调用将设备对象加入设备模型，并通过相应机制暴露 sysfs 信息和设备事件。结合已设置的 class、名称和 `devt`，节点管理机制可创建设备节点；`device_add()` 本身不等价于直接在文件系统中调用 `mknod()`。

`device_add()` 成功后 `evdev_connect()` 返回 `0`；若失败，则进入清理路径，删除已添加的字符设备并继续撤销句柄和其他资源。

## 8.7 打开、事件分发与读取

连接建立后，第 7 章应用程序打开节点，相关路径为：

```text
open("/dev/input/eventN")
    → evdev_open()
        → 分配 evdev_client 和事件缓冲区
        → 挂入 client_list
        → evdev_open_device()
        → file->private_data = client

驱动上报事件并同步
    → input 核心向已打开的 handle 分发
    → evdev_events()
    → evdev_pass_values() / __pass_event()
    → 写入客户端队列；完整帧到达后唤醒等待者

read()
    → evdev_read()
    → 从当前 file->private_data 对应队列取出完整事件记录
```

多个独立打开实例正常情况下分别接收事件；独占抓取时则只向抓取者分发。第一个 evdev 客户端打开时才调用 `input_open_device()`；之后的客户端增加 `evdev->open`，不重复打开 input 句柄。`read()` 按整条 `input_event` 记录返回，并可在一次调用中返回多条记录。

## 8.8 失败回滚与断开

### 8.8.1 evdev_connect 失败路径

本 BSP 按实际完成的步骤进入不同标签：

| 失败位置                                        | 回滚操作                                                     |
| ------------------------------------------- | -------------------------------------------------------- |
| 申请次设备号失败                                    | 直接返回错误，无已分配次设备号需要释放                                      |
| 分配 `evdev` 失败                               | `input_free_minor()`                                     |
| `input_register_handle()` 失败                | `put_device()`，再释放次设备号                                   |
| `cdev_add()` 失败 | 注销已注册句柄，`put_device()`，再释放次设备号                           |
| `device_add()` 失败                           | `evdev_cleanup()` 删除已添加字符设备，再注销句柄、`put_device()` 并释放次设备号 |

`put_device()` 递减设备对象引用计数；最终引用归零时执行 `evdev_free()`，其中释放 input 设备引用并释放 `evdev` 内存。不能在已调用 `put_device()` 的路径上再直接 `kfree(evdev)`，否则可能与释放回调重复释放。

### 8.8.2 正常断开

本 BSP 的 `evdev_disconnect()` 依次执行：

1. `device_del()`：从设备模型中撤销设备对象。
2. `evdev_cleanup()`：标记设备不可用、通知并唤醒客户端、删除 `cdev`；若 input 句柄仍打开，刷新并关闭该句柄。
3. `input_free_minor()`：释放次设备号。
4. `input_unregister_handle()`：从设备和处理器两端移除句柄。
5. `put_device()`：释放设备对象引用，由引用计数决定何时运行 `evdev_free()`。

设备断开后，已经打开的客户端可能仍持有文件引用；它们会被通知，后续读取或操作可能失败，直到各自关闭文件。资源撤销与对象最终释放不是同一时刻，不能在断开时假设所有客户端都已立即消失。

# 9 evdev_open 源码分析

第 8 章中，`evdev_connect()` 为匹配成功的输入设备注册字符设备，并将其文件操作设置为 `evdev_fops`。应用程序打开 `/dev/input/eventN` 后，字符设备层根据设备号找到对应的 `cdev`，并调用操作集中的 `evdev_open()`。本章继续以 Linux 4.1.15 BSP 的 `drivers/input/evdev.c` 和 `drivers/input/input.c` 为准。

分析打开过程前，需要区分输入设备、事件处理器、连接句柄、evdev 对象和应用客户端。

## 9.1 input 对象之间的关系

### 9.1.1 五种对象的职责

| 对象 | 作用 | 例子 |
| --- | --- | --- |
| `struct input_dev` | 由设备驱动注册，描述一个输入设备、其能力和状态 | 第 7 章的 `my_input_dev` |
| `struct input_handler` | 定义一类事件处理方式及匹配、连接和事件回调 | `evdev_handler`、`kbd_handler` |
| `struct input_handle` | 表示一个 `input_dev` 与一个 `input_handler` 之间的连接 | evdev 对象中的 `handle` |
| `struct evdev` | evdev 为某个已连接输入设备维护的上下文及字符设备接口 | 一个 `eventN` 所对应的 evdev |
| `struct evdev_client` | 一个成功打开该 evdev 的独立打开实例，持有自己的事件队列 | 两次独立 `open()` 得到的两个客户端 |

`input_dev` 描述设备，不等于应用访问的字符设备；`input_handler` 描述处理方式，也不是某次 `open()` 创建的客户端。`input_handle` 是两端的连接，而 `evdev` 是 evdev 处理器为这条连接保存的具体数据。

### 9.1.2 从一个设备到多个处理器

假设输入设备 A 同时与 `evdev_handler` 和 `kbd_handler` 成功连接：

```text
                         ┌── input_handle A-evdev ──→ evdev_handler
input_dev A 的 h_list ───┤
                         └── input_handle A-kbd   ──→ kbd_handler
```

每条连接都有自己的 `input_handle`。设备侧通过 `dev->h_list` 管理与它连接的句柄；处理器侧通过 `handler->h_list` 管理连接到该处理器的句柄。若还有输入设备 B，`evdev_handler` 也可以与 B 建立另一条连接，形成 input 设备与处理器的多对多关系。

### 9.1.3 一条 evdev 连接与多个客户端

对于设备 A 与 evdev 的连接，`evdev_connect()` 分配一个 `struct evdev`，其中直接包含 `handle`、`cdev` 和设备模型对象。下面的名称仅用于说明关系：

```text
input_dev A  ←── evdev_A.handle.dev
                      │
                      ├── handler → evdev_handler
                      └── private → evdev_A

evdev_A
├── handle      与 input_dev A 和 evdev_handler 的连接
├── cdev        该连接的字符设备
├── dev         eventN 的设备模型对象
└── client_list
    ├── client A ←── file A 的 private_data ←── 独立 open A
    └── client B ←── file B 的 private_data ←── 独立 open B
```

设备 B 若也成功连接 evdev，会有另一个 `evdev_B` 和另一条内嵌句柄，但仍由同一个 `evdev_handler` 提供处理方法。每次新的独立 `open()` 创建一个客户端；`dup()` 或 `fork()` 共享已有打开文件描述，不会重新调用 `evdev_open()` 创建客户端。

需要特别区分两个名称都叫 `dev` 的成员：

- `evdev->handle.dev`：`struct input_dev *`，指向底层输入设备，用于访问能力、设备打开计数等。
- `evdev->dev`：内嵌的 `struct device`，是 evdev 字符接口的设备模型对象，保存 `eventN` 名称和设备号。

同样，`evdev->handle.handler` 是处理器指针；`evdev->handle.private` 则指回该句柄所属的 `evdev`。它们是在 `evdev_connect()` 中设置的，不是在用户打开设备时才建立。

### 9.1.4 connect 与 open 的分工

```text
匹配和连接阶段：input_dev + evdev_handler
    → evdev_connect()
    → 创建 evdev、注册 handle、cdev 和设备模型对象

应用打开阶段：open("/dev/input/eventN")
    → evdev_open()
    → 为这次独立打开创建 client，按需打开 input handle
```

`connect()` 通常针对一个设备和一个处理器建立一次连接；同一个节点可以被多次独立打开，每次产生各自的客户端缓冲区。连接已经建立不等于该句柄已经打开，也不等于已经有用户空间读者。

## 9.2 从字符设备进入 evdev_open

本 BSP 的 `evdev_connect()` 通过以下操作建立字符设备与操作集的关系：

```c
cdev_init(&evdev->cdev, &evdev_fops);
error = cdev_add(&evdev->cdev, evdev->dev.devt, 1);
```

`evdev_fops` 由 `evdev.c` 预先定义，其中 `.open = evdev_open`，还包括 `.read`、`.poll`、`.release` 等。`connect()` 的工作是将现有操作集绑定到该 `cdev` 并注册字符设备，并非在每次连接时重新实现这些函数。

```c
static int evdev_open(struct inode *inode, struct file *file);
```

- `inode`：被打开的设备节点对应的内核 inode，其 `i_cdev` 指向已匹配的字符设备对象。
- `file`：本次打开对应的内核打开文件对象，后续的文件操作通过它访问私有数据。
- 返回 `0`：打开成功；返回负错误码：打开失败，用户态 `open()` 返回 `-1` 并设置 `errno`。

打开时的主要顺序：

1. 根据 `inode->i_cdev` 找到所属 `evdev`，计算客户端缓冲区大小。
2. 分配并初始化 `evdev_client`，将其加入 `client_list`。
3. 调用 `evdev_open_device()` 检查设备状态，按需打开底层 input 句柄。
4. 将客户端保存到 `file->private_data`，设置文件不可 seek，返回成功。
5. 如果打开底层设备失败，移除并释放客户端，返回错误。

## 9.3 获取 evdev 与计算缓冲区

### 9.3.1 通过 cdev 找到所属对象

```c
struct evdev *evdev =
    container_of(inode->i_cdev, struct evdev, cdev);
```

`cdev` 是 `struct evdev` 内嵌的成员；`container_of()` 根据成员地址和成员在结构体中的偏移，得到包含该成员的 `evdev` 地址。这里不是通过设备名搜索所有输入设备，而是从字符设备层传入的 `inode->i_cdev` 找到已经注册的对应对象。

```text
inode->i_cdev ──→ evdev->cdev
                      ↑
                 container_of
                      ↓
                 所属 struct evdev
```

### 9.3.2 evdev_compute_buffer_size

源码接着使用底层 `input_dev` 计算缓冲区容量：

```c
unsigned int bufsize = evdev_compute_buffer_size(evdev->handle.dev);
```

本 BSP 的计算方法相当于：

```text
n_events = max(dev->hint_events_per_packet × 8, 64)
bufsize  = 将 n_events 向上取整到 2 的幂
```

`hint_events_per_packet` 是设备估计的每个事件帧所需记录数；注册 input 设备时，核心还会计算估计值，并在需要时提高该提示值。`bufsize` 是**事件记录槽位数量**，不是字节数；例如提示值为 10 时，`max(10 × 8, 64) = 80`，向上取整后得到 128 个槽位。

取 2 的幂是为了让客户端环形缓冲区通过 `bufsize - 1` 掩码回绕。一个槽位用于区分队列满和空，不能把槽位数简单等同于始终可保存的未读事件条数；队列溢出时还要处理 `SYN_DROPPED`。

### 9.3.3 客户端结构与缓冲区的总大小

```c
unsigned int size = sizeof(struct evdev_client) +
                    bufsize * sizeof(struct input_event);
```

`struct evdev_client` 的末尾是柔性数组 `buffer[]`，所以分配时除结构体本身外，还需为 `bufsize` 条 `struct input_event` 预留空间。每次独立打开都有自己的这块内存，不能把它理解成所有客户端共用的事件缓冲区。

这里的 `sizeof(struct input_event)` 是**内核中**事件结构体的大小；向用户态复制事件时，evdev 还可能按兼容 ABI 转换。它不一定与第 7.6 节中某个用户态程序的记录大小相同。

## 9.4 分配并初始化客户端

### 9.4.1 两种分配方式

本 BSP 先使用：

```c
client = kzalloc(size, GFP_KERNEL | __GFP_NOWARN);
if (!client)
    client = vzalloc(size);
if (!client)
    return -ENOMEM;
```

`kzalloc()` 分配并清零内存；失败后使用 `vzalloc()` 分配并清零虚拟地址连续的内存。两种分配方式的物理连续性和分配机制不同，但成功后都能通过 `client` 访问结构体及其柔性数组。两次分配都失败时返回 `-ENOMEM`，不继续使用空指针。

在回滚路径中，本 BSP 使用 `kvfree(client)` 统一释放可能由两种方式获得的内存；正常关闭路径则根据分配地址选择 `kfree()` 或 `vfree()`。

### 9.4.2 初始化和加入链表

分配成功后：

```c
client->bufsize = bufsize;
spin_lock_init(&client->buffer_lock);
client->evdev = evdev;
evdev_attach_client(evdev, client);
```

- `bufsize`：记录该客户端的环形缓冲区槽位数量。
- `buffer_lock`：保护客户端缓冲区及其索引。
- `client->evdev`：指回所属的 evdev；客户端不是另一个 input 设备。
- `evdev_attach_client()`：在 `client_lock` 保护下，将 `client->node` 加入 `evdev->client_list`，并使用 RCU 链表操作与事件分发配合。

内存已清零，因此 `head`、`tail`、`packet_head` 等初始为零。客户端先加入链表，之后才调用 `evdev_open_device()`；这并不意味着本次 `open()` 一定成功。若后续步骤失败，必须从链表移除并释放该客户端。

## 9.5 evdev_open_device：打开 evdev

### 9.5.1 检查 exist 和 open

```c
static int evdev_open_device(struct evdev *evdev);
```

返回 `0` 表示成功，负错误码表示失败。它在 `evdev->mutex` 保护下执行以下判断：

```c
if (!evdev->exist)
    retval = -ENODEV;
else if (!evdev->open++) {
    retval = input_open_device(&evdev->handle);
    if (retval)
        evdev->open--;
}
```

- `exist == false`：设备已不可用，返回 `-ENODEV`，不增加打开计数。
- `evdev->open++`：后置自增，条件判断使用**增加前**的值。
- 旧值为 `0`：`!0` 为真，增加计数后调用 `input_open_device()`。
- 旧值大于 `0`：增加计数，但不再次打开同一个 evdev 句柄。
- 首次打开底层设备失败：将 `evdev->open` 减回原值，并向调用者返回错误。

因此 `evdev->open` 是成功打开的 evdev 客户端计数；在打开过程中也会暂时先增加，失败时回滚。`evdev_open_device()` 没有调用底层打开时，成功获得互斥锁的返回值为 `0`，因此直接返回成功。

### 9.5.2 input_open_device 的计数与回调

`input_open_device()` 位于 `drivers/input/input.c`：

```c
int input_open_device(struct input_handle *handle);
```

它通过 `handle->dev` 找到 `input_dev`，在 `dev->mutex` 保护下：

1. 若 `dev->going_away` 为真，返回 `-ENODEV`，不增加计数。
2. 增加 `handle->open`，表示这条句柄增加一次打开。
3. 使用 `!dev->users++` 判断设备原来的用户计数是否为 `0`。若原值为 `0` 且设备驱动提供了 `dev->open` 回调，则调用 `dev->open(dev)`。
4. 若驱动的 `dev->open` 回调失败，回滚 `dev->users` 和 `handle->open`；句柄计数回到零时通过 `synchronize_rcu()` 等待相关事件分发结束，再返回错误。

`dev->open` 是**设备驱动提供的可选回调函数**，`dev->users` 才是该 input 设备的用户计数；它们不是同一个字段。`dev->users` 覆盖所有 handler 对该设备的打开，不仅是 evdev。驱动未设置 `dev->open` 时不会调用该回调，打开仍可成功。

### 9.5.3 三个计数的区别

| 字段 | 层次 | 含义 |
| --- | --- | --- |
| `evdev->open` | evdev | 当前 evdev 的打开实例计数 |
| `evdev->handle.open` | input 句柄 | 这条 evdev 句柄的打开计数；正常的 evdev 首次打开和最后关闭分别增加、减少一次 |
| `evdev->handle.dev->users` | input 设备 | 所有 handler 对该 input 设备的打开计数之和 |

例如，假设开始时没有其他 handler 打开该设备，且设备和各次打开均正常：

| 操作 | `evdev->open` | evdev 句柄 `open` | `input_dev->users` |
| --- | --- | --- | --- |
| 初始 | 0 | 0 | 0 |
| 客户端 A 独立打开 | 1 | 1 | 1 |
| 客户端 B 独立打开同一节点 | 2 | 1 | 1 |
| A 关闭 | 1 | 1 | 1 |
| B 关闭 | 0 | 0 | 0 |

第一个客户端触发 `input_open_device()`；第二个客户端只增加 `evdev->open`。正常存活情况下，关闭最后一个客户端才调用 `input_close_device()`，减少句柄和设备用户计数；设备的 `users` 降为零且提供 `dev->close` 时，核心调用该关闭回调。

若 `kbd` 等其他 handler 已经打开同一设备，表中初始 `users` 不再是零；此时 evdev 第一次打开仍增加它自己的句柄计数和设备 `users`，但不一定调用设备驱动的 `dev->open`。设备断开时另有清理路径，不能直接套用上表的正常关闭过程。

## 9.6 保存私有数据与打开回滚

### 9.6.1 file->private_data

`evdev_open_device()` 成功后：

```c
file->private_data = client;
nonseekable_open(inode, file);
```

`file->private_data` 保存本次打开的客户端，后续 `evdev_read()`、`evdev_release()` 等从中找到对应的客户端及其所属 `evdev`。该字段属于内核 `struct file`，不是用户态文件描述符中直接保存的指针。

`nonseekable_open()` 设置该文件为不可 seek 的设备文件；输入事件是实时记录流，不支持按普通文件偏移定位读取。设置完成后 `evdev_open()` 返回 `0`。

### 9.6.2 错误路径和正常关闭

客户端加入链表后，若 `evdev_open_device()` 返回错误，本 BSP 的回滚顺序为：

1. `evdev_detach_client()`：从链表移除客户端，并等待 RCU 读侧完成。
2. `kvfree(client)`：释放客户端及其缓冲区。
3. 返回原错误码；由于打开失败，不能将这次客户端当作正常打开使用。

正常关闭时，`evdev_release()` 解除该客户端可能持有的独占、移除并释放客户端，然后调用 `evdev_close_device()`；设备仍存在时，它减少 `evdev->open`，在最后一个客户端关闭时调用 `input_close_device()`。若设备已经断开，则由断开清理路径处理底层句柄，关闭路径不能再次照搬正常计数过程。

这一章分析的是节点打开和资源准备。事件如何进入各客户端的 `buffer[]`、阻塞读取如何等待以及 `read()` 如何取出事件，需要沿 `evdev_events()` 和 `evdev_read()` 继续追踪。

# 10 输入事件上报与分发

第 7 章使用定时器上报按键事件，第 8、9 章建立了 evdev 连接及客户端。本章以同一 Linux 4.1.15 BSP 为准，追踪事件从驱动到 evdev 客户端缓冲区的过程。相关源码位于 `drivers/input/input.c`、`drivers/input/evdev.c` 和 `include/linux/input.h`。

## 10.1 先看完整数据路径

```text
设备驱动
  input_event(dev, EV_KEY, KEY_A, 1)
  input_event(dev, EV_SYN, SYN_REPORT, 0)
    ↓
input 核心：input_handle_event()
  input_get_disposition() 判断事件处理方式
  将需要分发的事件暂存到 dev->vals
  同步或缓冲区接近满时调用 input_pass_values()
    ↓
input 核心：input_pass_values() → input_to_handler()
  找到已打开的 handle，调用对应 handler 的回调
    ↓
evdev：evdev_events()
  根据是否独占选择一个客户端或遍历客户端链表
    ↓
evdev_pass_values() → __pass_event()
  构造带时间戳的 input_event，写入各客户端缓冲区
    ↓
应用程序 read()
  evdev_read() 从对应客户端队列取出完整事件记录
```

图中从驱动上报到事件进入客户端队列属于内核处理；应用程序还需打开节点并调用 `read()`，才会取得用户空间数据。事件也可能因能力检查、状态过滤、独占或没有打开的处理器等原因，不到达某个客户端。

## 10.2 input_event：事件上报入口

```c
void input_event(struct input_dev *dev, unsigned int type,
                 unsigned int code, int value);
```

`dev` 是输入设备，`type`、`code`、`value` 分别表示事件类别、具体编码和数值。函数无返回值。上报普通事件后，驱动通常通过 `input_sync(dev)` 标记一组事件结束；该辅助函数会调用 `input_event(dev, EV_SYN, SYN_REPORT, 0)`。

本 BSP 中，`input_event()` 先用 `is_event_supported()` 检查 `type` 是否在有效范围内且已在 `dev->evbit` 中声明；不满足则不进入后续处理。检查通过后，函数通过 `spin_lock_irqsave()` 获取 `dev->event_lock` 并保存、关闭本地中断，再调用 `input_handle_event()`；处理结束后释放锁并恢复中断状态。

因此，从这条路径进入的事件分发回调运行在持有事件自旋锁且本地中断关闭的上下文中，不能睡眠。注册前可为合适的设备状态调用 `input_event()`，但不会向 handler 分发；正常上报还应保证设备及其资源在回调期间有效。

## 10.3 input_get_disposition：决定处理方式

### 10.3.1 输入、输出和处理标志

`input_handle_event()` 调用：

```c
static int input_get_disposition(struct input_dev *dev,
                                 unsigned int type,
                                 unsigned int code, int *pval);
```

函数根据设备能力、事件类型、编码、数值和设备当前状态，返回本次事件的处理标志 `disposition`。对于绝对轴等情况，函数还可能通过 `pval` 调整最终使用的值。这里的 disposition 是**处理标志位**，不是文件描述符或用户空间数据包。

本 BSP 的标志如下：

| 标志 | 值 | 含义 |
| --- | --- | --- |
| `INPUT_IGNORE_EVENT` | `0` | 不转交设备回调或 handler；某些事件仍可能已用于更新内部状态 |
| `INPUT_PASS_TO_HANDLERS` | `1` | 将事件加入待分发数组，之后交给 input handler |
| `INPUT_PASS_TO_DEVICE` | `2` | 若 `dev->event` 存在，调用设备驱动提供的事件回调 |
| `INPUT_SLOT` | `4` | 在当前多点触控事件前补充需要的 `ABS_MT_SLOT` 事件 |
| `INPUT_FLUSH` | `8` | 处理当前同步边界，将已暂存事件交给 handler 并重置计数 |
| `INPUT_PASS_TO_ALL` | `3` | 同时设置传给 handler 和设备回调两个标志 |

`INPUT_PASS_TO_DEVICE` 不是把事件直接写入用户程序；它调用的是 `input_dev` 的 `event` 回调，常用于 LED 等由设备处理的输出或控制事件。`INPUT_PASS_TO_HANDLERS` 则是交给 input 核心中的处理器；用户程序经 evdev 间接读取，而不是作为 `input_handler` 回调直接执行。

`INPUT_SLOT` 服务于多点触控 slot 协议，不是专门为触摸屏模拟器设置的标志。内核在需要切换已发布的 slot 时，将当前 slot 编码插入事件序列；它不单独表示“一帧结束”。

### 10.3.2 按键与同步事件的判断

以本 BSP 的 `EV_KEY` 为例：

1. 检查 `code` 是否在 `dev->keybit` 中声明。
2. `value == 2` 时按重复事件处理，转交 handler，不更新按键状态位。
3. 其他值与 `dev->key` 中的当前按下状态比较；状态变化时更新状态位，并设置 `INPUT_PASS_TO_HANDLERS`。
4. 编码不支持或普通按键状态未发生变化时，保持忽略标志。

因此，连续两次上报 `KEY_A = 1`，第二次通常不会产生第二条普通按下事件；先上报 `0` 再上报 `1` 才形成下一次状态变化。

对于 `EV_SYN/SYN_REPORT`，本 BSP 返回：

```c
INPUT_PASS_TO_HANDLERS | INPUT_FLUSH
```

这表示同步记录本身先加入待分发数组，再根据 `INPUT_FLUSH` 处理这一组事件。其他类型各有规则：例如 `EV_REL` 的零位移被忽略；`EV_ABS` 可进行去抖并更新轴状态；满足条件的 `EV_LED` 可同时传给 handler 和 `dev->event`。不能仅凭某个标志推断所有事件类型都走同一条路径。

## 10.4 input_handle_event：暂存与刷新

### 10.4.1 设备回调与事件数组

获得 `disposition` 后，本 BSP 首先检查 `INPUT_PASS_TO_DEVICE` 和 `dev->event`；两者满足时调用设备驱动回调。接着检查 `dev->vals`：若数组尚未准备，函数直接返回，不会向 handler 分发。该顺序意味着设备回调的判断发生在 `dev->vals` 检查之前。

`input_dev` 中与批量上报有关的成员：

- `vals`：指向 `struct input_value` 数组，暂存待传递给 handler 的事件。
- `num_vals`：当前数组中已暂存的记录数量。
- `max_vals`：数组容量，注册设备时分配。

`struct input_value` 只包含 `type`、`code` 和 `value`，不含用户空间 `struct input_event` 的时间戳。这是**input 核心的设备级暂存数组**，不是第 8、9 章的某个 `evdev_client->buffer[]`。

若带有 `INPUT_PASS_TO_HANDLERS`，函数将当前事件写入 `dev->vals[dev->num_vals]` 并增加 `num_vals`。若同时带 `INPUT_SLOT`，先写入一条 `EV_ABS/ABS_MT_SLOT`，再写入当前事件。

### 10.4.2 SYN_REPORT 触发刷新

本 BSP 的刷新条件可概括为：

```c
if (disposition & INPUT_FLUSH) {
    if (dev->num_vals >= 2)
        input_pass_values(dev, dev->vals, dev->num_vals);
    dev->num_vals = 0;
}
```

对 `SYN_REPORT` 而言，同步记录在判断前已经加入数组。因此 `num_vals >= 2` 通常意味着至少有一条其他待分发记录加上同步记录。若当前只有一个孤立的同步记录，则不调用 `input_pass_values()`，随后仍将 `num_vals` 清零。

`input_pass_values()` 将数组传给 **input handler**，而不是调用 `dev->event` 向设备驱动发送事件。清零的是当前待分发数量，不是逐个清除数组内存，也不是重新设置事件时间戳。

### 10.4.3 数组接近满时提前分发

没有触发 `INPUT_FLUSH` 时，本 BSP 还检查：

```c
dev->num_vals >= dev->max_vals - 2
```

达到阈值后，核心先在数组末尾加入 `input_value_sync`，再调用 `input_pass_values()` 并将 `num_vals` 清零。这是避免暂存数组继续增长的提前分发路径，不要求数组已经完全写满。

本 BSP 的 `input_value_sync` 为 `EV_SYN/SYN_REPORT`，其值为 `1`；驱动常用的 `input_sync()` 则发送值为 `0` 的同步事件。两者都可标记分发边界，不应把合成同步事件的值误写成源码中的 `0`。提前分发也不代替驱动按正常协议在一组数据结束后调用 `input_sync()`。

### 10.4.4 一次按键上报示例

假设设备已注册并声明 `EV_KEY`、`KEY_A`，按键当前为释放状态，且 `dev->num_vals` 初始为 `0`：

| 调用 | 暂存结果 | 数量 |
| --- | --- | --- |
| `input_event(dev, EV_KEY, KEY_A, 1)` | `[EV_KEY, KEY_A, 1]` | 1 |
| `input_sync(dev)` | 再加入 `[EV_SYN, SYN_REPORT, 0]` | 2，随后分发并清零 |

这两条记录构成一个事件帧。若第二次同步前再调用一次 `input_sync()` 而没有其他事件，本 BSP 会跳过只有同步记录的空帧。具体客户端是否收到此帧，还取决于后续句柄打开状态、过滤和独占等条件。

## 10.5 input_pass_values：选择句柄

### 10.5.1 input 层的独占与遍历

`input_pass_values(dev, vals, count)` 首先检查记录数；非零时在 RCU 读侧临界区访问设备的句柄：

1. 读取 `dev->grab`。若存在被独占抓取的 **input_handle**，只向该句柄调用 `input_to_handler()`。
2. 若没有独占句柄，遍历 `dev->h_list`，对 `handle->open` 非零的句柄依次调用 `input_to_handler()`。
3. 如果过滤后记录数变为零，停止继续向后续句柄传递这一批事件。

`dev->grab` 属于 input 设备层，指向 `input_handle`；它与后面 evdev 层的 `evdev->grab` 不是同一个指针。普通路径要求句柄已打开，不是只要 `connect()` 成功就一定向其分发。

本 BSP 在分发后还调用 `add_input_randomness()`，并在设备支持 `EV_REP` 和 `EV_KEY` 等条件下处理按键自动重复。不同版本可能调整随机性处理的位置；这不是构造 evdev 用户数据包的步骤，也不能由此保证任意输入数据具有特定安全强度。

### 10.5.2 input_to_handler：过滤与回调

`input_to_handler()` 从 `handle->handler` 找到处理器：

1. 若处理器提供 `filter`，先逐条执行过滤，将保留的记录压紧到数组前部。
2. 若过滤后记录数为零，直接返回，不调用事件回调。
3. 若存在 `handler->events`，一次传入整个数组和数量。
4. 否则，若存在 `handler->event`，逐条传入 `type`、`code`、`value`。

在本 BSP 中，过滤器句柄被放在设备句柄链表前部；过滤会影响之后处理器看到的记录。`events` 优先于 `event`，但**不是所有 handler 最终都调用 `events`**：只实现 `event` 的处理器按单条回调处理。

evdev 同时设置了 `evdev_events` 和 `evdev_event`。从上述核心批量分发路径进入时优先调用 `evdev_events()`；`evdev_event()` 若被调用，会将单条事件包装成数组，再交给 `evdev_events()`。这是 evdev 自身的实现，不是所有处理器的通用规则。

## 10.6 evdev_events：选择客户端

### 10.6.1 从句柄找到 evdev

`evdev_connect()` 曾将 `evdev->handle.private` 指向 `evdev`，因此 `evdev_events()` 可通过：

```c
struct evdev *evdev = handle->private;
```

找到当前连接对象。函数还获取用于不同客户端时钟设置的时间值，然后在 RCU 读侧访问：

```c
client = rcu_dereference(evdev->grab);
```

`evdev->grab` 指向**独占抓取该 evdev 的客户端**，不是“任意一个当前正在使用设备的应用程序”。没有独占时它为 `NULL`，即使已有多个程序打开节点也是如此。

### 10.6.2 独占和非独占分发

- `client != NULL`：调用 `evdev_pass_values()`，仅向该独占客户端传递。
- `client == NULL`：通过 RCU 遍历 `evdev->client_list`，分别向链表中的客户端传递。

evdev 独占通常还会通过 input 核心抓取 `evdev->handle`，影响其他 handler；但 `dev->grab` 保存的是 input 句柄，`evdev->grab` 保存的是 evdev 客户端。两层指针作用不同，不能相互替代。

## 10.7 evdev_pass_values：构造客户端事件

```c
static void evdev_pass_values(struct evdev_client *client,
                              const struct input_value *vals,
                              unsigned int count, ktime_t *ev_time);
```

`client` 是目标客户端，`vals` 和 `count` 表示待处理的核心事件数组，`ev_time` 保存各时钟类型对应的时间值。函数没有返回值；如果客户端已被撤销，函数直接返回。

本 BSP 对该客户端执行：

1. 根据 `client->clk_type` 从 `ev_time` 选择时间并转换为 `struct input_event` 的时间戳。
2. 获取 `client->buffer_lock`，逐条复制 `input_value` 的 `type`、`code` 和 `value` 到临时 `struct input_event`。
3. 对每条记录调用 `__pass_event(client, &event)`，写入客户端缓冲区。
4. 批次中出现 `EV_SYN/SYN_REPORT` 时记录唤醒需求；释放缓冲区锁后，唤醒 `evdev->wait` 上等待的进程。

该 BSP 中一次 `evdev_pass_values()` 使用同一个选定时间戳处理这一批记录；不同客户端可选择不同的时钟类型。时间戳在 evdev 构造记录时附加，不属于 `input_value` 本身。

## 10.8 __pass_event：写入环形缓冲区

### 10.8.1 写入和索引回绕

本 BSP 的核心操作为：

```c
client->buffer[client->head++] = *event;
client->head &= client->bufsize - 1;
```

`head++` 是后置自增：先用**旧的 `head`** 选择槽位并复制完整事件，再将 `head` 加 1。第二行利用 `bufsize` 为 2 的幂这一条件，使索引在数组范围内回绕。例如 `bufsize = 8`、旧 `head = 7` 时，写入 `buffer[7]`，自增后经 `& 7` 得到新 `head = 0`。

写入由调用者 `evdev_pass_values()` 持有 `buffer_lock` 保护。每个客户端有独立的 `head`、`tail`、`packet_head` 和 `buffer[]`，一个客户端的读取进度不会直接推进另一个客户端的 `tail`。

### 10.8.2 队列满与 SYN_DROPPED

写入并推进 `head` 后，若它追上 `tail`，本 BSP 将这次写入视为溢出：

1. 通过 `(head - 2) & (bufsize - 1)` 设置新的 `tail`。
2. 在新 `tail` 所指位置写入 `EV_SYN/SYN_DROPPED`，时间戳取本次事件时间。
3. 将 `packet_head` 设为新 `tail`，等待完整帧边界。
4. 保留紧随标记之后的最新事件；先前未消费的事件被丢弃。

例如容量为 8，写入前 `tail = 0`、`head = 7`，写入槽位 7 后 `head` 回绕到 0，与 `tail` 相等。源码把 `tail` 改为 6，在槽位 6 放置 `SYN_DROPPED`，最新事件仍在槽位 7。此时 `packet_head = tail = 6`，尚不能把它们作为完整帧读取；后续收到同步边界后才更新可读边界。

若造成溢出的最新事件本身就是 `SYN_REPORT`，同一次 `__pass_event()` 随后会执行同步分支，将 `packet_head` 更新到当前 `head`。因此不应一概认为溢出后一定要等待下一次上报才能出现可读边界。

客户端看到 `SYN_DROPPED` 后，不能继续假定自身维护的状态完整。应忽略直到下一个 `SYN_REPORT` 的事件，并按所需状态使用 `EVIOCG*` ioctl 重新查询；第 7 章示例则选择报错退出。`SYN_DROPPED` 也可能由其他需要重新同步的情况产生，不只来自此处的队列溢出。

### 10.8.3 SYN_REPORT 与唤醒

当当前事件是 `EV_SYN/SYN_REPORT`：

- `__pass_event()` 将 `packet_head` 更新为当前 `head`，发布已完成帧的边界。
- `__pass_event()` 对启用异步通知的客户端调用 `kill_fasync()`，发送可读通知。
- `evdev_pass_values()` 处理完该批记录并释放 `buffer_lock` 后，通过 `wake_up_interruptible()` 唤醒在 `evdev->wait` 上等待的进程。

`packet_head != tail` 表示存在已发布、尚未读取的记录；`head` 已前进但尚未收到同步事件，并不表示那部分未完成帧已经可读。该机制使客户端按帧边界观察事件，但一次 `read()` 返回多少条记录仍受用户缓冲区大小限制。

## 10.9 从上报到应用读取的完整示例

假设 `my_input_dev` 的 evdev 已连接，应用 A、B 独立打开同一节点，没有独占和过滤，且队列没有溢出：

1. 定时器调用 `input_event(my_input_dev, EV_KEY, KEY_A, 1)`，核心更新按键状态并将记录放入 `dev->vals`。
2. 定时器上报 `EV_SYN/SYN_REPORT`；核心加入同步记录，调用 `input_pass_values()`，再清零 `num_vals`。
3. 核心通过已打开的 evdev 句柄调用 `evdev_events()`。同时存在其他已打开 handler 时，它们也可能收到该批事件。
4. 因为 `evdev->grab == NULL`，evdev 分别向客户端 A 和 B 的队列写入带时间戳的按键记录及同步记录，并发布各自的完整帧边界。
5. 两个应用分别调用 `read()`，从自己的队列获取记录；A 的读取不会移除 B 队列中的记录。

`evdev_read()` 在没有完整帧时可阻塞等待；非阻塞模式下可能返回 `-EAGAIN`。设备移除、客户端撤销、信号中断和用户缓冲区大小等情况还会影响读取结果。这里仅连接上报和读取两端，实际读取与错误处理可参见第 7.5 节。

# 11 evdev 的 read 与 write

第 10 章说明了输入事件如何进入各个 evdev 客户端的缓冲区。本章继续分析应用程序读取这些事件，以及向 evdev 节点写入事件的过程。源码仍以 Linux 4.1.15 BSP 的 `drivers/input/evdev.c`、`drivers/input/input.c` 和 `drivers/input/input-compat.c` 为准。

evdev 的文件操作集中，`.read = evdev_read`，`.write = evdev_write`。应用打开 `/dev/input/eventN` 后，读取和写入分别进入这两个函数。写入权限还取决于打开方式、设备节点权限和系统安全策略；能读取节点不意味着一定能写入。

## 11.1 用户空间接口与数据方向

```c
ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);
```

- `fd`：已打开的 evdev 文件描述符；读、写分别要求文件具有对应访问权限。
- `buf`：用户空间缓冲区；`read()` 将数据写入该缓冲区，`write()` 从中读取数据。
- `count`：缓冲区字节数，不是事件条数。
- 成功时返回处理的字节数；失败时用户空间得到 `-1`，具体错误由 `errno` 表示。

两条路径的方向不同：

```text
read：客户端事件队列 → 内核临时事件 → 用户缓冲区
write：用户缓冲区 → 内核临时事件 → input 核心注入
```

应用与 evdev 交换的是一条或多条 `struct input_event` 记录，而不是文本字符串。事件类型及同步帧含义参见第 7.5 节；内核中使用 `input_event_size()` 确定本次调用对应的用户 ABI 记录大小。32 位兼容应用与 64 位内核组合时，用户记录大小可能不同于内核中 `sizeof(struct input_event)`。

## 11.2 evdev_read：读取客户端事件

### 11.2.1 获取客户端并检查长度

```c
static ssize_t evdev_read(struct file *file, char __user *buffer,
                          size_t count, loff_t *ppos);
```

`file->private_data` 是第 9 章打开节点时保存的 `evdev_client`；`client->evdev` 指向所属的 evdev。`buffer` 是用户空间目标地址，`count` 是允许写入的字节数。该接口不是普通的可定位文件读取，`ppos` 不用于选择事件队列位置。

本 BSP 在循环前检查：若 `count != 0` 且小于一条用户 ABI 事件的大小，返回 `-EINVAL`。`count` 不必是记录大小的整数倍，但内核只按完整记录复制；剩余不足一条的空间不会写入部分事件。

### 11.2.2 等待与非阻塞读取

每次进入外层循环时，先检查 `evdev->exist` 和 `client->revoked`。设备已不可用或客户端被撤销时返回 `-ENODEV`。随后检查客户端是否有已发布的记录：

- `packet_head != tail`：存在可读取记录，进入取事件循环。
- `packet_head == tail` 且文件以 `O_NONBLOCK` 打开：返回 `-EAGAIN`。
- 没有记录且为阻塞模式：通过 `wait_event_interruptible()` 等待已发布记录、设备移除或客户端撤销；被信号中断时返回相应错误。

写入队列和同步边界的处理见第 10.8 节。`head` 与 `tail` 不同只能说明队列中可能已有数据；读取判断使用 `packet_head`，未发布的帧不会仅因 `head` 前进而变得可读。

`count == 0` 时不进行数据复制，但本 BSP 仍先检查设备状态和非阻塞条件：非阻塞且没有已发布记录时可能返回 `-EAGAIN`；通过这些检查后返回 `0`。

### 11.2.3 逐条取事件并复制到用户空间

本 BSP 的核心循环：

```c
while (read + input_event_size() <= count &&
       evdev_fetch_next_event(client, &event)) {

    if (input_event_to_user(buffer + read, &event))
        return -EFAULT;

    read += input_event_size();
}
```

内核局部变量 `read` 是已复制的**字节数**，不是事件条数；`buffer + read` 指向用户缓冲区中下一条记录的位置。循环同时要求：

1. 用户缓冲区的剩余空间足够容纳一条完整的用户 ABI 事件。
2. `evdev_fetch_next_event()` 能从该客户端取出一条已发布事件。

`evdev_fetch_next_event()` 在 `buffer_lock` 保护下比较 `packet_head` 和 `tail`；有可读记录时，把 `client->buffer[tail]` 复制到内核局部变量 `event`，推进并回绕 `tail`，返回非零。没有记录时返回零，循环结束。

随后 `input_event_to_user()` 将内核中的事件转换为当前用户 ABI 的格式，并使用 `copy_to_user()` 复制到用户地址；在不需要兼容转换时直接复制内核事件结构。复制失败返回 `-EFAULT`。成功后增加已读字节数，继续读取下一条。

只要已成功复制至少一条记录，外层循环便返回当前字节数，不等待填满整个用户缓冲区。一次读取可包含多条记录，也可能只读取一帧的一部分；应用应按返回的完整记录逐条处理。

需要注意错误顺序：`evdev_fetch_next_event()` 已经推进 `tail` 后才执行用户空间复制。如果 `copy_to_user()` 失败，本 BSP 直接返回 `-EFAULT`，不会把该事件退回队列；即使本次调用此前已复制其他记录，也仍返回错误，而不是先前的字节数。

### 11.2.4 读取示例

假设应用 ABI 的一条记录为 16 字节，客户端已发布 `KEY_A` 按下和对应的 `SYN_REPORT` 两条记录：

| 用户 `count` | 本次结果 |
| --- | --- |
| 8 | 小于一条记录，返回 `-EINVAL` |
| 16 | 最多取一条，成功时返回 16；另一条仍留在客户端队列 |
| 40 | 最多容纳两条完整记录；若仅有这两条且复制成功，返回 32，剩余 8 字节不使用 |

该示例的 16 字节适用于第 7.6 节所述的 i.MX6ULL 32 位旧 ABI；实际程序应使用自身编译环境中的 `sizeof(struct input_event)`，不要硬编码不同 ABI 的记录长度。完整用户程序可参考第 7.5 节。

## 11.3 evdev_write：从用户空间注入事件

### 11.3.1 输入检查和复制

```c
static ssize_t evdev_write(struct file *file,
                           const char __user *buffer,
                           size_t count, loff_t *ppos);
```

`buffer` 指向用户空间事件记录，`count` 是准备写入的字节数。写入并不是向某个客户端的 `buffer[]` 直接追加数据，而是经 evdev 句柄将事件交给 input 核心。

本 BSP 的主要步骤：

1. 若 `count != 0` 且小于 `input_event_size()`，返回 `-EINVAL`。
2. 调用 `mutex_lock_interruptible(&evdev->mutex)`；若等待互斥锁被中断，返回相应错误。
3. 检查 `evdev->exist` 和 `client->revoked`；设备不可用或客户端被撤销时返回 `-ENODEV`。
4. 按完整记录循环调用 `input_event_from_user()`，然后调用 `input_inject_event()`。
5. 解锁并返回已处理的字节数。`count == 0` 时，在成功通过加锁和设备状态检查后返回 `0`。

核心循环简化如下：

```c
while (retval + input_event_size() <= count) {
    if (input_event_from_user(buffer + retval, &event)) {
        retval = -EFAULT;
        goto out;
    }

    retval += input_event_size();
    input_inject_event(&evdev->handle,
                       event.type, event.code, event.value);
}
```

`input_event_from_user()` 使用 `copy_from_user()` 从用户空间复制事件；若使用兼容 ABI，还会转换记录字段。复制失败时返回 `-EFAULT`，并释放互斥锁。由于循环逐条执行，失败前的事件可能已经注入；本 BSP 仍返回错误而不是已处理字节数，不能把失败理解成整次写入没有产生任何作用。

若 `count` 大于或等于一条记录但不是记录大小的整数倍，尾部不足一条的字节不被处理，正常返回值是处理过的完整记录字节数。用户写入的时间戳字段虽然被复制，但这里调用 `input_inject_event()` 时只传递 `type`、`code` 和 `value`；后续 evdev 分发时使用第 10.7 节所述的时间戳，而不是原样转发用户提供的时间。

### 11.3.2 input_inject_event 与独占检查

```c
void input_inject_event(struct input_handle *handle,
                        unsigned int type, unsigned int code, int value);
```

`handle` 是用于注入的 input 句柄；evdev 传入 `&evdev->handle`，核心据此取得 `handle->dev`。函数没有返回值。本 BSP 的处理顺序：

1. 检查 `type` 是否在有效范围内且已在设备的 `evbit` 中声明；不支持时不继续处理。
2. 持有 `dev->event_lock` 并关闭本地中断，进入 RCU 读侧临界区。
3. 读取 `dev->grab`：没有独占句柄，或独占句柄正是当前传入的 `handle`，才调用 `input_handle_event(dev, type, code, value)`。
4. 退出 RCU 读侧临界区，释放锁并恢复中断状态。

如果另一个 input 句柄独占设备，注入事件会被忽略。这里比较的是 **input 句柄**，不是两个 evdev 客户端指针；同一个 evdev 下多个客户端写入时都使用同一条 `evdev->handle`。不能把这项检查理解为对 `evdev->grab` 客户端身份的单独检查。

`input_handle_event()` 后续仍按第 10 章执行编码能力检查、状态过滤、设备回调、暂存及同步分发。同步事件可通过 `EV_SYN/SYN_REPORT` 结束一帧；不支持的编码或重复的普通按键状态可能被忽略。若事件的 disposition 包含 `INPUT_PASS_TO_DEVICE` 且 `dev->event` 存在，还可能调用设备驱动回调；写入并不等于必然驱动某个物理硬件动作。

`input_inject_event()` 没有成功或失败返回值，因此 `write()` 返回已处理的字节数，仅说明这些记录已从用户空间复制并提交给注入路径，不能保证事件被接受、被某个客户端读取或产生硬件效果。

### 11.3.3 按键事件注入示例

假设专用于实验的设备已声明 `EV_KEY` 和 `KEY_A`，当前按键状态为释放，且没有其他 input 句柄独占。用户程序准备如下记录：

```c
struct input_event events[2] = {
    { .type = EV_KEY, .code = KEY_A, .value = 1 },
    { .type = EV_SYN, .code = SYN_REPORT, .value = 0 },
};

ssize_t n = write(fd, events, sizeof(events));
```

其中 `fd` 应来自以可写模式打开的**实验设备节点**。第一条尝试注入按下事件，第二条尝试提交该帧；若核心接受并完成分发，已打开且符合分发条件的处理器及 evdev 客户端可能收到事件。写入释放事件时应使用 `EV_KEY/KEY_A/0`，并再发送 `SYN_REPORT`，以免实验留下按键按下状态。

实际程序须检查 `n < 0` 和非预期的短写，并报告错误。写入可能影响真实设备和其他进程，应仅在明确允许注入的实验环境使用，不应随意向系统键盘等节点发送事件。`write()` 不创建虚拟输入设备；如果需要创建独立的虚拟设备，应另行使用相应的虚拟输入设备接口。

## 11.4 read 与 write 的处理路径总结

```text
read(fd, ...)
  → evdev_read()
  → evdev_fetch_next_event()：从本客户端已发布队列取记录
  → input_event_to_user() → copy_to_user()

write(fd, ...)
  → evdev_write()
  → input_event_from_user() → copy_from_user()
  → input_inject_event(&evdev->handle, ...)
  → input_handle_event()
  → 依据事件类型和状态处理，必要时继续向 handler 分发
```

读取消费的是**当前客户端**队列中的记录；写入通过 input 句柄进入**设备级**事件处理流程。两者虽然都使用 `struct input_event`，但队列归属、方向及返回值能证明的结果不同。

# 12 input 核心层初始化

前面的章节从设备注册、事件匹配和数据传递分析了 input 子系统。本章以 i.MX6ULL Linux 4.1.15 BSP 的 `drivers/input/input.c` 为准，分析 input 核心初始化时准备的设备类别、proc 信息接口和字符设备号范围。

这些资源是后续 input 设备和事件处理器工作的基础。核心初始化本身并不创建某个具体的按键设备，也不会直接创建 `eventN` 字符设备。

## 12.1 初始化入口与总体顺序

本 BSP 中的初始化函数如下：

```c
static int __init input_init(void)
{
    int err;

    err = class_register(&input_class);
    if (err) {
        pr_err("unable to register input_dev class\n");
        return err;
    }

    err = input_proc_init();
    if (err)
        goto fail1;

    err = register_chrdev_region(MKDEV(INPUT_MAJOR, 0),
                                 INPUT_MAX_CHAR_DEVICES, "input");
    if (err) {
        pr_err("unable to register char major %d", INPUT_MAJOR);
        goto fail2;
    }

    return 0;

fail2:
    input_proc_exit();
fail1:
    class_unregister(&input_class);
    return err;
}
```

源码通过 `subsys_initcall(input_init)` 注册初始化入口：input 核心编入内核时，在子系统初始化阶段执行；若配置为模块，则在模块加载时执行其初始化入口。`__init` 表示该函数属于初始化代码，初始化结束后的处理依内核构建和加载方式而定。

成功路径依次完成：

1. 注册 `input_class`，为 input 设备提供设备模型中的类别。
2. 调用 `input_proc_init()`，在启用 proc 文件系统时建立信息查看入口。
3. 预留 input 字符设备使用的一段设备号。

函数成功返回 `0`，失败返回对应的负错误码。初始化准备的是子系统级资源；之后还需要注册具体 `input_dev` 和 `input_handler`，并完成匹配与连接。

## 12.2 class_register：注册 input 设备类别

### 12.2.1 input_class 的定义

本 BSP 中定义：

```c
static char *input_devnode(struct device *dev, umode_t *mode)
{
    return kasprintf(GFP_KERNEL, "input/%s", dev_name(dev));
}

struct class input_class = {
    .name    = "input",
    .devnode = input_devnode,
};
```

`input_class` 是设备模型中的 `struct class`，类别名为 `input`。`class_register(&input_class)` 注册这个类别；在 sysfs 已挂载且初始化成功的系统中，可以在 `/sys/class/input/` 查看该类别。这里注册的是**类别**，不是一次性创建所有输入设备。

`input_devnode()` 根据设备名生成 `input/<设备名>` 形式的节点相对路径。例如，名称为 `event0` 的 evdev 设备，其节点路径通常为 `/dev/input/event0`。实际节点出现还取决于设备对象的注册以及 devtmpfs、用户空间设备管理器等机制；注册 class 或返回路径名称本身不等于立即创建节点。

### 12.2.2 inputN 和 eventN 的关系

在本 BSP 中，`input_allocate_device()` 将 `input_dev` 内嵌设备对象的 `class` 设置为 `&input_class`，并设置 `inputN` 形式的设备模型名称。`input_register_device()` 后续通过 `device_add()` 注册该设备对象。

当设备与 evdev 处理器成功匹配后，`evdev_connect()` 另建一个 `eventN` 设备对象，也将其 `class` 设置为 `&input_class`，将对应的 input 设备对象设置为父对象，并通过 `cdev_add()`、`device_add()` 等步骤建立字符设备接口。

```text
input_class
├── inputN：输入设备的设备模型对象
└── eventN：evdev 为该连接建立的设备模型对象和字符设备接口
```

上图只表示两类对象同属于 input class；具体父子关系和 sysfs 实际路径由各设备对象的注册过程决定。`inputN` 与 `eventN` 不应只按数字推断对应关系，应结合 `/proc/bus/input/devices` 中的 `Sysfs`、`Handlers` 等信息查看。`eventN` 字符设备创建流程见第 8 章。

## 12.3 input_proc_init：创建 proc 信息接口

### 12.3.1 proc 目录和文件

当内核启用 `CONFIG_PROC_FS` 时，本 BSP 的 `input_proc_init()` 主要执行：

```c
proc_bus_input_dir = proc_mkdir("bus/input", NULL);

entry = proc_create("devices", 0, proc_bus_input_dir,
                    &input_devices_fileops);

entry = proc_create("handlers", 0, proc_bus_input_dir,
                    &input_handlers_fileops);
```

上述片段省略了每一步的失败判断，完整源码在创建失败时立即回滚并返回 `-ENOMEM`。成功后，在已挂载的 proc 文件系统中可以看到：

```text
/proc/bus/input/
├── devices
└── handlers
```

- `devices`：查看当前 input 设备的信息及其已连接的 handler 名称。
- `handlers`：查看已注册的 input handler 信息。

它们是 proc 文件系统提供的内核信息接口，不是保存二进制输入事件的 `/dev/input/eventN`。读取 proc 文件通常用来检查设备及处理器关系；应用读取实时事件则使用 event 节点。

如果没有启用 `CONFIG_PROC_FS`，本 BSP 将 `input_proc_init()` 定义为空操作并返回 `0`，`input_proc_exit()` 也为空操作。因此初始化成功不代表任何配置下都存在这些 proc 路径；目标系统还需挂载 proc 文件系统才能访问。

### 12.3.2 devices 与 handlers 的数据来源

这两个文件由各自的 `file_operations` 和 `seq_file` 操作提供内容，并不是初始化时把设备信息写入一个固定文本文件：

- `devices` 的 `open` 调用 `seq_open()`，读取时遍历 `input_dev_list`；`input_devices_seq_show()` 输出设备名称、标识、sysfs 路径、已连接句柄名称和能力位图等。
- `handlers` 的 `open` 也调用 `seq_open()`，读取时遍历 `input_handler_list`；`input_handlers_seq_show()` 输出 handler 名称及适用的附加信息。
- 两者使用 `seq_read()` 等接口支持读取；遍历 input 全局链表时使用 `input_mutex` 保护。

因此，两份输出描述的是读取时内核中已注册对象的情况，具体内容会随驱动、处理器的注册或注销而变化。`devices` 的 `H: Handlers=` 中可能出现 `eventN` 等连接名称；`handlers` 展示的是处理器列表，不能把其中每个处理器都当作 `/dev/input/` 下的设备节点。

### 12.3.3 查看示例

在目标 Linux 系统中：

```sh
cat /proc/bus/input/devices
cat /proc/bus/input/handlers
ls -l /sys/class/input
```

例如，`devices` 中某个输入设备的 `Name` 为 `my_input_dev`，且同一条设备记录的 `Handlers` 包含 `event4`，则该系统中可进一步检查 `/dev/input/event4`。这里的编号仅为示例，实际值取决于当次设备注册和连接情况；读取 event 节点还需要相应的设备节点及权限。

## 12.4 register_chrdev_region：预留设备号

### 12.4.1 参数与范围

```c
err = register_chrdev_region(MKDEV(INPUT_MAJOR, 0),
                             INPUT_MAX_CHAR_DEVICES, "input");
```

在本 BSP 中：

- `INPUT_MAJOR` 为 `13`，是 input 字符设备使用的主设备号。
- `MKDEV(INPUT_MAJOR, 0)` 构造起始设备号，即主设备号 13、次设备号 0。
- `INPUT_MAX_CHAR_DEVICES` 为 `1024`，表示从起始位置预留 1024 个连续设备号，即本处的次设备号 `0` 至 `1023`。
- `"input"` 是注册该设备号范围时使用的名称，不是要创建的设备文件路径。

`register_chrdev_region()` 使用给定的起始设备号申请范围，返回 `0` 表示成功，负错误码表示失败。它与动态申请主设备号的 `alloc_chrdev_region()` 不同；这里的主设备号已由 `INPUT_MAJOR` 指定。

### 12.4.2 预留范围与注册字符设备

预留设备号范围不等于已经绑定文件操作集，也不等于已经在 `/dev/input/` 中创建节点。对于 evdev，后续连接步骤可概括为：

```text
input_init()
  → register_chrdev_region()：预留 input 的设备号范围

evdev_connect()
  → input_get_new_minor()：从 input 的次设备号分配器申请号码
  → cdev_init()、cdev_add()：绑定并注册 evdev 字符设备
  → device_add()：注册 eventN 设备模型对象
  → 节点管理机制按系统配置提供 /dev/input/eventN
```

前一阶段是子系统范围预留；后一阶段才针对具体连接分配次设备号并建立访问接口。传统和动态次设备号范围及 `eventN` 的编号规则见第 8.4 节。

## 12.5 失败回滚与退出

### 12.5.1 input_init 的失败路径

| 失败位置 | 回滚过程 |
| --- | --- |
| `class_register()` | 输出错误并直接返回；后续资源尚未创建 |
| `input_proc_init()` | 它先回滚自身已创建的 proc 条目；`input_init()` 再通过 `fail1` 注销 class |
| `register_chrdev_region()` | 通过 `fail2` 调用 `input_proc_exit()`，再经过 `fail1` 注销 class，返回原错误码 |

`input_proc_init()` 内部也按创建进度回滚：创建目录失败时直接返回；创建 `devices` 失败时移除目录；创建 `handlers` 失败时先移除 `devices`，再移除目录。未成功申请设备号时，不调用 `unregister_chrdev_region()` 释放未取得的范围。

### 12.5.2 input_exit 的清理顺序

本 BSP 的退出函数为：

```c
static void __exit input_exit(void)
{
    input_proc_exit();
    unregister_chrdev_region(MKDEV(INPUT_MAJOR, 0),
                             INPUT_MAX_CHAR_DEVICES);
    class_unregister(&input_class);
}

module_exit(input_exit);
```

其顺序是先移除 proc 条目，再释放字符设备号范围，最后注销 input class。`input_proc_exit()` 在启用 proc 文件系统时移除 `devices`、`handlers` 和 `bus/input` 目录。

这是 input 核心的子系统级退出路径，不替代具体设备驱动和 handler 各自的注销工作；具体对象的句柄、字符设备及引用仍由对应注销和断开流程处理。核心以模块形式加载且满足模块卸载条件时才会执行该模块退出路径；编入内核时不能把它理解成普通驱动卸载步骤。
