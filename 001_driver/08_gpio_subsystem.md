# 1 GPIO 子系统概述

本文以正点原子 i.MX6ULL ALPHA 开发板和 Linux 4.1.15 BSP 为背景。GPIO 子系统提供统一的 GPIO 控制器和引脚抽象，使设备驱动不必直接依赖某个 SoC 的寄存器布局。具体引脚编号、复用关系、电气配置和板上连接仍须以对应 DTS、原理图及 BSP 为准。

## 1.1 GPIO 的作用

GPIO（General Purpose Input/Output，通用输入输出）是可由软件控制方向和逻辑电平的数字信号引脚。常见用途包括 LED、按键、复位信号、片选、使能信号和简单状态输入。

GPIO 引脚本身只是 SoC 封装上的 PAD。要正常使用一根引脚，通常需要完成三件事：

1. 通过 Pinctrl/IOMUXC 将 PAD 复用为 GPIO 功能，并设置必要的电气属性。
2. 通过 GPIO 控制器设置输入/输出方向及输出值，或读取输入值。
3. 若用作中断输入，还要将 GPIO 控制器的中断输出接入 Linux IRQ 子系统并配置触发方式。

因此，Pinctrl 负责“引脚接到哪个内部功能”，GPIO 控制器负责“GPIO 线的方向和电平”，IRQ 子系统负责“事件如何通知驱动或用户态”。三者协作但职责不同，具体 Pinctrl 机制参见[前一章](./07_pinctrl.md)。

## 1.2 GPIO 子系统的整体脉络

```text
GPIO 子系统
├── GPIO 控制器驱动（SoC provider）
│   ├── 注册 gpio_chip
│   ├── 实现方向、读写和中断等硬件操作
│   └── 向 GPIO/IRQ 核心描述控制器能力
├── GPIO 核心与消费者驱动
│   ├── 通过设备树描述 GPIO 控制器、引脚和有效电平
│   ├── 驱动申请 GPIO 并调用内核 GPIO API
│   └── 通过 descriptor API 隔离硬件编号细节
├── 用户空间控制入口
│   ├── sysfs GPIO：旧式 export、direction、value、edge 接口
│   ├── 字符设备 GPIO API：较新内核的用户态 GPIO line API
│   ├── 专用字符设备驱动：read/write/ioctl 等自定义接口
│   └── Netlink 等 IPC：由内核驱动定义消息协议
└── 直接硬件访问（调试用途）
    ├── IO/devmem 工具读写物理寄存器
    └── /dev/mem + mmap 映射物理寄存器到用户进程
```

GPIO 控制器驱动通常由 SoC BSP 提供，应用程序一般不应直接管理 GPIO 寄存器。设备树中的 GPIO 引用由消费者驱动解析，内核 GPIO API 再通过控制器驱动完成实际操作。用户态的 sysfs 或字符设备接口则是内核提供的受控边界；直接寄存器访问会绕过该边界。

## 1.3 GPIO 编号与接口版本

旧式 GPIO 整数 API 使用全局 GPIO 编号，旧式 sysfs 的 `export` 也接收该编号。新式内核代码通常使用 GPIO descriptor（`struct gpio_desc`）和 `gpiod_*()` API；用户态则逐步由 GPIO character device API 替代 sysfs GPIO。

全局 GPIO 编号、控制器内偏移、PAD 名称和物理地址不是同一概念。例如 `GPIO1_IO03` 表示 GPIO1 控制器的第 3 根线；其旧式全局编号还受控制器注册顺序和 BSP 配置影响，不能仅凭名字假设为 3。Linux 4.1.15 BSP 中的实际编号应从目标系统的 `/sys/class/gpio/gpiochip*/base`、`ngpio` 及设备树/驱动配置确认。

# 2 GPIO 的控制方式

## 2.1 通过 sysfs GPIO 控制

### 2.1.1 内核配置与属性文件

Linux 4.1.15 可通过旧式 GPIO sysfs 接口，将 GPIO 线导出为 `/sys/class/gpio/gpioN/` 下的属性文件。内核配置通常为：

```text
Device Drivers  --->
  GPIO Support  --->
    /sys/class/gpio/... (sysfs interface) (CONFIG_GPIO_SYSFS)
```

该选项依赖 GPIO 子系统及相关控制器驱动。启用后，系统通常会挂载 sysfs；可检查 `/sys/class/gpio/` 是否存在。该接口在新内核中已弃用，不适合作为新应用的长期接口。

常见属性如下：

| 路径                         | 用途            | 常用值                              |
| -------------------------- | ------------- | -------------------------------- |
| `/sys/class/gpio/export`   | 导出 GPIO 全局编号  | 写入编号，例如 `15`                     |
| `/sys/class/gpio/unexport` | 取消导出          | 写入编号                             |
| `gpioN/direction`          | 设置方向          | `in`、`out`；部分内核支持 `high`、`low`   |
| `gpioN/value`              | 读取或设置逻辑值      | `0`、`1`                          |
| `gpioN/edge`               | 配置输入边沿事件      | `none`、`rising`、`falling`、`both` |
| `gpioN/active_low`         | 设置 sysfs 逻辑极性 | `0`、`1`                          |

### 2.1.2 导出、设置方向和控制电平

本章以 ALPHA 板的 `GPIO1_IO03`（LED0）为例。在该 Linux 4.1.15 BSP 的固定 GPIO 编号映射中，其旧式全局编号为 `3`；使用前仍应通过 `/sys/class/gpio/gpiochip*/base` 核对控制器基址，并确认该线没有被 `gpio-leds` 等驱动占用：

```sh
echo 3 > /sys/class/gpio/export
echo out > /sys/class/gpio/gpio3/direction
echo 1 > /sys/class/gpio/gpio3/value
cat /sys/class/gpio/gpio3/value
echo 3 > /sys/class/gpio/unexport
```

操作顺序为：确认编号可用、导出、设置方向、读写 `value`，最后取消导出。若某根 GPIO 已被内核驱动申请，导出可能失败或返回 `Device or resource busy`；不应通过强行写寄存器绕过占用关系。

`direction` 写入 `high` 或 `low`（若该 BSP 支持）可在设置输出方向时同时给出初始电平，降低切换为输出时出现瞬态电平的可能。`value` 表示经过 `active_low` 处理的逻辑值，不一定与 PAD 上的物理高低电平相同。

## 2.2 用户态程序控制 GPIO 输出

旧式 sysfs 属性可通过 `open()`、`write()` 和 `close()` 操作。本节先建立后续示例共用的基础函数：导出、取消导出、设置方向和设置输出值。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>

int len;
char gpio_path[100];

int gpio_export(char *gpio)
{
    int fd = open("/sys/class/gpio/export", O_WRONLY);
    if (fd < 0)
    {
        perror("Failed to open /sys/class/gpio/export");
        return -1;
    }

    len = strlen(gpio);
    int ret = write(fd, gpio, len);
    close(fd);
    if (ret != len)
    {
        perror("Failed to write to /sys/class/gpio/export");
        return -1;
    }
    return 0;
}

int gpio_unexport(char *gpio)
{
    int fd = open("/sys/class/gpio/unexport", O_WRONLY);
    if (fd < 0)
    {
        perror("Failed to open /sys/class/gpio/unexport");
        return -1;
    }

    len = strlen(gpio);
    int ret = write(fd, gpio, len);
    close(fd);
    if (ret != len)
    {
        perror("Failed to write to /sys/class/gpio/unexport");
        return -1;
    }
    return 0;
}

int gpio_ctrl(char *pathval, char *val)
{
    char file_path[100];
    sprintf(file_path, "%s/%s", gpio_path, pathval);

    int fd = open(file_path, O_WRONLY);
    if (fd < 0)
    {
        perror("Failed to open GPIO control file");
        return -1;
    }

    len = strlen(val);
    int ret = write(fd, val, len);
    close(fd);
    if (ret != len)
    {
        perror("Failed to write to GPIO control file");
        return -1;
    }
    return 0;
}

int main(int argc, char *argv[])
{
    if (argc != 3 || (strcmp(argv[2], "0") != 0 && strcmp(argv[2], "1") != 0))
    {
        fprintf(stderr, "Usage: %s <gpio_number> <value: 0|1>\n", argv[0]);
        return 1;
    }

    snprintf(gpio_path, sizeof(gpio_path), "/sys/class/gpio/gpio%s", argv[1]);

    if (access(gpio_path, F_OK) != 0)
    {
        gpio_export(argv[1]);
    }

    gpio_ctrl("active_low", "1");
    gpio_ctrl("direction", "high");
    gpio_ctrl("value", argv[2]);

    gpio_unexport(argv[1]);

    return 0;
}
```

编译示例：

```sh
arm-linux-gnueabihf-gcc gpioctrl.c -o gpioctrlapp
./gpioctrlapp 3 1
```

示例仅在 GPIO 原先未导出时负责导出和取消导出；若 GPIO 已由其他程序导出，则不会擅自取消该程序的导出状态。实际运行前还需确认 GPIO 未被内核驱动申请。

## 2.3 用户态程序读取 GPIO 输入

本节在 2.2 的程序上增加 `gpio_read_value()`，并修改 `main()` 调用输入方向和读取函数。以下列出累加后的完整源码；导出、取消导出、属性写入和方向设置函数沿用 2.2，不需要重新设计。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>

int len;
char gpio_path[100];
char file_path[100];

int gpio_export(char *gpio)
{
    int fd = open("/sys/class/gpio/export", O_WRONLY);
    if (fd < 0)
    {
        perror("Failed to open /sys/class/gpio/export");
        return -1;
    }

    len = strlen(gpio);
    int ret = write(fd, gpio, len);
    close(fd);
    if (ret != len)
    {
        perror("Failed to write to /sys/class/gpio/export");
        return -1;
    }
    return 0;
}

int gpio_unexport(char *gpio)
{
    int fd = open("/sys/class/gpio/unexport", O_WRONLY);
    if (fd < 0)
    {
        perror("Failed to open /sys/class/gpio/unexport");
        return -1;
    }

    len = strlen(gpio);
    int ret = write(fd, gpio, len);
    close(fd);
    if (ret != len)
    {
        perror("Failed to write to /sys/class/gpio/unexport");
        return -1;
    }
    return 0;
}

int gpio_ctrl(char *pathval, char *val)
{
    sprintf(file_path, "%s/%s", gpio_path, pathval);

    int fd = open(file_path, O_WRONLY);
    if (fd < 0)
    {
        perror("Failed to open GPIO control file");
        return -1;
    }

    len = strlen(val);
    int ret = write(fd, val, len);
    close(fd);
    if (ret != len)
    {
        perror("Failed to write to GPIO control file");
        return -1;
    }
    return 0;
}

int gpio_read_value(char *arg)
{
    sprintf(file_path, "%s/%s", gpio_path, arg);

    int fd = open(file_path, O_RDONLY);
    if (fd < 0)
    {
        perror("Failed to open GPIO value file");
        return -1;
    }

    char buf[2];
    lseek(fd, 0, SEEK_SET);
    int ret = read(fd, buf, sizeof(buf) - 1);
    close(fd);
    if (ret < 0)
    {
        perror("Failed to read GPIO value");
        return -1;
    }
    buf[ret] = '\0';


    if (buf[0] == '1')
    {
        printf("GPIO value is high\n");
        return 1;
    }
    else if (buf[0] == '0')
    {
        printf("GPIO value is low\n");
        return 0;
    }
    else
    {
        return -1;
    } 
}

int main(int argc, char *argv[])
{
    if (argc != 2)
    {
        fprintf(stderr, "Usage: %s <gpio_number>\n", argv[0]);
        return 1;
    }

    snprintf(gpio_path, sizeof(gpio_path), "/sys/class/gpio/gpio%s", argv[1]);

    if (access(gpio_path, F_OK) != 0)
    {
        gpio_export(argv[1]);
    }

    gpio_ctrl("direction", "in");
    gpio_read_value("value");

    gpio_unexport(argv[1]);

    return 0;
}
```

输入电平应结合 `active_low` 与外部电路的有效电平解释。`gpio_read_value()` 返回 `1` 表示逻辑高、`0` 表示逻辑低、负数表示出错。

## 2.4 用户态程序等待 GPIO 中断事件

旧式 sysfs 可将输入 GPIO 的 `edge` 属性配置为上升沿、下降沿或双边沿，并对 `value` 文件描述符执行 `poll()`。本节在输入程序基础上增加 `gpio_interrupt()`，并修改 `main()` 等待事件。以下同样列出累加后的完整源码；前两节的导出、属性操作和输入读取函数保持不变。

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>
#include <fcntl.h>
#include <poll.h>
#include <unistd.h>

#define GPIO_NUM "3" /* GPIO1_IO03，Linux 4.1.15 固定编号映射 */

static int gpio_write_file(const char *file_path, const char *value)
{
    int fd;
    size_t len = strlen(value);
    ssize_t ret;

    fd = open(file_path, O_WRONLY);
    if (fd < 0) {
        perror(file_path);
        return -1;
    }

    ret = write(fd, value, len);
    if (ret != (ssize_t)len) {
        if (ret < 0)
            perror(file_path);
        else
            fprintf(stderr, "short write: %s\n", file_path);
        close(fd);
        return -1;
    }

    close(fd);
    return 0;
}

static int gpio_export(const char *arg)
{
    return gpio_write_file("/sys/class/gpio/export", arg);
}

static int gpio_unexport(const char *arg)
{
    return gpio_write_file("/sys/class/gpio/unexport", arg);
}

static int gpio_ctrl(const char *arg, const char *attr, const char *value)
{
    char file_path[128];

    snprintf(file_path, sizeof(file_path),
             "/sys/class/gpio/gpio%s/%s", arg, attr);
    return gpio_write_file(file_path, value);
}

static int gpio_direction(const char *arg, const char *direction)
{
    return gpio_ctrl(arg, "direction", direction);
}

static int gpio_set_value(const char *arg, const char *value)
{
    return gpio_ctrl(arg, "value", value);
}

static int gpio_read_value(const char *arg)
{
    char file_path[128];
    char buf[4];
    int fd;
    ssize_t ret;

    snprintf(file_path, sizeof(file_path),
             "/sys/class/gpio/gpio%s/value", arg);
    fd = open(file_path, O_RDONLY);
    if (fd < 0) {
        perror(file_path);
        return -1;
    }

    ret = read(fd, buf, sizeof(buf) - 1);
    if (ret < 0) {
        perror("read value");
        close(fd);
        return -1;
    }
    close(fd);
    if (ret == 0)
        return -1;

    buf[ret] = '\0';
    if (buf[0] == '1') {
        printf("the value is high\n");
        return 1;
    } else if (buf[0] == '0') {
        printf("the value is low\n");
        return 0;
    }

    fprintf(stderr, "invalid GPIO value: %s\n", buf);
    return -1;
}

static int gpio_interrupt(const char *arg)
{
    char file_path[128];
    char buf[8];
    struct pollfd fds[1];
    int fd;
    int ret;

    if (gpio_direction(arg, "in") < 0 ||
        gpio_ctrl(arg, "edge", "rising") < 0)
        return -1;

    snprintf(file_path, sizeof(file_path),
             "/sys/class/gpio/gpio%s/value", arg);
    fd = open(file_path, O_RDONLY | O_NONBLOCK);
    if (fd < 0) {
        perror(file_path);
        return -1;
    }

    (void)read(fd, buf, sizeof(buf));
    fds[0].fd = fd;
    fds[0].events = POLLPRI | POLLERR;
    fds[0].revents = 0;

    ret = poll(fds, 1, -1);
    if (ret <= 0) {
        perror("poll");
        close(fd);
        return -1;
    }

    if (fds[0].revents & (POLLPRI | POLLERR)) {
        if (lseek(fd, 0, SEEK_SET) < 0) {
            perror("lseek");
            close(fd);
            return -1;
        }
        ret = (int)read(fd, buf, sizeof(buf) - 1);
        if (ret < 0) {
            perror("read value");
            close(fd);
            return -1;
        }
        buf[ret] = '\0';
        printf("GPIO%s event, value=%s", arg, buf);
    }

    close(fd);
    return 1;
}

int main(void)
{
    char gpio_path[64];
    int exported = 0;
    int ret;

    snprintf(gpio_path, sizeof(gpio_path), "/sys/class/gpio/gpio%s", GPIO_NUM);
    if (access(gpio_path, F_OK) != 0) {
        if (gpio_export(GPIO_NUM) < 0)
            return 1;
        exported = 1;
    }

    ret = gpio_interrupt(GPIO_NUM);
    if (exported && gpio_unexport(GPIO_NUM) < 0)
        ret = -1;

    return ret < 0 ? 1 : 0;
}
```

`edge` 可设置为 `"rising"`、`"falling"` 或 `"both"`。此处 `poll()` 使用 `-1` 无限等待；收到事件后通过 `lseek()` 回到文件开头并重新读取 `value`。sysfs GPIO 中断事件适合简单验证；需要可靠的事件队列或多路 GPIO 管理时，应采用内核驱动/IRQ 子系统或目标内核支持的 GPIO character device API。

## 2.5 通过 IO/devmem 命令读写 GPIO 寄存器

板级 Linux 镜像可能包含 `devmem`、`devmem2` 或名为 `io` 的寄存器访问工具。命令名称、参数顺序和访问宽度取决于工具实现；执行前应先查看该工具的帮助信息。以下以常见 `devmem ADDRESS [WIDTH [VALUE]]` 形式说明。读操作不带 `VALUE`，带 `VALUE` 时执行写操作。

i.MX6ULL GPIO 控制器的基址及常用寄存器偏移如下：

| 寄存器             | 偏移              | 用途                        |
| --------------- | --------------- | ------------------------- |
| `DR`            | `0x00`          | 输出数据；读取时也可观察输出寄存器值        |
| `GDIR`          | `0x04`          | 方向，位为 1 表示输出，位为 0 表示输入    |
| `PSR`           | `0x08`          | 引脚采样状态                    |
| `ICR1` / `ICR2` | `0x0C` / `0x10` | 配置 0–15 / 16–31 号线的中断触发类型 |
| `IMR`           | `0x14`          | 中断屏蔽位，置位表示使能对应中断          |
| `ISR`           | `0x18`          | 中断状态；写 1 清除对应状态位          |
| `EDGE_SEL`      | `0x1C`          | 双边沿触发选择                   |

GPIO1 的物理基址为 `0x0209C000`。例如 `GPIO1_IO03` 对应寄存器位 3：

```sh
# 读取 GPIO1 的方向寄存器和输出数据寄存器
devmem 0x0209C004 32
devmem 0x0209C000 32

# 以下命令使用 shell 算术保留其他 GPIO 位，只修改 bit 3。
# 先确保 PAD 已由 Pinctrl 配置为 GPIO1_IO03，且 GPIO1_IO03 未被驱动占用。
devmem 0x0209C004 32 $(( $(devmem 0x0209C004 32) | 0x8 ))
devmem 0x0209C000 32 $(( $(devmem 0x0209C000 32) | 0x8 ))
devmem 0x0209C000 32 $(( $(devmem 0x0209C000 32) & ~0x8 ))
```

ALPHA 板常见的 LED0 连到 `GPIO1_IO03`，对应 GPIO1 `DR` bit 3、`GDIR` bit 3。使用前仍须核对具体板卡原理图和当前设备树；LED 可能是低电平点亮，也可能已由 `gpio-leds` 驱动占用。上述寄存器命令只演示 GPIO 控制器寄存器，不会自动完成 IOMUXC 复用配置或 PAD 电气配置。

GPIO 中断相关寄存器也可以通过同类工具查看和设置。每根 GPIO 在线路对应的 `ICR1`/`ICR2` 中占 2 位：`00` 低电平、`01` 高电平、`10` 上升沿、`11` 下降沿；置位 `IMR` 对应位以使能中断，向 `ISR` 对应位写 1 清除挂起状态。以下仅示意 GPIO1_IO03 的上升沿字段计算：

```sh
# ICR1 中 GPIO1_IO03 的字段位于 [7:6]，10b 表示上升沿。
devmem 0x0209C00C 32 $(( ( $(devmem 0x0209C00C 32) & ~0xC0 ) | 0x80 ))

# 使能 GPIO1_IO03 中断；ISR 为写 1 清除。
devmem 0x0209C014 32 $(( $(devmem 0x0209C014 32) | 0x8 ))
devmem 0x0209C018 32 0x8
```

这类寄存器操作不会为应用程序建立 Linux IRQ 事件通知，也不会替代内核中断处理程序。只适用于隔离的裸机/早期 bring-up 调试，不能与 GPIO 控制器驱动并发使用；否则可能破坏内核保存的状态、导致中断风暴或影响其他设备。具体触发位定义须以 i.MX6ULL 参考手册为准。

## 2.6 通过 `/dev/mem` 和 `mmap()` 访问寄存器

### 2.6.1 `/dev/mem` 的作用与访问限制

`/dev/mem` 是 Linux 提供的字符设备，通常表示物理地址空间。将其与 `mmap()` 结合，可把允许访问的物理地址区间映射进用户进程地址空间，以用户态指针读写设备寄存器。该操作访问的是物理地址映射，不是任意访问内核虚拟地址，也不等同于获得内核态执行权限。

访问通常要求 root 或相应 capability，并受内核配置、架构和安全策略限制。例如 `CONFIG_DEVMEM`、`CONFIG_STRICT_DEVMEM` 可能影响 `/dev/mem` 是否存在及哪些物理区间可映射；容器环境也可能禁止访问。root 权限并不保证任意地址都可读写。

直接访问可能绕过驱动的互斥、时钟、电源管理、寄存器锁和 IRQ 管理，误写寄存器会导致系统挂起或硬件异常。正常 GPIO 控制应优先采用内核 GPIO API，通过既有用户态接口访问；`/dev/mem` 只适用于受控调试环境。

### 2.6.2 `mmap()` 参数与返回值

```c
#include <sys/mman.h>

void *mmap(void *addr, size_t length, int prot, int flags,
           int fd, off_t offset);
int munmap(void *addr, size_t length);
```

`mmap()` 参数说明：

- `addr`：期望的映射起始虚拟地址；通常传 `NULL`，由内核选择。
- `length`：映射长度，单位为字节。
- `prot`：映射权限，可组合 `PROT_READ`、`PROT_WRITE`、`PROT_EXEC`；`PROT_NONE` 表示不可访问。
- `flags`：映射属性，必须包含 `MAP_SHARED` 或 `MAP_PRIVATE`。设备寄存器通常使用 `MAP_SHARED`。
- `fd`：已打开的 `/dev/mem` 文件描述符。
- `offset`：映射物理地址对应的文件偏移，必须按系统页大小对齐。

成功时返回映射起始地址，失败返回 `MAP_FAILED`（即 `(void *)-1`），不能只用“返回值小于 0”判断。`munmap()` 用于解除映射；其 `length` 应覆盖原映射区间。

映射设备寄存器时，物理地址页对齐是关键：先将目标地址向下对齐到页边界，再把页内偏移加到映射基址上。常见 ARM Linux 页大小为 4096 字节，但程序应通过 `sysconf(_SC_PAGESIZE)` 获取实际值。

### 2.6.3 使用 `/dev/mem` 控制 ALPHA 板 GPIO1_IO03

下面以 ALPHA 板的 `GPIO1_IO03` 为例，将 GPIO1 寄存器映射到用户空间，并循环设置该引脚的高低电平。GPIO1_IO03 的 PAD 复用应先由设备树/Pinctrl 设置为 GPIO；程序不负责 IOMUXC 配置，也不应在内核驱动正在使用该 GPIO 时运行。

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <fcntl.h>
#include <sys/mman.h>

#define MX6UL_PAD_GPIO1_IO03__GPIO1_IO03                          0x0068 0x02F4 0x0000 0x5 0x0

#define GPIO1_IOMUXC_BASE 0x020E0000
#define GPIO1_BASE 0x0209C000
#define MAP_SIZE 0x1000

#define MUX_CTL_GPIO1_IO03  (GPIO1_IOMUXC_BASE + 0x0068)
#define PAD_CTL_GPIO1_IO03  (GPIO1_IOMUXC_BASE + 0x02F4)

#define GPIO1_DR            (GPIO1_BASE + 0x00)
#define GPIO1_GDIR          (GPIO1_BASE + 0x04)
#define GPIO1_PSR           (GPIO1_BASE + 0x08)

int LED_ON(volatile unsigned int *gpio_base)
{
    // Set GPIO1_IO03 as output
    *((volatile unsigned int *)(gpio_base + (GPIO1_GDIR - GPIO1_BASE)/4)) |= (1 << 3);
    // Set GPIO1_IO03 high
    *((volatile unsigned int *)(gpio_base + (GPIO1_DR - GPIO1_BASE)/4)) &= ~(1 << 3);
    return 0;
}

int LED_OFF(volatile unsigned int *gpio_base)
{
    // Set GPIO1_IO03 as output
    *((volatile unsigned int *)(gpio_base + (GPIO1_GDIR - GPIO1_BASE)/4)) |= (1 << 3);
    // Set GPIO1_IO03 low
    *((volatile unsigned int *)(gpio_base + (GPIO1_DR - GPIO1_BASE)/4)) |= (1 << 3);
    return 0;
}

int Set_iomux(volatile unsigned int *gpio_iomux_base)
{
    unsigned int val;

    val = gpio_iomux_base[(MUX_CTL_GPIO1_IO03 - GPIO1_IOMUXC_BASE)/4];
    val &= ~0xF;
    val |= 0x5;

    gpio_iomux_base[(MUX_CTL_GPIO1_IO03 - GPIO1_IOMUXC_BASE)/4] = val;


    gpio_iomux_base[(PAD_CTL_GPIO1_IO03 - GPIO1_IOMUXC_BASE)/4] = 0x10B0;

    return 0;
}

int main()
{

    int fd = open("/dev/mem", O_RDWR | O_SYNC);
    if (fd < 0) {
        perror("open");
        return -1;
    }

    volatile unsigned int *gpio1_iomux_base = mmap(NULL, MAP_SIZE, PROT_READ | PROT_WRITE, MAP_SHARED, fd, GPIO1_IOMUXC_BASE);
    if (gpio1_iomux_base == MAP_FAILED) {
        perror("mmap");
        close(fd);
        return -1;
    } 
    Set_iomux(gpio1_iomux_base);

    volatile unsigned int *gpio1_base = mmap(NULL, MAP_SIZE, PROT_READ | PROT_WRITE, MAP_SHARED, fd, GPIO1_BASE);
    if (gpio1_base == MAP_FAILED) {
        perror("mmap");
        close(fd);
        return -1;
    } 

    while (1)
    {
        LED_ON(gpio1_base);
        usleep(500000); // 500ms
        LED_OFF(gpio1_base);
        usleep(500000); // 500ms
    }

    munmap((void *)gpio1_base, MAP_SIZE);
    munmap((void *)gpio1_iomux_base, MAP_SIZE);
    close(fd);

    return 0;
}
```

映射寄存器時使用 `volatile`，避免編譯器把硬體讀寫當作普通内存存取而省略或合併；它不提供跨进程互斥，也不保证所有平台上的硬件访问顺序。需要严格顺序或并发控制时，应由内核驱动通过 `readl()`/`writel()` 等 MMIO API 管理。

## 2.7 用户空间与内核空间的 GPIO 通信方式

用户空间与内核空间之间可以通过多种机制交换 GPIO 控制请求或状态：

- **字符设备 `read`/`write`/`ioctl`**：驱动定义设备节点和命令协议，适合需要稳定 ABI、权限控制和设备生命周期管理的专用功能。
- **sysfs 属性**：适合将少量内核对象属性以文本形式呈现；GPIO sysfs 属于旧式接口，不宜作为新接口设计范例。
- **`mmap()`**：把驱动允许映射的内存区域映射到用户进程；相比 `/dev/mem`，由专用驱动控制映射范围更安全，但寄存器访问的并发和生命周期仍须设计。
- **Netlink**：适用于内核与用户态之间的消息及事件通信，需要定义消息格式、权限和错误处理。
- **GPIO character device API**：较新内核提供的用户态 GPIO line 请求与事件接口；可用性和 ABI 版本取决于目标内核。

这些机制提供的是访问通道，不改变 GPIO 硬件本身的复用、方向、电平和中断语义。应用层应优先使用 GPIO 专用 API 或受控字符设备接口，而不是把 `/dev/mem` 当作通用内核通信手段。

## 2.8 本章小结

- GPIO 控制需要 Pinctrl、GPIO 控制器和 IRQ 子系统按职责配合。
- Linux 4.1.15 可使用 sysfs GPIO 的 `export`、`direction`、`value` 和 `edge` 属性；GPIO 编号必须从目标板实际配置确认。
- 用户态程序可通过文件操作设置输出、读取输入，并用 `poll()` 等待 sysfs 边沿事件。
- IO/devmem 命令和 `/dev/mem` 映射直接访问物理寄存器，容易与内核驱动冲突，仅应用于受控调试。
- ALPHA 板 `GPIO1_IO03` 可用于寄存器位操作示例，但实际连接、极性、复用和驱动占用须以具体板卡配置为准。

# 3 GPIO 调试

GPIO 调试时需要同时确认 GPIO 控制器中的线状态，以及 Pinctrl 中 PAD 的复用状态。debugfs 提供内核调试信息的只读视图，可用于检查 GPIO 是否已申请、由哪个消费者使用，以及引脚当前对应的复用功能。它不是稳定的用户态 ABI，文件和输出格式可能随内核版本及驱动实现变化。

## 3.1 启用并挂载 debugfs

debugfs 需要内核启用 `CONFIG_DEBUG_FS`。在 `make menuconfig` 中可检查：

```text
Kernel hacking  --->
    Compile-time checks and compiler options  --->
        [*] Debug Filesystem
```

选项菜单位置会随内核版本略有变化。配置并启动对应内核后，可将 debugfs 挂载到 `/sys/kernel/debug`：

```sh
mount -t debugfs none /sys/kernel/debug
```

挂载需要 root 权限。若目录中没有预期文件，先检查文件系统是否已挂载以及内核是否启用了 `CONFIG_DEBUG_FS`：

```sh
mount | grep debugfs
ls -la /sys/kernel/debug
```

debugfs 未挂载时目录可能为空；即使挂载成功，也只有注册了相应调试节点的子系统和驱动才会显示文件。

## 3.2 查看 GPIO 控制器和 GPIO 使用情况

GPIO 核心在启用 debugfs 后通常提供 `/sys/kernel/debug/gpio`。读取该文件可查看已注册 GPIO 控制器及其 GPIO line 状态：

```sh
cat /sys/kernel/debug/gpio
```

输出通常包含控制器名称、全局编号范围、GPIO 数量，以及已申请 GPIO 的方向、逻辑状态、消费者名称或 IRQ 信息。具体字段取决于内核版本和控制器驱动。未出现在占用列表中的 GPIO 不一定代表电气上可安全使用，还需检查设备树、Pinctrl、原理图和板级外设连接。

排查某个 GPIO 时，可结合 `GPIO1_IO03` 与 sysfs GPIO 编号 `3`（本章指定的 Linux 4.1.15 固定编号映射）搜索输出，并确认消费者字段是否显示 LED、按键或其他设备驱动。若该线已经被驱动申请，应用程序不应再尝试重复导出或直接写寄存器。

## 3.3 查看 Pinctrl 引脚与复用状态

GPIO debugfs 展示 GPIO 控制器侧的线状态；Pinctrl debugfs 展示 PAD、复用功能及电气配置。先列出 Pinctrl 控制器目录：

```sh
ls /sys/kernel/debug/pinctrl
```

目录中可见控制器的设备名，选择对应的 `xxx_pinctrl` 目录后查看控制器和引脚信息。以下以 `<controller>` 表示实际目录名：

```sh
cat /sys/kernel/debug/pinctrl/<controller>/pins
cat /sys/kernel/debug/pinctrl/<controller>/pinmux-pins
cat /sys/kernel/debug/pinctrl/<controller>/pingroups
cat /sys/kernel/debug/pinctrl/<controller>/pinmux-functions
cat /sys/kernel/debug/pinctrl/<controller>/pinconf-pins
```

常见文件用途如下：

- `pins`：控制器注册的 pin 编号和名称。
- `pinmux-pins`：pin 当前的 mux 使用者及复用状态。
- `pingroups`：控制器提供的引脚组。
- `pinmux-functions`：控制器提供的复用功能及其可用组。
- `pinconf-pins`：驱动能够读取或显示的引脚电气配置。

并非每个控制器都会提供全部文件；文件名、内容和可显示的配置取决于内核版本、debugfs 配置以及具体 pinctrl 驱动。若某个文件不存在，应以该控制器目录实际列出的文件和对应驱动实现为准。Pinctrl 状态显示为 GPIO 复用，只说明 PAD 已选择 GPIO 功能，不表示 GPIO 方向、电平或中断已经配置。

## 3.4 GPIO 与 Pinctrl 联合排查

以 ALPHA 板 `GPIO1_IO03` 为例，推荐按以下顺序检查：

1. 在 Pinctrl 的 `pins`、`pinmux-pins` 中确认对应 PAD 已配置为 GPIO，而非 UART、定时器等其他复用功能。
2. 在 `/sys/kernel/debug/gpio` 中确认 GPIO1 控制器已注册，并检查该线是否已被其他消费者申请。
3. 若已被申请，沿消费者名称检查相应设备树节点和驱动；不要再从 sysfs 或 `/dev/mem` 并发操作。
4. 若未被占用，再检查 GPIO 方向、逻辑电平、`active_low`、PAD 电气配置及板上 LED/按键的有效电平。

debugfs 信息用于观察和定位问题，不负责配置引脚。正常 GPIO 控制仍应通过内核 GPIO API 或系统提供的受控用户态接口完成。

# 4 GPIO 子系统 API 函数

Linux GPIO API 经历了从整数编号接口到 GPIO descriptor 接口的演进。旧接口使用 `gpio_` 前缀，新接口以 `gpiod_` 开头，并通过 `struct gpio_desc` 描述一根 GPIO。新驱动应优先采用 descriptor API。

## 4.1 ALPHA LED 设备树配置

本节以正点原子 i.MX6ULL ALPHA 板的 LED0 为例。常见连接为 `GPIO1_IO03`，并采用低电平点亮。消费者节点通过 `led-gpios` 描述 GPIO，通过 `pinctrl-0` 描述 PAD 复用。

```dts
#include <dt-bindings/gpio/gpio.h>

&iomuxc {
    imx6ul-evk {
        pinctrl_gpio_led: gpio-ledgrp {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__GPIO1_IO03 0x1b0b0
            >;
        };
    };
};

/ {
    gpio-led-demo {
        compatible = "alientek,gpio-led-demo";
        led-gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_gpio_led>;
        status = "okay";
    };
};
```

- `MX6UL_PAD_GPIO1_IO03__GPIO1_IO03`：选择 PAD 的 GPIO1_IO03 复用功能。
- `0x1b0b0`：PAD 电气配置示例，实际值须依据参考手册、原理图和板级配置核对。
- `led-gpios`：描述 GPIO1 控制器第 3 号线，并声明 LED 低有效。
- `pinctrl-names` 与 `pinctrl-0`：将 default 状态关联到 GPIO PAD 配置组。

若原设备树中已有 `gpio-leds` 节点占用 LED0，应禁用或移除该 LED 子节点后再启用本例，避免两个驱动同时申请同一 GPIO。



使用`cat /proc/device-tree/gpio`可查看dts节点是否创建成功。

## 4.2 获取单个 GPIO descriptor

`struct gpio_desc` 是 GPIO descriptor 的内核抽象，代表一根由 GPIO 控制器管理的 GPIO line。消费者驱动通过 GPIO API 获取 descriptor，再使用 `gpiod_*()` 系列函数配置方向、读取或设置逻辑电平。消费者接口声明位于 `include/linux/gpio/consumer.h`；具体内核版本中的内部结构定义可见 `drivers/gpio/gpiolib.h`。驱动应将 descriptor 视为不透明对象，不直接访问其内部字段。

```c
struct gpio_desc *gpiod_get(struct device *dev, const char *con_id,
                            enum gpiod_flags flags);
struct gpio_desc *gpiod_get_index(struct device *dev, const char *con_id,
                                  unsigned int idx, enum gpiod_flags flags);
struct gpio_desc *gpiod_get_optional(struct device *dev, const char *con_id,
                                     enum gpiod_flags flags);
struct gpio_desc *gpiod_get_index_optional(struct device *dev,
                                           const char *con_id,
                                           unsigned int idx,
                                           enum gpiod_flags flags);
void gpiod_put(struct gpio_desc *desc);
```

参数说明：

- `dev`：GPIO 消费者对应的设备对象，设备树解析以其关联节点为依据。
- `con_id`：GPIO 功能名称。传入 `"led"` 时通常查找 `led-gpios` 属性。
- `idx`：同一 GPIO 属性中的索引，从 0 开始。
- `flags`：获取时的初始配置，例如 `GPIOD_ASIS`、`GPIOD_IN`、`GPIOD_OUT_LOW` 和 `GPIOD_OUT_HIGH`。

`gpiod_get()` 成功返回 descriptor，失败返回 `ERR_PTR()`；`gpiod_get_optional()` 在 GPIO 属性不存在时返回 `NULL`，其他失败仍返回 `ERR_PTR()`。`gpiod_put()` 释放通过非 devm 接口申请的 descriptor，并归还 GPIO line。使用 `devm_gpiod_get()` 时由 devres 自动释放，不应再手动调用 `gpiod_put()`。

`gpio_set_value()` 属于旧整数接口，`gpiod_set_value()` 属于 descriptor 接口。descriptor API 根据设备树 phandle 解析 GPIO，不需要驱动硬编码全局编号。`desc_to_gpio(desc)` 可将 descriptor 转换成旧式全局 GPIO 编号，仅用于兼容旧接口；新驱动不应依赖该编号。

## 4.3 Platform LED 驱动

本模块通过设备树 `compatible` 匹配，在 `probe()` 中取得 LED descriptor，并在 `remove()` 中释放。

```c
#include <linux/gpio/consumer.h>
#include <linux/module.h>
#include <linux/of.h>
#include <linux/platform_device.h>
#include <linux/slab.h>

struct led_data { struct gpio_desc *led; };

static int led_probe(struct platform_device *pdev)
{
    struct led_data *data = devm_kzalloc(&pdev->dev, sizeof(*data), GFP_KERNEL);
    if (!data)
        return -ENOMEM;
    data->led = gpiod_get(&pdev->dev, "led", GPIOD_OUT_HIGH);
    if (IS_ERR(data->led))
        return PTR_ERR(data->led);
    platform_set_drvdata(pdev, data);
    gpiod_set_value(data->led, 0);
    return 0;
}

static int led_remove(struct platform_device *pdev)
{
    struct led_data *data = platform_get_drvdata(pdev);
    gpiod_set_value(data->led, 1);
    gpiod_put(data->led);
    return 0;
}

static const struct of_device_id led_match[] = {
    { .compatible = "alientek,gpio-led-demo" }, { }
};
MODULE_DEVICE_TABLE(of, led_match);
static struct platform_driver led_driver = {
    .probe = led_probe, .remove = led_remove,
    .driver = { .name = "alientek-gpio-led", .of_match_table = led_match },
};
module_platform_driver(led_driver);
MODULE_LICENSE("GPL");
```

Platform 总线依据 `compatible` 匹配后调用 `led_probe()`。`gpiod_get()` 的 `con_id` 为 `"led"`，因此解析 `led-gpios`。若获取后还存在其他可能失败的初始化步骤，应在错误路径中调用 `gpiod_put()`。

## 4.4 GPIO 方向、电平与 IRQ API

```c
int gpiod_get_direction(const struct gpio_desc *desc);
int gpiod_direction_input(struct gpio_desc *desc);
int gpiod_direction_output(struct gpio_desc *desc, int value);
int gpiod_get_value(const struct gpio_desc *desc);
void gpiod_set_value(struct gpio_desc *desc, int value);
int gpiod_to_irq(const struct gpio_desc *desc);
```

- `gpiod_get_direction()`：0 表示输出，1 表示输入，负数表示错误。
- `gpiod_direction_input()` 和 `gpiod_direction_output()`：配置 GPIO 方向；输出函数同时设置初始逻辑值。
- `gpiod_get_value()`：读取逻辑值，并按 active-low 标志转换；错误以负值返回。
- `gpiod_set_value()`：设置逻辑值，返回类型为 `void`。
- `gpiod_to_irq()`：将 descriptor 映射为 Linux IRQ，成功返回 IRQ 号，失败返回负错误码。

在 4.3 的 `led_probe()` 局部变量声明处增加 `ret`、`direction` 和 `value`，并在成功取得 `data->led` 后执行以下操作：

```c
ret = gpiod_direction_output(data->led, 1);
if (ret) {
    gpiod_put(data->led);
    return ret;
}

gpiod_set_value(data->led, 0); /* 低有效 LED 点亮 */
direction = gpiod_get_direction(data->led);
value = gpiod_get_value(data->led);
dev_info(&pdev->dev, "direction=%d, value=%d\n", direction, value);
if (direction < 0 || value < 0)
    dev_err(&pdev->dev, "failed to read GPIO state\n");
```

`gpiod_to_irq()` 通常用于输入 GPIO 中断：取得输入 descriptor 后调用该函数，再将得到的 IRQ 号传给 IRQ 注册 API。将 LED 输出线转换为 IRQ 不构成有意义的事件输入示例。

GPIO 控制器可能位于 I2C/SPI 等可睡眠总线上，此时应使用 `gpiod_get_value_cansleep()`、`gpiod_set_value_cansleep()` 等接口，并确保调用处允许睡眠。

## 4.5 API 版本注意事项

GPIO descriptor API 在 Linux 4.1.15 BSP 中已经存在，但具体函数、标志和设备树支持仍应以 BSP 内核头文件为准。新旧接口可以并存，旧接口常以 `gpio_` 开头，新接口常以 `gpiod_` 开头；新驱动应使用 descriptor API，不要把较新内核新增的接口直接套入旧 BSP。

# 5 GPIO 三级设备树节点

GPIO 属性有时位于设备的子节点中，而不是 Platform 设备节点本身。例如，一个 Platform 设备节点下可以组织多个 LED 子节点。子节点中的 GPIO 资源应按子节点读取，不能把父设备的 `dev` 直接传给只查询父节点属性的 `gpiod_get()`。

## 5.1 子节点设备树结构

以下结构中，`gpio-child-demo` 是 Platform 设备，`led0`、`led1` 是其直接子节点。每个子节点分别描述一根 GPIO；引脚及极性须以实际 ALPHA 板原理图为准。

```dts
gpio-child-demo {
    compatible = "alientek,gpio-child-demo";
    pinctrl-names = "default";
    pinctrl-0 = <&pinctrl_gpio_leds>;

    led0 {
        gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
        label = "user-led0";
    };

    led1 {
        gpios = <&gpio1 4 GPIO_ACTIVE_LOW>;
        label = "user-led1";
    };
};

&iomuxc {
    imx6ul-evk {
        pinctrl_gpio_leds: gpio-ledsgrp {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__GPIO1_IO03 0x1b0b0
                MX6UL_PAD_GPIO1_IO04__GPIO1_IO04 0x1b0b0
            >;
        };
    };
};
```

父节点本身的 GPIO 属性可由 `gpiod_get(dev, ...)` 获取；GPIO 属性放在子节点时，则应遍历对应 child node 并按 child firmware node 解析。

## 5.2 遍历子节点并获取 GPIO

较新内核提供 device/fwnode 遍历接口，可统计并遍历设备的直接子节点，再由 `fwnode_get_named_gpiod()` 读取当前子节点中的 GPIO 属性：

```c
unsigned int device_get_child_node_count(struct device *dev);
struct fwnode_handle *device_get_next_child_node(
    struct device *dev, struct fwnode_handle *child);
struct gpio_desc *fwnode_get_named_gpiod(
    const struct fwnode_handle *fwnode, const char *propname, int index,
    enum gpiod_flags dflags, const char *label);
```

- `device_get_child_node_count()`：返回设备直接子节点数量，不递归统计孙节点。
- `device_get_next_child_node()`：查找下一个子节点；驱动也可用 `device_for_each_child_node()` 宏完成遍历。
- `fwnode_get_named_gpiod()`：从指定 firmware node 的 `propname` 属性中获取 GPIO descriptor。

```c
#include <linux/gpio/consumer.h>
#include <linux/property.h>

static int gpio_children_probe(struct platform_device *pdev)
{
    struct fwnode_handle *child;
    struct gpio_desc *desc;
    unsigned int count;
    int ret = 0;

    count = device_get_child_node_count(&pdev->dev);
    dev_info(&pdev->dev, "child node count: %u\n", count);

    device_for_each_child_node(&pdev->dev, child) {
        desc = fwnode_get_named_gpiod(child, "gpios", 0,
                                      GPIOD_OUT_LOW, "gpio-child-demo");
        if (IS_ERR(desc)) {
            ret = PTR_ERR(desc);
            continue;
        }
        gpiod_set_value_cansleep(desc, 1);
        gpiod_put(desc);
    }
    return ret;
}
```

示例逐个读取子节点的 `gpios` 第 0 项，将其配置为输出后设置逻辑高电平，随后释放 descriptor。实际驱动若要长期控制 GPIO，应将 descriptor 保存到设备私有数据中，不应在操作后立即释放。

### 5.2.1 Linux 4.1.15 的兼容方式

`device_get_child_node_count()`、`device_get_next_child_node()` 和 `fwnode_get_named_gpiod()` 属于较新的 firmware-node 路径，正点原子 Linux 4.1.15 BSP 不应默认具有这些接口。旧 BSP 通常使用 `for_each_child_of_node()` 遍历 `struct device_node`，再通过 `of_get_named_gpio_flags()` 读取整数 GPIO 编号，并用旧式整数 GPIO API 申请和释放。若 BSP 已回移植 descriptor API，应以本地内核头文件为准。

# 6 Pinctrl 使用

Pinctrl 子系统负责 PAD 的复用选择和电气配置；GPIO 子系统负责 GPIO line 的方向、逻辑电平及 IRQ 映射。使用 GPIO 时，设备树通常同时描述 Pinctrl default 状态和 GPIO phandle，确保 GPIO 控制器操作前 PAD 已复用为 GPIO。

## 6.1 Pinctrl 使用步骤

显式控制 Pinctrl 状态时，基本流程如下：

1. 在设备树中定义 pin group，并在消费者节点中通过 `pinctrl-names`、`pinctrl-0` 关联状态。
2. 调用 `pinctrl_get(dev)` 获取消费者句柄。
3. 调用 `pinctrl_lookup_state(p, "default")` 查找状态。
4. 调用 `pinctrl_select_state(p, state)` 应用 pinmux 和 pinconf 配置。
5. 设备移除时调用 `pinctrl_put(p)` 释放句柄。

Platform 核心可能在驱动 `probe()` 前自动选择 default 状态。驱动再次显式选择 default 主要用于说明 API；需要运行时切换的状态应由驱动在适当时机选择。

## 6.2 Pinctrl 相关 API

```c
struct pinctrl *pinctrl_get(struct device *dev);
void pinctrl_put(struct pinctrl *p);
struct pinctrl_state *pinctrl_lookup_state(struct pinctrl *p,
                                          const char *name);
int pinctrl_select_state(struct pinctrl *p,
                         struct pinctrl_state *state);
```

- `pinctrl_get()`：根据设备取得句柄；成功返回指针，失败返回 `ERR_PTR()`。
- `pinctrl_put()`：释放 `pinctrl_get()` 取得的句柄。
- `pinctrl_lookup_state()`：按 `pinctrl-names` 中的名称查找状态；失败返回 `ERR_PTR()`。
- `pinctrl_select_state()`：应用该状态，成功返回 0，失败返回负错误码。

`devm_pinctrl_get()` 是 managed 版本，由 devres 自动释放；使用该接口时不再调用 `pinctrl_put()`。

## 6.3 ALPHA LED 的 DTS 状态

为 LED0 定义 GPIO mux group，并在设备节点中声明 `default` 状态。以下消费者节点与 4.1 的 `gpio-led-demo` 是同一设备定义的关键内容，不应在 DTS 中重复创建同名节点或重复 label。

```dts
&iomuxc {
    imx6ul-evk {
        pinctrl_gpio_led: gpio-ledgrp {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__GPIO1_IO03 0x1b0b0
            >;
        };
    };
};

/ {
    gpio-led-demo {
        compatible = "alientek,gpio-led-demo";
        led-gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&pinctrl_gpio_led>;
    };
};
```

## 6.4 在 Platform 驱动中选择状态

在 4.3 的 `struct led_data` 中增加 Pinctrl 句柄和状态指针：

```c
struct led_data {
    struct gpio_desc *led;
    struct pinctrl *pinctrl;
    struct pinctrl_state *default_state;
};
```

使用前在驱动中包含 Pinctrl consumer API 头文件：`#include <linux/pinctrl/consumer.h>`。

在 `led_probe()` 中，取得 Pinctrl 句柄、查找并选择 default 状态，然后再获取 GPIO：

```c
data->pinctrl = pinctrl_get(&pdev->dev);
if (IS_ERR(data->pinctrl))
    return PTR_ERR(data->pinctrl);

data->default_state = pinctrl_lookup_state(data->pinctrl, "default");
if (IS_ERR(data->default_state)) {
    ret = PTR_ERR(data->default_state);
    pinctrl_put(data->pinctrl);
    return ret;
}

ret = pinctrl_select_state(data->pinctrl, data->default_state);
if (ret) {
    pinctrl_put(data->pinctrl);
    return ret;
}
```

在 `led_probe()` 开始处需声明 `int ret;`。若后续 `gpiod_get()` 失败，也要先执行 `pinctrl_put(data->pinctrl)` 再返回；在 `led_remove()` 中释放两个资源：

```c
gpiod_set_value(data->led, 1);
gpiod_put(data->led);
pinctrl_put(data->pinctrl);
```

创建顺序为 Pinctrl 句柄、GPIO descriptor，清理顺序则相反。若使用 `devm_pinctrl_get()`，Pinctrl 句柄由 devres 自动释放，但仍需按所用 GPIO 获取 API 配对释放 GPIO descriptor。

## 6.5 本章小结

- Pinctrl 选择 PAD 的复用功能并设置电气属性，GPIO API 控制 GPIO line 的方向、电平和中断映射。
- 设备树通过 `pinctrl-names` 和 `pinctrl-N` 将消费者状态关联到 pin group。
- `pinctrl_get()`、`pinctrl_lookup_state()`、`pinctrl_select_state()` 和 `pinctrl_put()` 构成显式状态管理流程。
- Platform 核心可能在 probe 前自动应用 default 状态；驱动运行时切换其他状态时再显式调用 `pinctrl_select_state()`。

# 7 通过属性文件动态切换引脚复用

Pinctrl 状态可由驱动在运行期间切换。驱动可建立 sysfs 设备属性，将当前状态保存在设备私有数据中；用户态写入状态名称后，驱动调用 `pinctrl_select_state()` 应用对应的 pin group。

本例将 UART1_TX_DATA PAD 在 GPIO1_IO16 与 UART1_DCE_TX 功能之间切换。UART1 状态仅用于说明 mux 切换；若 UART1 控制器或串口 console 正在使用该 PAD，必须先解除占用，不能让两个消费者同时控制同一引脚。

## 7.1 定义两个 Pinctrl 状态

```dts
&iomuxc {
        pinctrl_gpio_leds: gpio-leds {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__GPIO1_IO03    0x17059
            >;
        };

        pinctrl_uart1_tx_func: uart1_tx_func_grp {
            fsl,pins = <
                MX6UL_PAD_GPIO1_IO03__UART1_DTE_TX    0x1b0b1
            >;
        };
    };
};

/ {
    my-gpio-led {
            compatible = "alientek,my-gpio-led";
            pinctrl-names = "myledctrl", "uart";
            pinctrl-0 = <&pinctrl_gpio_leds>;
            pinctrl-1 = <&pinctrl_uart1_tx_func>;
            led-gpios = <&gpio1 3 GPIO_ACTIVE_LOW>;
            status = "okay";
    };
};
```

`pinctrl-names` 声明两个状态名称，`pinctrl-0` 和 `pinctrl-1` 分别关联对应 pin group。PAD 配置值和该引脚当前占用情况应以 ALPHA 板原理图、BSP DTS 及 `imx6ull-pinfunc.h` 为准。

## 7.2 实现创建属性文件控制复用

```c
#include <linux/module.h>
#include <linux/platform_device.h>
#include <linux/of.h>
#include <linux/gpio/consumer.h>
#include <linux/fs.h>
#include <linux/uaccess.h>
#include <linux/gpio.h>
#include <linux/device.h>

static struct pinctrl *pinmux_pinctrl;
static struct pinctrl_state *func1_state;
static struct pinctrl_state *func2_state;

int ret;

static int pinctrl_get_lookup_state(struct device *dev)
{

    pinmux_pinctrl = devm_pinctrl_get(dev);
    if (IS_ERR(pinmux_pinctrl))
    {
        return PTR_ERR(pinmux_pinctrl);
    }

    func1_state = pinctrl_lookup_state(pinmux_pinctrl, "myledctrl");
    if (IS_ERR(func1_state))
    {
        return PTR_ERR(func1_state);
    }

    func2_state = pinctrl_lookup_state(pinmux_pinctrl, "uart");
    if (IS_ERR(func2_state))
    {
        return PTR_ERR(func2_state);
    }

    return 0;
}

static ssize_t selectmux_store(struct device *dev, struct device_attribute *attr, const char *buf, size_t count)
{
    int select;
    if (kstrtoint(buf, 10, &select))
        return -EINVAL;

    if (select == 1)
    {
        ret = pinctrl_select_state(pinmux_pinctrl, func1_state);
        if (ret < 0)
        {
            printk("pinctrl_select_state func1 error! \n");
            return ret;
        }
    }
    else if (select == 0)
    {
        ret = pinctrl_select_state(pinmux_pinctrl, func2_state);
        if (ret < 0)
        {
            printk("pinctrl_select_state func2 error! \n");
            return ret;
        }
    }
    return count;
}

DEVICE_ATTR_WO(selectmux);

static int pinmux_probe(struct platform_device *pdev)
{   
    pr_info("pinmux_probe called\n");

    ret = pinctrl_get_lookup_state(&pdev->dev);
    if (ret < 0)
    {
        printk("pinctrl_get_lookup_state error! \n");
        return -1;
    }

    device_create_file(&pdev->dev, &dev_attr_selectmux);

    return 0;
}

static int pinmux_remove(struct platform_device *pdev)
{
    device_remove_file(&pdev->dev, &dev_attr_selectmux);
    return 0;
}

static const struct of_device_id pinmux_of_match[] = {
    { .compatible = "alientek,my-gpio-led" },
    { }
};

static struct platform_driver pinmux_driver = {
    .probe = pinmux_probe,
    .remove = pinmux_remove,
    .driver = {
        .name = "imx6ull-pinmux",
        .owner = THIS_MODULE,
        .of_match_table = pinmux_of_match,
    },
};

module_platform_driver(pinmux_driver);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("TF");
```



## 7.4 用户态切换状态

属性位于 Platform 设备的 sysfs 目录下，具体设备目录名可先从 `/sys/bus/platform/devices/` 查询：

```sh
echo 1 > /sys/bus/platform/devices/<pinmux-demo设备名>/selectmux
echo 0 > /sys/bus/platform/devices/<pinmux-demo设备名>/selectmux
```

写入 `uart` 后，驱动选择 `uart` 状态；写入 `gpio` 后，驱动恢复 GPIO 复用状态。写入其他字符串会返回 `EINVAL`，切换失败时 `mode` 保留旧值，因此读取属性可获知最近一次成功选择的状态。

此属性仅用于受控演示。复用切换可能改变引脚电气连接，写入权限应限制给可信用户；使用 UART 功能时不得再由 GPIO 驱动或其他设备驱动操作同一 PAD。真实产品还应将切换行为与外设关闭、状态同步及异常回滚流程一并设计。
