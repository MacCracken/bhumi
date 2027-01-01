# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.5.3] - 2026-12-31

### Fixed

- **The two Super keys were missing on agnos.** They come out of `bhumi_input_poll` as usages `0xE3` (left) and
  `0xE7` (right), down and up, as they already did on Linux. The kernel sends them as `E0 5B` and `E0 5C` from
  agnos 1.59.2; an older one sends nothing for them, and nothing changes there.
- **An extended key that fell on the edge of a drain was lost on agnos.** Its `0xE0` and its code are two bytes,
  and one `kbscan`#42 drain can end between them. The prefix was forgotten then, and the code read as a plain one
  that is no key. It is kept for the next drain now. With an arrow that was a missing step; with Super it would be
  a modifier that stays held.
- The agnos arm of `bhumi_input_poll` takes no more bytes than it asked for, whatever count the kernel answers.

No function joins or leaves the API. `dist/bhumi.deps` is unchanged, so a consumer can take it without moving its
own pin. In QEMU, `programs/input-demo.cyr` on agnos 1.59.2 names both keys, alone and in a chord.

## [1.5.2] - 2026-12-24

No code of the library changed. `dist/bhumi.cyr` differs from 1.5.1 in comments and its version line, and
`dist/bhumi.deps` is unchanged, so a consumer can take it without moving its own pin.

### Changed

- **Toolchain `6.7.18` → `6.7.24`.**
- **`lib/` re-synced to the 6.7.24 stdlib** (`cyrius lib sync --full`) and verified byte-identical to the
  installed snapshot: 124 files, 11 of them new and 92 of the other 113 changed. `cyrius.lock` is
  re-locked with it. The folded distlibs move with the snapshot:

  | Lib | 1.5.1 | 1.5.2 |
  |---|---|---|
  | sigil | 3.13.15 | 3.14.9 |
  | sankoch | 2.8.9 | 2.10.2 |
  | patra | 1.16.6 | 1.17.3 |
  | sakshi | 2.5.10 | 2.7.1 |
  | sandhi | 1.13.7 | 1.14.10 |
  | bayan | 1.11.1 | 1.11.7 (and `bayan-pdf`, a file of its own now) |
  | yukti | 2.3.18 | 2.5.1 |
  | yantra | 1.0.11 | 1.3.1 |
  | mabda | 4.2.0 | 4.5.4 |
  | niyama | 1.1.0 | 1.2.3 |
  | ganita | 1.2.15 | 1.5.1 |
  | vani | 1.2.10 | 1.3.2 |

  Nothing in bhumi's library or programs includes any of them. The new test below includes sigil.
- **The API gate covers the pointer.** `scripts/api-surface.sh` and `docs/api.md` list 84 functions and
  23 constants, up from 71 and 16. The 13 functions and 7 constants had all shipped by 1.4.3 without being
  added, so the gate would not have noticed one removed or renamed. `docs/api.md` still said that pointer
  input waits for a kernel syscall.
- `input-demo`, `scanout-demo` and `fbdev-probe` print corrected messages. `input-demo` told Linux users
  that there is no keyboard off agnos, which has not been true since 1.3.0.

### Added

- **`tests/sigil/cap_verify.tcyr`**: `bhumi_cap_verify` with sigil's own `ed25519_verify`. The main suite
  uses a stand-in that ignores the message, so it could not see whether bhumi passes the right bytes and
  length: with the length changed to 31, or the message left as zeros, its 337 assertions still pass, and
  the new test fails. sigil is brought in for that directory only (`tests/sigil/test.cyml`); the library
  carries no crypto, as before.

### Fixed

- **CI and the release workflow download the toolchain installer, then run it.** They piped `curl` into
  `sh`, which exits 0 on an empty script when the download fails.
- **The tests, the benchmarks and the fuzz harness exit through `SYS_EXIT`** instead of a literal 60,
  which is `winsize` on agnos. So does the fuzz harness when a property fails.
- **The main suite builds for agnos.** It named a function that only the Linux arm has; that group is now
  behind `#ifdef CYRIUS_TARGET_LINUX`.
- **Statements that were no longer true**, in the README, `docs/`, the comments and `CLAUDE.md`:
  - The roadmap listed Linux input as not built, pointer input as waiting for the kernel, and the
    signature hook as deferred. They shipped in 1.3.0 to 1.4.1, 1.1.4 and 0.5.1. What is left on Linux is
    named instead: the wheel, and closing a device that was unplugged.
  - `docs/api.md` said that Linux scans out through `mmap` (it is `pwrite` since 1.2.1) and that
    `bhumi_input_poll` answers 0 off agnos. ADR 0002 and ADR 0003 carry a note on what changed after them.
  - `docs/architecture/001` said that `cyrius test` makes a `[lib]` module's functions visible without an
    include. It does not, at 6.7.18 or 6.7.24: functions and constants both need it.
  - The README, `CLAUDE.md` and the getting-started guide said that `cyrius test` runs `tests/*.tcyr`. It
    runs every `.tcyr` under `tests/`, subfolders included, and so the new test too.
  - `CLAUDE.md` named the compiler `cc5` (it is `cycc`) and gave `var buf[N]` as N bytes everywhere (at
    module scope it is N 8-byte slots).

### Testing

- At 6.7.24: `cyrius test` passes 337 assertions in the main suite, as at 6.7.18, and 11 in the new one,
  on x86_64 and under qemu-aarch64. The 337 include 5 that need a `/dev/fb0` the user can open; without
  one, as in CI, the main suite has 332 at either toolchain. `cyrius fuzz` passes, also with `--poison`.
  `distlib --check` is current, `cyrius deps --locked` is clean and `diff -r` against the installed
  snapshot prints nothing. All six programs build for Linux and `--aarch64` and the five CI programs for
  `--agnos`, with no warnings.
- The agnos builds of the main suite (304 assertions, without the Linux-only ones), of the new test, of
  the fuzz harness and of four of the programs were run under mirshi, which emulates the agnos syscalls on
  Linux and has no framebuffer. They were not run on an agnos kernel.
- A program with only `dist/bhumi.cyr` and an empty `[deps].stdlib` builds and passes a pixel round trip
  on x86_64, under qemu-aarch64, and as an agnos build under mirshi.
- aethersafha 0.18.3 takes it unchanged: its x86_64 and agnos binaries are byte-identical to the ones built
  with 1.5.1, and its 39 test files pass.
- `cyrius audit` still exits 1 with the same two findings, 56 undocumented public functions and 5 lint
  warnings. Neither is a CI gate here.

### Performance

The toolchain made every row faster. User-space instructions and cycles for one operation, x86_64, loop
included, lowest of 9 alternating runs of the same loop: 1.5.1 at 6.7.18 against this tree at 6.7.24. The
host was busy, so cycles were counted and not time.

| Benchmark | instructions, 6.7.18 | 6.7.24 | cycles, 6.7.18 | 6.7.24 | Δ cycles |
|---|---:|---:|---:|---:|---:|
| `pattern_bars` 1280x720 | 305.0 M | 167.7 M | 124.1 M | 74.6 M | −40% |
| `pattern_xor` 1280x720 | 251.6 M | 145.6 M | 106.6 M | 64.9 M | −39% |
| `fb_clear` 1280x720 | 21.2 M | 15.7 M | 5.96 M | 4.67 M | −22% |
| `fb_set` | 198 | 103 | 78.6 | 46.3 | −41% |
| `kbd_diff` | 1,279 | 757 | 399 | 292 | −27% |
| `seat_can` | 143 | 74 | 53.9 | 31.7 | −41% |

`backend-demo` shrinks from 150,680 to 130,296 B on x86_64, 157,856 to 138,360 B on agnos and 203,840 to
199,928 B on aarch64. With `CYRIUS_DCE=1` it goes from 44,184 to 29,688 B on x86_64 and from 39,072 to
25,304 B on agnos.

## [1.5.1] - 2026-11-06

No source change and no API change. `dist/bhumi.cyr` differs from 1.5.0 only in its version line and
`dist/bhumi.deps` is unchanged, so a consumer can take it without moving its own pin.

### Changed

- **Toolchain `6.7.9` → `6.7.18`.** `src/`, `programs/`, `tests/` and `fuzz/` are untouched.
- **`lib/` re-synced to the 6.7.18 stdlib** (`cyrius lib sync --full`) and verified byte-identical to
  the installed snapshot: 113 files, 66 changed and none new. `cyrius.lock` is re-locked with it. Eight
  of the twelve folded distlibs move, and all twelve now match the newest tag in their sibling repos:

  | Lib | 1.5.0 | 1.5.1 |
  |---|---|---|
  | sigil | 3.13.11 | 3.13.15 |
  | sankoch | 2.8.3 | 2.8.9 |
  | patra | 1.16.0 | 1.16.6 |
  | sakshi | 2.5.8 | 2.5.10 |
  | sandhi | 1.10.9 | 1.13.7 |
  | bayan | 1.5.13 | 1.11.1 |
  | yukti | 2.3.16 | 2.3.18 |
  | yantra | 1.0.10 | 1.0.11 |
  | mabda | 4.2.0 | 4.2.0 |
  | niyama | 1.1.0 | 1.1.0 |
  | ganita | 1.2.15 | 1.2.15 |
  | vani | 1.2.10 | 1.2.10 |

  Nothing bhumi builds includes any of them.

### Testing

- At 6.7.18: `cyrius test` **337/337** (unchanged) and `cyrius test --aarch64` (qemu-aarch64)
  **337/337**, `cyrius fuzz` passes, `distlib --check` is current, `scripts/api-surface.sh` finds all
  71 functions and 16 constants, `cyrius deps --verify` reports 113 verified and 0 failed, and
  `diff -r lib ~/.cyrius/versions/6.7.18/lib` prints nothing. All six programs build for Linux and for
  `--aarch64`, and the five CI programs for `--agnos`, with no warnings. `smoke` runs on x86_64 and
  under qemu-aarch64, and `seat-demo` on x86_64. `cyrius fmt --check` is clean.
- **6.7.10–6.7.18's behaviour changes were reviewed against what bhumi uses.** bhumi has no structs,
  generics, floats, methods, tuples or `asm`, which rules out nearly all of them. Those that touch its
  surface:
  - `include` lines with text after the file name, and `enum` members with no separator, are refused
    now. Neither fires: a trailing comment is accepted, and every enum compiles.
  - `&x` is a byte pointer (6.7.11). bhumi's arithmetic does not move: a probe of `&x + n`, `n + &x`
    and `load8` through both gives the same results at 6.7.9 and 6.7.18, on x86_64 and aarch64.
  - `cyrius tests` is removed. CI calls `cyrius test`.
  - ⚠ The review covered the 8 per-release lists (each entry's lead, and in full those touching this
    surface) and every `⚠` / `⛔` line naming a tool or a bhumi stdlib leaf. The roughly 45,800-line
    range was not read line by line.
- **The agnos ABI is unchanged.** `lib/syscalls_x86_64_agnos.cyr` moves by 213 lines: new wrappers for
  #109–#111, which bhumi does not call, and a tighter socket-fd check. `fbinfo#38`, `blit#39`,
  `kbscan#42` and `ptrscan#98` keep their numbers there and in the agnos 1.57.17 kernel's own record,
  and disassembling `backend-demo-agnos` shows each issued once on both toolchains.
- **The aarch64 fix was re-proven at this pin.** The suite built with 6.7.18 and run under
  `qemu-aarch64 -strace` shows `pwrite64(4, …, 4, 8) = 4`, `pread64(4, …, 4, 8) = 4` and
  `ioctl(3, FBIOGET_VSCREENINFO, …) = 0`.
- **The bundle stands alone.** A program that includes only `dist/bhumi.cyr`, with `[deps].stdlib`
  empty, builds for x86_64, aarch64 and agnos, and passes a pixel round trip on x86_64 and under
  qemu-aarch64. The agnos build was not run.
- **aethersafha takes it unchanged.** On a scratch copy at its own 6.6.11 pin, with 1.5.1 resolved
  through its `path` dep, the x86_64 binary is **byte-identical** to the one built from tag 1.4.5
  (4,288,584 B), and `cyrius test` passes 33/33 files with the same per-file results. Its `--agnos`
  build is identical to the one against 1.4.6. ⚠ Other consumer pins were not tested.
- ⚠ `cyrius audit` still exits 1 with the same two findings: 56 undocumented public fns and 5 lint
  warnings. Neither is a CI gate here.
- Binaries grow **4.1 KB on x86_64**, **4.2 KB on `--agnos`** and 24 to 32 B on aarch64. On x86_64 that
  is unreachable stdlib: with `CYRIUS_DCE=1`, `backend-demo` goes 44,160 → 44,184 B.
  ⚠ **agnos's growth is not, and it is mostly not code either.** There `backend-demo` goes
  34,832 → 39,072 B with DCE on, but the segment table shows only **+616 B of text and +144 B of
  data**. Text crossed `0x7000`, which moved the data segment out one page, so the other ~3.5 KB is
  padding.

### Performance

Toolchain-only, with one small real gain. Twenty interleaved rounds per side on one host, tag 1.5.0 at
6.7.9 against this tree at 6.7.18; medians:

| Benchmark | 6.7.9 | 6.7.18 | Δ |
|---|---:|---:|---:|
| `pattern_bars` 1280x720 | 22.033 ms | 22.052 ms | noise |
| `pattern_xor` 1280x720 | 19.056 ms | 19.058 ms | noise |
| `fb_clear` 1280x720 | 963.859 µs | 962.128 µs | noise |
| `fb_set` | 13 ns | 13 ns | none |
| `kbd_diff` | 55.008 ns | 54.026 ns | **−1.8%** |
| `seat_can` | 9 ns | 9 ns | none |

`kbd_diff` is the one row that moved. Its ranges overlap (53.6–55.8 and 52.0–54.7 ns), but 6.7.18 was
slower in only 1 of the 20 pairs, against 8 to 14 on the other rows. Its figures come from the bench's
`[per op in ps: …]` lines, because the ns line rounds the change away. The cause was not traced.

## [1.5.0] - 2026-11-06

A minor bump with no source change and no API change. `dist/bhumi.cyr` differs from 1.4.6 only in its
version line and `dist/bhumi.deps` is unchanged, so a consumer can take it without moving its own pin.

### Changed

- **Toolchain `6.6.20` → `6.7.9`**, which crosses into cyrius's 6.7 language minor (real traits, and
  more below). `src/`, `programs/`, `tests/` and `fuzz/` are untouched.
- **`lib/` re-synced to the 6.7.9 stdlib** (`cyrius lib sync --full`) and verified byte-identical to
  the installed snapshot: 113 files, 67 changed and none new. `cyrius.lock` is re-locked with it. The
  folded distlibs move to the tags the 6.7.9 snapshot carries:

  | Lib | 1.4.6 | 1.5.0 |
  |---|---|---|
  | sigil | 3.13.10 | 3.13.11 |
  | sankoch | 2.8.1 | 2.8.3 |
  | patra | 1.15.2 | 1.16.0 |
  | sakshi | 2.5.7 | 2.5.8 |
  | sandhi | 1.10.8 | 1.10.9 |
  | bayan | 1.5.12 | 1.5.13 |
  | mabda | 4.1.7 | 4.2.0 |
  | yukti | 2.3.15 | 2.3.16 |
  | niyama | 1.0.13 | 1.1.0 |
  | ganita | 1.2.14 | 1.2.15 |
  | vani | 1.2.9 | 1.2.10 |
  | yantra | 1.0.8 | 1.0.10 |

### Testing

- At 6.7.9: `cyrius test` **337/337** (unchanged) and `cyrius test --aarch64` (qemu-aarch64)
  **337/337**, `cyrius fuzz` passes, `distlib --check` is current, `scripts/api-surface.sh` finds all
  71 functions and 16 constants, `cyrius deps --verify` reports 113 verified and 0 failed, and
  `diff -r lib ~/.cyrius/versions/6.7.9/lib` prints nothing. All six programs build for Linux and for
  `--aarch64`, and the five CI programs for `--agnos`, with no warnings. `smoke` runs on x86_64 and
  under qemu-aarch64, and `seat-demo` on x86_64. `cyrius fmt --check` is clean.
- **6.7.x's silent changes were checked against the code**, because a clean compile cannot show them:
  - ⛔ Until 6.7.3 the lexer dropped a lone `!`, so `if (!ok)` compiled as `if (ok)`, and from 6.7.3 it
    means what it says. A scan of bhumi's sources and bundle (19 files, strings and comments masked)
    finds **0** lone `!` and 83 `!=`, so no condition here inverts.
  - 6.7.8's `*p` through a narrow `*T` now reads and writes at the element's width. bhumi has no narrow
    typed pointers, slices or `bool` sites, so that, the signed-slice change and 6.7.3's checked `bool`
    writes do not reach it.
  - The newly reserved `trait`, `const`, `true`, `false`, `do` and `dyn` are not identifiers here.
  - `lib/fnptr.cyr`, one of the bundle's three leaves, changes `fncall8`'s stack order (6.7.6) and adds
    a cx arm. bhumi calls only `fncall4`.
- **The aarch64 fix was re-proven at this pin.** The suite built with 6.7.9 and run under
  `qemu-aarch64 -strace` shows `pwrite64(4, …, 4, 8) = 4`, `pread64(4, …, 4, 8) = 4` and
  `ioctl(3, FBIOGET_VSCREENINFO, …) = 0`.
- **The bundle stands alone.** A program that includes only `dist/bhumi.cyr`, with `[deps].stdlib`
  empty, builds for x86_64, aarch64 and agnos, and passes a pixel round trip on x86_64 and under
  qemu-aarch64. The agnos build was not run.
- **aethersafha takes it unchanged.** On a scratch copy at its own 6.6.11 pin, with 1.5.0 resolved
  through its `path` dep, the x86_64 binary is **byte-identical** to the one built from tag 1.4.5
  (4,288,584 B), and `cyrius test` passes 33/33 files with the same per-file results. Its `--agnos`
  build compiles and is identical to its build against 1.4.6. ⚠ Older consumer pins were not tested.
- ⚠ `cyrius audit` still exits 1 with the same two findings: 56 undocumented public fns and 5 lint
  warnings. Neither is a CI gate here.
- Binaries hold: x86_64 and aarch64 sizes are unchanged, and `--agnos` grows 16 B. With
  `CYRIUS_DCE=1`, `backend-demo` stays 44,160 B (host) and goes 34,816 → 34,832 B (`--agnos`).

### Performance

Toolchain-only, with no measurable change. Twenty interleaved rounds per side on one host, tag 1.4.6
at 6.6.20 against this tree at 6.7.9; medians:

| Benchmark | 6.6.20 | 6.7.9 | Δ |
|---|---:|---:|---:|
| `pattern_bars` 1280x720 | 21.050 ms | 21.028 ms | noise |
| `pattern_xor` 1280x720 | 18.158 ms | 18.191 ms | noise |
| `fb_clear` 1280x720 | 927.993 µs | 926.732 µs | noise |
| `fb_set` | 12 ns | 12 ns | none |
| `kbd_diff` | 53 ns | 53 ns | none |
| `seat_can` | 9 ns | 9 ns | none |

The first five rounds put `fb_clear` at +1.8%, so the run was extended: at twenty it is −0.1%, and
6.7.9 was the slower side in exactly 10 of the 20 pairs. ⚠ Five rounds cannot resolve a 2% change on
this row.

## [1.4.6] - 2026-11-06

⚠ **In code, this is tag `1.4.5` plus a toolchain move.** That tag sits on `21ca348`, the same commit
that added the two *Fixed* sections below under `[Unreleased]`, so those fixes already reached
consumers as 1.4.5 (aethersafha's lock pins that commit). This is the first section to name them.
In those two sections, "1.4.5" means the tree before `21ca348`.

### Changed

- **Toolchain `6.6.6` → `6.6.20`.** No source change: `src/`, `programs/`, `tests/` and `fuzz/` are
  untouched.
- **`lib/` re-synced to the 6.6.20 stdlib** (`cyrius lib sync --full`) and verified byte-identical to
  the installed snapshot: 113 files, 96 changed and 2 new (`poison`, `tls_hostid`). The folded
  distlibs move to the tags the 6.6.20 snapshot carries:

  | Lib | 1.4.5 | 1.4.6 |
  |---|---|---|
  | sigil | 3.12.18 | 3.13.10 |
  | sankoch | 2.8.0 | 2.8.1 |
  | patra | 1.14.3 | 1.15.2 |
  | sakshi | 2.5.2 | 2.5.7 |
  | sandhi | 1.9.17 | 1.10.8 |
  | bayan | 1.5.6 | 1.5.12 |
  | mabda | 4.1.4 | 4.1.7 |
  | yukti | 2.3.11 | 2.3.15 |
  | niyama | 1.0.11 | 1.0.13 |
  | ganita | 1.2.6 | 1.2.14 |
  | vani | 1.2.5 | 1.2.9 |
  | yantra | 1.0.5 | 1.0.8 |

- **`dist/bhumi.cyr` gains a `# Requires` block, and `dist/bhumi.deps` goes from 10 leaves to 3**
  (`alloc`, `syscalls`, `fnptr`). Cyrius 6.6.18 makes every bundle raw-includable and derives the
  sidecar by compiling it, and `distlib --check` reads an older bundle as STALE. Apart from the
  version line, the three `include` lines are the bundle's only change. The other seven leaves
  (`string`, `fmt`, `io`, `vec`, `str`, `assert`, `bench`) were never needed by the bundle, only by
  the in-tree programs, tests and benches, so `[deps].stdlib` keeps all ten.
  ⚠ **A consumer that got one of those seven only through this sidecar loses it on taking 1.4.6**
  and must declare it. aethersafha declares all ten itself.
- **`cyrius.lock` is new here.** `lib sync` writes it since cyrius 6.6.17, so `deps --verify` holds
  after a pin move (113 rows). The sibling repos track theirs.

### Testing

- At 6.6.20: `cyrius test` **337/337** (unchanged) and `cyrius test --aarch64` (qemu-aarch64)
  **337/337**, `cyrius fuzz` passes, `distlib --check` is current, `scripts/api-surface.sh` finds all
  71 functions and 16 constants, `cyrius deps --verify` reports 113 verified and 0 failed, and
  `diff -r lib ~/.cyrius/versions/6.6.20/lib` prints nothing. All six programs build for Linux and
  for `--aarch64`, and the five CI programs for `--agnos`, with no warnings. `smoke` runs on x86_64
  and under qemu-aarch64, and `seat-demo` on x86_64. `cyrius fmt --check` is clean.
- **The aarch64 fix was re-proven at this pin.** 6.6.18 reworked ESYSXLAT: literal numbers fold at
  compile time, and variable ones call one shared stub. bhumi's `pwrite64` / `pread64` numbers are
  variables, so they moved onto that stub. The suite built with 6.6.20 and run under
  `qemu-aarch64 -strace` still shows `pwrite64(4, …, 4, 8) = 4`, `pread64(4, …, 4, 8) = 4` and
  `ioctl(3, FBIOGET_VSCREENINFO, …) = 0`.
- **The bundle stands alone.** A program that includes only `dist/bhumi.cyr`, with `[deps].stdlib`
  empty, builds for x86_64, aarch64 and agnos, and passes a pixel round trip on x86_64 and under
  qemu-aarch64. The agnos build was not run.
- **aethersafha takes it unchanged.** On a scratch copy at its own 6.6.11 pin, with 1.4.6 resolved
  through its `path` dep, the x86_64 binary is **byte-identical** to the one built from tag 1.4.5
  (4,288,584 B), because the bundle moved only by a comment and three includes the consumer already
  has. `cyrius test` passes 33/33 files both ways, and the `--agnos` build compiles. ⚠ Older consumer
  pins were not tested.
- ⚠ `cyrius audit` still exits 1 with the same two findings as at 6.6.6: 56 undocumented public fns
  and 5 lint warnings. Neither is a CI gate here.
- Binaries **shrink 129.8 KB on aarch64**, from the ESYSXLAT rework, and grow **21.8 to 25.9 KB on
  x86_64** and **34.6 to 38.7 KB on `--agnos`**. With DCE off (the default) nearly all of that growth
  is unreachable stdlib: with `CYRIUS_DCE=1`, `backend-demo` goes 42,848 → 44,160 B (host) and
  33,024 → 34,816 B (`--agnos`).

### Performance

Toolchain-only, with no measurable change. Five interleaved rounds per side on one host, tag 1.4.5 at
6.6.6 against this tree at 6.6.20; medians:

| Benchmark | 6.6.6 | 6.6.20 | Δ |
|---|---:|---:|---:|
| `pattern_bars` 1280x720 | 21.604 ms | 21.585 ms | noise |
| `pattern_xor` 1280x720 | 18.694 ms | 18.704 ms | noise |
| `fb_clear` 1280x720 | 949.448 µs | 954.041 µs | noise |
| `fb_set` | 13 ns | 13 ns | none |
| `kbd_diff` | 53 ns | 54 ns | noise |
| `seat_can` | 9 ns | 9 ns | none |

The two sides' ranges overlap on every row. `kbd_diff` spread 53–54 ns on 6.6.6 and 53–55 ns on 6.6.20.

### Fixed — aarch64 Linux: the fbdev arm used x86_64 syscall numbers

- **Every fbdev present failed on aarch64 Linux.** `src/scanout.cyr` hardcoded `pwrite64` as 18,
  x86_64's number, but bhumi also builds with `--aarch64`, where 18 is `lookup_dcookie`. At the 6.6.6
  pin, `qemu-aarch64 -strace` shows `_bhumi_lx_pwrite` issuing
  `lookup_dcookie(3, …, 4, 8) = -1 errno=38` (ENOSYS), so `bhumi_output_present` returned -1 for every
  frame that had pixels to write. `pwrite64` now comes from a new pure table,
  `_bhumi_lx_nr_pwrite64(BHUMI_LX_ABI)`: 18 on x86_64, 68 on aarch64.
- **The `FBIOGET_VSCREENINFO` ioctl calls the stdlib's `sys_ioctl`**, whose per-target peer supplies 16
  or 29. ⚠ It already reached `ioctl` on aarch64, but only through cyrius's x86-compat ESYSXLAT row
  `16 → 29`, added in cyrius 6.5.38. On an older pin, raw 16 is `fremovexattr`.
- **`programs/fbdev-probe.cyr` had the same defect.** On aarch64 its `pread64` 17 ran `getcwd`
  (EFAULT), so it could not save the corner, and its restore `pwrite64` 18 ran `lookup_dcookie`. Its
  `open` 2 and `close` 3 worked only through ESYSXLAT's `2 → openat` and `3 → close` rows. It now
  calls `sys_open` / `sys_close`, and takes `pread64` / `pwrite64` from the same table
  (`_bhumi_lx_nr_pread64`: 17 / 67).
- **`BHUMI_LX_ABI` is set by a flat `CYRIUS_ARCH_X86` / `CYRIUS_ARCH_AARCH64` ladder** beside the four
  target arms, which stay flat, with no nesting (ADR 0003). The ladder also compiles on agnos and
  Windows, which are x86_64 too, so it names a syscall *table*, never a number. Only the Linux arm
  turns it into one, and agnos defines no `sys_ioctl`.
- **x86_64 is unchanged.** A scratch trace under `qemu-x86_64 -strace` shows the same `ioctl` /
  `pwrite64` / `open` / `close` / `pread64` calls before and after.
- Every number was checked against the host's kernel UAPI headers (`asm-generic/unistd.h`,
  `asm/unistd_64.h`) and cyrius's committed `tests/data/syscalls/{aarch64,x86_64}.tbl`. The native
  aarch64 numbers now issued (29, 56, 57, 67, 68) are not sources in the 6.6.6 ELF-aarch64 ESYSXLAT
  chain (read off a disassembled build), so they reach the kernel unrenumbered.
- No consumer floor change from this fix: `sys_ioctl` has been in the stdlib since cyrius 6.5.36, and
  the fix left `dist/bhumi.deps` alone (1.4.6's regeneration under *Changed* is separate). aethersafha
  was on 6.6.2 when this landed, and has since taken it on 6.6.11.
- The arm's header comment no longer says it uses `memcpy`. Nothing in `src/` has called it since
  1.2.1 dropped the mmap row copy.

### Testing — the aarch64 fix

- `tests/bhumi.tcyr` gains two `scanout.cyr` groups, 325 → **337** assertions:
  - the pure table: 18 / 68 and 17 / 67, and -1 for an unknown table;
  - a Linux-only round trip that checks the row this build picked against the kernel: `pwrite`
    through the arm's own `_bhumi_lx_pwrite` into an anonymous memfd, then read it back with
    `lseek` + `read` and with the table's `pread64`. No device, no file on disk.
- `cyrius test` **337/337**, and `cyrius test --aarch64` (qemu-aarch64) **337/337**. The suite built for
  aarch64 and run under `qemu-aarch64 -strace` shows `pwrite64(4, …, 4, 8) = 4` and
  `pread64(4, …, 4, 8) = 4`, and never writes to the `/dev/fb0` fd that the query test holds open. A
  scratch trace of the same round trip through the 1.4.5 arm read back 0 bytes on aarch64.
- `cyrius fuzz` passes. `cyrius distlib` + `scripts/api-surface.sh` finds 71 functions and 16
  constants, and `distlib --check` is current. All six programs build for Linux and for `--aarch64`,
  and the five CI programs for `--agnos`, with no warnings. `cyrius fmt --check` and `cyrius lint`
  are clean on the three touched sources, apart from the one pre-existing over-120-column line in
  `tests/bhumi.tcyr`.
- ⚠ `programs/fbdev-probe.cyr` was built for both arches but not run, because it writes to
  `/dev/fb0`. No aarch64 framebuffer has been driven yet.

### Fixed — comments and state notes that still described shipped work as pending (comment-only)

No code change: all eleven programs (six host, five `--agnos`) build byte-identical to 1.4.5, and
`dist/bhumi.cyr` differs only in comment lines. `cyrius test` 325/325 (unchanged), `cyrius fuzz`,
`cyrius distlib --check` and `scripts/api-surface.sh` pass. cyrlint's untracked deferrals across
`src/` and `programs/` go **5 → 0**, each resolved rather than cross-referenced, because in every
case the deferred work had already shipped.

- **`src/output.cyr`** — the header's `later bite` / `NOT yet` pair that 1.4.5 left for its own
  change. It said the scanout seam was "deliberately absent" because `blit#39` was "an unassigned
  gap", but M1 (0.2.0) shipped `src/scanout.cyr` on agnos `fbinfo#38` / `blit#39`. It now names that
  file, the Linux fbdev arm (1.2.0, `pwrite` since 1.2.1) and the macOS/Windows `-1` stub.
- **`src/input.cyr`** — `later bite`: the kernel drain shipped as `src/kbscan.cyr` (0.3.0) and
  `src/ptrscan.cyr` (1.1.4). The same header said `kbscan#42` hands ring-3 HID data (it hands Set-1
  scancodes; 1.1.0) and that pointer input was absent until an ABI landed (1.1.4, wheel 1.4.3).
- **`src/kbscan.cyr`** — `for now`: the button-mask note quoted aethersafha's *"left button only,
  for now"*, which aethersafha 0.16.24 retired by forwarding right and middle too. It now gives the
  durable reason for the bit order: agnos `#98`'s own `buttons` bitmap. The file header, which still
  described 8-byte HID reports and one syscall wrapper as the only target-specific code, now
  describes the Set-1 wire and the four arms.
- **`src/seat.cyr`** — `future bite`: the `BHUMI_CAP_SIG` verify hook shipped in 0.5.1 as the opt-in
  `bhumi_cap_verify`. The header and the `BhumiCap` layout note now say so.
- **`docs/development/state.md`** — the `src/kbscan.cyr` bullet still said HID reports and "host stub
  → 0", and the `src/ptrscan.cyr` bullet a "16-byte sample", MOTION/BUTTON only, and "Host arm
  returns 0". Both now cover the Linux evdev arms (keyboard 1.3.0, pointer 1.4.0, one shared drain)
  and the 1.4.3 wheel, including that the Linux arm synthesises a 16-byte record and so emits no
  SCROLL.

## [1.4.5] - 2026-09-26

### Changed

- **Toolchain `6.6.2` → `6.6.6`.** No source change. `dist/bhumi.cyr` differs from 1.4.4 only in its
  version line and `dist/bhumi.deps` is unchanged, so the consumer floor does not move: aethersafha,
  on tag 1.4.4 and pinned to 6.6.2, can take 1.4.5 without a pin change.
- **`lib/` re-synced to the 6.6.6 stdlib** (`cyrius lib sync --full`) and verified byte-identical to
  the installed snapshot: 111 files, 66 changed and 4 new (`alloc_cx`, `async_macos`, `boxed`,
  `hashseed`). The folded distlibs move to the tags the 6.6.6 snapshot carries:

  | Lib | 1.4.4 | 1.4.5 |
  |---|---|---|
  | sigil | 3.12.7 | 3.12.18 |
  | sankoch | 2.7.7 | 2.8.0 |
  | patra | 1.13.0 | 1.14.3 |
  | sakshi | 2.4.10 | 2.5.2 |
  | sandhi | 1.9.9 | 1.9.17 |
  | bayan | 1.4.1 | 1.5.6 |
  | mabda | 4.0.8 | 4.1.4 |
  | yukti | 2.3.2 | 2.3.11 |
  | niyama | 1.0.6 | 1.0.11 |
  | ganita | 1.0.4 | 1.2.6 |
  | vani | 1.1.3 | 1.2.5 |
  | yantra | 1.0.2 | 1.0.5 |

  ⚠ **The 1.4.2 and 1.4.4 bumps moved the pin but not these twelve.** Each refreshed only a handful
  of stdlib files, so every fold stayed as it was last vendored, under pins 6.4.71 to 6.5.20,
  behind even 6.6.2's own snapshot, and every build warned
  `./lib/ shadows version-pinned …/6.6.2/lib — 12 bundled lib(s) differ`. Nothing bhumi builds
  includes any of them (the ten declared leaves pull in none), so no artifact was affected. The
  warning is gone.

### Fixed

- **`--agnos` builds are warning-free.** Under 6.6.2 all five warned
  `undefined function '_agnos_getenv'`: the agnos `getenv` in `lib/io.cyr` forward-referenced
  `lib/args_agnos.cyr`, which nothing included, leaving a stub that traps if called. bhumi never calls
  `getenv`, so it was latent. 6.6.6's `io.cyr` includes its peer directly.

### Testing

- At 6.6.6: `cyrius test` **325/325** (unchanged), `cyrius fuzz` passes, `cyrius bench` runs, and
  `cyrius distlib` + `scripts/api-surface.sh` finds all 71 functions and 16 constants. All six
  programs build for Linux and the five CI programs for `--agnos`, with no warnings.
  `cyrius fmt --check` is clean.
- ⚠ `cyrius audit` exits 1 on both pins, reporting the same two findings: 56 undocumented public
  fns, and 5 lines over 120 characters (1 in `tests/bhumi.tcyr`, 4 in `fuzz/bhumi.fcyr`). Neither is
  a CI gate here. Separately, 6.6.6's cyrlint reports one more untracked deferral than 6.6.2's, the
  `NOT yet` at `src/output.cyr:12` (it folds case since 6.6.5). That header comment is stale anyway:
  it predates the scanout path and says `blit#39` does not exist. It is left for its own change.
- Binaries grow **+4.6 to +8.8 KB**. With DCE off (the default) most of that is unreachable stdlib:
  +6.5 KB in each Linux binary, +7.2 KB in each agnos one. With `CYRIUS_DCE=1`,
  `backend-demo` goes 42,192 → 42,848 B (host) and 32,472 → 33,000 B (`--agnos`).

### Performance

Toolchain-only. Three interleaved rounds per side on one host, the 1.4.4 tree at 6.6.2 against this
tree at 6.6.6; medians:

| Benchmark | 6.6.2 | 6.6.6 | Δ |
|---|---:|---:|---:|
| `pattern_bars` 1280x720 | 21.469 ms | 21.868 ms | +1.9% |
| `pattern_xor` 1280x720 | 18.696 ms | 18.895 ms | +1.1% |
| `fb_clear` 1280x720 | 946.677 µs | 945.497 µs | noise |

The two pattern paints are slower in every round; their ranges do not overlap. `fb_clear`'s 6.6.2
rounds spread 942–963 µs, wider than the change.

⚠ **The nanosecond rows do not compare across these pins.** 6.6.5's `bench.cyr` rounds per-op
values half-up where 6.6.2 truncated them, which alone moves a row by up to 1 ns. `fb_set` reads
12 → 13 ns, but 6.6.6 measures it at 12.879 ns, which 6.6.2 would have printed as 12. `kbd_diff`
(53 → 54 ns) and `seat_can` (9 ns on both) moved by no more than that. 6.6.6 also prints a
`[per op in ps: …]` line under each of those rows.

## [1.4.4] - 2026-09-11

### Changed

- **Toolchain `6.5.27` → `6.6.2`.** No source change; the value form needed none.
  Build, tests, and any bench/fuzz/distlib target the repo ships re-verified at the new pin.

## [1.4.3] - 2026-08-27 — the mouse wheel reaches userland

### Added

- **`BHUMI_EV_SCROLL` (kind 3)** — bits 0-23 carry the wheel delta as s24, summed since the last
  drain, positive = wheel-up (the sign agnos reports in HID report byte [3]).
  `bhumi_scroll_event(wheel)` / `bhumi_scroll_delta(ev)`.
  ⚠ **A separate kind, not a field on `BHUMI_EV_MOTION`.** A consumer that folded the two would drag
  the cursor down the screen on every notch; one that ignores this kind behaves exactly as before.
- **`bhumi_ptr_record_ok(n)`** — is a kernel record of `n` bytes usable. See below.

### Changed

- **`bhumi_pointer_poll` asks agnos `#98` for 20 bytes and accepts 16.** agnos 1.56.49 grew the
  ptrscan record opt-in per call (`+16 s32 wheel`), so a newer kernel supplies the wheel and an older
  one writes the 16 bytes it always did.
- **`bhumi_ptr_decode(rec, n, out, max_ev)`** takes the record length. The wheel at `+16` is read only
  when the kernel actually wrote 20 bytes.

⛔ **Asking for 20 and DEMANDING 20 are different, and the difference is the mouse.** A pre-1.56.49
kernel returns 16; rejecting that would stop pointer input entirely rather than merely losing the
scroll. The wheel is an optional field, so its absence is a missing field and not a failed read.

⚠ The wheel slot is zeroed before every call. The frame slot is uninitialised and an older kernel
never writes `+16`, so without that a kernel with no wheel support would appear to report one.

### Testing

325 assertions (was 320). The wheel decode, its sign round-trip through the s24 pack, zero
suppression, and the shared event budget across all three kinds.

⛔ **`bhumi_ptr_record_ok` exists because the rule it encodes was untestable where it lived.** The
accept-16 comparison sat inside `bhumi_pointer_poll`, behind a syscall no host suite can drive:
tightening it to reject 16 left **320/320 green** for a change that would have killed the mouse on
every older kernel. Mutation-verified now — the same tightening fails.

## [1.4.2] - 2026-08-17

### Changed

- cyrius pin 6.5.20 -> **6.5.27**, matching the rest of the AGNOS desktop stack. Artifact byte-identical.

## [1.4.1] - 2026-08-12 — the extended keys, which evdev numbers its own way

⭐ **Arrows, Home/End/PgUp/PgDn, Insert/Delete, RCtrl/RAlt, Meta and Menu now arrive on Linux.** All of
them were silently dropped through 1.3.0-1.4.0. Verified in QEMU: `up left home delete esc` produced
usages **82 80 74 76 41** — exactly HID Up, Left, Home, Delete, Esc.

⛔ **Why the existing table could never have worked here.** Linux `KEY_*` base codes ARE Set-1 make
codes, which is why the base plane needed no work at all — and that success is exactly what made the
gap easy to miss. The extended plane is where the equivalence stops: Set-1 encodes those keys as a
**0xE0 PREFIX plus a byte** (Up is `E0 48`) and `_bhumi_set1_ext_to_hid` is keyed on that second byte,
but **evdev never emits a prefix** — it gives one flat number (`KEY_UP` is 103). So the table could not
match on this arm no matter what was pressed.

⇒ `_bhumi_evdev_ext_to_hid`, keyed on evdev's own numbering, tried after the base table declines.
⚠ It lives inside the Linux arm, not beside the Set-1 tables agnos shares, because it is not Set-1.

### ⭐ The load-bearing test is DISJOINTNESS, not the mappings

22 new assertions (288 → **310**), and the ones that matter most assert the base table answers **0**
for `KEY_UP`/`KEY_LEFT`/`KEY_LEFTMETA`. Had it answered anything, these keys would be **MIS-mapped
rather than dropped** — a wrong key delivered, which is far worse than a missing one and invisible in
a log. The base table tops out at 0x58 (F12), which is why the fallback is safe; that was checked
before being relied on, not assumed.

## [1.4.0] - 2026-08-12 — the Linux POINTER, and two latching bugs that hid it

⭐⭐ **Mouse motion and buttons on Linux.** Proven in a QEMU guest through the *emulated USB mouse*:
QMP `input-send-event` → evdev → bhumi → the consumer, which reported `pointer motion received --
the cursor is live` and `pointer button click routed`. ⭐ **Quantitative, not just "it moved"**: the
cursor started centred at (640,400), the injected deltas summed to (+400,+300), and the screendump put
it at **(1040,700)** — exactly the delta.

### Added — the pointer half of the evdev arm

⛔⛔ **ONE DRAIN FEEDS BOTH STREAMS, BECAUSE ON LINUX IT MUST.** On agnos the keyboard (`kbscan #42`)
and pointer (`ptrscan #98`) are separate syscalls over separate rings, so two drains are correct there.
On Linux **they share one fd and a read CONSUMES** — whichever poll ran first would swallow the other's
records and the second would see an idle device. `_bhumi_lx_drain` reads once; keys are QUEUED and the
pointer is FOLDED, and each caller collects its own share.
⭐ **The Linux arm owns only the fold.** `_bhumi_ptrscan` synthesises the same 16-byte record agnos's
kernel returns, so `bhumi_ptr_decode` — pure, already unit-tested, zero-suppressed — is reused
unchanged. Motion is a relative delta, so the useful unit is the sum since the last read; that is
precisely what agnos's `hid_process_mouse_report` does for us there and bhumi does for itself here.
⚠ Bit 0 is LEFT, because the consumer already assumes it (`input_btn_transitions(..., 1)`).
⚠ `buttons_seen` is OR-only and is what catches a click that begins and ends inside one frame.

### ⛔⛔ Fixed — the device scan LATCHED, twice, and each time it silently lost input

- **(1) Scan-once.** The first poll happens milliseconds after boot, **before USB enumeration
  finishes**, so with `-device usb-kbd` the scan found nothing, set its done-flag and never looked
  again. Every keystroke lost, compositor reporting nothing wrong. Invisible on the i8042 keyboard,
  which exists from reset — so the bug appeared only when the guest was given a *more realistic* device.
- **(2) Retry-while-empty.** The obvious fix retried only while ZERO nodes were open. That still fails
  the ordinary USB case: the **mouse enumerated first**, the count went above zero, the scan latched,
  and the keyboard node was never opened. Measured exactly that — motion arriving, Esc never.
⇒ Rescan on a fixed cadence regardless of count, with a per-index mask so a rescan opens only what is
new. Late enumeration and hotplug share one mechanism; cost is 24 `open` attempts once per 60 polls.
⚠ A node that DISAPPEARS is not reaped — unplugging is still unhandled.

## [1.3.0] - 2026-08-12 — the Linux KEYBOARD, over evdev

⭐⭐ **A real keypress reaches a consumer on Linux.** `src/kbscan.cyr` grows a `CYRIUS_TARGET_LINUX`
arm reading `/dev/input/event*`. Proven end to end in a QEMU guest, through the *emulated input
device* rather than by poking the consumer: QMP `send-key esc` → i8042 → Linux `atkbd` → evdev →
bhumi → **HID usage 41 (0x29 = Esc)**, which ended aethersafha's unbounded session at frame 2729.
⭐ **Negative-controlled**: the identical run with no key sent ran 20 s and never quit.

### Added — the evdev arm

- ⭐ **The code mapping was free.** Linux `KEY_*` base codes ARE AT/XT Set-1 make codes (`KEY_ESC` 1,
  `KEY_Q` 0x10), so the existing `_bhumi_set1_to_hid` translates them with no second table.
- ⚠ **NO capability probe.** The obvious design asks each node `EVIOCGBIT` whether it is a keyboard —
  an ioctl plus a bitmask struct. Opening every node and keeping only `EV_KEY` records gets the same
  answer with no ioctl, and a mouse contributes nothing until we want its buttons.
- ⛔ **Autorepeat (value 2) is DROPPED.** bhumi's model is a press/release edge; forwarding a repeat as
  another press delivers a key the user never pressed again, and a consumer diffing press/release
  state would see an impossible double-down. Repeat is policy, and policy does not belong in a drain.
- ⚠ A failed open is the normal case for most nodes, and for every node when the user is not in the
  `input` group — silent by design, because a compositor logging 24 permission failures per start
  trains its operator to ignore the log.
- ⚠ Reading evdev does not consume from other readers, so this cannot steal keystrokes from a shell
  sharing the console.

### ⛔ NOT covered, and do not assume otherwise — the extended plane

`_bhumi_set1_ext_to_hid` is keyed on **0xE0-prefixed** Set-1 codes and **evdev never emits a 0xE0
prefix** — it gives flat numbers (`KEY_UP` is 103, not `E0 48`). **Arrows, RCtrl/RAlt/Meta,
Home/End/PgUp/PgDn and Insert/Delete are dropped as unmapped.** A second table keyed on evdev's own
numbering is the fix; until then the Linux keyboard is the base plane only.

### Changed — `bhumi_input_poll` is four flat arms

Same shape as `src/scanout.cyr`'s seam and for the same reason: `#ifndef CYRIUS_TARGET_AGNOS` also
matches Linux, so a Linux arm cannot sit beside it without two definitions of one function.
⚠ `prev` is now unused (it belonged to the HID-diff path) but stays in the signature — it is public
API and a consumer's `bhumi_input_init(prev)` buffer is harmless.

⚠ **Pointer input on Linux is NOT in this release.** `_bhumi_ptrscan` is still the `0` stub off agnos;
evdev `EV_REL`/`EV_KEY` button records arrive on the same nodes this arm already opens, so it is a
follow-on rather than new plumbing.

## [1.2.1] - 2026-08-12 — the Linux arm only worked on one driver, and one machine could not show it

⛔⛔ **1.2.0's fbdev arm displayed NOTHING on any driver whose fbdev emulation is a shadow buffer** —
which is most of them. It mapped `/dev/fb0` `MAP_SHARED` and stored into the mapping. That is correct
on **amdgpu**, whose fbdev is backed by real scanout memory, and 1.2.0's proof was sound *for that
driver*: 64/64 sentinel pixels through an independent fd on a 2560x1440 console. It is wrong
everywhere else: on `simpledrm` (and anything on `drm_fbdev_shmem`) an mmap store lands in a shadow
page that reaches scanout only when the fbdev is **damaged**, and a store damages nothing. Every
syscall succeeds, `bhumi_output_present` returns 0, and the screen never changes.

⚠ **A silent, total failure that a green self-check cannot see** — and note that 1.2.0's oracle was
already the strict kind (an external fd, deliberately, so `MAP_PRIVATE` could not fool it). It still
missed this, because the second reader went through the same shadow. **One machine was the blind spot,
not one weak test.**

### Fixed — `pwrite`, on every driver, and the mapping is gone

⭐ Measured in a QEMU guest on `simpledrmdrmfb`, one variable at a time: a full-screen **mmap** fill
left the framebuffer byte-identical to the firmware splash (0.011 non-black); the same pixels via
**pwrite** rendered perfectly (1.000). ⛔ `fsync` is not an escape hatch — it returned 0 and flushed
nothing; there is no cheap portable flush for an mmap'd fbdev.
⛔ **And the first experiment nearly gave the wrong answer.** A probe that wrote the top half with
`pwrite` and the bottom with `mmap` showed BOTH halves and read as "mmap works" — the pwrite had
damaged the fbdev and the resulting flush carried the whole shadow, mmap'd pixels included. Two paths,
one flush, one false conclusion. Re-running with mmap on *both* halves is what settled it.

⭐ **One syscall for the common case.** A full-screen present at x=0 whose source pitch equals the
framebuffer's is contiguous on both sides, so the whole frame goes in a single `pwrite` — 1 syscall
instead of `rows` (1 rather than 1440 at 2560x1440). Partial and offset blits fall back to per-row.
Short writes are looped, not treated as errors: abandoning the remainder would tear the frame in a way
that looks like a renderer bug rather than an I/O one.
⚠ Re-verified on amdgpu after the change — `fbdev-probe` still passes 64/64, so the fix is not a
regression on the driver 1.2.0 was proven against.
⚠ The MAP_PRIVATE warning that dominated 1.2.0's notes is retired along with the mapping; the lesson
is kept in-file, because the stdlib's `mmap_file_rw` is still MAP_PRIVATE for whoever maps next.

### Known operational constraint — the fbdev must be ACTIVELY DRIVEN

⚠ Discovered while building the QEMU harness, and it is a property of the platform rather than a bug:
userspace writes to a shadow-buffer fbdev are flushed only while something is driving it. A guest
booted `console=ttyS0` alone, or with `quiet`, never lets fbcon do its first draw — and then **even
`pwrite` never reaches scanout**. Both were measured with one variable changed. Consequence for
consumers: bhumi's fbdev arm needs an active, driven VT, which is a second reason not to point it at a
box whose console a display server has taken over.

## [1.2.0] - 2026-08-12 — Linux is a real display target, and there are pixels on the screen

⭐⭐⭐ **bhumi scans out on Linux.** `src/scanout.cyr` grows a `#ifdef CYRIUS_TARGET_LINUX` arm: geometry
from sysfs, pixels through an `mmap` of `/dev/fb0`. Verified on a 2560x1440 amdgpu console —
`geometry 2560x1440 pitch 10240 bpp 32 pxfmt 1`, **64 of 64 sentinel pixels observed through an
independent fd**. Charter change recorded in
[ADR 0003](docs/adr/0003-linux-is-a-real-display-target-fbdev-first.md); operator decision, 2026-08-12.

⛔ **What this actually unblocked.** Nothing above the seam was broken. aethersafha's compositor already
ran a full frame on Linux — AF_UNIX wire, surface dispatch, window mint, composite, chrome, damage band,
teardown, two real clients connected and presented — and produced a **correct frame in RAM that nothing
scanned out**, because these two functions returned -1. The whole Linux desktop was blocked on them.

### Added — the Linux fbdev arm

- **Geometry from sysfs, not an ioctl.** `/sys/class/graphics/fb0/{virtual_size,stride,bits_per_pixel}`
  fills every field of the existing 24-byte struct as plain text — no `fb_var_screeninfo` layout risk.
- **Exactly one ioctl, for the one thing sysfs cannot answer.** `FBIOGET_VSCREENINFO` reads the
  `red`/`blue` bit offsets to derive `pixel_format`. ⚠ Assuming BGRX would silently swap red and blue on
  any framebuffer that is not the DRM default — a wrong picture, not an error. Fails soft to BGRX.
- **32bpp only**, refused otherwise rather than converted; the pixel contract is XRGB8888.
- **Four flat guards** — `CYRIUS_TARGET_{AGNOS,LINUX,MACOS,WIN}`. cycc predefines exactly one via an
  if/else ladder whose own comment states agnos is *not* `CYRIUS_TARGET_LINUX`. ⛔ Nested `#ifdef` is
  used nowhere in this ecosystem and was not introduced. macOS/Windows keep the -1 stub **as a
  decision** — they have their own desktops.
- ⛔ **No new stdlib dependencies.** `[deps].stdlib` is unchanged, so "flat domain module, no stdlib
  includes" stays honest.

### ⛔⛔ Two traps this could have shipped with, both avoided by measurement

- **`MAP_SHARED`, never `MAP_PRIVATE`.** The stdlib's own `mmap_file_rw` (`lib/mmap.cyr:100-104`) passes
  **MAP_PRIVATE**. On a framebuffer that is a copy-on-write mapping: every write succeeds, no error is
  reported anywhere, and **nothing ever appears on the screen**. Reusing the convenience wrapper was the
  obvious move and would have produced a backend that passed every self-check while displaying nothing.
  ⇒ the arm calls `mmap` directly. This is also why the probe's oracle is external (below).
- **`memcpy` is a BYTE loop** (`lib/string.cyr:55-62`). A 2560x1440 present is 14.7 MB — **14.7 million
  iterations per frame**. aethersafha measured this exact class of per-pixel overhead at 12.72 ns/px
  against 1.03 ns/px for a flat row walk, a 12.3x difference for byte-identical stores. ⇒ `_bhumi_lx_row`
  copies 8 bytes at a time with a 4/1-byte tail.

### Added — `programs/fbdev-probe.cyr`, whose oracle is deliberately external

⛔ **The obvious probe is worthless here.** Blit a sentinel, read it back through bhumi's own mapping,
compare — that passes even under MAP_PRIVATE, because the write and the read hit the same private page.
A readback through the instrument under test cannot see the defect the instrument has. ⇒ the probe
re-opens `/dev/fb0` on a **separate fd** and `pread`s, sharing no page tables with the mapping.
⚠ It also saves and restores the 8x8 corner it uses, so running it on a live console leaves the screen
byte-identical. Exit codes distinguish *no framebuffer* (1, the correct answer on CI) from *the blit did
not reach the device* (3), because "no pixels" has more than one cause.

### Changed — the unit suite no longer writes to your screen

⛔ Two assertions — `present -1 on non-agnos host` and `query -1 on non-agnos host` — became **failures by
succeeding**: query answered 24 and present answered 0, because it had genuinely scanned out. ⚠ The
failure was the mild half. `present` on a box with a live `/dev/fb0` **writes to the physical display**,
so `cyrius test` painted an 8x8 block onto the operator's screen. **A unit test must not have a side
effect you can see.** The `present` assertion is gone (the device path belongs to the probe, run on
purpose); `query` is kept but asserts the *contract* — either -1 or a complete, self-consistent struct —
because its honest answer differs between a dev box and CI, and asserting one value is what made the old
test wrong.

⭐ **39 new assertions over the pure half**, which is the half CI can actually run: sysfs parsing
(including a lone `"2560"` with no comma, which must be REJECTED — accepting it would store height 0 and
scan out nothing, silently), integer parsing, pixel-format derivation from bit offsets, struct packing,
and blit clipping to both edges. **288 passed, 0 failed** (was 247).

⭐⭐ **And three more device-touching sites the first pass missed**, found by audit rather than by a
failing test — because they *passed*. `tests/bhumi.tcyr` asserted `bhumi_seat_present(seat, fb, t) ==
bhumi_output_present(fb)` and the backend equivalent, calling the device op on **both sides** of the
comparison, and `fuzz/bhumi.fcyr` called `bhumi_backend_present` **every iteration of the fuzz loop**.
Free while both sides answered -1; on a live fbdev that is two real blits per assertion and thousands
per fuzz run, all reporting success. ⇒ authorized cases now assert the **gate predicate**
(`bhumi_seat_can`) or pass a **null fb** so the gate is exercised and the device is not; DENIED cases
still go through `present`, deliberately, since the gate returns before the device is reached — which
also proves the denial short-circuits rather than blitting first.
⭐ **Gated by measurement, not by inspection**: a `dd` of `/dev/fb0` before and after `cyrius test`
now compares **byte-identical**.

### Changed — toolchain pin 6.5.13 → **6.5.20**

Latest. `cyrius lib sync --full` (107-file snapshot) and `dist/` regenerated at the new pin.
⚠ Also fixes a header that was wrong **at its own tag**: `git show 1.1.5:dist/bhumi.cyr` reads
`# Version: 1.1.4`, so anyone consuming the published 1.1.5 bundle read the wrong version out of it.
(HEAD already carried the corrected header; it was the tag that shipped stale.)

### Changed — the charter, in every place that asserted it

`docs/development/roadmap.md`'s *"Out of scope (for v1.0): Non-AGNOS targets"* is **struck** (written out,
not deleted — that line and ADR 0001's matching clause were the whole reason the frames went nowhere),
and ADR 0001 is marked **partially superseded**: its agnos decision stands unchanged and only the
non-agnos clause is reversed. ⚠ Blanket-marking 0001 "Superseded" would have implied the agnos mechanism
had changed, which it has not.

## [1.1.5] - 2026-08-09 — two frames that were being written past

### Fixed — two function-local `var X[N]` sizings, both writing past their own frames

⛔⛔ The same Cyrius trap twice: **function-local `var X[N]` allocates N BYTES**, not N u64s.
- `programs/backend-demo.cyr` declared `var evs[32]` — 32 bytes — and then authorised
  `bhumi_backend_poll(be, &evs, 32, now)` to write **32 events = 256 bytes** into it, 224 past the end and
  straight over `frame`, `fb`, `be`, `now` and the return address. Invisible on the host, because the
  non-agnos `_bhumi_kbscan` arm returns no events — but CI cross-compiles this for agnos, where the very
  first poll drains the whole agnsh-prompt scancode backlog. Now `var evs[256]`.
- `tests/bhumi.tcyr`'s pointer-decode block had `var prec[2]` for a **16-byte** kernel record (and wrote
  `store32(&prec + 12, ...)` into it) and `var ptev[4]` for a 32-byte event budget — roughly 40 bytes of
  its own frame overwritten. ⚠ The asserts passed anyway, which is the worst form of this bug: a green
  test standing on a corrupted stack. Now `[16]` and `[32]`.

⚠ Both found by an adversarial audit of the pointer chain, not by a failing test — neither could fail on
the host, and the one that could fail on agnos is an acceptance artifact nobody runs there.

## [1.1.4] - 2026-08-08 — the POINTER seam: `ptrscan #98`, a kind-tagged event, and a capability gate

### Added — `src/ptrscan.cyr`, the pointer counterpart to `kbscan.cyr`

⭐ **One merged sample, not a stream.** agnos `ptrscan #98` returns a 16-byte record — `s32 dx`, `s32 dy`
(**positive = DOWN**), `u32 buttons` (current level), `u32 buttons_seen` (OR since the last drain) — and
`bhumi_pointer_poll` decodes it into events. Pointer motion is a RELATIVE DELTA, so the useful unit is
the sum since you last asked; the kernel folds every HID report and this reads the fold. Streaming raw
reports would have moved the coalescing hazard into userland instead of fixing it. ⚠ `buttons_seen` is
what lets a click that starts *and finishes* inside one frame survive.

⛔ **It must never share the scancode pipe, at either end.** A one-pixel-right motion is `dX = 0x01`, and
`0x01` through `_bhumi_set1_to_hid` is HID `0x29` = **Escape**, which aethersafha maps to quit — so
pointer bytes on `kbscan #42`'s ring would mean *moving the mouse closes the desktop*, and that ring also
feeds cyrius-doom. Separate syscall, separate ring, separate decode.

### Added — an event KIND tag, with KEY as kind 0

⛔ **The batch is now MIXED, and an untagged pointer event reads as a keystroke.** `bhumi_key_usage` is
the low byte of dx, and `bhumi_key_pressed` is bit 8 of dx — so a horizontal motion of **297 px**
(`0x129`) is a *pressed* Escape, the same quit, one layer up. ⚠ Derived rather than assumed: a first test
used dy=41 and passed with the guard removed, because dy lives in bits 24-47 and cannot reach bit 8. Kind lives in bits
56-59 and **KEY is 0**, chosen so every event this library has ever produced is **bit-for-bit unchanged**
and no existing producer needed an edit (asserted directly: `bhumi_key_event(1, 0x29) == 0x129`).
`BHUMI_EV_MOTION` carries dx/dy as **signed 24-bit** fields — Cyrius has no sized ints, so the sign is
masked in and extended out by hand; without that, `dx = -1` becomes `+16777215` and the cursor teleports
right instead of moving one pixel left.

### Added — `BHUMI_DEV_POINTER = 4` is activated, and the drain is gated on it

⭐ **Pointer events are opt-in, structurally.** Every capability minted anywhere in this tree today is
`OUTPUT|INPUT` = 3, so a consumer that has not asked for `BHUMI_DEV_POINTER` receives exactly what it
received before. The **gate**, not consumer discipline, is what makes a mixed batch safe to ship.
⚠ Pointer events ride the SAME batch as keys — a second poll would double the syscall count per frame and
let the streams desynchronise, so a click could be delivered against a different frame than the motion
that positioned it. `max_ev - w` is the shared budget `kbscan.cyr` already uses.

### ⚠ A sizing trap this release had to survive, recorded because it will recur

`bhumi_pointer_poll`'s kernel record buffer is `var rec[16]` — **16 BYTES**. It was briefly `var rec[2]`,
carrying a comment that read *"function-local: 2 * 8 = 16 bytes"*: that is the **module-scope** rule
(`var X[N]` = N*8), applied to a **function-local** (where `var X[N]` = N bytes). A 16-byte kernel write
therefore landed in a 2-byte frame slot. agnos had the identical mistake in `#98`'s own buffer.

⚠ **The symptom pointed away from the cause**: buttons worked and motion did not, so the chain read as
half-plumbed and the hunt went through QEMU mouse selection, `info mice`, and the syscall's reachability
first. The tell in hindsight is that the two fields reading as garbage were the FIRST two — the ones
inside a 2-byte slot's blast radius. ⚠ No host test can reach this line: it is the one that talks to the
kernel, and the off-target arm returns 0.

⇒ When declaring a buffer for a fixed-size ABI record, write the BYTE COUNT and say so. Never compute it
as `n * 8`, and re-derive from scope rather than trusting a nearby comment.

### Changed — cyrius pin 6.5.5 → **6.5.13**

`sys_ptrscan` / `SYS_PTRSCAN` land there. ⚠ `src/ptrscan.cyr` is also added to `[lib].modules`: that list
is what `cyrius distlib` concatenates for consumers, so omitting it would have shipped a materialized
`lib/bhumi.cyr` with no pointer code and no error.

**Tests** 220 → **247 asserts**, mutation-verified in both directions: dropping the s24 sign extension
fails 6 (including `dx = -1` reading as 16777215), and collapsing the kind tag fails 4 — among them the
line that exists for exactly this, *"dy=41 is tagged MOTION, not read as HID 0x29 (Escape)"*.

## [1.1.3] - 2026-08-02

### Fixed — ⛔ `bhumi_output_query` RETURNED THE KERNEL'S 0 WHILE PROMISING 24, so every agnos caller read success as failure

agnos `#38 fbinfo` fills the 24-byte geometry struct and returns **0** — the display band's usual
0-ok convention (`agnos kernel/core/syscall.cyr`). This function's own doc comment has always said
*"Returns bytes written (24) on success"*, and its agnos arm was `return _bhumi_kfbinfo(info);` —
the kernel's 0, straight through.

⛔ **Every consumer in the ecosystem tests `== BHUMI_FBINFO_SIZE`**, so on agnos every one of them
treated a perfectly good answer as "no framebuffer": `aethersafha`'s `ae_query_geometry` fell back
to its hardcoded **1280x720** on a panel whose scanout is **800x600**, and `programs/scanout-demo`
and `programs/backend-demo` would never have printed geometry on agnos either.

⚠ **The consequence was silent and it defeated a fix written specifically to prevent it.**
aethersafha 0.10.0 shipped "THE COMPOSITOR WAS SIZED 1.6x WRONG FOR THE PANEL", whose entire point
was to stop assuming 1280x720 and *ask* — and the asking never worked on hardware. `#39 blit` clips
rather than errors, so a 1280x720 desktop on an 800x600 surface just shows its top-left corner with
nothing logged.

⚠ **Invisible off agnos, which is why it survived every test.** On a host `_bhumi_kfbinfo` returns
-1, which is *also* `!= 24`, so the fallback is correct there and the suite agrees. Only the agnos
arm was wrong, and only an iron burn could show it: the 2026-08-02 archaemenid boot printed
`gpu: console geometry matched to surface 800x600` and then, four lines later, the compositor
printing `1280` / `720`.

**Fix:** the translation moves into the portable half via a new pure `_bhumi_fbinfo_rc(rc)` —
negative stays -1, anything else becomes `BHUMI_FBINFO_SIZE`. One place knows the kernel's
convention, and callers get the contract that was always documented.

⭐ **`_bhumi_fbinfo_rc` is deliberately free of `#ifdef` so the host can assert it** (3 new cases,
220 tests total). The bug's whole shape was "the only wrong arm is the one no test machine runs", so
the mapping is now factored to exactly where a test can reach it.

## [1.1.2] - 2026-08-02

### Changed — cyrius pin 6.4.71 -> 6.5.5

Toolchain catch-up across the whole desktop stack, cut together so the next burn runs binaries built
by ONE compiler rather than 6 different ones.

⚠ **The pin was documentation, not enforcement.** `cyrius build` compiles with the INSTALLED `cycc`,
prints a `toolchain drift` warning, and carries on — so this project was already being built by 6.5.5
before this bump. Verify provenance with `~/.cyrius/versions/<pin>/bin/cyrius` when it matters.

⭐ What the gap actually contained, for a reader deciding whether to care:
- **6.5.1** made overload-suffix arity a hard **error** where it used to warn. Latent arity
  mismatches are now build failures instead of silently-wrong code — good, and the reason this
  sweep surfaced real defects elsewhere in the stack.
- **6.4.75** fixed `fn_table` growth past 8192 silently corrupting six fn-indexed side tables.
- **6.5.0** added file-scoped `private` / per-item `public` — the first real answer to this
  ecosystem's duplicate-`fn`-silently-shadows hazard.
- **6.4.82** completed the agnos GPU syscall wrapper band to `#82`-`#95`, so `sys_gpu_shader_op`
  (#92) and `sys_gpu_modeset_op` (#93) no longer need a raw `syscall()` behind an `#ifdef`.

### Verification

Host + `--agnos` builds green; 1 suite passes; `distlib` regenerated.

## [1.1.1] - 2026-07-23

### Changed — cyrius pin 6.3.34 → 6.4.71

Toolchain refresh across the draw stack. Materialised `lib/` re-synced (`cyrius lib sync --full`).
No source change; build + tests green at the new pin.

## [1.1.0] — 2026-07-08

Keyboard input now works on agnos. First backward-compatible feature release
since the 1.0 API freeze (one added public function; the 70 frozen symbols are
untouched).

### Fixed

- **agnos keyboard input.** `bhumi_input_poll` decoded 8-byte USB **HID reports**
  on every target, but agnos `kbscan`#42 delivers raw AT/XT **Set-1 scancodes**
  (the same pipe cyrius-doom's `input_poll` drains). So keyboard input through
  bhumi never produced correct events on agnos. `bhumi_input_poll` now branches by
  target: agnos → Set-1 decode; host → the HID-report path (a no-op — no
  keyboard). The host HID decode (`bhumi_input_process`) is unchanged.

### Added

- **`bhumi_scancode_process(raw, n, out, max_ev)`** (`src/kbscan.cyr`) — a pure,
  host-testable AT/XT **Set-1 scancode** decoder: make/break (bit 7) +
  `0xE0`-extended → the same normalized HID-usage key events
  (`bhumi_key_event`) the compositor already consumes. Tables derived from the
  AT/XT Set-1 layout + the USB HID Usage Table (Keyboard/Keypad page `0x07`);
  covers the main block, the function row (F1–F12), and common extended keys
  (arrows / nav / RCtrl / RAlt). The Set-1 counterpart to `bhumi_input_process`.
- New **"Set-1 scancode decode"** test group (Tab/Esc/F4–F6, a letter, a `0xE0`
  arrow, multi-key, break codes) — suite **217/217**.

### Validated

- On real agnos (QEMU + KVM + `qemu-xhci`/`usb-kbd`): a `sendkey tab` produced
  HID usage `0x2B` in the aethersafha compositor loop and drove its focus — the
  full chain (usb-kbd → xHCI → `hid_poll` → `kb_buf` → `kbscan`#42 → Set-1
  decode → HID usage → `input_map`). Multi-key delivery reliability under a
  ring-3 render loop is a separate agnos-kernel concern (xHCI-HID service), not
  bhumi's.

## [1.0.0] — 2026-07-02

**First stable release.** All six v1.0 criteria are met — the final one, a live
downstream consumer, closed by **aethersafha 0.1.0** wiring bhumi in as its
platform backend. The public API (70 functions, [`docs/api.md`](docs/api.md)) is
frozen and CI-enforced; a compositor now drives real pixels-out, events-in, and a
capability-gated seat through bhumi.

The sovereign replacement for the Linux DRM/KMS + libinput + logind backend trio,
built greenfield from a `cyrius init` scaffold across M1–M4:

- **Output** — `BhumiFb` framebuffer → agnos `fbinfo`#38 / `blit`#39 ([ADR 0001](docs/adr/0001-scanout-via-agnos-fbinfo-blit.md))
- **Input** — USB HID keyboard → `kbscan`#42 (report-diff decode; no PS/2)
- **Seat** — capability-gated device access, one active seat, no logind/uids ([ADR 0002](docs/adr/0002-seat-lean-capability-enforcer.md))
- **Backend** — the single `BhumiBackend` handle a compositor drives a frame loop against

Verified: 200 assertions + fuzz (200k iters) + a pre-release adversarial review;
five programs cross-compile `--agnos`; security audit clean (0 critical/high);
benchmarks captured. Deferred to future releases: pointer input (awaits a kernel
pointer syscall) and multi-seat orchestration.

### Changed
- No API changes since 0.7.0 — 1.0.0 promotes the frozen 0.7.0 surface to stable.

## [0.7.0] — 2026-07-02

**Public API frozen.** The 70-function surface is now a stable, documented,
machine-enforced contract.

### Added
- `docs/api.md` — the frozen public API reference: 70 functions + semantic
  constants across output / scanout / pattern / input / kbscan / seat / backend,
  grouped by module with signatures.
- `scripts/api-surface.sh` — enforces the frozen surface against `dist/bhumi.cyr`
  (hardcoded manifest, so a deletion can't silently pass), wired into CI as the
  "API surface (frozen)" gate. Removing or renaming a public symbol now fails the
  build. Satisfies the v1.0 API-frozen criterion.

## [0.6.0] — 2026-07-02

### Added
- `docs/benchmarks.md` — captured microbenchmarks for the hot paths on a
  Ryzen 7 5800H: `seat_can` gate 9 ns, `fb_set` 13 ns, `kbd_diff` 59 ns,
  `fb_clear` 975 µs/720p-frame, pattern generators ~20 ms/frame (per-pixel,
  diagnostic). Satisfies the v1.0 benchmarks criterion.
- `tests/bhumi.bcyr` — expanded from pattern-only to also benchmark `fb_clear`,
  `fb_set` (bounds-checked pixel), `kbd_diff` (HID decode), and `seat_can` (the
  gate), with a noop clock baseline.

## [0.5.1] — 2026-07-02

### Added
- `bhumi_cap_verify` — optional capability-provenance verification, the reserved
  `BHUMI_CAP_SIG` hook anticipated by [ADR 0002](docs/adr/0002-seat-lean-capability-enforcer.md).
  `bhumi_cap_signed_bytes` serializes a capability's authenticated fields
  (subject|devices|expiry|issuer, 32 bytes LE) and `bhumi_cap_verify(cap,
  verify_fn, pubkey)` calls a **caller-supplied** Ed25519 verifier (e.g. sigil's
  `ed25519_verify`) through a function pointer — bhumi embeds no crypto and no
  keystore. Plus `bhumi_cap_set_sig` / `bhumi_cap_sig`. Opt-in: the default seat
  gate stays possession-based. Adds the `fnptr` stdlib dep. +12 tests (200).
- `docs/audit/2026-07-02-audit.md` — the first formal security audit (adversarial
  review + code-pattern scan + fuzz + cross-target ABI verification). 0
  critical/high; F-1 (null-capability crash) fixed in 0.5.0; F-2 (lean-enforcer
  trust) documented and mitigated by the new verify hook. Satisfies the v1.0
  "security audit pass" criterion.

## [0.5.0] — 2026-07-02

**M4 — Assembled backend.** output + input + seat fold into one `BhumiBackend`
handle a downstream consumer drives a frame loop against — the last roadmap
milestone. This makes bhumi a *usable* backend rather than three modules.

### Added
- `src/backend.cyr` — the assembled backend: the single `BhumiBackend` handle
  aethersafha instantiates. `bhumi_backend_open(cap, w, h)` folds a primary
  framebuffer (M1), an input cursor (M2), and an owned foreground seat (M3) into
  one handle; the frame-loop API — `bhumi_backend_fb` / `_poll` / `_present`,
  with `_activate` / `_deactivate` for VT-switch — routes every device op through
  the seat gate, so a backgrounded backend is DENIED.
- `programs/backend-demo.cyr` — the M4 acceptance artifact: an aethersafha
  stand-in driving a `poll → draw → present` frame loop through one handle, then
  a backgrounded frame DENIED. The `--agnos` build emits all three device
  syscalls (`fbinfo`#38, `blit`#39, `kbscan`#42).
- `tests/bhumi.tcyr` — +15 assertions over `backend.cyr` (open/geometry, gated
  frame-loop ops, VT-switch DENIED, scoped-capability, null-cap safety); 188.
- `fuzz/bhumi.fcyr` — extended with the backend gate (backgrounded ⇒ DENIED).

### Fixed
- `bhumi_backend_open` / `bhumi_cap_subject` — null-capability crash. A null `cap`
  (e.g. `bhumi_cap_new` returned 0 on OOM) was dereferenced at address 0 instead
  of returning 0 per contract. Both now guard `cap == 0`. Found by the
  pre-release adversarial review.

### Removed
- `bhumi_scaffold_ok` — the M0 scaffold sentinel in `src/main.cyr`, retired now
  that `src/backend.cyr` provides the real public surface.

## [0.4.0] — 2026-07-02

**M3 — Seat (capability-gated device access).** The sovereign logind/DRM-master
replacement: device access is gated on a capability held by the active seat — no
uids, no logind, no setuid helper. bhumi *enforces* capabilities; sigil issues and
kavach sandboxes ([ADR 0002](docs/adr/0002-seat-lean-capability-enforcer.md)).

### Added
- `src/seat.cyr` — the seat / device-access gate. A `BhumiCap` (subject, device
  bitmask, expiry, issuer, reserved signature slot) and a `BhumiSeat` (id, active,
  held cap); every device op routes through the gate — `bhumi_seat_present` /
  `bhumi_seat_poll` succeed only for an **active** seat holding a capability that
  grants that device and hasn't expired, else `BHUMI_SEAT_DENIED`. A background
  seat cannot read keystrokes or touch the framebuffer.
- `src/seat.cyr` — `BhumiSeatMgr`, a registry over N seats that guarantees
  **exactly one active seat** across arbitrary hand-offs: `bhumi_seatmgr_switch`
  deactivates the current foreground before activating the target,
  `bhumi_seatmgr_release` drops to no-foreground (locked). `bhumi_seat_handoff`
  remains the pairwise primitive.
- `programs/seat-demo.cyr` — the M3 acceptance artifact: two seats + capabilities;
  the trace shows device access following the foreground across switches, with
  background seats DENIED. Pure/portable (host + agnos).
- `tests/bhumi.tcyr` — +56 assertions over `seat.cyr` (capability scope/expiry,
  active-AND-capability gate, hand-off, gated present/poll, seat-manager
  single-active + capacity); 173 total.
- `fuzz/bhumi.fcyr` — extended with the seat gate: random switch/release/grant
  sequences hold at-most-one-active, manager/active consistency, and
  background-always-denied (200k+ iterations).

## [0.3.0] — 2026-07-02

> ⚠ **HEADING RESTORED 2026-08-12.** Tag `0.3.0` exists and ships M2, but this section had **no
> heading of its own** — the M2 narrative sat orphaned inside the 0.4.0 entry, so the file read as if
> 0.3.0 had never been released. "CHANGELOG complete from 0.1.0" is a v1.0 criterion; it was not met.

**M2 — Input (keyboard).** The compositor's events-in path: drain the USB/xHCI
HID keyboard via the agnos `kbscan`#42 syscall and normalize it into a key-event
stream. Keyboard-only — agnos exposes no pointer syscall yet, so pointer input is
deferred (agnos has no PS/2 and never will). Verified cross-target; on-hardware/
QEMU acceptance via `input-demo` is the downstream step (see roadmap M2).

### Added
- `src/input.cyr` — the HID-decode half of the input module. A normalized
  key-event model (`bhumi_key_event` + `bhumi_key_{pressed,usage}`) over **USB
  HID usage codes** (Keyboard/Keypad page 0x07), and `bhumi_kbd_diff`, which
  diffs two 8-byte HID boot keyboard reports into press/release events — release
  is *derived* from report state (HID reports are state-based), not a wire
  signal. Handles modifiers (0xE0-0xE7), held keys, and empty/rollover slots.
  bhumi emits physical key events; layout/keysyms stay in the compositor.
- `src/kbscan.cyr` — the kernel-drain half. Pulls HID reports via `kbscan`#42
  and runs them through the decoder: `bhumi_input_poll(prev, out, max)` drains +
  diffs, `bhumi_input_process` is the pure host-tested report-stream core,
  `bhumi_input_init` seeds the held report. The `sys_kbscan` wrapper is behind
  `#ifdef CYRIUS_TARGET_AGNOS`; the host stub returns 0. Verified cross-target:
  the `--agnos` build emits `syscall` `eax=42`.
- `programs/input-demo.cyr` — the M2 acceptance artifact: on agnos it polls the
  keyboard and prints each key (down/up + HID usage, Esc quits); off agnos it
  explains itself and exits. Builds `--agnos`; emits `kbscan`#42 + `sleep_ms`#41.
- `tests/bhumi.tcyr` — +31 assertions over `input.cyr` / `kbscan.cyr` (event
  packing, report diff for press/release/modifiers/held-keys/rollover, drain
  processing of multi-report buffers, host-stub poll); 117 total.
- `fuzz/bhumi.fcyr` — extended with the HID report decoder: random 8-byte reports
  through `bhumi_kbd_diff` hold the event-count bound, usage/pressed validity, and
  self-diff-is-empty invariants (200k+ iterations).

## [0.2.0] — 2026-07-02

**M1 — Output.** The compositor's pixels-out path: allocate a software
framebuffer, draw into it, and scan it out to the agnos display. Code-complete
against the real kernel ABI and verified cross-target; on-hardware/QEMU visual
acceptance is the downstream step (see roadmap M1).

### Added
- `src/output.cyr` — the pixel-production half of the output module: a
  heap-owned software framebuffer (`BhumiFb`) in XRGB8888. Public surface:
  `bhumi_fb_new` / `bhumi_fb_{width,height,pitch,format,bpp,pixels,size}`,
  bounds-checked `bhumi_fb_set` / `bhumi_fb_get` (out-of-bounds rejected, never
  clamped), `bhumi_fb_clear`, and the `bhumi_xrgb` pixel packer.
- `src/scanout.cyr` — the kernel handoff completing the output path. Scans a
  `BhumiFb` out to the display via the agnos `fbinfo` (#38) and `blit` (#39)
  syscalls: `bhumi_output_present(fb)` (origin blit, `dstxy=0`),
  `bhumi_output_query(info)` + `bhumi_fbinfo_*` geometry accessors, and
  `bhumi_output_format_ok(info)` (BGRX byte-order check). The two kernel
  wrappers are behind `#ifdef CYRIUS_TARGET_AGNOS`; non-agnos hosts get stubs
  returning -1, keeping everything above them portable and host-tested. Verified
  cross-target: the `--agnos` build emits `syscall` with `eax=38`/`eax=39`. See
  [ADR 0001](docs/adr/0001-scanout-via-agnos-fbinfo-blit.md).
- `src/pattern.cyr` — bring-up test patterns over a `BhumiFb`: SMPTE-style
  100% color bars (`bhumi_pattern_bars`, with public `bhumi_bar_color` /
  `bhumi_bar_index`) and a grayscale XOR gradient (`bhumi_pattern_xor`, with
  public `bhumi_xor_value`). (Solid fill is `bhumi_fb_clear`.)
- `programs/scanout-demo.cyr` — the M1 acceptance artifact: queries the display
  geometry (720p fallback off-agnos), draws color bars sized to the screen, and
  presents them. On a real/QEMU agnos target the console shows the bars.
- `tests/bhumi.tcyr` — 84 assertions across `output.cyr` / `pattern.cyr` /
  `scanout.cyr` + edge cases (+ smoke = 86 total on `cyrius test`): geometry &
  dim rejection, set/get bounds, clear, bar table/paint, XOR values, fbinfo
  struct parsing, format compatibility, present/query guards, 1×1 + max-dim
  boundaries, uneven bar widths, present-flag masking.
- `fuzz/bhumi.fcyr` — property fuzz over the public output surface (`cyrius
  fuzz`): framebuffer bounds round-trip, `bhumi_xrgb` masking, bar-index range,
  pattern-pixel and fbinfo accessor invariants. Holds to 200k+ iterations.
- `tests/bhumi.bcyr` — real benchmarks: 720p `pattern_bars` / `pattern_xor`
  full-framebuffer paint throughput (replaces the no-op stub).
- `docs/adr/0001-scanout-via-agnos-fbinfo-blit.md` — ADR for the scanout ABI
  decision. `docs/architecture/001-cyrius-test-const-visibility.md` — why a
  `.tcyr` must source-include `src/main.cyr` to name a module constant.
- CI: an `--agnos` cross-compile gate (smoke + scanout-demo) and a `cyrius fuzz`
  step, so the agnos scanout path and the invariants can't regress unseen.

### Changed
- Toolchain pin `cyrius.cyml [package].cyrius` 6.3.5 → 6.3.34 and re-vendored
  `lib/` via `cyrius lib sync` (agnos surface 1.45.16 → 1.51.0), bringing the
  `sys_fbinfo`/`sys_blit` wrappers and retiring the pin-drift warning.

### Removed
- `tests/bhumi.fcyr` — misplaced no-op scaffold stub (`cyrius fuzz` reads
  `fuzz/*.fcyr`); replaced by the real `fuzz/bhumi.fcyr`.

## [0.1.0] — 2026-06-29

### Added
- Initial project scaffold (`cyrius init --lib --agent`, pin 6.3.5).
- Project identity: sovereign userland **platform backend** for the AGNOS
  compositor (aethersafha) — the replacement for the Linux DRM/KMS + libinput
  + logind backend trio against the agnos kernel. Explicitly **not** XWayland
  and **not** a client-compat bridge (that is `mehman`).
- Architecture map in `src/main.cyr`: planned `output` (agnodrm scanout) /
  `input` (kernel `hid_poll`) / `seat` (sigil/kavach gate) / `backend`
  (assembled handle) modules.
