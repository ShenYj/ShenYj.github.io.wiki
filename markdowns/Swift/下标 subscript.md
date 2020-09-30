# Swift 5.x 下标 `subscript`

- 类、结构体和枚举可以定义下标, 它可以作为访问集合、列表或序列成员元素的快捷方式. 你可以使用下标通过索引值来设置或检索值而不需要为设置和检索分别使用实例方法.

- 你可以为一个类型定义多个下标, 并且下标会基于传入的索引值的类型选择合适的下标重载使用. 下标没有限制单个维度, 你可以使用多个输入形参来定义下标以满足自定义类型的需求.

## 下标语法

- 下标脚本允许你通过在实例名后面的方括号内写一个或多个值对应该类的实例进行查询. 它的语法类似于实例方法和计算属性. 使用关键字`subscript`来定义下标, 并且指定一个或多个输入形式参数和返回类型, 与实例方法一样. 与实例方法不同的是, 下标可以是读写也可以是只读的.

e.g.

```bash
struct TimesTable {
    let multiplier: Int
    subscript(index: Int) -> Int {
        multiplier * index
    }
}

let threeTimesTable = TimesTable(multiplier: 3)
print("six times three is \(threeTimesTable[6])")
```

输出结果:

```bash
six times three is 18
```

## 下标参数

- 下标可以接收任意数量的输入形式参数, 并且这些输入形式参数可以是任意类型. 下标也可以返回任意类型. 下标可以使用变量形式参数和可变形式参数,  __但是不能使用输入输出形式参数或提供默认形式参数值__.

`看过上面的概念介绍对这个功能的运营场景可能还是会有疑问,  通过下面的示例, 可以充分展现出下标功能便捷强大之处:`

```bash
struct Matrix {

    let rows: Int, columns: Int
    var grid: [Double]

    init(rows: Int, columns: Int) {
        self.rows = rows
        self.columns = columns
        grid = Array(repeating: 0.0, count: rows * columns)
    }

    func indexIsValid(row: Int, column: Int) -> Bool {
        return row >= 0 && row < rows && column >= 0 && column < columns
    }

    subscript(row: Int, column: Int) -> Double {
        get {
            assert(indexIsValid(row: row, column: column), "Index out of range")
            return grid[(row * columns) + column]
        }
        set {
            assert(indexIsValid(row: row, column: column), "Index out of range")
            grid[(row * columns) + column] = newValue
        }
    }
}
```

使用:

```bash
var matrix = Matrix(rows: 2, columns: 2)
matrix[0, 1] = 1.5  // 0行1列值为 1.5
matrix[1, 0] = 3.3  // 1行0列值为 3.3
print(matrix[0, 0])
print(matrix[0, 1])
print(matrix[1, 0])
print(matrix[1, 1])

/* 全部值为

    0.0   1.5
    3.3   0.0
 
 **/
```

输出结果:

```bash
0.0
1.5
3.3
0.0
```

## 类型下标

- 实例下标, 如上文描述的那样, 你在对应类型的实例上调用下标. 同样也可以定义类型本身的下标. 这类下标叫做类型下标. 可以通过`subscript`关键字前加`static`关键字来标记类型下标. 在类里则使用`class`关键字, 这样可以允许子类重写父类的下标实现.`(类似于类方法、属性等)`

e.g.

```bash
enum Planet: Int {
    case mercury = 2, venus, earth, mars, jupiter, saturn, uranus, neptune
    static subscript(n: Int) -> Planet {
        Planet(rawValue: n)!
    }
}

let mars = Planet[5]
print(mars)
```

输出结果:

```bash
mars
```

`注: 类型下标是 Xcode 11才支持的功能, 低于此版本会报错`