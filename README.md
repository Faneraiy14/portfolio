# Projects

*[Українською](README.uk.md)*

A map of what I've built — [github.com/Faneraiy14](https://github.com/Faneraiy14).
Grouped by what they actually are, not by when I made them.

## Portfolio site

**[my-hub.luchezarikcentr.com](https://my-hub.luchezarikcentr.com)** — a subdomain
of my mom's site (the original domain is [luchezarikcentr.com](https://luchezarikcentr.com)).
Built on my own [NyxilumCMS](https://github.com/Faneraiy14/NyxilumCMS) — the site
itself is a live example of that project running in production. Still actively
being written/reworked; this README stays the full, up-to-date project list.

## Nyxilum — my own programming language

A bytecode compiler + stack VM built from scratch, with its own standard
library and package manager. Self-hosted — its own interpreter is written
in the language itself.

- **[NyxilumLang](https://github.com/Faneraiy14/NyxilumLang)** — the language: compiler, VM, 200+ built-in functions (math, strings, HTTP + WebSocket server, a cross-platform 2D canvas with its own bitmap font and mouse/keyboard events on top of its own dependency-free X11 client, GUI, concurrency, an embedded DB, OS process control, zip/regex). Also compiles straight to native machine code with no VM at all: to x86 — real modules of a hobby OS kernel are written in it, compiled this way, and boot in QEMU — and to ARM64 for Android/Linux phones (dynamic values, most of its native standard library written in NyxilumLang itself, verified on a real phone). Android apps are built on top of a small fixed Java "translator", with all app logic in NyxilumLang. Ships its own PostgreSQL and MySQL/MariaDB clients written in the language itself on top of raw TCP — including SCRAM-SHA-256 / caching_sha2 auth and all the crypto (SHA-1/SHA-256/MD5/HMAC/PBKDF2) with no native library.
- **[NyxilumIDE](https://github.com/Faneraiy14/NyxilumIDE)** — a programming environment for beginners and beyond, written **in NyxilumLang itself** (`nx ide`, Ukrainian UI). Two modes: Scratch-like **blocks** (palette, snapping drag and drop, every block program becomes real code) and **code** (highlighting, autocomplete, search, auto-indent, a console where programs ask questions and get answers). An IDE tour, lessons with automatic checks and a "Show me" button (the IDE moves the cursor and builds the program itself), example games, beginner-friendly error hints ("did you mean ...?") and built-in version history with diffs — a tiny git as a stepping stone to the real one.
- **[NyxilumDb](https://github.com/Faneraiy14/NyxilumDb)** — the embedded key-value database NyxilumLang's `dbOpen()` runs on, with WAL durability.
- **[NyxilumNode](https://github.com/Faneraiy14/NyxilumNode)** — the standalone runtime (`nx file.nx`), plus a package manager (`nx install owner/repo`). Ships as a ready `.exe` — no .NET install needed.
- **[NyxilumMcp](https://github.com/Faneraiy14/NyxilumMcp)** — an MCP server so an AI assistant can compile, run, lint, and REPL-eval `.nx` code directly, sandboxed.
- **[nyxilum-assert](https://github.com/Faneraiy14/nyxilum-assert)** — an assertion library for testing NyxilumLang code.
- **[NyxilumEngine](https://github.com/Faneraiy14/NyxilumEngine)** — a small 2D game engine, GameObject/Component-style, scripted entirely in NyxilumLang (no embedded scripting language) — comes with a playable dodge-the-falling-blocks example. The engine's own logic (GameObject/Scene/collisions) is plain, cross-platform NyxilumLang; only the actual rendered game window needs Windows (Windows Forms).
- **[nyxilum-engine-mcp](https://github.com/Faneraiy14/nyxilum-engine-mcp)** — an MCP server for NyxilumEngine — run its examples/tests and query the API reference directly.

## Built with Nyxilum

Real applications, not toy demos — each running entirely on NyxilumLang's
own standard library, no external dependencies.

- **Mayak** ([Telegram bot](https://t.me/MayakAssistant_bot), [channel](https://t.me/MayakAssistant), [Android app builds](https://github.com/Faneraiy14/mayak-releases)) — a Telegram bot that does almost everything: alarms, timers, repeating reminders, pomodoro, NBU exchange rates and converter, travel spending, weather, checklists, habits, notes, calculator; three languages, a menu by categories built from a feature registry. Its Android companion app is NyxilumLang compiled to ARM64: it puts the bot's alarms and timers into the phone's built-in Clock, so they ring like real alarms, with an optional Shizuku mode that creates, edits and deletes them directly. (Bot source is private; app builds are public.)
- **[nyxilum-chat](https://github.com/Faneraiy14/nyxilum-chat)** — a live group chat: real one-to-many WebSocket broadcast.
- **[nyxilum-control-center](https://github.com/Faneraiy14/nyxilum-control-center)** — a live system monitor: web dashboard, WebSocket push, ping, history export to zip.
- **[nyxilum-paste](https://github.com/Faneraiy14/nyxilum-paste)** — a Pastebin-style snippet-sharing service.
- **[nyxilum-memory-mcp](https://github.com/Faneraiy14/nyxilum-memory-mcp)** — "detail memory" for long AI-coding sessions (also under *MCP servers*): the MCP protocol itself (JSON-RPC over stdio), the storage and the own search/scoring are all written in NyxilumLang — no SDK, no database, no libraries; Node appears only in the tests.

## NyxOS — a custom operating system

The **NyxCore** kernel, written from scratch in C + assembly with no Linux/BSD or any existing kernel underneath — not
for practicality, but to control every level of the system personally, starting from the first byte after the
bootloader. The same kernel builds for both 32- and 64-bit x86 (32-bit programs run on the 64-bit kernel in
compatibility mode) and supports multiple CPU cores, IOAPIC, its own NyxFS filesystem with AES-XTS encryption, reading
FAT/exFAT/NTFS (and writing FAT) on USB sticks and ext4 from a Linux partition (with journal replay), USB 3 (xHCI, hubs,
hot-plug), networking (RTL8139/e1000, lwIP, HTTPS with TLS 1.3), Intel HDA sound, Bluetooth, ACPI S3 sleep and its own
AML interpreter (lid, battery), and A/B kernel updates with automatic rollback. On top of it runs **NyxOS**: a desktop
with windows, a scriptable Terminal, files, a browser, an installer, a Game Center with an overlay, "X-ray" (what the
kernel is doing right now), **SoulKey** (recognises the owner by typing and mouse rhythm and switches to a separate
guest environment), "when → if → do" scenarios, and `.nyxapp` apps with permissions and signatures. Everything is
checked by actually booting it in QEMU, not just by compiling.

- **[NyxOS-releases](https://github.com/Faneraiy14/NyxOS-releases)** — ready-to-download ISO; source code lives in separate private repos.
- **[nyx-sdk](https://github.com/Faneraiy14/nyx-sdk)** — the public SDK for NyxOS programs (zlib): headers, build tooling, ABI check, examples.

## NyxTone — a music-making studio

A digital audio workstation in C++20: the engine has no Qt dependency (so it runs on Windows and NyxOS too), the UI is
Qt 6. Multitrack recording of vocals and instruments (loop recording with takes and comping), its own synths (piano,
electric piano, bass, pad, lead, drums) and SoundFont playback, a piano roll, MIDI files and quantize, effects with its
own DSP (EQ, compressor with sidechain, gate, de-esser, delay, reverb, limiter, saturation, chorus, flanger, phaser,
pitch correction), a mixer with buses and sends, automation of any parameter, a headphone cue mix, multichannel audio
interfaces and MIDI learn, autosave with crash recovery, and export to WAV/FLAC/OGG/MP3 and stems. Audio runs through
JACK/PipeWire, ALSA and WASAPI on Windows; the same program runs on NyxOS. The engine follows real-time rules (no locks
or allocations on the audio thread), and the tests measure the sound itself — dB at a frequency, echo timing, identical
output regardless of block size. Closed source; builds for Windows, Linux (.deb) and NyxOS will be published in a
separate public releases repo.

## HEXFALL — a mobile arena game on my own engine

A 3v3 arena game for Android and PC (Brawl-Stars-like), written in C++17 on **HX**, my own small engine over SDL2 + OpenGL ES 2 (no Unity/Unreal): 7 mages, each with an attack, a super and a **Seal** — a zone with its own rules that can clash with enemy Seals; 3D models in a custom text format with animation formulas, all sounds synthesized in code (no audio files). Modes: Battle with a collapsing arena finale, Shard Fall, Stronghold, Showdown (solo/duo/trio with power crates), co-op Horde against a boss, and a seasonal mode whose rule changes every season. Bots have personalities and remember you as a nemesis; online play runs on a headless server using the same simulation, with friend rooms. Seasons every 6 weeks with a season track, gifts and new maps; auto-update from GitHub releases. Open release since 12.11.2026 (Android, auto-updating); internet play is coming later.

- **[hexfall-releases](https://github.com/Faneraiy14/hexfall-releases)** — Android builds to download and install; the game and engine source live in private repos.

## FL Launcher

A Minecraft launcher I actively develop and ship to real users on Windows and Linux (Electron). Games start as a separate process, so the launcher can be closed while you play; builds launch offline once downloaded; the interface has a redesigned dark/light theme with an accent colour and a built-in guided tour. A companion server (PHP + MariaDB, private repo) powers an optional launcher account with cosmetics, an in-game currency, cases and a daily wheel, with login protected by an escalating per-IP-and-nick lockout. The same server hosts the portal site **[flhub.luchezarikcentr.com](https://flhub.luchezarikcentr.com)**: launcher and Voxelin pages plus a browser player cabinet (tabs, cosmetics by type, cases, wheel, friends) over an animated pixel-art background — no frameworks, strict CSP. It also has built-in optimization and repair tools, snapshots with rollback, shareable build codes, an in-game client, and friends with a chat that keeps its history only on the user's own computer. **[Full feature list](https://github.com/Faneraiy14/fl-launcher/blob/main/FEATURES.md)**.

- **[fl-launcher](https://github.com/Faneraiy14/fl-launcher)** — the release channel (auto-updating `.exe`, `.AppImage`, `.deb`); source lives in a separate private repo.
- **[fl-bridge](https://github.com/Faneraiy14/fl-bridge)** — releases of `FLBridge.jar`, the mod loader FL Launcher downloads and updates automatically; it supports Minecraft from 1.14.4 to the newest 26.x releases on Java 8–25 (ASM bytecode hooks chosen per game version, tested on a version matrix).
- **[fl-mods](https://github.com/Faneraiy14/fl-mods)** — ready-made mods for FL Loader (zoom, hunger/saturation info, potion timers, block info, durability and more), one jar per mod for Minecraft 1.14.4–26.3, installed from the launcher's "Mods" window; releases only, source is private.
- **[FL-Skin-Studio-releases](https://github.com/Faneraiy14/FL-Skin-Studio-releases)** — FL Skin Studio, a skin editor for Windows and Linux (2D layout + 3D painting, layers, Blockbench exchange); skins can be saved straight into the launcher. Source is private.
- **[voxelin-releases](https://github.com/Faneraiy14/voxelin-releases)** — Voxelin, my own voxel game for the FL ecosystem, written from scratch in Java 21 + LWJGL (no engine): an effectively endless world on 64-bit coordinates with biomes, caves, villages and trading, the Nether, the End with a dragon and a story dimension; survival and creative; a Java mod API built into the core; NyxilumLang scripts edited in-game with a code window and a Scratch-like block editor that generates real code; worlds (with their scripts) shared as validated `.vxworld` archives; and host-authoritative multiplayer — over LAN from the pause menu or through a headless dedicated server for internet play — where survival guests are attacked by the host's mobs, use the host's chests and furnaces (every click resolved on the host, so items never duplicate) and keep their inventory in the host's world, and the host checks every guest request (invite code with brute-force lockout, reach, rate, frame size). The world ticks on its own thread in parallel with rendering. The game can be played through to its ending. 40+ headless test suites. Page: [flhub.luchezarikcentr.com/voxelin](https://flhub.luchezarikcentr.com/voxelin). Latest release 1.2.0 (Windows + Linux, Java 21; a versioned mod API with feature flags, services and a signature-snapshot test that blocks breaking changes, [modding guide](https://flhub.luchezarikcentr.com/voxelin/mods); also launchable from FL Launcher with the player's nick and skin); source is private.
- **[SviatoslavCraft](https://github.com/Faneraiy14/SviatoslavCraft)** — the full Voxelin source code (Java 21 + LWJGL); the repo keeps the game's original working name.

## NyxilumCMS

A general-purpose content management system, built from scratch — PHP + MySQL, no framework.

- **[NyxilumCMS](https://github.com/Faneraiy14/NyxilumCMS)** — content of any type, categories, menu, media, roles (admin/editor) with TOTP two-factor login, scheduled publishing, SEO/Open Graph tags, sitemap.xml + RSS, full export/import, and a from-scratch web installer. A companion MCP server gives an AI assistant direct database access (kept private).

## MCP servers

Tools that let an AI assistant do something real instead of just talking
about it.

- **[wordpress-mcp](https://github.com/Faneraiy14/wordpress-mcp)** — an MCP server for WordPress (site health, posts, plugins), built on the official `modelcontextprotocol/php-sdk`.
- **[minecraft-rcon-mcp](https://github.com/Faneraiy14/minecraft-rcon-mcp)** — lets an AI control a live Minecraft server over RCON (players, chat, teleport, weather, and more).
- **[workspace-status-mcp](https://github.com/Faneraiy14/workspace-status-mcp)** — six tools for working across dozens of repos at once: a git+CI status snapshot, which per-repo `.arch/` docs are missing or stale, release drift between a source repo and the one that tags releases from it, and a batched GitHub PR status check (state, CI, review decision, top-level vs. inline comment counts), and reading large docs by section or search instead of whole (a 140 KB doc becomes a 1–4 KB table of contents).
- **[nyxilum-memory-mcp](https://github.com/Faneraiy14/nyxilum-memory-mcp)** — "detail memory" for long AI-coding sessions, written in pure NyxilumLang (also under Built with Nyxilum): it keeps the *why* (decisions and reasons, rejected options, side findings, nuances), pulls back only what the current task needs (own scoring, no libraries), and archives/deletes old entries only with the human's confirmation (a one-time phrase for real deletion).
- **[ci-watch-mcp](https://github.com/Faneraiy14/ci-watch-mcp)** — waits for a GitHub Actions run to finish and reports the result, so an AI doesn't have to poll.

*(Cross-listed, since they are MCP servers too: NyxilumMcp and nyxilum-engine-mcp are under Nyxilum above; nyxilum-memory-mcp is also under Built with Nyxilum — it is written entirely in NyxilumLang.)*

## Dev tools

- **[anylint](https://github.com/Faneraiy14/anylint)** — a cross-language static analyzer: one core, plugin providers per language (PHP, NyxilumLang, JS/TS + 15 more via tree-sitter) — the same rules catch the same bugs everywhere.
- **[anylint-vscode](https://github.com/Faneraiy14/anylint-vscode)** — the VS Code extension: inline diagnostics and quick fixes from anylint.
- **[envcheck](https://github.com/Faneraiy14/envcheck)** — a CLI that diffs `.env` against `.env.example` (missing/empty/extra keys).
- **[secretscan](https://github.com/Faneraiy14/secretscan)** — a CLI that scans for accidentally committed secrets (API keys, tokens, private keys).

## Just for fun

- **[CursorNinja](https://github.com/Faneraiy14/CursorNinja)** — a Fruit Ninja clone played with the mouse cursor. Python + tkinter, zero dependencies.
- **[DesktopCat](https://github.com/Faneraiy14/DesktopCat)** — a cat that sits on your desktop, taps along to your keystrokes, and falls asleep when you stop. Python + tkinter, zero dependencies.
- **[tap-site](https://github.com/Faneraiy14/tap-site)** — a clicker game with a separate TypeScript backend and frontend.

## Security research

- **[obriycipher](https://github.com/Faneraiy14/obriycipher)** — a hand-rolled block cipher pulled out of a messenger app, honestly labeled as unsafe for real use (see its `SECURITY.md`).

## Contributions to other projects

- **[cyklokoalicia/OpenSourceBikeShare](https://github.com/cyklokoalicia/OpenSourceBikeShare)** — a real, live bike-sharing system in Bratislava. 9 merged PRs: introduced PHPStan static analysis (level 4) and fixed all 82 errors it found, then a string of real bugs found via code review and CI investigation — a `TypeError` crash on legacy credit-history rows, a coupon-generator bug that could silently issue fewer codes than requested (or collide on a `UNIQUE` column), missing `ext-intl` that broke ICU translations, and a Symfony security-patch regression that broke password-change sessions.
- **[modelcontextprotocol/php-sdk](https://github.com/modelcontextprotocol/php-sdk)** — the official PHP SDK for MCP. One merged PR (variadic tool parameters).
- **[sveneld/mailqueue](https://github.com/sveneld/mailqueue)** — a framework-agnostic mail queue package for PHP (Symfony/Yii2 adapters, retry-friendly delivery). 2 open PRs: raised PHPStan static analysis from level 8 to level 9, added CC/BCC recipient support across `EmailMessage` and every real transport.

## Code quality

Every PHP project below runs static analysis and an automated test
suite in CI on every push — not just "it works on my machine."

| Project | PHPStan | Tests |
|---|---|---|
| [NyxilumCMS](https://github.com/Faneraiy14/NyxilumCMS) | level 6 | PHPUnit, hits a real disposable MySQL DB |
| [wordpress-mcp](https://github.com/Faneraiy14/wordpress-mcp) | max | PHPUnit |
| [anylint](https://github.com/Faneraiy14/anylint) | max | PHPUnit, 111 tests (incl. a 15-language tree-sitter matrix) |
| [secretscan](https://github.com/Faneraiy14/secretscan) | max | PHPUnit, 27 tests |
| [envcheck](https://github.com/Faneraiy14/envcheck) | max | PHPUnit, 14 tests |

(PHPStan level is how strict the type-checking is — `max` catches
everything short of custom rule extensions; picked per-project at the
highest level where every finding is real, not a false positive from
a stub PHPStan can't see past.)
