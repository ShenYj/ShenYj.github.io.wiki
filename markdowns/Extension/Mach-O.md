# Mach-O

![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/Mach-O%20file%20format%20basic%20structure.png?raw=true)

- [Mach-O简介](#Mach-O简介)
- [Load Commands](#Load-Commands)
- [可执行文件调用过程](#可执行文件调用过程)
- [扩展](扩展)

## Mach-O简介

`Mach-O`(`Mach Object`)是`macOS`、`iOS`、`iPad OS`存储程序和库的文件格式。  
对应系统通过应用二进制接口(`application binary interface`，缩写为 `ABI`)来运行该格式的文件。

`Mach-O`格式用来替代`BSD`系统的`a.out`格式。  
`Mach-O`文件格式保存了在 编译过程和链接过程中产生的机器代码和数据，从而为静态链接和动态 链接的代码提供了单一文件格式。

- `mach-o` = `header`(文件配置) + `data` 二进制代码 (bss段、data段、text段)
  - `header`: 包含三种类型。`Mach header`、`segment`、`sections`
    - `header` 内的 `section` 描述了对应的二进制信息  
    - `Mach header` 属于 `header` 的一部分，它包含了整个文件的信息和 `segment` 信息  
    - `Segments`(segment commands): 指定操作系统应该将 `Segments` 加载到内存中的什么位置，以及为该 `Segments` 分配的字节数。还指定文件中的哪些字节属于该 `Segments`，以及文件包含多少 `sections`. 始终是`4096字节`或`4 KB`的倍数，其中`4096字节`是最小大小。
    - `Section`: 所有 `Sections` 都在每个 `segment` 之后一个接一个的描述。 `Sections`里面定义其名称，在内存中的地址，大小，文件中 `section` 数据的偏移量和 `segment` 名称。
  > 段之前始终是4096字节或4 KB的倍数，其中 4096字节是最小大小  
  > 现在段是 16 KB的倍数，在macOS_x86_64上是16 KB，在 iOS 上是32KB

- [Mac OS X ABI Mach-O File Format Reference](https://web.archive.org/web/20090901205800/http://developer.apple.com/mac/library/documentation/DeveloperTools/Conceptual/MachORuntime/Reference/reference.html)
- [非官方总结](https://github.com/ShenYj/osx-abi-macho-file-format-reference/blob/master/README.md)

Mach Header 简介：

![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/Mach-O%20Header.png?raw=true)

|         |                    |                       | 
|:-------:|:------------------:|:---------------------:|
|  文件头  |    mach64 Header   |   文件类型、大小等信息    |
| 加载命令 |    Load Commands   |   指示加载器如何加载二进制文件   |
|  文本段  |    __TEXT          |   类似PE的.text段   |
|  数据段  |    __DATA          |   类似PE的.data段   |
| 动态库加载信息 |  Dynamic Loader Info  |   -        |
| 入口函数 |  Function Starts   |           -        |
|  符号表  |  Symbol Table      |           -        |
| 动态库符号表 | Dynamic Symbol Table |      -        |
| 字符串表  |   String Table    |           _        |

通过两个 `load commands`:

- `LC_SYMTAB`: 当前 `Mach-O`中的符号表信息
- `LC_DYSYMTAB`: 描述动态链接器使用其他的 `Symbol Table`信息

用来描述 `Symbol Table`的大小和位置，以及其他元数据

## Load Commands

二进制文件加载进内存要执行的一些指令。

这里的指令主要负责我们 App 对应进程的创建和基本设置（分配虚拟内存，创建主线程，处理代码签名/加密的工作），然后对动态链接库（.dylib系统库和我们自己创建的动态库）进行库加载和符号解析的工作。

## 可执行文件调用过程

1. 调用`fork`函数，创建一个`process`
2. 调用`execve`或其衍生函数，在该进程上加载，执行我们的`Mach-O`文件

    - 当我们调用时`execve`(程序加载器)，内核实际上在执行以下操作

    1. 将文件加载到内存
    2. 开始分析`Mach-O`中的`mach_header`，以确认它是有效的`Mach-O`文件

- [可执行文件调用过程](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/MachOTopics/1-Articles/executing_files.html#//apple_ref/doc/uid/TP40001829-97047-TPXREF111)

***

## 扩展

虽然`macOS`系统使用了很多UNIX上的特性，但它并没有使用ELF作为系统的可执行文件格式，而是使用自家独创的Mach-O文件格式。

苹果一路走来支持的CPU及硬件平台变化较大, 从`PowerPC平台` -> `x86` -> `ARM`、`x86-64`

为了解决软件在多个硬件平台上的兼容性问题，苹果开发了一个通用的二进制文件格式（Universal Binary）。
又称为胖二进制（Fat Binary），通用二进制文件中将多个支持不同CPU架构的二进制文件打包成一个文件，系统在加载运行该程序时，会根据通用二进制文件中提供的多个架构来与当前系统平台做匹配，运行适合当前系统的那个版本。

通用二进制的“通用”不止针对可以直接运行的可执行程序，系统中的动态库dylib、静态库.a文件以及框架等都可以是通用二进制文件，对它们也可以同样使用lipo命令来进行管理。

[符号与符号表](https://github.com/ShenYj/ShenYj.github.io/wiki/符号与符号表)
[iOS Memory Deep Dive](https://mp.weixin.qq.com/s/WQ7rrTJm-cn3Cb6e_zZ4cA)
