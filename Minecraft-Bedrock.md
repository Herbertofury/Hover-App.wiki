## Scope
Inspect .mcpack, .mcaddon, .mcworld, .mctemplate, .mcproject and .mcstructure with correct ZIP/NBT/manifest validation. Identify resource vs behavior packs, dependencies, versions, thumbnails and useful world/structure previews. Do not import into the game, execute scripts, auto-fetch packs or confuse Bedrock encoding with Java NBT.

## Milestone and shared work
[Game acceptance milestone](https://github.com/Herbertofury/Hover-App/milestone/6). Shared implementation remains in milestone 1; link rather than duplicate or reassign cross-game issues: [#8](https://github.com/Herbertofury/Hover-App/issues/8).

## Specialist sources to compare
- https://learn.microsoft.com/en-us/minecraft/creator/documents/minecraftfileextensions
- https://learn.microsoft.com/en-us/minecraft/creator/documents/mctoolsoverview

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
