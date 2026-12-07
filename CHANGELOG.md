# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.6.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.5.0...strata--v1.6.0) (2026-12-06)


### Added

* plan skills (`strata-plan`, `strata-plan-work`, `strata-plan-lead`): when the sponsor chose Auto for agents on a plan, the lead accepts the proposals that it can name and each ready milestone with `accept_proposals` and `accept_milestone`, and tells the sponsor what it accepted. In Ask it gives the review link. ([#87](https://github.com/strata-space/strata-claude-plugin/issues/87)) ([10d2cb3](https://github.com/strata-space/strata-claude-plugin/commit/10d2cb3))

## [1.5.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.4.0...strata--v1.5.0) (2026-12-05)


### Added

* Cursor inbox watch hooks in `cursor/hooks.json` that run `strata inbox hook --host cursor`. They follow the Cursor hook reference and are not proven live yet. They need strata CLI 4.1.0 or later. ([#83](https://github.com/strata-space/strata-claude-plugin/issues/83)) ([8d12b31](https://github.com/strata-space/strata-claude-plugin/commit/8d12b31))
* plan skills (`strata-plan`, `strata-plan-work`, `strata-plan-lead`): report each item with its title and a link, ask a person a question that stands on its own, and claim as a persona ([#85](https://github.com/strata-space/strata-claude-plugin/issues/85)) ([3237fcd](https://github.com/strata-space/strata-claude-plugin/commit/3237fcd))

## [1.4.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.3.0...strata--v1.4.0) (2026-12-02)


### Added

* inbox watch hooks for Claude Code and Codex that run `strata inbox hook`, and the `strata-inbox` skill ([#79](https://github.com/strata-space/strata-claude-plugin/issues/79)) ([993b8a6](https://github.com/strata-space/strata-claude-plugin/commit/993b8a6))
* inbox watch hooks for the Antigravity CLI (`agy`): root `plugin.json`, `hooks.json` and `mcp_config.json` ([#80](https://github.com/strata-space/strata-claude-plugin/issues/80)) ([584029f](https://github.com/strata-space/strata-claude-plugin/commit/584029f))
* inbox rules in `strata-plan-work`, `strata-plan-lead` and `strata-inbox`: call `inbox_read` at session start, after each plan item and before a claim, act on the "Strata inbox:" line at a safe point, and use `waitSeconds` only while the work needs the answer ([#81](https://github.com/strata-space/strata-claude-plugin/issues/81)) ([1378cf6](https://github.com/strata-space/strata-claude-plugin/commit/1378cf6))

The inbox watch needs strata CLI 4.1.0 or later. With an older CLI, the hooks do nothing.

## [1.3.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.2.3...strata--v1.3.0) (2026-11-28)


### Added

* plan skills strata-plan, strata-plan-work and strata-plan-lead ([#77](https://github.com/strata-space/strata-claude-plugin/issues/77)) ([01bd9b4](https://github.com/strata-space/strata-claude-plugin/commit/01bd9b47e417b3ac5b4b51086d9f2edc2c0497f6))

## [1.2.3](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.2.2...strata--v1.2.3) (2026-11-11)


### Fixed

* stop sending the tool-groups header; the server default covers comments ([#75](https://github.com/strata-space/strata-claude-plugin/issues/75)) ([6e812bb](https://github.com/strata-space/strata-claude-plugin/commit/6e812bb45bf2e639a9d6b77e5b0c932835db7ddd))

## [1.2.2](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.2.1...strata--v1.2.2) (2026-11-11)


### Fixed

* move tests out so the directory accepts the plugin ([#73](https://github.com/strata-space/strata-claude-plugin/issues/73)) ([364b537](https://github.com/strata-space/strata-claude-plugin/commit/364b537fe28fff2757efb956383890736b35a8d5))

## [1.2.1](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.2.0...strata--v1.2.1) (2026-11-11)


### Fixed

* strip embedded metadata from listing images ([#71](https://github.com/strata-space/strata-claude-plugin/issues/71)) ([e2e335c](https://github.com/strata-space/strata-claude-plugin/commit/e2e335c1e802a2c2e8c6d902b4606328e2d95b53))
* use the StrataSpace product name in all user-facing text ([#70](https://github.com/strata-space/strata-claude-plugin/issues/70)) ([e5f2ab2](https://github.com/strata-space/strata-claude-plugin/commit/e5f2ab26a276214b0aac1c7e629aa8d13ebcea02))

## [1.2.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.1.2...strata--v1.2.0) (2026-10-27)


### Added

* StrataSpace brand logo for directory listings ([#63](https://github.com/strata-space/strata-claude-plugin/issues/63)) ([c66b3ef](https://github.com/strata-space/strata-claude-plugin/commit/c66b3efbabf9086dfb41e1b0098259d9725777d6))
* unblock directory review, rename to StrataSpace, add Cursor manifest ([#62](https://github.com/strata-space/strata-claude-plugin/issues/62)) ([1b43c41](https://github.com/strata-space/strata-claude-plugin/commit/1b43c4158b4817d74d9d274e61732c262c4b927d))

## [1.1.2](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.1.1...strata--v1.1.2) (2026-10-24)


### Fixed

* **strata-presentation:** unthemed previews only when settings fail to parse ([#59](https://github.com/strata-space/strata-claude-plugin/issues/59)) ([ecec282](https://github.com/strata-space/strata-claude-plugin/commit/ecec282cea42b53f9f4bb3474ea735679c86f8a5))

## [1.1.1](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.1.0...strata--v1.1.1) (2026-10-24)


### Fixed

* match the presentation skill to the live grammar and tools ([#56](https://github.com/strata-space/strata-claude-plugin/issues/56)) ([cd6010a](https://github.com/strata-space/strata-claude-plugin/commit/cd6010a14408005adbf2a7a580dfe3913e61f391))
* pin mcp-remote to an exact version in the npx launcher ([#55](https://github.com/strata-space/strata-claude-plugin/issues/55)) ([7ba4467](https://github.com/strata-space/strata-claude-plugin/commit/7ba44676a03f17e9e2677382f8995aa96d811ba9))
* **strata-review, strata-doctor:** use the single-operation comment tools ([#57](https://github.com/strata-space/strata-claude-plugin/issues/57)) ([c8c9ead](https://github.com/strata-space/strata-claude-plugin/commit/c8c9ead6bcdbd9b910a9a88f7e86d5926244d2da))

## [1.1.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v1.0.0...strata--v1.1.0) (2026-10-06)


### Added

* add the strata-blog authoring skill ([#52](https://github.com/strata-space/strata-claude-plugin/issues/52)) ([7eda265](https://github.com/strata-space/strata-claude-plugin/commit/7eda26558e1d58c690a84d444482b24afae63d34))

### Fixed

* link documents through the app's workspace-chooser deep link ([#53](https://github.com/strata-space/strata-claude-plugin/issues/53)) ([108b91e](https://github.com/strata-space/strata-claude-plugin/commit/108b91edf77199a27f66a7e4901d531f101405b8))

## [1.0.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.7.1...strata--v1.0.0) (2026-09-22)


### ⚠ BREAKING CHANGES

* use canonical api.strata.space MCP endpoint

### Added

* add the shared presentation authoring skill ([#50](https://github.com/strata-space/strata-claude-plugin/issues/50)) ([33e3cf6](https://github.com/strata-space/strata-claude-plugin/commit/33e3cf64d1e4e84c8142b88e71593bbefa564d74))
* use canonical api.strata.space MCP endpoint ([89177ec](https://github.com/strata-space/strata-claude-plugin/commit/89177ec7e84abebe9684ce6303364af780d1ee57))

## [0.7.1](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.7.0...strata--v0.7.1) (2026-07-01)


### Fixed

* **strata-spaces:** default mount path to ./spaces under CWD ([#45](https://github.com/strata-space/strata-claude-plugin/issues/45)) ([1a919e9](https://github.com/strata-space/strata-claude-plugin/commit/1a919e97a06c75425118004281a6147840957b89))

## [0.7.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.6.0...strata--v0.7.0) (2026-06-12)


### Added

* Codex packaging via a second host manifest with lockstep versioning ([#43](https://github.com/strata-space/strata-claude-plugin/issues/43)) ([7aed804](https://github.com/strata-space/strata-claude-plugin/commit/7aed8045b4d98c500fc541eabb3ce17ba052d2ac))

## [0.6.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.5.2...strata--v0.6.0) (2026-06-10)


### Added

* **skills:** unified-agent CLI — agent health in doctor, agent-era link lifecycle, Windows reach ([#41](https://github.com/strata-space/strata-claude-plugin/issues/41)) ([8a2e7ea](https://github.com/strata-space/strata-claude-plugin/commit/8a2e7ea875c26ba8441e3913033507da3a6a0f46))
* **strata-doctor:** surface the supervised sync daemon log cross-platform ([#38](https://github.com/strata-space/strata-claude-plugin/issues/38)) ([715c243](https://github.com/strata-space/strata-claude-plugin/commit/715c24301b0d7ab061dc41a326f1df49c9b8d13f))

## [0.5.2](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.5.1...strata--v0.5.2) (2026-06-08)


### Changed

* correct the Homebrew tap name in the CLI install note ([#36](https://github.com/strata-space/strata-claude-plugin/issues/36)) ([194bc8a](https://github.com/strata-space/strata-claude-plugin/commit/194bc8a2d25acb2ed37f01688cacdc661728ba3b))

## [0.5.1](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.5.0...strata--v0.5.1) (2026-06-08)


### Changed

* move the marketplace to its own repo ([#30](https://github.com/strata-space/strata-claude-plugin/issues/30)) ([0da9183](https://github.com/strata-space/strata-claude-plugin/commit/0da91830ee11066e59c710e6faf4ab3b669bb452))

## [0.5.0](https://github.com/strata-space/strata-claude-plugin/compare/strata--v0.4.0...strata--v0.5.0) (2026-06-02)


### Added

* **doctor:** detect stuck mount / leaked carrier disk and route recovery ([#19](https://github.com/strata-space/strata-claude-plugin/issues/19)) ([e1bfa29](https://github.com/strata-space/strata-claude-plugin/commit/e1bfa29a01d5602fc86ea5a3868ffe785b27af72))
* **doctor:** diagnose Linux FUSE runtime, symmetric with macOS FSKit ([0d99ffe](https://github.com/strata-space/strata-claude-plugin/commit/0d99ffe06a62f88c429d169c97d31aedc53b99f7))
* **publish:** default new docs to private + scope picker ([#16](https://github.com/strata-space/strata-claude-plugin/issues/16)) ([1819212](https://github.com/strata-space/strata-claude-plugin/commit/1819212a722c117ddcd3b927c6c3b809bcd9c7ad))
* **skills:** live folder-sync API + new-arch sync troubleshooting ([#22](https://github.com/strata-space/strata-claude-plugin/issues/22)) ([2d8dcad](https://github.com/strata-space/strata-claude-plugin/commit/2d8dcadab556a249e2b855d1b81c77c49e658d31))


### Fixed

* **fskit:** detect FSKit module via pluginkit, not systemextensionsctl ([cac758d](https://github.com/strata-space/strata-claude-plugin/commit/cac758ddae0a763c716b0201cf071b27910576e0))
* **publish:** rework scope picker to the folder-placement model ([#18](https://github.com/strata-space/strata-claude-plugin/issues/18)) ([f0b4162](https://github.com/strata-space/strata-claude-plugin/commit/f0b41628dd5059bad840205441aae934ce74ee29))
* **skills:** correct CLI jq shapes, ungate the doctor probe, set plan expectations ([#17](https://github.com/strata-space/strata-claude-plugin/issues/17)) ([e5bd3be](https://github.com/strata-space/strata-claude-plugin/commit/e5bd3be7840fd9ebfde131085e2f71e0bc917b52))
* **strata-doctor:** sync status subcommand is human-readable, not JSON ([#23](https://github.com/strata-space/strata-claude-plugin/issues/23)) ([58fa567](https://github.com/strata-space/strata-claude-plugin/commit/58fa567d2789ff1e161e094fe910bd651913bb54))
* **strata-spaces:** choose install mode up-front so "install" defaults to sync ([#25](https://github.com/strata-space/strata-claude-plugin/issues/25)) ([a8da374](https://github.com/strata-space/strata-claude-plugin/commit/a8da37473421c52dcd81d1bb89b6f81c239a05d5))
* **strata-spaces:** drop removed --writable flag (writable is the CLI default) ([#20](https://github.com/strata-space/strata-claude-plugin/issues/20)) ([bbf2f55](https://github.com/strata-space/strata-claude-plugin/commit/bbf2f558db84f8822937bd5d8c176d78f4782996))

## [0.4.0](https://github.com/strata-space/strata-claude-plugin/compare/v0.3.0...v0.4.0) (2026-05-23)


### Added

* **085:** plugin scaffolding + MountState enrichment (Phases 1-2) ([9967679](https://github.com/strata-space/strata-claude-plugin/commit/9967679f9b779221eb9c3b30f3bfa33c8073bc66))
* **085:** SKILL.md content + VM smoke tests (Phases 3-8) ([81c05a3](https://github.com/strata-space/strata-claude-plugin/commit/81c05a3615d01e42d72b8bb2e0d77ad1cae3835f))
* self-host as a custom marketplace ([#4](https://github.com/strata-space/strata-claude-plugin/issues/4)) ([67c2ba5](https://github.com/strata-space/strata-claude-plugin/commit/67c2ba501b01db7abbec7d6f49a349ff6fac31a9))
* strata-doctor diagnostic skill (+ pending release-please CI) ([#7](https://github.com/strata-space/strata-claude-plugin/issues/7)) ([a70f600](https://github.com/strata-space/strata-claude-plugin/commit/a70f600cb03e8960fe3b78f2eb9bdcd5e7afaba9))
* Tier-1 skills (research, publish, review); retire strata-mcp-setup ([#5](https://github.com/strata-space/strata-claude-plugin/issues/5)) ([29ac9b0](https://github.com/strata-space/strata-claude-plugin/commit/29ac9b09cb1fb3dc8a01dd260bad821a2c7a3572))


### Fixed

* **fskit:** correct system-extension enablement advice + add doctor probe ([#9](https://github.com/strata-space/strata-claude-plugin/issues/9)) ([29d2d6c](https://github.com/strata-space/strata-claude-plugin/commit/29d2d6c896a8e0c00fee7a42454b852a885ef23e))
* **strata-doctor:** correct CLI default-URL claim; probe effective apiUrl ([#8](https://github.com/strata-space/strata-claude-plugin/issues/8)) ([73de68d](https://github.com/strata-space/strata-claude-plugin/commit/73de68d581128730709c2797320214e6d255eea2))

## [0.3.0] - 2026-05-22

### Added
- `strata-doctor` skill: diagnose why Strata is not working in Claude and map
  each failure to a concrete next step. Probes MCP connectivity (registered,
  signed in, write scope, tool groups) and, when the CLI is present, its auth
  state, FSKit system-extension state, mount health, and the most recent write
  failure. Read-only: it routes to a fix, never remediates by side effect.

### Fixed
- `strata-doctor` no longer claims the CLI defaults to a local dev URL. The
  released CLI defaults to production (matching the bundled MCP endpoint), so
  the environment-consistency check now reads the effective `apiUrl` from
  `strata status --json` instead of guessing from an unset env var.
- macOS FSKit enablement advice (in `strata-spaces` and `strata-doctor`) now
  routes through the **By Category** view in System Settings, since the **By
  App** toggle is broken on macOS Tahoe, and enables the **Strata CLI** module
  under File System Extensions. `strata-doctor` also gains an FSKit
  system-extension probe, the most common cause of a silent mount failure.

## [0.2.0] - 2026-05-21

### Added
- `strata-research` skill: answer a question from your Spaces with citations,
  over the bundled MCP server. Read-only, no CLI install required.
- `strata-publish` skill: create a document from a draft, or `sync push` a
  folder of Markdown into a Space (creates, updates, and trashes to match).
- `strata-review` skill: leave anchored comments on a document via the MCP
  `manage_comments` tool. Reviews by commenting; never rewrites the body.
- `.claude-plugin/marketplace.json` makes this repo a self-hosted
  marketplace. Users can now add it directly with
  `/plugin marketplace add strata-space/strata-claude-plugin` and install
  with `/plugin install strata@strata-space`, independent of any
  Anthropic-operated catalog.

### Changed
- `.mcp.json` now enables the `comments` tool group via the
  `X-Strata-Tool-Groups` header, which unlocks `manage_comments` (and, on the
  same group, `manage_suggestions`) for `strata-review`. This affects every
  existing user on upgrade, not just new installers.

### Removed
- `strata-mcp-setup` skill: redundant. The bundled `.mcp.json` auto-registers
  the Strata MCP server on install, so there is no manual setup step in Claude
  Code or Claude Desktop. Configuration notes for other MCP clients moved to
  the README.

## [0.1.1] - 2026-05-20

### Changed
- MCP endpoint URL updated from `https://api.strata.space/mcp` to
  `https://api.prod.us-east-2.strata.space/mcp` (the actual deployment).
  The `api.strata.space` host did not resolve, so the previous release
  registered a dead MCP server with users' Claude clients.

## [0.1.0] - 2026-05-20

### Added
- `strata-spaces` skill: macOS FSKit / Linux FUSE mount lifecycle with
  static-snapshot fallback.
- `strata-mcp-setup` skill: register `https://api.strata.space/mcp` with
  Claude Desktop, Code, Cursor, VS Code, Zed, Continue, Cline, and Windsurf.
- Cross-platform smoke tests (`tests/`) and per-OS first-mount rehearsals.
- GitHub Actions: shellcheck and cross-platform smokes on every PR.
