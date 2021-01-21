# 分析`Mach-O`文件

简介: [Mach-O](https://github.com/ShenYj/ShenYj.github.io/wiki/Mach-O)

- [objdump](https://man.linuxde.net/objdump)

    `objdump`命令是用查看目标文件或者可执行的目标文件的构成的`gcc`工具

- [otool]()

    `objdump`的一个子工具

***

## 一、查询`mach-o`文件中指定的的`main`函数入口

```zsh
❯ objdump -p /Users/shenyj/Desktop/macho/MultiEnvByXCConfigWOConflict.app/MultiEnvByXCConfigWOConflict | ag 'LC_MAIN' -A 3
```

输出结果:

```zsh
       cmd LC_MAIN
   cmdsize 24
  entryoff 8384
 stacksize 0
```

使用的插件:

- [Ag](https://github.com/ggreer/the_silver_searcher)

    终端字符搜索神器，快而准，格式又美观，无敌

***

## 二、只看 `Mach header`

`objdump`既可以查看`Mach-O`文件, 也可以查看`Linux`的`ELF`文件

```zsh
objdump --macho -private-header  /Users/shenyj/Desktop/macho/MultiEnvByXCConfigWOConflict
```

输出结果:

```zsh
Mach header
    magic cputype cpusubtype  caps    filetype ncmds sizeofcmds      flags
MH_MAGIC_64  X86_64        ALL  0x00     EXECUTE    27       3160   NOUNDEFS DYLDLINK TWOLEVEL PIE
```

使用`otool -h`也是同样的效果

## 三、查看`Mach-O`文件的机器指令


```zsh
❯ objdump --macho -d /Users/shenyj/Desktop/macho/MultiEnvByXCConfigWOConflict
```

***

## 四、`otool`查看`Mach-O`文件

展示的数据比较原始

```zsh
otool -l /Users/shenyj/Desktop/macho/MultiEnvByXCConfigWOConflict
```

```zsh
(__TEXT,__text) section
-[ViewController viewDidLoad]:
100001e70:	55	pushq	%rbp
100001e71:	48 89 e5	movq	%rsp, %rbp
100001e74:	48 83 ec 20	subq	$32, %rsp
100001e78:	48 89 7d f8	movq	%rdi, -8(%rbp)
100001e7c:	48 89 75 f0	movq	%rsi, -16(%rbp)
100001e80:	48 8b 45 f8	movq	-8(%rbp), %rax
100001e84:	48 89 45 e0	movq	%rax, -32(%rbp)
100001e88:	48 8b 05 11 75 00 00	movq	29969(%rip), %rax ## Objc class ref: ViewController
100001e8f:	48 89 45 e8	movq	%rax, -24(%rbp)
100001e93:	48 8b 35 de 74 00 00	movq	29918(%rip), %rsi ## Objc selector ref: viewDidLoad
100001e9a:	48 8d 7d e0	leaq	-32(%rbp), %rdi
100001e9e:	e8 55 05 00 00	callq	0x1000023f8 ## Objc message: -[[%rdi super] viewDidLoad]
100001ea3:	48 83 c4 20	addq	$32, %rsp
100001ea7:	5d	popq	%rbp
100001ea8:	c3	retq
100001ea9:	90	nop
100001eaa:	90	nop
100001eab:	90	nop
100001eac:	90	nop
100001ead:	90	nop
100001eae:	90	nop
100001eaf:	90	nop
...
```

***
