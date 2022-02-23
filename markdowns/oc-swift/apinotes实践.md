# apinotes实践

- [操作](#操作)
- [apinotes文件最终存放路径](#apinotes文件最终存放路径)
- [实现效果](#实现效果)
  - [疑问](#疑问)
- [资源](#资源)

## 操作

1. 文件命名格式： `SDK名称.apinotes`

    ```yaml
    ---
    Name: OCSDK
    Classes:
    - Name: OCClass
    SwiftName: SDKClass
    Methods:
    - Selector: 'oc_func1'
        MethodKind: Class
        SwiftName: 'func1'
    - Selector: 'oc_func2'
        MethodKind: Class
        SwiftName: 'func2'
    - Selector: 'oc_func3:number2:'
        MethodKind: Instance
        SwiftName: 'func3(_:number2:)'
    ```

2. 将文件放在 SDK 的目录中

    ```zsh
      .
      ├── OCSDK
      │   ├── OCClass.h
      │   ├── OCClass.m
      │   ├── OCSDK.apinotes
      │   └── OCSDK.h
      └── OCSDK.xcodeproj
      ```

3. 在 `Build Phase` 下点击 `+` 号选择 `New Copy files Phase`，将 `.apinotes` 拷贝到 `Framework` 的 `Headers` 目录下:

    ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/apinotes%20copy%20to%20Headers.png?raw=true)

    > 如果在 `Copy Bundle Resources` 中有 `.apinotes` 可以将其删除掉，没必要 copy 到 framework 的根目录下

- 通过这种方式配置 SDK 后，文件会被打包进入 Framework 中, 这样也就保证了使用方能够读取配置

## apinotes文件最终存放路径

- 从最终产物的角度对比一下 `.apinotes` 文件的存放路径

  - `framework`: 在 Framework 的 `Headers` 目录下
  ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/copy%20apinotes%20to%20headers.png?raw=true)

  - `ipa`: 在 `Frameworks/OCSDK.framework` 下， 与库二进制文件同级
  ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/apinotes%20file%20embed-in.png?raw=true)

## 实现效果

通过示例，实现了以下处理

- 将 `OCClass` 这个 OC 类文件在 Swift 下定义为 `SDKClass`
- 将 `oc_func3:number2:` 这个方法定义为 `func3(_:number2:)`

  如图:
  ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/apinotes%20performance.png?raw=true)

> 原 OC 本身的符号并不会被改变， Swift 在调用 OC 方法前会进行解析，在此过程中处理映射

### 疑问

在 `.apinotes` 配置中，除了上面聊天生效配置外，还有两个类方法的重命名，但是实测并没有生效，暂时还不确定原因

## 资源

[APINotes demo 工程](https://github.com/ShenYj/ShenYj.github.io/tree/master/markDownAssets/iOS/lib) 下载

官方参考资料: [API Notes: Annotations Without Modifying Headers](https://clang.llvm.org/docs/APINotes.html)