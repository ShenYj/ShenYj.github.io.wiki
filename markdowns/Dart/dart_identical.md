# identical函数

`dart: core` 库中 `identical`函数的用来检查两个引用是否指向同一个对象

```dart
var o1 = new Object();
var o2 = new Object();
identical(o1, o2); /// false
identical(o1, o1); /// true
```

```dart
var o1 = const Object();
var o2 = const Object();
identical(o1, o2); /// true
identical(o1, o1); /// true
```
