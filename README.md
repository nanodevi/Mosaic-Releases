# Mosaic

Windows 上的便携式个人工具工作台，包含 VRC 备份库、心率推送和回忆相册。

**[下载最新版本](https://github.com/nanodevi/Mosaic-Releases/releases/latest)**　·　[查看更新日志](https://github.com/nanodevi/Mosaic-Releases/releases)

在 Windows x64 上下载名为 `Mosaic-版本号-windows-x64.zip` 的附件，解压到可写目录后运行 `Mosaic.exe`。需要 Microsoft Edge WebView2 运行时。GitHub 自动生成的 Source code 压缩包只包含本发布仓库的文件。

从 v0.2.0 或更早版本升级，请先彻底退出程序，只替换原目录中的 `Mosaic.exe`。保留 `data`、`plugins` 等目录。自 v0.2.1 起也可以在设置中检查并安装更新。

## 校验下载

每个版本附带 `SHA256SUMS` 和 `.zip.sig`。客户端使用 Ed25519 验证包名和 SHA-256 摘要。签名消息由 ZIP 文件名、换行、小写十六进制摘要和末尾换行组成，换行使用 LF。签名与公钥均为 Base64。

公钥为 `La6vEYglTgOYzYcUr/GSOU9BMuT32BxrmXXCeKAhLTs=`。
