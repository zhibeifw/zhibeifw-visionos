# 智悲佛网 · visionOS

面向 Apple Vision Pro，工程包含空间 App 和小组件。

## 本地构建

在 Xcode 中打开 `ios/ZhibeiFW.xcodeproj`，选择 `ZhibeiFWVision` 方案及对应设备。以下命令可在装有相应平台 SDK 的 Mac 上检查编译。

```sh
xcodebuild -project ios/ZhibeiFW.xcodeproj -scheme ZhibeiFWVision -configuration Debug -destination "generic/platform=visionOS Simulator" CODE_SIGNING_ALLOWED=NO build
```
