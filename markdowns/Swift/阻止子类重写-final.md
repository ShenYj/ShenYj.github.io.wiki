# 阻止子类重写 `final`

- 可以通过标记为`final`来阻止一个方法、属性或者下标脚本被重写. 通过在方法、属性或者下标脚本的关键字前写`final`修饰符(比如`final var`, `final func`, `final class func`, `final subscript`)

  ![error.png](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Swit/final-errors.png?raw=true)

此时由于加上了`final`修饰, 此方法不允许子类重写
