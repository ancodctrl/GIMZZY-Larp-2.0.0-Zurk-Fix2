# AI / Developer Handoff

## Goal
Reproduce, review, and improve an **unofficial** GIMZZY Larp 2.0.0 integration of Zurk's placed-view shape-table overflow fix #2. The goal was to reduce descriptor-table memory growth; an audio-crackling fix is NOT confirmed.

## Source of truth
- [Complete modified source ZIP](https://fuckingfast.net/aclb7nmrpzhn) — SHA-256: `016550FECBB731BC9047CC7852D105E8FED2ADF9ECD185C310F20A7B8C7AE7CC`
- [Compiled ZIP](https://fuckingfast.net/x14290i41emu) — SHA-256: `CBC75D6E46B61E5C4FA131FCB366E4B5F01E8C2451D85B18DE337018BC115207`

The GitHub repo currently hosts handoff documentation rather than all source files. **Download, inspect, and verify the complete source ZIP before editing.**

## Exact patch logic
File: `crates/larp-gpu/src/descriptor.rs`.

```rust
fn without_padding(
    unordered: bool,
    mut resource: [u32; 14],
    mut desc: [u32; 16],
) -> ([u32; 14], [u32; 16]) {
    resource[1] = 0;
    resource[13] = 0;
    if unordered {
        desc[9] = 0;
    } else {
        desc[3] = 0;
        if desc[1] == 1 {
            desc[9] = 0;
        }
    }
    (resource, desc)
}
```

Within `create_placed_srv` after the source descriptor arrays have been constructed:

```rust
let (resource, desc) = without_padding(false, resource, desc);
```

Within `create_placed_uav` after the arrays have been constructed:

```rust
let (resource, desc) = without_padding(true, resource, desc);
```

**Audit carefully:** confirm those exact fields are padding, not meaningful data, for all applicable descriptor variants. Replacing them can cause unintended hash collisions if assumptions do not hold.

## HLSL compilation repairs
Two files:
- `shaders/replace/ecbdc68c0c21db6f.compute.hlsl`
- `shaders/replace/d3c330847c597f3c.compute.hlsl`

The HLSL name `matrix` was reserved by the shader compiler. The declarations `ByteAddressBuffer matrix` were changed to `ByteAddressBuffer matrixBuffer`, and corresponding `matrix.Load` references to `matrixBuffer.Load`. Check all remaining references and verify shader parity.

## Build
From the source root containing `Cargo.toml` on Windows x64 with Rust, MSVC Build Tools, Windows SDK, and required shader tooling installed:

```powershell
cargo build --release -p larp
```

Observed developer session: Rust Cargo 1.100.1; resulting binary `target\release\larp.exe`. Reported compilation succeeded after HLSL fixes.

## Hardware and test conditions
Developer system: Ryzen 9 5900X, RTX 3070 8 GB VRAM, 32 GB DDR4 RAM, 1080p. The initial symptom was audio crackling during demanding scenes and low real FPS. Earlier reported performance (23–25 base FPS, ~46–50 frame-generated FPS) was measured **before** validating this build, not a proven post-patch result.

## Validation checklist
1. Diff source archive against clean GIMZZY 2.0.0; ensure no unintended changes.
2. Confirm resource/descriptor padding layout with tests for SRV, UAV, buffer, texture, array and format variants.
3. Build from scratch in a clean Windows environment; record compiler, build commands, output checksum.
4. Compare descriptor-key count and process memory over repeatable 30–120 minute sessions.
5. Measure audio crackles, frametime spikes and 1% lows at unchanged settings; report before/after.
6. Check crashes, device removal, rendering corruption, security scans, and regressions.
7. Remove diagnostics, backup binaries, private paths, saves and any proprietary content before a clean release.
8. Preserve original licensing, copyright notices, and contributor attribution.

## Constraints
Do not assume this fixes sound or produces more FPS. Avoid claiming official endorsement. Do not redistribute proprietary game content. Treat ZIP hashes as identity checks, not security audits. Attribution: GIMZZY, Zurk, and original Larp contributors. Integration aided by Astra.
