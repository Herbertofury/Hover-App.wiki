# Bethesda specialist research and delivery plan
Research checkpoint: 2026-11-12. **Reference capabilities below are upstream claims, not implemented or tested Hover support.** Hover stays read-only, Rust-native at its core, with honest fallback states. These tasks extend [format umbrella #4](https://github.com/Herbertofury/Hover-App/issues/4) and [release milestone](https://github.com/Herbertofury/Hover-App/milestone/1).

## 1. Saves and Papyrus: ReSaver++ as a reference, not an auto-cleaner
[ReSaver++ upstream](https://github.com/Tonycubed2/ResaverPP) is C++, with Apache-2.0 main code and separate helper/dependency licenses. Read LICENSE and NOTICE for the exact pinned revision. The README inspected here had blob 4e873252d8f129927228831f78dfb0d0901edc1c; upstream evolves rapidly, so record source version and commit rather than assume a permanent release boundary.

Coverage must separate Skyrim LE/SE/AE/VR, Fallout 4 old/next-gen/Anniversary-beta, and Starfield .sfs. Upstream reports Starfield tests at 1.16.244 and 1.9.71. Its README expressly excludes .sfse, Starfield MO2/Vortex profiles and full change-form content editing. Do not extrapolate beta or version-specific success to every save. Original Java ReSaver remains a differential oracle, not proof that every ReSaver++ edit is equivalent.

Hover targets lazy hierarchical browsing of headers, plugin lists, change forms, global data, Papyrus strings/scripts/instances, references/arrays, active threads/stack frames, messages, suspended stacks and queued unbinds. Cross-links and counts need golden tests. Plugin/mod attribution must distinguish missing, disabled, ambiguous and unknown and respect game-specific full/light/medium identifiers. Save comparison must use stable identities and typed differences rather than raw byte offsets.

Show real embedded screenshots with provenance; never claim a reconstructed game scene. Keep original file hashes unchanged. No automatic cleaning, purging, thread termination, variable edits, helper injection, compiler execution, game commands, bulk log collection or AI upload. Private saves/logs/paths never enter public fixtures.
**Actionable task:** [save explorer #13](https://github.com/Herbertofury/Hover-App/issues/13).

## 2. BSA/BA2, loose assets and winning-source provenance
References: [libfo76utils](https://github.com/fo76utils/fo76utils/blob/main/libfo76utils/README.md), [BSA Browser](https://github.com/AlexxEG/BSA_Browser), [alternate BSA Browser](https://github.com/0xra0/BSA-Browser), [BAE](https://github.com/Backporter/bethesda-archive-extractor/releases), BSArch.

libfo76utils README states MIT and documents archive/loose-file reading across multiple Bethesda games, DDS, ESM, Starfield .mat/CDB, strings and zlib/LZ4 helpers. It is C++, not Rust. Audit exact files and dependencies before reuse; BSA Browser candidates need GPL review.

Handle archive versions, compression, texture chunks/cubemaps, missing name tables, embedded names, malformed offsets and Fallout 4 next-gen BA2 v8 separately. Lazy list/search and multi-archive comparisons need byte-exact specialist comparisons. Resolve actual loose/archive/profile precedence with provenance or report unknown; alphabetical order is not a load-order model.
**Actionable task:** [archive explorer #14](https://github.com/Herbertofury/Hover-App/issues/14).

## 3. Faithful meshes, materials and textures
[BodySlide/Outfit Studio 6.0.0](https://github.com/ousnius/BodySlide-and-Outfit-Studio/releases/tag/v6.0.0) documents Starfield external .mesh loading and layered rendering: up to six layers, tints, two UV channels, texture replacements, mask blending, PBR/HDRi and normal/roughness/metalness/AO/opacity/emissive/transmissive maps. It also documents limitations: no LOD viewing/editing/generation and constrained morph data. A specialist reference is not infallible ground truth.

Compare NifSkope, NIFDiff, BodySlide and libfo76utils against game/version-aware NIF layouts, external meshes, skeleton transforms, skin weights, morphs and missing dependencies. Resolve BGSM/BGEM and Starfield .mat/CDB (including multiple databases) with winning-asset provenance. Simplified shading must be labeled.

Evaluate Rust image-dds/image_dds candidates after verifying exact crate identity and licenses; compare DDS decoding against DirectXTex and libfo76utils. Test BC formats, HDR, linear/sRGB, normal maps, channel packing, mip selection and cubemap orientation. Use fixed camera/lighting golden renders plus numerical geometry/texture checks.
**Actionable task:** [mesh/material/DDS #15](https://github.com/Herbertofury/Hover-App/issues/15).

## 4. Audio and dialogue
[vgmstream](https://github.com/vgmstream/vgmstream) is a specialist candidate for format/codec comparison, subject to dependency/license review. FUZ, XWM, WEM/Wwise and lip/dialogue resources require validated container/version detection. Show duration/channels/rate/loops and bounded waveform; distinguish metadata-ready, waveform-ready and actually playing.

Playback is user-triggered with pause/seek/stop and autoplay off. Closing preview cancels decoding. No game launch or arbitrary external handler. Never imply lip synchronization merely because lip data exists. Cap duration/buffers/memory and test malformed/truncated/large streams.
**Actionable task:** [audio/dialogue #16](https://github.com/Herbertofury/Hover-App/issues/16).

## 5. Animation, plugins, strings, scripts and FOMOD
[PyNifly animation notes](https://github.com/BadDogSkyrim/PyNifly/blob/main/ANIMATIONS.md) inform game-specific HKX comparisons; Skyrim LE is not interchangeable with SE/Fallout 4. [CALUMI.Animation](https://github.com/Calaverah/CALUMI.Animation) is an alpha research lead for Starfield .af/.rig; planned decoding must not be presented as complete.

Actual clip playback requires verified rig/curve semantics; otherwise show metadata/unsupported state. [esplugin](https://github.com/Ortham/esplugin) header parsing is not full record editing; deeper record coverage requires game-specific xEdit evidence. Inspect localized STRINGS/DLSTRINGS/ILSTRINGS with correct encoding and missing-reference states.

[Champollion](https://github.com/Orvid/Champollion) and ReSaver++ can inform PEX reconstruction. Decompiled text is reconstructed code, not original comments/layout. Hover must not execute or compile it. FOMOD XML inspection disables external entities/network resolution, shows dependencies and referenced files, and never installs on hover.
**Actionable task:** [animation/plugins/scripts #17](https://github.com/Herbertofury/Hover-App/issues/17).

## Acceptance and failure retention
For every game/version/format: pin upstream and Hover commits, license/dependency review, permitted fixture provenance, immutable input hashes, exact expected parsed fields, visual references, supported/partial/unsupported states and retained failures. Bound entries, recursion, decompression, geometry, textures, GPU/CPU memory, wall time and concurrency; test cancellation, device loss, corrupt offsets, integer overflow and fuzz regressions.

Measure cold/warm p50/p95/p99 preview latency separately from placeholder display; record UI stalls, CPU, memory and disk on target Windows hardware. Native Rust candidates must preserve correctness and beat the existing target under realistic workloads before adoption. No invented benchmarks, guaranteed instant rendering or claims of completed support.

[General research matrix](https://github.com/Herbertofury/Hover-App/wiki/Format-research-and-specialist-comparison)
