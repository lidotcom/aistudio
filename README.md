# 聚智（AiStudio）发布与更新

这是聚智 · 多模型 AI 群聊的官方发布仓库。App 内的「检查更新」读取本仓库根目录的 `update.json` 判断是否有新版本。

## 文件说明

- `update.json`：更新清单，含最新版本号（versionCode / versionName）、页面版本、下载地址与更新说明。
- `aistudio.html`：独立版应用页单文件（内容更新走这里，不装新 APK 也能更新内容；电脑端主机旁也放同一份）。
- Release 附件 `AiStudio.apk`：安卓安装包本体（本体更新时发布，`releases/latest/download/` 链接恒指向最新版）。

## App 内如何检查更新

1. 打开聚智 → 设置 → 关于 →「检查更新」（或在更新页把订阅地址设为本仓库的 update.json raw 地址）。
2. App 对比本机版本号：APK 有新版则提示下载安装（需经安卓系统安装确认）；仅页面有新版则直接更新内容并提示重启应用。
3. 同签名可直接覆盖升级，数据不丢。
