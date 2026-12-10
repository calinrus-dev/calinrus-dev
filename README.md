# Calin Rus

I build desktop tools for Windows and Linux, work on graphics and engine internals in Rust/Bevy, and run an independent studio near Barcelona.

[calinrus.com](https://calinrus.com/en/) · [Technical Journal](https://calinrus.com/en/journal?section=tech) · [Bevy Solari RCPG V9 Write-up](https://calinrus.com/en/item/bevy-solari-rcpg-v9) · [LinkedIn](https://www.linkedin.com/in/calinrus-dev/) · [dev@calinrus.com](mailto:dev@calinrus.com)

## Open source & research

| Project | What it does | Stack | Status / Release |
|---|---|---|---|
| [bevy-solari-rcpg-experiment](https://github.com/calinrus-dev/bevy-solari-rcpg-experiment) | Pure `f32` WGSL implementation of Radiance Cascades Path Guiding on Bevy Solari: 180 raw Vulkan runs, `<0.01%` furnace bias, byte-for-byte SPIR-V OFF parity, 4-gate audit, and why I stopped without opening a PR ([write-up](https://calinrus.com/en/item/bevy-solari-rcpg-v9)) | Rust, WGSL, Vulkan | [Archived experiment · patch](https://github.com/calinrus-dev/bevy-solari-rcpg-experiment/releases) |
| [Better Magnifier](https://github.com/calinrus-dev/better-magnifier) | Continuous three-finger pinch, wheel and keyboard zoom for Windows Magnifier — built because I have retinitis pigmentosa and use Magnifier every day to read code ([story](https://calinrus.com/en/item/un-paso-por-detras)) | C++ (Windhawk) | [Latest release](https://github.com/calinrus-dev/better-magnifier/releases/latest) |
| [OpticDeck](https://github.com/calinrus-dev/opticdeck) | Isolated background Linux desktop for AI agents with native AT-SPI2 controls (GTK3/GTK4/Qt/Electron), live noVNC view and a 12-tool local MCP server | Go, X11, AT-SPI2 | [Latest release](https://github.com/calinrus-dev/opticdeck/releases/latest) |
| [FrameVolt](https://github.com/calinrus-dev/framevolt) | Local Android capture desk on Linux composing gameplay, camera and microphone to an Android viewer over USB or Wi-Fi | Python, Java | [v0.1.0 preview](https://github.com/calinrus-dev/framevolt/releases/tag/v0.1.0) |
| [CloudDesk](https://github.com/calinrus-dev/clouddesk) | Shared file-transfer queue between a Linux desktop app and MCP clients for O2 Cloud, Google Drive and OneDrive (experimental) | Rust/Tauri, React, Python | [v0.1.0 preview · source](https://github.com/calinrus-dev/clouddesk/releases/tag/v0.1.0) |
| [agent-workstation](https://github.com/calinrus-dev/agent-workstation) | Portable Codex / Claude Code / Antigravity setup for Linux and Windows | Shell, PowerShell | — |

## Upstream

- **bevyengine/bevy — 6 merged:**
  [#26052](https://github.com/bevyengine/bevy/pull/26052) `World::register_resource_with_descriptor` ·
  [#26748](https://github.com/bevyengine/bevy/pull/26748) per-camera Solari pathtracer accumulation textures ·
  [#26454](https://github.com/bevyengine/bevy/pull/26454) `warn_once!` for missing viewport images ·
  [#26051](https://github.com/bevyengine/bevy/pull/26051) `ViewportNode` resize panic ·
  [#26050](https://github.com/bevyengine/bevy/pull/26050) `ReflectDefault` for `Option<T>` ·
  [#25995](https://github.com/bevyengine/bevy/pull/25995) timer remaining-time panic & overflow.
  ([All Bevy PRs](https://github.com/bevyengine/bevy/pulls?q=is%3Apr+author%3Acalinrus-dev) · [Solari RCPG V9 Show and Tell #26878](https://github.com/bevyengine/bevy/discussions/26878))
- **CapSoftware/Cap:**
  [#2911](https://github.com/CapSoftware/Cap/pull/2911) upload health checks and adaptive resolution — open.

## Atelier 3D

A licensed Windows x64 studio for interior design built with Rust/Tauri, React and WebGL. Edit a furnished scene with associative dimensions, compare material budgets, run solar studies, and export scaled vector floor plans, CSV quantities and 1080p walkthroughs. Try the [keyboard shortcut demo in your browser](https://calinrus-dev.github.io/atelier-3d-showcase/demo/), download the [1.3.0 preview](https://github.com/calinrus-dev/atelier-3d-showcase/releases/tag/v1.3.0) or [1.0.0 stable](https://github.com/calinrus-dev/atelier-3d-showcase/releases/tag/v1.0.0), or inspect the [public shortcut module & tests](https://github.com/calinrus-dev/atelier-3d-showcase).

## Stack

Rust · Tauri · WGSL / Vulkan · Go · C++ · TypeScript · React · Expo / React Native · Python · Bevy · Godot · SQLite · PostgreSQL.
