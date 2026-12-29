# AI Station · Windows x64

这是 hzbj 自用的非官方修改版，基于 [Javis603 的 Token Monitor](https://github.com/Javis603/token-monitor)，上游基线为 [0.111.0](https://github.com/Javis603/token-monitor/tree/c389cd8e4d5c205264e29dbcf15e584df78d6d3e)。本仓库发布 Windows 安装包和签名更新文件。原作者未参与本修改版的发布或维护。

## 安装与更新

在 [最新发布](https://github.com/hzbj/ai-station-releases/releases/latest) 下载名称以 `AI-Station-Setup-` 开头的 x64 安装程序。旧版用户先从托盘退出应用，再选择原安装目录。升级前请确认个人数据保存在程序目录之外。

从 0.6.1 起，应用启动后和运行期间会检查本仓库的正式版本。也可以右键托盘选择「检查更新」。应用会核验更新清单的 Ed25519 签名和安装包的 SHA-512，确认后重启安装。安装程序没有 Windows Authenticode 签名，首次手动下载可比对发布页的 SHA-256。

从 0.7.0 起，「主界面 → 设置 → 版本与更新」分别显示桌面端与 Token Monitor 数据核心。兼容的采集、统计、归档和内置 Hub 可以直接从原作者的签名发布包更新。桌面端核验上游清单和文件摘要，再通过系统 tar.exe 提取程序资源，保留 AI Station 界面、窗口、插件和设置。核心独立保存在用户目录。重启后生效，NAS 不随之更新。

从 0.8.0 起，安装包内置扩展管理模块。可在「设置 → 版本与更新」单独检查、安装和回退该模块。标为预发布的 [station-tools](https://github.com/hzbj/ai-station-releases/releases/tag/station-tools) 用于分发模块和签名清单。首次安装请选择上方的 Windows 正式版。

## 管理扩展和跨设备同步

在主窗口的「设置 → 扩展管理」安装和更新技能、配置 MCP，或管理支持的工具插件。可用操作取决于客户端版本及配置。插件和 MCP 可能运行本地代码，请先核对来源。

使用量统计依赖本机开发工具的日志。扩展同步默认关闭，需要已部署扩展服务的私有 Hub。在「设置 → 多端同步」配置一次连接并开启扩展同步，再到「扩展管理 → NAS 仓库」逐项选择上传或拉取。持有同一 Hub 密钥的设备都能读写共享条目，上传前请检查文件中是否有私密内容。

## 来源与许可

- Token Monitor，Copyright (c) 2026 Javis，保留原始 [MIT 许可](LICENSE)。
- [tokscale](https://github.com/junhoyeo/tokscale)，Copyright (c) 2025 Junho Yeo，使用 [Javis603 维护的构建](https://github.com/Javis603/tokscale/tree/6e969ad0347b04d5c3e7ea3a17a162f284e0e00c)，见 [MIT 许可](LICENSE.tokscale.txt)。
- Electron 和 Chromium 的许可随程序分发。第三方产品名称和标识归各自权利人所有。
