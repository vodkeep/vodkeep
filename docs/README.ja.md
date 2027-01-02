# VodKeep（日本語）

[English](../README.md) | **日本語** | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md)

**Mac・Windows 両対応のライブ配信自動録画ソフト**（`v1.0.7`）。配信者URLを登録しておくだけでバックグラウンド待機し、映像は再エンコードなしの `.mp4`、コメントは別ファイルの `.ass` 字幕としてローカルに保存します。

![VodKeep デスクトップUIイメージ（macOS / Windows）](../assets/vodkeep-desktop-preview.png)

## ダウンロード・公式リンク

| 対象 | リンク |
| --- | --- |
| **macOS（Apple Silicon）** | [`.dmg` をダウンロード（arm64）](https://api.vodkeep.com/api/download/vodkeep?platform=mac_arm) |
| **macOS（Intel）** | [`.dmg` をダウンロード（x64）](https://api.vodkeep.com/api/download/vodkeep?platform=mac_x64) |
| **macOS（Homebrew）** | `brew install --cask vodkeep/tap/vodkeep` |
| **Windows 10/11** | [Microsoft Store（`9N94943B40QG`）](https://apps.microsoft.com/detail/9N94943B40QG?cid=vodkeep_github) |
| **Chrome 拡張機能** | [VodKeep Companion — Chrome ウェブストア](https://chromewebstore.google.com/detail/cdaoknegpnfajbpcioekdcmmgfemahgg) |
| **Edge 拡張機能** | [VodKeep Companion — Edge アドオン](https://microsoftedge.microsoft.com/addons/detail/enmkdfiagcgdkhhhplimihiiobjcmegi) |
| **公式サイト** | [vodkeep.com/ja/](https://www.vodkeep.com/ja/) |
| **30秒の操作デモ** | [YouTube で操作デモを見る](https://youtu.be/WOZjulTuzkA) |
| **サポート・要望** | [YouTube `@vodkeep`](https://www.youtube.com/@vodkeep) · [X `@vodkeep`](https://x.com/vodkeep) · [Issues](https://github.com/vodkeep/vodkeep/issues) |

## 主な特徴（コマンド操作不要）

- **Mac（Apple Silicon / Intel）と Windows の両方に対応** — Windows専用の従来ツール（録画君・とるキャス等）が使えない Mac 環境でもそのまま動作します。
- **FFmpeg・Python の手動インストール不要** — 初回起動時に必要なコンポーネントが不足している場合は自動でダウンロードされます。
- **画面録画ではないため、裏で自動待機できる** — ブラウザを開き続ける必要はなく、配信開始を検知して自動録画を始めます。
- **映像とコメントを分離保存** — 映像は元画質のまま `.mp4` にまとめ、コメントは設定を有効にして取得できる場合に別の `.ass` 字幕ファイルとして保存（VLC / IINA でオン・オフ可）。
- **ブラウザ拡張でログイン連携（パスワード入力不要）** — ログインが必要なプラットフォームでは、Chrome / Edge でログイン後に VodKeep Companion から本機内で同期できます（セッション期限切れ時は再同期が必要です）。
- **空き容量不足の自動停止保護（`v1.0.7`）** — 保存先のディスク容量が足りなくなると自動で録画を停止して通知し、長時間録画時のファイル破損リスクを抑えます。

## 対応サイト一覧（全18サイト）

| 地域 | サイト | ログイン同期 | コメント（`.ass`） | ガイドページ |
| --- | --- | :---: | :---: | --- |
| 日本 | **TwitCasting（ツイキャス）** | 不要 | 対応* | [ツイキャス自動録画](https://www.vodkeep.com/ja/twitcasting-recorder/) |
| 日本 | **Niconico Live（ニコ生）** | 不要 | 対応* | [ニコ生自動録画](https://www.vodkeep.com/ja/nicolive-recorder/) |
| 日本 | **SHOWROOM** | 不要 | 対応* | [SHOWROOM自動録画](https://www.vodkeep.com/ja/showroom-recorder/) |
| 日本 | **MixChannel（ミクチャ）** | 不要 | 対応* | [ミクチャ自動録画](https://www.vodkeep.com/ja/mixch-recorder/) |
| 日本 | **Whowatch（ふわっち）** | 不要 | 対応* | [ふわっち自動録画](https://www.vodkeep.com/ja/whowatch-recorder/) |
| 日本 / 台湾 | **17LIVE** | 不要 | 対応* | [17LIVE自動録画](https://www.vodkeep.com/ja/17live-recorder/) |
| グローバル | **YouTube Live** | 任意 | 対応* | [YouTube Live自動録画](https://www.vodkeep.com/ja/youtube-live-recorder/) |
| グローバル | **Twitch** | 任意 | 対応* | [Twitch自動録画](https://www.vodkeep.com/ja/twitch-recorder/) |
| グローバル | **TikTok Live** | 任意 | 対応* | [TikTok Live自動録画](https://www.vodkeep.com/ja/tiktok-live-recorder/) |
| グローバル | **Instagram Live** | **必須** | 対応* | [インスタライブ自動録画](https://www.vodkeep.com/ja/instagram-live-recorder/) |
| グローバル | **Kick** | 不要 | 対応* | [Kick自動録画](https://www.vodkeep.com/ja/kick-live-recorder/) |
| グローバル | **BIGO Live** | **必須** | 対応* | [BIGO Live自動録画](https://www.vodkeep.com/ja/bigo-live-recorder/) |
| 韓国 | **CHZZK** | 任意 | 対応* | [CHZZK自動録画](https://www.vodkeep.com/ja/chzzk-recorder/) |
| 韓国 | **SOOP** | 任意 | 対応* | [SOOP自動録画](https://www.vodkeep.com/ja/soop-recorder/) |
| 韓国 | **PandaLive** | 任意 | 対応* | [PandaLive自動録画](https://www.vodkeep.com/ja/pandalive-recorder/) |
| グローバル | **Rumble** | 不要 | 対応* | [Rumble（英語ガイド）](https://www.vodkeep.com/en/rumble-live-recorder/) |
| RU / グローバル | **VK Video Live** | 不要 | 対応* | [VK Video Live（英語ガイド）](https://www.vodkeep.com/en/vk-video-live-recorder/) |
| RU / グローバル | **Rutube** | 不要 | 対応* | [Rutube（英語ガイド）](https://www.vodkeep.com/en/rutube-live-recorder/) |

*\*コメント保存が有効で、配信からコメントを取得できる場合に別ファイルの `.ass` 字幕として保存されます。**BIGO Live** と **Instagram Live** は監視・録画を開始する前にブラウザログイン同期が必須です（期限切れ時は再同期してください）。*

## 無料プラン・仕様の境界

- **無料プラン：** 全18サイト対応・録画時間無制限・透かしなし。ただし**待機中を含め同時に1枠まで**監視・録画できます（複数枠を同時に扱う場合のみ Pro）。
- **ウィンドウを閉じる／終了：** ウィンドウを閉じるとバックグラウンドでタスクが継続しますが、アプリを完全に終了すると停止します。
- **スリープ・再起動：** PCのスリープ中は録画できません。復帰後は配信が続いており再接続できた場合のみ再開します。**Microsoft Store版（Windows）**でPC起動後に自動で監視を再開するには、Windowsの `設定 → アプリ → スタートアップ` に加えて、VodKeep内の **「起動時に録画を自動再開」** も有効にしてください。
- **配信中の公開ライブのみ対応：** 終了済み・非公開・削除済みのアーカイブ取得や、ツイキャスの合言葉などアクセス権のない配信の回避には対応していません。

## 無料オンラインツール・オープンソース

- **Twitch コメント保存・抽出ツール（インストール不要・無料）／MIT CLI:** [vodkeep.com/ja/tools/twitch-chat-downloader](https://www.vodkeep.com/ja/tools/twitch-chat-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) · [vodkeep/twitch-chat-downloader](https://github.com/vodkeep/twitch-chat-downloader) — 公開アーカイブや切り抜きクリップのコメントをニコニコ風 `.ass`・`.srt`・`.txt`・`.json` で保存できます。

## お問い合わせ・要望

[GitHub Issues](https://github.com/vodkeep/vodkeep/issues) または [support@vodkeep.com](mailto:support@vodkeep.com) までご連絡ください。
