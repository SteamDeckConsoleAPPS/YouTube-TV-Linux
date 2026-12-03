# YouTube TV for Linux

A small, independent Linux host for the original YouTube TV interface, with fullscreen viewing and controller-friendly navigation. The interface loads from the service, so its design and catalog can update remotely.

**Preview status:** the original TV interface has been observed in a sandboxed Linux test host. The Google TV sign-in screen rendered; pairing screenshots remain private. Account sign-in, video playback and physical Steam Deck operation still need end-to-end testing.

[Ελληνικά](README.el.md) · [Research and verification](docs/research.md)

## Features

- Original remote TV interface and service menus.
- Private application profile that keeps its own sign-in state.
- Keyboard, mouse and standard controller input.
- A consistent 1280×720 TV layout, fitted inside desktop or fullscreen windows.
- Automatic fullscreen entry when launched from Steam Gaming Mode.
- Sandboxed renderer, isolated preload and restricted service origins.

## Run from source

Requires Linux, Node.js 22.12 or newer, npm and the desktop libraries required by Electron 44.8.0.

```bash
git clone https://github.com/SteamDeckConsoleAPPS/YouTube-TV-Linux.git
cd YouTube-TV-Linux
npm ci
npm start
```

```bash
npm start -- --fullscreen
npm run check
npm test
```

`check` reads only the public application files; it opens no window and creates no account profile. This repository currently provides source code. There is no AppImage release yet.

## Controls

| Input | Host mapping |
| --- | --- |
| D-pad / left stick | Arrow keys |
| A | Enter / select |
| B | Escape / back |
| F11 | Toggle fullscreen |
| F5 | Reload the TV interface |

Release the controller buttons and stick after startup or focus changes. The input layer pauses when the window loses focus. If a service already handles the controller directly, use `npm start -- --native-input` to disable the host translator. Individual service actions still need testing on real hardware.

## Accounts and playback

Sign in through the original service interface. YouTube handles authentication and access to content. The host ships no account session, application bootstrap credential, TV certification file or content key. User data is stored privately under `${XDG_CONFIG_HOME:-~/.config}/youtube-tv-linux`.

The YouTube host appends an explicitly named Cobalt compatibility token to the real Linux/Chrome User-Agent to select the TV frontend. It does not run the LG Cobalt binary or claim LG hardware identity. See the research notes for the exact observed boundary.

Playback resolution, DRM support and service availability are not established by a successful UI load. The pinned stock Electron runtime includes no custom Widevine provisioning code in this project.

## Startup troubleshooting

Chromium sandboxing stays enabled. On systems that restrict unprivileged user namespaces, Electron may require an administrator-configured sandbox helper or a distribution policy change. The launcher never retries with `--no-sandbox`. Keep any manually configured `CHROME_DEVEL_SANDBOX` helper appropriate to the exact runtime you install.

## Roadmap

- [x] Identify the original TV entry and document its platform boundary.
- [x] Observe original TV UI rendering on Linux.
- [x] Add an isolated source host and controller input tests.
- [ ] Verify all menus and account pairing in the source host.
- [ ] Verify one complete playback session and report codec/resolution limits.
- [ ] Test Desktop and Gaming Mode on a physical Steam Deck.
- [ ] Package a reproducible Linux release after those checks.

## License and credits

Host and controller source: MIT, SteamDeckConsoleAPPS contributors. YouTube and its service interface, content and trademarks belong to their respective owners. This independent project is not affiliated with Google.

<!-- screenshots:start -->

## Screenshots

<table>
<tr><td width="50%"><img src="docs/screenshots/youtube-tv-search.png" alt="Original YouTube TV guest search and on-screen keyboard." width="480" /><br />Original YouTube TV guest search and on-screen keyboard.</td><td width="50%"><img src="docs/screenshots/youtube-tv-public-playback.png" alt="Actual frame from the public Me at the zoo playback test; the trial was muted and low-resolution." width="480" /><br />Actual frame from the public Me at the zoo playback test; the trial was muted and low-resolution.</td></tr>
</table>

<!-- screenshots:end -->

