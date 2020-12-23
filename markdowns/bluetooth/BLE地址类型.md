# 蓝牙协议栈-BLE地址类型

一个`BLE`设备，可以使用两种类型的地址（一个BLE设备可同时具备两种地址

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
