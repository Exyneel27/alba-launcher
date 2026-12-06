<p align="center"><img src="assets/icon.svg" width="96" height="96" alt="Alba"></p>

<h1 align="center">Alba Launcher</h1>

<p align="center">
A calm Android home screen, built for your thumb.<br>
<a href="https://exyneel27.github.io/alba-launcher/en/"><strong>Website</strong></a> · <a href="https://exyneel27.github.io/alba-launcher/">Version française</a>
</p>

<p align="center"><img src="assets/demo.gif" width="280" alt="Demo: home screen, slide and release on Camera, Focus mode with a timer, app drawer, Quick Search calculating 12*8+4 = 100"></p>

- 8 essential apps anchored at the bottom, within thumb's reach, with a slide-and-release gesture for their shortcuts.
- Slide up: app drawer with an A–Z rail. Slide down: Quick Search, keyboard ready, with a live calculator.
- A Focus mode designed for ADHD: one task on screen, a visual timer, calmer colours, distracting apps step back.
- No ads, no trackers, no Internet access.

## Download

[**Alba 1.2** (APK, Android 12 to 17, 3.8 MB)](https://github.com/Exyneel27/alba-launcher/releases/tag/v1.2)

| | SHA-256 |
|---|---|
| `alba-launcher-1.2.apk` | `156d2625c0a04a8e5fcb1c2465c56f28f2c0bff8586635d3217f382bd9778514` |
| Signing certificate | `231d8ac99eb3aec0142dcd91ceb78961838c223e3b8d42a7b788b185903187c8` |

```sh
sha256sum alba-launcher-1.2.apk
apksigner verify --print-certs alba-launcher-1.2.apk
aapt2 dump permissions alba-launcher-1.2.apk
```

Alba doesn't check for updates itself, since it has no Internet access. Check the [Releases](https://github.com/Exyneel27/alba-launcher/releases) page from time to time, or let [Obtainium](https://github.com/ImranR98/Obtainium) track new versions.

## Transparency

- **No `INTERNET` permission**: Android blocks all network access for Alba. Requested permissions: `READ_CONTACTS` (contact search, if you turn it on), `POST_NOTIFICATIONS` (timer end, intention reminder), `SCHEDULE_EXACT_ALARM` (on-time timer).
- **Private source code**, to prevent copies republished with ads or trackers. Permissions and signature can be checked straight from the APK.
- **Installing**: if Google Play Protect shows a warning, tap “More details”, then “Install anyway”.

A problem or an idea? [Open an issue](https://github.com/Exyneel27/alba-launcher/issues).
