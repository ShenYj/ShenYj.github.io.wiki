# @_silgen_name

在 Swift 中使用 C 的源文件通常是借助 bridge 文件完成的，类似于与 OC 交互那样处理

Swift 还提供了一种实现方式

准备一份`C`代码

- `.h`文件

    ```c
    #ifndef Test_h
    #define Test_h

    #include <stdio.h>
    int _c_func(int a, int b);

    #endif /* Test_h */
    ```

- `.c`文件

    ```c
    #include "Test.h"

    int _c_func(int a, int b) {
        return a + b;
    }
    ```

在 `Swift` 中做如下声明

```swift
@_silgen_name("_c_func")
func swift_func(_ a: Int32, _ b: Int32) -> Int32
```

这样就能直接调用到 `C`的函数了

```swift
let c = swift_func(30, 20)
print(c)
```
