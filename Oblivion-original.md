Status: planned research/acceptance only. No implemented Hover support or successful tests claimed.

## Game-specific scope
Original Gamebryo-era game: inventory ESP/ESM, BSA, NIF/DDS and saves by exact original-game version. Compare archive entries and plugin metadata with Bethesda specialists, render only validated mesh/material variants. Do not inherit Skyrim save/Papyrus or Remastered format assumptions.

## Sources and comparison
[MO2 Bethesda plugin](https://github.com/ModOrganizer2/modorganizer-game_bethesda); [shared Bethesda research](Bethesda-specialist-research-and-delivery-plan).

[Milestone 13](https://github.com/Herbertofury/Hover-App/milestone/13). Audit revision-specific licenses before integrating any code; compare maintained specialists before replacing components.

## Acceptance
- [ ] Exact game/format/build matrix and legitimate fixture hashes, including malformed/truncated/large and missing-dependency cases.
- [ ] Differential metadata/content and visual comparisons. Explicit metadata-only, embedded image, static render, interactive and unsupported states.
- [ ] Bounded read-only parsing/decompression, cancellation, no network/script execution or private asset publication. No Hover-owned file locks.
- [ ] Shared interaction and diagnostics #2 #5 #6 #25 #26; shared source/release #1 #7. Preserve existing implementation tasks rather than duplicate them.
- [ ] Target Windows cold/warm latency, p95 input/frame stalls, memory and idle CPU/I/O evidence; no-perceptible-delay is a measured target not guarantee.
- [ ] Exact packaged-build end-to-end proof before completion; failures and fallback limitations retained.

[Game support index](Game-support-index) | [New game template](New-game-template)