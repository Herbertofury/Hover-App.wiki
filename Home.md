# Hover

Hover is the app name. **Hover-App** is the GitHub repository name.

## Purpose
Fast, lightweight desktop hover previews and useful inspection of mod files, with a Rust-native implementation and minimal idle resource use.

## Current status
This public repository and wiki are newly initialized. Existing local source has not yet been imported or validated here. A local Rust workspace has been identified, but that is not evidence of a tested release. No ready-to-use release is claimed.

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