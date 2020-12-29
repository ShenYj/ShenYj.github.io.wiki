# GitHub 图片不显示

主要思路就是使用本地`hosts`文件对网站进行域名解析，一般的`DNS`问题都可以通过修改`hosts`文件来解决，`github`的`CDN`域名被污染问题也不例外，同样可以通过修改`hosts`文件解决，将域名解析直接指向`IP`地址来绕过`DNS`的解析，以此解决污染问题。

修改本地`hosts`

```zsh
# GitHub
151.101.184.133 avatars0.githubusercontent.com
151.101.184.133 avatars1.githubusercontent.com
151.101.184.133 avatars2.githubusercontent.com
151.101.184.133 avatars3.githubusercontent.com
199.232.96.133 avatars0.githubusercontent.com
199.232.96.133 avatars1.githubusercontent.com
199.232.96.133 avatars2.githubusercontent.com
199.232.96.133 avatars3.githubusercontent.com
199.232.96.133 camo.githubusercontent.com
199.232.96.133 raw.githubusercontent.com
140.82.114.4 github.com
```

如果还发现有不显示的图片, 可以通过`Safari`检察元素->网络, 看看具体哪个域名下接口请求失败, 解析出正确`IP`后添加至`Hosts`中
