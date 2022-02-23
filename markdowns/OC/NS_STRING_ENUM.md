# NS_STRING_ENUM

在 Xcode 8 中，苹果为 Objective-C 提供了全新的 `Macro`: `NS_STRING_ENUM` 和 `NS_EXTENSIBLE_STRING_ENUM`，让这些字串常量使用起來更像是 Swift 原生的 string enum。

`NS_STRING_ENUM` 需要搭配 `typedef` 使用。

- `OCClass.h`

    ```Object-C
    #import <Foundation/Foundation.h>

    NS_ASSUME_NONNULL_BEGIN

    typedef NSString * Week NS_STRING_ENUM;
    FOUNDATION_EXPORT Week const WeekMonday;
    FOUNDATION_EXPORT Week const WeekTuesday;
    FOUNDATION_EXPORT Week const WeekWendesday;
    FOUNDATION_EXPORT Week const WeekThursday;
    FOUNDATION_EXPORT Week const WeekFriday;
    FOUNDATION_EXPORT Week const WeekSaturday;
    FOUNDATION_EXPORT Week const WeekSunday;

    @interface OCClass : NSObject

    + (void)test_OCStringEnumFunc:(Week)week;

    @end

    NS_ASSUME_NONNULL_END
    ```

- `OCClass.m`

    ```Object-C
    #import "OCClass.h"

    NSString * const WeekMonday     = @"WeekMonday";
    NSString * const WeekTuesday    = @"WeekTuesday";
    NSString * const WeekWendesday  = @"WeekWendesday";
    NSString * const WeekThursday   = @"WeekThursday";
    NSString * const WeekFriday     = @"WeekFriday";
    NSString * const WeekSaturday   = @"WeekSaturday";
    NSString * const WeekSunday     = @"WeekSunday";

    @implementation OCClass

    + (void)test_OCStringEnumFunc:(Week)week
    {
        NSLog(@"%@", week);
    }

    @end
    ```

- 使用 

  ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/oc/NS_STRING_ENUM.png?raw=true)

> 本质上还是一个别名，如图所示，我随意传递字符串是不会有任何报错的，不过在书写时还是提高了便利性，对具有指定的原始值类型的常量进行分组定义还是很不错的
