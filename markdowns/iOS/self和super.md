# self和super

- self是类的隐藏参数，指向当前调用方法的这个类的实例
- super本质上是一个编译器标识符，和self指向的是同一个消息接受者。不同的是super调用方式的时候，会告诉编译器去调用父类的方法而不是本类的方法。

> self和super发送消息方法分别是`objc_msgSend`和`objc_msgSendSuper`

```C++
OBJC_EXPORT void
objc_msgSend(void /* id self, SEL op, ... */ )
    OBJC_AVAILABLE(10.0, 2.0, 9.0, 1.0, 2.0);
OBJC_EXPORT void
objc_msgSendSuper(void /* struct objc_super *super, SEL op, ... */ )
    OBJC_AVAILABLE(10.0, 2.0, 9.0, 1.0, 2.0);
    
/// Specifies the superclass of an instance. 
struct objc_super {
    /// Specifies an instance of a class.
    __unsafe_unretained _Nonnull id receiver;

    /// Specifies the particular superclass of the instance to message. 
#if !defined(__cplusplus)  &&  !__OBJC2__
    /* For compatibility with old objc-runtime.h header */
    __unsafe_unretained _Nonnull Class class;
#else
    __unsafe_unretained _Nonnull Class super_class;
#endif
    /* super_class is the first class to search */
};

```

self.class与super.class？

当在父类的方法列表中找到之后通过`objc_super`中的`receiver`去调用该方法的。  
`objc_super -> receiver`就是此时的`self`，因此最终都为`self.class`，获取的都为类对象因此是一样的。
