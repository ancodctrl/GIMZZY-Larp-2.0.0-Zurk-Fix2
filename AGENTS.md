# Instructions for coding agents

Read `README.md`, `AI_HANDOFF.md` and `CHANGELOG.md` first. The complete source currently lives in the externally hosted source ZIP listed in README, not in this repository.

## Requirements
- Retrieve and inspect the original modified source before authoring code; never fabricate files or signatures based only on handoff snippets.
- Keep the GPL-3.0-or-later license and original notices intact; preserve upstream contributors' credits.
- Focus on `crates/larp-gpu/src/descriptor.rs` (`without_padding`, `create_placed_srv`, `create_placed_uav`) and the two documented HLSL shaders.
- Validate descriptor padding semantics; canonicalizing semantic fields can introduce descriptor-key collisions and rendering defects.
- Make minimal reviewable diffs. Do not include game assets, user settings, log files, saves, shader cache, personal paths, or compiled backups.
- Build with `cargo build --release -p larp` in a properly provisioned Windows toolchain.
- Report actual tests and results separately from hypotheses. Audio crackling and long-session leak reduction remain unverified.
- Do not assume a VirusTotal or antivirus scan has been completed.
- Never overwrite publicly distributed ZIP checksums without creating and publishing a fresh hash.

## Suggested first assignment
Download and compare modified source with pristine GIMZZY 2.0.0; write tests proving that all zeroed descriptor words are non-semantic for each relevant view variant. Provide a benchmark plan before proposing further performance changes.
