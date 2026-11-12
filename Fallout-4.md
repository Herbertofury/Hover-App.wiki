## Scope
Separate old-gen, next-gen, Anniversary and VR fixture/version support; never infer compatibility from extension. BA2 variants and texture archives; FOS screenshots/Papyrus read-only; NIF, BGSM/BGEM, DDS channels, skeleton and morph correctness; dialogue and animation previews. Upstream beta support is not a Hover guarantee.

## Milestone and shared work
[Game acceptance milestone](https://github.com/Herbertofury/Hover-App/milestone/8). Shared implementation remains in milestone 1; link rather than duplicate or reassign cross-game issues: [#4](https://github.com/Herbertofury/Hover-App/issues/4), [#13](https://github.com/Herbertofury/Hover-App/issues/13), [#14](https://github.com/Herbertofury/Hover-App/issues/14), [#15](https://github.com/Herbertofury/Hover-App/issues/15), [#16](https://github.com/Herbertofury/Hover-App/issues/16), [#17](https://github.com/Herbertofury/Hover-App/issues/17).

## Specialist sources to compare
- https://github.com/Tonycubed2/ResaverPP
- https://github.com/fo76utils/fo76utils/blob/main/libfo76utils/README.md
- https://github.com/ousnius/BodySlide-and-Outfit-Studio/releases/tag/v6.0.0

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
