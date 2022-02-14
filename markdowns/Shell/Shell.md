# `Shell`

- [脚本的基本元素](#脚本的基本元素)
  - [Shell脚本中的注释和风格](#Shell脚本中的注释和风格)
  - [如何执行Shell程序](#如何执行Shell程序)
  - [如何执行Shell程序](#如何执行Shell程序)
  - [Shell程序的退出状态](#Shell程序的退出状态)
- [Shell脚本的参数](#Shell脚本的参数)
- [Shell获取路径](#Shell获取路径)
  - [pwd](#pwd)
  - [dirname-basename](#dirname-basename)

## Shell 脚本的基本元素

- 指定命令解读器 如：#!/bin/bash
- 注释 ：说明某些代码的功能
- 可执行语句 ：功能语句

一个.sh脚本执行的时候会先检查用户是否拥有该程序的执行权限

- 无：”Permission denied“ 提示
- 有：创建一个新的进程并执行语句

但是，Mac OSX 也是基于Unix 的 通常会同时安装多个Shell程序（sh,bash,csh等）

而不同的Shell程序语法有一定区别，到底使用哪个来执行代码系统无法正确判断，或者会默认调用执行导致执行结果并非我们期待的结果。

所以,Shell规定 “#!” 标识后面指定解释器的绝对路径 以方便创建指定解释器进程，解释并执行当前脚本。

### Shell脚本中的注释和风格

Shell只支持单行注释 表示方法是#号

但是并不是说就只能用单行注释了 通过:« 后面写参数 ，但是要和结尾部分的参数想同 成对。

```shell
:<<xxx
echo "-----"
xxx
```

### 如何执行Shell程序

- 授权，直接执行 `chmod +x setup.sh`”` 然后 ``./setup.sh``
- 调用Shell脚本的解释器来执行 `/bin/bash setup.sh`
- 通过source命令执行 `source setup.sh`

### Shell程序的退出状态

每个命令都会返回一个退出状态码 退出状态码是一个整数，有效范围是0～255，通常情况下，成功的命令返回0，而不成功的命令返回非0值。

我们也可以根据逻辑判断 主动exit 错误码到shell

## Shell脚本的参数

变量名称  | 说明
|:------|:--------|
|   $0  |当前脚本的文件名               |
|   $n  |传递给脚本或函数的参数。n 是一个数字，表示第几个参数。例如，第一个参数是$1，第二个参数是$2|
|   $#  |传递给脚本或函数的参数个数。   |
|   $*  |传递给脚本或函数的所有参数。   |
|   $@  |传递给脚本或函数的所有参数。被双引号(" ")包含时，与 $* 稍有不同，下面将会讲到。|
|   $?  |上个命令的退出状态，或函数的返回值                                       |
|   $$  |当前Shell进程ID。对于 Shell 脚本，就是这些脚本所在的进程ID                |
|   $_  |保存之前执行的命令的最后一个参数                                         |

> e.g.

```shell
#!/usr/bin/env bash
echo "$@"
```

输出结果

```shell
Mac $ ./setup.sh a "b,c"
a b,c
```

## Shell获取路径

### pwd

`pwd` 代表的是`Print Working Directory`（打印当前目录）。如它的名字那样，`pwd`会打印出当前工作目录，或简单的来说就是当前用户所位于的目录。它会打印出以根目录 (/)为起点的完整目录名（绝对目录）。这条命令是一条shell内建命令，并且在大多数shell中都可以使用，如bash、Bourne shell，ksh、zsh等等

[菜鸟教程：全面学习 pwd 命令](https://linux.cn/article-4356-1.html)

### dirname-basename

- `dirname` 可以获取一个文件所在的路径

  > 输出已经去除了尾部的”/”字符部分的名称；如果名称中不包含”/”，则显示”.”(表示当前目录)。

  有时候，我们需要知道当前执行的输出shell脚本的所在绝对路径，可以用`dirname`实现

  ```zsh
  dirname "$PWD"
  /Users/shenyj/Documents/Code/MyProject/DashLine
  ```

- `basename`

  它与dirname相反，是取得文件名称部分

  ```zsh
  ❯ basename "$PWD"
  scripts
  ```
