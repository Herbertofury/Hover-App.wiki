Status: planned research and delivery scope, not implemented or tested Hover capability.

## Scope
REDengine 4 game-specific support, not Unreal or Unity. Version/DLC-aware .archive entries and .mesh/.xbm/.ent/.app/.mlsetup/.mlmask references. Resolve entity appearances, mesh/material/texture dependencies, multilayer masks and missing resources with provenance. Distinguish standalone asset render from a complete game scene, and static image from actual interactive geometry.

## Specialist references
[WolvenKit](https://github.com/WolvenKit/WolvenKit). Verify current revision, game support and all license/dependency obligations before reuse.

[Dedicated milestone](https://github.com/Herbertofury/Hover-App/milestone/11). No blanket engine-family support inferred from one tested title.


## Acceptance checklist
- [ ] Pin game/build/engine/format versions, specialist versions, codec and license decisions. Rust-native implementation preferred, but correctness/fidelity and measured target results decide adoption.
- [ ] Read-only inspection with checked offsets/counts, archive traversal protection, decompression/time/memory limits, no script execution and no network fetches. No source modification, auto-extraction or private asset publication.
- [ ] Permitted golden fixtures compare counts, names, content hashes, references and supported rendered views against specialists. Retain malformed/truncated/oversized, missing dependency and unsupported-version failures.
- [ ] Explicit metadata-only, embedded-thumbnail, reconstructed-static, interactive and partial/unsupported states. No full-support claim without a versioned coverage matrix.
- [ ] Test no Hover-owned file locks during rename/delete/save; rapid hover, cancellation, stale-result suppression, linked 2D/3D comparisons and state-preserving reload.
- [ ] Measure real Windows cold/warm p50/p95/p99 preview/input latency, CPU/GPU/memory and idle I/O for exact packaged build. No-perceptible-delay is a target, not a guarantee.
- [ ] Publish implementation evidence, limitations and release-artifact identity before closing the milestone.

Shared tasks stay in milestone 1: #1 source baseline, #2 interaction, #5 safety/file access, #6 diagnostics/accessibility, #7 release, #12 creative assets, #25 comparison, #26 continuity/shelf.

[Game support index](Game-support-index) | [Format research](Format-research-and-specialist-comparison)
