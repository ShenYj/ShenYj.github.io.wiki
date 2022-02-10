# strip & ld

## `strip`

作用: 剥离符号表

`xcode`设置路径

`TARGETS`-`Build Settings`-`Deployment`-`Strip Style`

> ![Strip Style](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/xcode-build-setting-strip.png?raw=true)

直接修改`Strip Style`并不会生效, 在它上方由`Deployment PostProcessing`参数决定其是否生效, 默认是在打包的时候才会执行`strip`

> ![Deployment PostProcessing](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/deployment-post-processing.png?raw=true)

将`Deployment PostProcessing`设置成`YES`后生效

> ![strip](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/build-strip-order.png?raw=true)

通过`build`日志课可见, `xcode`内置的`strip`执行时机在执行脚本之后(签名之前改写`Mach-O`中的内容, 签名后文件就不可变了), 也意味着在`xcode build settings`中设置并不能完成剥离符号表的操作

***

## `ld`

需要将剥离操作提前, 在链接环节

链接器(`ld`)的作用: 把多个目标文件合并在一起, 在链接期间可以对目标文件进行操作

结合[Xcode与终端交互](https://github.com/ShenYj/ShenYj.github.io/wiki/Xcode与终端交互)中`xcode和终端实操演练`的配置, 在`xcconfig`中增加如下设置

```Objc
OTHER_LDFLAGS = -Xlinker -S
```

- 命令补充

  - `Xlinker`: 实际上执行的是`clang`的命令, 后面的参数传给`ld`  
  - `-S`: 链接时不要将`debug information`放入到输出的文件中 (效果相当于`strip`)

编译后, 查看`xcode`-`Build Settings`设置

> ![ld](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/xcode-Xlinker-S.png?raw=true)

在之前`nm`的查看符号表输出结果

> ![without-XLinker-S](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/without-XLinker-S.png?raw=true)

增加`OTHER_LDFLAGS = -Xlinker -S`后

> ![OTHER_LDFLAGS = -Xlinker -S](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/OTHER_LDFLAGS-XLinker-S.png?raw=true)

明显输出信息减少, 通过链接器控制了目标文件中的符号信息(`-S`:调试信息不放入目标文件)

## LTO

在 `dead strip` 之后还可能存在不使用的符号，LTO在 `dead strip` 继续优化剥离此类符号

Xcode 设置路径

> ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/xcode%20LTO%20setting.png?raw=true)

***

## 符号可见处理时机排序

1. `Xcode`设置中的`-O1` `-Oz`编译优化选项, 生成`.o`文件时的优化  
2. `dead code strip` 死代码剥离 链接过程中  (在dead strip 后还有 LTO)
3. `strip` 剥离符号 已经生成`Mach-O`, 再去剥离 + 签名

```zsh
strip -x：除了全局符号都可以移除 （动态库使用）
strip -S：移除调试符号（静态库使用） 
strip：除了间接符号表中使用的符号，其他符号都移除（上架App使用）
```
