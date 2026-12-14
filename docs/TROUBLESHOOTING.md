# Troubleshooting

## Windows SmartScreen blocks the installer

Click **More info → Run anyway**. The installer is not code-signed
yet, so Windows shows this caution for a new publisher. Only download
HexPlayer Lite from the official
[Releases](https://github.com/hexvai/HexPlayer-Lite/releases) page.

## The app does not start

- Confirm you are on 64-bit Windows 10 or 11.
- Very old processors without SSE4.2 (before ~2011) cannot run the app.
- Restart Windows and try again; if it still fails, reinstall the
  [latest release](https://github.com/hexvai/HexPlayer-Lite/releases/latest).

## A playlist loads but channels do not play

- The stream may be offline, expired or geo-blocked at the provider.
- Some providers require a specific User-Agent, Referer or Cookie —
  check the values your provider gave you in the playlist or
  Play Stream settings.
- Try another channel from the same playlist to see whether the whole
  playlist or a single channel is affected.

## Buffering or stuttering

- Check your internet speed; HD/4K streams need a stable connection.
- Try a lower-quality version of the channel if the playlist offers one.
- Close other apps using bandwidth or CPU.

## Audio plays but there is no video (or the reverse)

The stream may use a codec Windows cannot decode in the app. A known
limit: raw `.ts` streams whose only audio is AC-3 do not play yet.

## Subtitles do not appear

- Make sure the subtitle file sits next to the video with the same
  name, or load it from the player's subtitle menu.
- Adjust subtitle delay with `,` and `.` if timing is off.

## Still stuck?

See [Support](SUPPORT.md) for how to report a problem. Never post
your playlist URL, username, password or MAC address publicly.
