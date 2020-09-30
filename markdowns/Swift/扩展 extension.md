# 扩展 `extension`

- 扩展为现有的类、结构体、枚举类型、或协议添加了新功能. 这也包括了为无法访问权限的源代码扩展类型的能力(即所谓的逆向建模)
- 扩展和`Object-C`中的`category`类似. (与`Object-C`的分类不同的是, `Swift`的扩展没有名字).

## `extension`的能力

- 添加计算实例属性和计算类型属性
- 定义实例方法和类型方法
- 提供新初始化器
- 定义下标
- 定义和使用新内嵌类型
- 使现有的类型遵循某协议
- `扩展可以向一个类型添加新的方法, 但是不能重写已有的方法`

e.g. 添加计算属性

```bash
extension Double {
    var km: Double { return self * 1_000.0}
    var m: Double { return self }
    var cm: Double { return self / 100.0 }
    var mm: Double { return self / 1_000.0 }
}

let oneInch = 25.4.mm
print("One inch is \(oneInch) meters")
```

输出结果:

```bash
One inch is 0.0254 meters
```

e.g. 内嵌类型

```bash
extension Double {
    enum Kind {
        case negative, zero, positive
    }

    var kind: Kind {
        switch self {
        case 0:
            return .zero
        case let x where x > 0:
            return .positive
        default:
            return .negative
        }
    }
}
```
