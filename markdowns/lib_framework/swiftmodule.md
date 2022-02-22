# swiftmodule

在 `Xcode 9` 之后， Swift 开始支持静态库

Swift 没有头文件的概念， 那么我们外界要使用 Swift 中用 public 修饰的类和函数怎么办？

> Swift 库中引入了一个全新的文件 `.swiftmodule`

`.swiftmodule` 包含序列化过的 AST , 也包含 SIL。

## 示例

- 以 [DashLine](https://github.com/ShenYj/DashLine) 这个 Swift 库为例，选中 framework 的target 编译后，进入到产物的路径下: `/Users/shenyj/Library/Developer/Xcode/DerivedData/DashLine-eggserwzppvcusctkuqkvbooljiv/Build/Products/Debug-iphonesimulator`

    ```zsh
    .
    ├── DashLine.framework
    │   ├── DashLine
    │   ├── Headers
    │   │   ├── DashLine-Swift.h
    │   │   └── DashLine.h
    │   ├── Info.plist
    │   ├── Modules
    │   │   ├── DashLine.swiftmodule
    │   │   │   ├── Project
    │   │   │   │   ├── x86_64-apple-ios-simulator.swiftsourceinfo
    │   │   │   │   └── x86_64.swiftsourceinfo
    │   │   │   ├── x86_64-apple-ios-simulator.swiftdoc
    │   │   │   ├── x86_64-apple-ios-simulator.swiftmodule
    │   │   │   ├── x86_64.swiftdoc
    │   │   │   └── x86_64.swiftmodule
    │   │   └── module.modulemap
    │   └── _CodeSignature
    │       └── CodeResources
    ├── iOSDemo.app
    └── iOSDemo.swiftmodule
        ├── Project
        │   ├── x86_64-apple-ios-simulator.swiftsourceinfo
        │   └── x86_64.swiftsourceinfo
        ├── x86_64-apple-ios-simulator.swiftdoc
        ├── x86_64-apple-ios-simulator.swiftmodule
        ├── x86_64.swiftdoc
        └── x86_64.swiftmodule
    ```

    多出的 `DashLine.swiftmodule` 就是来配置 Swift 库头文件的
