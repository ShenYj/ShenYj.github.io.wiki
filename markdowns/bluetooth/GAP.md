# Generic Access Profile (GAP)

Generic Access Profile (GAP)通用访问规范层算是BLE协议栈中最顶部的一层，它定义了设备如何广播、扫描、发现和建立连接，以及配置工作角色(Role)、可发现性、广播数据内容和安全相关的参数。

从编程角度来看， GAP中的内容就像是一个config文件，BLE协议栈其它层的工作，都要从GAP中获取初始化参数和配置信息。

GAP中定义了一系列模式(Mode)和规程(Procedure)，二者相互配合，完成广播和连接的工作。

- [角色](#角色)
- [基本信息](#基本信息)
  - [设备地址](#设备地址)

## 角色

有以下几种GAP角色

- Central: 中央设备
- Peripheral: 外围设备
- Broadcaster: 广播者
- Observer: 观察者
- Central & Peripheral

第五种`Central & Peripheral`，在内部是两种角色进行按需转换，并非一种独立的角色

中央设备是向外围发起连接的设备，连接起来后就称为主设备(Master)，Peripheral是向外部广播的设备，连接起来后称为从设备(Slace)。因为建立连接需要进行数据收发，所以无论是Central还是Peripheral，它们都必须具有数据接收和发送的能力。

广播者是一个纯广播设备，观察者是一个纯扫描设备。假如功能需求极其简单，这两种角色可以是只接收或只发送的设备。

iBeacon设备就可以设置为一个广播者角色。

与GAP角色相似的还有一个GATT角色概念。GATT角色包括以下三种：

- GATT Server
- GATT Client
- GATT Server & Client

GATT Server是指数据服务器，有发送数据的需求，GATT Client指数据客户端，有接收数据的需求。
GATT Server的特征值有Read/Write/Indicate等属性，配置后可以收发处理数据；而GATT Client的特征值是没有这些属性的，仅能够扫描读取GATT Server的特征值，针对Server的特征值进行读写。

比如Alert Notification Profile，它是一个主机，提供扫描功能，但是连接后它是数据源，向外部提供数据，承担Server责任，因而它是GAP Central + GATT Server。

总而言之，GAP角色决定了谁广播谁扫描，GATT角色决定了数据从哪里出发。

## 基本信息

### 设备地址

BLE设备地址为6字节，分两部分，前半部分为公司部分，后半部分为设备部分。

一个典型的BLE设备地址为：00A050-123456, 00A050表示Cypress，123456表示设备序号

BLE广播时候会携带设备地址，扫描时候也会记录设备地址，如果两个设备使用相同的地址，则会产生冲突，所以BLE的设备地址应该保证唯一。

后半部分3个字节总共6个字符空间，总的可用地址数：16^6 = 16777216，这个数字对于一个普通的应用已经足够使用了。

为了保证地址唯一性，有以下2个方法：

1. 根据芯片的随机信息生成随机地址
2. 在量产时用上位机累加或随机算法避免重复

第一个方法在PSoC BLE中很常用，它利用芯片的Silicon ID等信息，生成一个3字节的随机数。Silicon ID是一个芯片唯一信息，加上一些算法处理，获得的3字节数在10年遇到重复的几率极小，所以可以在普通的应用中使用。

第二个方法，是在量产的时候，将地址信息写入SFlash，每次地址都不相同，BLE程序启动时候，先从SFlash中读出地址信息并设置自身设备地址。

注意这里的随机地址，只是两种设备相互之间不同，对于某个设备，一旦写入，就是确定了的。这些地址都属于public address.

关于地址类型，可以查看[BLE地址类型](https://github.com/ShenYj/ShenYj.github.io/wiki/BLE地址类型)了解

## 外链

- [Company Identifier](https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers/)