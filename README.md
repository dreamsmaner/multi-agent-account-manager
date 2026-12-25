# 叠号社区版（Windows）

这是 [ldjx7/multi-agent-account-manager](https://github.com/ldjx7/multi-agent-account-manager) 的个人 Fork，只维护 Windows 社区版构建。

- Fork 仓库：<https://github.com/dreamsmaner/multi-agent-account-manager>
- 上游基线：上游 `v0.9.15` 标签
- 基线提交：`eee11f108c15cf2b5d03f6d11f108f72fc2d85d3`
- 本 Fork 版本：当前 `v0.9.15.1`（自 `v0.9.12.1` 起）
- 许可证：Apache-2.0，见 [LICENSE](LICENSE)

版本号说明：对外版本使用四段式 `0.9.15.1`。Tauri、Cargo 和 npm 要求三段式 SemVer，所以程序内部版本写成 `0.9.15+1`，安装包文件名、README、CHANGELOG、诊断与更新提示使用 `0.9.15.1`；系统与程序内部版本可能显示 `0.9.15+1`。

## 与上游 v0.9.15 的主要区别

- 应用名改为“叠号社区版”，使用独立应用标识和独立数据目录，不覆盖、不共用上游官方版的数据。
- 构建时不注入上游作者的官方服务器地址、验签公钥和官方中继地址，也不包含闭源 Pro 扩展模块。
- 赞助商广告、福利抽奖和公告在后端入口直接关闭，不向作者服务器拉取广告、活动或公告配置。
- 前端增量热更新与最低版本强制策略在入口直接关闭，不接受作者服务器下发的前端代码。
- 使用统计默认关闭，并且记录与上报入口在代码层永久关闭。
- 应用内更新检查和更新安装关闭，不会连接上游作者的 Release 更新通道。
- 远程站点适配规则同步关闭，只使用程序内置规则和用户自己的本地规则。
- 社区二维码、特别感谢名单等作者远程内容不再联网拉取，只使用仓库内已有的本地回退内容。
- Windows 构建使用 SagerNet 官方仓库发布的 sing-box 1.12.24，并校验下载压缩包的 SHA-256。
- 只提供 Windows x64 NSIS 安装包构建，不构建 macOS、Android 和 iOS 版本。

## 构建

Windows 安装包由 GitHub Actions 在 `windows-2025` 云机器上构建，工作流为 `.github/workflows/community-windows.yml`。

构建过程不会读取作者服务器、Pro 模块或官方中继相关的 Secrets。生成的安装包没有数字签名，Windows SmartScreen 可能显示未知发布者提示。

## 说明

本 Fork 不是上游官方发行版，也不提供上游官方云账号、赞助商、福利活动、远程规则、官方中继或 Pro 功能。

上游项目的功能、风险和使用方式请以上游仓库为准。本 Fork 的改动记录见 [CHANGELOG.md](CHANGELOG.md)。
