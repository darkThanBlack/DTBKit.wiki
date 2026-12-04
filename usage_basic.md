# Basic 模块使用指南

本文档罗列 DTBKit Basic 模块的主要 API 并提供使用说明。

## 核心组件

### ConstKey - 类型安全的键值管理

`DTB.ConstKey<T>` 提供类型安全的键值操作，避免字符串键带来的类型错误和拼写错误。

#### 基本用法

```swift
// 创建类型安全的 key
let stringKey = DTB.ConstKey<String>("user_name")
let intKey = DTB.ConstKey<Int>("user_age")
let arrayKey = DTB.ConstKey<[String]>("user_tags")

// 类型推断，编译时检查
let name: String? = UserDefaults.dtb.read(stringKey)    // ✅ 类型匹配
let age: Int? = UserDefaults.dtb.read(intKey)           // ✅ 类型匹配
let wrongType: Bool? = UserDefaults.dtb.read(stringKey) // ❌ 编译错误
```

#### 构造参数

```swift
DTB.ConstKey<T>(_ rawValue: String, useLock: Bool = false)
```

- `rawValue`: 实际的字符串键值
- `useLock`: 是否启用线程锁保护（默认 false）

除了 ``AppManager`` 之外，useLock 的线程安全需要自己实现。

#### 使用场景

```swift
// UserDefaults 存储
let userIdKey = DTB.ConstKey<Int>("user_id")
UserDefaults.dtb.write(12345, key: userIdKey)
let userId = UserDefaults.dtb.read(userIdKey) // Int?

// AppManager 内存存储
let cacheKey = DTB.ConstKey<[User]>("user_cache")
DTB.app.set(users, key: cacheKey)
let cachedUsers = DTB.app.get(cacheKey) // [User]?
```

### AppManager - 应用级内存管理

`DTB.AppManager` 提供应用级的内存存储服务，支持强引用和弱引用两种存储模式。

#### 访问方式

```swift
DTB.app              // 便捷访问
DTB.AppManager.shared // 完整访问
```

#### 强引用存储

适用于需要在应用生命周期内持久化的数据。

```swift
// 存储数据
let dataKey = DTB.ConstKey<[String]>("app_data")
manager.set(["item1", "item2", "item3"], key: dataKey)

// 读取数据
let data = manager.get(dataKey) // [String]?

// 删除数据
manager.set(nil, key: dataKey)
```

#### 弱引用存储

适用于临时对象，当原始对象释放后自动清理。

```swift
class ViewController: UIViewController {}

let vcKey = DTB.ConstKey<ViewController>("current_vc")
var viewController: ViewController? = ViewController()

// 弱引用存储
manager.setWeak(viewController, key: vcKey)
let storedVC = manager.getWeak(vcKey) // ViewController?

// 原对象释放后，存储的弱引用自动变为 nil
viewController = nil
let nilVC = manager.getWeak(vcKey) // nil
```

#### 线程安全

AppManager 内部使用锁实现线程安全，支持并发读取和串行写入：

```swift
// 多线程环境下安全使用
DispatchQueue.concurrentPerform(iterations: 100) { index in
    let key = DTB.ConstKey<String>("data_\(index)", useLock: true)
    manager.set("value_\(index)", key: key)
}

// 并发读取
DispatchQueue.concurrentPerform(iterations: 100) { index in
    let key = DTB.ConstKey<String>("data_\(index)", useLock: true)
    let value = manager.get(key)
    // 使用 value
}
```

#### 使用场景示例

```swift
class AppDataManager {
    // 用户会话信息
    private let userTokenKey = DTB.ConstKey<String>("user_token")
    private let userInfoKey = DTB.ConstKey<UserInfo>("user_info")

    // 临时页面引用
    private let currentVCKey = DTB.ConstKey<UIViewController>("current_vc")

    var userToken: String? {
        get { DTB.app.get(userTokenKey) }
        set { DTB.app.set(newValue, key: userTokenKey) }
    }

    var currentViewController: UIViewController? {
        get { DTB.app.getWeak(currentVCKey) }
        set { DTB.app.setWeak(newValue, key: currentVCKey) }
    }

    func clearUserData() {
        DTB.app.set(nil, key: userTokenKey)
        DTB.app.set(nil, key: userInfoKey)
    }
}
```

## 扩展 API 概览

### Collection 扩展

```swift
// 安全索引访问
array.dtb[index]                    // 安全获取元素，越界返回 nil
array.dtb[nil]                      // 处理 nil 索引，返回 nil
```

### CGSize 扩展

```swift
// 基础属性
size.dtb.safe().value                   // 负数尺寸转为 zero
size.dtb.isEmpty()                      // 判断是否为空尺寸
size.dtb.notEmpty()                     // 判断是否非空
size.dtb.center().value                 // 计算中心点
size.dtb.area().value                   // 计算面积
size.dtb.longer().value                 // 较长边
size.dtb.shorter().value                // 较短边

// 形状操作
size.dtb.isSquare()                     // 是否为正方形
size.dtb.inSquare().value               // 内接正方形
size.dtb.outSquare().value              // 外接正方形

// 布局计算
size.dtb.margin(all:).value             // 外边距
size.dtb.margin(dx:dy:).value           // 分别设置水平垂直边距
size.dtb.padding(all:).value            // 内边距
size.dtb.padding(dx:dy:).value          // 分别设置水平垂直内边距

// 宽高比适配
size.dtb.aspectFit(to:).value           // 保持比例完全显示
size.dtb.aspectFill(to:).value          // 保持比例完全填充
```

### String 扩展

```swift
// 类型转换
string.dtb.ns().value               // 转 NSString
string.dtb.attr().value             // 转 NSAttributedString
string.dtb.data().value             // 转 Data (UTF-8)
string.dtb.data(_:_:).value         // 指定编码转 Data

// 计数与验证
string.dtb.count().value                // 字符数（考虑 Unicode）
string.dtb.isEmpty()                    // 是否为空
string.dtb.noEmpty()                    // 是否非空
string.dtb.isBlank()                    // 是否全为空白字符
string.dtb.noBlank()                    // 是否包含非空白字符
string.dtb.isWholeNumber()              // 是否为整数

// 范围操作
string.dtb.has(nsRange:)            // 检查范围是否有效
string.dtb.range(of:)               // 查找子字符串（NSString 方法）

// 正则匹配
string.dtb.isMatches(_:)            // 完全匹配正则表达式
string.dtb.isRegular(_:)            // 正则表达式验证
```

### Date 扩展

```swift
// 时间戳转换
date.dtb.s()                        // 秒级时间戳
date.dtb.ms()                       // 毫秒级时间戳
Date.dtb.sDate(_:)                  // 从秒级时间戳创建
Date.dtb.msDate(_:)                 // 从毫秒级时间戳创建

// 格式化
date.dtb.format(_:)                 // 自定义格式
date.dtb.toString().value           // 默认格式（可链式）
date.dtb.weekDayString(_:)          // 星期显示

// 日期计算
date.dtb.adding(by:)                // 添加 DateComponents
date.dtb.adding(_:unit:)            // 添加指定单位时间
date.dtb.addingDay(_:)              // 添加天数
date.dtb.addingWeek(_:)             // 添加周数
date.dtb.addingMonth(_:)            // 添加月数
date.dtb.addingYear(_:)             // 添加年数

// 日期比较
date.dtb.delta(to:_:)               // 计算时间差
date.dtb.same(to:_:)                // 判断是否为同一单位
date.dtb.isSameDay(_:)              // 是否同一天
date.dtb.isSameMonth(_:)            // 是否同一月
date.dtb.isSameYear(_:)             // 是否同一年

// 边界时间
date.dtb.startOfYear()              // 年初
date.dtb.endOfYear()                // 年末
date.dtb.startOfMonth()             // 月初
date.dtb.endOfMonth()               // 月末
date.dtb.startOfWeek()              // 周初
date.dtb.endOfWeek()                // 周末
date.dtb.startOfDay()               // 日初
date.dtb.endOfDay()                 // 日末

// 动态时间显示
date.dtb.toDynamic(_:baseOn:)       // 智能时间格式化
```

### Number 扩展

```swift
// Double 精度处理
double.dtb.places(_:).value             // 截取小数位（截断非四舍五入）

// 类型转换
string.dtb.intValue()               // String → Int
string.dtb.int64Value()             // String → Int64
string.dtb.doubleValue()            // String → Double
number.dtb.string()                 // Number → String

// NSDecimalNumber 精确计算
decimal.dtb.plus(_:)                // 加法
decimal.dtb.minus(_:)               // 减法
decimal.dtb.multi(_:)               // 乘法
decimal.dtb.div(_:)                 // 除法
decimal.dtb.power(_:)               // 幂运算

// NumberFormatter 格式化
formatter.dtb.decimal(_:)           // 设置小数位
formatter.dtb.maxDecimal(_:)        // 设置最大小数位
formatter.dtb.split(by:size:)       // 设置分组分隔符
formatter.dtb.rounded(_:)           // 设置舍入模式
formatter.dtb.prefix(_:)            // 设置前缀
formatter.dtb.suffix(_:)            // 设置后缀
NumberFormatter.dtb.CNY()           // 人民币格式
NumberFormatter.dtb.RMB()           // RMB 格式
```

### UserDefaults 扩展

```swift
// 基本类型存储
UserDefaults.dtb.write(_:key:)      // 写入数据
UserDefaults.dtb.read(_:)           // 读取数据

// Codable 对象存储
UserDefaults.dtb.write(codable:key:) // 写入 Codable 对象
UserDefaults.dtb.read(codable:)     // 读取 Codable 对象
```

### Data 扩展

```swift
// 类型转换
data.dtb.ns().value                 // 转 NSData
data.dtb.string().value             // 转 String (UTF-8)
data.dtb.string(_:).value           // 指定编码转 String
```

### HighFidelity (HF) 缩放

```swift
// 响应式设计缩放（统一调用方式）
size.dtb.hf(_:).value                   // CGSize 缩放
double.dtb.hf(_:).value                 // Double 缩放
int.dtb.hf(_:).value                    // Int 缩放
```

### JSON 处理

```swift
// 对象 → JSON 字符串
object.dtb.jsonString()?.value          // Any → String?

// JSON 字符串 → 对象
string.dtb.json<T>().value              // String → T?
string.dtb.jsonDict().value             // String → [String: Any]?
string.dtb.jsonArray().value            // String → [Any]?
```

### Weaker 弱引用包装

```swift
let weaker = DTB.Weaker(object)     // 创建弱引用包装
weaker.value                        // 获取弱引用对象（可能为 nil）
```

### Alert 链式 API

```swift
// Alert 创建和配置
DTB.alert()                         // 创建 AlertCreater
alert.title(_:)                     // 设置标题
alert.message(_:)                   // 设置消息
alert.addAction(_:)                 // 添加按钮

// AlertAction 创建
DTB.AlertActionCreater(title:attrTitle:extra:handler:)
```