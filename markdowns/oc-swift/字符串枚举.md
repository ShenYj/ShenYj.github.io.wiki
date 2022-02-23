# 字符串枚举

在 OC 中通过 [NS_STRING_ENUM](https://github.com/ShenYj/ShenYj.github.io/wiki/NS_STRING_ENUM) 对具有指定的原始值类型的常量进行分组定义

与 Swift 混编时， 可以让 OC 下的的常量字符串与 Swift string 类型字符串更好的兼容

这样在 Swift 中就可以方便的作为枚举类型来使用了

- e.g.

    ```Swift
    public class SwiftClass: NSObject {
        
        @objc
        static func swiftFunc() {
            OCClass.test_OCStringEnumFunc(.friday)
        }
    }
    ```
