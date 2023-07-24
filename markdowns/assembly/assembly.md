# assembly

- [简介](#简介)
- [基础语法](#基础语法)
- [学习汇编的主要部分](#学习汇编的主要部分)
- [参考资料](#参考资料)

## 简介

iOS 汇编主要分为

- 真机(arm64) -> arm64汇编
- 模拟器(x86) -> AT&T汇编
  
都属于 GNU 汇编

这里学习的目的并非是来编写汇编代码，而是为了更好的学习底层、调试问题，读懂汇编代码

## 基础语法

- 文件后缀 `.s`结尾

- 注释

    在汇编中正常情况下以 分号(`;`) 标识注释，但是默认 Xcode下没有注释的颜色区分，`Xcode` 中也可以使用 `//` 的形式来进行注释

- 基本语法规则

  - 无参函数

    - .h

        ```assembly
        void test(void);
        ```

    - .m

        ```assembly
        .text           ; 存在于代码段
        
        // 否则默认对外不可见, 报错: Undefined symbols for architecture arm64: "_test"
        .global _test   ; 全局符号

        _test:          ; 函数名
            mov x0, #0x8
        ret             ; 函数返回
        ```

    示例中的 `#0x8` 是一个立即数，推荐以 `#` 开头并以 `十六进制` 表达
    > 通常把在 立即寻址方式 指令中给出的数称为立即数

    - 汇编中不区分大小写

  - 有参函数

    - .h

        ```assembly
        void add(int a, int b);
        ```

    - .m

        ```assembly
        .text
        .global _test, _add


        _test:
            mov x0, #0x8
        ret

        _add:
            // 将 x1 与 x0 参数相加,存放在 x0中
            add x0, x0, x1  
        ret
        ```

## 学习汇编的主要部分

- [寄存器](https://github.com/ShenYj/ShenYj.github.io/wiki/register)
  - [pc、lr](https://github.com/ShenYj/ShenYj.github.io/wiki/pc_lr)
- [处理器的寻址方式](https://github.com/ShenYj/ShenYj.github.io/wiki/处理器的寻址方式)
- 指令
  - [cpsr&指令的条件域](https://github.com/ShenYj/ShenYj.github.io/wiki/指令的条件域)
  - [ret](https://github.com/ShenYj/ShenYj.github.io/wiki/ret)
  - [b](https://github.com/ShenYj/ShenYj.github.io/wiki/b)
  - [bl](https://github.com/ShenYj/ShenYj.github.io/wiki/bl)
  - [mov](https://github.com/ShenYj/ShenYj.github.io/wiki/mov)
  - [add](https://github.com/ShenYj/ShenYj.github.io/wiki/add)
  - [sub](https://github.com/ShenYj/ShenYj.github.io/wiki/sub)
  - [cmp](https://github.com/ShenYj/ShenYj.github.io/wiki/cmp)
  - [内存操作指令](https://github.com/ShenYj/ShenYj.github.io/wiki/内存操作指令)
    - [ldr、ldur](https://github.com/ShenYj/ShenYj.github.io/wiki/ldr)
    - [ldp](https://github.com/ShenYj/ShenYj.github.io/wiki/ldp)
    - [str、stur](https://github.com/ShenYj/ShenYj.github.io/wiki/str)
    - [stp](https://github.com/ShenYj/ShenYj.github.io/wiki/stp)
    - [wzr、xar](https://github.com/ShenYj/ShenYj.github.io/wiki/wzr_xar)
- 函数分类
  - 叶子函数
    - 内部不再调用其他函数
  - 非叶子函数
    - 函数中还会调用其他函数
- 堆栈
- 中断

## 参考资料

- [ARM A64 General Instructions](https://developer.arm.com/documentation/dui0801/k/A64-General-Instructions?lang=en)
- [GNU Assembler](https://ftp.gnu.org/old-gnu/Manuals/gas-2.9.1/html_chapter/as_7.html)