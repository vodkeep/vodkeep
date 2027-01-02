# VodKeep（한국어）

[English](../README.md) | [日本語](README.ja.md) | **한국어** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md)

복잡한 파이썬 스크립트나 명령어 없이 사용하는 **Mac · Windows용 라이브 방송 자동 녹화 프로그램**(`v1.0.7`). 방송 시작을 백그라운드에서 감지해 원본 화질 `.mp4` 영상과 별도의 `.ass` 채팅 자막 파일을 내 PC에 저장합니다.

![VodKeep 데스크톱 UI 미리보기 (macOS / Windows)](../assets/vodkeep-desktop-preview.png)

## 다운로드 및 공식 링크

| 항목 | 링크 |
| --- | --- |
| **macOS (Apple Silicon)** | [`.dmg` 다운로드 (arm64)](https://api.vodkeep.com/api/download/vodkeep?platform=mac_arm) |
| **macOS (Intel)** | [`.dmg` 다운로드 (x64)](https://api.vodkeep.com/api/download/vodkeep?platform=mac_x64) |
| **macOS (Homebrew)** | `brew install --cask vodkeep/tap/vodkeep` |
| **Windows 10/11** | [Microsoft Store (`9N94943B40QG`)](https://apps.microsoft.com/detail/9N94943B40QG?cid=vodkeep_github) |
| **Chrome 확장 프로그램** | [VodKeep Companion — Chrome 웹 스토어](https://chromewebstore.google.com/detail/cdaoknegpnfajbpcioekdcmmgfemahgg) |
| **Edge 확장 프로그램** | [VodKeep Companion — Edge 추가 기능](https://microsoftedge.microsoft.com/addons/detail/enmkdfiagcgdkhhhplimihiiobjcmegi) |
| **공식 웹사이트** | [vodkeep.com/ko/](https://www.vodkeep.com/ko/) |
| **30초 사용 데모** | [YouTube에서 사용 데모 보기](https://youtu.be/0GstN9Twdko) |
| **문의 및 채널** | [YouTube `@vodkeep`](https://www.youtube.com/@vodkeep) · [X `@vodkeep`](https://x.com/vodkeep) · [Issues](https://github.com/vodkeep/vodkeep/issues) |

## 주요 특징

- **FFmpeg · Python 수동 설치 불필요** — 첫 실행 시 필요한 구성 요소가 없으면 자동으로 다운로드합니다.
- **Mac(Apple Silicon / Intel) · Windows 네이티브 앱** — 터미널 설정이나 화면 캡처 없이 백그라운드에서 자동 감지합니다.
- **원본 MP4 + 분리된 `.ass` 채팅** — 재인코딩 없이 MP4로 저장하며, 채팅 녹화를 켜고 방송에서 채팅을 받아올 수 있는 경우 `.ass` 자막으로 별도 저장합니다.
- **비밀번호 입력 없는 브라우저 세션 동기화** — Chrome / Edge에서 로그인한 뒤 VodKeep Companion 확장으로 내 PC에서 동기화합니다(세션 만료 시 다시 동기화).
- **디스크 용량 부족 보호 (`v1.0.7`)** — 저장 공간이 부족해지면 녹화를 자동으로 중단하고 알려 장시간 녹화 시 파일 손상 위험을 줄입니다.

## 지원 플랫폼 (총 18개)

| 지역 | 플랫폼 | 로그인 동기화 | 채팅 (`.ass`) | 플랫폼 가이드 |
| --- | --- | :---: | :---: | --- |
| 한국 | **CHZZK (치지직)** | 선택 | 지원* | [치지직 자동 녹화](https://www.vodkeep.com/ko/chzzk-recorder/) |
| 한국 | **SOOP (숲)** | 선택 | 지원* | [숲(SOOP) 녹화](https://www.vodkeep.com/ko/soop-recorder/) |
| 한국 | **PandaLive (팬더티비)** | 선택 | 지원* | [팬더티비 자동 녹화](https://www.vodkeep.com/ko/pandalive-recorder/) |
| 글로벌 | **YouTube Live** | 선택 | 지원* | [유튜브 라이브 녹화](https://www.vodkeep.com/ko/youtube-live-recorder/) |
| 글로벌 | **Twitch** | 선택 | 지원* | [트위치 녹화](https://www.vodkeep.com/ko/twitch-recorder/) |
| 글로벌 | **TikTok Live** | 선택 | 지원* | [틱톡 라이브 녹화](https://www.vodkeep.com/ko/tiktok-live-recorder/) |
| 글로벌 | **Instagram Live** | **필수** | 지원* | [인스타 라이브 녹화](https://www.vodkeep.com/ko/instagram-live-recorder/) |
| 글로벌 | **Kick** | 불필요 | 지원* | [Kick 녹화](https://www.vodkeep.com/ko/kick-live-recorder/) |
| 글로벌 | **BIGO Live** | **필수** | 지원* | [BIGO Live 녹화](https://www.vodkeep.com/ko/bigo-live-recorder/) |
| 일본 | **TwitCasting** | 불필요 | 지원* | [TwitCasting 녹화](https://www.vodkeep.com/ko/twitcasting-recorder/) |
| 일본 | **SHOWROOM** | 불필요 | 지원* | [SHOWROOM 녹화](https://www.vodkeep.com/ko/showroom-recorder/) |
| 일본 | **Niconico Live** | 불필요 | 지원* | [Niconico 녹화](https://www.vodkeep.com/ko/nicolive-recorder/) |
| 일본 | **MixChannel** | 불필요 | 지원* | [MixChannel 녹화](https://www.vodkeep.com/ko/mixch-recorder/) |
| 일본 | **Whowatch** | 불필요 | 지원* | [Whowatch 녹화](https://www.vodkeep.com/ko/whowatch-recorder/) |
| 일본 / 대만 | **17LIVE** | 불필요 | 지원* | [17LIVE 녹화](https://www.vodkeep.com/ko/17live-recorder/) |
| 글로벌 | **Rumble** | 불필요 | 지원* | [Rumble 가이드 (EN)](https://www.vodkeep.com/en/rumble-live-recorder/) |
| RU / 글로벌 | **VK Video Live** | 불필요 | 지원* | [VK Video Live 가이드 (EN)](https://www.vodkeep.com/en/vk-video-live-recorder/) |
| RU / 글로벌 | **Rutube** | 불필요 | 지원* | [Rutube 가이드 (EN)](https://www.vodkeep.com/en/rutube-live-recorder/) |

*\*채팅 녹화 옵션을 켜고 방송에서 채팅을 가져올 수 있을 때 별도 `.ass` 파일로 저장됩니다. **BIGO Live**와 **Instagram Live**는 모니터링·녹화 전에 브라우저 세션 동기화가 필수입니다(만료 시 재동기화).*

## 무료 플랜 및 알아 둘 사항

- **무료 플랜:** 18개 플랫폼 모두 시간 제한·워터마크 없이 사용 가능하며, **대기 중인 채널을 포함해 동시에 1개 채널**까지 모니터링·녹화할 수 있습니다.
- **창 닫기 vs 종료:** 창을 닫으면 백그라운드에서 계속 동작하지만, 앱을 완전히 종료하면 작업이 멈춥니다.
- **절전 · 재부팅:** PC가 절전 모드인 동안은 녹화가 누락되며, 깨어난 뒤 방송이 진행 중이고 재연결될 때만 이어집니다. **Microsoft Store Windows 버전**에서 재부팅 후 자동으로 모니터링을 재개하려면 Windows `설정 → 앱 → 시작프로그램`과 VodKeep 설정의 **「실행 시 녹화 자동 시작」**을 모두 켜야 합니다.
- **실시간 방송만 지원:** 이미 종료되었거나 비공개·삭제된 다시보기는 소급 저장할 수 없습니다.

## 무료 온라인 도구 및 오픈소스

- **트위치 채팅 기록·로그 다운로드 (설치 없음·무료) / MIT CLI:** [vodkeep.com/ko/tools/twitch-chat-downloader](https://www.vodkeep.com/ko/tools/twitch-chat-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) · [vodkeep/twitch-chat-downloader](https://github.com/vodkeep/twitch-chat-downloader) — 공개 다시보기와 클립의 채팅을 색상 `.ass`, `.srt`, `.txt`, `.json`으로 저장할 수 있습니다.

## 문의 및 피드백

[GitHub Issues](https://github.com/vodkeep/vodkeep/issues) 또는 [support@vodkeep.com](mailto:support@vodkeep.com)으로 연락해 주세요.
