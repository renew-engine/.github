<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/renew-banner-wide.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/renew-banner-wide-light.svg">
  <img src="assets/renew-banner-wide.svg" alt="renew, an open-source game engine in Rust" width="820">
</picture>

**[Engine](https://github.com/renew-engine/renew)** · **[Download 0.3.0](https://github.com/renew-engine/renew/releases/tag/v0.3.0)** · **[Getting started](https://renew-engine.github.io/renew/getting-started.html)** · **[Showcase](https://renew-engine.github.io/renew/showcase.html)**

</div>

**renew is a game engine in Rust for building and testing games from the command line.**
Run a game in a window, capture a frame to PNG, or simulate thousands of ticks without a GPU.
The CLI returns JSON for build scripts and continuous integration. Connect coding assistants with the
[MCP server](https://github.com/renew-engine/renew/tree/main/tools/mcp).

[![A runner crosses a rope bridge in the 2D platformer](https://raw.githubusercontent.com/renew-engine/renew/v0.3.0/samples/showcase/platformer.gif)](https://renew-engine.github.io/renew/showcase.html)

## What's in 0.3.0

The platformer above combines tile maps, fixed-point physics, behaviour trees and 2D lighting.
The [driving and character demos](https://github.com/renew-engine/renew/tree/v0.3.0/samples/showcase)
show how tyres and suspension, stairs and moving platforms work in 3D. The release also adds
multiplayer prediction and rollback, plus MP3 and Ogg Vorbis decoding.

## Try it without a GPU

With [Rust](https://rustup.rs/) 1.97 or newer, run the two gameplay scripts used in CI.

```sh
git clone --branch v0.3.0 --depth 1 https://github.com/renew-engine/renew
cd renew
cargo run --locked -p renew-sample-gameplay
```

The scripts print six digests covering physics, movement, tile editing and AI. The [release checks](https://github.com/renew-engine/renew/actions/runs/51080902556)
matched all 21 engine digests across Windows, Linux, macOS, Android and iOS.

## Explore the engine

- Choose from [57 Rust crates](https://github.com/renew-engine/renew/tree/main/crates). Five form the core and the other 52 are optional.
- [Create a game](https://github.com/renew-engine/renew#quick-start) from a 2D, 3D, UI or headless template.
- [Contribute](https://github.com/renew-engine/renew/blob/main/CONTRIBUTING.md) or [report an issue](https://github.com/renew-engine/renew/issues).

Pin `v0.3.0` to reproduce these examples. APIs can change between releases.
[Apache-2.0](https://github.com/renew-engine/renew/blob/main/LICENSE) · [Website](https://renew-engine.github.io/renew/) · [CI](https://github.com/renew-engine/renew/actions/workflows/ci.yml)
