# CocoaPods版本隔离

- 在面对多人协作开发时， 设备间的环境可能会造成不必要的麻烦，比如`MacOS`自带的`ruby`版本都不是最新的，可以使用`rvm`或`rbenv`来控制`ruby`版本

- `iOS`日常开发中很多的工具都是`Ruby`编写的， 比如： `Bundler`，`fastlane`，`jazzy`，`CocoaPods`

    这些`Ruby`工具或者依赖项，都是通过`Ruby`包管理工具`RubyGems`来安装管理的，在默认情况下`Gems`总是下载最新版本, 多环境的版本不一致可能会产生一些问题

- `Bundler`是管理`Gem`依赖的工具，可以隔离不同项目中`Gem`的版本和依赖环境的差异，同时它也是一个`Gem`

    `Bundler`通过读取项目中的依赖描述文件`Gemfile`，来确定各个`Gems`的版本号或者范围，来提供了稳定的应用环境。当我们使用`bundle install`它会生成`Gemfile.lock`将当前librarys使用的具体版本号写入其中。之后，他人再通过 `bundle install` 来安装 libaray 时则会读取 `Gemfile.lock` 中的 librarys、版本信息等。

    > `RubyGems` 是 `Ruby` 的一个包管理工具，这里面管理着用 `Ruby` 编写的工具或依赖我们称之为 Gem

## 使用`Bundler`来锁定`Cocoapods`版本

- 在项目中初始化`bundle`环境，创建`Gemfile`

    ```zsh
    bundle init
    ```

- 在`Gemfile`中声明使用的`CocoaPods`版本 (这里锁定了`1.10.2`版本)

    ```zsh
    source "https://rubygems.org"

    git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

    # gem "rails"
    source 'https://rubygems.org'

    # 
    gem 'cocoapods', '~> 1.10.2'
    ```

    执行`bundle install`开始安装后， 生成`Gemfile.lock`文件

- 编辑`Podfile`后， 开始安装依赖库

    ```zsh
    bundle exec pod install
    ```

    等待依赖安装成功后

  - 通过项目下的`Podfile.lock`文件可见当前使用`CocoaPods`版本为：

    `COCOAPODS: 1.10.2`

  - 而本机环境中

    ```zsh
    ❯ pod --version
    1.11.2
    ```

这样我们就可以轻松统一`CocoaPods`环境了

`CocoaPods` 其实是 iOS 版的 `RubyGems + Bundler` 组合  

- `Bundler` 依据项目中的 `Gemfile` 文件来管理 `Gem`  
- 而 `CocoaPods` 通过 `Podfile` 来管理 `Pod`  
