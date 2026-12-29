# atlas-015-kloncentaur

**Gold boost** · Blend a clean boost with diode clipping.

![Atlas 015 Gold boost CLAP editor with Gain, Treble, Clean and Pedal out controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [jatinchowdhury18/KlonCentaur](https://github.com/jatinchowdhury18/KlonCentaur) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Klon Centaur overdrive emulation (RNN + WDF)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-015-kloncentaur/releases) page:

- **Linux (`x86_64`)**: `atlas-015-kloncentaur-linux-x86_64.clap.tar.gz` — extract `atlas-015-kloncentaur.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-015-kloncentaur-macos-arm64.clap.tar.gz` — extract `atlas-015-kloncentaur.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=15 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_015_kloncentaur.so` to `atlas-015-kloncentaur.clap`.
On macOS, package `target/release/libatlas_015_kloncentaur.dylib` into `atlas-015-kloncentaur.clap/Contents/MacOS/atlas-015-kloncentaur`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
