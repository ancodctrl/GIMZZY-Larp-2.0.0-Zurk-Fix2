# Changelog

## GIMZZY Larp 2.0.0 + Zurk memory leak fix #2 (unofficial)
- Integrated Zurk's placed-view shape-table overflow/padding canonicalization into `crates/larp-gpu/src/descriptor.rs`.
- Applied helper on both SRV and UAV placed descriptor paths.
- Corrected reserved HLSL identifier `matrix` to `matrixBuffer` in two replacement compute shaders.
- Built `larp.exe` in release mode after correcting compiler errors.
- Distributed compiled and source ZIPs with SHA-256 hashes (see README).
- **Unverified:** audio crackling resolution, long-session memory leak elimination, cross-hardware compatibility, performance gains.

Attribution: original GIMZZY, Zurk, and upstream Larp contributors. AI-assisted integration.
