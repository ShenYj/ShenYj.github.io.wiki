# `libtool`生成`.a`静态库

1. 在`OCStaticLib`文件夹中准备`OCTest.h`和`OCTest.m`两个简单的类文件

    ```zsh
    .
    ├── OCTest.h
    └── OCTest.m
    ```

2. 将`OCTest.m`编译成`.o`目标文件

    终端进入到同级目录, 执行`clang`命令

    ```zsh
    clang -x objective-c \
    -target x86_64-apple-macos11.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.1.sdk \
    -c OCTest.m \
    -o OCTest.o
    ```

    编译后

    ```zsh
    .
    ├── OCTest.h
    ├── OCTest.m
    └── OCTest.o
    ```

    - 参数说明:
        - `-x`: 指定语言
        - `-target`: 指定架构(指令集)
        - `-fobjc-arc`: 指定为ARC模式
        - `-isysroot`: 指定`SDK`的路径

3. 将`OCTest.o`文件生成`.a`静态库

    ```zsh
    ❯ libtool -static -o libTest.a test.o
    ```

    - `libtool` 参数说明
        - `-static`: 指定生成格式为静态库, 默认项

4. `.a`静态库生成

    ```zsh
    .
    ├── OCTest.h
    ├── OCTest.m
    ├── OCTest.o
    └── libOCTest.a
    ```
