# Installation

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Operating system | Windows 10 (64-bit), modern 64-bit Linux, or macOS 11 | Windows 11 / current Linux / latest macOS |
| Processor | 64-bit with SSE4.2 (Intel/AMD from ~2011) | Modern dual-core or better |
| Memory | 2 GB RAM | 4 GB RAM or more |
| Disk space | 200 MB free | 1 GB free (logo and subtitle cache) |
| Graphics | DirectX 11 capable | Hardware H.264/HEVC decoding |
| Runtime | WebView2 on Windows (included); WebKitGTK on Linux; WKWebView on macOS | — |
| Internet | Required for streams and playlists | Broadband for HD/4K |

32-bit systems are not supported. Local files play fully offline.

## Install

1. Download your platform's installer from the
   [latest release](https://github.com/hexvai/HexPlayer-Lite/releases/latest):
   Windows setup `.exe`, Linux `.AppImage`/`.deb`, or macOS universal `.dmg`.
2. Run the installer. Administrator rights are not required; the app
   installs for your user account.
3. If Windows SmartScreen shows **"Windows protected your PC"**, click
   **More info → Run anyway**. This appears because the installer is
   not code-signed yet.
4. Launch **HexPlayer** from the Start menu or desktop shortcut.

### Linux

- **AppImage:** `chmod +x HexPlayer_*.AppImage`, then run it.
- **Debian/Ubuntu:** install the `.deb` with your package manager.
- FFmpeg compatibility feature: `sudo apt install ffmpeg`.

### macOS

Open the DMG and drag **HexPlayer** to Applications. The app is not
notarized yet, so Gatekeeper warns on first launch: right-click the
app → **Open** → **Open**. FFmpeg compatibility: `brew install ffmpeg`.

## Update

Open **Settings → Check for updates** inside the app, or install the
newest release over the existing one. Playlists and settings are kept.

## Uninstall

Open Windows **Settings → Apps → HexPlayer → Uninstall**. To remove
your playlists and settings as well, delete the app's data folder in
your user profile afterwards.

## Problems?

See [Troubleshooting](TROUBLESHOOTING.md).
