# Embedded Linux Wiki

> 自用记录 Linux Kernel、BSP 以及嵌入式 Linux 开发过程中的学习、实践与问题排查。  
> 文章内容部分来源于网络。

## Linux Kernel

这里主要记录 Linux 内核相关知识，包括内核子系统、驱动框架、设备树以及实际开发中的调试经验。

| 模块 | 内容 |
| --------------------------------- | ---------------------------------- |
| [设备树](linux/basic/device-tree.md) | DTS、DTSI、DTB、DTC、设备节点、compatible 等 |
<!-- | Pinctrl | Pin 复用、IOMUX、Pin 配置 |
| GPIO | GPIO 配置、API 及调试 |
| Linux 设备模型 | Device、Driver、Bus、Platform |
| Sysfs | `/sys`、设备属性及驱动接口 |
| Proc | `/proc` 节点及驱动调试 | -->

## 总线

* [UART](linux/bus/uart.md)
* [I2C](linux/bus/i2c.md)
<!-- * SPI
* USB -->

---

## 关于这些笔记

本文档中的很多内容来自实际开发（RK 平台）和调试过程，会结合具体平台进行说明，例如 RK3576、RK3588。
