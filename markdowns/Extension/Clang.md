# Clang

- [Clang简介](#Clang简介)
- [Object-C编译过程](#Object-C编译过程)
- [Clang与swiftc对比](#Clang与swiftc对比)
- [Clang常用命令](#Clang常用命令)
  - [xcrun](xcrun)
- [外链](#外链)

## Clang简介

Clang是一个C语言、C++、Objective-C语言的轻量级编译器。源代码发布于BSD协议下。 Clang将支持其普通lambda表达式、返回类型的简化处理以及更好的处理constexpr关键字。

Clang是一个由Apple主导编写，基于LLVM的C/C++/Objective-C编译器
2013年4月,Clang已经全面支持C++11标准，并开始实现C++1y特性(也就是C++14，这是 C++的下一个小更新版本)。Clang将支持其普通lambda表达式、返回类型的简化处理以及更 好的处理constexpr关键字。

Clang是一个C++编写、基于LLVM、发布于LLVM BSD许可证下的C/C++/Objective-C/ Objective-C++编译器。它与GNU C语言规范几乎完全兼容(当然，也有部分不兼容的内容， 包括编译命令选项也会有点差异)，并在此基础上增加了额外的语法特性，比如C函数重载 (通过__attribute__((overloadable))来修饰函数)，其目标(之一)就是超越GCC

![](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/Clang与LLVM关系.png?raw=true)

## Object-C编译过程

![](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/clang编译过程.png?raw=true)

1、预处理(preprocessor)

预处理会替进行头文件引入，宏替换，注释处理，条件编译(#ifdef)等操作

2、词法分析(lexical anaysis)

读入源文件的字符流，将他们组织成有意义的词素(lexeme)序列，对于每个词素，此法分析器产生词法单元（token）作为输出

3、语法分析(semantic analysis)

词法分析的Token流会被解析成一颗抽象语法树(abstract syntax tree - AST)。AST是开发者编写clang插件主要交互的数据结构，clang也提供很多API去读取AST。更多细节：Introduction to the Clang AST。

4、CodeGen

CodeGen遍历语法树，生成LLVM IR代码。LLVM IR是前端的输出，后端的输入。

5、生成汇编代码

LLVM对IR进行优化后，会针对不同架构生成不同的目标代码，最后以汇编代码的格式输出

6、汇编器生成 .o文件

汇编器以汇编代码作为输入，将汇编代码转换为机器代码，最后输出目标文件(object file)

7、连接器

把编译产生的.o文件和（dylib,a,tbd）文件，生成一个mach-o文件

## Clang与swiftc对比

![](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/oc&swift编译过程.png?raw=true)

## Clang常用命令

- 把目标文件编译成c++文件

  `clang -rewrite-objc main.m -o main.cpp`

- 指定SDK路径

  `clang -rewrite-objc -fobjc-arc -fobjc-runtime=ios-13.0.0 -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/ iPhoneSimulator.platform/Developer/SDKs/iPhoneSimulator13.0.sdk main.m`

- clang编译`.o`文件、链接等操作可以参考之前整理的[静态库](https://github.com/ShenYj/ShenYj.github.io/wiki/静态库)相关笔记

### xcrun

`xcode`安装的时候顺带安装了`xcrun`命令，`xcrun`命令在`clang`的基础上进行了一些封装，要更好用一些

- `xcrun -sdk iphonesimulator clang -arch arm64 -rewrite-objc main.m -o main-arm64.cpp` (模拟器)

- `xcrun -sdk iphoneos clang -arch arm64 -rewrite-objc main.m -o main- arm64.cpp` (手机)

## 链接

- [https://clang.llvm.org](https://clang.llvm.org)