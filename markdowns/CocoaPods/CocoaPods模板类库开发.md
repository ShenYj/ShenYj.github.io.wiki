# `CocoaPods` 模板类库开发 - 精简篇

这篇文章只简短介绍`CocoaPods`配合`GitHub`制作类库的流程, 不做深入展开

## 1. 在本地执行

```zsh
pod lib create LibName
```

并根据提示选择适配:`平台`、`开发语言`、`是否包含Demo`、`是否包含单元测试`等, 完成项目创建

默认模板新建的项目在`master`分支, 2020年开始`GitHub`将`master`更名为`main`分支, 可以通过以下命令新建`main`分支并删除`master`分支

- 新建并切换到`main`分支

    ```zsh
    git checkout -b main
    ```

- 删除`master`分支

    ```zsh
    git branch -d master
    ```

## 2. `GitHub`新建同名仓库

- 给本地项目通过`git remoe add origin 仓库地址`库或通过`GUI`来连接远程仓库

    e.g.

    ```zsh
    git remote add origin git@github.com:ShenYj/SBLibrary.git
    ```

    > 如果是私有库, 将仓库(索引库)添加到本地

    ```zsh
    git repo add LibName path
    ```

## 3. 在本地项目进行类库开发后

- 本地校验

    ```zsh
    pod lib lint LibName.podspec
    ```

- 联网校验

    ```zsh
    pod spec lint LibName.podspec
    ```

校验无误后, 新建`tag` 一并推送到远程仓库

## 4. 校验无误后上传

```zsh
pod trunk push LibName.podspec
```

  > 如果是私有库 (如果就在本项目目录下, 且当前目录下就有 podspec 文件, 则可省略为 `pod repo push <私有索引库名>`)

  ```zsh
  pod repo push <私有索引库名> LibName.podspec
  ```

***

## 其他资源

- [Getting setup with Trunk](https://guides.cocoapods.org/making/getting-setup-with-trunk.html)
- [Using Pod Lib Create](https://guides.cocoapods.org/making/using-pod-lib-create.html)
- [Specs and the Specs Repo](https://guides.cocoapods.org/making/specs-and-specs-repo.html)
- [Podspec Syntax Reference](https://guides.cocoapods.org/syntax/podspec.html#group_file_patterns)
- [CocoaPods Guides](https://guides.cocoapods.org)