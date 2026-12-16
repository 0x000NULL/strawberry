# Contributing to Strawberry

Strawberry is a from-scratch Game Boy Advance emulator in Rust. It's Fruit Basket No. 2. The first
goal was to boot and play Kingdom Hearts: Chain of Memories (USA). After that came the Zelda titles
and Initial D. That goal is met. `docs/ARCHITECTURE.md` is the design contract.
`docs/library-compat.md` is the per-title compatibility list. `docs/gui/` is the GUI design package.
DESIGN.md wins over the mockups, and the emulator's behaviour wins over both. `README.md` is the
user-facing overview.

## Ground rules

- GBATEK is the specification (https://problemkaputt.de/gbatek.htm). `scripts/fetch-tests.ps1`
  downloads it and splits the GBA chapters into `docs/gbatek/*.md`, which stay out of git. Read the
  relevant chapter before touching a subsystem. Never guess register semantics or timing.
- A milestone is done only when its gate passes headless through `cargo test`. Don't weaken, skip
  or special-case a test to pass it. Goldens in `tests/golden.toml` and `tests/compat.toml` are
  re-pinned only after reviewing the `--png`.
- ROMs and BIOS images are never committed. `Games/` and `tools/` are gitignored. Paths come from
  the environment: `GBA_ROM`, `GBA_BIOS`, `GBA_TESTS_DIR` (see `.env.example`).
- No BIOS image is needed. HLE is the boot path, and LLE runs if `GBA_BIOS` is set.
- Strawberry is interpreter only. Correctness comes first.
- The shared frontend crates are not vendored. Changes to `basket-ui`/`basket-app` happen in the
  fruit-basket repository (below).
- The Strawberry mark lives in `docs/branding/`, and README.txt there is the designer's note.
  `gba-frontend/src/brand.rs` parses its SVG. The names and marks are not MIT-licensed (see
  `NOTICE`).
- Commits are signed.

## Layout

```
gba-core/      no deps by default (feature `savestate` adds serde + bincode). cpu/ (ARM7TDMI), ppu/,
               apu/, bus/ (memory map, IO dispatch, resumable DMA exec, debug hooks), dma.rs, timers.rs,
               irq.rs, keypad.rs, cart/ (ROM, SRAM/Flash/EEPROM, GPIO: RTC + Boktai solar sensor),
               bios/ (LLE image + HLE SWIs; call.rs guest callbacks from HLE routines; sound/ the BIOS
               sound driver: work area, mixer, SoundGetJumpList track-command handlers), sched.rs,
               timing.rs, gba.rs (main loop), state.rs (savestates)
gba-ffi/       rlib: the Fruit Basket CORE-ABI (`fb_gba_*`) over gba-core + `savestate`. Pinned by git
               rev in fruit-basket-ios (rust/fbcore) and fruit-basket-android (rust/fbandroid): its ABI
               and gba-core's STATE_VERSION change only with a CORE-ABI bump agreed with both apps
               (docs/ARCHITECTURE.md). ci.yml checks it for aarch64-linux-android
gba-test/      lib: load_rom (.gba/.zip), fb_hash (xxh3-64), checks (jsmolka / mgba-suite), manifest
               schema, input scripts; bin: headless CLI; tests/roms.rs: cargo test driver
gba-frontend/  bin `strawberry`: app.rs (screens + game session), overlay/ (native 240x160 pause menu +
               toasts), screens/ (library, states, settings, bench), settings.rs, window.rs (resizable
               minifb, `--fullscreen` borderless window of the display's size, letterbox fast path,
               filters), input.rs (GBA button set + default layouts, the pad route to the pause menu),
               debug_ui.rs (hotkey map), brand.rs (the mark parsed from docs/branding, icons, handheld
               drawings), glue.rs (gba_core behind the generic traits), gba_copy.rs (save type names),
               pixels.rs (BGR555 table), pinned.rs (pinned render hashes and file texts), build.rs
               (exe icon + version block via basket-build). The generic half comes from fruit-basket
               (basket-ui, basket-app, basket-build), by git tag
docs/gui/      DESIGN.md, SCREENS.md, mockups/*.png, drawings/handheld-*.svg
docs/branding/ the Strawberry mark (SVG sprite, source of truth for brand.rs), wordmark, lockups, .ico,
               PNG icons, boards
tests/golden.toml   test-suite ROMs: check strategy + golden hashes
tests/compat.toml   commercial ROM goldens (skipped when Games/ is absent); `audio_frames_min` rows gate the sound driver
tests/inputs/       scripted input logs (khcom-newgame.toml, minish-newgame.toml, ...; triage.toml = the sweep's schedule)
scripts/fetch-tests.ps1   clones jsmolka/gba-tests + the mgba suite, downloads portable mGBA and GBATEK
scripts/gbatek-split.py   writes docs/gbatek from tools/gbatek.htm
scripts/compare-wav.py    aligns and compares a --pcm capture with a reference WAV (numpy/scipy)
scripts/build-mgba.ps1    clones mGBA 0.10.5 into tools/mgba-src and builds tools/mgba-wav.exe (headless libmgba audio capture)
scripts/mgba-wav/         the capture tools' CMakeLists.txt, main.c and mgba-ref.c (public libmgba API only)
scripts/compare-audio.py  records a title set with gba-test (full / PSG-only / FIFO-only) and mgba-wav, fits gains
scripts/compare-trace.py  walks gba-test's and mgba-ref's instruction streams: cycle offset changes up to the first divergence
scripts/triage.py         the library sweep (docs/library-compat.md)
tools/         gitignored: tests/, mgba/, gbatek.htm
```

## Commands

```powershell
scripts/fetch-tests.ps1                      # once; then set $env:GBA_TESTS_DIR = "<repo>\tools\tests"
cargo build --workspace
cargo test --workspace                       # unit tests + every [[rom]] in tests/golden.toml and tests/compat.toml
cargo run -p gba-test -- <rom|zip> --frames 32 --check jsmolka        # one test ROM
cargo run -p gba-test -- <rom|zip> --frames 600 --png out.png --dump-io
cargo run -p gba-test -- <rom> --frames 5 --trace trace.txt          # mGBA-format register trace
cargo run -p gba-test -- <rom> --frames N --watch 0x040000C4..0x040000C7 --watch-log   # log every write to a range (omit --watch-log to stop at the first)
cargo run -p gba-test -- <rom> --frames N --watch-read 0x04000000..0x040003FE --watch-log   # log every read of a range
cargo run -p gba-test -- <rom> --frames N --dump-mem 0x03007D80..0x03007E40   # word dump of guest memory at the end
cargo run -p gba-test -- <rom> --frames 1800 --pcm out.wav --stats-from 1200   # audio capture + underruns
cargo run -p gba-test -- <rom> --frames 1900 --fifo-stats 1800                # per-frame FIFO pushed/popped/underruns
cargo run -p gba-test -- <rom> --frames 1800 --pcm psg.wav --mute-channels 30 # PSG only (mask: 1 SQ1 2 SQ2 4 WAVE 8 NOISE 10 FIFO A 20 FIFO B)
scripts/build-mgba.ps1; python scripts/compare-audio.py --titles kh,minish    # reference audio comparison -> tools/audio-ref/report.md
cargo run -p gba-test -- <rom> --frames N --input s.toml --png o.png --png-at 900,1800   # pictures at given frames (o-900.png ...)
tools/mgba-ref.exe <rom.gba> N --input sched.txt --png 900,1800 m                        # mGBA's pictures at the same frames (m-900.ppm ...)
cargo run -p gba-test -- <rom> --frames N --poll 04000082,04000200   # log every change of these halfwords (mgba-ref --poll prints the same lines)
python scripts/compare-trace.py <rom.gba> --frames 30                 # where our instruction timing parts from mGBA's
cargo run -p gba-test -- <rom> --frames N --regs r.txt --trace t.txt --trace-cycles --trace-frames 150..152
cargo run -p gba-test -- <rom> --frames 300 --log-swi                         # every HLE SWI call (and sound-driver jump-list call) as a guest: line
cargo run -p gba-test -- <rom> --frames N --rtc "2026-06-01 12:00" --sun 8      # cartridge clock (default 2026-01-01 00:00) and solar light 0-10
cargo run -p gba-test -- <rom> --frames 27400 --input tests/inputs/khcom-newgame.toml --save-state kh.state
cargo run -p gba-test -- <rom> --frames 300 --load-state kh.state    # resume a savestate headless
cargo run -p gba-test -- <rom> --frames N --record                   # print a manifest stanza
cargo run --release -p gba-frontend                                   # the library (folders from settings / --library)
cargo run --release -p gba-frontend -- <rom|zip>                      # play straight away
cargo run --release -p gba-frontend -- <rom> --scale 3                # fixed 3x picture in a 720x480 window
cargo run --release -p gba-frontend -- <rom> --slot 2                 # start from state slot 2 (empty/broken: stderr line, fresh boot)
cargo run --release -p gba-frontend -- <rom> --fullscreen --exit-on-quit   # couch mode: borderless display-sized window (not saved), QUIT exits 0
cargo run --release -p gba-frontend -- <rom> --bench 1200             # headless speed
cargo test -p gba-frontend --release -- --ignored render_             # review renders of every screen -> target/ui-renders/*.png
$env:STRAWBERRY_PIN_RECORD=1; cargo test -p gba-frontend pinned_ -- --nocapture   # print pinned hashes (src/pinned.rs) + target/ui-renders/pinned/*.png
python scripts/triage.py Games --jobs 8                               # library sweep -> tools/triage/{triage.csv,triage.md,png/}
python scripts/triage.py --report tools/triage/triage.csv --doc docs/library-compat.md --notes tools/triage/notes.csv
```

Harness exit codes: 0 pass, 1 fail, 2 error. `GBA_TESTS_REQUIRED=1` turns the "GBA_TESTS_DIR unset"
skip into a failure. Give builds from concurrent shells their own `CARGO_TARGET_DIR` (e.g.
`target/integ`). That avoids the cargo lock.

Frontend keys (defaults, rebindable in Settings):

- keyboard: Z=A X=B A=L S=R Enter=Start RShift=Select arrows=D-pad
- gamepad: South=A East=B LB=L RB=R Start Select D-pad/left stick. Pad buttons rebind too, stored as
  `[gamepad]`.
- Guide or Select+Start held 1 s opens the pause menu
- Tab fast-forward
- Esc or P pause menu (resume / save / load / settings / bench / quit; SUN row on Boktai carts)
- = / - sun brighter / dimmer (Boktai)
- N frame-step
- F1/F3 save/load the current slot (`<rom stem>.s<N>.state`)
- F2 save states screen
- F5 write `.sav`
- F10 IO dump
- F11 screenshot
- F12 bench

Menus navigate with the GBA bindings (A confirm, B back, L/R pages, D-pad). Hidden `--exit-after N`
ends a windowed run and prints timing stats. The settings file lives in
`%APPDATA%\strawberry\settings.toml`. The library index and title captures are in
`%LOCALAPPDATA%\strawberry\`.

## Releasing

The full gate only runs locally. `ci.yml` only checks gba-ffi for aarch64-linux-android.
`release.yml` runs only the unit tests. So before a release commit, run this from the repo root:

```powershell
$env:GBA_TESTS_DIR = "$PWD\tools\tests"; $env:GBA_TESTS_REQUIRED = 1
cargo test --workspace --release                      # unit tests + golden_roms + compat_roms (~14 min)
cargo clippy --workspace --all-targets --release      # must exit 0 (style warnings exist; add no new ones)
```

Bump `[workspace.package] version` in `Cargo.toml`. Add the `## vX.Y.Z — date` section to
`CHANGELOG.md`, which becomes the release body. Commit (signed), then
`git tag -s vX.Y.Z -m "Strawberry X.Y.Z"` and push the tag. `.github/workflows/release.yml` runs the
unit tests. It builds the player with `--profile dist` for Windows x64, Linux x64, macOS x64 and
arm64. Then it attaches `strawberry-vX.Y.Z-<os>.{zip,tar.gz}` to the GitHub release. Each has the
binary + README, LICENSE, NOTICE, QUICKSTART and CHANGELOG, with a `.sha256` beside it. On a matrix
failure, fix the workflow, delete the tag locally and remotely, and push it again.

## fruit-basket (the shared frontend crates)

Its docs (https://github.com/0x000NULL/fruit-basket/tree/main/docs) are the reference for shared
dependency versions (DEPS.md) and the launcher contract (LAUNCHER-CONTRACT.md). They also cover the
ecosystem and its release process. Read them before a re-pin.

To work on both at once:

1. Point gba-frontend's three basket entries at a local checkout of fruit-basket with `path = ...`.
   This is local only, so do not commit it.
2. Keep `src/pinned.rs` green.
3. Tag fruit-basket and move gba-frontend's `tag = "..."` to it.

A pin that moves after a basket change is a regression, unless the change was meant to alter pixels.
Then re-pin both apps after reviewing the renders.

## Working on a subsystem

The code is split by directory: `cpu/`, `ppu/`, `apu/`, `gba-frontend/`, and the integration code.
The integration code is `bus/`, `gba.rs`, `sched.rs`, `timing.rs`, `dma.rs`, `timers.rs`, `irq.rs`,
`keypad.rs`, `cart/`, `bios/`, `cpu/regs.rs` and `gba-test`. The contracts those boundaries rely on
are documented at the top of each `mod.rs` and in `docs/ARCHITECTURE.md`. Keep them intact when
changing one side.

To debug:

1. Reproduce it headless with `gba-test`.
2. Narrow it with `--break`/`--watch`/`--trace`.
3. Add a unit test that pins the behaviour.
4. Fix it.

## Reference emulator

For playing by hand, use `tools/mgba/mGBA-0.10.5-win64/mGBA.exe` (portable, from `fetch-tests.ps1`).
For headless audio captures, use `tools/mgba-wav.exe`. It comes from `scripts/build-mgba.ps1`:
libmgba 0.10.5 built from source with MinGW gcc, static, no dependencies. Run it as
`tools/mgba-wav.exe rom.gba out.wav <frames> <rate> [inputs.txt]`, driven by
`scripts/compare-audio.py`. mGBA's HLE BIOS stubs the sound driver SWIs, so the six BIOS-driver
titles are silent there. Compare ROM-mixer titles only.

`tools/mgba-ref.exe` (same build) steps libmgba through its public API for traces and state. So
trace diffing works on Windows (`scripts/compare-trace.py`). It takes `.gba` files, not zips, and
`frame mask` schedules. `compare-trace.py`'s `schedule_from_toml` converts a script.

mGBA is not a timing reference. It scores 1768/2020 on the Timing rows, 639/936 on Timer count-up
and 3/12 on Misc edge. Strawberry passes 2020, 936 and 6 there. Use it for pictures, control flow
and state, not for cycle counts. Rule for the capture tools: read only mGBA's `include/`, CMake
files and `src/platform/`, never `src/gba/`.

## CI

`.github/workflows/ci.yml` runs on GitHub-hosted runners on every push to main and every pull
request. It checks gba-ffi for aarch64-linux-android. The ROM gates need test data and commercial
ROMs that CI does not have. So they run locally (above). `release.yml` runs on GitHub-hosted runners
on a `v*` tag. You can also run it by hand, which uploads artifacts only.
