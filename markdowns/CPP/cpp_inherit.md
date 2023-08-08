# 继承

C++ 继承语法

```c++
struct Person {};

struct Student: Person {};

struct Teacher: protected Person {};
```

> C++中没有像Java、Objective-C的基类

成员继承，对象内存分布: 父类的成员会排在前面(低地址)

![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/CPP/cpp_inherit.png?raw=true)

继承时设置访问权限：[访问权限](https://github.com/ShenYj/ShenYj.github.io/wiki/cpp_access_rights)

并且 struct 和 class 相互继承
