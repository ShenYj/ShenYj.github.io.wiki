# objc_class

objc_class的内存分布：

- [objc_class](#objc_class)
  - [Class](#Class)
  - [cache_t](#cache_t)
  - [class_data_bits](#class_data_bits)
    - [class_rw_t](#class_rw_t)
    - [class_ro_t](#class_ro_t)

## objc_class

  ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/object_class.png?raw=true)

- `isa`：继承自objc_object的isa，占8字节
- `superclass`：objc_class类型的一个结构体指针，占8字节
- `cache`：方法缓存、获取占16字节
- `bits`：可以指向class_rw_t和class_ro_t，可以通过首地址平移32字节获取(isa + superclass + cache => 8 + 8 + 16)
- `class_rw_t`：运行时生成，包含class_ro_t。插入分类的方法、协议、属性，不能添加成员变量
- `class_rw_t -> class_ro_t`：是编译期生成的，它存储了当前类在编译期就已经确定的属性、方法以及协议，它里面是没有分类中定义的方法和协议

### Class

`Class`类型其实就是指向objc_class(objc-runtime-new.h) 结构体的指针

```c++
/// An opaque type that represents an Objective-C class.
typedef struct objc_class *Class;
```

objc_class继承自`objc_object`, 结构体里存储了父类、方法列表等信息

```object-c
struct objc_class : objc_object {
    // Class ISA;
    Class superclass;
    cache_t cache;             // formerly cache pointer and vtable
    class_data_bits_t bits;    // class_rw_t * plus custom rr/alloc flags

    class_rw_t *data() const {
        return bits.data();
    }

    考虑篇幅等原因，其他静态成员变量、方法省略...
}
```

### cache_t

cache_t的主要成员

- `_buckets`： `struct bucket_t *`类型的一个结构体指针
- `_mask`：`mask_t`类型， 在64位下为4字节
- `_flags`： `uint16_t`类型， 2字节
- `_occupied`： `uint16_t`类型， 2字节

```c++
struct cache_t {

    #if CACHE_MASK_STORAGE == CACHE_MASK_STORAGE_OUTLINED
    explicit_atomic<struct bucket_t *> _buckets;    // 8字节
    explicit_atomic<mask_t> _mask;                  // 4字节
    #elif CACHE_MASK_STORAGE == CACHE_MASK_STORAGE_HIGH_16
    explicit_atomic<uintptr_t> _maskAndBuckets;
    mask_t _mask_unused;

    explicit_atomic<uintptr_t> _maskAndBuckets;
    mask_t _mask_unused;

    #if __LP64__
    uint16_t _flags;    // 2字节
    #endif
    uint16_t _occupied; // 2字节

    考虑篇幅等原因，其他静态成员变量、方法省略...
}
```

  - explicit_atomic 定义

    ```c++
    template <typename T>
    struct explicit_atomic : public std::atomic<T> {
        explicit explicit_atomic(T initial) noexcept : std::atomic<T>(std::move(initial)) {}
        operator T() const = delete;
        
        T load(std::memory_order order) const noexcept {
            return std::atomic<T>::load(order);
        }
        void store(T desired, std::memory_order order) noexcept {
            std::atomic<T>::store(desired, order);
        }
        
        // Convert a normal pointer to an atomic pointer. This is a
        // somewhat dodgy thing to do, but if the atomic type is lock
        // free and the same size as the non-atomic type, we know the
        // representations are the same, and the compiler generates good
        // code.
        static explicit_atomic<T> *from_pointer(T *ptr) {
            static_assert(sizeof(explicit_atomic<T> *) == sizeof(T *),
                        "Size of atomic must match size of original");
            explicit_atomic<T> *atomic = (explicit_atomic<T> *)ptr;
            ASSERT(atomic->is_lock_free());
            return atomic;
        }
    };
    ```

  - mask_t 为适配32位和64位的一个类型别名， 在64位下为4字节

    ```c++
    #if __LP64__
    typedef uint32_t mask_t;  // x86_64 & arm64 asm are less efficient with 16-bits
    #else
    typedef uint16_t mask_t;
    #endif
    ```

### class_data_bits

通过`objc_class`中的定义， 相当于为`btis`提供了一个`get`方法， 其返回值类型为`class_rw_t`

```c++
class_rw_t *data() const {
    return bits.data();
}
```

`bits.data()`源码

```c++
class_rw_t* data() const {
    return (class_rw_t *)(bits & FAST_DATA_MASK);
}
```

将bits与FAST_DATA_MASK进行位运算，只取其中的3, 47位转换成class_rw_t*返回

#### class_rw_t

class_rw_t的内存结构

![class_rw_t](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/class_data_bits_t_uintptr_t.png?raw=true)

class_rw_t源码

```c++
struct class_rw_t {
    // Be warned that Symbolication knows the layout of this structure.
    uint32_t flags;
    uint16_t witness;
#if SUPPORT_INDEXED_ISA
    uint16_t index;
#endif

    explicit_atomic<uintptr_t> ro_or_rw_ext;

    Class firstSubclass;
    Class nextSiblingClass;

    const method_array_t methods() const { //方法
        auto v = get_ro_or_rwe();
        if (v.is<class_rw_ext_t *>()) {
            return v.get<class_rw_ext_t *>()->methods;
        } else {
            return method_array_t{v.get<const class_ro_t *>()->baseMethods()};
        }
    }

    const property_array_t properties() const { //属性
        auto v = get_ro_or_rwe();
        if (v.is<class_rw_ext_t *>()) {
            return v.get<class_rw_ext_t *>()->properties;
        } else {
            return property_array_t{v.get<const class_ro_t *>()->baseProperties};
        }
    }

    const protocol_array_t protocols() const { //协议
        auto v = get_ro_or_rwe();
        if (v.is<class_rw_ext_t *>()) {
            return v.get<class_rw_ext_t *>()->protocols;
        } else {
            return protocol_array_t{v.get<const class_ro_t *>()->baseProtocols};
        }
    }

    ...
}
```

从源码中，我们可以知道class_rw_t是一个结构体，存储了方法列表，属性列表，协议列表等等。

class_rw_t是在运行时生成的，它在realizeClass中生成，它包含了class_ro_t。  
它在_objc_init方法中关于dyld的回调的map_images中最终将分类的方法与协议都插入到自己的方法列表、协议列表中。  
它不包含成员变量列表，因为成员变量列表是在编译期就确定好的，它只保存在class_ro_t中。不过class_rw_t中包含了一个指向class_ro_t的指针。

#### class_ro_t

class_ro_t的内存结构

![class_ro_t](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/Extension/class_data_bits_t_class_ro_t.png?raw=true)

## 外链

- [深入理解 Objective-C：(八) explicit_atomic 汇编分析](https://www.reexpound.com/2021/05/21/深入理解-objective-c：八-explicit_atomic-汇编分析/)
