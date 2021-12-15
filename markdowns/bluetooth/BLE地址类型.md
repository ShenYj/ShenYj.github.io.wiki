# 蓝牙协议栈-BLE地址类型

一个`BLE`设备，可以使用两种类型的地址 (一个BLE设备可同时具备两种地址)

- `Public Device Address`  
- `Random Device Address`  

而`Random Device Address`又分为`Static Device Address`和`Private Device Address`两类

其中`Private Device Address`又可以分为`Non-resolvable Private Address`和`Resolvable Private Address`

它们的关系如下所示：

```utf8

                        Public Device 
                  +--->    Address 
+-------------+   | 
|             |   | 
|     BLE     |   | 
|    Device   +---+       or/and           Static Device 
|             |   |                    +-->   Address 
+-------------+   |                    | 
                  |     Random Device  | 
                  +---->   Address   +-+       or               Non-resolvable 
                                       |                    +-> private address 
                                       |                    | 
                                       |   Private Device   |       or 
                                       +-->    Address   +--+ 
                                                            |      Resolvable 
                                                            +-> private address 
```

估计很多刚接触蓝牙开发的人听到上面的描述可能就蒙蔽了，而网上大部分的`CoreBluetooth`开发资料都是基础中的基础，估计都是相互拷贝的

接下来我以实际的工作经验讲解下地址类型对开发有何影响

17年4月份开始我从事蓝牙设备的开发，当时公司设备芯片从蓝牙3.0升级到蓝牙4.0(BLE， 准确的说是4.2)  
而芯片生产产商为了降低成本（硬件厂商使用蓝牙，需要每年向SIG联盟缴纳费用，这个年费不低，而蓝牙设备也有对应的地址， 如果使用一个固定地址， 同样还需要一比费用）采用了随机设备地址  
这一点对`iOS`开发几乎毫无影响， 然而可苦逼了`Android`的同事， 他们的`API`默认是按照`MAC`地址来搜索、配对和重连的

所以地址类型除了开发上的影响外，另外一方面决定着生产成本
