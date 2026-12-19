# Magpie iOS

一个面向 iOS 的 Magpie 网关与控制台实现，包含本地前台网关、Provider 路由、协议转换、Web 控制台和 Share Extension。

## 构建

本地构建需要 macOS、Xcode 和 XcodeGen：

```sh
xcodegen generate --spec project.yml
xcodebuild -list -project Magpie.xcodeproj
```
