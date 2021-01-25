# 查看`.a`静态库包含的目标文件

- 借助`ar`这个工具验证`.a`文件是`.o`文件的合集, 加上参数`-t`, 以`AFN`生成`.a`为例

    ```zsh
    ❯ ar -t /Users/shenyj/Documents/CodeForTest/staticLib/AFNetworking/libAFNetworking.a
    __.SYMDEF
    ```

- 输出结果

    ```zsh
    AFAutoPurgingImageCache.o
    AFHTTPSessionManager.o
    AFImageDownloader.o
    AFNetworkActivityIndicatorManager.o
    AFNetworking-dummy.o
    AFNetworkReachabilityManager.o
    AFSecurityPolicy.o
    AFURLRequestSerialization.o
    AFURLResponseSerialization.o
    AFURLSessionManager.o
    UIActivityIndicatorView+AFNetworking.o
    UIButton+AFNetworking.o
    UIImageView+AFNetworking.o
    UIProgressView+AFNetworking.o
    UIRefreshControl+AFNetworking.o
    WKWebView+AFNetworking.o
    ```
