# Mach-O

`Mach-O`(`Mach Object`)是`macOS`、`iOS`、`iPad OS`存储程序和库的文件格式。  
对应系统通过应用二进制接口(`application binary interface`，缩写为 `ABI`)来运行该格式的文件。

`Mach-O`格式用来替代`BSD`系统的`a.out`格式。  
`Mach-O`文件格式保存了在 编译过程和链接过程中产生的机器代码和数据，从而为静态链接和动态 链接的代码提供了单一文件格式。

- `mach-o` = 文件配置(`Mach header`) + 二进制代码

## 可执行文件调用过程

1. 调用`fork`函数，创建一个`process`
2. 调用`execve`或其衍生函数，在该进程上加载，执行我们的`Mach-O`文件

    - 当我们调用时`execve`(程序加载器)，内核实际上在执行以下操作

    1. 将文件加载到内存
    2. 开始分析`Mach-O`中的`mach_header`，以确认它是有效的`Mach-O`文件
