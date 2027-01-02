# VodKeep（简体中文）

[English](../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [Español](README.es.md)

面向 **18 个海外直播平台**的 **Mac / Windows 桌面端自动录制软件**（`v1.0.7`）。无需折腾 Python、Docker 或命令行脚本，添加主播链接后在后台监测开播，原画视频无重编码封装为 `.mp4`，并可导出独立的 `.ass` 实时弹幕字幕。

> **说明**：VodKeep **仅支持国际版 TikTok、YouTube、Twitch 等 18 个海外平台，不支持抖音、快手、B 站等国内平台。**

![VodKeep 桌面端界面示意（macOS / Windows）](../assets/vodkeep-desktop-preview.png)

## 下载与官方链接

| 项目 | 链接 |
| --- | --- |
| **macOS（Apple Silicon）** | [下载 `.dmg`（arm64）](https://api.vodkeep.com/api/download/vodkeep?platform=mac_arm) |
| **macOS（Intel）** | [下载 `.dmg`（x64）](https://api.vodkeep.com/api/download/vodkeep?platform=mac_x64) |
| **macOS（Homebrew）** | `brew install --cask vodkeep/tap/vodkeep` |
| **Windows 10/11** | [Microsoft Store（`9N94943B40QG`）](https://apps.microsoft.com/detail/9N94943B40QG?cid=vodkeep_github) |
| **Chrome 插件** | [VodKeep Companion — Chrome 应用商店](https://chromewebstore.google.com/detail/cdaoknegpnfajbpcioekdcmmgfemahgg) |
| **Edge 插件** | [VodKeep Companion — Edge 外接程序](https://microsoftedge.microsoft.com/addons/detail/enmkdfiagcgdkhhhplimihiiobjcmegi) |
| **官方网站** | [vodkeep.com/zh/](https://www.vodkeep.com/zh/) |
| **反馈与联系** | [GitHub Issues](https://github.com/vodkeep/vodkeep/issues) · [support@vodkeep.com](mailto:support@vodkeep.com) |

## 核心特点与代理说明

- **无需手动安装 FFmpeg 或命令行环境** — 首次启动如缺少组件，VodKeep 会自动联网下载准备。
- **代理规则（重要）** — 按 `房间代理 > 全局代理 > 系统 HTTP(S) 代理` 优先级生效；未手动填写时默认跟随系统 HTTP(S) 代理。**如果解析结果只有纯 SOCKS 代理，录制请求和弹幕连接会报错**，请改用 HTTP(S) 代理、手动填写 HTTP 代理，或使用代理客户端混合端口的 HTTP 入口。
- **无需向 VodKeep 输入密码** — Chrome / Edge 正常登录后点 Companion 插件即可在本机同步登录态（会话过期需重新同步）。
- **原画 `.mp4` + 独立 `.ass` 弹幕** — 默认录完无重编码封装为 `.mp4`；开启弹幕录制且直播间可获取聊天时，导出独立 `.ass` 字幕（VLC / IINA / PotPlayer 可开关）。
- **磁盘空间不足自动停止保护（`v1.0.7`）** — 保存盘空间不足时自动安全停止并提示，降低长时间录制文件损坏风险。

## 支持的海外直播平台（18 个）

| 地区 | 平台 | 浏览器登录同步 | 弹幕（`.ass`） | 平台说明页 |
| --- | --- | :---: | :---: | --- |
| 全球 | **TikTok Live（国际版）** | 可选 | 支持* | [TikTok 直播录制](https://www.vodkeep.com/zh/tiktok-live-recorder/) |
| 全球 | **YouTube Live** | 可选 | 支持* | [YouTube 直播录制](https://www.vodkeep.com/zh/youtube-live-recorder/) |
| 全球 | **Twitch** | 可选 | 支持* | [Twitch 录播工具](https://www.vodkeep.com/zh/twitch-recorder/) |
| 全球 | **Instagram Live** | **必需** | 支持* | [Instagram 直播录制](https://www.vodkeep.com/zh/instagram-live-recorder/) |
| 全球 | **BIGO Live** | **必需** | 支持* | [BIGO Live 录制](https://www.vodkeep.com/zh/bigo-live-recorder/) |
| 全球 | **Kick** | 不需要 | 支持* | [Kick 直播录制](https://www.vodkeep.com/zh/kick-live-recorder/) |
| 韩国 | **CHZZK** | 可选 | 支持* | [CHZZK 录制](https://www.vodkeep.com/zh/chzzk-recorder/) |
| 韩国 | **SOOP** | 可选 | 支持* | [SOOP 录制](https://www.vodkeep.com/zh/soop-recorder/) |
| 韩国 | **PandaLive** | 可选 | 支持* | [PandaLive 录制](https://www.vodkeep.com/zh/pandalive-recorder/) |
| 日本 | **TwitCasting** | 不需要 | 支持* | [TwitCasting 录制](https://www.vodkeep.com/zh/twitcasting-recorder/) |
| 日本 | **Niconico Live** | 不需要 | 支持* | [Niconico 录制](https://www.vodkeep.com/zh/nicolive-recorder/) |
| 日本 | **SHOWROOM** | 不需要 | 支持* | [SHOWROOM 录制](https://www.vodkeep.com/zh/showroom-recorder/) |
| 日本 | **MixChannel** | 不需要 | 支持* | [MixChannel 录制](https://www.vodkeep.com/zh/mixch-recorder/) |
| 日本 | **Whowatch** | 不需要 | 支持* | [Whowatch 录制](https://www.vodkeep.com/zh/whowatch-recorder/) |
| 日本 / 台湾 | **17LIVE** | 不需要 | 支持* | [17LIVE 录制](https://www.vodkeep.com/zh/17live-recorder/) |
| 全球 | **Rumble** | 不需要 | 支持* | [Rumble 指南（EN）](https://www.vodkeep.com/en/rumble-live-recorder/) |
| 俄语 / 全球 | **VK Video Live** | 不需要 | 支持* | [VK Video Live 指南（EN）](https://www.vodkeep.com/en/vk-video-live-recorder/) |
| 俄语 / 全球 | **Rutube** | 不需要 | 支持* | [Rutube 指南（EN）](https://www.vodkeep.com/en/rutube-live-recorder/) |

*\*开启弹幕录制且直播可获取聊天时导出独立 `.ass` 字幕。**BIGO Live** 与 **Instagram Live** 必须先通过 Chrome / Edge 插件同步登录态后才能启动监控或录制（失效后需重新同步）。*

## 免费版与使用边界

- **免费版：** 覆盖全部 18 个海外平台，无时长限制、无水印，但**同时最多监控或录制 1 个房间（等待开播也会占名额）**。
- **关闭窗口 vs 退出软件：** 关闭窗口会隐藏到后台继续任务，完全退出软件会停止所有任务。
- **休眠与重启：** 电脑休眠期间会漏录，唤醒后仅在直播仍在进行且能重连时继续。**Windows 微软商店版**如需重启后自动恢复监控，需**同时**在 Windows `设置 → 应用 → 启动` 开启自启，并在 VodKeep 设置中打开 **「启动时自动开始录制」**。
- **仅录实时直播：** 无法事后恢复已结束、设为私密或已删除的回放。

## 免费在线工具与开源项目

- **Twitch 弹幕与聊天室记录在线下载（免安装·免费）/ MIT CLI：** [vodkeep.com/zh/tools/twitch-chat-downloader](https://www.vodkeep.com/zh/tools/twitch-chat-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) · [vodkeep/twitch-chat-downloader](https://github.com/vodkeep/twitch-chat-downloader) — 在浏览器直接导出公开 VOD 和 Clip 的彩色 `.ass`、`.srt`、`.txt` 或 `.json` 聊天记录。

## 反馈与支持

提交问题至 [GitHub Issues](https://github.com/vodkeep/vodkeep/issues) 或发邮件至 [support@vodkeep.com](mailto:support@vodkeep.com)。
