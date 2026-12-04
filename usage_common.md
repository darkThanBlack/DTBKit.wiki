# 基础使用指南

## 基础概念

#### 实例扩展方法 (`instance.dtb`)

用于操作具体的对象实例，进行**转换、计算、验证**等操作。

```swift
// ✅ 正确：实例扩展用于对象操作
let string = "Hello World"
let data = string.dtb.data().value               // String → Data
let count = string.dtb.count().value            // 获取字符数
let isEmpty = string.dtb.isEmpty().value         // 验证是否为空

let date = Date()
let timestamp = date.dtb.s().value               // Date → 时间戳
let formatted = date.dtb.format("yyyy-MM-dd") 	// 格式化

let number = 123.456
let rounded = number.dtb.places(2).doubleValue         // 精度处理
```

#### 静态扩展方法 (`Type.dtb`)

用于类级别的**创建、构建、工厂**方法。

```swift
// ✅ 正确：静态扩展用于创建和构造
let color = UIColor.dtb.hex("#FF0000")     // 创建颜色
let font = UIFont.dtb(size: 16, name: "Helvetica") // 创建字体
let date: Date = .dtb(s: 1577836800)        // 从时间戳创建日期

// UserDefaults 操作
UserDefaults.dtb.write("value", key: key)  // 写入
let value = UserDefaults.dtb.read(key)     // 读取
```

#### 类，接口

类与接口的声明会包裹在 ``DTB`` 中，遵循驼峰规则。

```swift
let manager = DTB.AppManager.shared
public MyProvider: DTB.Providers.WindowProvider {}
```

#### 静态对象，扩展支持

在每个子模块的 ``DTBKit+XXX.swift`` 文件中会列出：

* 挂在 ``DTB`` 下的静态对象，小写字母开头

```swift
/// CFBundleShortVersionString
print(DTB.app.version == DTB.AppManager.shared.version)
```

* 具体哪些对象可以使用扩展，主要针对 struct

```swift
/// 你可以在 Basic 模块中的 DTBKit+Basic.swift 中找到这些代码
extension Data: Structable {}
extension UIFont.Weight: Structable {}
```



## 解包规则

为了实现链式语法，DTBKit 的大部分方法返回类型是各种各样的 `Wrapper<T>` ，所有的 ``Wrapper`` 都拥有  `value` 属性用来获取实际值。你需要通过查看方法的具体返回类型来确定调用时是否需要解包。

```swift
/// 给 UIView 的属性赋值, view 的类型依然是 UIView
let view = UIView().dtb
		.backgroundColor(.white)
    .cornerRadius(8)
    .value

// String 转 Data 有可能失败，所以 result 的类型是 Data?
let result = "Hello".dtb.data().value
```

#### 实例扩展

* 实例扩展默认需要解包

```swift
/// backgroundColor 的返回类型是 Self 时，需要解包
let view = UIView().dtb.backgroundColor(.white).value

/// 实际类型从 Date 转变成了 Int64，尽管是一个基础类型，但业务上也很有可能需要后续操作，依然设计成需要解包
let stamp = Date().dtb.ms().value
```

* 实际类型变成另一种对象类型，默认需要解包

`````swift
/// 实际类型从 String 转变成 NSMutableAttributedString，这是一个对象，有可能需要后续链式操作，设计成需要解包
let attr = "s".dtb.attr().value
`````

* 实际类型变成基础类型，看具体业务设计，大部分需要解包

`````swift
/// 强制转换成 Int，完全有可能有后续链式
let a = "123.456".dtb.int().value
/// 使用默认的 NumberFormatter 转换成 Int，同理
let b = "123.456".dtb.toInt().value
/// delta 是日期按 unit 的差值，业务上后续链式的想象空间很少，所以直接返回 Int?
let delta = Date().delta(to: Date(timeIntervalSinceNow: 10), .day)
`````

* 实际类型变成 Bool 值，一般用于表示业务判断，默认不需要解包

```swift
let str = ""
// notBlank 方法直接返回 Bool, 而不是 Wrapper<Bool>
if str.dtb.isBlank() {
	// do sth.
}
```

* 有疑义的业务，一般同时提供两种调用方法

```swift
/// 将 Date 转换为格式化字符串后，还需要后续处理，选择使用 toString()
let data = Date().dtb.toString().data().value
/// 需要格式化字符串本身，选择使用 format()
let format = Date().dtb.format()
```

#### 静态扩展

* 静态扩展默认不需要解包

```swift
// 获取页面栈顶
UIViewController.dtb.topMost()?.makeToast("is loading...")
// 通过类型推断省去前缀
UILabel().font = .dtb(size: 10, name: "Lora")
```



## 命名约定

* ``value``，和以 ``value`` 结尾的属性，用于 ``Wrapper`` 的拆箱操作
* 静态扩展的 ``callAsFunction``（即 ``Type.dtb(...)`` ），用于快速创建或查找这个类的对象

