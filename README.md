# atlas-rtc-driver

这是一个独立维护的 Linux RTC 驱动源码仓库，目标芯片包括 Micro
Crystal RV8803/RV8804 以及 Epson RX8803/RX8804/RX8900 I2C RTC。

该驱动基于 Atlas 平台使用的 RV8803 内核驱动整理，方便在完整内核树之外进行审阅、补丁修改和外部模块构建。

## 构建

先安装与当前运行内核匹配的 kernel headers，然后执行：

```sh
make
```

如果需要指定内核构建目录：

```sh
make KDIR=/path/to/linux/build
```

清理构建产物：

```sh
make clean
```

## 设备树

支持的 `compatible` 字符串：

- `microcrystal,rv8803`
- `microcrystal,rv8804`
- `epson,rx8803`
- `epson,rx8804`
- `epson,rx8900`

RX8900 支持的可选属性：

- `epson,vdet-disable`
- `trickle-diode-disable`

## 说明

- 只有 I2C 设备配置了 IRQ 时，驱动才会启用闹钟功能。
- RTC 日期范围为 2000-01-01 到 2099-12-31。
- 芯片通过 RTC nvmem 接口暴露 1 字节 NVRAM。
