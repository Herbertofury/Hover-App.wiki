Status: planned research/acceptance only. No implemented Hover support or successful tests claimed.

## Game-specific scope
Version-aware SMAPI/content-pack manifests, Content Patcher JSON and asset references, textures/sprites and XNB research. Show declared dependencies, targets and conditions without falsely claiming the active game state resolved them. Distinguish source sprites from evaluated patched output; bound JSON/image parsing, never execute DLL mods or scripts.

## Sources and comparison
[Content Patcher documentation](https://stardewvalleywiki.com/Modding:Content_Patcher); [MonoGame content pipeline](https://docs.monogame.net/articles/getting_to_know/whatis/content_pipeline/CP_Architecture.html).

[Milestone 16](https://github.com/Herbertofury/Hover-App/milestone/16). Audit revision-specific licenses before integrating any code; compare maintained specialists before replacing components.

## Acceptance
- [ ] Exact game/format/build matrix and legitimate fixture hashes, including malformed/truncated/large and missing-dependency cases.
- [ ] Differential metadata/content and visual comparisons. Explicit metadata-only, embedded image, static render, interactive and unsupported states.
- [ ] Bounded read-only parsing/decompression, cancellation, no network/script execution or private asset publication. No Hover-owned file locks.
- [ ] Shared interaction and diagnostics #2 #5 #6 #25 #26; shared source/release #1 #7. Preserve existing implementation tasks rather than duplicate them.
- [ ] Target Windows cold/warm latency, p95 input/frame stalls, memory and idle CPU/I/O evidence; no-perceptible-delay is a measured target not guarantee.
- [ ] Exact packaged-build end-to-end proof before completion; failures and fallback limitations retained.

[Game support index](Game-support-index) | [New game template](New-game-template)