# Clang

- [lang简介](#lang简介)
- [Clang常用命令](#Clang常用命令)
  - [xcrun](xcrun)
- [外链](#外链)

## Clang简介

Clang是一个C语言、C++、Objective-C语言的轻量级编译器。源代码发布于BSD协议下。 Clang将支持其普通lambda表达式、返回类型的简化处理以及更好的处理constexpr关键字。

Clang是一个由Apple主导编写，基于LLVM的C/C++/Objective-C编译器
2013年4月,Clang已经全面支持C++11标准，并开始实现C++1y特性(也就是C++14，这是 C++的下一个小更新版本)。Clang将支持其普通lambda表达式、返回类型的简化处理以及更 好的处理constexpr关键字。

Clang是一个C++编写、基于LLVM、发布于LLVM BSD许可证下的C/C++/Objective-C/ Objective-C++编译器。它与GNU C语言规范几乎完全兼容(当然，也有部分不兼容的内容， 包括编译命令选项也会有点差异)，并在此基础上增加了额外的语法特性，比如C函数重载 (通过__attribute__((overloadable))来修饰函数)，其目标(之一)就是超越GCC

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