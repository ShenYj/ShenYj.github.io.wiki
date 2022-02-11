# 终端命令使用Tips

随着技术栈不断的扩展，会接触越来越多的终端指令，众多中断指令有很多相似之处，同时也存在不同之处

- 学会使用帮助文档

  - `man xxx`
  - `xxx --help/xxx -h`
    > 也有特例，比如`carthage`是使用 `carthage help`

- 搜索、查看参数说明

  - 在输出帮助文档后
    - `/` + `关键字`，进行搜索
    - `n` 键进行下一个匹配
    - `shift + n`键 向上匹配
    - `q` 退出

- 阅读源码

  像`objdump`、`nm`、`clang`这些工具，都可以通过`llvm-project`源码进行阅读

## 快捷键

| 快捷键        | 描述
|:-------------|:------------
| Ctrl + k     | 删除从光标到行尾
| Ctrl + u     | 删除从光标到行首
| Ctrl + w     | 从光标向前一个单词剪切到剪贴板
| Alt + d      | 从光标向后删除一个单词
| Ctrl + d     | 删除光标下一个字母
| Ctrl + h     | 删除光标前一个字母
| Alt + t      | swap（当前单词，上一个单词）
| Ctrl + t     | swap (当前字母，上一个字母)
| Ctrl + y     | 粘贴上一次删除的文本
| Alt + c      | 大写当前字母，并移动光标到单词尾
| Alt + u      | 大写从当前光标到单词尾
| Alt + i      | 小写从当前光标到单词尾
| Ctrl + r     | 向后搜索历史命令
| Ctrl + g     | 退出搜索
| Ctrl + p     | 历史中上一个命令
| Ctrl + n     | 历史中下一个命令
| Alt + .      | 上一个命令的最后一个单词
| Ctrl + i     | 根据输入的关键字可以匹配相关的命令 （记不准命令和参数的时候很有用）
| Ctrl + k     | 清屏
| Ctrl + z     | 挂起当前命令
| Ctrl + q     | 继续输出
| Ctrl + c     | 停止当前命令
| Ctrl + a     | 移动光标到行首
| Ctrl + e     | 移动光标到行尾
| Ctrl + b     | 相当于 ←
| Ctrl + f     | 相当于 →
| !!           | 重复上一条命令，并不会执行，只是会显示出上一条命令

## grep

- 在进行关键字匹配时，可以根据需要增加`-A`、`-B`参数来提高效率

  例如 `otool -l test | grep 'ID'`这段命令

  ```zsh
  ❯ otool -l test | grep 'ID' -A 5 -B 5
  Load command 8
            cmd LC_LOAD_DYLINKER
        cmdsize 32
          name /usr/lib/dyld (offset 12)
  Load command 9
      cmd LC_UUID
  cmdsize 24
      uuid 4C4A98DB-0DC0-36CA-9946-1ED05CB4961B
  Load command 10
        cmd LC_BUILD_VERSION
    cmdsize 32

  ```

  - `-A`: 向下查找指定行数
  - `-B`: 向上查找指定行数

- 默认情况下大小写敏感，如果不希望大小写铭感，可以使用`-i`

  e.g. `otool -l test | grep 'ID' -i`
