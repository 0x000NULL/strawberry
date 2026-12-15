<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/branding/logo/png/strawberry-lockup-night@2x.png">
  <img src="docs/branding/logo/png/strawberry-lockup@2x.png" alt="Strawberry" width="534">
</picture>

# Strawberry

Strawberry is a Game Boy Advance emulator for Windows, macOS and Linux, part of Fruit Basket: 15 console emulators and one launcher; no BIOS file needed.

<img src="docs/media/hero.gif" alt="Strawberry running Mario Kart: Super Circuit" width="480">

[![Download the Fruit Basket launcher](https://img.shields.io/badge/download-Fruit%20Basket%20launcher-c0392b)](https://projects.ethanaldrich.net/fruit-basket/launcher/) [![Latest release](https://img.shields.io/github/v/release/0x000NULL/strawberry?label=release)](https://github.com/0x000NULL/strawberry/releases/latest) [![GitHub downloads](https://img.shields.io/github/downloads/0x000NULL/strawberry/total?label=GitHub%20downloads)](https://github.com/0x000NULL/strawberry/releases) [![License: MIT](https://img.shields.io/github/license/0x000NULL/strawberry)](LICENSE)

Or download Strawberry alone: https://projects.ethanaldrich.net/fruit-basket/strawberry/ · Compatibility list: https://projects.ethanaldrich.net/fruit-basket/strawberry/compat.txt.html

Formerly gbaemu.

Strawberry is a from-scratch Game Boy Advance emulator in Rust. It has an ARM7TDMI interpreter, the PPU, the APU,
DMA, timers, cartridge backup memory and a high-level-emulated BIOS, with a pure-Rust desktop player and a headless
test harness. It's built against the GBATEK hardware documentation.

Kingdom Hearts: Chain of Memories, the Zelda titles (Minish Cap, A Link to the Past & Four Swords, both Classic NES
Series games), Initial D: Another Stage and twenty-three more commercial titles (Final Fantasy, Mario, Crash, Need
for Speed, Max Payne, ...) get to controllable gameplay in scripted headless runs that are pinned in
`tests/compat.toml`.

A sweep of a 1,543-title library (`docs/library-compat.md`) boots 1,528 of them to a moving picture with sound. The
rest are menus the sweep doesn't answer, plus three open bugs. The BIOS sound driver (the m4a mixer and its
track-command routines) is emulated, so you don't need a BIOS image for music. The mgba test suite scores Timing
2020/2020, Memory 1552/1552, DMA 1244/1244 and Timer count-up 936/936.

## Download

There are ready-to-run builds for Windows, macOS (Intel and Apple Silicon) and Linux x64 on the
[Releases page](https://github.com/0x000NULL/strawberry/releases), as `strawberry-vX.Y.Z-<os>.zip` / `.tar.gz`. Each
one has the `strawberry` binary and `QUICKSTART.md`, which covers running it, the keys and where saves are kept. The
[Fruit Basket launcher](https://projects.ethanaldrich.net) also lists Strawberry (v1.7.0 and later, and it can launch
builds from v1.5.0 on).

## Build and run

Requires stable Rust (1.89+). No C toolchain, cmake or SDL is needed.

```powershell
cargo build --release --workspace
cargo run --release -p gba-frontend                              # opens the library
cargo run --release -p gba-frontend -- "path\to\game.gba"       # or play straight away (.zip containing one .gba also works)
```

The player is a small GUI that looks like a 2001 game box ("paper, ink, one red", see `docs/gui/`). It has:

- a library of cartridges, scanned from your game folders. You add folders in Settings or with `--library DIR`, and
  the folder of a ROM given on the command line is included.
- a pause menu drawn inside the frame (resume, save/load one of eight state slots, settings, bench, quit)
- a save states screen with film-strip thumbnails
- a settings manual (controls with keyboard and gamepad rebinding, picture size and filters, fast-forward limit,
  volume, BIOS, folders, audio device, autosave)
- a bench view for development (per-layer pictures, channel meters, a scanline event timeline, CPU registers and
  disassembly)

Saves are written next to the ROM as `<rom>.sav`. Save states are `<rom stem>.s1.state` … `.s8.state`, each with its
picture as `<rom stem>.s<N>.png` (an older single `<rom>.state` gets picked up as slot 1). Settings are in
`%APPDATA%\strawberry\settings.toml`, and the library index and title pictures are in `%LOCALAPPDATA%\strawberry\`
(`covers\<rom stem>.png` is a copy for the Fruit Basket launcher). You don't need a BIOS image. If you have one, set
`GBA_BIOS` to its path (or pass `--bios`, or pick it in Settings) and it's used in place of the built-in HLE.

## Screens

Renders of the player at its 1280×800 design size (`docs/screenshots/`, written by the render
tests below).

<table>
  <tr>
    <td><img src="docs/screenshots/01-library.png" alt="Library" width="600"><br>
      <b>Library.</b> Cartridges in a case, the chosen one in the handheld with its title picture.</td>
    <td><img src="docs/screenshots/01-library-empty.png" alt="Empty library" width="600"><br>
      <b>Empty library.</b> The Strawberry cartridge is what is in the console until you add games.</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/02-paused-main.png" alt="Pause menu" width="600"><br>
      <b>Pause menu.</b> Drawn inside the frame at native 240×160, scaled with the game.</td>
    <td><img src="docs/screenshots/03-save-states.png" alt="Save states" width="600"><br>
      <b>Save states.</b> Eight slots on film strips, a grease-pencil ring on the chosen one.</td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/04-settings.png" alt="Settings" width="600"><br>
      <b>Settings.</b> An open manual: rebind keys and pad buttons, picture, sound, system, saves.</td>
    <td><img src="docs/screenshots/D-bench.png" alt="Bench" width="600"><br>
      <b>Bench.</b> Developer view: layers, channel meters, a scanline timeline, CPU state.</td>
  </tr>
</table>

### Controls

| GBA | Keyboard | Gamepad |
|---|---|---|
| A / B | Z / X | South / East |
| L / R | A / S | LB / RB |
| Start / Select | Enter / Right Shift | Start / Select |
| D-pad | Arrow keys | D-pad or left stick |

You can rebind all of these in Settings. Every GBA button shows a keyboard keycap and a gamepad keycap, and you
click one and press the new key or pad button. The menus use the same bindings (A confirms, B goes back, L/R turn
pages).

Hotkeys:

- Esc or P: pause menu (on a gamepad: Guide, or Select+Start held for a second)
- Tab (held): fast-forward
- N: frame step
- F1 / F3: save / load the current slot
- F2: save states screen
- F5: write the `.sav` now
- F10: dump IO registers to the console
- F11: screenshot
- F12: bench
- = / -: more or less sunlight on the Boktai carts' solar sensor (also the pause menu's SUN row)

The window is resizable, and the picture is always drawn at a whole-number scale on a dark letterbox. Flags:

- `--scale N` fixes the picture at N× in a window of exactly that size
- `--fullscreen` covers the display with a borderless window for that run
- `--exit-on-quit` makes the pause menu's QUIT close Strawberry (exit code 0) and not open the library
- `--slot N` (1–8) starts the game from that save-state slot (an empty slot boots normally)
- `--no-resume` starts from power-on. A plain launch already does that. It's there for the launcher's Start fresh.
- `--no-audio` turns sound off
- `--fullspeed` removes pacing
- `--bench N` runs N frames headless and prints the speed

## Name and mark

Strawberry is Fruit Basket No. 2. The mark is a 16×16 sprite in four colours (cream, shade, ink and red), with
fifteen seeds on the outside. It's only shown at whole-number scales and it's never smoothed. The night variant has
the outline in cream and the seeds in red on a dark ground, and that's the one on the handheld's screen in the empty
library. The wordmark is Archivo ExtraBold at 72 % width, and over a game the pixel font takes its place.

Everything is in `docs/branding/`: the SVG mark, the wordmark and lockups with night versions, `.ico` and PNG icons,
the design boards, and `README.txt`, which is the designer's note. `gba-frontend/src/ui/brand.rs` parses the SVG
mark, so the file in `docs/branding/` is the one the player draws, on the window and in the exe's icon too.

<img src="docs/branding/boards/02-strawberry-mark.png" alt="The Strawberry mark: 16 by 16, four colours, fifteen seeds" width="800">

## Workspace

| Crate | Purpose |
|---|---|
| `gba-core` | The machine. No dependencies by default; the `savestate` feature adds serde + bincode. |
| `gba-test` | Headless harness (`gba-test <rom> --frames N ...`) and the `cargo test` ROM driver. |
| `gba-frontend` | The player (binary `strawberry`): window (`minifb`), software renderer (`tiny-skia`; text through basket-ui's `fontdue`), audio (`cpal`, through basket-app), gamepads (`gilrs`), pacing, saves, state slots, settings, icons. |

`docs/ARCHITECTURE.md` describes the design. GBATEK (https://problemkaputt.de/gbatek.htm) is the specification the
code was written from. `CONTRIBUTING.md` has the project rules and commands.

The generic half of the player (UI toolkit, audio, pacing, saves, slots, library) comes from
[fruit-basket](https://github.com/0x000NULL/fruit-basket), pinned by git tag. Its
[docs](https://github.com/0x000NULL/fruit-basket/tree/main/docs) cover the shared dependency versions, the launcher
contract and the ecosystem.

## Tests

```powershell
scripts/fetch-tests.ps1                     # clones jsmolka/gba-tests + mgba suite, downloads portable mGBA
$env:GBA_TESTS_DIR = "$PWD\tools\tests"
cargo test --workspace
```

`cargo test` runs:

- the core unit tests (390)
- the frontend's unit tests (113, six of them ignored by default).
  `cargo test -p gba-frontend --release -- --ignored render_` also writes review renders of every screen to
  `target/ui-renders/`.
- every ROM in `tests/golden.toml`: the jsmolka CPU, memory, BIOS, PPU and save suites, which all pass, and the
  thirteen mgba-suite sub-suites pinned at their scores
- the 69 commercial-ROM goldens in `tests/compat.toml`: scripted gameplay for the priority titles, plus 1500-frame
  rows for the titles whose music goes through the BIOS sound driver, which also require a minimum number of frames
  with audio

Commercial rows are skipped when the ROMs aren't under `Games/`, which is gitignored. The mgba suite ships as source
and needs devkitARM. `tools/tests/suite/suite.gba` is built with its `docker-build.sh`.

## Status

Everything that was planned is done except part of M8. Savestates, fast-forward, audio-clocked pacing and the
game-pak prefetch buffer are in. Per-instruction timing refinement is still deferred, and there's no runnable gate
for it beyond the mgba-suite scores above, which are pinned.

The BIOS is high-level emulated, including the sound driver that six library titles need, so you don't need a BIOS
image for anything the library does. Only the undocumented SWI 20h-24h entries aren't implemented, and no title
calls them.

Release speed is about 26x real time headless (1,590 fps on KH:CoM). Live audio has been verified on a real 48 kHz
device with zero underruns. Audio has also been compared against libmgba with a headless capture tool
(`scripts/build-mgba.ps1`, `scripts/compare-audio.py`). Strawberry's levels follow GBATEK's stated maxima and mGBA
mixes about 3 dB lower, which is a difference in convention and not a bug.

The player has launcher hooks (`--slot`, `--no-resume`, `--fullscreen`, `--exit-on-quit`, and a gamepad route to the
pause menu) for the Fruit Basket launcher's couch mode. Cartridges with a real-time clock (Pokémon Ruby, Sapphire and
Emerald, Rockman EXE 4.5, Boktai and others) read the computer's clock, and the Boktai solar sensor gets its light
from a 0-10 sun level.

Still open: the three boot bugs listed in `docs/library-compat.md`.

## Licence

MIT licensed (see `LICENSE`). The Fruit Basket and Strawberry names, marks and icons are not
covered by the MIT License; see `NOTICE`. `CONTRIBUTING.md` covers building, testing and the
project's rules.
