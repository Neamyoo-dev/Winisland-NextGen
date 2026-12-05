<p align="center">
  <img src="resources/info-en.png" width="350" alt="">
</p>

# Jasmine Island

English | [简体中文](./README-zh.md)

**Jasmine Island is a fork of WinIsland.**

It is a companion project to [Jasmine Client](https://github.com/JasmineMods/Jasmine), a
Minecraft Fabric client. It is not part of the WinIslandProject organisation and is not
supported, endorsed, or maintained by the WinIsland authors.

The fork is being adapted for close integration with Jasmine Client, and will ship in two
forms: a **Windows** build and a **Minecraft mod** (Fabric and NeoForge).

## Design

Jasmine Island does **not** follow Apple's Dynamic Island, and does not try to imitate
iOS. The upstream project models its look on the Dynamic Island; this fork keeps the idea
of a floating, always-available island and gives it a visual language of its own, built
around Jasmine's identity.

That means the upstream screenshots and styling no longer describe this project. Expect
the layout, motion, and colour to diverge further as the design is worked out.

## Status

The Windows build is the current focus and is usable today. The Minecraft mod is planned,
not released. Expect the interface and the plugin contract to move while the two targets
and the new design are being brought together.

## Download

Builds are published on the [releases page](https://github.com/JasmineMods/Jasmine-Island/releases/).
The installer is signed with a self-signed certificate, so Windows shows a SmartScreen
warning the first time it runs; check where the file came from before running it.

## Build

Install the **Rust** toolchain, which includes **Cargo**, then run:

```cmd
git clone https://github.com/JasmineMods/Jasmine-Island.git

cd Jasmine-Island

cargo build --release
```

## Relationship to WinIsland

This repository started from the WinIsland source tree and keeps its history. Everything
below the fork point is the work of the WinIsland contributors; changes made here are not
theirs. Bug reports for this fork belong here, not upstream.

## Privacy

Jasmine Island collects no telemetry. See the [privacy policy](PRIVACY.md) for what it
processes and which features use the network.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE), inherited
from WinIsland. As a derivative work it stays under the same licence, and the original
copyright notices are retained.
