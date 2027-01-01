# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.11.4] - 2027-01-01

### Fixed

- fix: find weekly notes without the Periodic Notes plugin (d981373)
- (9aef703)

### Other

- chore(deps-dev): bump the dev-dependencies group with 5 updates (45227b7)
- (0033f36)
- chore(deps-dev): bump eslint from 9.39.5 to 10.9.1 (94c3fd0)
- (be47e7e)
- chore(deps-dev): bump @humanfs/node from 0.16.7 to 0.16.8 (f8f0540)
- (3ec667e)
- chore(deps-dev): bump nano-staged from 0.9.0 to 1.0.2 (eabd2b6)
- (876109a)
- chore(deps-dev): bump fast-uri from 3.1.6 to 3.1.8 (cfd2217)
- (3fdf357)
- chore(deps-dev): bump the dev-dependencies group with 9 updates (f06bba9)
- (8fc4541)
- chore(deps-dev): bump brace-expansion from 1.1.18 to 1.1.21 (ccc43e7)
- (bae753d)
- chore(deps-dev): bump handlebars from 4.7.9 to 4.7.10 (6ac165f)
- (656b854)
- chore(deps-dev): bump fast-uri from 3.1.8 to 3.1.9 (2dc80ad)
- (679fe48)
- chore(deps-dev): bump the dev-dependencies group with 6 updates (bf577d5)
- (849b9fd)
- chore(deps-dev): bump @eslint/js from 9.39.5 to 10.0.1 (7e2fe19)
- (7f34dad)
- chore(deps-dev): bump the dev-dependencies group with 7 updates (a45a573)
- (5247731)
- chore: bump moment and obsidian (bd0b7a8)
- (53eff80)
- chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 (cfab538)
- (86dfa1e)
- chore(deps-dev): bump the dev-dependencies group with 6 updates (7e7f707)
- (d0378d2)
- chore(deps-dev): bump ws from 8.22.0 to 8.23.4 (22677d3)
- (80a45d8)
- chore: bump js-yaml (0d80fc9)
- (903a7ff)

## [0.11.3] - 2026-08-26

### Fixed

- fix: carry over again when a note is deleted and recreated (e3b7081)
- (9e06230)

### Other

- chore: log what carry over found and why it was empty (c9f2ec3)
- [skip ci] Update version to v0.11.3 (06b46d9)

## [0.11.2] - 2026-08-26

### Fixed

- fix: handle a missing periodic note without throwing (4f73bcf)
- (cfeada6)

### Other

- [skip ci] Update version to v0.11.2 (1c43962)

## [0.11.1] - 2026-08-26

### Fixed

- fix: honour core Daily Notes and Calendar when resolving availability (58b92ce)
- fix: carry over into notes created before the listener is registered (22fc606)
- (4aff0fc)

### Other

- [skip ci] Update version to v0.11.1 (dd700fc)

## [0.11.0] - 2026-08-26

### Added

- feat: mark carried over tasks in the previous note (b445f90)
- (fdc567c)

### Changed

- refactor: recognise custom task statuses (f1a6c9c)

### Documentation

- docs: clarify the two carry over marking settings (90d74c8)
- docs: spell out what each carry over marking setting produces (66b36d9)
- docs: update settings screenshot for the carry over status setting (e6ba599)

### Other

- chore: resolve dependabot security alerts (6778039)
- (090b978)
- [skip ci] Update version to v0.11.0 (8a81f09)

### Testing

- test: replace archived jest-environment-obsidian with jsdom and a DOM shim (9da54b4)
- (c86cbfd)

## [0.10.0] - 2026-08-24

### Added

- feat: clear community directory scan findings and adopt declarative settings (65d1f31)
- (f3fc8d7)

### Other

- chore: update README to match obsidian plugin name (8bc65a9)
- [skip ci] Update version to v0.10.0 (a61b03e)

## [0.9.0] - 2026-08-23

### Added

- feat: make the Periodic Notes plugin optional (79bc94d)
- (5bd4729)

### Other

- chore(deps-dev): bump brace-expansion from 1.1.12 to 1.1.18 (71cd9a2)
- (7f74a15)
- [skip ci] Update version to v0.9.0 (e903d09)

## [0.8.3] - 2026-08-23

### Fixed

- fix: repair release pipeline and harden dependabot auto-merge (f50ae64)
- (c0c4f8f)

### Other

- chore(deps-dev): bump the typescript-eslint group with 2 updates (cf11e6a)
- (6274e56)
- chore(deps-dev): bump ts-jest in the jest group across 1 directory (9a365b7)
- (0e7c099)
- chore(deps-dev): bump the dev-tools group across 1 directory with 2 updates (9e4c1a4)
- (50c10ab)
- chore(deps-dev): bump @types/node from 26.1.1 to 26.1.2 (d86cc9b)
- (a59ac38)
- chore(deps-dev): bump lint-staged (af71432)
- (1f7a96b)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (76d3dd2)
- (a04beee)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (6fe7074)
- (4f70e98)
- chore(deps-dev): bump @types/node from 26.1.2 to 26.2.0 (a539789)
- (c18e189)
- chore(deps-dev): bump esbuild from 0.28.1 to 0.28.2 (49e6ae0)
- (fec7a21)
- chore: reduce dependabot volume with monthly cadence and single dev group (8bb8359)
- [skip ci] Update version to v0.8.3 (073e344)

## [0.8.2] - 2026-07-23

### Fixed

- fix: extend jest-environment-obsidian workaround for Jest 30 compatibility (d3611d3)

### Other

- chore(deps-dev): bump the typescript-eslint group with 2 updates (e7c4b4f)
- (f8a347b)
- chore(deps-dev): bump @types/node from 25.6.0 to 25.6.2 (e5b460c)
- (4548ee8)
- chore(deps-dev): bump builtin-modules from 5.1.0 to 5.2.0 (9221103)
- (882b1d2)
- chore(deps-dev): bump lint-staged (98abe66)
- (e4d6229)
- chore: bump obsidian-periodic-notes-provider from 0.1.1 to 1.0.1 (a6a8ada)
- (d4506de)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (38a8c53)
- (df6cdbe)
- chore(deps-dev): bump @types/node from 25.6.2 to 25.9.0 (dc929cc)
- (f0fa809)
- chore(deps-dev): bump lint-staged (6a33ee6)
- (f4992bc)
- chore(deps-dev): bump @tootallnate/once from 2.0.0 to 2.0.1 (67389be)
- (b8f6661)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (ea42f32)
- (e473526)
- chore(deps-dev): bump @types/node from 25.9.0 to 25.9.1 (f25a5c6)
- (e43e9e4)
- chore: bump obsidian-periodic-notes-provider from 1.0.1 to 2.0.0 (9444f0f)
- (62adb7f)
- chore(deps-dev): bump the jest group across 1 directory with 3 updates (2b75d64)
- (d8dbe81)
- chore(deps-dev): bump lint-staged in the dev-tools group (6e3ebc2)
- (b474fb9)
- chore(deps-dev): bump the typescript-eslint group across 1 directory with 2 updates (e3ead9f)
- (2bddec3)
- chore(deps-dev): bump @types/node from 25.9.1 to 25.9.2 (c1d0b43)
- (5b898f5)
- chore(deps-dev): bump esbuild from 0.28.0 to 0.28.1 (e4eee6d)
- (bdc9222)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (4417395)
- (e41812c)
- chore(deps-dev): bump @types/node from 25.9.2 to 25.9.3 (3b2c7d6)
- (d2a269e)
- chore(deps-dev): bump prettier in the dev-tools group across 1 directory (8bb35e2)
- (883a4ce)
- chore(deps-dev): bump form-data from 4.0.5 to 4.0.6 (e4ad50b)
- (05cd1bf)
- chore: bump actions/checkout from 6 to 7 (f076685)
- (8d7c0b4)
- chore(deps-dev): bump builtin-modules from 5.2.0 to 5.3.0 (86b5b66)
- (330301c)
- chore(deps-dev): bump the typescript-eslint group across 1 directory with 2 updates (7a6f05d)
- (0c75af9)
- chore(deps-dev): bump @types/node from 25.9.3 to 26.0.1 (07f994e)
- (700f2c3)
- chore(deps-dev): bump the dev-tools group across 1 directory with 2 updates (7b18311)
- (ffd9356)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (39f59d3)
- (f63a2ad)
- chore(deps-dev): bump prettier in the dev-tools group across 1 directory (11a7ce9)
- (110d5fc)
- chore(deps-dev): bump @types/node from 26.0.1 to 26.1.0 (3816e92)
- (9392d5a)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (22c51e0)
- (3d3c577)
- chore: bump ws from 8.18.3 to 8.21.0 (dec7299)
- (5c7a0e2)
- chore(deps-dev): bump prettier in the dev-tools group across 1 directory (b2b9f9e)
- (56e82dc)
- chore(deps-dev): bump @types/node from 26.1.0 to 26.1.1 (8c32f3d)
- (c59da80)
- chore: bump actions/setup-node from 6 to 7 (e348288)
- (ecf8afe)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (b3fe947)
- (cf7a8c7)
- [skip ci] Update version to v0.8.2 (11544bb)

## [0.8.1] - 2026-05-04

### Fixed

- fix: allow auto dependabot merges (f719962)
- fix: use GITHUB_TOKEN instead of missing PAT secret for auto-merge (4310497)

### Other

- chore(deps-dev): bump the typescript-eslint group with 2 updates (97f22f9)
- (55da541)
- chore(deps-dev): bump @types/node from 25.1.0 to 25.2.0 (b9ede17)
- (b5f445e)
- chore(deps-dev): bump @types/node from 25.2.0 to 25.2.2 (b4c8c9f)
- (7d39059)
- chore(deps-dev): bump esbuild from 0.27.2 to 0.27.3 (5cd4296)
- (873d148)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (36d13c9)
- (707f2e3)
- chore(deps-dev): bump @types/node from 25.2.2 to 25.2.3 (e61477a)
- (f9e5b33)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (1ffb5b3)
- (724e2dd)
- chore(deps-dev): bump @types/node from 25.2.3 to 25.3.0 (0d58b98)
- (944c2bf)
- chore(deps-dev): bump @types/node from 25.3.0 to 25.3.3 (46b6087)
- (dad6747)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (1364b93)
- (686961c)
- chore(deps-dev): bump minimatch from 3.1.2 to 3.1.5 (9463abc)
- (d78d979)
- chore(deps-dev): bump lint-staged in the dev-tools group (c9c2c65)
- (3f7db05)
- chore: bump actions/upload-artifact from 6 to 7 (4f6866f)
- (0d3b22d)
- chore: bump im-open/code-coverage-report-generator (3095bae)
- (8092d67)
- chore(deps-dev): bump @types/node from 25.3.3 to 25.3.5 (fccf25e)
- (0612540)
- chore: bump ncipollo/release-action from 1.20.0 to 1.21.0 (b518876)
- (25bafa5)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (29e0243)
- (5fe815e)
- chore(deps-dev): bump the jest group with 2 updates (f878c90)
- (925a866)
- chore(deps-dev): bump lint-staged in the dev-tools group (c18b341)
- (21dafbe)
- chore(deps-dev): bump esbuild from 0.27.3 to 0.27.4 (7e82290)
- (ba8ff6a)
- chore(deps-dev): bump @types/node from 25.3.5 to 25.5.0 (eb42501)
- (f22748d)
- chore(deps-dev): bump flatted from 3.3.3 to 3.4.2 (6c9d6d0)
- (d0ee6c0)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (d9c0c64)
- (612d6ea)
- chore: bump picomatch (051c182)
- (e8baa1c)
- chore(deps-dev): bump handlebars from 4.7.8 to 4.7.9 (f7e32e3)
- (3c17edd)
- chore(deps-dev): bump ts-jest from 29.4.6 to 29.4.9 in the jest group (ff9a986)
- (6e148a9)
- chore(deps-dev): bump @types/node from 25.5.0 to 25.5.2 (99a06ec)
- (1203568)
- chore(deps-dev): bump esbuild from 0.27.4 to 0.28.0 (9125ec6)
- (7a388d7)
- chore: bump im-open/process-code-coverage-summary (030a513)
- (2e872f7)
- chore(deps-dev): bump the typescript-eslint group with 3 updates (06c1edb)
- chore: fix dependabot update, revert typescript to 5.9.3 (5ae9b5c)
- (e3af9ef)
- chore(deps-dev): bump prettier in the dev-tools group (a7cc942)
- (92f072e)
- chore(deps-dev): bump @types/node from 25.5.2 to 25.6.0 (a73c7bb)
- (25bf9cb)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (402086e)
- (1294512)
- chore(deps-dev): bump builtin-modules from 5.0.0 to 5.1.0 (6980668)
- (75c00a5)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (e64b204)
- (5d6d01b)
- chore(deps-dev): bump prettier in the dev-tools group (bddb915)
- (823cd00)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (a71f8f0)
- (925357e)
- chore: bump uuid and jest-junit (01da29a)
- (89ff590)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (4310200)
- Merge branch 'main' into dependabot/npm_and_yarn/typescript-eslint-ea513a49e7 (8167c55)
- (37a86c9)
- [skip ci] Update version to v0.8.1 (7dffc5c)

## [0.8.0] - 2026-02-01

### Added

- feat: add kanban reverse sync support (21e18be)
- (2f3cc1f)

### Other

- chore(deps-dev): bump the typescript-eslint group with 2 updates (e6c3cc0)
- (0c46ebb)
- chore(deps-dev): bump prettier in the dev-tools group (1482807)
- (4597e0b)
- chore(deps-dev): bump @types/node from 25.0.9 to 25.0.10 (ed6b0cd)
- (62d7e85)
- [skip ci] Update version to v0.8.0 (15df9a7)

## [0.7.0] - 2026-01-19

### Added

- feat: add status for not-needed (3b7b9aa)
- (e2e0b8f)

### Other

- chore: add codeowners (2af60ce)
- chore(deps-dev): bump prettier in the dev-tools group (3179217)
- (cb66195)
- chore(deps-dev): bump @types/node from 25.0.8 to 25.0.9 (760ebee)
- (9c1e013)
- [skip ci] Update version to v0.7.0 (3b4cf7e)

## [0.6.1] - 2026-01-18

### Fixed

- fix: sub-tasks now working for correctly spaced levels (3ecfdf4)
- (d78a4ba)

### Other

- chore: update dependabot labels (b463bf6)
- chore(deps-dev): bump @types/node from 25.0.3 to 25.0.8 (70bb90b)
- (4750a3f)
- chore(deps-dev): bump the typescript-eslint group with 2 updates (287dac4)
- (332a31f)
- [skip ci] Update version to v0.6.1 (a1b8044)

## [0.6.0] - 2026-01-13

### Added

- feat: support sub-tasks at multiple levels (38e78ef)
- (e902cbc)

### Other

- chore: add more tests for task changes (8144bc2)
- [skip ci] Update version to v0.6.0 (51ecece)

## [0.5.0] - 2026-01-06

### Added

- feat: add loaded event (fde5ed3)
- (f32efda)

### Other

- chore: update deps and workflows to match periodic-notes (3fb2701)
- chore: fix issue with task factory checking dataview status before tasks plugin loaded (cbf23d8)
- (3ef75c7)
- chore: ensure build also releases styles file (7d3fb43)
- chore: fix release notes in build step (6a2e55c)
- [skip ci] Update version to v0.5.0 (5c008ef)

## [0.4.1] - 2025-08-21

### Changed

- Update periodic-notes-provider to extend ts (f0d3341)
- (7b90ab4)

### Other

- [skip ci] Update version to v0.4.1 (53a3f35)

## [0.4.0] - 2025-08-18

### Added

- Add archive for kanban board and auto-archive support (0d6f027)
- (784e937)

### Other

- [skip ci] Update version to v0.4.0 (3b5e814)

## [0.3.0] - 2025-07-30

### Added

- Add Dataview support and split out dataview/emoji tasks (1f03f29)

### Other

- (af513f4)
- [skip ci] Update version to v0.3.0 (7811a72)

## [0.2.1] - 2025-07-23

### Changed

- Update notes provider with fixed version (0a22dfc)
- (d085d7a)

### Other

- [skip ci] Update version to v0.2.1 (8a73ea2)

## [0.2.0] - 2025-07-14

### Changed

- Update to use obsidian-periodic-notes-provider (335a3d6)
- (bf16676)

### Other

- [skip ci] Update version to v0.2.0 (db1d680)

## [0.1.6] - 2025-02-16

### Other

- Ability to ignore task names with regex matches (d7b099b)
- (5ec6157)
- [skip ci] Update version to v0.1.6 (2fe47d1)

## [0.1.5] - 2025-02-12

### Other

- Remove commented out old find/replace in build (bc93d84)
- Carried over tasks can have a prefix (4f76896)
- (083fc6e)
- [skip ci] Update version to v0.1.5 (c98b629)

## [0.1.4] - 2025-02-10

### Other

- Ignore package-lock, too dangerous (3987f7f)
- [skip ci] Update version to v0.1.4 (75193ea)

## [0.1.3] - 2025-02-10

### Other

- Attempt a better package replacement script for build (b901a93)
- [skip ci] Update version to v0.1.3 (32a88dd)

## [0.1.2] - 2025-02-10

### Other

- Ensure package and package-lock are updated together (d274488)
- Bump esbuild from 0.23.1 to 0.25.0 (5902a66)
- (c2796e4)
- [skip ci] Update version to v0.1.2 (661c80d)
- Ensure package and package-lock are updated together (2b8ec50)
- Trigger a new build (bad297b)
- [skip ci] Update version to v0.1.2 (4d0bd90)
- Trigger a new build (b1095e8)
- [skip ci] Update version to v0.1.2 (507de2d)
- Trigger a new build (f50e098)
- [skip ci] Update version to v0.1.2 (9d1a814)

## [0.1.1] - 2025-02-10

### Other

- Use existing header in daily/weekly template if present (1dc5cdf)
- (4174f40)
- [skip ci] Update version to v0.1.1 (3e58bc4)

## [0.1.0] - 2025-02-09

### Fixed

- Fix tests to use latest upload-artifact (203acfd)

### Other

- WIP: Settings for ignored folders (80f0ea5)
- Folders ignored when synchronising Kanban tasks (e3a6111)
- (a4b0779)
- [skip ci] Update version to v0.1.0 (ff053ae)

## [0.0.6] - 2025-01-26

### Added

- Add file suggest for kanban board, stop trying to resolve it (ad9ea21)
- (be664f9)

### Other

- npm audit (c5749c2)
- [skip ci] Update version to v0.0.6 (f7d2d69)

## [0.0.5] - 2025-01-25

### Changed

- Update code coverage action (3feff41)
- Update thresholds to be representative (680db84)

### Other

- Reset date in note classes to ensure it is always a current date/time (1ff033e)
- Only run testing workflow on PR (6321736)
- (9860f0e)
- [skip ci] Update version to v0.0.5 (31c6508)

## [0.0.4] - 2024-11-15

### Changed

- Updated code based on release feedback (136443f)
- (59936ac)

### Other

- [skip ci] Update version to v0.0.4 (2f558ed)

## [0.0.3] - 2024-11-13

### Fixed

- Fix issue with manifest and version generation (71f03f7)

### Other

- [skip ci] Update version to v0.0.3 (b35e89a)

## [0.0.2] - 2024-11-04

### Other

- Make repo public (9a06a9d)
- Close initial milestone now development is complete (21a4968)
- Remove tests that require TFile casts, and protect the synchroniser process call (710ebe1)
- (c53c5f7)
- [skip ci] Update version to v0.0.2 (093ab8a)

## [0.0.1] - 2024-11-03

### Added

- Add initial settings page (35b899f)
- (20e37e7)
- Add carry-over support for daily and weekly tasks (38d0684)
- (8464b8e)
- Add heading settings (7c1770d)
- Add due TODO logic, without setting (54e2b69)
- Added due tasks from other locations, removed set due date (4fb4157)
- Add notes tests (9ddc845)
- Add plugin tests (927db9e)
- Adding settings basic logic tests, no onchange (fbb4b21)
- Add build workflow (b31961d)

### Changed

- Refactored and simplified the kanban and task areas (3aa4cea)
- Switch previous note to search baackwards until it finds one (a0f3162)
- Switching threshold to 80% for best endeavours (6c92930)
- Updated README to show full feature set and settings (b39894c)
- Tidy up imports (d2978b4)

### Other

- Initial commit with dummy app (23a2b8f)
- Open the milestone (6febd6c)
- Simplify by removing svelte and using Obsidian settings API (e217638)
- (2d23392)
- Carry over filtering on heading working (165438e)
- (f2c5a6a)
- Very basic kanban support (88eea82)
- (e107c38)
- (75dca98)
- Tasks plugin now optional and due functionality working as expected (dc6a365)
- (000a091)
- Board manager tests (1519606)
- Kanban tests complete (dc4cc9a)
- Finishing tests for now with tasks (c670dce)

### Testing

- (18c5ff3)
