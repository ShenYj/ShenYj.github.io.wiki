# Framework静态库

在`Mac OS/iOS`平台, `Framework`实际上是一种打包方式, 将库的二进制文件、头文件和有关的资源文件打包到一起, 方便管理和分发.

`Framework`和系统的`UIKit.Framework`还是有很大区别的. 系统的`Framework`不需要拷贝到目标程序中, 我们自己做出来的`Framework`哪怕是动态的, 字后也还是要拷贝到`App`中(`App`和`Extension`的`Bundle`是共享的), 因此苹果又把这种`Framework`成为`Embedded Framework`.

***

## 手动将`.a`包装成一个`Framework`静态库

### 一、准备

1. 在`OCStaticLib`文件夹下准备`libOCTest.a`静态库

    ```zsh
    .
    ├── OCTest.h
    ├── OCTest.m
    ├── OCTest.o
    └── libOCTest.a
    ```

2. 完整的文件目录结构

    ```zsh
    .
    ├── Frameworks  (用来存放一会生成的`Framework`静态库)
    ├── OCStaticLib
    │   ├── OCTest.h
    │   ├── OCTest.m
    │   ├── OCTest.o
    │   └── libOCTest.a
    └── test.m
    ```

    - 补充
        - OCStaticLib是用来准备生成`libOCTest.a`的, 示例会利用一个`.a`手动创建成`Framework`静态库
        - `test.m`用来验证`Framework`是否创建成功
        - `Frameworks`路径用来存放静态库, 在链接成直接文件时, 指定路径这一项更直观

### 二、将`.a`手动包装成`Framework`静态库

1. 新建一个文件夹, 命名为`OCTest.framework`
2. 在`OCTest.framework`中新建子文件夹`Headers`
3. 将上面的`OCTest.h`复制到`Headers`中
4. 将上面的`libOCTest.a`复制到`OCTest.framework`中

    - 目录结构

        ```zsh
        .
        ├── Headers
        │   └── OCTest.h
        └── libOCTest.a
        ```

5. 去掉`.a`后缀
6. 去掉`lib`前缀

    - 最后`OCTest.framework`目录结构

        ```zsh
        .
        ├── Headers
        │   └── OCTest.h
        └── OCTest.a
        ```

### 三、验证

1. 利用外层的`test.m`链接`Framework`静态库, 生成`.o`目标文件

    ```zsh
    clang -x objective-c \
    -target x86_64-apple-macos11.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.1.sdk \
    -I./Frameworks/OCTest.framework/Headers \
    -c test.m \
    -o test.o
    ```

2. 链接`Framework`静态库生成执行文件

    ```zsh
    clang -target x86_64-apple-macos11.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.1.sdk \
    -F./Frameworks \
    -framework OCTest \
    test.o -o test
    ```

3. `lldb`下运行可执行文件

    1. 进入`lldb`环境

        ```zsh
        lldb
        ```

    2. 包装成`target`

        ```zsh
        (lldb) file test
        Current executable set to '/Users/shenyj/Documents/CodeForTest/lib/staticFramework/test' (x86_64).
        ```

    3. 运行`target`

        ```zsh
        (lldb) r
        Process 58403 launched: '/Users/shenyj/Documents/CodeForTest/lib/staticFramework/test' (x86_64)
        2021-01-25 16:49:54.145561+0800 test[58403:1826528] __TestExample
        2021-01-25 16:49:54.145836+0800 test[58403:1826528] testApp ------
        Process 58403 exited with status = 0 (0x00000000)
        ```
