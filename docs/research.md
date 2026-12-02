# Artifact findings and verification boundary

## Evidence ledger

| Item | Observed fact | Limit |
| --- | --- | --- |
| Original package | LG YouTube 1.1.5, native Cobalt 23.lts.6 build 1031897 | Original packages and proprietary resources are retained privately, outside the source repository. |
| TV entry | `https://www.youtube.com/tv?launch=menu` | A public entry is not a promise of service availability or account entitlement. |
| Linux UI observation | Original Google TV sign-in/QR screen at 1280×720 | No account pairing or media playback action was performed. |
| Input layer | Standard-controller mapping, neutral gate, direction repeat, focus loss and disconnect tested with synthetic controllers | Real Steam Deck/controller service behavior is pending. |
| Source runtime | Electron 44.8.0 pinned for this preview | UI research used an isolated Linux Electron host; there is no protected-playback certification claim. |

The native package starts the remote TV URL and passes a local LG DIAL endpoint. The Linux host omits that unavailable localhost endpoint. The native ARM binary depends on LG platform/player APIs and is not included or executed by this project. The explicit `Cobalt/23.lts.6.1031897-compatible` User-Agent token selects the TV frontend while retaining the actual Linux/Chrome/Electron identity. It is not a native Cobalt engine, device model, certificate or hardware-security assertion. The default unmodified desktop User-Agent was separately observed to load desktop YouTube. The public Cobalt implementation documents the product-token format: [official source](https://github.com/youtube/cobalt/blob/main/cobalt/browser/user_agent/user_agent_platform_info.cc).

## Source and research separation

Published files are the independent host, input translator, tests, documentation and any approved non-sensitive screenshot. Original IPKs, native TV libraries, protected or recovered service bundles, source maps, pairing codes, cookies, account profiles and raw diagnostics stay in ignored private research storage. None is required by the public host startup.

## Next validation

1. Run this exact source host and exercise original menus with keyboard/controller.
2. Let the user perform normal service account pairing, then verify one playback session.
3. Record runtime version, actual codec/resolution and failures using bounded non-sensitive diagnostics.
4. Test physical Steam Deck Desktop/Gaming Mode before making release-readiness claims.
