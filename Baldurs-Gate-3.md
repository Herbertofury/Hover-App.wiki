Status: planned research/acceptance only. No implemented Hover support or successful tests claimed.

## Game-specific scope
Larian game-specific package and resource research: .pak, LSX/LSF metadata/dependencies, localization, textures and supported model/animation resources. Pin patch/toolkit version; official toolkit availability does not imply every package can be faithfully previewed. Test missing dependencies and resource identifiers, no mod installation or code execution.

## Sources and comparison
[Official mod support](https://larian.com/support/faqs/official-mod-support_113); [LSLib](https://github.com/Norbyte/lslib). Audit exact licenses and third-party model/codec components before reuse.

[Milestone 17](https://github.com/Herbertofury/Hover-App/milestone/17). Audit revision-specific licenses before integrating any code; compare maintained specialists before replacing components.

## Acceptance
- [ ] Exact game/format/build matrix and legitimate fixture hashes, including malformed/truncated/large and missing-dependency cases.
- [ ] Differential metadata/content and visual comparisons. Explicit metadata-only, embedded image, static render, interactive and unsupported states.
- [ ] Bounded read-only parsing/decompression, cancellation, no network/script execution or private asset publication. No Hover-owned file locks.
- [ ] Shared interaction and diagnostics #2 #5 #6 #25 #26; shared source/release #1 #7. Preserve existing implementation tasks rather than duplicate them.
- [ ] Target Windows cold/warm latency, p95 input/frame stalls, memory and idle CPU/I/O evidence; no-perceptible-delay is a measured target not guarantee.
- [ ] Exact packaged-build end-to-end proof before completion; failures and fallback limitations retained.

[Game support index](Game-support-index) | [New game template](New-game-template)