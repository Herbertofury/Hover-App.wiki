Status: planned research and delivery scope, not implemented or tested Hover capability.

## Scope
Engine family, not a promise for every Unreal game. Identify UE version, game-specific serialization, cooked/unversioned property mappings and companion data. Inspect .pak, .utoc/.ucas and .uasset families lazily; distinguish package metadata from actual decoded mesh/material/texture/animation/audio. Expose missing mappings, dependencies, codecs and encrypted content. Never obtain keys or bypass encryption/access controls.

## Specialist references
[FModel](https://github.com/4sval/FModel) (GPL reference) and [CUE4Parse](https://github.com/FabianFG/CUE4Parse) (Apache core; dependencies separately audited).

[Dedicated milestone](https://github.com/Herbertofury/Hover-App/milestone/9). No blanket engine-family support inferred from one tested title.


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
