# gvec

**GVEC** — Native declarative & animated vector graphics engine (`gvec 1`), pure dual-arch Kyogre assembly (`sysv_x64` + `aapcs64`, `--no-simd`, 100% PIC), GVP2 icon pack compiler, and offline SVG → GVEC converter.

Part of the **Groudon OS / Rayquaza Desktop** ecosystem (`https://github.com/groudon-os/groudon`).

## Layout

- `vector.asm`, `vector_parse.asm`, `vector_rast.asm` — Authoritative GVEC v1.1 parser, validator, animation timing (`hotspot`, `frame`, `loop`, `duration`, pure-integer `*_to` transforms), analytic signed-area linear-light rasterizer, and GVP2 reader.
- `tests/vector_host_test.asm` — Native Linux `x86_64` host unit test suite & render CLI.
- `tools/svg_to_gvec.py` — Offline SVG → GVEC converter (including multi-frame animated cursor import) & Spec 13 validator.
- `tools/mkicons.py` — Deterministic CRC32C-verified GVP2 icon pack compiler & verifier.
- `tools/test_gvec.py` — Full dual-arch contract, conformance, transactional-rollback & icon corpus test runner.

## Mounting in Groudon

Mounted as a git submodule at `user/gvec` inside `groudon-os/groudon` (see `docs/spec/13-gvec-vector-format.md`).

## License

MIT
