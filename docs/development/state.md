# bhumi — Current State

> Refreshed every release. CLAUDE.md is preferences/process/procedures
> (durable); this file is **state** (volatile).

## Version

**1.5.3** (2026-12-31) — Fixes for the keyboard on agnos: the two Super keys come through as `0xE3` and
`0xE7` (the kernel sends them from 1.59.2), and an extended key whose `0xE0` ends one drain is no longer
lost. No API change, `dist/bhumi.deps` unchanged, toolchain 6.7.24 as before. 362 + 11 assertions; nine
faults put into the change one at a time all fail the suite. `input-demo` names both keys on agnos 1.59.2
in QEMU; not on hardware yet.

**1.5.2** (2026-12-24) — Toolchain **6.7.18 → 6.7.24**, and `lib/` re-synced to the 6.7.24 snapshot
(`cyrius lib sync --full`, byte-identical, 124 files, 11 of them new). No code of the library changed:
`dist/bhumi.cyr` differs from 1.5.1 in comments and its version line and `dist/bhumi.deps` is unchanged;
aethersafha 0.18.3 builds byte-identical against it. The suite grows a second file, `tests/sigil/`, which
runs `bhumi_cap_verify` against sigil's real Ed25519 verifier. The API gate and `docs/api.md` now cover the
pointer surface (84 functions, 23 constants). CI downloads the toolchain installer before it runs it.
Statements that had outlived the Linux and pointer work were corrected across the repo. The benchmarks
take 22 to 41 % fewer cycles than at 6.7.18, all of it from the toolchain.

**1.5.1** (2026-11-06) — Toolchain **6.7.9 → 6.7.18**, and `lib/` re-synced to the 6.7.18 snapshot
(`cyrius lib sync --full`, byte-identical, 113 files; all 12 folds match their sibling repos' newest
tags). No source or API change: `dist/bhumi.cyr` differs from 1.5.0 only in its version line and
`dist/bhumi.deps` is unchanged, so a consumer can take it without moving its own pin; aethersafha still
builds byte-identical against it at 6.6.11. The agnos ABI is unchanged (`#38` / `#39` / `#42` / `#98`,
checked in the disassembly and against the kernel's own record). 337/337 on x86_64 and aarch64.
`kbd_diff` gains 1.8%; the other benches do not move. ⚠ agnos binaries read +4.2 KB, but only 760 B is
real: text crossed a page boundary and pushed the data segment out by a page. Read growth from the
segment table, not the file size.

**1.5.0** (2026-11-06) — Toolchain **6.6.20 → 6.7.9**, and `lib/` re-synced to the 6.7.9 snapshot
(`cyrius lib sync --full`, byte-identical, 113 files). No source or API change: `dist/bhumi.cyr` differs
from 1.4.6 only in its version line and `dist/bhumi.deps` is unchanged, so a consumer can take it
without moving its own pin; aethersafha still builds byte-identical against it at 6.6.11. ⛔ Until 6.7.3
a lone `!` was silently dropped by the lexer, so `if (!ok)` meant `if (ok)`. bhumi has none (scanned), and
no narrow typed pointers, so 6.7.x's silent value changes do not reach it. 337/337 on x86_64 and aarch64,
sizes hold (`--agnos` +16 B), and the benches show no measurable change.

**1.4.6** (2026-11-06) — Toolchain **6.6.6 → 6.6.20**, and `lib/` re-synced to the 6.6.20 snapshot
(`cyrius lib sync --full`, byte-identical, 113 files). No source change. `dist/bhumi.cyr` gains only
6.6.18's `# Requires` block, and `dist/bhumi.deps` goes **10 → 3** leaves (`alloc`, `syscalls`,
`fnptr`). aethersafha builds byte-identical against it at its own 6.6.11 pin. ⚠ A consumer that got
`string`/`fmt`/`io`/`vec`/`str`/`assert`/`bench` only through this sidecar must now declare them.
⚠ Tag 1.4.5 sits on `21ca348`, so the aarch64 `pwrite64`/`pread64` fix and the comment cleanup shipped
under that tag; 1.4.6's CHANGELOG section is the first to name them. 337/337 on x86_64 and aarch64, and
the benches show no measurable change. aarch64 binaries shrink ~130 KB; x86_64 grow 22–26 KB and agnos
35–39 KB, nearly all of it unreachable stdlib.

**1.4.5** (2026-09-26) — Toolchain **6.6.2 → 6.6.6**, and `lib/` re-synced to the 6.6.6 snapshot
(`cyrius lib sync --full`, byte-identical, 111 files). No source change: `dist/bhumi.cyr` differs from
1.4.4 only in its version line, so a consumer can take it without moving its own pin. ⚠ 1.4.2 and 1.4.4
bumped the pin WITHOUT the `--full` sync this file prescribes, which left 12 folded libs (sigil 3.12.7,
sankoch 2.7.7, …) stale and a shadow-lib warning on every build; none is reachable from bhumi's leaves.
The `--agnos` `_agnos_getenv` warning is gone too. 325/325; the pattern paints run ~1–2% slower,
toolchain-only. ⚠ Bench ns rows are not comparable with pre-6.6.5 runs: `_ns` now rounds half-up.

**1.4.4** (2026-09-11) — Toolchain 6.5.27 → 6.6.2; the `Result`/`Option` value form needed no source change.

**1.4.3** (2026-08-27) — ⭐ **Mouse wheel**: `BHUMI_EV_SCROLL` (kind 3, s24 delta, positive = wheel-up),
a separate kind so a consumer that ignores it behaves as before. `bhumi_pointer_poll` asks agnos `#98`
for 20 bytes and ACCEPTS 16 (`bhumi_ptr_record_ok`), so a pre-1.56.49 kernel loses only the wheel,
not the mouse.

**1.4.2** (2026-08-17) — Toolchain 6.5.20 → 6.5.27. Artifact byte-identical.

**1.4.1** (2026-08-12) — ⭐ **Extended keys on Linux** (arrows, Home/End/PgUp/PgDn, Ins/Del, RCtrl/RAlt,
Meta, Menu) via `_bhumi_evdev_ext_to_hid`, keyed on evdev's flat numbering — Set-1's 0xE0-prefixed table
could never match here. QEMU-proven: usages 82/80/74/76/41. ⚠ The tables are asserted DISJOINT, because
an overlap would MIS-map rather than drop.

**1.4.0** (2026-08-12) — ⭐⭐ **Linux POINTER over evdev** (motion + buttons), sharing ONE drain with the
keyboard because on Linux both arrive on the same fds and a read consumes. QEMU-proven through the
emulated USB mouse: cursor moved by exactly the injected delta, click routed. ⛔ The device scan latched
TWICE (scan-once, then retry-while-empty) and each latch silently lost a whole input device; it now
rescans by index. ⚠ Unplug still unhandled.

**1.3.0** (2026-08-12) — ⭐⭐ **Linux KEYBOARD over evdev.** `/dev/input/event*` -> `EV_KEY` -> Set-1 ->
HID. Proven in QEMU through the emulated input device (QMP `send-key esc` -> usage 41), negative-
controlled. ⛔ **Base plane only** — evdev emits no 0xE0 prefix, so arrows/RCtrl/Meta/Home/End/PgUp/
PgDn/Insert/Delete are unmapped and dropped until a second table lands. ⚠ Pointer still stubbed.

**1.2.1** (2026-08-12) — ⛔ **1.2.0's Linux arm displayed nothing on shadow-buffer fbdevs.** It used
`mmap` + stores, correct on amdgpu (real scanout memory) and silently a no-op on `simpledrm` and
anything on `drm_fbdev_shmem`, where a store damages nothing and the shadow is never flushed.
Now `pwrite` on every driver — one syscall for a full-screen present, per-row for partial blits.
⚠ **One machine was the blind spot, not one weak test**: 1.2.0's oracle was already an external fd,
and it still missed this because the second reader went through the same shadow. Found in QEMU.
⚠ Operational constraint discovered with it: a shadow-buffer fbdev is flushed only while it is
ACTIVELY DRIVEN — a guest booted `console=ttyS0` alone, or with `quiet`, never reaches scanout even
via `pwrite`, because fbcon never does its first draw.

**1.2.0** (2026-08-12) — ⭐⭐ **Linux is a real display target.** `src/scanout.cyr` grows an fbdev arm:
geometry from sysfs, pixels via `mmap` of `/dev/fb0`. Verified at 2560x1440 through an
independent-fd readback oracle. Charter change: [ADR 0003](../adr/0003-linux-is-a-real-display-target-fbdev-first.md);
`roadmap.md`'s *"Out of scope: Non-AGNOS targets"* struck; ADR 0001 partially superseded.
⚠ **fbdev first, DRM/KMS later** — the seam was already fbdev-shaped. macOS/Windows keep the `-1` stub
deliberately.

Trail: 1.1.5 two `var X[N]` byte-sizing fixes · 1.1.4 pointer input (`ptrscan.cyr`, `#98`) · 1.1.3 the
`_bhumi_fbinfo_rc` 0-vs-24 fix · 1.0.0 first stable · 0.7.0 froze the public API · 0.6.0 benchmarks ·
0.5.1 verify hook + audit · M4 0.5.0 · M3 0.4.0 · M2 0.3.0 · M1 0.2.0 · scaffold 0.1.0.

⛔ **This block said "1.0.0 … aethersafha 0.1.0 as the first live consumer" until 2026-08-12** — five
releases and a whole input subsystem stale, while the consumer was at **0.13.1**. A state file that
lags its own repo by five versions is read as current by the next session; refresh it AT the cut.

## Toolchain

- **Cyrius pin**: `6.7.24` (in `cyrius.cyml [package].cyrius`). The `cyrius` driver dispatches to the
  pin inside this repo, whatever `~/.cyrius/current` says.
  ⚠ Was recorded here as `6.3.34` while the manifest said `6.5.13` and `cycc` was `6.5.20` — three
  different answers to one question. **Read the manifest, not this line**, and re-sync both at a cut.
  ⚠ It then said `6.5.20` through two more bumps, while the manifest reached `6.6.2`.
- `cyrius lib sync --full` is required after a pin bump (124-file snapshot at 6.7.24), and it runs
  BEFORE `deps` / `build`. It also rewrites `cyrius.lock` (since 6.6.17), which is tracked as in the
  sibling repos.
  ⛔ **Skipping it is silent in CI.** 1.4.2 and 1.4.4 did, and twelve folds fell behind the pinned
  snapshot. The tell is `warning: ./lib/ shadows version-pinned …` on any build; the check is
  `diff -r lib ~/.cyrius/versions/<pin>/lib`, which must print nothing.
- `cyrius distlib --all` follows it. ⚠ CI runs `cyrius distlib` but never `--check`, so a stale
  committed bundle does not fail there; run `cyrius distlib --check` by hand at a cut.
- **`[deps].stdlib` is unchanged by the Linux arm** — `sys_open`/`sys_read`/`sys_close`/`sys_ioctl`
  come from `syscalls`, already declared. `pwrite64` has no stdlib name (checked at 6.7.24), so its per-arch number comes
  from `src/scanout.cyr`'s pure `_bhumi_lx_nr_pwrite64` table. ⛔ `lib/mmap.cyr` is deliberately NOT
  used: its `mmap_file_rw` passes **MAP_PRIVATE**, which on a framebuffer writes to a copy-on-write
  page and displays nothing while reporting success.

## Source

- `src/main.cyr` — lib header + convenience entry (source-includes the domain modules).
- `src/output.cyr` — **M1.** Pixel-production half: a software `BhumiFb`
  framebuffer (XRGB8888) with construction, bounds-checked pixel set/get, clear.
- `src/scanout.cyr` — **M1.** Kernel handoff: scans a `BhumiFb` to the display
  via agnos `fbinfo`#38 / `blit`#39 (`bhumi_output_present` / `_query` /
  `_format_ok` + `bhumi_fbinfo_*`). Kernel calls are behind
  `#ifdef CYRIUS_TARGET_AGNOS`. ⭐ **1.2.0 adds a real `CYRIUS_TARGET_LINUX` arm** (fbdev: sysfs
  geometry + one `FBIOGET_VSCREENINFO` via `sys_ioctl`, then `pwrite` to `/dev/fb0`, which replaced
  1.2.0's `mmap` in 1.2.1); macOS/Windows keep the `-1` stub. Four flat, mutually exclusive guards.
  ⛔ The arm builds for x86_64 AND aarch64 Linux, so no syscall number in it may be x86_64's:
  `pwrite64` comes from `_bhumi_lx_nr_pwrite64` (18 / 68), keyed by `BHUMI_LX_ABI`, a flat
  `CYRIUS_ARCH_*` ladder beside the target arms. A hardcoded 18 made every aarch64 present run
  `lookup_dcookie` and fail. The pure half — sysfs parsing, struct packing, format derivation, blit
  clipping, the `pwrite64`/`pread64` table — is `#ifdef`-free and unit-tested with no device, and a
  memfd round trip checks the row each build picks (`cyrius test --aarch64` runs it under qemu).
  Cross-target verified: the `--agnos` binary emits `syscall` `eax=38`/`39`; the Linux arm is proven by
  `programs/fbdev-probe.cyr` through an independent-fd readback.
  See [ADR 0001](../adr/0001-scanout-via-agnos-fbinfo-blit.md) and
  [ADR 0003](../adr/0003-linux-is-a-real-display-target-fbdev-first.md).
- `src/ptrscan.cyr` — **1.1.4.** Pointer drain: agnos `ptrscan #98` → one merged sample decoded into
  kind-tagged MOTION/BUTTON events, plus SCROLL (kind 3, the wheel) since 1.4.3: `bhumi_pointer_poll`
  asks for the 20-byte record and accepts 16 (`bhumi_ptr_record_ok`), so a pre-1.56.49 kernel loses
  only the wheel. ⛔ Deliberately NOT on the scancode pipe — `dX = 0x01` decodes through the Set-1 table
  as HID 0x29 = Escape, which the compositor maps to QUIT. **Linux arm since 1.4.0**: not a syscall —
  it synthesises the 16-byte record from the evdev fold that `src/kbscan.cyr`'s drain keeps, so Linux
  emits no SCROLL. macOS/Windows return 0.
  ⚠ This module was missing from this list entirely until 2026-08-12.
- `src/pattern.cyr` — **M1.** Bring-up test patterns over a `BhumiFb`:
  SMPTE-style color bars and a grayscale XOR gradient — the "known test pattern"
  of the M1 acceptance gate.
- `programs/scanout-demo.cyr` — **M1 acceptance artifact.** Queries geometry
  (720p fallback without a framebuffer), draws bars, presents. Runs on real/QEMU agnos, and paints
  over the screen on Linux when `/dev/fb0` is writable.
- `src/input.cyr` — **M2.** Events-in: a normalized key-event model over **USB
  HID usage codes** (page 0x07) + `bhumi_kbd_diff`, which diffs 8-byte HID boot
  keyboard reports into press/release events (release derived from report state).
  Keyboards attach over USB/xHCI HID — agnos has no PS/2.
- `src/kbscan.cyr` — **M2.** Kernel drain: `bhumi_input_poll`, four flat arms since 1.3.0. agnos
  drains `kbscan`#42, which delivers raw AT/XT Set-1 scancodes rather than HID reports, decoded by
  `bhumi_scancode_process` (1.1.0; the HID-report `bhumi_input_process` stays public, but no arm calls
  it). An `0xE0` that ends one drain is kept for the next (`_bhumi_scancode_drained`), and `E0 5B` /
  `E0 5C` are the two Super keys. **Linux arm since 1.3.0**: `/dev/input/event*` `EV_KEY` records
  through the same Set-1 base table (evdev base codes ARE Set-1 make codes), plus
  `_bhumi_evdev_ext_to_hid` for the extended keys
  (1.4.1); autorepeat is dropped. ⛔ Since 1.4.0 that arm's one drain, `_bhumi_lx_drain`, also folds
  the pointer — both arrive on the same evdev fds and a read consumes. macOS/Windows return 0.
  Cross-target verified: the `--agnos` binary emits `syscall` `eax=42`.
- `programs/input-demo.cyr` — **M2 acceptance artifact.** Polls the keyboard and
  prints each key (down/up + HID usage; Esc quits) on agnos; elsewhere it polls once
  and prints the count.
- `src/seat.cyr` — **M3.** Sovereign device-access gate (logind/DRM-master
  replacement): `BhumiCap` (subject/devices/expiry/issuer) + `BhumiSeat`
  (id/active/cap) + `BhumiSeatMgr` (single-active registry). Device ops route
  through `bhumi_seat_present` / `_poll`, which only pass for an active seat
  holding a valid capability; `bhumi_seatmgr_switch` keeps exactly one active.
  bhumi *enforces* capabilities; sigil issues, kavach sandboxes
  ([ADR 0002](../adr/0002-seat-lean-capability-enforcer.md)). 0.5.1 adds the
  opt-in `bhumi_cap_verify` provenance hook (caller-supplied Ed25519; no crypto
  in bhumi).
- `programs/seat-demo.cyr` — **M3 acceptance artifact.** Traces device access
  following the foreground across hand-offs; background seats DENIED. Portable.
- `src/backend.cyr` — **M4.** The assembled `BhumiBackend` handle aethersafha
  instantiates: `bhumi_backend_open(cap, w, h)` folds a primary framebuffer +
  owned foreground seat + the held HID report that `bhumi_input_poll` takes (no arm
  reads it since 1.3.0); `bhumi_backend_fb` / `_poll` / `_present`
  / `_activate` / `_deactivate` are the gated frame-loop API. (The M0
  `bhumi_scaffold_ok` sentinel is removed — backend.cyr is the real surface.)
- `programs/backend-demo.cyr` — **M4 acceptance artifact.** aethersafha stand-in:
  a `poll → draw → present` frame loop through one handle (`--agnos` emits
  `fbinfo`#38 / `blit`#39 / `kbscan`#42), then a backgrounded frame DENIED.

**All four roadmap milestones shipped** — M1 (v0.2.0), M2 (v0.3.0), M3 (v0.4.0),
M4 (v0.5.0). Verified cross-target (host: 288 assertions + fuzz + a pre-release
adversarial review; agnos: `backend-demo` emits `syscall` #38/#39 output, #42
input through one handle; the seat gate + backend are pure userland).
Visual/interactive acceptance (`scanout-demo`, `input-demo`, `seat-demo`,
`backend-demo`) is a manual downstream step, not reachable from host CI.
⛔ **"Pointer input is deferred — no pointer syscall exists, so input is keyboard-only" WAS WRONG FOR
FOUR RELEASES.** Pointer input **shipped in 1.1.4**: `src/ptrscan.cyr` (103 lines) drains agnos
`ptrscan #98`, and the consumer has iron-proven a titlebar drag on real hardware. ⚠ This is the
highest-consequence stale line the file carried — it told a consumer not to bother asking for something
that already worked. Retained in the past tense so it is not re-derived as a limitation.

**v1.0 reached** — all six criteria met (see [roadmap.md](roadmap.md)): frozen API, test coverage,
benchmarks, security audit, complete CHANGELOG, and a live consumer. Post-1.0 work is request-driven:
~~pointer input~~ (shipped 1.1.4), ~~the optional sigil verify path~~ (shipped 0.5.1 as `bhumi_cap_verify`),
and multi-seat orchestration beyond the single seat.
⭐ **Post-1.1 the charter changed**: Linux is a display target (1.2.0, ADR 0003). Remaining Linux work —
DRM/KMS as a second backend, the wheel and unplugging over evdev, and a Linux seat notion — is tracked in
[roadmap.md](roadmap.md) under *In scope, not yet built*.

## Tests

- `tests/bhumi.tcyr` — primary suite: smoke + `output` / `pattern` / `scanout` /
  `input` / `kbscan` / `ptrscan` / `seat` / `backend` + the Linux fbdev arm's pure half + edge cases
  (**362 assertions** at 1.5.3 where `/dev/fb0` can be opened, **357** where it cannot, CI included; passes
  on `cyrius test` and `cyrius test --aarch64`). ⛔ **No test may call `bhumi_output_present`
  with a real fb** — on Linux that writes to the physical display; the suite asserts the seat gate
  predicate instead, and a before/after `dd` of `/dev/fb0` confirms `cyrius test` leaves it
  byte-identical. Source-includes `src/main.cyr` (see
  [architecture 001](../architecture/001-cyrius-test-const-visibility.md)).
- `tests/sigil/cap_verify.tcyr` — `bhumi_cap_verify` with sigil's own `ed25519_verify` (11 assertions). Its
  `test.cyml` brings sigil in for that directory only; the library and its bundle still carry no crypto.
- `tests/bhumi.tcyr` also builds with `cyrius build --agnos` since 1.5.2. CI does not build or run it there.
- `fuzz/bhumi.fcyr` — property fuzz over the public output + input surface
  (`cyrius fuzz`); holds to 200k+ iterations.
- `tests/bhumi.bcyr` — benchmarks: 720p color-bars / XOR full-frame paint
  throughput (`cyrius bench tests/bhumi.bcyr`).
- CI runs **four** gates: `cyrius test`, a `--agnos` cross-compile of all five programs, `cyrius fuzz`,
  and **API surface (frozen)** — `cyrius distlib` + `scripts/api-surface.sh`, which fails the build on a
  removed or renamed public symbol. ⚠ The fourth was missing from this line, so a contributor could
  believe a rename only failed locally. Host-builds `programs/fbdev-probe.cyr` for compile coverage but
  does not run it (no `/dev/fb0` on CI).

## Dependencies

Direct (declared in `cyrius.cyml`):

- stdlib — string, fmt, alloc, io, vec, str, syscalls, assert, bench, fnptr

The bundle itself needs less: `dist/bhumi.deps` lists `alloc`, `syscalls` and `fnptr`, compile-verified
by `cyrius distlib`. The other seven serve the in-tree programs, tests and benches.

## Consumers

**aethersafha 0.18.3** (compositor; takes bhumi **tag 1.5.1** via `[deps.bhumi]` → `dist/bhumi.cyr`, on
its own cyrius pin 6.7.24) — wired: instantiates bhumi as its platform
backend (output/input/seat) via `bhumi_backend_open` and drives a frame loop
through the single handle. The first live downstream consumer; closed the last
v1.0 criterion.

## Next

See [`roadmap.md`](roadmap.md).
