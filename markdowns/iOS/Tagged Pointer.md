# Tagged Pointer

在 2013 年 9 月，苹果推出了 iPhone5s，正式开始切换到了64位指令集，随之为了节省内存和提高执行效率，苹果在优化上引入了 Tagged Pointer(小对象)

- 由于 NSNumber、NSDate以及部分NSString 一类的变量本身的值需要占用的内存大小常常不需要 8 个字节

- 苹果将Tagged Pointer引入，给 64 位系统带来了内存的节省和运行效率的提高。Tagged Pointer通过在其最后一个 bit 位设置一个特殊标记，用于将数据直接保存在指针本身中。因为Tagged Pointer并不是真正的对象，我们在使用时需要注意不要直接访问其 isa 变量

- 在objc底层源码中也有很多关于Tagged Pointer特殊处理的地方，比如set、get方法中会忽略对小对象的retain、release等操作，这也是为什么同样是字符串，为什么有些异步频繁操作会造成crash，而一些小对象字符串不会，就是因为异步过多release导致

## 学习资料

两篇文章内容一样，文章中详细的介绍了 Tagged Pointer的优点和注意事项

* [Tagged Pointer - 唐巧博客](https://blog.devtang.com/2014/05/30/understand-tagged-pointer/)
* [Tagged Pointer-InfoQ 唐巧](https://www.infoq.cn/article/deep-understanding-of-tagged-pointer/)
