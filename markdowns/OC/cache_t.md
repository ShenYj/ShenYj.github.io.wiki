# cache_t

![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/关于Cache_t原理分析图.jpg?raw=true)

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
