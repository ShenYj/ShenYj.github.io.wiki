# BLE协议栈

![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/CoreBluetooth/Figure-2-Bluetooth-Low-Energy-implementation-layers-7.png?raw=true)

- [Generic Access Profile (GAP)](https://github.com/ShenYj/ShenYj.github.io/wiki/GAP)

在`BLE`技术领域里有三个方向：BLE APP、BLE固件和BLE协议栈。

其中BLE协议栈是基础，BLE芯片内部提供的固件程序充当驱动，手机上的APP作为控制端。做APP开发无需要太多的专业背景，而作固件开发则需要深入理解协议栈。

BLE协议栈的[官方文档](https://www.bluetooth.com/specifications/bluetooth-core-specification/)可以自由下载阅读，该文档排版优良，颇具可读性。

- [Specifications List](https://www.bluetooth.com/specifications/specs/)

可是文档仅有英文版，整个文档多大2000多页，这无疑增加了非英文读着的阅读困难。网上能够找到的一些关于协议栈的简单介绍，比如这个
[英文](https://learn.adafruit.com/introduction-to-bluetooth-low-energy?view=all)
[中文](https://race604.com/gatt-profile-intro/)，概述了协议栈各层的主要概念，适合通览一遍。
