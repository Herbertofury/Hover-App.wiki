## Dedicated game plans

Each game has its own acceptance milestone and wiki page. These are planned scopes, not a supported-game release list.

Implementation checkpoint, 2026-11-12: [foundation PR #36](https://github.com/Herbertofury/Hover-App/pull/36) and [DBPF correction #37](https://github.com/Herbertofury/Hover-App/pull/37) are merged. The [support-status file](https://github.com/Herbertofury/Hover-App/blob/main/docs/support-status.json) tracks every existing milestone without declaring engine-wide support. DBPF 2.1 index metadata matches LlamaLogic 5.3.0 on a 20-entry upstream test package; this does not establish CC dependencies, images, swatches or 3D. No listed game has passed its full game/build fixture, rendering or packaged-release acceptance gates.

- [Skyrim](Skyrim) · [milestone 2](https://github.com/Herbertofury/Hover-App/milestone/2)
- [Fallout 4](Fallout-4) · [milestone 8](https://github.com/Herbertofury/Hover-App/milestone/8)
- [Starfield](Starfield) · [milestone 3](https://github.com/Herbertofury/Hover-App/milestone/3)
- [Sims 4](Sims-4) · [milestone 4](https://github.com/Herbertofury/Hover-App/milestone/4)
- [Minecraft Java](Minecraft-Java) · [milestone 5](https://github.com/Herbertofury/Hover-App/milestone/5)
- [Minecraft Bedrock](Minecraft-Bedrock) · [milestone 6](https://github.com/Herbertofury/Hover-App/milestone/6)
- [Hytale](Hytale) · [milestone 7](https://github.com/Herbertofury/Hover-App/milestone/7)

## Shared work and truthful completion
Core parser/runtime/UI/release work and cross-game specialist tasks remain in [milestone 1](https://github.com/Herbertofury/Hover-App/milestone/1). GitHub issues have only one milestone; game acceptance issues link shared implementations rather than duplicating them. A game milestone closes only with game-specific fixture, visual, safety, performance and packaged-release evidence.

Shared native WIC/GIF process containment passed job-limit/fault tests and 55 real-app checks on both Windows toolchains in [PR #42](https://github.com/Herbertofury/Hover-App/pull/42). This does not add game-format support or establish permission sandboxing. [Containment evidence and remaining boundaries](https://github.com/Herbertofury/Hover-App/blob/main/docs/decoder-containment.md) apply only to those image decode paths.

The later [reload recovery #43](https://github.com/Herbertofury/Hover-App/pull/43) and [native measurement probe #44](https://github.com/Herbertofury/Hover-App/pull/44) passed both Windows toolchains with 60 actual-app checks plus the performance smoke probe. These shared services still do not establish any additional game-specific format/fidelity support.

[LPAC decoder permissions #45](https://github.com/Herbertofury/Hover-App/pull/45) is merged with actual Windows denial probes, CPU/resource tests, six generated codec comparisons and 61 assertions per GUI/console entry on both toolchains. [The scoped evidence](https://github.com/Herbertofury/Hover-App/blob/main/docs/decoder-permissions.md) adds no game-format, dependency or rendering claim; all per-game gates above remain open.

[New game template](New-game-template) | [Format research](Format-research-and-specialist-comparison) | [Bethesda deep research](Bethesda-specialist-research-and-delivery-plan)

## Engine families and REDengine games
Engine support is verified per actual title/build, not universally inferred. Cyberpunk and Witcher use distinct REDengine generations, not Unreal/Unity.
- [Unreal Engine](Unreal-Engine) · [milestone 9](https://github.com/Herbertofury/Hover-App/milestone/9)
- [Unity](Unity) · [milestone 10](https://github.com/Herbertofury/Hover-App/milestone/10)
- [Cyberpunk 2077](Cyberpunk-2077) · [milestone 11](https://github.com/Herbertofury/Hover-App/milestone/11)
- [The Witcher 3](The-Witcher-3) · [milestone 12](https://github.com/Herbertofury/Hover-App/milestone/12)

## Additional dedicated game plans
- [Oblivion original](Oblivion-original) · [milestone 13](https://github.com/Herbertofury/Hover-App/milestone/13)
- [Oblivion Remastered](Oblivion-Remastered) · [milestone 14](https://github.com/Herbertofury/Hover-App/milestone/14)
- [Terraria and tModLoader](Terraria-and-tModLoader) · [milestone 15](https://github.com/Herbertofury/Hover-App/milestone/15)
- [Stardew Valley](Stardew-Valley) · [milestone 16](https://github.com/Herbertofury/Hover-App/milestone/16)
- [Baldurs Gate 3](Baldurs-Gate-3) · [milestone 17](https://github.com/Herbertofury/Hover-App/milestone/17)

## Engine research queue
Research queue only, not shipped support or a popularity ranking. Validate actual games, format versions, lawful access and specialist licenses before opening implementation claims.
- Source 1 / Source 2: distinct VPK/material/model/map formats; [ValveResourceFormat](https://github.com/ValveResourceFormat/ValveResourceFormat) is a Source 2 specialist starting point, not universal Source 1 compatibility.
- id / Doom / Quake: research WAD/PAK and game-specific map/model generations separately.
- Godot: investigate versioned PCK/resources without executing scenes/scripts.
- MonoGame / XNA / FNA: [content pipeline architecture](https://docs.monogame.net/articles/getting_to_know/whatis/content_pipeline/CP_Architecture.html); XNB readers/types may be game-specific.
- GameMaker and Ren'Py: inspect package/asset metadata where documented; never run scripts or bypass protected content.
- RE Engine, RAGE, Larian and FromSoftware: identify each title/version and maintained specialist before decoding assets.
- O3DE; CryEngine and Frostbite: further official-format/tool/license research required. Engine names alone do not establish parser support.

## Mod community discovery queue
Fallout 3, Fallout New Vegas, Morrowind, RimWorld, Factorio, Project Zomboid, Garry's Mod, Cities: Skylines, Lethal Company, Valheim and Risk of Rain 2 are research candidates, not a measured most-popular list or completed adapters. Use [Thunderstore communities](https://thunderstore.io/communities/) where applicable plus each game's official/community documentation. Do not assume every listed game is on Thunderstore or uses the same engine/mod format.

For each candidate: confirm user relevance and formats, inventory maintained specialist tools, pin licenses/revisions, define useful previews/dependency information, obtain permitted fixtures, compare fidelity/resources, then add a dedicated page/milestone using the template. Never auto-download mods or expose private inventories.

[Native development installation and CLI tests](Native-Windows-testing-and-development-installation) now exercise exact MSI packages and real installed GUI/console previews through upgrade, incoming-payload failure, explicit local rollback and uninstall (PR #46, Rust 1.95/1.99 Windows CI). The DBPF fixture still establishes index metadata only. These shared delivery tests add no game-format fidelity or completed game milestone.

[Native comparison and installed-app evidence](Native-file-comparison-and-agent-testing): two-to-four independent previews and bounded differences; actual older-to-newer local development update verified. Physical Explorer/game fidelity and release gates remain open.
