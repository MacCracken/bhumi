# 001 — `cyrius test` does not add `[lib] modules`: a test includes `src/main.cyr`

A test (`.tcyr`), benchmark (`.bcyr`) or fuzz harness (`.fcyr`) that uses anything of bhumi's,
**function or constant**, must include the source: `include "src/main.cyr"` in this repo,
`include "dist/bhumi.cyr"` (or a `[deps.bhumi]` entry) outside it.

## Why (the non-obvious part)

`cyrius.cyml` lists the domain modules under `[lib] modules`, which looks as if every verb knew them.
Only `cyrius distlib` reads that key: it is the concatenation order of the bundle. `cyrius test`,
`cyrius bench` and `cyrius fuzz` add the `[deps] stdlib` leaves and nothing of the project's own.

Without the include, both kinds of name are errors. Measured at cyrius 6.7.18 and 6.7.24, with a test
of one line each:

```
error:<source>:3:15: undefined variable 'BHUMI_FBINFO_SIZE' (missing include or enum?)
```

```
warning: undefined function 'bhumi_xrgb' (reachable call site)
error: refusing to emit binary with 1 reachable undefined function(s)
```

## What this note used to say

Until 1.5.2 it said that `cyrius test` links `[lib] modules`, so that functions need no include and only
constants do. That does not hold at either toolchain above, and the file's name still carries it. The
advice was right for the wrong reason: every test here has the include.

## Consequences

- Every `.tcyr`, `.bcyr` and `.fcyr` begins with `include "src/main.cyr"`.
- `enum` or top-level `var` for a public constant is a style call. Both are visible with the include
  and neither is without it.
- Since cyrius 6.7.6 the manifest has a key that does what `[lib] modules` seems to:
  `[test] modules = ["src/main.cyr"]` compiles that file before every test, benchmark and fuzz harness.
  bhumi keeps the include, which says in the file what the file needs.
