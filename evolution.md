# 进化之路



# 如何统一特定业务的调用接口？

#### 引言

一般来说，三方库的方法声明为 ``public`` 或者更准确的 ``open`` 就可以方便地被重载， ``DTBKit`` 虽然允许彻底的自定义，但反而 *难以改变某个内置方法的行为*，因为它鼓励你开发并使用自己的方法。

对某些特殊业务来说，几乎每个 APP 或多或少都会有一份自己的实现，这样的话即使 ``DTBKit`` 提供了相应功能，实际价值也不大，反而思考如何能够最大限度地统一业务层的接口，在多个工程之间无缝迁移更有价值。

至于接口的定义和参数具体怎么设计，这又是另一个宏大话题，暂时只讲从技术实现手段上的演进。



## V1  重载包含 associatedtype 的 protocol 

#### 以 UIColor 为例

绝大多数的项目都会弄一份自己的色值定义来对齐设计规范，各种 xxxColor 之类的代码永远充斥着整个项目。为了避免话题太大，我们先避免讨论 API 怎么设计。

先来假设一个抽象接口：

```swift
public protocol DTBKitUIColor {
    func callAsFunction(_ hex: Int64) -> UIColor
}

extension DTBKitStaticWrapper: DTBKitUIColor where T: UIColor {}
```

给 protocol 提供默认实现的做法极为常见：
```swift
// In DTBKit
public extension DTBKitUIColor {
  func callAsFunction(_ hex: Int64) -> UIColor {
    return .white
  }
}
// In ProjA
label.color = .dtb(0x00)  // result is white
```

业务可以直接重载：

```swift
/// In proj A
extension DTBKitStaticWrapper where T: UIColor {
    public func callAsFunction(_ hex: Int64) -> UIColor {
        return .black
    }
}
// In Proj A
label.color = .dtb(0x01)  // result is black
```

显然，每个模块的方法，参数个数和类型必然不同，那么上层的抽象接口就无法规定具体参数，所以需要使用 ``associatedtype`` ：

```swift
public protocol DTBKitUIColor {
    
    associatedtype ColorParam
    
    func callAsFunction(_ key: ColorParam) -> UIColor
}

extension DTBKitStaticWrapper: DTBKitUIColor where T: UIColor {}
```

有关联值的 protocol 要怎么提供默认值呢？我可能需要 [搏斗一番](https://zhuanlan.zhihu.com/p/80672557) ，但这是 ``DTBKit`` 要考虑的；

对业务来说，指定自己的 ``ColorParam`` 即可，而不是挨个去修改 ``callAsFunction`` 方法的调用：

```swift
/// ProjB | 在你自己的工程内

/// Your own Color definition may like this:
///
/// 假设这是你自己的色值定义，变成了枚举类型:
enum ColorKeys: String, CaseIterable {
    /// 606871
    case arrow01
    /// F5F7FA
    case background01
}

/// 实现接口方法
extension DTBKitStaticWrapper where T: UIColor {
    typealias ColorParam = ColorKeys
    
    public func callAsFunction(_ key: ColorParam) -> UIColor {
        /// generate color from your own params
        ///
        /// 调用你自己工程的色值生成方法
        return ThemeManager.shared.query(key.rawValue)
    }
}

/// 业务代码调用
ProjB.label.backgroundColor = .dtb(.background01)
```



#### DTBKitString

设计思路大体如上所述，后面就简单地提一下关键点，项目里的静态文本主要考虑

* 国际化

这必然牵扯到

* 动态下发
* 拼接

还可能涉及

* 词序



#### DTBKitHUD

`````swift
/// File: DTBKit+Basic.swift

extension StaticWrapper: DTBKitHUD where T: UIView {}

extension Wrapper: DTBKitHUD where Base: UIView {}

/// File: HUD+Basic.swift

/// HUD 抽象接口
///
/// See more details in ``Abstract.md``
public protocol DTBKitHUD {
    
    associatedtype HUDMessageType = String
    
    associatedtype HUDExtraParam = AnyObject
    
    /// Show progress HUD | 菊花圈 收口
    func showHUD(_ message: HUDMessageType?, _ param: HUDExtraParam?)
    
    /// Hide progress HUD | 菊花圈 收口
    func hideHUD(_ param: HUDExtraParam?)
}

extension DTBKitHUD {
    
    public func showHUD(_ message: HUDMessageType? = nil, _ param: HUDExtraParam? = nil) {
        assert(false, "this is abstract func")
    }
    
    public func hideHUD(_ param: HUDExtraParam? = nil) {
        assert(false, "this is abstract func")
    }
}

/// File: HUD+Sport.swift

extension XMKitWrapper where Base: UIView {
  // 重载 showHUD / hideHUD 函数，真正实现
}
`````



#### DTBKitToast

#### DTBKitAlert

hud: 菊花圈，例如 [MBProgressHUD](https://github.com/jdg/MBProgressHUD)

toast: 仿安卓样式的轻量级弹出提示，例如 [Toast-Swift](https://github.com/scalessec/Toast-Swift)

alert: ``UIAlertController`` 样式；

它们的共性是非常常用，但项目中基本上都会做一些自己的微调和设计。



#### DTBKitUIWindowScene

#### DTBKitUIWindow

无法 100% 保证获取到的 ``keyWindow`` 就是业务所需要的，参见 [BP | 最佳实践](https://darkthanblack.github.io/blogs/04-bp-keywindow)



[^1]: [泛型约束重载语法](https://zhuanlan.zhihu.com/p/80672557)



## V2  使用 provider 对象

#### 操作

放弃 protocol - associatedtype 模式，更换为 service - provider 模式。

#### protocol 的局限

* 无法横向依赖：重载后的模块之间是互斥的，
  * 举例来说，有模块 A 和 B 都重载了 color protocol 的对应方法，实际调用时会出现混乱

`````swift
Extension declares a conformance of imported type 'Decimal' to imported protocol 'Structable'; this will not behave correctly if the owners of 'Foundation' introduce this conformance in the future

Add '@retroactive' to silence this warning
`````

Swift 在 [SE-0364](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0364-retroactive-conformance-warning.md) 增加了相关警告，原文说得非常清楚，虽然官方同时提供了 ``@retroactive`` 注解，开发者实际上也不该使用。



#### associatedtype 的局限

* 关联类型的好处是如果业务使用枚举，可以利用类型推断简化调用长度
* 业务对 abstract protocol 感知不足
* 本质上还是无法规定参数类型和个数，不如直接用 any - as 的形式直接传递



#### 稍微展开一点解释

以颜色为例，涉及到颜色的常见麻烦事主要有

* 跨项目依赖
* 暗黑模式
* 主题色


首先，解决跨项目依赖需要调用方法统一，比如， A 工程内调用的是 ``Color(aHex: )``，B 工程内调用的是 ``Color(bHex: )``，你需要有一个共用的 ``Color(hex: )`` 接口方法；

其次，考虑暗黑模式和主题色等需求的共性，本质上是将一对一变成了一对多的关系：

* 之前：hex 色值 = UIColor
* 之后：hex 色值 +（其他描述：深色/浅色主题，用户的主题库）= UIColor

换言之：

* 之前：``func init(hex: Int64)``

* 之后：``func init(hex: Int64, extra: ThemeParams)``

仔细想想，hex 的类型就可以确定吗？显然也不是；当然，参数个数其实也没法确定，要想调用入口保持统一，你只能把 hex 和 extra 都视为 1 个 param，业务去调整 param 对象的属性。

随着思考的深入，你会发现面临的问题和模块间路由设计时面临的问题是一样的，最终，你还是得承认 URLNavigator 作者的思考有道理，dict 就是中间层的最大公约数。

而这里的业务场景远没有模块间路由这么重，那么从 dict 推导到 any - as 也是顺理成章。
