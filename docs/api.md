# bhumi Public API — frozen at v0.7.0

The stable public surface: **84 functions + 23 semantic constants**, as counted and enforced by
[`scripts/api-surface.sh`](../scripts/api-surface.sh) (`api-surface: OK — 84 functions + 23 constants`).
⚠ This line read "70 functions" while the gate enforced 71 — check it against the script's own output,
not against the prose, because the script is what fails the build.
Consume the library via the single-file bundle
(`[deps.bhumi] modules = ["dist/bhumi.cyr"]`). This contract is machine-enforced
against the bundle by [`scripts/api-surface.sh`](../scripts/api-surface.sh) in CI —
removing or renaming any symbol here fails the build. Internal `_bhumi_*` and
`bhumi__*` functions and record-layout offset constants (`BHUMI_FB_WIDTH`, `BHUMI_CAP_SUBJECT`,
`BHUMI_BE_SEAT`, …) are **not** part of the contract; use the accessors.

All functions return / take `i64`; pointers are `i64` addresses.

## Output — framebuffer (`output.cyr`)

- `bhumi_xrgb(r, g, b)` — pack 8-bit channels into an XRGB8888 pixel.
- `bhumi_fb_new(width, height)` — allocate a `BhumiFb` (XRGB8888); `0` on bad dims / OOM.
- `bhumi_fb_{width,height,pitch,format,bpp,pixels,size}(fb)` — geometry accessors.
- `bhumi_fb_set(fb, x, y, pixel)` — write a pixel; `0` ok, `-1` out of bounds (never clamped).
- `bhumi_fb_get(fb, x, y)` — read a pixel; the value, or `-1` out of bounds.
- `bhumi_fb_clear(fb, pixel)` — fill the whole framebuffer; `0`.

## Output — scanout (`scanout.cyr`)

- `bhumi_output_query(info)` — fill a ≥ `BHUMI_FBINFO_SIZE` buffer with display geometry; `BHUMI_FBINFO_SIZE` (24) / `-1`.
- `bhumi_fbinfo_{width,height,pitch,bpp,pxformat,present}(info)` — parse the geometry struct.
  ⚠ `bpp` here is **bits** per pixel (32); `bhumi_fb_bpp(fb)` is **bytes** (4). Same word, different unit.
- `bhumi_output_format_ok(info)` — `1` if the framebuffer's byte order matches `BhumiFb` (BGRX).
- `bhumi_output_present(fb)` — scan the framebuffer out at the origin; `0` / `-1`.

⭐ **Both are LIVE ON LINUX as of 1.2.0** ([ADR 0003](adr/0003-linux-is-a-real-display-target-fbdev-first.md)).
This section used to end *"(or `-1` off-agnos)"*, which is no longer true and was the sentence a caller
would have read to conclude there was no point calling it on a host.

| target | `bhumi_output_query` / `bhumi_output_present` |
|---|---|
| **agnos** | `#38 fbinfo` / `#39 blit` |
| **Linux** | sysfs geometry + one `FBIOGET_VSCREENINFO`; `pwrite` to `/dev/fb0`. Needs a 32bpp fb and the `video` group; `-1` otherwise |
| **macOS / Windows** | `-1` — deliberate, those platforms have their own desktops |

⛔ **`bhumi_output_present` has a VISIBLE SIDE EFFECT on Linux.** It writes to the physical display.
Do not call it from a test — bhumi's own suite learned this the hard way and now asserts the seat gate
predicate instead of round-tripping through the device. Use `programs/fbdev-probe.cyr` to exercise the
real path deliberately; it saves and restores the region it uses.

## Patterns (`pattern.cyr`)

- `bhumi_pattern_bars(fb)` / `bhumi_pattern_xor(fb)` — draw a bring-up test pattern; `0` / `-1`.
- `bhumi_bar_color(i)` / `bhumi_bar_index(width, x)` / `bhumi_xor_value(x, y)` — pattern helpers.

## Input — decode (`input.cyr`)

- `bhumi_key_event(pressed, usage)` — pack a normalized key event (USB HID usage).
- `bhumi_key_pressed(ev)` / `bhumi_key_usage(ev)` — accessors.
- `bhumi_kbd_diff(prev, cur, out, max_ev)` — diff two 8-byte HID boot reports into events; count.

## Input — drain (`kbscan.cyr`)

- `bhumi_input_init(prev)` — zero the caller's held HID report.
- `bhumi_input_process(prev, raw, n, out, max_ev)` — decode whole 8-byte HID reports, `n` bytes at `raw`; count. Pure/host-testable. No `bhumi_input_poll` arm calls it.
- `bhumi_scancode_process(raw, n, out, max_ev)` — decode drained AT/XT Set-1 scancodes (agnos `kbscan`#42) into the same normalized key events; count. Pure/host-testable.
- `bhumi_input_poll(prev, out, max_ev)` — drain + decode; count. agnos: `kbscan`#42, Set-1 scancodes; an `0xE0` that ends one drain is kept for the next (one keyboard for each process). Linux: `/dev/input/event*`, which needs the `input` group (`0` without it). macOS / Windows: `0`. `prev` is no longer read.

## Input — event kinds (`input.cyr`)

`bhumi_seat_poll` and `bhumi_backend_poll` fill one array with key and pointer events. Pointer events
come only to a capability that grants `BHUMI_DEV_POINTER`. A consumer that asks for them must check the
kind first: `bhumi_key_usage` on a motion event reads as a key.

- `bhumi_ev_kind(ev)` — `BHUMI_EV_KEY` (0), `BHUMI_EV_MOTION`, `BHUMI_EV_BUTTON` or `BHUMI_EV_SCROLL`.
- `bhumi_ev_is_key(ev)` — `1` for a key event.
- `bhumi_motion_event(dx, dy)`, read with `bhumi_motion_dx(ev)` / `bhumi_motion_dy(ev)` — relative motion, signed 24-bit; `dy` is positive downward.
- `bhumi_button_event(buttons, seen)`, read with `bhumi_button_state(ev)` / `bhumi_button_seen(ev)` — bit 0 left, 1 right, 2 middle. `state` is the current level, `seen` every button that was down since the last read, so a click inside one frame is not lost.
- `bhumi_scroll_event(wheel)`, read with `bhumi_scroll_delta(ev)` — signed 24-bit, positive away from the user.

## Input — pointer (`ptrscan.cyr`)

- `bhumi_pointer_poll(out, max_ev)` — drain + decode; count. agnos: `ptrscan`#98. Linux: the same evdev drain as the keyboard, without the wheel. macOS / Windows: `0`. Not gated: go through `bhumi_seat_poll` for that.
- `bhumi_ptr_decode(rec, n, out, max_ev)` — decode one kernel record of `n` bytes; count. Pure/host-testable.
- `bhumi_ptr_record_ok(n)` — `1` if a record of `n` bytes is usable (16 or more; the wheel needs 20).

## Seat — capability (`seat.cyr`)

- `bhumi_cap_new(subject, devices, expiry, issuer)` — mint a `BhumiCap`; `0` on OOM.
- `bhumi_cap_{subject,devices,expiry,issuer}(c)` — accessors.
- `bhumi_cap_grants(c, device, now)` — `1` if `c` grants `device` at `now` (unexpired).
- `bhumi_cap_signed_bytes(c, out)` — the 32-byte canonical signed message; count.
- `bhumi_cap_set_sig(c, sig)` / `bhumi_cap_sig(c)` — the signature-blob slot.
- `bhumi_cap_verify(c, verify_fn, pubkey)` — `1` if a caller-supplied Ed25519 verifier accepts the cap's provenance (opt-in; bhumi embeds no crypto).

## Seat — the gate (`seat.cyr`)

- `bhumi_seat_new(id)` — create a background seat; `0` on OOM.
- `bhumi_seat_{id,active,cap}(s)` — accessors.
- `bhumi_seat_grant(s, cap)` — hand the seat a capability.
- `bhumi_seat_can(s, device, now)` — `1` iff active **and** its capability grants `device`.
- `bhumi_seat_activate(s)` / `bhumi_seat_deactivate(s)` — foreground control.
- `bhumi_seat_handoff(from, to)` — pairwise hand-off.
- `bhumi_seat_present(s, fb, now)` / `bhumi_seat_poll(s, prev, out, max_ev, now)` — gated device ops; the raw op result, or `BHUMI_SEAT_DENIED`.

## Seat — manager (`seat.cyr`)

- `bhumi_seatmgr_new()` — a registry guaranteeing one active seat; `0` on OOM.
- `bhumi_seatmgr_{count,active}(m)` — accessors.
- `bhumi_seatmgr_add(m, seat)` — register; `0` / `-1` if full (`BHUMI_SEATMGR_MAX`).
- `bhumi_seatmgr_has(m, seat)` — membership.
- `bhumi_seatmgr_switch(m, seat)` — make `seat` foreground (deactivating the old); `0` / `-1` unregistered.
- `bhumi_seatmgr_release(m)` — drop the foreground (no active seat).

## Backend — assembled (`backend.cyr`)

- `bhumi_backend_open(cap, width, height)` — the single handle: primary fb + input + owned foreground seat; `0` on null cap / bad dims / OOM.
- `bhumi_backend_{seat,fb,width,height}(be)` — accessors.
- `bhumi_backend_poll(be, out, max_ev, now)` / `bhumi_backend_present(be, now)` — gated frame-loop ops.
- `bhumi_backend_activate(be)` / `bhumi_backend_deactivate(be)` — VT-switch foreground control.

## Public constants

- **Pixel format:** `BHUMI_FMT_XRGB8888`, `BHUMI_FB_MAX_DIM`.
- **Scanout:** `BHUMI_FBINFO_SIZE`, `BHUMI_PXFMT_RGBX`, `BHUMI_PXFMT_BGRX`.
- **Patterns:** `BHUMI_BARS_N`.
- **Input:** `BHUMI_HID_REPORT_SIZE`, `BHUMI_HID_KEY_MIN`, and the usage-page-0x07
  landmarks `BHUMI_HID_{A,ENTER,ESC,BSPACE,TAB,SPACE,RIGHT,LEFT,DOWN,UP}` +
  modifiers `BHUMI_HID_{LCTRL,LSHIFT,LALT,LGUI,RCTRL,RSHIFT,RALT,RGUI}`.
- **Events:** `BHUMI_EV_{KEY,MOTION,BUTTON,SCROLL}`, `BHUMI_PTR_RECORD`, `BHUMI_PTR_RECORD_MAX`.
- **Seat:** `BHUMI_DEV_OUTPUT`, `BHUMI_DEV_INPUT`, `BHUMI_DEV_POINTER`, `BHUMI_SEAT_DENIED`,
  `BHUMI_CAP_MSG_SIZE`, `BHUMI_SEATMGR_MAX`.

## Stability

Frozen at **v0.7.0**. Additions (new symbols) are backward-compatible and append
to this list; removals or renames are breaking changes gated by CI. The pointer
surface shipped in 1.1.4 (the wheel in 1.4.3) and joined this list in 1.5.2.
