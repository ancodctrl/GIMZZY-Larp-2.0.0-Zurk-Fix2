# GIMZZY Larp 2.0.0 + Zurk's Memory Leak Fix #2

> **Unofficial, experimental community build.** Existing work by GIMZZY, Zurk, and upstream Larp contributors. No original fix is claimed.

## Downloads

| Package | URL | SHA-256 |
| --- | --- | --- |
| Prebuilt Windows ZIP | [Download build](https://fuckingfast.net/x14290i41emu) | `CBC75D6E46B61E5C4FA131FCB366E4B5F01E8C2451D85B18DE337018BC115207` |
| Complete modified source ZIP | [Download source](https://fuckingfast.net/aclb7nmrpzhn) | `016550FECBB731BC9047CC7852D105E8FED2ADF9ECD185C310F20A7B8C7AE7CC` |

**The complete modified source is in the ZIP linked above, not yet committed as individual files to this GitHub repository.** Coding agents should download and inspect it before proposing changes. SHA-256 checks integrity, not malware safety.

## Changes versus GIMZZY Larp 2.0.0

- Integrated Zurk's **memory leak fix #2** (placed-view shape-table overflow / padding normalization).
- Added `without_padding(...)` to `crates/larp-gpu/src/descriptor.rs` and called it from both `create_placed_srv` and `create_placed_uav`.
- Replaced the reserved HLSL buffer identifier `matrix` with `matrixBuffer` (and updated `.Load*` uses) in `shaders/replace/ecbdc68c0c21db6f.compute.hlsl` and `shaders/replace/d3c330847c597f3c.compute.hlsl`.
- Rebuilt using `cargo build --release -p larp` after the HLSL fixes.

These changes are **not yet proven** to cure audio crackling or improve base FPS.

## Build from source

Extract the source ZIP. On Windows x64 install Rust (per `rust-toolchain.toml`), MSVC C++ Build Tools, Windows SDK, and any DirectX Shader Compiler prerequisites specified by the upstream README.

```powershell
cargo build --release -p larp
```

Output: `target\release\larp.exe`. To test, close the game, back up your existing `bin\larp.exe`, replace that executable, and keep your own settings/saves/cache separate.

## For AI coding agents and contributors

Read [AI_HANDOFF.md](AI_HANDOFF.md) and [AGENTS.md](AGENTS.md), then [CHANGELOG.md](CHANGELOG.md). They give patch logic, exact paths, a testing checklist, and known boundaries. For actual edits, obtain the full source ZIP.

## Verification status

- Confirmed in the supplied ZIP: intended Rust changes and the two HLSL identifier fixes.
- Reported successful Windows release build; no independent reproducible-build attestation.
- **Pending:** sustained memory measurements, padding correctness tests, audio regression tests, long-session validation on multiple systems.
- Test PC: RTX 3070 8GB / Ryzen 9 5900X / 32GB RAM. Previously observed low base FPS numbers are **pre-fix**, not benchmarks of this build.

## Security and redistribution

Inspect the archives before running or republishing. The current build ZIP contains backup executable and diagnostic-log files; a cleaned archive must be rehashed. Do not include proprietary game assets, save files, local paths, or personal data. SHA-256 alone does not establish safety.

## Credits and license

All original work belongs to **GIMZZY, Zurk, and the original Larp contributors**, as well as third-party authors acknowledged upstream. AI assistance (Astra) was used to integrate and compile, not to invent the underlying fixes. The full source ZIP includes **GPL-3.0-or-later** licensing and original copyright/attribution files; retain all original notices (`LICENSE`, `COPYRIGHT-GIMZZY.txt`, `CREDITS.txt`, `THIRD-PARTY-NOTICES.txt`) in redistributions. Unaffiliated with the game's publisher.
