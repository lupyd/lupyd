# Lupyd

A workspace for teams and private groups: channels, voice and video calls with screen sharing, files, direct messages, and roles you define yourself. Messages and files are end-to-end encrypted, with the keys kept on your devices.

[**Try it in your browser**](https://app.lupyd.com/?ref=github) · [Download](https://www.lupyd.com/download/) · [Docs](https://docs.lupyd.com) · [Changelog](CHANGELOG.md) · [Report a bug](https://github.com/lupyd/lupyd-issues/issues)

![A Lupyd group with several channels](https://www.lupyd.com/static/screenshots/desktop/group-channel.webp)

## Get it

| Platform | Where |
|---|---|
| Browser | [app.lupyd.com](https://app.lupyd.com/?ref=github), nothing to install |
| Linux | AppImage from the [latest release](https://github.com/lupyd/lupyd/releases/latest) |
| Windows | [Microsoft Store](https://apps.microsoft.com/store/detail/9N8BLBF28C3M) |
| macOS | [lupyd.com/download](https://www.lupyd.com/download/) |
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.lupyd.client) |
| iOS | [Public beta on TestFlight](https://testflight.apple.com/join/2tfSzfTj) |

To run the AppImage:

```bash
chmod +x Lupyd_linux_x86-64.AppImage
./Lupyd_linux_x86-64.AppImage
```

## What's encrypted

- **Direct messages:** end-to-end, with the Signal Protocol.
- **Groups and channels:** end-to-end, with MLS ([RFC 9420](https://datatracker.ietf.org/doc/html/rfc9420)).
- **Files and backups:** encrypted with AES on your device.
- **Calls:** one-to-one calls are encrypted between the two devices. End-to-end encryption for group calls is in progress.
- **Search:** runs on your device, so what you look for never leaves it.

## About this repository

It holds the desktop releases and their notes. The apps' source isn't published, but the library that encrypts group messages is: [firefly](https://github.com/lupyd/firefly) (Rust, MIT).

## For teams

The first 100 teams to create a workspace get the Pro plan at no cost for a year. [How to claim it](https://www.lupyd.com/founding-teams/).

Questions: contact@lupyd.com
