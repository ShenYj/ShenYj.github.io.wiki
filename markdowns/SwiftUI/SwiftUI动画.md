# SwiftUI 动画

在SwiftUI中, 你可以将任意的改变过程封装进一个withAnimation块中. 默认, SwiftUI会对这种改变采用fade in/out的方式进行动画.

> 效果:  
> ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/SwiftUI/SwiftUI_animation_first.gif?raw=true)

## 代码

```swift
import SwiftUI

struct AnimationView: View {
    
    @State private var showDetail = false
    
    var body: some View {
        Button(action: {
            withAnimation {
                self.showDetail = !self.showDetail
            }
        }) {
            Image(systemName: "chevron.right.circle")
                .imageScale(.large)
                .rotationEffect(.degrees(showDetail ? 90 : 0))
                .scaleEffect(showDetail ? 1.5 : 1)
                .padding()
        }
    }
}

struct AnimationView_Previews: PreviewProvider {
    static var previews: some View {
        AnimationView()
    }
}
```

## 替换`SceneDelegate`的根视图

```swift
let contentView = AnimationView()
```
