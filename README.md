```
🌙 idle, lid open                              → 正常睡眠
   ~/.claude/projects gets a write              → 偵測到工作,啟用中…
🔒 lid closes mid-task                          → 闔蓋不睡中(自動)
   180s silence, no `claude` process left       → 正常睡眠
```

<sub>Real menu-bar states straight out of `Coordinator.swift`: FSEvents drives the transitions, not a timer you set by hand.</sub>

# cappuccino

> Shut the lid mid-task and walk away: Cappuccino keeps the Mac awake only while Claude Code is working, then lets it sleep the moment the work stops.

`macos` · `menubar` · `swift` · `pmset` · `claude-code`

[![CI](https://github.com/zyx1121/cappuccino/actions/workflows/ci.yml/badge.svg)](https://github.com/zyx1121/cappuccino/actions/workflows/ci.yml) &nbsp;[![version](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fzyx1121%2Fcappuccino%2Fmain%2FResources%2FInfo.plist&query=%2F%2Fkey%5Btext()%3D%27CFBundleShortVersionString%27%5D%2Ffollowing-sibling%3A%3Astring%5B1%5D&label=version&color=111111)](Resources/Info.plist) &nbsp;[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](#license)

Amphetamine and Caffeine keep a Mac awake, but you flip them by hand. vibe-caffeine auto-detects coding agents, but its `IOPMAssertion` cannot survive a closed lid (lid-close is forced sleep, a different mechanism from idle sleep). Cappuccino is the missing intersection: automatic detection plus a lever that actually works with the lid shut.

## Install

Requires macOS 14+ and Command Line Tools (no full Xcode needed). No packaged release yet, so it's SwiftPM from source:

```sh
git clone https://github.com/zyx1121/cappuccino.git
cd cappuccino
make run   # build + bundle + codesign + open → build/Cappuccino.app
```

Signing is ad-hoc by default, which resets TCC permissions on every rebuild. Rebuilding often: copy `Makefile.local.example` to `Makefile.local` and set `SIGN_ID` to an `Apple Development` cert hash (`security find-identity -p codesigning -v`). `make install` copies the signed bundle to `/Applications` instead of just opening it.

## What it gives you

- **Detects** Claude Code work via FSEvents on `~/.claude/projects`, no polling loop
- **Locks** lid-closed sleep only while busy, `pmset disablesleep 1`
- **Protects** the built-in panel from burn-in the moment a locked lid shuts
- **Restores** normal sleep the instant work stops, the app quits, or the battery gets low

## How it works

| Layer | Mechanism |
|-------|-----------|
| Detect | FSEvents on `~/.claude/projects`: any write = busy, 180s silence or no `claude` process left = idle |
| Keep awake | `pmset disablesleep 1`, the only lever that survives a closed lid (undocumented, real, resets to `0` on reboot) |
| Protect display | Lid shuts while keeping awake → `pmset displaysleepnow` parks the panel, else it stays lit behind a closed lid |
| Authorize | One Touch ID sheet installs a scoped `sudoers` drop-in for exactly `pmset disablesleep 0/1` + `displaysleepnow`; every toggle after that is passwordless |
| Safety nets | Hard battery floor (default 15%, wins even over a manual override), Low Power Mode auto-off, normal sleep restored on quit |

State: `keepAwake = (manualOverride || (auto && claudeBusy)) && !belowBatteryFloor && !(lowPowerMode && !manualOverride)`

## Usage

The menu bar icon is the shared zyx mark; state lives in the menu text instead: `闔蓋不睡中(自動)` / `闔蓋不睡中(手動)` / `正常睡眠`. Toggle **Claude Code 工作時不睡** (auto, on by default) or **持續闔蓋不睡** (manual override), tune **低電量自動關**.

Verify it's live: `pmset -g | grep SleepDisabled` (`1` = keeping awake). Force-quit while keeping awake leaves the Mac stuck on: `sudo pmset -a disablesleep 0` restores normal sleep by hand.

## Security

The only privileged commands are `pmset disablesleep 0/1` and `pmset displaysleepnow`. The grant (`/etc/sudoers.d/cappuccino-disablesleep`, `root:wheel`, `0440`) permits exactly those two and nothing else, validated with `visudo` before install; see [`scripts/grant.sh`](scripts/grant.sh). Uninstall with `sudo rm /etc/sudoers.d/cappuccino-disablesleep`.

## Known gaps

- Battery floor is a fixed menu pick, not a live slider; no auto-off timer yet.
- One inference longer than 180s while a `claude` process stays alive can still read as idle: closing that gap needs a streaming busy signal Claude Code doesn't expose.

## Prior art

[vibe-caffeine](https://github.com/jjyr/vibe-caffeine) (agent detection) · [Sleepless](https://github.com/Aboudjem/Sleepless) (disablesleep + safety nets) · [Macchiato](https://github.com/ObservedObserver/Macchiato) (XPC-helper authorization)

## Contributing

Ground rules in [CONTRIBUTING.md](https://github.com/zyx1121/.github/blob/main/CONTRIBUTING.md).

## License

[MIT](LICENSE) · no actual caffeine, just `pmset`
