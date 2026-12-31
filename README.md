# Homebrew Tap for Tachyon Suite (`takyone/tap`)

Official Homebrew Cask tap for **[Tachyon Suite](https://github.com/takyone/tachyon-suite)** — four lightweight, standalone native Rust/AppKit macOS utilities (`TachyonHub`, `TachyonNotch`, `TachyonBar`, `TachyonMixer`).

## Install

```bash
brew tap takyone/tap

# Install a single standalone app (example: TachyonHub + tyhub CLI)
brew install --cask tachyon-hub

# Or any individual app:
brew install --cask tachyon-notch
brew install --cask tachyon-bar    # macOS 26 Tahoe+
brew install --cask tachyon-mixer

# Or install all four together:
brew install --cask tachyon-hub tachyon-notch tachyon-bar tachyon-mixer
```

## Upgrade

```bash
brew upgrade --cask tachyon-hub tachyon-notch tachyon-bar tachyon-mixer
# Or via the tyhub CLI:
tyhub update --app all
```

## Available Casks

| Cask | App | macOS | CLI | Docs |
|---|---|---|---|---|
| `tachyon-hub` | TachyonHub | 14.2+ (Sonoma) | `tyhub` | [EN](https://github.com/takyone/tachyon-suite/tree/main/apps/tachyon-hub) · [JA](https://github.com/takyone/tachyon-suite/blob/main/apps/tachyon-hub/README.ja.md) |
| `tachyon-notch` | TachyonNotch | 14.2+ (Sonoma) | — | [EN](https://github.com/takyone/tachyon-suite/tree/main/apps/tachyon-notch) · [JA](https://github.com/takyone/tachyon-suite/blob/main/apps/tachyon-notch/README.ja.md) |
| `tachyon-bar` | TachyonBar | 26.0+ (Tahoe) | — | [EN](https://github.com/takyone/tachyon-suite/tree/main/apps/tachyon-bar) · [JA](https://github.com/takyone/tachyon-suite/blob/main/apps/tachyon-bar/README.ja.md) |
| `tachyon-mixer` | TachyonMixer | 14.2+ (Sonoma) | — | [EN](https://github.com/takyone/tachyon-suite/tree/main/apps/tachyon-mixer) · [JA](https://github.com/takyone/tachyon-suite/blob/main/apps/tachyon-mixer/README.ja.md) |

> Casks are automatically updated with notarized release archives and SHA-256 checksums by `takyone/tachyon-suite`'s release workflow (`v*`, `hub-v*`, `notch-v*`, `bar-v*`, `mixer-v*`).
