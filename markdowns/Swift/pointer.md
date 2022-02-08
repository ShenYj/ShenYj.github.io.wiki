# 指针

![](data:image/jpeg;base64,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)

- [Swift中的指针分类](#Swift中的指针分类)
  - [Swift中的指针和OC中的指针的对应关系](#Swift中的指针和OC中的指针的对应关系)
- [使用](#使用)
  - [UnsafeRawPointer](#UnsafeRawPointer)
  - [UnsafePointer](#UnsafePointer)
- [Unmanaged](#Unmanaged)

## Swift中的指针分类

Swift中的指针分为两类

- `typed pointer`指定数据类型指针 -> `UnsafePointer<T>`
- `raw pointer`未指定数据类型的指针(原生指针) -> `UnsafeRawPointer`

### Swift中的指针和OC中的指针的对应关系

| Swift                     | Object-C      | 说明
|:--------------------------|:--------------|:---------------------------|
| unsafePointer\<T>         | const T *     | 指针机所指向的内容都不可变
| unsafeMutablePointer\<T>  | T *           | 指针及其所指向的内存内容均可变
| unsafeRawPointer          | const void *  | 指针指向未知类型
| unsafeMutableRawPointer   | void *        | 指针指向未知类型  

## 使用

### UnsafeRawPointer

```swift
let p = UnsafeMutableRawPointer.allocate(byteCount: 32, alignment: 8)
for i in 0..<4 {
    p.advanced(by: i * 8).storeBytes(of: i, as: Int.self)
}
for i in 0..<4 {
    let value = p.load(fromByteOffset: i * 8, as: Int.self)
    print("index:\(i) - value:\(value)")
}
p.deallocate()
```

```swift
index:0 - value:0
index:1 - value:1
index:2 - value:2
index:3 - value:3
```

> - `advanced`代表当前 p 前进的步长，对于 `RawPointer` 来说，我们需要移动的是当前存储值得内存大小即，`MemoryLayout.stride`
> - `storeBytes`: 这里就是存储我们当前的数据，这里需要制定我们当前数据的类型
> - `load(fromBytesOffe：)` 是相对于我们当前 p 的首地址的偏移

### UnsafePointer

- 基于给定参数的指针

    ```swift
    var age = 10

    let p: UnsafePointer<Int> = withUnsafePointer(to: &age) { $0 }
    print(p.pointee)    // 10
    ```

    ```swift
    var age = 10

    let p: Int = withUnsafePointer(to: &age) { $0.pointee + 12 }
    print(p)    // 22
    ```

    ```swift
    var age = 10

    withUnsafeMutablePointer(to: &age) { $0.pointee = 20 }
    print(age)  // 20
    ```

    ```swift
    var age = 10

    let ptr = UnsafeMutablePointer<Int>.allocate(capacity: 1)
    ptr.initialize(to: age)
    ptr.deinitialize(count: 1)
    ptr.deallocate()

    print(ptr.pointee)
    ```

- 实例化一个给定类型的指针

    ```swift
    struct Person {
        var age = 10
        var height = 1.85
    }


    let p = UnsafeMutablePointer<Person>.allocate(capacity: 2)

    p.initialize(to: Person())
    p.advanced(by: 1) // 等同于 p.successor()
        .initialize(to: Person(age: 20, height: 1.75))


    print("++++++++")
    print(p[0])                     // Person(age: 10, height: 1.85)
    print(p[1])                     // Person(age: 20, height: 2.78134232336082e-309)

    print("--------")
    print(p.pointee)                // Person(age: 10, height: 1.85)
    print((p + 1).pointee)          // Person(age: 20, height: 1.75)
    print(p.successor().pointee)    // Person(age: 20, height: 1.75)

    p.deinitialize(count: 2)
    p.deallocate()
    ```

> - `withUnsafePointer`的返回值是 `unSafePointer`，意味着我们不能直接修改值, 如果我们想要直接修改当前`Pointer.pointee`的值，那么使用`withUnsafeMutablePointer`; 都是Swift提供的简写的API，这里注意当前尾随闭包的写法
>
> - 区分下 `UnsafeRawPointer`的第一段示例代码中的 `offset`，原生指针不明确类型，因此指定了每次`offset`是多少， 在这段示例中，已经明确了 `Person`这个结构体类型， 因此只需要传递当前类型指针下的`offset`即可，这一点和传统C 指针的方式一样
>

## Unmanaged

上面手动管理内存的指针使用方式比较繁琐

```swift
import Foundation

struct HeapObject {
    var kind: UnsafeRawPointer
    var strongref: UInt32
    var unwonedRef: UInt32
}

// 根据每个字段大小模拟的swift 结构
struct swift_class {
    var King: UnsafeRawPointer
    var superClass: UnsafeRawPointer
    var cachedata1: UnsafeRawPointer
    var cachedata2: UnsafeRawPointer
    var data: UnsafeRawPointer
    var flags: UInt32
    var instanceAddressOffset: UInt32
    var instanceSize: UInt32
    var instanceAlignMask: UInt16
    var reserved: UInt16
    
    var classSize: UInt32
    var classAddressOffset: UInt32
    var description: UnsafeRawPointer
}

class Person {
    var age = 10
    var height = 1.85
}

var person = Person()
// 托管指针, 帮助我们完成内存管理, 类似于OC与CF的 __bridge
let pointer = Unmanaged.passUnretained(person as AnyObject).toOpaque()
// 将内存绑定到指定的类型
let heapPointer: UnsafeMutablePointer<HeapObject> = pointer.bindMemory(to: HeapObject.self, capacity: 1)
// 绑定后就能直接访问 `HeapObject` 的成员变量了, 比如: heapPointer.pointee.kind、heapPointer.pointee.strongref
print(heapPointer.pointee)  // HeapObject(kind: 0x0000000103ecb190, strongref: 3, unwonedRef: 0)

// 将属性 kind 的内存在绑定给 swift_class 类型
let metaDataPointer = heapPointer.pointee.kind.bindMemory(to: swift_class.self, capacity: 1)

print(metaDataPointer.pointee) 
// swift_class(King: 0x00000001006e02a0, superClass: 0x00007fff86baff70, cachedata1: 0x0000600001721680, cachedata2: 0x0001802800000007, data: 0x0000600003924f02, flags: 2, instanceAddressOffset: 0, instanceSize: 32, instanceAlignMask: 7, reserved: 0, classSize: 168, classAddressOffset: 16, description: 0x00000001006e0578)

```

如果有指向已绑定到指定类型的内存的原始指针，请使用此方法  
`func assumingMemoryBound<T>(to: T.Type) -> UnsafePointer<T>`

从该指针开始的内存必须绑定到类型T。如果内存尚未绑定到T，则通过返回的指针访问内存是未定义的。要将内存绑定到T，请使用`bindMemory（to:capacity:）`而不是此方法。

```swift

var tuple = (10, 20)
withUnsafePointer(to: &tuple) { (tuplePointer: UnsafePointer<(Int, Int)>) in
    testPointer(UnsafeRawPointer(tuplePointer).assumingMemoryBound(to: Int.self))
}

func testPointer(_ p : UnsafePointer<Int>) {
    print(p.pointee)    // 10
}

```

> - `withMemoryRebound`: 临时更改内存绑定类型
> - `bindMemory(to: Capacity:)`: 更改内存绑定的累心个，如果之前没有绑定，那么就是首次绑定；如果绑定过了，会被重新绑定为该类型
> - `assumingMemoryBound`: 假定内存绑定，这里是告诉编译器（相当于忽略检查）

- [Unmanaged - NShipster](https://nshipster.cn/unmanaged/)
- [Swift中的各种指针和使用 - 逻辑iOS技术号](https://mp.weixin.qq.com/s/oTJwUXXNYgNbdvcGId6vig)