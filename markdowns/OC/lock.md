# iOS 中的锁

![.](https://m.feimiao.cn/uploads/allimg/200918/3-20091PU52A24.jpg)

- [简介](#简介)
- [锁的分类](#锁的分类)
  - [互斥锁](#互斥锁)
  - [自旋锁](#自旋锁)
  - [互斥和自旋锁的区别](#互斥和自旋锁的区别)
- [iOS 中的线程同步方案](#iOS-中的线程同步方案)
  - [OSSpinLock](#OSSpinLock)
  - [os_unfair_lock](#os_unfair_lock)
  - [pthread_mutex](#pthread_mutex)
  - [NSLock](#NSLock)
  - [NSRecursiveLock](#NSRecursiveLock)
  - [NSCondition](#NSCondition)
  - [NSConditionLock](#NSConditionLock)
  - [dispatch_queue](#dispatch_queue)
  - [dispatch_semaphore](#dispatch_semaphore)
  - [@synchronized](#@synchronized)
  - [pthread_rwlock](#pthread_rwlock)
  - [dispatch_barrier_async](#dispatch_barrier_async)
  - [atomic](#atomic)

## 简介

锁作为一种非强制的机制，被用来保证线程安全。每一个线程在访问数据或资源前，要先获取（Acquire）锁，并在访问结束之后释放（Release）锁。如果锁已经被占用，其他试图获取锁的线程会等待，知道锁重新可用

> 不应该将过多的操作代码放到锁里面，否则一个线程执行的时候另外一个线程一直在等待，将无法发挥多线程的作用，应该只将关键代码放入锁内

## 锁的分类

在 iOS 中锁的基本种类只有两种： `互斥锁` 和 `自旋锁`

其他的比如 `条件锁` 、 `递归锁` 、 `信号量` 都是上层封装和实现

### 互斥锁

互斥锁（Mutual exclusion，缩写 Mutex）防止两条线程同时对同一公共资源进行读写的机制。当获取锁操作失败时，线程会进入睡眠，等待锁释放时被唤醒。

互斥锁又分为

- `递归锁`

  可重入锁，同一个线程在锁释放前可再次获取锁，即可以递归调用
- `非递归锁`

  不可重入，必须等锁释放后才能再次获取锁

### 自旋锁

线程反复检查锁变量是否可用。由于线程在这一过程中保持执行，因此是一种 `忙等待`。一旦获取了自旋锁，线程会一直保持该锁，直至显示释放自旋锁

> 自旋锁避免了进程上下文的调度开销，因此对于线程只会阻塞很短时间的场合是有效的

### 互斥和自旋锁的区别

- `互斥锁`:  
在线程获取锁但没有获取到时，线程会进入休眠状态，等锁被释放时线程会被唤醒
- `自旋锁`:  
线程会一直处于等待状态（忙等待）不会进入休眠，因此效率高

## iOS 中的线程同步方案

![.](https://tse1-mm.cn.bing.net/th/id/R-C.71c3a3938d439e11d184b4fe258323a4?rik=PvayeHBBiGkHMw&riu=http%3a%2f%2fpic.baike.soso.com%2fp%2f20140511%2f20140511134205-1613650350.jpg&ehk=zF%2fhGpegnHpZvbzeYw5Vaj%2bTvgvQJgS1NhJ7iK5xsEE%3d&risl=&pid=ImgRaw&r=0)

- [OSSpinLock](#OSSpinLock)
- [os_unfair_lock](#os_unfair_lock)
- [pthread_mutex](#pthread_mutex)
- [NSLock](#NSLock)
- [NSRecursiveLock](#NSRecursiveLock)
- [NSCondition](#NSCondition)
- [NSConditionLock](#NSConditionLock)
- [dispatch_queue](#dispatch_queue)
- [dispatch_semaphore](#dispatch_semaphore)
- [@synchronized](#synchronized)
- [pthread_rwlock](#pthread_rwlock)
- [dispatch_barrier_async](#dispatch_barrier_async)
- [atomic](#atomic)

### OSSpinLock

`OSSpinLock` 叫做自旋锁，等待锁的线程会处于忙等（busy-wait）状态，一直占用着 CPU资源

> 使用时需要导入头文件`#import <libkern/OSAtomic.h>`

- 目前已经不再安全，可能出现优先级反转问题
  > 如果等待锁的线程优先级较高，它会一直占用着 CPU 资源，优先级低的线程就无法释放锁

  - 最早看到有关这方面描述的一篇文章： ibireme (郭曜源)的 [不再安全的 OSSpinLock](https://blog.ibireme.com/2016/01/16/spinlock_is_unsafe_in_ios/)
    > 具体来说，如果一个低优先级的线程获得锁并访问共享资源，这时一个高优先级的线程也尝试获得这个锁，它会处于 spin lock 的忙等状态从而占用大量 CPU。此时低优先级线程无法与高优先级线程争夺 CPU 时间，从而导致任务迟迟完不成、无法释放 lock。这并不只是理论上的问题，libobjc 已经遇到了很多次这个问题了，于是苹果的工程师停用了 OSSpinLock。

- api

    ```oc
    // 初始化
    OSSpinLock lock = OS_SPINLOCK_INIT;
    // 尝试加锁
    OSSpinLockTry(&lock);
    // 加锁
    OSSpinLockLock(&lock);
    // 解锁
    OSSpinLockUnlock(&lock);
    ```

### os_unfair_lock

`os_unfair_lock` 用于取代不安全的 `OSSpinLock`，从iOS10开始才支持

从底层汇编调用看，等待 `os_unfair_lock` 锁的线程会处于休眠状态 （执行汇编 `syscall` 调用到内核api，与 `pthread_mutex` 流程一致 ），并非忙等

> 需要导入头文件 `#import <os/lock.h>`

- api

    ```oc
    // 初始化
    os_unfair_lock lock = OS_UNFAIR_LOCK_INIT;
    // 尝试加锁
    os_unfair_lock_trylock(&lock);
    // 加锁
    os_unfair_lock_lock(&lock);
    // 解锁
    os_unfair_lock_unlock(&lock);
    ```

### pthread_mutex

`mutex` 叫做 `互斥锁`，等待锁的线程会处于休眠状态。其他很多锁都是基于 `pthread_mutex` 的封装

> 需要导入头文件 `#import <pthread.h>`

- api

    ```oc
    
    /** 
    * 
    * Mutex type attributes
    * #define PTHREAD_MUTEX_NORMAL        0
    * #define PTHREAD_MUTEX_ERRORCHECK    1
    * #define PTHREAD_MUTEX_RECURSIVE     2  // 递归
    * #define PTHREAD_MUTEX_DEFAULT       PTHREAD_MUTEX_NORMAL
    */
    
    // 初始化属性
    pthread_mutexattr_t attr;
    pthread_mutexattr_init(&attr);
    pthread_mutexattr_settype(&attr, PTHREAD_MUTEX_RECURSIVE);
    
    // 初始化锁
    pthread_mutex_init(mutex, &attr);

    // 初始化锁结束以后，销毁属性
    pthread_mutexattr_destroy(&attr);
    
    // 加锁
    pthread_mutex_lock(&_mutex);
    // 解锁
    pthread_mutex_unlock(&_mutex);
    
    // 销毁锁
    pthread_mutex_destroy(&_mutex);
    ```

> 可以不初始化属性，在传属性的时候直接传 `NULL`，表示使用默认属性 `PTHREAD_MUTEX_NORMAL`。`pthread_mutex_init(mutex, NULL);`

`pthread_mutex`，从设置属性枚举值得知，技能实现非递归锁，也能实现递归锁，同时还支持条件锁

- 设置条件的 api

    ```oc
    // 初始化条件
    pthread_cond_t condition
    pthread_cond_init(&_cond, NULL);

    // 等待条件
    pthread_cond_wait(&_cond, &_mutex);

    //激活一个等待该条件的线程
    pthread_cond_signal(&_cond);

    //激活所有等待该条件的线程
    pthread_cond_broadcast(&_cond);

    // 销毁条件
    pthread_cond_destroy(&_cond);
    ```

### NSLock

`NSLock` 是对 `pthread_mutex` 普通锁的封装。`pthread_mutex_init(mutex, NULL);`

`NSLock` 遵循 `NSLocking` 协议。

- `Lock` 方法是加锁
- `unlock` 是解锁
- `tryLock` 是尝试加锁，如果失败的话返回 `NO`
- `lockBeforeDate:` 是在指定 `Date` 之前尝试加锁，如果在指定时间之前都不能加锁，则返回 `NO`

```oc
@protocol NSLocking
- (void)lock;
- (void)unlock;
@end

@interface NSLock : NSObject <NSLocking> {
    @private
    void *_priv;
}

- (BOOL)tryLock;
- (BOOL)lockBeforeDate:(NSDate *)limit;

@property (nullable, copy) NSString *name

@end
```

从 `NSLock` 源码定义来看还是比较简单的，转换成 `C++` 后也只能看到一些消息发送

```C++
NSLock *lock = ((NSLock *(*)(id, SEL))(void *)objc_msgSend)((id)((NSLock *(*)(id, SEL))(void *)objc_msgSend)((id)objc_getClass("NSLock"), sel_registerName("alloc")), sel_registerName("init"));

((void (*)(id, SEL))(void *)objc_msgSend)((id)lock, sel_registerName("lock"));
((BOOL (*)(id, SEL))(void *)objc_msgSend)((id)lock, sel_registerName("tryLock"));
((void (*)(id, SEL))(void *)objc_msgSend)((id)lock, sel_registerName("unlock"));
```

翻阅了下 `GNUStep` 代码作为参考， 里面找到了一些关于 `NSLock` 的实现 （GNU 并不是苹果的，这里只是将一些苹果未开源的部分模拟实现了）

<details><summary> NSLock (GNU) </summary>

```OC
@implementation NSLock

+ (id) allocWithZone: (NSZone*)z
{
if (self == baseLockClass && YES == traceLocks)
    {
    return class_createInstance(tracedLockClass, 0);
    }
return class_createInstance(self, 0);
}

+ (void) initialize
{
static BOOL	beenHere = NO;

if (beenHere == NO)
    {
    beenHere = YES;

    /* Initialise attributes for the different types of mutex.
    * We do it once, since attributes can be shared between multiple
    * mutexes.
    * If we had a pthread_mutexattr_t instance for each mutex, we would
    * either have to store it as an ivar of our NSLock (or similar), or
    * we would potentially leak instances as we couldn't destroy them
    * when destroying the NSLock.  I don't know if any implementation
    * of pthreads actually allocates memory when you call the
    * pthread_mutexattr_init function, but they are allowed to do so
    * (and deallocate the memory in pthread_mutexattr_destroy).
    */
    pthread_mutexattr_init(&attr_normal);
    pthread_mutexattr_settype(&attr_normal, PTHREAD_MUTEX_NORMAL);
    pthread_mutexattr_init(&attr_reporting);
    pthread_mutexattr_settype(&attr_reporting, PTHREAD_MUTEX_ERRORCHECK);
    pthread_mutexattr_init(&attr_recursive);
    pthread_mutexattr_settype(&attr_recursive, PTHREAD_MUTEX_RECURSIVE);

    /* To emulate OSX behavior, we need to be able both to detect deadlocks
    * (so we can log them), and also hang the thread when one occurs.
    * the simple way to do that is to set up a locked mutex we can
    * force a deadlock on.
    */
    pthread_mutex_init(&deadlock, &attr_normal);
    pthread_mutex_lock(&deadlock);

    baseConditionClass = [NSCondition class];
    baseConditionLockClass = [NSConditionLock class];
    baseLockClass = [NSLock class];
    baseRecursiveLockClass = [NSRecursiveLock class];

    tracedConditionClass = [GSTracedCondition class];
    tracedConditionLockClass = [GSTracedConditionLock class];
    tracedLockClass = [GSTracedLock class];
    tracedRecursiveLockClass = [GSTracedRecursiveLock class];

    untracedConditionClass = [GSUntracedCondition class];
    untracedConditionLockClass = [GSUntracedConditionLock class];
    untracedLockClass = [GSUntracedLock class];
    untracedRecursiveLockClass = [GSUntracedRecursiveLock class];
    }
}

MDEALLOC
MDESCRIPTION
MFINALIZE

/* Use an error-checking lock.  This is marginally slower, but lets us throw
* exceptions when incorrect locking occurs.
*/
- (id) init
{
if (nil != (self = [super init]))
    {
    if (0 != pthread_mutex_init(&_mutex, &attr_reporting))
    {
    DESTROY(self);
    }
    }
return self;
}

MISLOCKED
MLOCK

- (BOOL) lockBeforeDate: (NSDate*)limit
{
do
    {
    int err = pthread_mutex_trylock(&_mutex);
    if (0 == err)
    {
        CHK(Hold)
    return YES;
    }
    if (EDEADLK == err)
    {
    (*_NSLock_error_handler)(self, _cmd, NO, @"deadlock");
    }
    sched_yield();
    } while ([limit timeIntervalSinceNow] > 0);
return NO;
}

MNAME
MSTACK
MTRYLOCK
MUNLOCK

@end
```

</details>

### NSRecursiveLock

`NSRecursiveLock` 是对 `pthread_mutex` 递归锁的封装，API 跟 `NSLock` 基本一致

<details><summary> NSRecursiveLock (GNU) </summary>

```oc
@implementation NSRecursiveLock

+ (id) allocWithZone: (NSZone*)z
{
  if (self == baseRecursiveLockClass && YES == traceLocks)
    {
      return class_createInstance(tracedRecursiveLockClass, 0);
    }
  return class_createInstance(self, 0);
}

+ (void) initialize
{
  [NSLock class];	// Ensure mutex attributes are set up.
}

MDEALLOC
MDESCRIPTION
MFINALIZE

- (id) init
{
  if (nil != (self = [super init]))
    {
      if (0 != pthread_mutex_init(&_mutex, &attr_recursive))
	{
	  DESTROY(self);
	}
    }
  return self;
}

MISLOCKED
MLOCK
MLOCKBEFOREDATE
MNAME
MSTACK
MTRYLOCK
MUNLOCK
@end
```

</details>

### NSCondition

`NSCondition` 是对 ``pthread_mutex`` 和 `cond` 的封装

<details><summary> NSCondition (GNU) </summary>

```oc
@implementation NSCondition

+ (id) allocWithZone: (NSZone*)z
{
  if (self == baseConditionClass && YES == traceLocks)
    {
      return class_createInstance(tracedConditionClass, 0);
    }
  return class_createInstance(self, 0);
}

+ (void) initialize
{
  [NSLock class];	// Ensure mutex attributes are set up.
}

- (void) broadcast
{
  pthread_cond_broadcast(&_condition);
}

MDEALLOC
MDESCRIPTION

- (void) finalize
{
  pthread_cond_destroy(&_condition);
  pthread_mutex_destroy(&_mutex);
}

- (id) init
{
  if (nil != (self = [super init]))
    {
      if (0 != pthread_cond_init(&_condition, NULL))
	{
	  DESTROY(self);
	}
      else if (0 != pthread_mutex_init(&_mutex, &attr_reporting))
	{
	  pthread_cond_destroy(&_condition);
	  DESTROY(self);
	}
    }
  return self;
}

MISLOCKED
MLOCK
MLOCKBEFOREDATE
MNAME

- (void) signal
{
  pthread_cond_signal(&_condition);
}

MSTACK
MTRYLOCK
MUNLOCK

- (void) wait
{
  pthread_cond_wait(&_condition, &_mutex);
}

- (BOOL) waitUntilDate: (NSDate*)limit
{
  NSTimeInterval ti = [limit timeIntervalSince1970];
  double secs, subsecs;
  struct timespec timeout;
  int retVal = 0;

  // Split the float into seconds and fractions of a second
  subsecs = modf(ti, &secs);
  timeout.tv_sec = secs;
  // Convert fractions of a second to nanoseconds
  timeout.tv_nsec = subsecs * 1e9;

  /* NB. On timeout the lock is still held even through condition is not met
   */

  retVal = pthread_cond_timedwait(&_condition, &_mutex, &timeout);
  if (retVal == 0)
    {
      return YES;
    }
  if (retVal == ETIMEDOUT)
    {
      return NO;
    }
  if (retVal == EINVAL)
    {
      NSLog(@"Invalid arguments to pthread_cond_timedwait");
    }
  return NO;
}

@end
```

</details>

### NSConditionLock

`NSConditionLock` 是对 `NSCondition` 的进一步封装，可以设置具体的条件值

- `NSConditionLock` 定义

    ```oc
    @interface NSConditionLock : NSObject <NSLocking> {
    
    - (instancetype)initWithCondition:(NSInteger)condition;

    @property (readonly) NSInteger condition;
    - (void)lockWhenCondition:(NSInteger)condition;
    - (BOOL)tryLock;
    - (BOOL)tryLockWhenCondition:(NSInteger)condition;
    - (void)unlockWithCondition:(NSInteger)condition;
    - (BOOL)lockBeforeDate:(NSDate *)limit;
    - (BOOL)lockWhenCondition:(NSInteger)condition beforeDate:(NSDate *)limit;
    @property (nullable, copy) NSString *name;
    @end
    ```

- `NSConditionLock` 提供的关键 api

  - `initWithCondition:(NSInteger)condition` 初始化 condition，并且设置状态值
  - `lockWhenCondition:(NSInteger)condition` 当状态值为 condition 的时候加锁
  - `unlockWithCondition:(NSInteger)condition` 当状态值为 condition 的时候解锁

对比简单的 `wait` 和 `signal` 方法，允许给条件设置值

<details><summary> NSConditionLock (GNU) </summary>

```oc
@implementation NSConditionLock

+ (id) allocWithZone: (NSZone*)z
{
  if (self == baseConditionLockClass && YES == traceLocks)
    {
      return class_createInstance(tracedConditionLockClass, 0);
    }
  return class_createInstance(self, 0);
}

+ (void) initialize
{
  [NSLock class];	// Ensure mutex attributes are set up.
}

- (NSInteger) condition
{
  return _condition_value;
}

- (void) dealloc
{
  [_name release];
  [_condition release];
  [super dealloc];
}

- (id) init
{
  return [self initWithCondition: 0];
}

- (id) initWithCondition: (NSInteger)value
{
  if (nil != (self = [super init]))
    {
      if (nil == (_condition = [NSCondition new]))
	{
	  DESTROY(self);
	}
      else
	{
          _condition_value = value;
          [_condition setName:
            [NSString stringWithFormat: @"condition-for-lock-%p", self]];
	}
    }
  return self;
}

- (BOOL) isLockedByCurrentThread
{
  return [_condition isLockedByCurrentThread];
}

- (void) lock
{
  [_condition lock];
}

- (BOOL) lockBeforeDate: (NSDate*)limit
{
  return [_condition lockBeforeDate: limit];
}

- (void) lockWhenCondition: (NSInteger)value
{
  [_condition lock];
  while (value != _condition_value)
    {
      [_condition wait];
    }
}

- (BOOL) lockWhenCondition: (NSInteger)condition_to_meet
                beforeDate: (NSDate*)limitDate
{
  if (NO == [_condition lockBeforeDate: limitDate])
    {
      return NO;        // Not locked
    }
  if (condition_to_meet == _condition_value)
    {
      return YES;       // Keeping the lock
    }
  while ([_condition waitUntilDate: limitDate])
    {
      if (condition_to_meet == _condition_value)
	{
	  return YES;   // Keeping the lock
	}
    }
  [_condition unlock];
  return NO;            // Not locked
}

MNAME
MSTACK

- (BOOL) tryLock
{
  return [_condition tryLock];
}

- (BOOL) tryLockWhenCondition: (NSInteger)condition_to_meet
{
  if ([_condition tryLock])
    {
      if (condition_to_meet == _condition_value)
	{
	  return YES; // KEEP THE LOCK
	}
      else
	{
	  [_condition unlock];
	}
    }
  return NO;
}

- (void) unlock
{
  [_condition unlock];
}

- (void) unlockWithCondition: (NSInteger)value
{
  _condition_value = value;
  [_condition broadcast];
  [_condition unlock];
}

@end
```

</details>

### dispatch_queue

利用 GCD 串行队列，直接可以解决访问公共资源的安全问题，因为串行本就是按顺序执行

### dispatch_semaphore

`semaphore` 叫做 `信号量`

信号量的初始值，可以用来控制线程并发访问的最大数量
> e.g. 信号量的初始值为 `1`，代表同时只允许1条线程访问资源，保证线程同步

- e.g.

    ```oc
    // 最多开启 5个 线程
    dispatch_semaphore_create(5);
    // 如果信号量的值 > 0，就让信号量的值减1，然后继续往下执行代码
    // 如果信号量的值 <= 0，就会休眠等待，直到信号量的值变成 >0，就让信号量的值 减1，然后继续往下执行代码
    dispatch_semaphore_wait(self.semaphore, DISPATCH_TIME_FOREVER);
    // 让信号量的值 +1
    dispatch_semaphore_signal(self.semaphore);
    ```

### @synchronized

`@synchronized` 也是对 `pthread_mutex` 递归锁的封装，`@synchronized(obj)` 内部会生成 `obj` 对应的递归锁，然后进行加锁、解锁操作

是一种最简单又十分安全的锁方案，但是性能比较差，所在 Xcode 中连智能提示都没有，并不推荐使用


