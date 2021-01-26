# 为`Podfile`指定`Workspace`

在已有的`.xcworkspace`项目中集成`CocoaPods`

1. 项目准备

    ```zsh
    .
    ├── App
    │   ├── App
    │   │   ├── App.entitlements
    │   │   ├── AppDelegate.h
    │   │   ├── AppDelegate.m
    │   │   ├── Assets.xcassets
    │   │   │   ├── AccentColor.colorset
    │   │   │   │   └── Contents.json
    │   │   │   ├── AppIcon.appiconset
    │   │   │   │   └── Contents.json
    │   │   │   └── Contents.json
    │   │   ├── Base.lproj
    │   │   │   └── Main.storyboard
    │   │   ├── Info.plist
    │   │   ├── ViewController.h
    │   │   ├── ViewController.m
    │   │   └── main.m
    │   └── App.xcodeproj
    │       ├── project.pbxproj
    │       ├── project.xcworkspace
    │       │   ├── contents.xcworkspacedata
    │       │   ├── xcshareddata
    │       │   │   └── IDEWorkspaceChecks.plist
    │       │   └── xcuserdata
    │       │       └── shenyj.xcuserdatad
    │       │           └── UserInterfaceState.xcuserstate
    │       └── xcuserdata
    │           └── shenyj.xcuserdatad
    │               └── xcschemes
    │                   └── xcschememanagement.plist
    ├── Demo.xcworkspace
    │   ├── contents.xcworkspacedata
    │   ├── xcshareddata
    │   │   └── IDEWorkspaceChecks.plist
    │   └── xcuserdata
    │       └── shenyj.xcuserdatad
    │           └── UserInterfaceState.xcuserstate
    ├── LibA
    │   ├── LibA
    │   │   ├── Info.plist
    │   │   └── LibA.h
    │   └── LibA.xcodeproj
    │       ├── project.pbxproj
    │       ├── project.xcworkspace
    │       │   ├── contents.xcworkspacedata
    │       │   ├── xcshareddata
    │       │   │   └── IDEWorkspaceChecks.plist
    │       │   └── xcuserdata
    │       │       └── shenyj.xcuserdatad
    │       │           └── UserInterfaceState.xcuserstate
    │       └── xcuserdata
    │           └── shenyj.xcuserdatad
    │               └── xcschemes
    │                   └── xcschememanagement.plist
    └── LibB
        ├── LibB
        │   ├── Info.plist
        │   └── LibB.h
        └── LibB.xcodeproj
            ├── project.pbxproj
            ├── project.xcworkspace
            │   ├── contents.xcworkspacedata
            │   ├── xcshareddata
            │   │   └── IDEWorkspaceChecks.plist
            │   └── xcuserdata
            │       └── shenyj.xcuserdatad
            │           └── UserInterfaceState.xcuserstate
            └── xcuserdata
                └── shenyj.xcuserdatad
                    └── xcschemes
                        └── xcschememanagement.plist

    38 directories, 33 files
    ```

    - 有3个`Project`, 分别是: `App`、`LibA`和`LibB`, `LibA`和`LibB`服务于`App`
    - 3个`Project`被`Demo.xcworkspace`管理

2. 默认在集成`CocoaPods`时, 会自动为我们创建一个与项目同名的工作区

    - [Podfile对于workspace的说明](https://ke.qq.com/webcourse/index.html#cid=2586288&term_id=102691579&taid=9144505066813104&vid=5285890813002757328)

        因此我们只需要指定`.xcworkspace`即可

3. 创建并配置`Podfile`文件

    - 进入到`App.xcodeproj`统计目录, 执行`pod init`
    - 配置`Podfile`

        ```ruby
        platform :macos, '11.1'

        # 指定workspace
        workspace '../Demo.xcworkspace'
        # 主工程
        project 'App.xcodeproj'

        target 'App' do
        # Comment the next line if you don't want to use dynamic frameworks
        use_frameworks!
        
        # Pods for App
        pod 'AFNetworking'

        end

        target 'LibA' do
            project '../LibA/LibA.xcodeproj'
            
            use_frameworks!
            
        end

        target 'LibB' do
            project '../LibB/LibB.xcodeproj'
            
            use_frameworks!
        end
        ```

        - 关键参数`workspace`和`project`
        - `xcodeproj`在`CocoaPods 1.0`下过期, 在之后版本使用`project`

4. 执行`pod install`完成配置

- 配置完`CocoaPods`后会发现主工程有两个引用, 而且不论将`Podfile`放在`.xcworkspace`下还是主工程目录内, 都会这样, 手动删除一个即可
