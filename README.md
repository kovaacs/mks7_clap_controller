# Roland MKS-7 CLAP Controller

[![CI](https://github.com/kovaacs/mks7_clap_controller/actions/workflows/ci.yml/badge.svg)](https://github.com/kovaacs/mks7_clap_controller/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/kovaacs/mks7_clap_controller)](https://github.com/kovaacs/mks7_clap_controller/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![CLAP](https://img.shields.io/badge/plug--in-CLAP-7B3FE4)
![macOS Apple Silicon](https://img.shields.io/badge/macOS-Apple_Silicon-000000?logo=apple&logoColor=white)

An Apple Silicon macOS CLAP plug-in bundle for editing the Roland MKS-7 from compatible CLAP hosts.
It exposes the MKS-7's synthesis parameters as automatable, modulatable controls and saves their
state with the host project. Bitwig Studio is the currently documented and tested host.

The bundle provides three note effects:

- `MKS-7 Melody Controller`
- `MKS-7 Chord Controller`
- `MKS-7 Bass Controller`

The plug-ins send parameter changes directly through CoreMIDI. They are controllers, not software
instruments: use Bitwig's HW Instrument after each controller for notes and audio return.

## Features

- Custom front panel with faders, switches, and LED buttons for each part, plus MIDI channel and
  output selection, a value readout, and 75/100/125/150% zoom
- Melody, Chord, and Bass synthesis controls, including the hardware-verified packed switches
- Chord four-voice/six-voice Whole Mode
- Configurable MIDI output and receive channel for each part
- Automation, modulation, remote-control pages, and project state restoration
- Rate-limited and coalesced MIDI output
- Best-effort note and MIDI event pass-through to the following device

Open the plug-in window in Bitwig to use the front panel; Bitwig's parameter and remote-control
panels keep working alongside it. Drag a fader to change a value, hold Shift for fine adjustment, or
scroll over it for single steps. The panel is drawn in code with a system font and bundles no
images. Rhythm mapping, program changes, hardware state reading, bulk tone writes, preset
management, and MIDI destination hot-plug refresh are not implemented.

## Build

Development and CI use Rust 1.98.0, pinned in `rust-toolchain.toml`. Rustup automatically installs
the required formatting and linting components and Apple Silicon target.

```sh
cargo test --workspace
cargo run -p xtask --release
```

The Apple Silicon bundle is written to `target/clap/MKS-7 Controller.clap`, targets macOS 11.0
or newer, and is ad-hoc signed. Use `cargo run -p xtask -- --debug` for a debug build.

Only macOS is supported because the MIDI transport uses CoreMIDI. Other targets are rejected at
compile time until they have a verified transport and packaging path.

## Install

Download the Apple Silicon macOS archive and checksum from
[GitHub Releases](https://github.com/kovaacs/mks7_clap_controller/releases), then verify it:

```sh
shasum -a 256 -c MKS-7-Controller-*-macOS-Apple-Silicon.zip.sha256
```

The release bundle is ad-hoc signed on GitHub Actions, not Developer ID signed or notarized. Before
installing it, fully quit Bitwig, extract the archive, clear the downloaded file attributes, replace
the CI signature with a local ad-hoc signature, and verify the result:

```sh
xattr -cr "MKS-7 Controller.clap"
codesign --force --deep --sign - "MKS-7 Controller.clap"
codesign --verify --deep --strict --verbose=2 "MKS-7 Controller.clap"
```

Only clear the attributes and re-sign a bundle you built yourself or downloaded from a release you
trust. If Bitwig previously rejected the bundle, keep Bitwig closed while running these commands so
that restarting it clears the cached rejection.

Place or symlink `MKS-7 Controller.clap` in:

```text
~/Library/Audio/Plug-Ins/CLAP/
```

Then restart Bitwig and rescan plug-ins.

## Use In Bitwig

1. Add the controller for the required MKS-7 part.
2. Add Bitwig's HW Instrument immediately after it.
3. In HW Instrument, select the physical MIDI output and the part's receive channel.
4. In the controller, select the same MIDI output and channel.
5. Move `VCF Cutoff` slowly and confirm that the hardware responds.

New instances have no MIDI output selected. Select or load the desired parameter values before
choosing an output if sending the initial zero-valued continuous parameters would be undesirable.

MIDI destinations are read when an instance is created. Reload the instance after connecting or
renaming a destination. Saved destinations are restored by CoreMIDI unique ID and fall back to
`None` if unavailable.

Each instance sends at most one successful message about every 25 ms. Melody, Chord, and Bass have
independent senders, so using all three can exceed 40 messages per second in total.

Note and MIDI events are forwarded unchanged when the host accepts them. CLAP does not provide a
retry path when the host's output event queue is full, so queue exhaustion can drop pass-through
events rather than interrupting real-time processing.

See [`docs/MKS-7_DEVELOPER_REFERENCE.md`](docs/MKS-7_DEVELOPER_REFERENCE.md) for the implemented MIDI
protocol and hardware-verified encodings.

## Contributing

Contributions are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for setup, required checks, and
hardware-validation expectations.

## Disclaimer

This is an independent, unofficial project and is not affiliated with or endorsed by Roland or
Bitwig. Roland, MKS-7, Bitwig, and Bitwig Studio are trademarks of their respective owners.

## License

This project is available under the [MIT License](LICENSE). Dependency license texts are listed in
[`THIRD_PARTY_LICENSES.html`](THIRD_PARTY_LICENSES.html).
