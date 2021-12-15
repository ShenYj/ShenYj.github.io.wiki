# isKindOfClass和isMemberOfClass

## `isKindOfClass`分为类方法和实例方法

```c++
/// 比较调用者的元类/根元类->父类->父类。。。和目标类
+ (BOOL)isKindOfClass:(Class)cls {
    for (Class tcls = self->ISA(); tcls; tcls = tcls->superclass) {
        if (tcls == cls) return YES;
    }
    return NO;
}
/// 比较调用者的类对象—>父类->父类。。。和目标类
- (BOOL)isKindOfClass:(Class)cls {
    for (Class tcls = [self class]; tcls; tcls = tcls->superclass) {
        if (tcls == cls) return YES;
    }
    return NO;
}
```

## `isMemberOfClass`同样分为类方法和实例方法

```c++
/// 比较调用者的元类和目标类
+ (BOOL)isMemberOfClass:(Class)cls {
    return self->ISA() == cls;
}
/// 比较调用者的类对象和目标类
- (BOOL)isMemberOfClass:(Class)cls {
    return [self class] == cls;
}
```

在了解两者之间区别之前， 先要了解`class`实例方法和类方法的区别

```c++
/// 类方法返回的就是在自己
+ (Class)class {
    return self;
}
/// self为对象，结果是类对象
/// 非编译器优化方法
- (Class)class {
    return object_getClass(self);
}
Class object_getClass(id obj) {
    if (obj) return obj->getIsa();
    else return Nil;
}
```

经过编译器优化后，`isKindOfClass`实际调用的是`objc_opt_isKindOfClass`函数

```c++
// Calls [obj isKindOfClass]
BOOL
objc_opt_isKindOfClass(id obj, Class otherClass)
{
#if __OBJC2__
    if (slowpath(!obj)) return NO;
    Class cls = obj->getIsa();
    if (fastpath(!cls->hasCustomCore())) {
        for (Class tcls = cls; tcls; tcls = tcls->superclass) {
            if (tcls == otherClass) return YES;
        }
        return NO;
    }
#endif
    return ((BOOL(*)(id, SEL, Class))objc_msgSend)(obj, @selector(isKindOfClass:), otherClass);
}
```

- 类方法`class`返回自己
  - 类方法`isKindOfClass`比较的是调用者的`元类\根元类 -> 父类 -> … 和目标类`
  - 类方法`isMemberOfClass`比较的是调用者的`元类\根元类和目标类`

- 实例方法`class`返回类对象
  - 实例方法`isKindOfClass`比较的是调用者的`类对象 -> 父类 -> … 和目标类`
  - 实例方法`isMemberOfClass`比较的是调用者的`类对象 和目标类`##

## 面试题

```object-c
/// (传入值)NSObject类 -> 根元类 -> NSObject类  和  NSObject类  相等  1
BOOL re1 = [(id)[NSObject class] isKindOfClass:[NSObject class]];     
/// (传入值)NSObject类 -> 根元类  和 NSObject类 不相等 0
BOOL re2 = [(id)[NSObject class] isMemberOfClass:[NSObject class]];   
/// (传入值)Son类 -> 元类 -> 根元类 ->  NSObject类  和  Son类   不相等 0
BOOL re3 = [(id)[Son class] isKindOfClass:[Son class]];    
/// (传入值)Son类 -> 元类  和  Son类   不相等 0
BOOL re4 = [(id)[Son class] isMemberOfClass:[Son class]];  

/// (传入值)NSObject对象 ->  NSObject类 和  NSObject类  相等  1
BOOL re5 = [(id)[NSObject alloc] isKindOfClass:[NSObject class]];      
/// (传入值)NSObject对象 ->  NSObject类 和  NSObject类  相等  1
BOOL re6 = [(id)[NSObject alloc] isMemberOfClass:[NSObject class]];    
/// (传入值)Son对象 ->  Son类 和 Son类  相等  1
BOOL re7 = [(id)[Son alloc] isKindOfClass:[Son class]];     
/// (传入值)Son对象 ->  Son类 和 Son类  相等  1
BOOL re8 = [(id)[Son alloc] isMemberOfClass:[Son class]];  
```