# VodKeep

**English** | [日本語](docs/README.ja.md) | [한국어](docs/README.ko.md) | [简体中文](docs/README.zh-CN.md) | [繁體中文](docs/README.zh-TW.md) | [Español](docs/README.es.md)

A **macOS & Windows desktop live stream recorder** (`v1.0.7`) with Chrome & Edge companion extensions. Monitor channels in the background, save source-quality video remuxed to `.mp4` without re-encoding, and export live chat as a separate, toggleable `.ass` subtitle file.

![VodKeep desktop preview for macOS and Windows](assets/vodkeep-desktop-preview.png)

## Downloads & Official Links

| Target | Link |
| --- | --- |
| **macOS (Apple Silicon)** | [Download `.dmg` (arm64)](https://api.vodkeep.com/api/download/vodkeep?platform=mac_arm) |
| **macOS (Intel)** | [Download `.dmg` (x64)](https://api.vodkeep.com/api/download/vodkeep?platform=mac_x64) |
| **macOS (Homebrew)** | `brew install --cask vodkeep/tap/vodkeep` |
| **Windows 10/11** | [Microsoft Store (`9N94943B40QG`)](https://apps.microsoft.com/detail/9N94943B40QG?cid=vodkeep_github) |
| **Chrome Extension** | [VodKeep Companion — Chrome Web Store](https://chromewebstore.google.com/detail/cdaoknegpnfajbpcioekdcmmgfemahgg) |
| **Edge Extension** | [VodKeep Companion — Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/enmkdfiagcgdkhhhplimihiiobjcmegi) |
| **Official Website** | [vodkeep.com/en/](https://www.vodkeep.com/en/) |
| **30s Walkthrough** | [Watch product walkthrough on YouTube](https://youtu.be/jibcHfK7YVQ) |
| **Updates & Support** | [YouTube `@vodkeep`](https://www.youtube.com/@vodkeep) · [X `@vodkeep`](https://x.com/vodkeep) · [Issues](https://github.com/vodkeep/vodkeep/issues) |

## Desktop GUI vs CLI Scripts

Many live stream recorders on GitHub require Python, Docker, manual FFmpeg setup, or copying cookies from DevTools. VodKeep is built for viewers and clippers who prefer a native desktop app:

- **No manual FFmpeg or Python setup** — If required components are missing on first launch, VodKeep downloads them automatically.
- **Native macOS & Windows app** — Runs directly on Apple Silicon Macs, Intel Macs, and Windows 10/11 without terminal windows or screen recording.
- **1-click browser session sync** — Sign in inside Chrome or Edge and sync via VodKeep Companion without typing platform passwords into the desktop app (re-sync if a session expires).
- **Local `.mp4` + separate `.ass` chat** — Streams save directly to your chosen folder without cloud expiration; live chat saves separately when enabled and available, so you can toggle it in VLC, IINA, or mpv.
- **Disk-full protection (`v1.0.7`)** — Automatically stops recording and notifies you cleanly when disk space runs low, reducing corrupted files during long captures.

Looking for a local-first comparison? See [VodKeep vs StreamRecorder.io](https://www.vodkeep.com/en/alternatives/streamrecorder/) and [VodKeep vs Streamlink / yt-dlp](https://www.vodkeep.com/en/alternatives/streamlink-gui/).

## Supported Platforms (18)

| Region | Platform | Browser Login Sync | Live Chat (`.ass`) | Platform Guide |
| --- | --- | :---: | :---: | --- |
| Global | **Twitch** | Optional | Yes* | [Twitch Recorder](https://www.vodkeep.com/en/twitch-recorder/) |
| Global | **YouTube Live** | Optional | Yes* | [YouTube Live Recorder](https://www.vodkeep.com/en/youtube-live-recorder/) |
| Global | **TikTok Live** | Optional | Yes* | [TikTok Live Recorder](https://www.vodkeep.com/en/tiktok-live-recorder/) |
| Global | **Instagram Live** | **Required** | Yes* | [Instagram Live Recorder](https://www.vodkeep.com/en/instagram-live-recorder/) |
| Global | **Kick** | Not required | Yes* | [Kick Live Recorder](https://www.vodkeep.com/en/kick-live-recorder/) |
| Global | **BIGO Live** | **Required** | Yes* | [BIGO Live Recorder](https://www.vodkeep.com/en/bigo-live-recorder/) |
| Korea | **CHZZK** | Optional | Yes* | [CHZZK Recorder](https://www.vodkeep.com/en/chzzk-recorder/) |
| Korea | **SOOP** | Optional | Yes* | [SOOP Recorder](https://www.vodkeep.com/en/soop-recorder/) |
| Korea | **PandaLive** | Optional | Yes* | [PandaLive Recorder](https://www.vodkeep.com/en/pandalive-recorder/) |
| Japan | **TwitCasting** | Not required | Yes* | [TwitCasting Recorder](https://www.vodkeep.com/en/twitcasting-recorder/) |
| Japan | **SHOWROOM** | Not required | Yes* | [SHOWROOM Recorder](https://www.vodkeep.com/en/showroom-recorder/) |
| Japan | **Niconico Live** | Not required | Yes* | [Niconico Live Recorder](https://www.vodkeep.com/en/nicolive-recorder/) |
| Japan | **MixChannel** | Not required | Yes* | [MixChannel Recorder](https://www.vodkeep.com/en/mixch-recorder/) |
| Japan | **Whowatch** | Not required | Yes* | [Whowatch Recorder](https://www.vodkeep.com/en/whowatch-recorder/) |
| Japan / TW | **17LIVE** | Not required | Yes* | [17LIVE Recorder](https://www.vodkeep.com/en/17live-recorder/) |
| Global | **Rumble** | Not required | Yes* | [Rumble Live Recorder](https://www.vodkeep.com/en/rumble-live-recorder/) |
| RU / Global | **VK Video Live** | Not required | Yes* | [VK Video Live Recorder](https://www.vodkeep.com/en/vk-video-live-recorder/) |
| RU / Global | **Rutube** | Not required | Yes* | [Rutube Live Recorder](https://www.vodkeep.com/en/rutube-live-recorder/) |

*\*Live chat saves as a separate `.ass` file when chat recording is enabled and the broadcast exposes chat messages. For **BIGO Live** and **Instagram Live**, you must sign in via Chrome/Edge and sync with VodKeep Companion before monitoring or recording can start (re-sync whenever your session expires).*

## Free Plan & Clear Boundaries

- **Free plan:** Covers all 18 platforms with no recording duration cap and no watermarks, limited to **1 monitored or recording room at a time** (rooms waiting to go live count toward this slot). Upgrade to Pro only if you need multi-room monitoring/recording.
- **Close window vs quit:** Closing the window hides VodKeep to the background so tasks continue; quitting the app stops tasks.
- **Sleep & reboot:** Recording misses time while your computer sleeps and resumes only if the stream is still live and reconnects. For the **Microsoft Store Windows build**, resuming monitoring after a reboot requires enabling **both** VodKeep in `Windows Settings → Apps → Startup` **and** **"Auto-Start Tasks on Launch"** inside VodKeep Settings.
- **Live broadcasts only:** VodKeep records active live streams; it cannot recover broadcasts that have already ended, been made private, or been deleted.

## Free Online Tools & Open-Source Extensions

- **Kick VOD & Clip Downloader (Online Web Tool, No Install):** [vodkeep.com/en/tools/kick-vod-downloader](https://www.vodkeep.com/en/tools/kick-vod-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) — download public Kick VODs and clips up to `1080p60` MP4 with range trimming and zero watermarks.
- **VOD Downloader for Kick (Open-Source Extension, MIT):** [vodkeep/kick-vod-downloader](https://github.com/vodkeep/kick-vod-downloader) · [Microsoft Edge Add-ons (`v0.2.0`)](https://microsoftedge.microsoft.com/addons/detail/gakkfjicbecealonpnjlnefdofadjcjn) — 1-click local browser downloader with zero backend.
- **Twitch Chat Downloader (Online Tool & MIT CLI/Library):** [vodkeep.com/en/tools/twitch-chat-downloader](https://www.vodkeep.com/en/tools/twitch-chat-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) · [vodkeep/twitch-chat-downloader](https://github.com/vodkeep/twitch-chat-downloader) — zero-dependency browser tool & CLI to export public Twitch VOD/Clip chat as colored `.ass`, merged `.srt`, `.txt`, or `.json`.

## Feedback & Support

Open an issue in [GitHub Issues](https://github.com/vodkeep/vodkeep/issues) or email [support@vodkeep.com](mailto:support@vodkeep.com).
