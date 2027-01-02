# VodKeep（繁體中文）

[English](../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [Español](README.es.md)

專為 **Mac 與 Windows** 設計的**直播自動錄影工具**（`v1.0.7`）。免手動安裝 FFmpeg 或 Python，於背景偵測開台並將原畫無重編碼封裝為 `.mp4`，同時可將即時聊天室匯出為獨立的 `.ass` 彈幕字幕。

![VodKeep 桌面端介面示意（macOS / Windows）](../assets/vodkeep-desktop-preview.png)

## 下載與官方連結

| 項目 | 連結 |
| --- | --- |
| **macOS（Apple Silicon）** | [下載 `.dmg`（arm64）](https://api.vodkeep.com/api/download/vodkeep?platform=mac_arm) |
| **macOS（Intel）** | [下載 `.dmg`（x64）](https://api.vodkeep.com/api/download/vodkeep?platform=mac_x64) |
| **macOS（Homebrew）** | `brew install --cask vodkeep/tap/vodkeep` |
| **Windows 10/11** | [Microsoft Store（`9N94943B40QG`）](https://apps.microsoft.com/detail/9N94943B40QG?cid=vodkeep_github) |
| **Chrome 擴充功能** | [VodKeep Companion — Chrome 線上應用程式商店](https://chromewebstore.google.com/detail/cdaoknegpnfajbpcioekdcmmgfemahgg) |
| **Edge 擴充功能** | [VodKeep Companion — Edge 附加元件](https://microsoftedge.microsoft.com/addons/detail/enmkdfiagcgdkhhhplimihiiobjcmegi) |
| **官方網站** | [vodkeep.com/zh-tw/](https://www.vodkeep.com/zh-tw/) |
| **30 秒操作示意** | [在 YouTube 觀看操作示意](https://youtu.be/AWBz5zXl6eY) |
| **回報與聯絡** | [YouTube `@vodkeep`](https://www.youtube.com/@vodkeep) · [X `@vodkeep`](https://x.com/vodkeep) · [Issues](https://github.com/vodkeep/vodkeep/issues) |

## 主要特色

- **免手動安裝 FFmpeg / Python** — 首次啟動若缺少元件，會自動連網下載準備。
- **Mac（Apple Silicon / Intel）與 Windows 原生桌面版** — 無須開著瀏覽器分頁螢幕錄影。
- **原畫 `.mp4` + 獨立 `.ass` 字幕** — 彈幕不燒錄於畫面，支援於 VLC、IINA 等播放器自由開關。
- **免輸入密碼的本機登入同步** — 在 Chrome / Edge 登入後透過 VodKeep Companion 同步（工作階段過期需重新同步）。
- **磁碟空間不足自動停止保護（`v1.0.7`）** — 儲存空間不足時自動安全停止並提醒，降低長時間錄影檔案損毀風險。

## 支援的直播平台（18 個）

| 地區 | 平台 | 瀏覽器登入同步 | 彈幕（`.ass`） | 平台說明頁 |
| --- | --- | :---: | :---: | --- |
| 全球 | **YouTube Live** | 選用 | 支援* | [YouTube 直播錄影](https://www.vodkeep.com/zh-tw/youtube-live-recorder/) |
| 全球 | **Twitch** | 選用 | 支援* | [Twitch 錄影程式](https://www.vodkeep.com/zh-tw/twitch-recorder/) |
| 全球 | **TikTok Live** | 選用 | 支援* | [TikTok 直播錄影](https://www.vodkeep.com/zh-tw/tiktok-live-recorder/) |
| 全球 | **Instagram Live** | **必須** | 支援* | [IG 直播錄影](https://www.vodkeep.com/zh-tw/instagram-live-recorder/) |
| 全球 | **BIGO Live** | **必須** | 支援* | [BIGO Live 錄影](https://www.vodkeep.com/zh-tw/bigo-live-recorder/) |
| 全球 | **Kick** | 不需要 | 支援* | [Kick 直播錄影](https://www.vodkeep.com/zh-tw/kick-live-recorder/) |
| 台灣 / 日本 | **17LIVE** | 不需要 | 支援* | [17LIVE 錄影](https://www.vodkeep.com/zh-tw/17live-recorder/) |
| 日本 | **TwitCasting** | 不需要 | 支援* | [TwitCasting 錄影](https://www.vodkeep.com/zh-tw/twitcasting-recorder/) |
| 日本 | **Niconico Live** | 不需要 | 支援* | [Niconico 錄影](https://www.vodkeep.com/zh-tw/nicolive-recorder/) |
| 日本 | **SHOWROOM** | 不需要 | 支援* | [SHOWROOM 錄影](https://www.vodkeep.com/zh-tw/showroom-recorder/) |
| 日本 | **MixChannel** | 不需要 | 支援* | [MixChannel 錄影](https://www.vodkeep.com/zh-tw/mixch-recorder/) |
| 日本 | **Whowatch** | 不需要 | 支援* | [Whowatch 錄影](https://www.vodkeep.com/zh-tw/whowatch-recorder/) |
| 韓國 | **CHZZK** | 選用 | 支援* | [CHZZK 錄影](https://www.vodkeep.com/zh-tw/chzzk-recorder/) |
| 韓國 | **SOOP** | 選用 | 支援* | [SOOP 錄影](https://www.vodkeep.com/zh-tw/soop-recorder/) |
| 韓國 | **PandaLive** | 選用 | 支援* | [PandaLive 錄影](https://www.vodkeep.com/zh-tw/pandalive-recorder/) |
| 全球 | **Rumble** | 不需要 | 支援* | [Rumble 指南（EN）](https://www.vodkeep.com/en/rumble-live-recorder/) |
| 俄語 / 全球 | **VK Video Live** | 不需要 | 支援* | [VK Video Live 指南（EN）](https://www.vodkeep.com/en/vk-video-live-recorder/) |
| 俄語 / 全球 | **Rutube** | 不需要 | 支援* | [Rutube 指南（EN）](https://www.vodkeep.com/en/rutube-live-recorder/) |

*\*開啟彈幕錄製且直播可取得聊天訊息時會匯出獨立 `.ass` 字幕。**BIGO Live** 與 **Instagram Live** 須先完成瀏覽器登入同步才能開始監測或錄影（過期請重新同步）。*

## 免費方案與使用邊界

- **免費方案：** 涵蓋全部 18 個平台，無錄影時長上限與浮水印，但**同時最多監測或錄製 1 個頻道（等待開台亦計入名額）**。
- **關閉視窗 vs 結束程式：** 關閉視窗會隱藏至背景繼續任務，完全結束程式會停止所有任務。
- **休眠與重新開機：** 電腦休眠期間會漏錄，喚醒後僅在直播仍進行且成功重連時繼續。**Microsoft Store Windows 版**如需開機後自動恢復監測，須**同時**在 Windows `設定 → 應用程式 → 啟動` 開啟自啟，並於 VodKeep 設定開啟 **「啟動時自動開始錄製」**。
- **僅支援即時直播：** 無法事後下載已結束、設為不公開或已刪除的回放。

## 免費線上工具與開源專案

- **Twitch（圖奇）聊天室擷取與紀錄下載（免安裝·免費）／MIT CLI：** [vodkeep.com/zh-tw/tools/twitch-chat-downloader](https://www.vodkeep.com/zh-tw/tools/twitch-chat-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) · [vodkeep/twitch-chat-downloader](https://github.com/vodkeep/twitch-chat-downloader) — 在瀏覽器直接匯出公開 VOD 與剪輯片段的彩色 `.ass`、`.srt`、`.txt` 或 `.json` 聊天室紀錄。

## 回報與支援

[GitHub Issues](https://github.com/vodkeep/vodkeep/issues) 或來信 [support@vodkeep.com](mailto:support@vodkeep.com)。
