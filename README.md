# AI Station · Windows x64

这是 hzbj 自用的非官方修改版，基于 [Javis603 的 Token Monitor](https://github.com/Javis603/token-monitor)，上游基线为 [0.111.0](https://github.com/Javis603/token-monitor/tree/c389cd8e4d5c205264e29dbcf15e584df78d6d3e)。本仓库仅发布 Windows 安装包和更新文件。原作者未参与本修改版的发布或维护。

## 安装与更新

在 [最新发布](https://github.com/hzbj/ai-station-releases/releases/latest) 下载名称以 `AI-Station-Setup-` 开头的 x64 安装程序。旧版用户先从托盘退出应用，再选择原安装目录。升级前请确认个人数据保存在程序目录之外。

从 0.6.1 起，应用启动后和运行期间会检查本仓库的正式版本。也可以右键托盘选择「检查更新」。应用会核验更新清单的 Ed25519 签名和安装包的 SHA-512，确认后重启安装。安装程序没有 Windows Authenticode 签名，首次手动下载可比对发布页的 SHA-256。

修改涉及桌面窗口和托盘、统一外观、顶部停靠和悬浮栏动画、独立更新渠道。使用量统计依赖本机开发工具的日志。配置同步前请自行确认接收端和数据范围。

## 来源与许可

- Token Monitor，Copyright (c) 2026 Javis，保留原始 [MIT 许可](LICENSE)。
- [tokscale](https://github.com/junhoyeo/tokscale)，Copyright (c) 2025 Junho Yeo，使用 [Javis603 维护的构建](https://github.com/Javis603/tokscale/tree/6e969ad0347b04d5c3e7ea3a17a162f284e0e00c)，见 [MIT 许可](LICENSE.tokscale.txt)。
- Electron 和 Chromium 的许可随程序分发。第三方产品名称和标识归各自权利人所有。
