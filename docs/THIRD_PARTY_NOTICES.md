# Third-Party Licenses — HexPlayer Lite

HexPlayer Lite is built with open-source software. Each component below
remains under its own license; this file is an attribution summary, and
the license texts at the linked projects govern.

## Main components

| Component | Used for | License |
|---|---|---|
| [Tauri](https://tauri.app) | App framework (Rust + WebView2) | MIT OR Apache-2.0 |
| [hls.js](https://github.com/video-dev/hls.js) | HLS playback | Apache-2.0 |
| [Shaka Player](https://github.com/shaka-project/shaka-player) | MPEG-DASH + DRM playback | Apache-2.0 |
| [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) | Web rendering runtime (part of Windows) | Microsoft terms |
| [Inter](https://rsms.me/inter/) | UI font | SIL Open Font License 1.1 |

## Rust libraries (selection)

| Crate | License |
|---|---|
| tokio, axum, reqwest, serde, serde_json, url, bytes, futures-util, tokio-stream, lru, hex, sha2, md5 | MIT OR Apache-2.0 |
| encoding_rs | MIT OR Apache-2.0 |
| chardetng | Apache-2.0 OR MIT |
| flate2, zip, quick-xml | MIT OR Apache-2.0 |
| windows (windows-rs) | MIT OR Apache-2.0 |
| getrandom | MIT OR Apache-2.0 |

The full dependency tree consists of additional crates under similar
permissive licenses (MIT / Apache-2.0 / BSD / Unicode), as declared on
[crates.io](https://crates.io).

## Optional downloads

When you choose to use the compatibility feature, the App can download
[FFmpeg](https://ffmpeg.org) (LGPL build) from its official source.
FFmpeg is not bundled with HexPlayer Lite and is governed by its own
license.

## License texts

- MIT: https://opensource.org/license/mit
- Apache-2.0: https://www.apache.org/licenses/LICENSE-2.0
- SIL Open Font License 1.1: https://openfontlicense.org

If you believe an attribution is missing or incorrect, please
[open an issue](../../../issues).
