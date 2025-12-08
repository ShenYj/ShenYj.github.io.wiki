# Swift类库

`Swift 5.0+`类库汇总

* 工具库

  * 基础类库
    * [R.swift](https://github.com/mac-cain13/R.swift) 资源文件管理
    * [DeviceKit](https://github.com/devicekit/DeviceKit) 获取设备信息
    * [IQKeyboardManagerSwift](https://github.com/hackiftekhar/IQKeyboardManager) 键盘处理
    * [SwifterSwift](https://github.com/SwifterSwift/SwifterSwift) extension
    * [SwiftyImage](https://github.com/devxoul/SwiftyImage) 生成UIImage的扩展, 很好用, 之前自己简单封装的扩展基本可以废弃了
    * [CryptoSwift](https://github.com/krzyzanowskim/CryptoSwift) 加密
    * [SwiftyRSA](https://github.com/TakeScoop/SwiftyRSA)
    * [Dollar](https://github.com/ankurp/Dollar) 高阶函数封装
    * [Guitar](https://github.com/artsabintsev/Guitar) 跨平台的正则校验
    * [Device](https://github.com/Ekhoo/Device) 支持 Mac
    * [SwiftyStoreKit](https://github.com/bizz84/SwiftyStoreKit) IAP
    * [BluetoothKit](https://github.com/rhummelmose/BluetoothKit) 蓝牙
    * [SwiftOCR](https://github.com/NMAC427/SwiftOCR) 图像识别
    * [SnapKit](https://github.com/SnapKit/SnapKit) 自动布局框架
    * [Cartography](https://github.com/robb/Cartography) 自动布局DSL
    * [TextAttributes](https://github.com/delba/TextAttributes) 封装NSAttributedString的框架，让attributed strings处理更加简单，而且是链式结构，看起来更加直观
    * [BonMot](https://github.com/Rightpoint/BonMot)
    * [SwiftTheme](https://github.com/wxxsw/SwiftTheme) 换肤
    * [MonkeyKing](https://github.com/nixzhu/MonkeyKing) 社会化分享框架，支持分享text、url、image、audio、file到WeChat、QQ、Alipay、Weibo
    * [Nuke](https://github.com/kean/Nuke) 图片加载类库
    * [Kingfisher](https://github.com/onevcat/Kingfisher) 图片加载类库
    * [Schedule](https://github.com/luoxiu/Schedule) 定时器
    * [SwiftTimer](https://github.com/100mango/SwiftTimer)
    * [Async](https://github.com/duemunk/Async) Syntactic sugar in Swift for asynchronous dispatches in Grand Central Dispatch
    * [AwaitKit](https://github.com/yannickl/AwaitKit) The ES8 Async/Await control flow for Swift
    * [PromiseKit](https://github.com/mxcl/PromiseKit)
    * [SheetyColors](https://github.com/chrs1885/SheetyColors) An action sheet styled color picker for iOS
    * [CameraManager](https://github.com/imaginary-cloud/CameraManager) 摄像头, 拍照
    * [Localize-Swift](https://github.com/marmelroy/Localize-Swift) 本地化
    * [SwiftyGif](https://github.com/kirualex/SwiftyGif) High performance & easy to use Gif engine
    * [AEXML](https://github.com/tadija/AEXML) Swift minion for simple and lightweight XML parsing
    * [swift-toolkit](https://github.com/readium/swift-toolkit) A toolkit for ebooks, audiobooks and comics written in Swift
    * [Swifty](https://github.com/RyukieSama/Swifty) Make swift code swifty，支持防截屏功能

  * 持久化/缓存
    * [SQLite.swift](https://github.com/stephencelis/SQLite.swift) SQLite封装库
    * [SugarRecord](https://github.com/modo-studio/SugarRecord) 基于CoreData与REALM的好用封装
    * [KeychainSwift](https://github.com/evgenyneu/keychain-swift) Keychain
    * [KeychainAccess](https://github.com/kishikawakatsumi/KeychainAccess) Keychain
    * [swift-security](https://github.com/dm-zharov/swift-security) Modern Swift framework for Keychain API. Supports iOS, macOS, watchOS, tvOS and visionOS (iOS 14.0 +), 目前只提供SPM支持
    * [Valet](https://github.com/square/Valet) Keychain
    * [SwiftyUserDefaults](https://github.com/sunshinejr/SwiftyUserDefaults) 对NSUserDefaults的封装
    * [Zephyr](https://github.com/ArtSabintsev/Zephyr) Effortlessly synchronize UserDefaults over iCloud.
    * [Track](https://github.com/maquannene/Track)
    * [AwesomeCache](https://github.com/aschuch/AwesomeCache) Delightful on-disk cache (written in Swift)
    * [Cache](https://github.com/hyperoslo/Cache)
    * [TinyStorage](https://github.com/christianselig/TinyStorage)  lightweight replacement for UserDefaults that makes access a little more straightforward (plus some niceties!)

  * 网络
    * [Alamofire](https://github.com/Alamofire/Alamofire)
    * [AlamofireNetworkActivityIndicator](https://github.com/Alamofire/AlamofireNetworkActivityIndicator) 网络指示器
    * [ReachabilitySwift](https://github.com/ashleymills/Reachability.swift) 用来检查应用当前的网络连接状况
    * [Moya](https://github.com/Moya/Moya) 网络抽象层
    * [KafkaRefresh](https://github.com/OpenFeyn/KafkaRefresh)
    * [ESPullToRefresh](https://github.com/eggswift/pull-to-refresh) 下拉刷新, 有些瑕疵 MJ依旧很香
    * [SwiftyJSON](https://github.com/SwiftyJSON/SwiftyJSON) JSON解析
    * [MoyaMapper](https://github.com/MoyaMapper/MoyaMapper) 基于Moya和SwiftJSON, 通过插件的方式进行解析
    * [Argo](https://github.com/thoughtbot/Argo) 函数式json解析转换库
    * [HandyJSON](https://github.com/alibaba/HandyJSON) 阿里提供的JSON模型解析库
    * [ObjectMapper](https://github.com/tristanhimmelman/ObjectMapper) 这是我 Swift 下首选的模型解析库了， HandyJSON 在实现原理上的确牛逼，但是稳定性上堪忧， 加上有点KPI产物，不太敢用
    * [SmartCodable](https://github.com/intsig171/SmartCodable) SwiftCodable 是一个简单易用的数据解析库，基于 Swift 的 Codable 协议实现。它提供了强大的数据解析功能，并在解析失败时提供了良好的兼容性支持，并拥有优良的解析性能。参考了HandyJSON的对外API的实现，可以快速的替换HandyJSON。

  * 颜色设置
    * [Hue](https://github.com/zenangst/Hue)
    * [DynamicColor](https://github.com/yannickl/DynamicColor)
    * [FluentDarkModeKit](https://github.com/microsoft/FluentDarkModeKit) 微软的暗黑模式适配库

  * 日期格式化
    * [DateToolsSwift](https://github.com/MatthewYork/DateTools) 日期格式化处理
    * [Timepiece](https://github.com/naoty/Timepiece) 日期格式化处理

  * 多媒体
    * 音频
      * [StreamingKit](https://github.com/tumtumtum/StreamingKit) 适用于 OSX 和 iOS（iPhone、iPad）的快速且可扩展的无间隙 AudioPlayer/AudioStreamer， 3年没更新了 (OC库)
      * [HaishinKit](https://github.com/shogo4405/HaishinKit.swift) 通过 RTMP、HLS for iOS、macOS、tvOS 的相机和麦克风流媒体库。
      * [Accelerator Core iOS](https://github.com/opentok/accelerator-core-ios) OpenTok iOS SDK 的语法糖与音频/视频通信，包括屏幕共享
      * [Airstream](https://github.com/qasim/Airstream) 使用 AirPlay 在 Apple 设备之间流式传输音频的框架。 6年没更新了， 来学习还是不错的
      * [Jukebox](https://github.com/teodorpatras/Jukebox) 一个支持本地和远程音频文件的播放器， 6年没更新了
      * [DeckTransition](https://github.com/HarshilShah/DeckTransition) A library to recreate the iOS 10 Apple Music now playing transition
      * [AudioKit](https://github.com/audiokit/AudioKit) 适用于 iOS、macOS 和 tvOS 的 Swift 音频合成、处理和分析平台
      * [AudioPlayer](https://github.com/tbaranes/AudioPlayerSwift) 一个用于在 iOS、macOS 和 tvOS 应用程序中播放音频的简单类 还在维护中，目前star较少， 提供的功能也很少
      * [AudioStreaming](https://github.com/dimitris-c/AudioStreaming) 一个用于iOS的Swift编写的AudioPlayer/流媒体库，使用AVAudioEngine。
      * [FFmpeg-iOS](https://github.com/kewlbear/FFmpeg-iOS) Swift package of FFmpeg libraries for iOS
    * 视频类
      * [BMPlayer](https://github.com/BrikerMan/BMPlayer) 一款基于AVPlayer的iOS视频播放器，支持横竖屏。支持调整音量、亮度和滑动搜索，支持字幕。
      * [MobilePlayer](https://github.com/sahin/mobileplayer-ios)

* UI类库

  * [RAMAnimatedTabBarController](https://github.com/Ramotion/animated-tab-bar) 支持动画的TabBarController
  * [ESTabBarController-swift](https://github.com/eggswift/ESTabBarController) 支持动画的TabBarController
  * [SwipeCellKit](https://github.com/SwipeCellKit/SwipeCellKit) UITableViewCell 滑动菜单
  * [Instructions](https://github.com/ephread/Instructions) 新手引导
  * [Onboard](https://github.com/mamaral/Onboard) 导航页
  * [SkeletonView](https://github.com/Juanpe/SkeletonView) 请求中的占位图控件
  * [swiftScan](https://github.com/MxABC/swiftScan) 扫码
  * [Gifu](https://github.com/kaishin/Gifu) 加载gif的框架，表现良好
  * [JXMarqueeView](https://github.com/pujiaxin33/JXMarqueeView) 跑马灯
  * [WhatsNewKit](https://github.com/SvenTiigi/WhatsNewKit) 新特性页面
  * [FaceAware](https://github.com/BeauNouvelle/FaceAware) 让UIImageView展示出更好的对焦效果
  * [SwiftyFORM](https://github.com/neoneye/SwiftyFORM) 写表单页面, 需要`iOS 12+`
  * [MessageKit](https://github.com/MessageKit/MessageKit) A community-driven replacement for JSQMessagesViewController
  * [Charts](https://github.com/danielgindi/Charts)
  * [CollectionViewPagingLayout](https://github.com/amirdew/CollectionViewPagingLayout) 一个相当优秀的CollectionView layout库，23年6月份被归档
  * [HorizonCalendar](https://github.com/airbnb/HorizonCalendar) 高性能的 iOS 日历 UI 组件
  * [ImageViewer](https://github.com/michaelhenry/ImageViewer.swift) An easy to use Image Viewer that is inspired by Facebook

  * 分页视图
    * [JXSegmentedView](https://github.com/pujiaxin33/JXSegmentedView) 分段菜单, 样式丰富, 实现简单
    * [Tabman](https://github.com/uias/Tabman) A powerful paging view controller with interactive indicator bars
    * [Parchment](https://github.com/rechsteiner/Parchment) 菜单
    * [FSPagerView](https://github.com/WenchaoD/FSPagerView) 分页、轮播、引导页等
    * [DNSPageView](https://github.com/Danie1s/DNSPageView) 轻量级的分页
    * [LTScrollView](https://github.com/gltwy/LTScrollView) ScrollView嵌套ScrolloView（UITableView 、UICollectionView）解决方案
    * [Pageboy](https://github.com/uias/Pageboy)  A simple, highly informative page view controller
    * [SwipeMenuViewController](https://github.com/yysskk/SwipeMenuViewController) 分页视图
    * [JXPagingView](https://github.com/pujiaxin33/JXPagingView)

  * 抽屉
    * [FlowingMenu](https://github.com/yannickl/FlowingMenu) 可替代抽屉 (Swift 4.2)
    * [ENSwiftSideMenu](https://github.com/evnaz/ENSwiftSideMenu)

  * 控件库
    * [PhoneNumberKit](https://github.com/marmelroy/PhoneNumberKit) 专门针对电话号码格式做的一个输入框
    * [TextFieldEffects](https://github.com/raulriera/TextFieldEffects) 具有非常多、非常nice的输入框视图
    * [AttributedTextView](https://github.com/evermeer/AttributedTextView)
    * [SkyFloatingLabelTextField](https://github.com/Skyscanner/SkyFloatingLabelTextField) 类似于OC的JVFloatLabeledTextField，编辑就会出现浮动的提示label
    * [InputBarAccessoryView](https://github.com/nathantannar4/InputBarAccessoryView) 输入框控件，而且还对 Rx 作了 subspec
    * [LTMorphingLabel](https://github.com/lexrus/LTMorphingLabel) 拥有很多种特性的label，文字动画效果
    * [GlitchLabel](https://github.com/kciter/GlitchLabel)
    * [ActiveLabel.swift](https://github.com/optonaut/ActiveLabel.swift) 支持Hashtags、Mentions、Links响应事件处理
    * [Atributika](https://github.com/psharanda/Atributika) Convert text with HTML tags, links, hashtags, mentions into NSAttributedString. Make them clickable with UILabel drop-in replacement.
    * [BetterSegmentedControl](https://github.com/gmarm/BetterSegmentedControl) 分段控件
类似微博主页、简书主页、QQ联系人页面等效果。多页面嵌套，既可以上下滑动，也可以左右滑动切换页面。支持HeaderView悬浮、支持下拉刷新、上拉加载更多  
    * [MFCard](https://github.com/MobileFirstInc/MFCard) 信用卡录入控件
    * [Loady](https://github.com/farshadjahanmanesh/loady) fully customizable loading button with 9 different styles
    * [WCLShineButton](https://github.com/imwcl/WCLShineButton) 一个特效按钮, 适合于点赞收藏赞
    * [fave-button](https://github.com/janselv/fave-button) FaveButton is an iOS cute animated like button written in Swift.
    * [TransitionButton](https://github.com/AladinWay/TransitionButton) UIButton sublass for loading and transition animation
    * [DynamicButton](https://github.com/yannickl/DynamicButton) Yet another animated flat buttons in Swift
    * [NKVPhonePicker](https://github.com/NikKovIos/NKVPhonePicker) An UITextField subclass to simplify country code's picking. Swift 5.0
    * [alerts-and-pickers](https://github.com/dillidon/alerts-and-pickers) Advanced usage of UIAlertController and pickers based on it: Telegram, Contacts, Location, PhotoLibrary, Country, Phone Code, Currency, Date...
    * [BEMCheckBox](https://github.com/Boris-Em/BEMCheckBox) Tasteful Checkbox for iOS. (Check box)
    * [M13Checkbox](https://github.com/Marxon13/M13Checkbox/blob/master/M13Checkbox.podspec) A customizeable checkbox for iOS
    * [Floaty](https://github.com/kciter/Floaty) Floating Action Button for iOS
    * [ImageSlideshow](https://github.com/zvonicek/ImageSlideshow) `1.5k` 图片预览轮播
    * [Swift Markdown](https://github.com/ShenYj/swift-markdown)
    * [Tags](https://github.com/pikachu987/Tags) 🙌 Quick, Simple Tag Library 👍
    * [TagListView](https://github.com/ElaWorkshop/TagListView) Simple and highly customizable iOS tag list view, in Swift.
    * [AlignedCollectionViewFlowLayout](https://github.com/mischa-hildebrand/AlignedCollectionViewFlowLayout)
    * [IBPCollectionViewCompositionalLayout](https://github.com/kishikawakatsumi/IBPCollectionViewCompositionalLayout)
    * [MarqueeLabel](https://github.com/cbpowell/MarqueeLabel) A drop-in replacement for UILabel, which automatically adds a scrolling marquee effect when the label's text does not fit inside the specified frame
    * [KeyboardKit](https://github.com/KeyboardKit/KeyboardKit) 使用几行代码和 Swift & SwiftUI 创建自定义键盘扩展

    * 进度条
      * [MKRingProgressView](https://github.com/maxkonovalov/MKRingProgressView)
      * [HGCircularSlider](https://github.com/HamzaGhazouani/HGCircularSlider)
      * [MultiProgressView](https://github.com/mac-gallagher/MultiProgressView) An animatable view that depicts multiple progresses over time. Modeled after UIProgressView
      * [DockProgress](https://github.com/sindresorhus/DockProgress) `macOS`
      * [FlexibleSteppedProgressBar](https://github.com/amratab/FlexibleSteppedProgressBar) Flexible Stepped Progress Bar for IOS

    * 相簿
      * [ImagePicker](https://github.com/hyperoslo/ImagePicker) 拍照+图片选择 `4.6k`
      * [ZLPhotoBrowser](https://github.com/longitachi/ZLPhotoBrowser) 微信样式的图片选择器，支持预览/相册内拍照及录视频、拖拽/滑动选择，编辑图片/视频，支持多语言国际化等功能 `3.7k`
      * [YPImagePicker](https://github.com/Yummypets/YPImagePicker) `3.6k`
      * [SKPhotoBrowser](https://github.com/suzuki-0000/SKPhotoBrowser) 受Facebook启发的简单PhotoBrowser / Viewer，由swift编写的twitter照片浏览器 `2.3k`
      * [TLPhotoPicker](https://github.com/tilltue/TLPhotoPicker) `facebook`样式 `1.8k`
      * [Gallery](https://github.com/hyperoslo/Gallery) `1.4k`
      * [PhotoBrowser](https://github.com/JiongXing/PhotoBrowser) `1.1k`

  * 动画
    * [Hero](https://github.com/HeroTransitions/Hero)
    * [AMScrollingNavbar](https://github.com/andreamazz/AMScrollingNavbar)
    * [Spring](https://github.com/MengTo/Spring) Spring 动画
    * [ACHNBrowserUI](https://github.com/Dimillian/ACHNBrowserUI) 动画类
    * [StarWars](https://github.com/Yalantis/StarWars.iOS) 很炫酷的转场动画效果，视图碎片化掉落
    * [Advance](https://github.com/timdonnelly/Advance)
    * [IBAnimatable](https://github.com/IBAnimatable/IBAnimatable) 主要使用于Interface Builder,不需要一行代码就可打造拥有炫酷动画效果的UI界面
    * [ViewAnimator](https://github.com/marcosgriselli/ViewAnimator)
    * [Sica](https://github.com/cats-oss/Sica)

  * 加载指示、HUD、Alert
    * [PKHUD](https://github.com/pkluz/PKHUD)
    * [ProgressHUD](https://github.com/relatedcode/ProgressHUD)
    * [KRProgressHUD](https://github.com/krimpedance/KRProgressHUD)
    * [NVActivityIndicatorView](https://github.com/ninjaprox/NVActivityIndicatorView) 加载指示器
    * [Toast](https://github.com/scalessec/Toast-Swift)
    * [Toaster](https://github.com/devxoul/Toaster)
    * [AwaitToast](https://github.com/k-lpmg/AwaitToast) 简洁的顶部或底部的Toast
    * [LiquidLoader](https://github.com/yoavlt/LiquidLoader)
    * [Loaf](https://github.com/schmidyy/Loaf)
    * [StatusAlert](https://github.com/LowKostKustomz/StatusAlert)
    * [GradientLoadingBar](https://github.com/fxm90/GradientLoadingBar)
    * [SwiftSpinner](https://github.com/icanzilb/SwiftSpinner) A beautiful activity indicator and modal alert written in Swift (originally developed for my app DoodleDoodle) Using blur effects, translucency, flat and bold design - all iOS 8 latest and greatest
    * [CLPopoverManager](https://github.com/JmoVxia/CLPopoverManager) 自定义弹窗管理工具

  * 弹层视图
    * [SwiftMessages](https://github.com/SwiftKickMobile/SwiftMessages) 样式丰富, 功能全面的弹层控件
    * [Sheeeeeeeeet](https://github.com/danielsaidi/Sheeeeeeeeet) Sheeeeeeeeet is a Swift library for creating menus, custom action sheets, context menus etc，新发现的一个不错的库， 正在考虑替换用 SwiftMessages封装的 Alert/Panel样式类的弹层
    * [NotificationBanner](https://github.com/Daltron/NotificationBanner) The easiest way to display highly customizable in app notification banners in iOS
    * [FloatingPanel](https://github.com/scenee/FloatingPanel) 类似于高德地图那样的拖拽悬挂弹层
    * [Aiolos](https://github.com/IdeasOnCanvas/Aiolos) A floating panel for your iOS Apps
    * [Panels](https://github.com/antoniocasero/Panels) 看着还不错的一个库，但是 2年多没更新了
    * [PanelKit](https://github.com/louisdh/panelkit) 不错的一个库，已经归档停更了
    * [Pulley](https://github.com/52inc/Pulley) 底部抽屉库 类似于高德地图式的底层悬挂弹层
    * [SwiftEntryKit](https://github.com/huri000/SwiftEntryKit) 提供了多种丰富样式的弹层
    * [BulletinBoard](https://github.com/alexaubry/BulletinBoard) 很不错的卡片样式弹层 [官方文档](https://alexaubry.github.io/BulletinBoard/getting-started.html)
    * [SCLAlertView-Swift](https://github.com/vikmeup/SCLAlertView-Swift)
    * [AMPopTip](https://github.com/andreamazz/AMPopTip) 文字提示
    * [XLActionController](https://github.com/xmartlabs/XLActionController) Fully customizable and extensible action sheet controller written in Swift
    * [PMAlertController](https://github.com/pmusolino/PMAlertController)
    * [PopupDialog](https://github.com/Orderella/PopupDialog)
    * [Whisper](https://github.com/hyperoslo/Whisper) 使用简单、功能实用的消息及应用通知组件
    * [GSMessages](https://github.com/wxxsw/GSMessages)
    * [CDAlertView](https://github.com/candostdagdeviren/CDAlertView) 高度可定制的Alertview
    * [CFNotify](https://github.com/JT501/CFNotify)
    * [PopupDialog](https://github.com/orderella/PopupDialog)
    * [Sheet](https://github.com/ParkGwangBeom/Sheet)
    * [YALSideMenu](https://github.com/Yalantis/Side-Menu.iOS) 有点类似于抽屉的侧边菜单，还有个不错的动画效果

* 性能分析

  * [GDPerformanceView-Swift](https://github.com/dani-gavrilov/GDPerformanceView-Swift)

* 单元测试

  * [Nimble](https://github.com/Quick/Nimble)
  * [Quick](https://github.com/Quick/Quick)
  * [MockFive](https://github.com/carabina/MockFive)
  * [SwiftMock](https://github.com/mflint/SwiftMock) a mocking framework for Swift, 已经支持到了5.2, 仍在维护中的
  * [MockingKit](https://github.com/danielsaidi/MockingKit) ockingKit is a Swift-based mocking library that makes it easy to mock protocol implementations for unit tests and not yet implemented functionality. It lets you register function results, invoke and inspect method calls etc
  * [Dobby](https://github.com/trivago/Dobby) mocking and stubbing
  * [Mockingjay](https://github.com/kylef/Mockingjay) 一个优雅的库，轻松地在Swift中模拟HTTP请求

* Rx & MVVM

  * [RxSwift](https://github.com/ReactiveX/RxSwift) 核心， 包含RxSwift、RxCocoa和RxRelay
  * [RxSwiftExt](https://github.com/RxSwiftCommunity/RxDataSources) 操作符扩展
  * [RxOptional](https://github.com/RxSwiftCommunity/RxOptional) 操作符扩展
  * [NSObject-Rx](https://github.com/RxSwiftCommunity/NSObject-Rx) 基于`NSObject`的垃圾袋扩展

  * 以下是一些具体业务场景的衍生库，根据需要选择

    * [RxAlamofire](https://github.com/RxSwiftCommunity/RxAlamofire)
    * [RxKeyboard](https://github.com/RxSwiftCommunity/RxKeyboard)
    * [RxRealm](https://github.com/RxSwiftCommunity/RxRealm)
    * [RxWebKit](https://github.com/RxSwiftCommunity/RxWebKit)
    * [RxAlert](https://github.com/RxSwiftCommunity/RxAlert)
    * [RxCoreLocation](https://github.com/RxSwiftCommunity/RxCoreLocation)
    * [RxDataSources](https://github.com/RxSwiftCommunity/RxDataSources) 实现复杂列表时会用得到
    * [RxGesture](https://github.com/RxSwiftCommunity/RxGesture)
    * [RxAnimated](https://github.com/RxSwiftCommunity/RxAnimated)
    * [RxKingfisher](https://github.com/RxSwiftCommunity/RxKingfisher)
    * [RxLocalizer](https://github.com/RxSwiftCommunity/RxLocalizer) 需要注意， iOS 12+
    * [RxTheme](https://github.com/RxSwiftCommunity/RxTheme)
    * [RxReachability](https://github.com/RxSwiftCommunity/RxReachability)
    * [RxNimble](https://github.com/RxSwiftCommunity/RxNimble)

  * MVVM
    * [CleanArchitectureRxSwift](https://github.com/sergdort/CleanArchitectureRxSwift)
    * [SwiftHub](https://github.com/khoren93/SwiftHub) RxSwift+MVVM的开源项目

* Other
  * [IOSSecuritySuite](https://github.com/securing/IOSSecuritySuite) iOS平台安全与反篡改Swift库
  * [swift-protobuf](https://github.com/apple/swift-protobuf) Plugin and runtime library for using protobuf with Swift
  * [ProtobufKit](https://github.com/OpenSwiftUIProject/ProtobufKit)
  * [Cluster](https://github.com/efremidze/Cluster) 简易地图标注聚类
  * [FlyoverKit](https://github.com/SvenTiigi/FlyoverKit) 360° flyover on a MKMapView
  * [lottie-ios](https://github.com/airbnb/lottie-ios) lottie动画
  * [FontBlaster](https://github.com/ArtSabintsev/FontBlaster) Programmatically load custom fonts into your iOS, macOS and tvOS app.
  * [DoraemonKit](https://github.com/didi/DoraemonKit) 滴滴的开源工具集，最好用的如 Mock 接口数据
  * [CocoaDebug](https://github.com/CocoaDebug/CocoaDebug) iOS Debugging Tool
  * [Swift-DocC](https://github.com/apple/swift-docc)
  * [CocoaLumberjack](https://github.com/CocoaLumberjack/CocoaLumberjack) log工具 star 12k+
  * [Then](https://github.com/devxoul/Then) initializers 语法糖
  * [SwiftyBeaver](https://github.com/SwiftyBeaver/SwiftyBeaver) log工具
  * [RainbowSwift](https://github.com/onevcat/Rainbow) log工具
  * [SwiftyStoreKit](https://github.com/bizz84/SwiftyStoreKit) 应用内购 停止维护更新
  * [FileKit](https://github.com/nvzqz/FileKit) Swift 中简单而富有表现力的文件管理
  * [XCGLogger](https://github.com/DaveWoodCom/XCGLogger) log输出 推荐
  * [ScheduledNotificationsViewController](https://github.com/nicephoton/ScheduledNotificationsViewController) 本地通知调试工具
  * [Log](https://github.com/delba/Log) log输出
  * [Design-Patterns-In-Swift](https://github.com/ochococo/Design-Patterns-In-Swift) 设计模式
  * [Starscream](https://github.com/daltoniam/Starscream) Socket库
  * [BlueSocket](https://github.com/Kitura/BlueSocket) Socket framework for Swift
  * [xSwift](https://github.com/exercism/swift)
  * [swift-html](https://github.com/pointfreeco/swift-html)
  * [SwiftSoup](https://github.com/scinfu/SwiftSoup) Pure Swift HTML Parser, with best of DOM, CSS, and jquery (Supports Linux, iOS, Mac, tvOS, watchOS)
  * [Plot](https://github.com/JohnSundell/Plot) A DSL for writing type-safe HTML, XML and RSS in Swift.
  * [Kanna](https://github.com/tid-kijyun/Kanna) XML/HTML parser
  * [Perfect](https://github.com/PerfectlySoft/Perfect) swift的服务器端开发框架（针对于移动后端开发、网站和web应用程序开发）
  * [AltStore](https://github.com/rileytestut/AltStore) 分发应用
  * [DiDiPrism](https://github.com/didi/DiDiPrism) 小桔棱镜，是一款专注于移动端操作行为的工具，涵盖APP操作回放、操作检测、以及数据可视化能力
  * [URLNavigator](https://github.com/devxoul/URLNavigator) Swift的优雅URL路由
  * [ResponseDetective](https://github.com/netguru/ResponseDetective) 一个非嵌入式框架，用于拦截应用程序和服务器之间的任何传出请求和传入响应以用于调试目的.
  * [AcknowList](https://github.com/vtourraine/AcknowList)
  * [Highlightr](https://github.com/raspu/Highlightr) iOS & OSX Syntax Highlighter.
  * [Rainbow](https://github.com/onevcat/Rainbow) Delightful console output for Swift developers.
  * [Zip](https://github.com/marmelroy/Zip) Swift framework for zipping and unzipping files.
  * [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) Effortless ZIP Handling in Swift
  * [ZipArchive](https://github.com/ZipArchive/ZipArchive) SSZipArchive
  * [Swinject](https://github.com/Swinject/Swinject)
  * [Cleanse](https://github.com/square/Cleanse)
  * [Needle](https://github.com/uber/needle)
  * [PythonKit](https://github.com/pvieito/PythonKit) 在 Swift 下调用 Python 的库， 据说是从 TensorFlow 迁移出来的，利用 Swift 里 @dynamicCallable和 @dynamicMemberLookup实现动态调用。 
  * [Swift-JWT](https://github.com/Kitura/Swift-JWT)
  * [JSONWebToken.swift](https://github.com/kylef/JSONWebToken.swift) 很久没更新了
  * [CocoaMQTT](https://github.com/emqx/CocoaMQTT)
  * [Rugby](https://github.com/swiftyfinch/Rugby) Cache CocoaPods for faster rebuild and indexing Xcode project.
  * [swift-java](https://github.com/swiftlang/swift-java) 提供了 Swift 和 Java 互操作性的工具和库，允许 Swift 程序直接调用 Java API
  * [swift sh](https://github.com/mxcl/swift-sh) Easily script with third-party Swift dependencies

* SwiftUI 库

  * [Exyte](https://github.com/exyte) 很多SwiftUI库
  