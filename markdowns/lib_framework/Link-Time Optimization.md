# Link-Time Optimization

## LTO

在 `dead strip` 之后还可能存在不使用的符号，LTO在 `dead strip` 继续优化剥离此类符号

Xcode 设置路径

> ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/xcode%20LTO%20setting.png?raw=true)

- [Link-Time Optimization - LLVM](https://www.llvm.org/docs/LinkTimeOptimization.html)