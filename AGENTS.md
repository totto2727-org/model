# Model development

MoonBit library providing `serde` (JSON codecs), `garde` (independent value validation), their code generators, and the `model_gen` CLI (`src/cmd/model_gen/`).

## Commands

Run from the repository root (`nix develop .#ci` for the pinned toolchain; default `nix develop` also puts native `model_gen` on `PATH`):

- `moon check --deny-warn` — Type-check all library packages without warnings.
- `moon test` — Run native library and CLI tests.
- `moon test --target js` — Run tests on JavaScript.
- `moon build --target wasm --release ./src/cmd/model_gen` / `moon build --target js --release ./src/cmd/model_gen` — Build `model_gen` for linear Wasm or Node.js.
- `moon fmt` / `(cd src/cmd/model_gen && moon fmt)` — Format library and CLI MoonBit code.
- `moon info` — Inspect public signatures locally (do not commit generated `.mbti` interfaces).

After changing a generator or annotated fixture, re-enter `nix develop` to rebuild `model_gen`, then regenerate and format tracked fixtures:

```sh
model_gen src/test/serde/model.mbt --output src/test/serde/serde.generated.mbt
model_gen src/test/garde/model.mbt --output src/test/garde/serde.generated.mbt
model_gen src/test/garde/codec_model.mbt --output src/test/garde/codec_model.generated.mbt
moon fmt src/test/serde src/test/garde
```

## Rules

- Keep `src/cmd/model_gen/` as a separate Moon module so library consumers do not pull in Admiral.
- Keep JSON decoding independent of Garde validation, and keep validation rule composition and `model_gen` I/O safety aligned with [specs/validation-contract.fsl](specs/validation-contract.fsl).
- Verify wire-format changes through compiled fixtures (`src/test/serde/`, `src/test/garde/`), not only source snapshots.
- Keep the root `README.mbt.md` (with `README.md -> README.mbt.md`) and [docs/upstream-feature-matrix.md](docs/upstream-feature-matrix.md) in English and synchronized with implemented features.
- Keep the Mooncakes workflow triggered on pushes to `main` (publishes the root module only, not `model_gen`).
- Optimize valid inputs first (`moon bench`) and avoid disproportionate CPU/memory growth on malformed inputs.
