# Hover

Hover is the app name. **Hover-App** is the GitHub repository name.

## Purpose
Fast, lightweight desktop hover previews and useful inspection of mod files, with a Rust-native implementation and minimal idle resource use.

## Current status
The desktop source was recovered and merged in [foundation PR #36](https://github.com/Herbertofury/Hover-App/pull/36), with the original desktop project preserved separately. Windows CI passed on Rust 1.95 and 1.99. The [DBPF metadata correction #37](https://github.com/Herbertofury/Hover-App/pull/37) is also merged with both CI toolchains passing; its local suite has 34 parent tests plus a concurrent-file subprocess probe. A 20-entry upstream package index matches LlamaLogic 5.3.0. This is metadata/reader evidence, not real-game visual fidelity or Explorer interaction proof. No ready-to-use release is claimed.

The foundation adds bounded replacement scheduling, stale-content invalidation, explicit media playback, local/cloud/link read guards, source sharing, Unicode path fixes, ZIP allocation guards and full license notices. [Placement fix #38](https://github.com/Herbertofury/Hover-App/pull/38) is also merged: it selects the cursor monitor work area and prevents tiny-area placement panics. Its 36-test Windows source suite and both toolchain CI checks pass; actual mixed-DPI/monitor UI certification remains open. See [current evidence and remaining gates](https://github.com/Herbertofury/Hover-App/blob/main/docs/current-status.md) and the [per-milestone support status](https://github.com/Herbertofury/Hover-App/blob/main/docs/support-status.json).

[Pinned preview PR #39](https://github.com/Herbertofury/Hover-App/pull/39) is merged. Native Pin/Reload/Close, scoped keyboard navigation and compatible image/text/list view restoration passed the hosted Windows lifecycle test on Rust 1.95 and 1.99. Actual physical input, accessibility and mixed-DPI certification remain open.

[Agent control PR #40](https://github.com/Herbertofury/Hover-App/pull/40) is merged. Private stdio controls the real `hover.exe`, inspects decoded/native state and exports the production painter with native controls. The 50-check suite passed locally and on both hosted Rust 1.95/1.99 Windows toolchains in [run 43324046891](https://github.com/Herbertofury/Hover-App/actions/runs/43324046891). It uses generated files plus the pinned public DBPF fixture, with source hashes, malformed/cancelled cases, real view/focus and pixel checks. [The protocol, raw evidence and native renders](https://github.com/Herbertofury/Hover-App/blob/main/docs/agent-control.md) state the limits. This app-native route works independently of Computer Use.

[Decoder containment PR #42](https://github.com/Herbertofury/Hover-App/pull/42) is merged at the exact protected-main commit that passed both toolchains in [Windows run 43334578860](https://github.com/Herbertofury/Hover-App/actions/runs/43334578860). WIC/GIF use short-lived native children with enforced Windows job memory/CPU/process limits, wall-time supervision and bounded byte-only pipes. Actual stalled/cancelled/crashed children, denied allocation/descendants, CPU-time termination and 55 real-app assertions passed. [Retained evidence and measured cost](https://github.com/Herbertofury/Hover-App/blob/main/docs/decoder-containment.md) distinguish resource containment from permission isolation; small synthetic decoding is slower through the process boundary.

[Reload recovery #43](https://github.com/Herbertofury/Hover-App/pull/43) and [native performance probe #44](https://github.com/Herbertofury/Hover-App/pull/44) are merged. Both Windows toolchains passed all 60 real `hover.exe` checks and the CLI performance smoke probe at exact main commit `0276815` in [run 43336449875](https://github.com/Herbertofury/Hover-App/actions/runs/43336449875). Repeated missing/corrupt-file reloads now recover the last successful scroll/zoom/pan. The console `hover-agent.exe --stdio` entry also passed all 60 checks locally. [The repeatable probe and raw local measurements](https://github.com/Herbertofury/Hover-App/blob/main/docs/native-performance.md) cover 51 generated-image responses, 16 pan changes and dormant/pinned/minimized CPU/I/O/memory/handle intervals. These are controlled app-native measurements with explicit cache/timer limits, not Explorer, physical-frame or storage-cold results.

[LPAC permission PR #45](https://github.com/Herbertofury/Hover-App/pull/45) is merged at exact tested main commit `edddfb2`. Both Rust 1.95/1.99 Windows jobs passed native private-file/registry/parent-memory denial, loopback denial, handle exclusion, ordinary-AppContainer rejection, actual LPAC CPU termination, six generated format comparisons, and **61 checks for each GUI and console app entry** in [run 43346989862](https://github.com/Herbertofury/Hover-App/actions/runs/43346989862). [Implementation, raw local evidence and remaining boundaries](https://github.com/Herbertofury/Hover-App/blob/main/docs/decoder-permissions.md) distinguish the tested LPAC policy from the earlier resource-only worker. The failed ordinary-AppContainer loopback prototype was not counted as a pass. No global firewall settings/exemptions changed.

Actual Explorer targeting, safe typing/rename/drag/IME behavior, accessibility/DPI, real-game fidelity, further codec/version/profile-write/GPU/broker boundaries, hard parent source-I/O/startup stalls, installer, updates, restart and rollback remain incomplete or unverified. All game milestones remain open. No verified release is claimed.

## Delivery checklist
- [ ] Review and import the existing source safely, excluding secrets, personal data, build artifacts, and unlicensed third-party content.
- [ ] Preserve existing behavior and document supported file formats with actual test evidence.
- [ ] Validate useful Bethesda BSA and Sims package previews using permitted test files; distinguish supported, partial, unsupported, and malformed content.
- [ ] Measure cold/warm preview latency, idle CPU, memory, disk activity, and cancellation responsiveness before and after improvements.
- [ ] Test installation, updates, rollback, startup behavior, and taskbar launch against the delivered binary.
- [ ] Publish a verified release only after functional, safety, and performance checks pass.

## Documentation standards
Record measured results with hardware, build identity, dataset, and test procedure. Treat near-instant response and minimal resource use as goals to verify, not guarantees. Keep private file inventories, credentials, and proprietary fixtures out of this public wiki.

[Source repository](https://github.com/Herbertofury/Hover-App)

Native Windows checkpoint: [development MSI, installed-app tests and lifecycle CLI](Native-Windows-testing-and-development-installation) are verified separately from the remaining physical shell, authenticated update and game-fidelity release gates. See merged [PR #46](https://github.com/Herbertofury/Hover-App/pull/46); no verified release is claimed.

[Native comparison and installed-app evidence](Native-file-comparison-and-agent-testing): two-to-four independent previews and bounded differences; actual older-to-newer local development update verified. Physical Explorer/game fidelity and release gates remain open.
