# Format research and specialist comparison
Research backlog, 2026-11-12. **Evaluation targets, not implemented support or benchmark results.** Native Rust core/UI is the goal; correctness, fidelity and bounded resources must be demonstrated.

## Format matrix
| Family | Scope and specialist comparison | Tracker |
|---|---|---|
| Sims Tray | Grouped households/lots/Sims; searchable CC dependencies. [Tray Importer](https://luniversims.fr/files/file/73-sims-4-tray-importer/) comparison; embedded images are not reconstruction. | [#3](https://github.com/Herbertofury/Hover-App/issues/3) |
| Sims packages | Actual rotatable CC mesh/material/swatches; [LlamaLogic DBPF](https://github.com/Llama-Logic/LlamaLogic), Sims 4 Studio and SimRipper references. Missing dependencies explicit. | [#10](https://github.com/Herbertofury/Hover-App/issues/10) |
| Bethesda | BSA/BA2, plugin headers, meshes and embedded save screenshots. [MO2 plugin](https://github.com/ModOrganizer2/modorganizer-game_bethesda), [esplugin](https://github.com/Ortham/esplugin), xEdit/BSArch, NifSkope, BodySlide, StarfieldSaveTool. | [#4](https://github.com/Herbertofury/Hover-App/issues/4) |
| Minecraft | Bedrock .mcpack/.mcaddon/.mcworld/.mctemplate/.mcproject/.mcstructure; Java .mca, .litematic/.schem/.schematic/.nbt/.bbmodel; Fabric/NeoForge JAR manifests and .mrpack. [Official extensions](https://learn.microsoft.com/en-us/minecraft/creator/documents/minecraftfileextensions), [Creator Tools](https://learn.microsoft.com/en-us/minecraft/creator/documents/mctoolsoverview), [Rust candidate](https://github.com/Arcadi4/litematica-preview-core), EngineHub/SchematicJS and Deepslate comparisons. | [#8](https://github.com/Herbertofury/Hover-App/issues/8) |
| Hytale | .blockymodel/.blockyanim; version-gated prefab/world/particle support. [Official assets](https://docs.hytale.com/assets/) and [Blockbench plugin](https://github.com/JannisX11/hytale-blockbench-plugin). | [#11](https://github.com/Herbertofury/Hover-App/issues/11) |
| Blender | Embedded thumbnail, bounded interactive viewport, and fully evaluated scene separately; official Blender-compatible reference with safe evaluation. | [#9](https://github.com/Herbertofury/Hover-App/issues/9) |
| Creative assets | glTF/GLB, FBX, OBJ/STL/PLY, USD, DDS/KTX2, Krita/Aseprite, game audio. Specialist editor/renderer comparisons; ufbx is non-Rust; evaluate vgmstream. | [#12](https://github.com/Herbertofury/Hover-App/issues/12) |

## Licensing and capability gates
LlamaLogic MIT is a reported research lead: verify exact revision/files and notices. DBPF decoding alone is not full 3D reconstruction. Sims 4 Studio current version/license are unverified here. SimRipper GPL, esplugin GPL, Hytale Blockbench plugin GPL and litematica-preview-core AGPL require exact upstream/version and compatibility review before reuse.

esplugin header/plugin information is not full record decoding. Verify canonical upstream, license, current scope and redistribution rights for all specialist tools before selection. Rust archive/rendering candidates must win representative correctness and resource comparisons, not merely be newer or written in Rust.

## Truthful preview states
Distinguish metadata-only, embedded thumbnail, generated static render, interactive 3D, fully evaluated scene, partial/missing dependencies, unsupported, corrupt and denied. Never substitute a screenshot for claimed 3D reconstruction. Swatch controls must change actual rendered material when claiming 3D swatches.

## Safety and retained evidence
Read-only inputs; no automatic scripts, mod execution, game mutation, dependency downloads or proprietary fixture publication. Bound file/entry/decompression/geometry/texture counts, CPU, memory, wall time and workers. Enforce isolated rendering with restricted file/network access; use truthful fallback if safety cannot be enforced. Audio autoplay off.

Retain tool/revision/license, permitted fixture provenance, exact build/hardware, cold/warm p50/p95/p99 latency, UI stalls, peak memory/CPU/disk, cancellation and visual/correctness failures. Compare embedded previews, lightweight interactive rendering and full scene evaluation separately. Near-instant response and minimal idle resources remain measured goals, not guarantees.

[Release milestone](https://github.com/Herbertofury/Hover-App/milestone/1) · [Home](https://github.com/Herbertofury/Hover-App/wiki)
