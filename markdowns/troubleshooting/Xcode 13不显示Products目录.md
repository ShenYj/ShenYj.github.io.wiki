# Xcode 13不显示Products目录

Xcode 13 新建工程默认不再显示 Products 目录了，有时候直接从目录中找到编译后的产出物，`show in finder`一下还是很方便的

1. 显示 `.xcodeproj` 包内容
2. 打开 `.pbxproj` 文件
3. 搜索关键字 `productRefGroup` , 将上边 `mainGroup` 的值复制给 `productRefGroup` (会有几个字母的细微差别) , Command+S 保存后即可

重新打开就能看到 `Products` 目录了
