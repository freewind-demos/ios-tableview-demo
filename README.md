# iOS TableView Demo

## 简介

本 Demo 展示 UITableView 的基本用法，包括数据源和代理方法的实现。UITableView 是 iOS 开发中最重要的列表展示控件，几乎每个应用都会用到。

## 基本原理

UITableView 是 UIKit 框架中用于显示滚动列表的控件，其核心机制包括：

1. **数据源模式**：提供数据内容，通过 `UITableViewDataSource` 协议
2. **代理模式**：处理用户交互，通过 `UITableViewDelegate` 协议
3. **单元格复用**：通过 `dequeueReusableCell` 实现高性能滚动
4. **分区管理**：支持单分区和多分区（Section）显示

## 教程

### 1. 创建 TableView

```swift
let tableView = UITableView()
tableView.dataSource = self
tableView.delegate = self
```

### 2. 注册单元格

```swift
// 使用系统默认单元格
tableView.register(UITableViewCell.self, forCellReuseIdentifier: "Cell")
```

### 3. 实现数据源方法

```swift
// 返回行数
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return items.count
}

// 返回单元格
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = tableView.dequeueReusableCell(withIdentifier: "Cell", for: indexPath)
    cell.textLabel?.text = items[indexPath.row]
    return cell
}
```

### 4. 实现代理方法

```swift
// 处理点击
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    tableView.deselectRow(at: indexPath, animated: true)
    // 处理点击逻辑
}
```

## 关键代码详解

本 Demo 完整实现了 UITableView 的基本功能：

### 声明协议遵循
```swift
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {
```
同时遵循 `UITableViewDataSource` 和 `UITableViewDelegate` 协议。

### 数据准备
```swift
private let items = ["苹果", "香蕉", "橙子", "葡萄", "西瓜", "草莓", "芒果", "菠萝"]
```
使用数组存储要显示的水果列表。

### TableView 初始化
```swift
tableView.dataSource = self
tableView.delegate = self
tableView.register(UITableViewCell.self, forCellReuseIdentifier: "Cell")
```
- `dataSource`：提供数据
- `delegate`：处理交互
- `register`：注册单元格类，启用复用机制

### 数据源方法实现

```swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
    return items.count
}

func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    let cell = tableView.dequeueReusableCell(withIdentifier: "Cell", for: indexPath)
    cell.textLabel?.text = items[indexPath.row]
    return cell
}
```

**关键点说明**：
- `numberOfRowsInSection`：返回列表项数量
- `dequeueReusableCell`：获取可复用的单元格，这是 UITableView 高性能的关键
- `indexPath.row`：当前行索引（从 0 开始）
- `indexPath.section`：当前分区索引（单分区时为 0）

### 代理方法实现

```swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
    tableView.deselectRow(at: indexPath, animated: true)
    let alert = UIAlertController(title: "提示", message: "选择了: \(items[indexPath.row])", preferredStyle: .alert)
    alert.addAction(UIAlertAction(title: "确定", style: .default))
    present(alert, animated: true)
}
```

**关键点说明**：
- `didSelectRowAt`：用户点击某一行时调用
- `deselectRow(at:animated:)`：取消选中状态，使单元格恢复默认样式
- 使用 `indexPath.row` 获取点击的是哪一行

### Auto Layout 约束

```swift
NSLayoutConstraint.activate([
    tableView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
    tableView.leadingAnchor.constraint(equalTo: view.leadingAnchor),
    tableView.trailingAnchor.constraint(equalTo: view.trailingAnchor),
    tableView.bottomAnchor.constraint(equalTo: view.bottomAnchor)
])
```
TableView 铺满整个安全区域。

## 运行效果

1. 屏幕显示水果列表，包含 8 种水果
2. 列表使用系统默认样式，带有标准的 iOS 列表项样式
3. 点击任意水果项，会弹出提示框显示选择了哪个水果
4. 列表支持垂直滚动
