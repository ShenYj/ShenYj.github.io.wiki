# 自定义 AlignmentGuides

## 示例代码

- 默认代码

    ```SwiftUI
    import SwiftUI

    struct ContentView: View {
        
        var body: some View {
            HStack() {
                VStack {
                    Text("@twostraws")
                    Text("wei-xian")
                        .foregroundColor(.blue)
                        .frame(width: 64, height: 64)
                }
                
                VStack {
                    Text("Full name:")
                    Text("WEI XIAN")
                        .font(.largeTitle)
                }
            }
        }
    }
    ```

    效果图

    > ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/SwiftUI/alignmentGuides_1.png?raw=true)

    现在想要在两个 `VStack` 之间建立一种对齐规则，让第一个`VStack`中的第一行`Text`和第二个`VStack`中的第二个`Text`垂直对齐， 这时可以借助 `AlignmentID` 协议来实现这个效果

- 自定义对齐方式后

    ```SwiftUI
    import SwiftUI

    extension VerticalAlignment {
        
        struct MidAccountAndName: AlignmentID {
            
            static func defaultValue(in context: ViewDimensions) -> CGFloat {
                context[.top]
            }
        }

        static let midAccountAndName = VerticalAlignment(MidAccountAndName.self)
    }

    struct ContentView: View {
        
        var body: some View {
            HStack(alignment: .midAccountAndName) {
                VStack {
                    Text("@twostraws")
                        .alignmentGuide(.midAccountAndName, computeValue: { context in context[VerticalAlignment.center] })
                    Text("wei-xian")
                        .foregroundColor(.blue)
                        .frame(width: 64, height: 64)
                }
                
                VStack {
                    Text("Full name:")
                    Text("WEI XIAN")
                        .alignmentGuide(.midAccountAndName, computeValue: { context in context[VerticalAlignment.center] })
                        .font(.largeTitle)
                }
            }
        }
    }

    struct ContentView_Previews: PreviewProvider {
        static var previews: some View {
            ContentView()
        }
    }

    ```

    效果图

    > ![.](https://github.com/ShenYj/ShenYj.github.io/blob/master/markDownAssets/SwiftUI/alignmentGuides_0.png?raw=true)
