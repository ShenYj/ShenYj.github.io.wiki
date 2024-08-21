# 运算符

特有语法糖

- `??=` 为空时才赋值

```dart
int b = 10;
/// 如果b为空的话， 才将23 赋值给 b
b??=23;
print(b);  // 10
```

参考资料:[Operator](https://dart.dev/language/operators#operator-precedence-example)