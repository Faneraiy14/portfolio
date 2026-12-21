# About Nyxilum

*[Українською](NYXILUM.uk.md) · [← back to the project list](README.md)*

**Nyxilum by Faneraiy14** is my personal brand, the name I release my projects under.
Nyxilum is not a registered company; it's the name I use for my projects. It isn't a team either: I come up with, write and ship everything under this name myself —
Sviatoslav, [Faneraiy14](https://github.com/Faneraiy14) on GitHub.

At its core is my own programming language, [NyxilumLang](https://github.com/Faneraiy14/NyxilumLang).
Many Nyxilum apps are written in it and in Rama, its window framework, so they share a
foundation, a look, and the ability to work together.

## What's in it

### Foundation

- **[NyxilumLang](https://github.com/Faneraiy14/NyxilumLang)** — a programming language built from scratch: compiler, its own VM, standard library, package manager, and native compilation to x86 and ARM64. Details are in the [project list](README.md#nyxilumlang--my-own-programming-language).
- **Rama** — an app framework for NyxilumLang with no embedded browser: the UI is drawn on the language's own canvas, not in Chromium. CSS-like styled widgets, flex layout, light and dark themes, and a drag-and-drop window editor that saves plain `.nx` code. Source is private for now.

### Apps

- **Nyx Centr** — one app that installs and updates Nyxilum apps on Windows and Linux. It downloads releases itself, checks the SHA-256 and the author's signature, adds menu entries, and backs up the settings of every app into one file. Source is private for now.
- **Nyx Isle** — a strip at the top of the screen in the spirit of a "dynamic island": clock, CPU and memory load, what's playing, night mode. A click expands a panel of tiles, and "Open app" brings up the full optimizer window. Linux and Windows from one codebase. Builds: [ostriv-releases](https://github.com/Faneraiy14/ostriv-releases).
- **Zaslin** — the Nyxilum browser with its own secure protocol: hybrid key exchange (X25519 + ML-KEM-768), dual signatures (Ed25519 + ML-DSA-65) and a cipher cascade, so breaking one primitive doesn't break everything. Single-file builds for Linux and Windows: [zaslin-releases](https://github.com/Faneraiy14/zaslin-releases).
- **Obriy** — a private messenger for your own circle, with end-to-end encrypted personal chats, groups, and several devices per account. Windows, Linux and Android, sign-up by invitation. Builds: [obriy-releases](https://github.com/Faneraiy14/obriy-releases), page: [obriy.luchezarikcentr.com](https://obriy.luchezarikcentr.com).
- **[FL Launcher](https://github.com/Faneraiy14/fl-launcher)** — a Minecraft launcher for Windows and Linux, and around it its own mod loader, mods, a skin editor and the voxel game Voxelin. Details are in the [project list](README.md#fl-launcher).
- **NyxTone** — a music-making app: recording, its own synthesizers, effects, mixer, export. Beta builds: [NyxTone-releases](https://github.com/Faneraiy14/NyxTone-releases).

### System

- **NyxOS** — my own operating system on the NyxCore kernel, written from scratch in C and assembly. Ready ISO: [NyxOS-releases](https://github.com/Faneraiy14/NyxOS-releases), SDK for apps: [nyx-sdk](https://github.com/Faneraiy14/nyx-sdk).

The rest of my projects, including dev tools and MCP servers, are in the [full list](README.md).

## What ties them together

- **Shared Nyx theme.** Apps built on Rama take their colors and font from one `theme.ini` file: change the accent in one place and it changes everywhere.
- **Nyx bus.** Apps tell each other about events, such as a theme change or a new version being out.
- **One installer.** Nyx Centr installs, updates and removes Nyxilum apps and checks that each file is genuine.

## Who's behind it

Me, Sviatoslav — [github.com/Faneraiy14](https://github.com/Faneraiy14). Everything under the Nyxilum name
is my own project that I build and maintain myself. Site: [my-hub.luchezarikcentr.com](https://my-hub.luchezarikcentr.com).
