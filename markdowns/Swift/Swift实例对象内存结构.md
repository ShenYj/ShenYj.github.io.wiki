
# Swift实例对象内存结构

- [HeapObject](#HeapObject)
- [示例](#示例)
- [对比 Object-C](对比-Object-C)

## HeapObject

Swift 对象结构本质也是一个结构体 `HeapObject`

- `HeapObject.h`源码中关于`HeapObject` 结构体的定义

    ```c++
    struct HeapObject {
    /// This is always a valid pointer to a metadata object.
    HeapMetadata const *metadata;

    SWIFT_HEAPOBJECT_NON_OBJC_MEMBERS;

    #ifndef __swift__
    HeapObject() = default;

    // Initialize a HeapObject header as appropriate for a newly-allocated object.
    constexpr HeapObject(HeapMetadata const *newMetadata) 
        : metadata(newMetadata)
        , refCounts(InlineRefCounts::Initialized)
    { }
    
    // Initialize a HeapObject header for an immortal object
    constexpr HeapObject(HeapMetadata const *newMetadata,
                        InlineRefCounts::Immortal_t immortal)
    : metadata(newMetadata)
    , refCounts(InlineRefCounts::Immortal)
    { }

    #ifndef NDEBUG
    void dump() const LLVM_ATTRIBUTE_USED;
    #endif

    #endif // __swift__
    };
    ```

  - `c/c++` 的代码最多的就是这种类型定义和别名，我是跳来跳去翻了好久

    ```c++
    #define SWIFT_HEAPOBJECT_NON_OBJC_MEMBERS InlineRefCounts refCounts
    ```

    ```c++
    template <typename RefCountBits>
    class RefCounts {
    std::atomic<RefCountBits> refCounts;
    ...
    }
    ```

包含两个成员

- `HeapMetadata const *metadata;` 8字节 (等同于OC里面的类对象)
- `SWIFT_HEAPOBJECT_NON_OBJC_MEMBERS;`  8字节 (引用计数)

两个指针类型，初始默认大小： `16`字节

## 示例

```swift
class Person {
    var age: Int = 1         // 8  字节
    var name: String = "abc" // 16 字节, Swift 中 String 也是结构体类型
}
print(MemoryLayout<Int>.size)  -> 8
print(MemoryLayout<String>.size) -> 16
```

- HeapObject (metadata 8字节 (等同于OC里面的类对象), reCount 8字节 (引用计数)) 默认16字节大小
- 加上两个属性, 占用内存大小: 8 + 8 + 8 + 16 => 40字节

## 对比 Object-C

|                   |   Swift                              |  Object-C                                |
|:------------------|:-------------------------------------|:-----------------------------------------|
|   底层             | objc_class -> objc_object            |   HeapObject                             |
|   Size大小         | metadata, refCounts  16字节           | isa，superclass，cache，bits  大于32字节   |

> 这里的大小是两根指针的占用空间， 在探究Swift的 `MetaData` 继承关系后可见 Swift的内存结构设计了很多的成员变量, 比如从`TargetClassMetadata`中继承了大部分的成员变量

[HeapObject 源码学习](https://github.com/ShenYj/ShenYj.github.io/wiki/HeapObject)
