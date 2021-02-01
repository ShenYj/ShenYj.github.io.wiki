# `Code Generation Options`

1. `None[-00]` 不优化

    在这种设置下， 编译器的目标是降低编译消耗，保证调试时输出期望的结果。程序的语句之间是独立的：如果在程序的停在某一行的断点出，我们可以给任何变量赋新值抑或是将程序计数器指向方法中的任何一个语句，并且能得到一个和源码完全一致的运行结果。

2. `Fast[-01]` 大函数所需的编译时间和内存消耗都会稍微增加

    在这种设置下，编译器会尝试减小代码文件的大小，减少执行时间，但并不执行需要大量编译时间的优化。在苹果的编译器中，在优化过程中，严格别名，块重排和块间的调度都会被默认禁止掉。此优化级别提供了良好的调试体验，堆栈使用率也提高，并且代码质量优于`None[-O0]`

3. `Faster[-02]` 编译器执行所有不涉及时间空间交换的所有的支持的优化选项

    是更高的性能优化`Fast[-O1]`。  
    在这种设置下，编译器不会进行循环展开、函数内联或寄存器重命名。和`Fast[-O1]`项相比，此设置会增加编译时间，降低调试体验，并可能导致代码大小增加，但是会提高生成代码的性能。

4. `Fastest[-03]` 在开启`Fast[-O1]`项支持的所有优化项的同时，开启函数内联和寄存器重命名选项

    是更高的性能优化`Faster[-O2]`，指示编译器优化所生成代码的性能，而忽略所生成代码的大小，有可能会导致二进制文件变大。还会降低调试体验

5. `Fastest, Smallest[-Os]`在不显着增加代码大小的情况下尽量提供高性能

    这个设置开启了`Fast[-O1]`项中的所有不增加代码大小的优化选项，并会进一步的执行可以减小代码大小的优化。增加的代码大小小于`Fastest[-O3]`。与`Fast[-O1]`相比，它还会降低调试体验。

6. `Fastest, Aggressive, Optimizations[-Ofast]`与`Fastest, Smallest[-Os]`相比该级别还执行其他更激进的优化

    这个设置开启了`Fastest[-O3]`中的所有优化选项，同时也开启了可能会打破严格编译标准的积极优化，但并不会影响运行良好的代码。该级别会降低调试体验，并可能导致代码大小增加。

7. `Smallest, Aggressive Size Optimizations [-Oz]`不使用`LTO`的情况下减小代码大小

    与`-Os`相似，指示编译器仅针对代码大小进行优化，而忽略性能优化，这可能会导致代码变慢。

![Code Generation Options](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/Code%20Generation%20Options.png?raw=true)
![Code Generation Options Compare](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/Code%20Generation%20Options-compare.png?raw=true)
