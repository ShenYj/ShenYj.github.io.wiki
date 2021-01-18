# 利用`Scheme`完成多环境配置

在当前`PROJECT` - `Info` - `Configurations`下, 根据默认`Debug`或`Release`复制一份配置

> ![新建Configuration](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-scheme-configurations.png?raw=true)

例如新建一份配置命名为`Beta`, 这样全局新增了一份`Beta`配置  
在编辑`Scheme`下或是`Build settings`下面都是可见的  
> ![Scheme下的build configuration](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-scheme-build-configuration.png?raw=true)
> ![Build settings](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-build-settings.png?raw=true)

为进一步利用`Scheme`和`configurations`, 通常会直接新建一个`Scheme`来绑定新增`configurations`, 使用时根据环境切换`Scheme`来编译
> 新建不同环境的`scheme`
> ![新建scheme](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-scheme-add-scheme.png?raw=true)
> 为新建的不同`scheme`选择不同的`configuration`
> ![为不同的scheme设置configuration](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-scheme-select-scheme.png?raw=true)
> 在不同环境编译前, 只需要切换`scheme`即可, 不再需要反复编辑`scheme`来切换配置
> ![切换scheme](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-shceme-build.png?raw=true)

- 利用多`Scheme`完成多环境`hosts`的配置

1. `Target` - `Build settings` - `User-Defined`下, 新增一个环境变量, 用来控制项目不同环境的域名地址
    > ![添加环境变量](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-add-user-defined.png?raw=true)

2. 为自定义环境变量设置不同的值
    > ![设置不同的值](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-User-Defined.setting.png?raw=true)

3. 环境变量项目中使用

    - 将刚刚新增的环境变量添加到`info.plist`文件中
        > ![增加环境变量到info.plist中](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/multi-env-scheme-user-defined-infoplist.png?raw=true)

    - 接下来在项目里读取`Info.plist`文件, 取出域名使用

        ```Objc
        NSString *hostURL = [[[NSBundle mainBundle] infoDictionary] objectForKey:@"HOST_URL"];
        self.describeLabel.text = hostURL;
        ```

    - 这样就通过切换`Scheme`完成了多环境的配置

> 优势
>
> 在一个`Target`下完成了多环境配置
>
> 不足之处
>
> 还是需要在`Project`、`build settings`下做配置, 比如在引入三方库, 配置`Framework Search Paths`等

***

下一篇: [利用`xcconfig`文件完成多环境配置](https://github.com/ShenYj/ShenYj.github.io/wiki/利用xcconfig文件完成多环境配置)