# `DarkMode`模式切换时打印`log`

模式切换时自动打印`log`

在`Xcode`菜单栏`Product->Scheme->Edit Scheme`  

选择`Run`->`Arguments`->`Arguments Passed On Launch`  

添加以下命令即可:  `-UITraitCollectionChangeLoggingEnabled YES`

![UITraitCollectionChangeLoggingEnabled](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/iOS/Common/TraitCollectionChange.png?raw=true)

打印信息:

```bash
[TraitCollectionChange] Sending -traitCollectionDidChange: to <_UINavigationBarContentView: 0x7ffca640d2f0; frame = (0 0; 414 44); layer = <CALayer: 0x600002f65980>> layout=0x7ffca640d770
► trait changes: { UserInterfaceStyle: Light → Dark }
► previous: <UITraitCollection: 0x600001424750; UserInterfaceIdiom = Phone, DisplayScale = 2, DisplayGamut = P3, HorizontalSizeClass = Compact, VerticalSizeClass = Regular, UserInterfaceStyle = Light, UserInterfaceLayoutDirection = LTR, ForceTouchCapability = Unavailable, PreferredContentSizeCategory = L, AccessibilityContrast = Normal, UserInterfaceLevel = Base>
► current: <UITraitCollection: 0x600001479860; UserInterfaceIdiom = Phone, DisplayScale = 2, DisplayGamut = P3, HorizontalSizeClass = Compact, VerticalSizeClass = Regular, UserInterfaceStyle = Dark, UserInterfaceLayoutDirection = LTR, ForceTouchCapability = Unavailable, PreferredContentSizeCategory = L, AccessibilityContrast = Normal, UserInterfaceLevel = Base>
```

[其他调试环境变量](https://github.com/ShenYj/ShenYj.github.io/wiki/xcode调试环境变量)
