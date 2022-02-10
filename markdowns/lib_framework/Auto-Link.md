# Auto-Link

## LC_LINKER_OPTION

链接器的特性 `Auto-Link`

启用这个特性后，当我们`import <模块>`，不需要我们再去往链接器去配置链接参数。

比如`import <framework>`我们在代码里使用这个是framework格式的库文件，那么在生成目标文件时，会自动在目标文件的`Mach-O`中，插入（编译阶段）一个 `load command`，格式是`LC_LINKER_OPTION`，存储这样一个链接器参数`-framework <framework>`
