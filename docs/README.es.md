# VodKeep（Español）

[English](../README.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **Español**

Aplicación de escritorio para **Mac y Windows** (`v1.0.7`) diseñada para **grabar directos y transmisiones en vivo automáticamente** en calidad original (empaquetado en `.mp4` sin re-codificación) con chat en vivo en un archivo `.ass` separado.

![Vista previa ilustrativa de VodKeep para macOS y Windows](../assets/vodkeep-desktop-preview.png)

## Descargas y enlaces oficiales

| Destino | Enlace |
| --- | --- |
| **macOS (Apple Silicon)** | [Descargar `.dmg` (arm64)](https://api.vodkeep.com/api/download/vodkeep?platform=mac_arm) |
| **macOS (Intel)** | [Descargar `.dmg` (x64)](https://api.vodkeep.com/api/download/vodkeep?platform=mac_x64) |
| **macOS (Homebrew)** | `brew install --cask vodkeep/tap/vodkeep` |
| **Windows 10/11** | [Microsoft Store (`9N94943B40QG`)](https://apps.microsoft.com/detail/9N94943B40QG?cid=vodkeep_github) |
| **Extensión Chrome** | [VodKeep Companion — Chrome Web Store](https://chromewebstore.google.com/detail/cdaoknegpnfajbpcioekdcmmgfemahgg) |
| **Extensión Edge** | [VodKeep Companion — Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/enmkdfiagcgdkhhhplimihiiobjcmegi) |
| **Sitio web oficial** | [vodkeep.com/es/](https://www.vodkeep.com/es/) |
| **Recorrido de 30s** | [Ver recorrido guiado en YouTube](https://youtu.be/SV2ZKFg8g9o) |
| **Soporte y canales** | [YouTube `@vodkeep`](https://www.youtube.com/@vodkeep) · [X `@vodkeep`](https://x.com/vodkeep) · [Issues](https://github.com/vodkeep/vodkeep/issues) |

## Características principales

- **Sin instalar FFmpeg ni Python manualmente** — Si faltan componentes en el primer inicio, VodKeep los descarga automáticamente.
- **App nativa para Mac y Windows** — Sin línea de comandos ni captura de pantalla del navegador.
- **MP4 original + chat `.ass` independiente** — El chat se guarda aparte cuando la opción está activada y la emisión lo ofrece (activable en VLC o IINA).
- **Sincronización de sesión sin introducir contraseñas** — Inicia sesión en Chrome o Edge y sincroniza mediante VodKeep Companion (vuelve a sincronizar cuando caduque la sesión).
- **Protección de disco lleno (`v1.0.7`)** — Detiene la grabación de forma segura y avisa cuando falta espacio en disco, evitando archivos dañados.

## Plataformas compatibles (18)

| Región | Plataforma | Sincronización de sesión | Chat (`.ass`) | Guía |
| --- | --- | :---: | :---: | --- |
| Global | **YouTube Live** | Opcional | Sí* | [Grabar YouTube Live](https://www.vodkeep.com/es/youtube-live-recorder/) |
| Global | **TikTok Live** | Opcional | Sí* | [Grabar TikTok Live](https://www.vodkeep.com/es/tiktok-live-recorder/) |
| Global | **Kick** | No requerida | Sí* | [Grabar Kick](https://www.vodkeep.com/es/kick-live-recorder/) |
| Global | **Twitch** | Opcional | Sí* | [Grabar Twitch](https://www.vodkeep.com/es/twitch-recorder/) |
| Global | **Instagram Live** | **Requerida** | Sí* | [Grabar Instagram Live](https://www.vodkeep.com/es/instagram-live-recorder/) |
| Global | **BIGO Live** | **Requerida** | Sí* | [Grabar BIGO Live](https://www.vodkeep.com/es/bigo-live-recorder/) |
| Corea | **CHZZK** | Opcional | Sí* | [Grabar CHZZK](https://www.vodkeep.com/es/chzzk-recorder/) |
| Corea | **SOOP** | Opcional | Sí* | [Grabar SOOP](https://www.vodkeep.com/es/soop-recorder/) |
| Corea | **PandaLive** | Opcional | Sí* | [Grabar PandaLive](https://www.vodkeep.com/es/pandalive-recorder/) |
| Japón | **TwitCasting** | No requerida | Sí* | [Grabar TwitCasting](https://www.vodkeep.com/es/twitcasting-recorder/) |
| Japón | **Niconico Live** | No requerida | Sí* | [Grabar Niconico](https://www.vodkeep.com/es/nicolive-recorder/) |
| Japón | **SHOWROOM** | No requerida | Sí* | [Grabar SHOWROOM](https://www.vodkeep.com/es/showroom-recorder/) |
| Japón | **MixChannel** | No requerida | Sí* | [Grabar MixChannel](https://www.vodkeep.com/es/mixch-recorder/) |
| Japón | **Whowatch** | No requerida | Sí* | [Grabar Whowatch](https://www.vodkeep.com/es/whowatch-recorder/) |
| Japón / TW | **17LIVE** | No requerida | Sí* | [Grabar 17LIVE](https://www.vodkeep.com/es/17live-recorder/) |
| Global | **Rumble** | No requerida | Sí* | [Rumble (guía EN)](https://www.vodkeep.com/en/rumble-live-recorder/) |
| RU / Global | **VK Video Live** | No requerida | Sí* | [VK Video Live (guía EN)](https://www.vodkeep.com/en/vk-video-live-recorder/) |
| RU / Global | **Rutube** | No requerida | Sí* | [Rutube (guía EN)](https://www.vodkeep.com/en/rutube-live-recorder/) |

*\*El chat se exporta como subtítulo `.ass` independiente cuando está activado y disponible en la emisión. En **BIGO Live** e **Instagram Live** es obligatorio sincronizar la sesión del navegador antes de vigilar o grabar (vuelve a sincronizar si caduca).*

## Plan gratuito y límites claros

- **Plan gratuito:** Incluye las 18 plataformas sin límite de duración ni marcas de agua, con un máximo de **1 canal monitorizado o grabándose a la vez (incluido en espera)**.
- **Cerrar ventana vs salir:** Cerrar la ventana mantiene VodKeep en segundo plano; salir completamente de la app detiene las tareas.
- **Suspensión y reinicio:** Durante la suspensión se pierde ese tramo y solo continúa al despertar si el directo sigue activo y logra reconectarse. En la **versión de Microsoft Store para Windows**, para reanudar tras reiniciar debes activar VodKeep en `Configuración de Windows → Aplicaciones → Inicio` y activar **«Iniciar grabación al abrir»** dentro de VodKeep.
- **Solo emisiones en vivo:** No puede recuperar directos ya terminados, privados o eliminados.

## Herramientas online gratuitas y código abierto

- **Descargador de chat de Twitch online (gratis y sin instalación) / CLI MIT:** [vodkeep.com/es/tools/twitch-chat-downloader](https://www.vodkeep.com/es/tools/twitch-chat-downloader/?utm_source=github&utm_medium=readme&utm_campaign=vodkeep_repo_crosslink) · [vodkeep/twitch-chat-downloader](https://github.com/vodkeep/twitch-chat-downloader) — descarga el chat de VODs y clips públicos de Twitch en `.ass` en color, `.srt`, `.txt` o `.json`.

## Soporte

Abre un reporte en [GitHub Issues](https://github.com/vodkeep/vodkeep/issues) o escribe a [support@vodkeep.com](mailto:support@vodkeep.com).
