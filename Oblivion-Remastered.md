Status: planned research/acceptance only. No implemented Hover support or successful tests claimed.

## Game-specific scope
Separate the original-game data layer from Unreal-rendering packages; inventory actual build and files before assigning parser. Route .pak/IoStore/assets to version-aware Unreal research only when observed, and legacy Bethesda data to independently tested readers. Never treat original Oblivion mods as universally compatible or bypass encryption.

## Sources and comparison
[Unreal research](Unreal-Engine); [CUE4Parse](https://github.com/FabianFG/CUE4Parse); [FModel](https://github.com/4sval/FModel). Confirm exact Remastered mapping/serializer support rather than assume.

[Milestone 14](https://github.com/Herbertofury/Hover-App/milestone/14). Audit revision-specific licenses before integrating any code; compare maintained specialists before replacing components.

## Acceptance
- [ ] Exact game/format/build matrix and legitimate fixture hashes, including malformed/truncated/large and missing-dependency cases.
- [ ] Differential metadata/content and visual comparisons. Explicit metadata-only, embedded image, static render, interactive and unsupported states.
- [ ] Bounded read-only parsing/decompression, cancellation, no network/script execution or private asset publication. No Hover-owned file locks.
- [ ] Shared interaction and diagnostics #2 #5 #6 #25 #26; shared source/release #1 #7. Preserve existing implementation tasks rather than duplicate them.
- [ ] Target Windows cold/warm latency, p95 input/frame stalls, memory and idle CPU/I/O evidence; no-perceptible-delay is a measured target not guarantee.
- [ ] Exact packaged-build end-to-end proof before completion; failures and fallback limitations retained.

[Game support index](Game-support-index) | [New game template](New-game-template)