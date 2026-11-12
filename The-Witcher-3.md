Status: planned research and delivery scope, not implemented or tested Hover capability.

## Scope
REDengine 3, distinct from Cyberpunk data. Separate classic and next-gen fixture versions. Research bundles/cache and .w2mesh/.w2ent/.w2mi/.xbm; resolve entity/material/texture dependencies and compare actual geometry, skeletons and animations only where decoded. Never infer REDengine 4 compatibility or full scene fidelity from a shared extension.

## Specialist references
[Official REDkit documentation](https://cdprojektred.atlassian.net/wiki/spaces/W3REDkit/overview) and WolvenKit-7 (GPL comparator; verify canonical upstream/revision before code reuse).

[Dedicated milestone](https://github.com/Herbertofury/Hover-App/milestone/12). No blanket engine-family support inferred from one tested title.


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
