Status: planned research/acceptance only. No implemented Hover support or successful tests claimed.

## Game-specific scope
Separate vanilla and tModLoader game versions, world/player files and mod containers. Research .wld/.plr and modded companions, .tmod manifest/content inspection, tile/wall/frame data, mod dependency identities and useful bounded world-region previews. Missing mod tiles/entities must remain visible as unresolved, not silently removed. Never load mod assemblies or mutate a world.

## Sources and comparison
[tModLoader](https://github.com/tModLoader/tModLoader); [TEdit](https://github.com/TEdit/Terraria-Map-Editor); [MonoGame content pipeline](https://docs.monogame.net/articles/getting_to_know/whatis/content_pipeline/CP_Architecture.html).

[Milestone 15](https://github.com/Herbertofury/Hover-App/milestone/15). Audit revision-specific licenses before integrating any code; compare maintained specialists before replacing components.

## Acceptance
- [ ] Exact game/format/build matrix and legitimate fixture hashes, including malformed/truncated/large and missing-dependency cases.
- [ ] Differential metadata/content and visual comparisons. Explicit metadata-only, embedded image, static render, interactive and unsupported states.
- [ ] Bounded read-only parsing/decompression, cancellation, no network/script execution or private asset publication. No Hover-owned file locks.
- [ ] Shared interaction and diagnostics #2 #5 #6 #25 #26; shared source/release #1 #7. Preserve existing implementation tasks rather than duplicate them.
- [ ] Target Windows cold/warm latency, p95 input/frame stalls, memory and idle CPU/I/O evidence; no-perceptible-delay is a measured target not guarantee.
- [ ] Exact packaged-build end-to-end proof before completion; failures and fallback limitations retained.

[Game support index](Game-support-index) | [New game template](New-game-template)