# iOS TableView Demo

## 简介

展示 UITableView 的基本用法：数据源和代理方法。

## 启动和使用

在 Xcode 中打开 `ios-tableview-demo.xcodeproj`，运行即可。

## 教程

### 实现 UITableViewDataSource

```swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell
```

### 实现 UITableViewDelegate

```swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath)
```
