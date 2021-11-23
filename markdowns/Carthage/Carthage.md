
# Carthage [![GitHub license](https://img.shields.io/badge/license-MIT-lightgrey.svg)](https://raw.githubusercontent.com/Carthage/Carthage/master/LICENSE.md) [![GitHub release](https://img.shields.io/github/release/carthage/carthage.svg)](https://github.com/Carthage/Carthage/releases) [![Reviewed by Hound](https://img.shields.io/badge/Reviewed_by-Hound-8E64B0.svg)](https://houndci.com)

一般某个工具的参数忘记了， 习惯性的都是`man`一下， 非系统的要么就是`--help`要么就是`-h`一下， 但是这家伙不按套路出牌， 需要`carthage help`

自己项目中大都是通过`CocoaPods`来管理依赖库， 几乎不会用到`Carthage`， 但很多开源库的工具链中总能见到`Carthage`的身影，这次这么大费周章的整理， 主要是在开源项目提交`PR`时`Circle CI 2.0`下遇到了些问题， 所以还是有必要系统的学习整理一下， 方便今后复习、使用查阅

![](https://github.com/Carthage/Carthage/blob/master/Logo/PNG/header.png?raw=true)

- [命令简介](#命令简介)
- [关键参数补充](#关键参数补充)
- [关于这次CI遇到的问题](#关于这次CI遇到的问题)
- [顺藤摸瓜](#顺藤摸瓜)

## 命令简介

| 命令             | 描述                      |
| ---             | :---                      |
| archive         | Archives built frameworks into a zip that Carthage can use
| bootstrap       | Check out and build the project's dependencies
| build           | Build the project's dependencies
| checkout        | Check out the project's dependencies
| copy-frameworks | In a Run Script build phase, copies each framework specified by a SCRIPT_INPUT_FILE environment variable into the built app bundle
| fetch           | Clones or fetches a Git repository ahead of time
| help            | Display general or command-specific help
| outdated        | Check for compatible updates to the project's dependencies
| update          | Update and rebuild the project's dependencies
| validate        | Validate that the versions in Cartfile.resolved are compatible with the Cartfile requirements
| version         | Display the current version of Carthage

> 关于`Carthage`的安装使用， 直接查询`GitHub`上的`Readme`就够了， 只能用简单和详细来描述了， 没有总结的必要了 
>  
> [Artifacts](https://github.com/Carthage/Carthage/blob/master/Documentation/Artifacts.md)

### `update`与`bootstrap`区别

| 命令            | 区别 |
| ---            |:--- |
| update         | searches for the latest version that fulfills your version restrictions and downloads it
| bootstrap      | searches for the version last used in your project in the Cartfile.resolved file and downloads it

## 关键参数补充

| 命令                  | 描述                      |
| ---                  | :---                      |
| --new-resolver       | Experimental Resolver <br> A rewrite of the logic for upgrading frameworks was done with the aim of increasing speed and reducing memory usage. It is currently an opt-in feature. It can be used by passing --new-resolver to the update command, <br> __e.g.__ `carthage update --new-resolver Box` <br> If you are experiencing performance problems during updates, please give the new resolver a try
| --use-xcframeworks   | This will fetch dependencies into a Carthage/Checkouts folder and build each one or download a pre-compiled XCFramework.  <br> Known issues(0.37.0): <br> --use-xcframeworks does not produce an XCFramework for github dependencies which download binaries.  <br> Workaround: Pass --no-use-binaries to make Carthage rebuild the dependency from source, which will produce an XCFramework.
| --use-submodules     | By default, Carthage will directly [check out](https://github.com/Carthage/Carthage/blob/master/Documentation/Artifacts.md#carthagecheckouts) dependencies’ source files into your project folder, leaving you to commit or ignore them as you choose. If you’d like to have dependencies available as Git submodules instead (perhaps so you can commit and push changes within them), you can run carthage update or carthage checkout with the --use-submodules flag. <br> When run this way, Carthage will write to your repository’s .gitmodules and .git/config files, and automatically update the submodules when the dependencies’ versions change.  
| --cache-builds       | By default Carthage will rebuild a dependency regardless of whether it's the same resolved version as before. Passing the --cache-builds will cause carthage to avoid rebuilding a dependency if it can. See information on [version files](https://github.com/Carthage/Carthage/blob/master/Documentation/VersionFile.md) for details on how Carthage performs this caching. <br> Note: At this time --cache-builds is incompatible with --use-submodules. Using both will result in working copy and committed changes to your submodule dependency not being correctly rebuilt. See [#1785](https://github.com/Carthage/Carthage/issues/1785) for details.  
| --no-skip-current    | Carthage will only build Xcode schemes that are shared from your .xcodeproj. You can see if all of your intended schemes build successfully by running carthage build --no-skip-current, then checking the Carthage/Build folder. <br> If an important scheme is not built when you run that command, open Xcode and make sure that the [scheme is marked as Shared](https://developer.apple.com/library/archive/documentation/IDEs/Conceptual/xcode_guide-continuous_integration/ConfigureBots.html#//apple_ref/doc/uid/TP40013292-CH9-SW3), so Carthage can discover it.
| --no-build           |
| --no-use-binaries    | Pass --no-use-binaries to make Carthage rebuild the dependency from source, which will produce an XCFramework. <br>  This flag indicates Carthage to not use the pre-built frameworks released in GitHub, but build from scratch. Why would we want that if it takes more time? Because pre-built frameworks do not always work well for your project (it is corrupted or it was built with another Swift or XCode version) and they don’t support step-by-step debugging.

> 摘自`Carthage`的官方描述  
>
> [其他参考外链](https://medium.com/wolox/how-to-carthage-efficiently-4913b8378898)
>
> 更多命令介绍可以直接通过帮助命令查看[link](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/CI/Carthage%20help%20update.txt):
>
  >```bash
  >carthage help update
  >```
  >

## 关于这次CI遇到的问题

- `Carthage`  
  - [0.37.0 — Architectural Alchemy](https://github.com/Carthage/Carthage/releases/tag/0.37.0)  
  - [0.38.0 — Prebuilt Parity](https://github.com/Carthage/Carthage/releases)
  - [Using Carthage with Xcode 12](https://github.com/Carthage/Carthage/blob/master/Documentation/Xcode12Workaround.md)  

  从`issuses`和官方文档中可以看出， `0.37`和`0.38`是两个关键的版本, 尤其是`0.37`这个版本  

- `Xcode 12`
  - `xcframework`
  - `M1`

  苹果这期间新发布的`M1`模拟器指令集与`iPhone`真机(arm64)冲突了， `Carthage`很尴尬， 对此`Carthage`也给出了方案（[Using Carthage with Xcode 12](https://github.com/Carthage/Carthage/blob/master/Documentation/Xcode12Workaround.md) ），就是将`M1`的模拟器指令集移除， 所以在很多开源库中可见的那段脚本， 实际就是`Carthage`提供的方案

针对这次的问题， 我将用三个开源库来分别实现一次`Travis`、`Circle CI 2.0`和`GitHub WorkFlow`的使用， 扩展自己对于`CI`方面的经验

> TBD...

## 顺藤摸瓜

- 在尝试修复这个`PR`期间， 还见识到了一些从未用过的脚本命令:

  - [set -u/set -o nounset、set -e、 set -o pipefail](http://www.ruanyifeng.com/blog/2017/11/bash-set.html)
    - 在`Circle`官方文档中有详细说明  
    [-o pipefail](https://circleci.com/docs/2.0/configuration-reference/)  

      ```text
      If make test fails, the -o pipefail option will cause the whole step to fail. Without -o pipefail, the step will always run successfully because the result of the whole pipeline is determined by the last command (tee test-output.log), which will always return a zero status.

      Note that even if make test fails the rest of pipeline will be executed.

      If you want to avoid this behaviour, you can specify set +o pipefail in the command or override the whole shell (see example above).

      In general, we recommend using the default options (-eo pipefail) because they show errors in intermediate commands and simplify debugging job failures. For convenience, the UI displays the used shell and all active options for each run step.
      ```

  - [trap](https://www.cnblogs.com/maxgongzuo/p/6372898.html)

- 接触了`travis`、`Circle CI 1.0/2.0`和`GitHub WorkFlow`这三种`CI`方案

  - 根目录下存在`.travis.yml`文件的使用的是`travis CI`方案
  - 根目录下存在`.circle.yml`文件的使用的是`Circle CI 1.0`方案
  - 根目录下存在`.circle/.config.yml`文件的使用的是`Circle CI 2.0`方案
  - 根目录下存在`.github/workflows/xx.yml`文件的使用的是`GitHub WorkFlows CI`方案  

  在此期间， 我翻看了几个`Rx`类库对比， 得到了自己对这几个`CI`方案浅显的判断结论， 我觉得帮助最大的就是`NSObject_Rx`这个库，通过`Git`提交记录， 类库从最初的`travis`迁移到`circle ci 1.0`, 又升级到`2.0`