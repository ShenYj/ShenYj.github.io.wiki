# ar生成.a静态库

1. 在`OCStaticLib`文件夹中准备`.o`目标文件

    ```zsh
    .
    ├── OCTest.h
    ├── OCTest.m
    └── OCTest.o
    ```

2. 将`OCTest.o`文件生成`.a`静态库

    ```zsh
    ❯ ar -rc libOCTest.a OCTest.o
    ```

    - `ar` 参数说明
        - `-r`:向`.a`中添加或替换文件(无则添加, 有则替换)
        - `-c`:不输出任何信息
        - `-t`:列出包含的目标文件

3. `.a`静态库生成

    ```zsh
    .
    ├── OCTest.h
    ├── OCTest.m
    ├── OCTest.o
    └── libOCTest.a
    ```
