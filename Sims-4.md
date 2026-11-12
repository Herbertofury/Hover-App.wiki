## Scope

Implementation checkpoint, 2026-11-12: [PR #37](https://github.com/Herbertofury/Hover-App/pull/37) corrects and bounds DBPF 2.1 index metadata. All 20 ordered keys/decompressed sizes in an upstream test package match LlamaLogic.Packages 5.3.0; input SHA-256 is unchanged. Synthetic tests cover optional fields, all constant-key layouts, corrupt/truncated offsets/flags, budgets, cancellation and 4,096 deterministic mutations. [Pinned source/comparator/fixture evidence](https://github.com/Herbertofury/Hover-App/blob/main/docs/dbpf-evidence.md). This is metadata-only evidence; Tray grouping, CC/dependency resolution, embedded images, swatches, actual 3D and game/build acceptance remain unfinished. The external .NET comparator is not an app dependency.

Group Tray households/lots/Sims rather than unrelated files; searchable actual CC dependencies with missing/ambiguous provenance. Package DBPF indexing, swatches and actual rotatable item geometry, textures/materials and dependencies. Embedded thumbnails are not reconstructed Sims/lot scenes; never label a static thumbnail interactive 3D. Separate item rendering from full Sim/lot reconstruction.

## Milestone and shared work
[Game acceptance milestone](https://github.com/Herbertofury/Hover-App/milestone/4). Shared implementation remains in milestone 1; link rather than duplicate or reassign cross-game issues: [#3](https://github.com/Herbertofury/Hover-App/issues/3), [#4](https://github.com/Herbertofury/Hover-App/issues/4), [#10](https://github.com/Herbertofury/Hover-App/issues/10).

## Specialist sources to compare
- https://luniversims.fr/files/file/73-sims-4-tray-importer/
- https://github.com/Llama-Logic/LlamaLogic

Audit exact licensing/dependencies before integration. Tools are comparison candidates, not automatically bundled or endorsed as proven fastest.


## Acceptance and evidence
- [ ] Record exact format/game versions, source revision, license/redistribution gate and specialist version. Rust preferred; upstream language or freshness alone does not prove superiority.
- [ ] Use permitted fixtures with checksums, expected counts/metadata and reference images; never publish private assets.
- [ ] Differential comparisons and visual checks must cover normal, missing dependency, malformed, truncated and oversized files.
- [ ] Clearly label metadata-only, embedded image, reconstructed static, interactive 3D, partial and unsupported states.
- [ ] Read-only workers have byte/depth/time/memory budgets, cancellation and no script/network execution.
- [ ] Measure cold/warm latency, p95 input responsiveness, memory/CPU/I/O and idle behavior on target Windows build. Preserve raw failures and before/after evidence.
- [ ] Verify the packaged release, install/update/rollback, accessibility and no loss of existing behavior.

## Delivery status
Planning and acceptance criteria only. No implementation, specialist benchmark, game asset test or release completion is asserted by this page.

[Game index](Game-support-index) | [Format research](Format-research-and-specialist-comparison) | [Bethesda deep research](Bethesda-specialist-research-and-delivery-plan)
