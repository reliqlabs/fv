# Change record: proof toolchain BOM moves to the December 2026 releases

- Date: 2026-12-16
- Classification: implementation-only (toolchain pins)
- Authority: user-requested bump of every BOM tool to its latest release
- Compatibility posture: established. This change keeps the BOM keys, the OMP contract and the CLI contract flag lists.

## Pins

| Tool | Before | After | Source |
|---|---|---|---|
| quint | 0.32.0 | 0.35.0 | npm latest, 2026-11-27 |
| apalache | 0.56.1 | 0.62.4 | Quint 0.35.0 `DEFAULT_APALACHE_VERSION_TAG` |
| lean | 4.29.0 | 4.37.0 | latest stable with a matching mathlib tag; 4.38.0-rc1 has none |
| cargo-kani | 0.67.0 | 0.68.0 | latest release |
| uv | 0.11.6 | 0.13.17 | PyPI latest |

Apalache 0.63.0 exists, but Quint 0.35.0 downloads 0.62.4 for `quint verify`.
The pin records the version the pinned Quint runs.

## Host requirements

Apalache 0.62.4 needs Java 21 or later. Java 19 fails with class file version 65.
The `apalache-mc` script runs the first `java` on `PATH`, not `JAVA_HOME`.

Quint 0.35.0 runs `quint test` and `quint run` on Rust evaluator v0.8.0. It
fetches the evaluator through the unauthenticated GitHub API on first use.

A rate-limited host fails with `QNT516 Release v0.8.0 not found`. In that case,
install the release asset into `$QUINT_HOME/rust-evaluator-v0.8.0/`.

## Updated artifacts

- `bom.json`
- `.github/workflows/ci.yml` uv pins
- `mcp/quint-mcp/README.md` verified version, Java 21 minimum and Apalache cache path
- `INSTALL.md` Apalache JSON-limit staging path and Java 21 minimum
- example evidence rows in `skills/fv-adversarial/SKILL.md` and `skills/fv-lifecycle-adversary/SKILL.md`

Historical change records, dogfood manifests and test fixtures keep the
versions they recorded.
