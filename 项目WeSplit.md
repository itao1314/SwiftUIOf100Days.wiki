## 创建`SwiftUI`项目
### 1. `File` -> `New` -> `Project`
![](https://github.com/itao1314/SwiftUIOf100Days/blob/main/Wiki/createProject.png)
### 2. 选择iOS->APP
![](https://github.com/itao1314/SwiftUIOf100Days/blob/main/Wiki/createProject2.png)
### 3. 如图填写完成，点击下一步创建
![](https://github.com/itao1314/SwiftUIOf100Days/blob/main/Wiki/createProject3.png)
## 创建完项目，项目结构如下
![](https://github.com/itao1314/SwiftUIOf100Days/blob/main/Wiki/project_struct.png)

### `ContentView`
`ContentView`就是用户看到界面，其中`ContentView`遵循`View`。所以`ContentView`必须实现一个计算属性`body`,`body`属性同样需要返回一个遵循`View`协议的对象实例，`some`关键字限定返回的类型要一致。
### `ContentView_Previews`这个是预览类，可以让Xcode实时显示界面，改部分代码不会随着App一起发布。
