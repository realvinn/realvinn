![Vinn: desktop apps and developer tools](assets/profile-banner.png)

# Vinn

I build desktop apps and tools for working with AI coding agents. I write TypeScript, Rust, Swift and Python, for macOS, Windows and the browser.

**Building [Conatus](https://github.com/conatushq):** software and research, built to persist.

**Now:** rebuilding Stoke's core in Rust.

---

### Index

| № | Project | What it is | Stack | Licence |
| :-- | :-- | :-- | :-- | :-- |
| 01 | **Stoke** *(in development)* | A desktop app for Claude Code and 30+ other coding-agent CLIs. One window with your projects, tabs, a built-in browser and usage meters, instead of a pile of terminals. | Desktop app | — |
| 02 | **[stoke-hub](https://github.com/realvinn/stoke-hub)** | Stoke's self-hosted sync and relay server. End-to-end encrypted: the hub stores ciphertext it cannot open. One Node service, one SQLite file. | TypeScript · Node 24 · Docker | PolyForm NC |
| 03 | **[QuietFlow](https://github.com/realvinn/quietflow)** | Push-to-talk dictation for Windows. Hold a hotkey, speak, and clean, formatted text appears at your cursor in any app. Online, on your own server, or fully offline. | Python · Windows | MIT |
| 04 | **[Tinker](https://github.com/realvinn/tinker)** | A macOS menu-bar app that bundles eighteen small utilities: per-app audio, window layout, clipboard history, a custom Touch Bar and more. Each one switches on or off on its own. | Swift · macOS 26 | MIT |
| 05 | **[typr](https://github.com/realvinn/typr)** | A tiny typing test that runs inline in your terminal. One Rust binary, no dependencies, 15 themes. | Rust · macOS · Linux | MIT |
| 06 | **[aero-test](https://github.com/realvinn/aero-test)** | Hardware tests in the browser: camera, mic, speakers, keyboard, touchscreen, dead pixels and motion sensors. | TypeScript · React | — |

---

### Principles

| | |
| :-- | :-- |
| **Local first** | Things run on your machine unless you choose otherwise. QuietFlow's offline mode makes no network calls, and Tinker's two server features talk only to servers you run. |
| **Encrypt what syncs** | When Stoke syncs settings and keys between your machines, each item is sealed on the device first. stoke-hub never holds a key that opens what it stores. |
| **Few dependencies** | typr uses no crates and Tinker no third-party packages; stoke-hub has one runtime dependency. Less to trust, less to break. |
| **Plain about data** | Each README says what leaves your machine and where it goes. For typr, nothing does; for Tinker, only the few features its README names. |

---

### Contact

The best way to reach me is an issue on the relevant repo.

<sub>github.com/realvinn</sub>
