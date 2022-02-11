# 链接framework动态库

通过 [将dylib包装成framework动态库](https://github.com/ShenYj/ShenYj.github.io/wiki/将dylib包装成framework动态库) 这篇笔记，模仿真实环境手动包装了一个 `framework` 动态库

接下来使用并验证，这样的操作是否是可行的

- [代码](#代码)
- [脚本](#脚本)
- [链接](#链接)
  - [Library not loaded分析](#Library-not-loaded分析)


## 代码

- `test.m`

    ```zsh
    #import <Foundation/Foundation.h>
    #import "TestExample.h"

    int main(){
        TestExample *te = [TestExample new];
        [te lg_test:@"gdas"];
        NSLog(@"testApp----");
        return 0;
    }
    ```

  导入并使用了这个 `framework`的方法

## 脚本

- 先将 `test.m`编译成 `.o`， 在来链接准备好的动态库

    ```zsh
    clang \
    -target x86_64-apple-macos12.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX12.1.sdk \
    -I./Frameworks/TestExample.framework/Headers \
    -c test.m -o test.o

    clang \
    -target x86_64-apple-macos12.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX12.1.sdk \
    -F./Frameworks \
    -framework TestExample \
    test.o -o test
    ```

    - `-F`: 在指定目录寻找framework (framework search path)
    - `-frame`: 指定链接的framework名称 (other link flags -framework AFNetworking)  

- 目录结构

    ```zsh
    .
    ├── Frameworks
    │   └── TextExample.framework
    │       ├── Headers
    │       │   └── TestExample.h
    │       ├── TestExample
    │       ├── TestExample.m
    │       ├── TestExample.o
    │       └── build.sh
    ├── build.sh
    └── test.m
    ```

## 链接

 脚本、 动态库已准备好，执行并生成`test` 可执行文件

### Library not loaded分析

- `lldb` 环境下运行

    ```zsh
    ❯ lldb -file test
    (lldb) target create "test"
    Current executable set to '/Users/shenyj/framework动态库/test' (x86_64).
    (lldb) r
    Process 59818 launched: '/Users/shenyj/framework动态库/test' (x86_64)
    dyld[59818]: Library not loaded: TestExample
    Referenced from: /Users/shenyj/framework动态库/test
    Reason: tried: 'TestExample' (no such file), '/usr/local/lib/TestExample' (no such file), '/usr/lib/TestExample' (no such file), '/Users/shenyj/framework动态库/TestExample' (no such file), '/usr/local/lib/TestExample' (no such file), '/usr/lib/TestExample' (no such file)
    Process 59818 stopped
    * thread #1, stop reason = signal SIGABRT
        frame #0: 0x00000001000560ce dyld`__abort_with_payload + 10
    dyld`__abort_with_payload:
    ->  0x1000560ce <+10>: jae    0x1000560d8               ; <+20>
        0x1000560d0 <+12>: movq   %rax, %rdi
        0x1000560d3 <+15>: jmp    0x100013120               ; cerror_nocancel
        0x1000560d8 <+20>: retq
    Target 0: (test) stopped.
    ```

    虽然链接成功生成了可执行文件， 但是在 `lldb` 环境下运行报错，找不到 `TestExample`这个动态库

- 原因分析

    > 在运行 `Mach-O`执行文件时  
    > 在 `LC_LOAD_DYLIB` 这个 `load command`中，记录着当前 `Mach-O`使用的动态库的路径  
    > `dyld` 在加载 `Mach-o` 可执行文件文件时, `dyld` 通过这个路径来找动态库, 找不到了就会报错  
    - 这里我反复尝试，出现的报错都是` Reason: tried: 'TestExample' (no such file)`，没能复现出`image not found`

- 借助`otool`来查看`test` 可执行文件的 `Load Command`

    `otool -l /Users/shenyj/framework动态库/test`

    ```zsh
    Load command 13
            cmd LC_LOAD_DYLIB
        cmdsize 40
            name TestExample (offset 24)
    time stamp 2 Thu Jan  1 08:00:02 1970
        current version 0.0.0
    compatibility version 0.0.0
    Load command 14
            cmd LC_LOAD_DYLIB
        cmdsize 96
            name /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation (offset 24)
    time stamp 2 Thu Jan  1 08:00:02 1970
        current version 1856.105.0
    compatibility version 300.0.0
    Load command 15
            cmd LC_LOAD_DYLIB
        cmdsize 56
            name /usr/lib/libobjc.A.dylib (offset 24)
    time stamp 2 Thu Jan  1 08:00:02 1970
        current version 228.0.0
    compatibility version 1.0.0
    Load command 16
            cmd LC_LOAD_DYLIB
        cmdsize 56
            name /usr/lib/libSystem.B.dylib (offset 24)
    time stamp 2 Thu Jan  1 08:00:02 1970
        current version 1311.0.0
    compatibility version 1.0.0
    Load command 17
            cmd LC_LOAD_DYLIB
        cmdsize 104
            name /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation (offset 24)
    time stamp 2 Thu Jan  1 08:00:02 1970
        current version 1856.105.0
    compatibility version 150.0.0
    ```

  > 通过输出看到 `5个` 动态库， `后4个`都是系统的，并且能清晰看到`name`参数对应的就是动态库的路径，指向了系统根目录  
  > 而`第1个` 正是我们自己的 `TestExample` 动态库，而 `name`路径不正确，导致出现了上面的报错
