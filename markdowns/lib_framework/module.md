# Module(模块)

- [简介](#简介)
- [探索](#探索)
  - [分析AFN的.modulemap文件](#分析AFN的.modulemap文件)
- [导入方式](#导入方式)
- [.private.modulemap](#.private.modulemap)

## 简介

一个 `module` 是机器代码和数据的最小单位，可以独立于其他代码单位进行连接。

> `Module` 是 `clang` 提供的一种处理头文件的解析格式

通常 `module` 是通过编译单个源文件生成的目标文件。例如，当前 `test.m`被编译成目标文件 `test.o`时，目标文件就代表了一个 `module`, 但是有一个问题， `module` 在调用的时候会产生开销，比如我们在使用一个静态库的时候。

以 `Object-C` 为例，默认情况下，在 `.m` 中会进行 `import` 头文件，也就代表着头文件要参与编译，一次次的编译注定会影响到编译的时长

> 默认 `Frameowrk` 开发不会给自动创建 `.modulemap` 文件，再试在编译后会自动生成，我可以可以在编写 `framework` 的时候就直接自己创建，并在 `build setting - Module Map File` 中配置路径

## 探索

### 目录结构

```zsh
.
├── prebuild
└── test
    ├── A.h
    ├── B.h
    ├── module.modulemap
    └── use.c
```

> `prebuild` 是一个空文件夹，存放生成物

### 代码

[获取演示文件](https://github.com/ShenYj/ShenYj.github.io/tree/master/markDownAssets/iOS/lib)

- `A.h`

    ```zsh
    /* A.h */
    #ifdef ENABLE_A
    void a() {}
    #endif
    ```

- `B.h`

  `B.h` 中导入了 `A.h`

    ```zsh
    /* B.h */
    #import "A.h"
    ```

- `Use.c`

  `Use.c` 中导入了 `B.h`  

    ```zsh
    /* use.c */
    #import "B.h"
    void use() {
    #ifdef ENABLE_A
    a();
    #endif
    }
    ```

- `module.modulemap`

    ```zsh
    /* module.modulemap */

    module A {
    header "A.h"
    }

    module B {
    header "B.h"
    export A
    }
    ```

    > 描述头文件与 `module` 之间的关系， `Module A` 代表 `A.h`  
    > 将在 `B` 中将 `A` 暴露，重新导入导出，一般使用 `export *` 通配

通过 `clang` 编译链接成 `.o`文件，同时生成 `module`

```zsh
clang -fmodules -fmodule-map-file=module.modulemap -fmodules-cache-path=../prebuilt -c use.c -o use.o
```

- `-fmodules`：允许使用module语言来表示头文件
- `-fmodule-map-file`：module map的路径。如不指明默认module.modulemap
- `-fmodules-cache-path`：编译后的module缓存路径

在 `prebuild` 中的产物

```zsh
.
├── 1B079OJNMTTUL
│   ├── A-1TFUZYW6I2HVV.pcm
│   ├── B-1TFUZYW6I2HVV.pcm
│   └── modules.idx
└── modules.timestamp
```

> `.pcm` 就是头文件预先编译后的产物  
> 通过 `Module`会先 `.h` 头文件预先编译成二进制，在系统目录下缓存  
> 在所有 `.m`中再次使用的时候，直接取二进制来用即可

### 分析AFN的.modulemap文件

- AFN

    ```zsh
    framework module AFNetworking {
    umbrella header "AFNetworking-umbrella.h"

    export *
    module * { export * }
    }
    ```

  - `framework module AFNetworking`: 声明一个 `framework module`, 名称是 `AFNetworking`
  - `umbrella header "AFNetworking-umbrella.h"`: 指定文件 `AFNetworking-umbrella.h`代表伞柄，文件中的所有头文件作为伞骨
    - `umbrella <目录>`: 伞柄, 目录下面所有的 `.h` 文件作为伞骨
    - `header`: 指定一个文件
  - `export *`: 重新导出
  - `module * { export * }`: 创建了一个子 `module` -> `Module *`，再重新导出 -> `{ export * }`
    - 如果需要显示指明子`module`名称，使用关键字 `explicit`，通配就是头文件叫啥，子模块就叫啥
      - e.g.: `explicit module XXXXXX`
    - 使用了子`module`，在配合`@import`的时候就可以通过 `module.submodule`来导入使用了

## 导入方式

- `#include`  
  传统的 `#include` 的方式： 一个头文件被多少个代码文件导入，那么就会参与多少次的编译
- `#import`  
  在 `#include` 的基础上做了重复引用处理
- `@import`  
  配合 `Module` 使用， 在引入的时候还可以显式的指定引用模块中的某个子模块， 比如 `@import UIKit.UIWindow`

> `Module` 功能默认开启，在开启 `Module` 功能后，三种写法都是可以的

## .private.modulemap

在作为 `framework` 开发时，如果存在 `Swift`和`OC`混编，`framework` 中无法使用桥接文件, 就可以利用 `Module`来实现

`framework` 中使用了 `Module`， 那么默认所有 `Module` 都是暴露的， 单纯的将头文件放在`private`中也是无效的，会导致同属一个framework target下的 Swift 文件也无法使用 OC文件，如果需要控制其模块的可见性，需要通过 `private.modulemap`

- e.g.

  ```zsh
  framework module A_Private {
      header "A.h"
      export *
  }
  ```

  - 私有`module`的命名有规定， 必须要以`_Private`结尾，并且 `P` 是大写

类似于 `.modulemap` 那样  
创建一个 `xxx.private.modulemap` 的文件，在 `build setting - Private Module Map File` 中配置路径不希望被暴露出去的 `Module`

> `.private.modulemap` 也并不是真正意义上的私有，而是在使用 `Module` 时进行区分，无法直接根据 `A.Module`访问到私有部分，但是仍然可以通过 `XXX_Private.xxx`来访问到

> 如果想要在 Swift framework中彻底对外隐藏掉 oc 文件, 还可以考虑将 oc的方法封装一层 protocol，暴露给swift使用，作为framework 对外暴露 Swift api和这一层 protocol
