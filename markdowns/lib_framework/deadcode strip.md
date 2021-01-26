# deadcode strip

- 死代码剥离, 作用与链接静态库

作用效果及作用时机探究

***

## 一、准备

- 文件目录结构

    ```zsh
    .
    ├── OCStaticLib
    │   ├── OCTest.h
    │   ├── OCTest.m
    │   ├── OCTest.o
    │   ├── build.sh
    │   ├── libOCTest
    │   └── libOCTest.a
    ├── build.sh
    └── test.m
    ```

- `OCTest.m`

    - 作为演示的静态库, 里面只提供了一个方法

        ```Objc
        - (void)test:(_Nullable id)example {
            NSLog(@"__TestExample");
        }
        ```

- `test.m`代码

    - 导入了`OCTest.h`, 但是并没有使用其任何功能(特意注释了代码来强调)  

    ```Objc
    #import <Foundation/Foundation.h>
    #import "OCTest.h"

    int main() {
        // OCTest *test = [OCTest new];
        // [test test:nil];
        NSLog(@"testApp ------");
        return 0;
    }

    ```

- 外层的`build.sh`用来快速实现`libOCTest.a`链接, 并生成一个`test`的可执行文件

    ```zsh
    # 链接OCTest到test.m中生成.o文件
    clang -x objective-c \
    -target x86_64-apple-macos11.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.1.sdk \
    -I./OCStaticLib \
    -c test.m \
    -o test.o

    # 将.o生成执行文件
    clang -target x86_64-apple-macos11.1 \
    -fobjc-arc \
    -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX11.1.sdk \
    -L./OCStaticLib \
    -lOCTest \
    test.o -o test
    ```

## 二、执行脚本

- 默认可能没有可执行脚本的权限, 需要先为其设置权限

    ```zsh
    chmod +x ./build.sh
    ```

    然后在执行脚本即可

## 三、运行可执行文件

- 利用脚本快速生成可执行文件后, 在终端进入`lldb`环境运行可执行文件来验证是否操作成功

    ```zsh
    ❯ lldb
    (lldb) file test
    Current executable set to '/Users/shenyj/Documents/CodeForTest/lib/staticOCLib/test' (x86_64).
    (lldb) r
    Process 5606 launched: '/Users/shenyj/Documents/CodeForTest/lib/staticOCLib/test' (x86_64)
    2021-01-26 10:08:08.752770+0800 test[5606:120141] testApp ------
    Process 5606 exited with status = 0 (0x00000000)
    (lldb) q
    ```

    目前可以保证整个操作顺利进行

## 四、利用`objdump`查看可执行文件

- 执行`objdump`命令查看生成的可执行文件`test`

    ```zsh
    ❯ objdump --macho -d test
    ```

- 输出结果

    ```zsh
    test:
    (__TEXT,__text) section
    _main:
    100003f50:	55	pushq	%rbp
    100003f51:	48 89 e5	movq	%rsp, %rbp
    100003f54:	48 83 ec 10	subq	$16, %rsp
    100003f58:	48 8d 05 a9 00 00 00	leaq	169(%rip), %rax ## Objc cfstring ref: @"testApp ------"
    100003f5f:	c7 45 fc 00 00 00 00	movl	$0, -4(%rbp)
    100003f66:	48 89 c7	movq	%rax, %rdi
    100003f69:	b0 00	movb	$0, %al
    100003f6b:	e8 08 00 00 00	callq	0x100003f78 ## symbol stub for: _NSLog
    100003f70:	31 c0	xorl	%eax, %eax
    100003f72:	48 83 c4 10	addq	$16, %rsp
    100003f76:	5d	popq	%rbp
    100003f77:	c3	retq
    ```

    只看到一个`_main`函数的信息, 对这个结果先有个印象

## 五、对比验证

- 将`test.m`中注释掉的代码打开, 也就是打开`OCTest`这个类库的代码调用

- 重复 `步骤二` ~> `步骤四` 的操作

- 输出结果

    ```zsh
    test:
    (__TEXT,__text) section
    -[OCTest test:]:
    100003e80:	55	pushq	%rbp
    100003e81:	48 89 e5	movq	%rsp, %rbp
    100003e84:	48 83 ec 20	subq	$32, %rsp
    100003e88:	48 89 7d f8	movq	%rdi, -8(%rbp)
    100003e8c:	48 89 75 f0	movq	%rsi, -16(%rbp)
    100003e90:	48 c7 45 e8 00 00 00 00	movq	$0, -24(%rbp)
    100003e98:	48 8d 7d e8	leaq	-24(%rbp), %rdi
    100003e9c:	48 89 d6	movq	%rdx, %rsi
    100003e9f:	e8 a4 00 00 00	callq	0x100003f48 ## symbol stub for: _objc_storeStrong
    100003ea4:	48 8d 05 65 01 00 00	leaq	357(%rip), %rax ## Objc cfstring ref: @"__TestExample"
    100003eab:	48 89 c7	movq	%rax, %rdi
    100003eae:	b0 00	movb	$0, %al
    100003eb0:	e8 87 00 00 00	callq	0x100003f3c ## symbol stub for: _NSLog
    100003eb5:	31 c9	xorl	%ecx, %ecx
    100003eb7:	89 ce	movl	%ecx, %esi
    100003eb9:	48 8d 7d e8	leaq	-24(%rbp), %rdi
    100003ebd:	e8 86 00 00 00	callq	0x100003f48 ## symbol stub for: _objc_storeStrong
    100003ec2:	48 83 c4 20	addq	$32, %rsp
    100003ec6:	5d	popq	%rbp
    100003ec7:	c3	retq
    100003ec8:	90	nop
    100003ec9:	90	nop
    100003eca:	90	nop
    100003ecb:	90	nop
    100003ecc:	90	nop
    100003ecd:	90	nop
    100003ece:	90	nop
    100003ecf:	90	nop
    _main:
    100003ed0:	55	pushq	%rbp
    100003ed1:	48 89 e5	movq	%rsp, %rbp
    100003ed4:	48 83 ec 10	subq	$16, %rsp
    100003ed8:	c7 45 fc 00 00 00 00	movl	$0, -4(%rbp)
    100003edf:	48 8b 05 ea 41 00 00	movq	16874(%rip), %rax ## Objc class ref: OCTest
    100003ee6:	48 89 c7	movq	%rax, %rdi
    100003ee9:	e8 54 00 00 00	callq	0x100003f42 ## symbol stub for: _objc_opt_new
    100003eee:	31 c9	xorl	%ecx, %ecx
    100003ef0:	89 ca	movl	%ecx, %edx
    100003ef2:	48 89 45 f0	movq	%rax, -16(%rbp)
    100003ef6:	48 8b 45 f0	movq	-16(%rbp), %rax
    100003efa:	48 8b 35 c7 41 00 00	movq	16839(%rip), %rsi ## Objc selector ref: test:
    100003f01:	48 89 c7	movq	%rax, %rdi
    100003f04:	ff 15 f6 00 00 00	callq	*246(%rip) ## Objc message: +[OCTest test:]
    100003f0a:	48 8d 05 1f 01 00 00	leaq	287(%rip), %rax ## Objc cfstring ref: @"testApp ------"
    100003f11:	48 89 c7	movq	%rax, %rdi
    100003f14:	b0 00	movb	$0, %al
    100003f16:	e8 21 00 00 00	callq	0x100003f3c ## symbol stub for: _NSLog
    100003f1b:	31 c9	xorl	%ecx, %ecx
    100003f1d:	89 ce	movl	%ecx, %esi
    100003f1f:	c7 45 fc 00 00 00 00	movl	$0, -4(%rbp)
    100003f26:	48 8d 55 f0	leaq	-16(%rbp), %rdx
    100003f2a:	48 89 d7	movq	%rdx, %rdi
    100003f2d:	e8 16 00 00 00	callq	0x100003f48 ## symbol stub for: _objc_storeStrong
    100003f32:	8b 45 fc	movl	-4(%rbp), %eax
    100003f35:	48 83 c4 10	addq	$16, %rsp
    100003f39:	5d	popq	%rbp
    100003f3a:	c3	retq
    ```

***

通过对比发现, 在引入类库并使用其代码后, 编译链接生成的可执行文件代码变多了

链接的过程中, 会将所有的`.o`合并到一起, 说明执行`clang`在链接过程中`deadcode strip`默认就是生效的

- 查阅`ld`参数说明

    ```zsh
    -dead_strip

    Remove functions and data that are unreachable by the entry point or exported symbols.
    ```

***

### 实际开发关联

- 例如在我们使用分类的情况下, `deadcode strip`发生在链接环节, 而分类在运行时决议, 通过设置`-ObjC`就是告诉链接器不要剥离

- `ld`(链接器)提供的参数 (静态库)
    - `-all_load`: Loads all members of static archive libraries.
    - `-ObjC`: Loads all members of static archive libraries that implement an Objective-C class or category.
    - `-force_load`: path_to_archive Loads all members of the specified static archive library.  Note: `-all_load`: forces all members of all archives to be loaded.  This option allows you to target a specific archive.
    - `-noall_load`: This is the default.  This option is obsolete.

- 通过`xcconfig`来取代`build settings`设置

    ```zsh
    // 都不要剥离
    OTHER_LDFLAGS=Xlinker -all_load
    ```

    ```zsh
    // OC相关的代码不要剥离, 其他的该剥离剥离
    OTHER_LDFLAGS=Xlinker -Objc
    ```

    ```zsh
    // 指定哪些静态库不要剥离, 所以需要配置静态库路径
    OTHER_LDFLAGS=Xlinker -force_load
    LGSTATIC_FRAMEWORK_PATH=${BUILD_DIR}/${CONFIGURATION}${EFFECTIVE_PLATFORM_NAME}/xxxStaticFramework.framework/xxxFramework
    ```

    - 其中`Xlinker`的作用  
        - `OTHER_LDFLAGS`通过`clang`给`ld`传递参数  
        - 并不是给`clang`的参数, `clang`没有这些参数(`-ObjC`...), 通过`Xlinker`告诉`clang`传递给`ld`
