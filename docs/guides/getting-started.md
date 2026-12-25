# Getting started with bhumi

## Build

```sh
cyrius deps                                            # resolve stdlib deps
cyrius build programs/smoke.cyr build/bhumi-smoke       # compile-link smoke
cyrius distlib                                         # produce dist/bhumi.cyr
cyrius test                                            # run every .tcyr under tests/
```

## Layout

- `src/main.cyr` — library module (header). Add domain modules in sibling `src/` files; `programs/smoke.cyr` proves the include chain compiles.
- `programs/smoke.cyr` — minimal end-to-end smoke. CI builds this on every push.
- `tests/bhumi.tcyr` — test cases. Use `assert_eq` / `assert` and exit with `assert_summary()`.
- `tests/sigil/cap_verify.tcyr` — `bhumi_cap_verify` with sigil's own Ed25519 verifier. The `test.cyml` beside it brings sigil in for that directory only.
- `dist/bhumi.cyr` — single-file bundle produced by `cyrius distlib`. Consumers `include` this from their own `cyrius.cyml [deps.bhumi] modules = ["dist/bhumi.cyr"]`.

## Adding a feature

1. Edit `src/main.cyr` (or add a new module and `include` it).
2. Add a test case to `tests/bhumi.tcyr`.
3. Run `cyrius test`.
4. `cyrius distlib` to regenerate the bundle.
5. Bump `VERSION` and add a CHANGELOG entry before tagging.

See [`../adr/template.md`](../adr/template.md) when a non-trivial design choice deserves an ADR.
