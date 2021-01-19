# 利用`xcconfig`文件完成多环境配置

`xcconfig`本质上是一个`key-value`配置文件  
`xcconfig`文件命名建议: `所在目录-Project名称.环境` (参考`CocoaPods`)  
`xcode build settings`环境参数缩写查询资料: [xcodebuildsettings](https://xcodebuildsettings.com)

## 一、`xcconfig`文件的创建和配置导入

1. 新建`xcconfig`文件, 保证项目结构清晰, 单独新建目录管理`xcconfig`配置文件

    > ![新建xcconfig文件](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-xcconfig-files.png?raw=true)

2. `Project` - `Configurations`下, 为不同的`Configurations`选择不同的`xcconfig`文件

    > ![设置xcconfig](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-xcconfig-setting.png?raw=true)

这里`xcconfig`文件的创建和导入配置就完成了  
同时通过截图可以看到, 有两层入口, 可以直接配置`Project`, 也可以针对`Target`进行配置导入

***

## 二、结合多环境`hosts`的配置, 利用`xcconfig`实现

- 分别在上面新建的`xcconfig`文件下新增以下内容, 用来模拟网络请求的域名

    - `Config-MultiEnvByXCConfig.Release.xcconfig`  
        `HOST_URL = 127.0.0.1`  

    - `Config-MultiEnvByXCConfig.Debug.xcconfig`  
        `HOST_URL = 127.0.0.2`
    
    > 注意`Value`前后不要添加`"`
    > 如果是域名, `//`会被识别为注释, 解决方案是提前声明一个`/`的变量
    ```Objc
    SLASH=/
    HOST_URL = http:${SLASH}/127.0.0.1
    ```
    > {}和()等价

- 在`Info.plist`中添加`xcconfig`内的环境变量

    > ![增加环境变量到info.plist中](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-scheme-user-defined-infoplist.png?raw=true)

- 代码中使用

    ```Objc
    NSString *hostURL = [[[NSBundle mainBundle] infoDictionary] objectForKey:@"HOST_URL"];
    self.describeLabel.text = hostURL;
    ```

这样就完成了`xcconfig`多环境的简单配置

但是这样简单的操作下来, 调试时仍然不够方便, 如果需要验证多环境, 起码目前是需要在`Edit Scheme`中切换`Debug`/`Release`的

可以结合`Scheme`为不同的`Configurations`设置不同的`Scheme`, 每次编译不同环境, 直接切换`Scheme`, 而不是一个`Scheme`修改`Configurations`来切换环境

`xcconfig`更强大之处是在控制`Build settings`中的选项, 将零散的配置项汇总到`xcconfig`配置文件中, 保证一个环境下的配置一目了然的目的

***

## 三、`xcconfig`来设置`Build Settings`选项

- `Other Linker Flags`

    平时配置动态库/静态库会设置`Other Linker Flags`, 比如现在想要配置`AFNetworking`, 在`Config-MultiEnvByXCConfig.Release.xcconfig`文件中增加如下配置

    ```Objc
    // ld -> build settings 中的 Other Linker Flags
    OTHER_LDFLAGS = -framework "AFNetworking"
    ```

    编译`Release`这个`Configurations`, 切换到`Build Settings`下检查`Other Linker Flags`选项

    > ![ld配置](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-xcconfig-ld.png?raw=true)

    刚刚`Config-MultiEnvByXCConfig.Release.xcconfig`同步生效了, 因为只设置了一个`xcconfig`文件, 对比`Debug`中是没有包含的

    > 并且支持条件参数
    >
    ```Objc
    OTHER_LDFLAGS[config=Debug][sdk=iphonesimulator*][arch=x86_64]=-framework "AFNetworking"
    ```

***

## 四、`xcconfig`冲突

通过上面导入`xcconfig`配置可见, 导入选项是单选, 只能选择指定某一个`xcconfig`配置文件

在使用`CocoaPods`后, 默认提供了`Debug`和`Release`的`xcconfig`配置

![自定义配置与pod配置](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-xcconfig-with-pod.png?raw=true)

将`Debug`下的配置改为自定义的, 再次执行`pod install`结束后提示

```zsh
[!] CocoaPods did not set the base configuration of your project because your project already has a custom config set. In order for CocoaPods integration to work at all, please either set the base configurations of the target `MultiEnvByXCConfigWOConflict` to `Target Support Files/Pods-MultiEnvByXCConfigWOConflict/Pods-MultiEnvByXCConfigWOConflict.debug.xcconfig` or include the `Target Support Files/Pods-MultiEnvByXCConfigWOConflict/Pods-MultiEnvByXCConfigWOConflict.debug.xcconfig` in your build configuration (`MultiEnvByXCConfigWOConflict/Config/Config-MultiEnvByXCConfigWOConflict.Debug.xcconfig`).
```

由于我们存在自定义配置, 所以`CocoaPods`并不会强制去覆盖选中的`xcconfig`

处理方案

- 在自定义`xcconfig`中导入`CocoaPods`的`xcconfig`

```Objc
#include "Pods/Target Support Files/Pods-MultiEnvByXCConfigWOConflict/Pods-MultiEnvByXCConfigWOConflict.debug.xcconfig"
```

> 注意前面需要补充根目录`Pods/`

> 这种处理方案仍然存在问题

两个不同的`xcconfig`设置相同的`KEY`, 以目前的场景, 在我自定义的`xcconfig`中`#include`了`CocoaPods`的`xcconfig`, 在`Pod`的`xcconfig`中会设置`OTHER_LDFLAGS`并导入`Podfile`中的依赖库, 在我自定义的`xcconfig`中最后会覆盖掉`Pod`的`xconfig`, 冲突仍然存在

决绝方法

- 继承 `$(inherited)`

确保最终的`xcconfig`配置`KEY`时使用`$(inherited)`继承导入的`xcconfig`配置

```Objc
OTHER_LDFLAGS = $(inherited) -framework "AFNetworking"
```

> 注意谁才是最终在`Project`-`Configurations`中的选中的`xcconfig`

## 五、优先级（由高到低）

1. 手动配置`Target Build Settings`
2. `Target`中配置的`xcconfig`文件
3. 手动配置`Project Build Settings`
4. `Project`中配置的`xcconfig`文件