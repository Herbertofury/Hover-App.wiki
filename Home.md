# Hover

Hover is the app name. **Hover-App** is the GitHub repository name.

## Purpose
Fast, lightweight desktop hover previews and useful inspection of mod files, with a Rust-native implementation and minimal idle resource use.

## Current status
The desktop source was recovered and merged in [foundation PR #36](https://github.com/Herbertofury/Hover-App/pull/36), with the original desktop project preserved separately. Windows CI passed on Rust 1.95 and 1.99. The [DBPF metadata correction #37](https://github.com/Herbertofury/Hover-App/pull/37) is also merged with both CI toolchains passing; its local suite has 34 parent tests plus a concurrent-file subprocess probe. A 20-entry upstream package index matches LlamaLogic 5.3.0. This is metadata/reader evidence, not real-game visual fidelity or Explorer interaction proof. No ready-to-use release is claimed.

The foundation adds bounded replacement scheduling, stale-content invalidation, explicit media playback, local/cloud/link read guards, source sharing, Unicode path fixes, ZIP allocation guards and full license notices. [Placement fix #38](https://github.com/Herbertofury/Hover-App/pull/38) is also merged: it selects the cursor monitor work area and prevents tiny-area placement panics. Its 36-test Windows source suite and both toolchain CI checks pass; actual mixed-DPI/monitor UI certification remains open. See [current evidence and remaining gates](https://github.com/Herbertofury/Hover-App/blob/main/docs/current-status.md) and the [per-milestone support status](https://github.com/Herbertofury/Hover-App/blob/main/docs/support-status.json).

Supported Windows UI automation currently fails before app input with a kernel-assets/path error. Hover, accessibility/DPI, real-game fixtures, installer, updates, restart and rollback remain unverified or incomplete. All game milestones remain open. A source build and a short idle smoke sample do not certify a release.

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
