# atlas-089-cdp-plugin

**Time lattice** · Stretch and rearrange live audio with warp markers.

![Atlas 089 Time lattice CLAP editor with Scan, Split, Reverse and Scatter controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [cdp-wasm-suite/cdp-plugin](https://github.com/cdp-wasm-suite/cdp-plugin) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Composers Desktop Project (CDP) embedded as VST3/CLAP/AU

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-089-cdp-plugin/releases) page:

- **Linux (`x86_64`)**: `atlas-089-cdp-plugin-linux-x86_64.clap.tar.gz` — extract `atlas-089-cdp-plugin.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-089-cdp-plugin-macos-arm64.clap.tar.gz` — extract `atlas-089-cdp-plugin.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=89 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_089_cdp_plugin.so` to `atlas-089-cdp-plugin.clap`.
On macOS, package `target/release/libatlas_089_cdp_plugin.dylib` into `atlas-089-cdp-plugin.clap/Contents/MacOS/atlas-089-cdp-plugin`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
