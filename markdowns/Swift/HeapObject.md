# HeapObject

`HeapObject` 源码学习

- [HeapObject](#HeapObject定义)
  - [TargetHeapMetadata](#TargetHeapMetadata定义)
    - [InProcess](#InProcess定义)
  - [TargetMetadata](#TargetMetadata定义)
    - [Kind](#Kind)
- [TargetClassMetadata](#TargetClassMetadata)
  - [TargetAnyClassMetadata](#TargetAnyClassMetadata)
- [总结](#总结)

## HeapObject定义

```c++
struct HeapObject {
/// This is always a valid pointer to a metadata object.
HeapMetadata const *metadata;

SWIFT_HEAPOBJECT_NON_OBJC_MEMBERS;

// Initialize a HeapObject header as appropriate for a newly-allocated object.
constexpr HeapObject(HeapMetadata const *newMetadata)
: metadata(newMetadata), refCounts(InlineRefCounts::Initialized)
{ }

// Initialize a HeapObject header for an immortal object
constexpr HeapObject(HeapMetadata const *newMetadata, InlineRefCounts::Immortal_t immortal)
: metadata(newMetadata), refCounts(InlineRefCounts::Immortal)
{ }

};

...
```

最核心的成员变量 `metadata`, 实际类型为 `TargetHeapMetadata`

> 通常我们使用`typedef`来起别名，这里是`C++`的另一种别名的语法, 利用`using`
>  - `using`在`c++`中有三个作用
>    - 引入命名空间
>    - 指定别名
>    - 在子类中引用基类的成员

```c++
using HeapMetadata = TargetHeapMetadata<InProcess>;
```

### TargetHeapMetadata定义

```c++
/// The common structure of all metadata for heap-allocated types.  A
/// pointer to one of these can be retrieved by loading the 'isa'
/// field of any heap object, whether it was managed by Swift or by
/// Objective-C.  However, when loading from an Objective-C object,
/// this metadata may not have the heap-metadata header, and it may
/// not be the Swift type metadata for the object's dynamic type.
template <typename Runtime>
struct TargetHeapMetadata : TargetMetadata<Runtime> {
using HeaderType = TargetHeapMetadataHeader<Runtime>;

TargetHeapMetadata() = default;
constexpr TargetHeapMetadata(MetadataKind kind)
    : TargetMetadata<Runtime>(kind) {}
#if SWIFT_OBJC_INTEROP
constexpr TargetHeapMetadata(TargetAnyClassMetadata<Runtime> *isa)
    : TargetMetadata<Runtime>(isa) {}
#endif
};
```

`TargetHeapMetadata`是一个模板类型`TargetHeapMetadata<InProcess>`，依赖于传入的参数`InProcess`

> `constexpr`是一个`c++`关键字，有点类似于`const`但又不同，可以在编译期间告诉编译器对此处进行优化

结构体的定义中代码不多，关键点是构造函数， 可获得如下信息

- 构造函数中会传递一个参数`MetadataKind kind`，而这个参数正是模板中传入的参数`InProcess`
- 继承自 `TargetMetadata`

#### InProcess定义

- `InProcess` 同样是一个结构体类型

    <details><summary> InProcess 代码</summary>

    ```c++
    /// In-process native runtime target.
    ///
    /// For interactions in the runtime, this should be the equivalent of working
    /// with a plain old pointer type.
    struct InProcess {
    static constexpr size_t PointerSize = sizeof(uintptr_t);
    using StoredPointer = uintptr_t;
    using StoredSignedPointer = uintptr_t;
    using StoredSize = size_t;
    using StoredPointerDifference = ptrdiff_t;

    static_assert(sizeof(StoredSize) == sizeof(StoredPointerDifference),
                    "target uses differently-sized size_t and ptrdiff_t");
    
    template <typename T>
    using Pointer = T*;

    template <typename T>
    using SignedPointer = T;
    
    template <typename T, bool Nullable = false>
    using FarRelativeDirectPointer = FarRelativeDirectPointer<T, Nullable>;

    template <typename T, bool Nullable = false>
    using RelativeIndirectablePointer =
        RelativeIndirectablePointer<T, Nullable>;
    
    template <typename T, bool Nullable = true>
    using RelativeDirectPointer = RelativeDirectPointer<T, Nullable>;
    };
    ```

    </details>

### TargetMetadata定义

```c++
/// The common structure of all type metadata.
template <typename Runtime>
struct TargetMetadata {
  using StoredPointer = typename Runtime::StoredPointer;
  /// The basic header type.
  typedef TargetTypeMetadataHeader<Runtime> HeaderType;

  constexpr TargetMetadata()
    : Kind(static_cast<StoredPointer>(MetadataKind::Class)) {}
  constexpr TargetMetadata(MetadataKind Kind)
    : Kind(static_cast<StoredPointer>(Kind)) {}

  private:
  /// The kind. Only valid for non-class metadata; getKind() must be used to get
  /// the kind value.
  StoredPointer Kind;
  
  public:
  /// Get the metadata kind.
  MetadataKind getKind() const {
    return getEnumeratedMetadataKind(Kind);
  }
  
  /// Set the metadata kind.
  void setKind(MetadataKind kind) {
    Kind = static_cast<StoredPointer>(kind);
  }
  ...

  /// Get the class object for this type if it has one, or return null if the
  /// type is not a class (or not a class with a class object).
  const TargetClassMetadata<Runtime> *getClassObject() const;

  ...
```

#### Kind

成员变量 `StoredPointer Kind;`

- `StoredPointer` 的真实类型对应在`InProcess`中 `using StoredPointer = uintptr_t;`, -> `uintptr_t`类型 -> `unsigned long`类型
- `Kind`用于区分元数据的类型, 通过注释中提到的`getKind()`以及返回值类型`MetadataKind`

> 如果继承自 `NSObject`， 那么Kind 相当于 isa指针

> 在 `MetadataKind.def` 文件中， 记录了所有元数据的类型，比如class、struct、enum、tuple等等。

除了`Kind`外，`getClassObject()`方法是用来获取当前的class object的元数据

`getClassObject()` 实现(`swift/stdib/public/runtime/Private.h`)

```c++
template<> inline const ClassMetadata *
Metadata::getClassObject() const {
switch (getKind()) {
case MetadataKind::Class: {
    // Native Swift class metadata is also the class object.
    return static_cast<const ClassMetadata *>(this);
}
case MetadataKind::ObjCClassWrapper: {
    // Objective-C class objects are referenced by their Swift metadata wrapper.
    auto wrapper = static_cast<const ObjCClassWrapperMetadata *>(this);
    return wrapper->Class;
}
// Other kinds of types don't have class objects.
default:
    return nullptr;
}
```

实现中也有使用到`getKind()`

- `Class` -> Swift 对象

    ```c++
    /// A class type.
    NOMINALTYPEMETADATAKIND(Class, 0)
    ```

    - `using ClassMetadata = TargetClassMetadata<InProcess>;`
    - 将当前`TargetMetadata` 类型强转为`TargetClassMetadata`指针类型返回, 相当于 swift 中 对象的实际类型为  `TargetClassMetadata`

- `ObjCClassWrapper` -> Object-C 对象

    ```c++
    /// An ObjC class wrapper.
    METADATAKIND(ObjCClassWrapper, 5 | MetadataKindIsRuntimePrivate | MetadataKindIsNonHeap)
    ```

- `default` -> 非 Class 对象

由此得到 swift 的元数据类型 `TargetClassMetadata`

## TargetClassMetadata

<details><summary> TargetClassMetadata 代码 </summary>

```c++
/// The structure of all class metadata.  This structure is embedded
/// directly within the class's heap metadata structure and therefore
/// cannot be extended without an ABI break.
///
/// Note that the layout of this type is compatible with the layout of
/// an Objective-C class.
template <typename Runtime>
struct TargetClassMetadata : public TargetAnyClassMetadata<Runtime> {
using StoredPointer = typename Runtime::StoredPointer;
using StoredSize = typename Runtime::StoredSize;

TargetClassMetadata() = default;
constexpr TargetClassMetadata(const TargetAnyClassMetadata<Runtime> &base,
            ClassFlags flags,
            ClassIVarDestroyer *ivarDestroyer,
            StoredPointer size, StoredPointer addressPoint,
            StoredPointer alignMask,
            StoredPointer classSize, StoredPointer classAddressPoint)
    : TargetAnyClassMetadata<Runtime>(base),
    Flags(flags), InstanceAddressPoint(addressPoint),
    InstanceSize(size), InstanceAlignMask(alignMask),
    Reserved(0), ClassSize(classSize), ClassAddressPoint(classAddressPoint),
    Description(nullptr), IVarDestroyer(ivarDestroyer) {}

// The remaining fields are valid only when isTypeMetadata().
// The Objective-C runtime knows the offsets to some of these fields.
// Be careful when accessing them.

/// Swift-specific class flags.
ClassFlags Flags;

/// The address point of instances of this type.
uint32_t InstanceAddressPoint;

/// The required size of instances of this type.
/// 'InstanceAddressPoint' bytes go before the address point;
/// 'InstanceSize - InstanceAddressPoint' bytes go after it.
uint32_t InstanceSize;

/// The alignment mask of the address point of instances of this type.
uint16_t InstanceAlignMask;

/// Reserved for runtime use.
uint16_t Reserved;

/// The total size of the class object, including prefix and suffix
/// extents.
uint32_t ClassSize;

/// The offset of the address point within the class object.
uint32_t ClassAddressPoint;

// Description is by far the most likely field for a client to try
// to access directly, so we force access to go through accessors.
private:
/// An out-of-line Swift-specific description of the type, or null
/// if this is an artificial subclass.  We currently provide no
/// supported mechanism for making a non-artificial subclass
/// dynamically.
TargetSignedPointer<Runtime, const TargetClassDescriptor<Runtime> * __ptrauth_swift_type_descriptor> Description;

public:
/// A function for destroying instance variables, used to clean up after an
/// early return from a constructor. If null, no clean up will be performed
/// and all ivars must be trivial.
TargetSignedPointer<Runtime, ClassIVarDestroyer * __ptrauth_swift_heap_object_destructor> IVarDestroyer;

// After this come the class members, laid out as follows:
//   - class members for the superclass (recursively)
//   - metadata reference for the parent, if applicable
//   - generic parameters for this class
//   - class variables (if we choose to support these)
//   - "tabulated" virtual methods

using TargetAnyClassMetadata<Runtime>::isTypeMetadata;

ConstTargetMetadataPointer<Runtime, TargetClassDescriptor>
getDescription() const {
    assert(isTypeMetadata());
    return Description;
}

typename Runtime::StoredSignedPointer
getDescriptionAsSignedPointer() const {
    assert(isTypeMetadata());
    return Description;
}

void setDescription(const TargetClassDescriptor<Runtime> *description) {
    Description = description;
}

/// Is this class an artificial subclass, such as one dynamically
/// created for various dynamic purposes like KVO?
bool isArtificialSubclass() const {
    assert(isTypeMetadata());
    return Description == nullptr;
}
void setArtificialSubclass() {
    assert(isTypeMetadata());
    Description = nullptr;
}

ClassFlags getFlags() const {
    assert(isTypeMetadata());
    return Flags;
}
void setFlags(ClassFlags flags) {
    assert(isTypeMetadata());
    Flags = flags;
}

StoredSize getInstanceSize() const {
    assert(isTypeMetadata());
    return InstanceSize;
}
void setInstanceSize(StoredSize size) {
    assert(isTypeMetadata());
    InstanceSize = size;
}

StoredPointer getInstanceAddressPoint() const {
    assert(isTypeMetadata());
    return InstanceAddressPoint;
}
void setInstanceAddressPoint(StoredSize size) {
    assert(isTypeMetadata());
    InstanceAddressPoint = size;
}

StoredPointer getInstanceAlignMask() const {
    assert(isTypeMetadata());
    return InstanceAlignMask;
}
void setInstanceAlignMask(StoredSize mask) {
    assert(isTypeMetadata());
    InstanceAlignMask = mask;
}

StoredPointer getClassSize() const {
    assert(isTypeMetadata());
    return ClassSize;
}
void setClassSize(StoredSize size) {
    assert(isTypeMetadata());
    ClassSize = size;
}

StoredPointer getClassAddressPoint() const {
    assert(isTypeMetadata());
    return ClassAddressPoint;
}
void setClassAddressPoint(StoredSize offset) {
    assert(isTypeMetadata());
    ClassAddressPoint = offset;
}

uint16_t getRuntimeReservedData() const {
    assert(isTypeMetadata());
    return Reserved;
}
void setRuntimeReservedData(uint16_t data) {
    assert(isTypeMetadata());
    Reserved = data;
}

/// Get a pointer to the field offset vector, if present, or null.
const StoredPointer *getFieldOffsets() const {
    assert(isTypeMetadata());
    auto offset = getDescription()->getFieldOffsetVectorOffset();
    if (offset == 0)
    return nullptr;
    auto asWords = reinterpret_cast<const void * const*>(this);
    return reinterpret_cast<const StoredPointer *>(asWords + offset);
}

uint32_t getSizeInWords() const {
    assert(isTypeMetadata());
    uint32_t size = getClassSize() - getClassAddressPoint();
    assert(size % sizeof(StoredPointer) == 0);
    return size / sizeof(StoredPointer);
}

/// Given that this class is serving as the superclass of a Swift class,
/// return its bounds as metadata.
///
/// Note that the ImmediateMembersOffset member will not be meaningful.
TargetClassMetadataBounds<Runtime>
getClassBoundsAsSwiftSuperclass() const {
    using Bounds = TargetClassMetadataBounds<Runtime>;

    auto rootBounds = Bounds::forSwiftRootClass();

    // If the class is not type metadata, just use the root-class bounds.
    if (!isTypeMetadata())
    return rootBounds;

    // Otherwise, pull out the bounds from the metadata.
    auto bounds = Bounds::forAddressPointAndSize(getClassAddressPoint(),
                                                getClassSize());

    // Round the bounds up to the required dimensions.
    if (bounds.NegativeSizeInWords < rootBounds.NegativeSizeInWords)
    bounds.NegativeSizeInWords = rootBounds.NegativeSizeInWords;
    if (bounds.PositiveSizeInWords < rootBounds.PositiveSizeInWords)
    bounds.PositiveSizeInWords = rootBounds.PositiveSizeInWords;

    return bounds;
}

/// Given a statically-emitted metadata template, this sets the correct
/// "is Swift" bit for the current runtime. Depending on the deployment
/// target a binary was compiled for, statically emitted metadata templates
/// may have a different bit set from the one that this runtime canonically
/// considers the "is Swift" bit.
void setAsTypeMetadata() {
    // If the wrong "is Swift" bit is set, set the correct one.
    //
    // Note that the only time we should see the "new" bit set while
    // expecting the "old" one is when running a binary built for a
    // new OS on an old OS, which is not supported, however we do
    // have tests that exercise this scenario.
    auto otherSwiftBit = (3ULL - SWIFT_CLASS_IS_SWIFT_MASK);
    assert(otherSwiftBit == 1ULL || otherSwiftBit == 2ULL);

    if ((this->Data & 3) == otherSwiftBit) {
    this->Data ^= 3;
    }

    // Otherwise there should be nothing to do, since only the old "is
    // Swift" bit is used for backward-deployed runtimes.
    
    assert(isTypeMetadata());
}

bool isCanonicalStaticallySpecializedGenericMetadata() const {
    auto *description = getDescription();
    if (!description->isGeneric())
    return false;

    return this->Flags & ClassFlags::IsCanonicalStaticSpecialization;
}

static bool classof(const TargetMetadata<Runtime> *metadata) {
    return metadata->getKind() == MetadataKind::Class;
}
};
```

</details>

- 通过源码可见 `TargetClassMetadata` 继承自`TargetAnyClassMetadata`
- `TargetClassMetadata` 源码中，可以看到包含了很多类似于OC底层结构的信息
  - `ClassFlags Flags`
  - `uint32_t InstanceAddressPoint`
  - `uint32_t InstanceSize`
  - `uint16_t InstanceAlignMask`
  - `uint16_t Reserved`
  - `uint32_t ClassSize`
  - `uint32_t ClassAddressPoint`
  - `TargetSignedPointer<Runtime, const TargetClassDescriptor<Runtime> * __ptrauth_swift_type_descriptor> Description;`
  - `TargetSignedPointer<Runtime, ClassIVarDestroyer * __ptrauth_swift_heap_object_destructor> IVarDestroyer;`

### TargetAnyClassMetadata

<details><summary> TargetAnyClassMetadata 源码</summary>

```c++
/// The portion of a class metadata object that is compatible with
/// all classes, even non-Swift ones.
template <typename Runtime>
struct TargetAnyClassMetadata : public TargetHeapMetadata<Runtime> {
  using StoredPointer = typename Runtime::StoredPointer;
  using StoredSize = typename Runtime::StoredSize;

#if SWIFT_OBJC_INTEROP
  constexpr TargetAnyClassMetadata(TargetAnyClassMetadata<Runtime> *isa,
                                   TargetClassMetadata<Runtime> *superclass)
    : TargetHeapMetadata<Runtime>(isa),
      Superclass(superclass),
      CacheData{nullptr, nullptr},
      Data(SWIFT_CLASS_IS_SWIFT_MASK) {}
#endif

  constexpr TargetAnyClassMetadata(TargetClassMetadata<Runtime> *superclass)
    : TargetHeapMetadata<Runtime>(MetadataKind::Class),
      Superclass(superclass),
      CacheData{nullptr, nullptr},
      Data(SWIFT_CLASS_IS_SWIFT_MASK) {}

#if SWIFT_OBJC_INTEROP
  // Allow setting the metadata kind to a class ISA on class metadata.
  using TargetMetadata<Runtime>::getClassISA;
  using TargetMetadata<Runtime>::setClassISA;
#endif

  // Note that ObjC classes does not have a metadata header.

  /// The metadata for the superclass.  This is null for the root class.
  ConstTargetMetadataPointer<Runtime, swift::TargetClassMetadata> Superclass;

  // TODO: remove the CacheData and Data fields in non-ObjC-interop builds.

  /// The cache data is used for certain dynamic lookups; it is owned
  /// by the runtime and generally needs to interoperate with
  /// Objective-C's use.
  TargetPointer<Runtime, void> CacheData[2];

  /// The data pointer is used for out-of-line metadata and is
  /// generally opaque, except that the compiler sets the low bit in
  /// order to indicate that this is a Swift metatype and therefore
  /// that the type metadata header is present.
  StoredSize Data;
  
  static constexpr StoredPointer offsetToData() {
    return offsetof(TargetAnyClassMetadata, Data);
  }

  /// Is this object a valid swift type metadata?  That is, can it be
  /// safely downcast to ClassMetadata?
  bool isTypeMetadata() const {
    return (Data & SWIFT_CLASS_IS_SWIFT_MASK);
  }
  /// A different perspective on the same bit
  bool isPureObjC() const {
    return !isTypeMetadata();
  }
};
```

</details>

- `TargetAnyClassMetadata` 又继承自 `TargetHeapMetadata`
- 在这里定义了
  - `ConstTargetMetadataPointer<Runtime, swift::TargetClassMetadata> Superclass`
  - `TargetPointer<Runtime, void> CacheData[2]`
  - `StoredSize Data`

对比 Object-C的内存结构:

|   Swift                              |  Object-C                                |
|:-------------------------------------|:-----------------------------------------|
| Kind                                 | isa                                      |
| Superclass                           | superclass                               |
| CacheData                            | cache                                    |
| data                                 | bits                                     |

## 总结

Swift 类的内存结构:

`TargetHeapMetadata` -> TargetMetadata ≈ TargetClassMetadata -> TargetAnyClassMetadata -> `TargetHeapMetadata`

- 如果当前的对象的`metedata` `Kind`为`Class`类型，则返回的实际类型为 `TargetClassMetadata`
- 继承关系： `TargetClassMetadata` -> `TargetAnyClassMetadata` -> `TargetHeapMetadata` -> `TargetMetadata (基类)`

因此我们可以模拟出一个 Swift 的 class 内存结构至少为:

```c++
struct swift_class_t {
    void *kind;
    void *superClass;
    void *cacheData
    void *data
    uint32_t flags; //4
    uint32_t instanceAddressOffset; //4
    uint32_t instanceSize;//4
    uint16_t instanceAlignMask; //2
    uint16_t reserved; //2

    uint32_t classSize; //4
    uint32_t classAddressOffset; //4
    void *description;
    
    ...
}
```
