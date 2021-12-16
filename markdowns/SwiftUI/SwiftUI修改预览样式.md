# SwiftUI 修改预览样式

默认自定义控件时都是全屏`iPhone`样式预览

如果想要实现类似于`xib`那种特定尺寸的效果, 可以通过`Group`和`previewLayout`实现

- 默认状态下新建控件时的样式

  > ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/SwiftUI/login_full_size.png?raw=true)

- 修改后

  > ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/SwiftUI/login_size_like_xib.png?raw=true)

两种写法对比:

```swift
struct LoginView_Previews: PreviewProvider {
    static var previews: some View {
        LoginView(account: "", password: "", loginCallback: nil)
    }
}
```

```swift
struct LoginView_Previews: PreviewProvider {
    static var previews: some View {
        let width = UIScreen.main.bounds.size.width
        return Group {
            LoginView(account: "", password: "", loginCallback: nil)
            .previewLayout(.fixed(width: width, height: 300))
        }
    }
}
```
