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

## `@State`关键字
`@State`关键字允许我们更改结构体中的属性值。
```Swift
struct ContentView: View {
    @State private var tapCount = 0
    
    var body: some View {
        Button("Tap Count: \(tapCount)") {
            self.tapCount += 1
        }
    }
}
```
`tapCount`是`ContentView`的属性，在`Swift`中`struct`是常量，是不能够被改变的。`self.tapCount += 1`是不能被编译的，加上`@State`关键字修饰就可以被改变了。苹果官方建议`@State`用来修饰一个`View`中的普通属性，所以一般结合`private`一起使用：`@State private var tapCount = 0`。
## `SwiftUI`中的双向绑定
>`SwiftUI`使用一个`$`符号来标记这个地方是一个双向绑定。
```Swift
struct ContentView: View {
    
   @State private var name = ""
    
    var body: some View {
        Form {
            // TextField既可以展示name的值，也可以将输入的值写入到name中，这就是双向绑定
            TextField("Enter you name", text: $name)
            Text("Your name is \(name)")
        }
    }
}
```