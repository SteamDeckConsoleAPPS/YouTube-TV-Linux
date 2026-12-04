# YouTube TV for Linux

The original YouTube television interface in a fullscreen Linux host for console-style viewing.

**Working preview.** Original guest browsing, onscreen Search and public-video playback have been exercised in Linux research trials. Packaging and physical handheld checks are tracked separately.

[Ελληνικά](README.el.md) · [All apps](https://github.com/SteamDeckConsoleAPPS) · [Releases](https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux/releases)

<!-- release-status:start -->
**AppImage:** [Download 0.1.0-preview.1](https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux/releases/tag/v0.1.0-preview.1) for Linux x86_64. The release includes the image, build information, runtime-source material and SHA-256 checksums. Package checks passed; physical Steam Deck playback remains a separate test.
<!-- release-status:end -->

## Features

- Original remote TV interface, service menus and search.
- Private application profile; sign-in stays on the provider’s screens.
- Keyboard, mouse and standard-controller translation.
- Proportional 1280×720 TV layout, F11 and automatic Steam Gaming Mode fullscreen.
- Sandboxed renderer, isolated preload and restricted navigation.

## Screenshots

<table>
<tr><td width="50%"><img src="docs/screenshots/youtube-tv-search.png" alt="Original guest Search and onscreen keyboard." width="480" /><br />Original guest Search and onscreen keyboard.</td><td width="50%"><img src="docs/screenshots/youtube-tv-public-playback.png" alt="Actual public-video playback capture from the low-resolution test." width="480" /><br />Actual public-video playback capture from the low-resolution test.</td></tr>
</table>

## Try on Steam Deck / Linux

When a verified AppImage asset is available, make it executable and open it once in Desktop Mode. Add it to Steam as a native Linux non-Steam game, **without Proton**. Use the provider's ordinary sign-in screens. First setup needs internet access; some playback runtimes request one restart.

If FUSE is unavailable, `--appimage-extract-and-run` is the fallback for supporting AppImages. Keep sandboxing enabled. Each app, build and handheld needs its own physical-device test; a development-PC playback result is a separate milestone.

## Controls

D-pad / left stick → arrows · A → Enter · B → Back where supported · F11 → fullscreen. Physical-controller behavior remains app/build dependent.

## Validation and limits

The retained anonymous “Me at the zoo” trial completed at 320×240 with decoded video and audio bytes; it was muted, so that recording alone does not establish audible output. It does not prove HD/4K, protected media, account pairing or complete source-runtime parity. The host uses a named Cobalt compatibility token, not an LG hardware identity.

[Research](docs/research.md) · [Playback measurements](docs/playback.md)

<details>
<summary>Source development</summary>

Use the runtime version pinned by this repository and Node.js 22.12+.

```sh
npm ci
npm test
npm run check
npm start
```

`--fullscreen` requests fullscreen. `--native-input` disables the added controller translator when the service handles input directly. Source checks do not prove a streaming session.

</details>

## License and credits

Host and controller source: MIT, SteamDeckConsoleAPPS contributors. YouTube and its service interface, content and trademarks belong to their respective owners. The screenshot documents public playback; its service imagery/content is not covered by the host-code license. This independent project is not affiliated with Google.
