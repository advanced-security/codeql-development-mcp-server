# Changelog

All notable changes to the **CodeQL Development MCP Server** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
aligned with the [CodeQL CLI](https://github.com/github/codeql-cli-binaries/releases)
release cadence.

> **Scope**: Only stable (non-pre-release, non-RC) tagged versions are listed.
> Pre-release and release-candidate tags (e.g., `v2.25.0-rc1`) are omitted.

## [Unreleased]

_Changes on `main` since the latest tagged release that have not yet been included in a stable release._

## [v2.27.7] — 2026-12-16

### Highlights

- **Upgraded CodeQL CLI to v2.27.7** and bumped the versions of the bundled query packs without changing their library dependencies. ([#439](https://github.com/advanced-security/codeql-development-mcp-server/pull/439))
- **Restored CodeQL setup on Windows runners and Copilot** by installing `unzip` when needed and using a locked release of the shared setup action. ([#440](https://github.com/advanced-security/codeql-development-mcp-server/pull/440))
- **Fixed security vulnerabilities in transitive dependencies**, including Windows command injection in `cross-spawn` and CVE-2026-111181 in `body-parser`. ([#432](https://github.com/advanced-security/codeql-development-mcp-server/pull/432), [#403](https://github.com/advanced-security/codeql-development-mcp-server/pull/403))

### Fixed

- CodeQL setup now installs `unzip` on Windows runners when it is missing and uses a locked release of the shared setup action for Copilot until it supports the `$/` self-reference syntax. ([#440](https://github.com/advanced-security/codeql-development-mcp-server/pull/440))

### Security

- Updated `body-parser` from 2.3.0 to 2.4.0, fixing CVE-2026-111181 (GHSA-27r3-jxmh-p828). ([#403](https://github.com/advanced-security/codeql-development-mcp-server/pull/403))
- Updated `cross-spawn` from 7.0.6 to 7.1.2, fixing Windows command injection (GHSA-w3gc-668g-rf8f and GHSA-ghv9-86vm-4v8m) and argument injection (GHSA-m6qr-m48x-3xhh). ([#432](https://github.com/advanced-security/codeql-development-mcp-server/pull/432))

### Dependencies

- Updated the CodeQL CLI to v2.27.7 and aligned version-bearing files. The bundled packs retain the v2.27.6 library dependencies. ([#439](https://github.com/advanced-security/codeql-development-mcp-server/pull/439))
- Updated GitHub Actions: `actions/setup-go` 7.0.0 → 7.1.0, `actions/dependency-review-action` 5.0.0 → 5.0.1, `actions/setup-node` 7.1.0 → 7.2.0, and `softprops/action-gh-release` 3.0.4 → 3.0.5. ([#427](https://github.com/advanced-security/codeql-development-mcp-server/pull/427), [#434](https://github.com/advanced-security/codeql-development-mcp-server/pull/434))
- Updated the `glob` devDependency from 14.0.6 to 14.0.8. ([#429](https://github.com/advanced-security/codeql-development-mcp-server/pull/429), [#437](https://github.com/advanced-security/codeql-development-mcp-server/pull/437))

**Full Changelog**: [`v2.27.6...v2.27.7`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.6...v2.27.7)

---

## [v2.27.6] — 2026-11-25

### Highlights

- **Upgraded CodeQL CLI to v2.27.6** and refreshed all bundled language query packs. ([#425](https://github.com/advanced-security/codeql-development-mcp-server/pull/425))

### Dependencies

- Updated the CodeQL CLI to v2.27.6 and aligned version-bearing files and CodeQL pack locks. The packs now use `actions-all` 0.7.3, `cpp-all` 12.4.2, `csharp-all` 7.4.4, `go-all` 9.0.1, `java-all` 9.3.6, `javascript-all` 3.0.2, `python-all` 7.2.11, `ruby-all` 7.1.3, `rust-all` 0.2.27, and `swift-all` 6.8.9. ([#425](https://github.com/advanced-security/codeql-development-mcp-server/pull/425))

**Full Changelog**: [`v2.27.5...v2.27.6`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.5...v2.27.6)

---

## [v2.27.5] — 2026-11-23

### Highlights

- **Upgraded CodeQL CLI to v2.27.5** and refreshed all bundled language query packs. ([#423](https://github.com/advanced-security/codeql-development-mcp-server/pull/423))
- **Hardened the local HTTP transport** against browser-originated requests and DNS rebinding. ([commit](https://github.com/advanced-security/codeql-development-mcp-server/commit/0099cdcdbfbc4c83d758cc4495d0380fc57275da))

### Changed

#### VS Code Extension

- Lowered the minimum supported VS Code version from 1.115.0 to 1.114.0. ([#411](https://github.com/advanced-security/codeql-development-mcp-server/pull/411))
- Explicitly include Node.js and VS Code typings in the extension TypeScript configuration, and document the compatible `@types/vscode` version requirement. ([#422](https://github.com/advanced-security/codeql-development-mcp-server/pull/422))

#### Infrastructure & CI/CD

- Removed the hard-coded npm registry from `.npmrc` so user or organization registry configuration applies to installs; retained the other npm settings. ([#422](https://github.com/advanced-security/codeql-development-mcp-server/pull/422))

### Fixed

- Pinned `@types/vscode` to 1.110.0 so the extension cannot compile against VS Code APIs newer than its supported minimum. ([#422](https://github.com/advanced-security/codeql-development-mcp-server/pull/422))

### Security

- Restricted the local HTTP transport to loopback hosts, rejected browser-originated requests, and replaced non-cryptographic session IDs with UUIDs. ([commit](https://github.com/advanced-security/codeql-development-mcp-server/commit/0099cdcdbfbc4c83d758cc4495d0380fc57275da))
- Updated `hono` from 4.13.13 to 4.13.21, including fixes for JWT signature canonicalization and host changes in client request URLs. ([#421](https://github.com/advanced-security/codeql-development-mcp-server/pull/421))

### Dependencies

- Updated the CodeQL CLI to v2.27.5 and aligned version-bearing files and CodeQL pack locks. The packs now use `actions-all` 0.7.2, `cpp-all` 12.4.1, `csharp-all` 7.4.3, `go-all` 9.0.0, `java-all` 9.3.5, `javascript-all` 3.0.1, `python-all` 7.2.10, `ruby-all` 7.1.2, `rust-all` 0.2.26, and `swift-all` 6.8.8. ([#423](https://github.com/advanced-security/codeql-development-mcp-server/pull/423))
- Updated the Go MCP client dependency `github.com/mark3labs/mcp-go` from 1.4.0 to 1.5.0. ([#409](https://github.com/advanced-security/codeql-development-mcp-server/pull/409))
- Updated npm dependencies across the root, server, and VS Code extension workspaces, including `@modelcontextprotocol/sdk` ^1.32.2, `dotenv` ^18.0.10, `eslint` ^10.15.0, `typescript-eslint` ^8.73.0, `prettier` ^3.10.1, `markdownlint-cli` ^0.50.0, `@vscode/vsce` ^4.1.1, and `glob` ^14.0.6. `vitest` and `@vitest/coverage-v8` are pinned to 5.1.0, and `sql.js` to 1.16.0. Rebuilt the server bundle. ([#422](https://github.com/advanced-security/codeql-development-mcp-server/pull/422))
- Updated GitHub Actions: `softprops/action-gh-release` 3.0.3 → 3.0.4 and `peter-evans/create-pull-request` 8.1.1 → 8.1.3. ([#412](https://github.com/advanced-security/codeql-development-mcp-server/pull/412), [#417](https://github.com/advanced-security/codeql-development-mcp-server/pull/417))

**Full Changelog**: [`v2.27.4...v2.27.5`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.4...v2.27.5)

---

## [v2.27.4] — 2026-11-03

### Highlights

- **Upgraded CodeQL CLI to v2.27.4** and refreshed all bundled language query packs. ([#406](https://github.com/advanced-security/codeql-development-mcp-server/pull/406))

### Dependencies

- Updated the CodeQL CLI to v2.27.4 and aligned version-bearing files and CodeQL pack locks. The packs now use `actions-all` 0.7.1, `cpp-all` 12.4.0, `csharp-all` 7.4.2, `go-all` 8.1.0, `java-all` 9.3.4, `javascript-all` 3.0.0, `python-all` 7.2.9, `ruby-all` 7.1.1, `rust-all` 0.2.25, and `swift-all` 6.8.7. ([#406](https://github.com/advanced-security/codeql-development-mcp-server/pull/406))
- Updated Go MCP client dependencies: `github.com/cli/go-gh/v2` 2.16.2 → 2.17.0 and `github.com/mark3labs/mcp-go` 1.2.1 → 1.4.0. ([#399](https://github.com/advanced-security/codeql-development-mcp-server/pull/399))

**Full Changelog**: [`v2.27.3...v2.27.4`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.3...v2.27.4)

---

## [v2.27.3] — 2026-10-22

### Highlights

- **Upgraded CodeQL CLI to v2.27.3** and refreshed all bundled language query packs. `actions-all` 0.7.0 adds explicit `Entry`, `Normal Exit`, and `Exit` nodes to the Actions control-flow graph, which changes the Actions `PrintCFG` output. ([#392](https://github.com/advanced-security/codeql-development-mcp-server/pull/392))
- **Patched the MCP TypeScript SDK** by upgrading `@modelcontextprotocol/sdk` to 1.32.1, which fixes two high-severity and two moderate-severity advisories. ([#397](https://github.com/advanced-security/codeql-development-mcp-server/pull/397))
- **GitHub Actions `uses:` references are now pinned in `.github/workflows/actions.lock`**, so Dependabot can keep pinned commits current when security advisories are published. ([#391](https://github.com/advanced-security/codeql-development-mcp-server/pull/391))

### Changed

#### Infrastructure & CI/CD

- Workflows and composite actions now reference external actions by full semver tag (for example `@v7.1.0`) instead of an inline commit SHA, and same-repository actions by `$/...`. `gh actions-lock` records the commit each tag resolves to in `.github/workflows/actions.lock`, and each onboarded workflow carries a `# This workflow is managed by gh actions-lock.` header. `dtolnay/rust-toolchain@master` remains the documented exception. The workflow instructions, agent definitions, skills, and templates were updated to match. ([#391](https://github.com/advanced-security/codeql-development-mcp-server/pull/391))
- The repository `.npmrc` now sets `registry=https://registry.npmjs.org/` and `min-release-age=0`, so `npm install` and `npm run upgrade` resolve the latest releases from the public npm registry even when user or global npm config points at a private feed or sets a release cooldown. `package-lock.json` now resolves every package from `registry.npmjs.org`. ([#397](https://github.com/advanced-security/codeql-development-mcp-server/pull/397))
- `npm run upgrade` no longer passes `--peer` to `npm-check-updates`, which could not read peer metadata and proposed `typescript` 7, failing `npm install` with `ERESOLVE`. A new `.ncurc.cjs` holds `typescript` to its current major version while `typescript-eslint` requires `typescript <6.1.0`. ([#397](https://github.com/advanced-security/codeql-development-mcp-server/pull/397))

### Fixed

- Regenerated the Actions and Java `PrintCFG` snapshots for upstream CFG changes: `actions-all` 0.7.0 adds `Entry`, `Normal Exit`, and `Exit` nodes, and `java-all` 9.3.3 adds `After …` nodes. The Actions `PrintCFG` query no longer imports `codeql.actions.controlflow.BasicBlocks`. ([#392](https://github.com/advanced-security/codeql-development-mcp-server/pull/392))

### Security

- Upgraded `@modelcontextprotocol/sdk` from 1.31.0 to 1.32.1, fixing GHSA-22jm-h49p-29qw (high), GHSA-46jr-4wx8-v453 (high), GHSA-6prh-2h8m-c8cw, and GHSA-rvq5-wwqv-78pq, and its transitive `hono` dependency from 4.13.7 to 4.13.13 (GHSA-5r4p-p66f-jhc7). ([#397](https://github.com/advanced-security/codeql-development-mcp-server/pull/397))
- Upgraded the transitive `vite` devDependency from 8.3.1 to 8.3.5, fixing GHSA-587h-7wmj-h5pm (high), GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-rq7h-c2jc-7f22, GHSA-vfpm-58rq-9qcg, and GHSA-9jrq-w75r-8gcw. ([#397](https://github.com/advanced-security/codeql-development-mcp-server/pull/397))
- Upgraded the transitive `markdown-it` devDependency from 14.3.2 to 14.3.3, fixing GHSA-gfr2-rv44-r23c (high) and GHSA-vfgh-jcmw-g37q. ([#395](https://github.com/advanced-security/codeql-development-mcp-server/pull/395))

### Dependencies

- Updated the CodeQL CLI to v2.27.3 and aligned version-bearing files and CodeQL pack locks. The packs now use `actions-all` 0.7.0, `cpp-all` 12.3.0, `csharp-all` 7.4.1, `go-all` 8.0.1, `java-all` 9.3.3, `javascript-all` 2.10.4, `python-all` 7.2.8, `ruby-all` 7.1.0, `rust-all` 0.2.24, and `swift-all` 6.8.6. ([#392](https://github.com/advanced-security/codeql-development-mcp-server/pull/392))
- Updated npm dependencies across the root, server, and VS Code extension workspaces to the latest compatible public releases, including `dotenv` ^18.0.8 (major), `express` ^5.3.0, `sql.js` ^1.15.1, `js-yaml` ^5.5.0, `eslint` ^10.13.0, `typescript-eslint` ^8.72.0, `prettier` ^3.9.10, `eslint-plugin-prettier` ^5.5.7, `vitest` and `@vitest/coverage-v8` ^5.0.5, `mocha` ^12.0.3, and `@types/node` ^26.6.5. Refreshed transitive dependencies and rebuilt the server bundle; `typescript` remains at 6.0.3. ([#397](https://github.com/advanced-security/codeql-development-mcp-server/pull/397))
- Updated Go MCP client dependencies: `github.com/cli/go-gh/v2` 2.16.1 → 2.16.2 and `github.com/mark3labs/mcp-go` 1.1.1 → 1.2.1. ([#388](https://github.com/advanced-security/codeql-development-mcp-server/pull/388))
- Updated GitHub Actions: `actions/setup-node` 7.0.0 → 7.1.0, `actions/upload-artifact` 7.0.1 → 7.0.2, and `actions/download-artifact` 8.0.1 → 8.0.2. ([#389](https://github.com/advanced-security/codeql-development-mcp-server/pull/389))

**Full Changelog**: [`v2.27.2...v2.27.3`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.2...v2.27.3)

---

## [v2.27.2] — 2026-10-07

### Highlights

- **Upgraded CodeQL CLI to v2.27.2** and refreshed all bundled language query packs. ([#382](https://github.com/advanced-security/codeql-development-mcp-server/pull/382))
- **Removed Dependabot's 7-day cooldown** so weekly dependency update checks no longer impose an additional seven-day delay, alongside npm security updates including a critical `proxy-addr` fix. ([#383](https://github.com/advanced-security/codeql-development-mcp-server/pull/383))

### Changed

#### Infrastructure & CI/CD

- Removed the 7-day Dependabot `cooldown` window (added in [#305](https://github.com/advanced-security/codeql-development-mcp-server/pull/305)) from the `devcontainers`, `github-actions`, `gomod`, and `npm` ecosystems. Dependabot also ignores TypeScript major updates until `typescript-eslint` supports them, avoiding grouped updates that fail `npm ci` with `ERESOLVE`. ([#383](https://github.com/advanced-security/codeql-development-mcp-server/pull/383))

### Fixed

- Refreshed C#, Go, Java, and Ruby `PrintCFG` snapshots for upstream CFG changes and the Go `PrintAST` snapshot for `go-all` 8.0.0. Go `PrintCFG` labels now use source-root-relative paths so output is independent of the checkout location. ([#382](https://github.com/advanced-security/codeql-development-mcp-server/pull/382))

### Security

- Upgraded vulnerable transitive npm dependencies: `proxy-addr` 2.0.7 → 2.0.8 (critical, GHSA-jqcg-44mw-7w3h), `source-map-js` 1.2.1 → 1.2.2 (GHSA-68fv-2mgg-jv7q), `brace-expansion` 2.1.4 → 2.1.7 and 5.0.9 → 5.0.12 (GHSA-6j4f-fj2g-mc7p, GHSA-qhr7-859c-m2p7, GHSA-q2hr-2g5m-vwhr), `fast-uri` 3.1.7 → 3.1.8 (GHSA-hrr3-gc8f-f4qj), and `serialize-javascript` 7.1.1 → 7.1.2 (GHSA-gfhx-hw2g-v5hg). ([#383](https://github.com/advanced-security/codeql-development-mcp-server/pull/383))
- Upgraded the transitive `ip-address` dependency from 10.5.0 to 10.7.3, incorporating fixes for GHSA-rpw4-54j3-4h4q, GHSA-2vr4-cq9g-pvrc, GHSA-j6r3-76f7-8jcv, and GHSA-h3mg-xc3c-68pw. ([#376](https://github.com/advanced-security/codeql-development-mcp-server/pull/376))
- Upgraded the transitive `markdown-it` devDependency from 14.3.0 to 14.3.2, incorporating the fix for GHSA-253c-mchw-3w2r. ([#375](https://github.com/advanced-security/codeql-development-mcp-server/pull/375))

### Dependencies

- Updated the CodeQL CLI to v2.27.2 and aligned version-bearing files and CodeQL pack locks. The packs now use `actions-all` 0.6.3, `cpp-all` 12.2.0, `csharp-all` 7.4.0, `go-all` 8.0.0, `java-all` 9.3.2, `javascript-all` 2.10.3, `python-all` 7.2.7, `ruby-all` 7.0.2, `rust-all` 0.2.23, and `swift-all` 6.8.5. ([#382](https://github.com/advanced-security/codeql-development-mcp-server/pull/382))
- Updated compatible npm dependencies across the root, server, and VS Code extension workspaces, including `@modelcontextprotocol/sdk` ^1.31.0, `eslint` ^10.11.0, `typescript-eslint` ^8.71.0, `prettier` ^3.9.9, `vitest` and `@vitest/coverage-v8` ^5.0.3, `mocha` ^12.0.2, `@types/node` ^26.6.3, and transitive `js-yaml` 5.2.3. Rebuilt the server bundle. ([#383](https://github.com/advanced-security/codeql-development-mcp-server/pull/383))

**Full Changelog**: [`v2.27.1...v2.27.2`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.1...v2.27.2)

---

## [v2.27.1] — 2026-09-23

### Highlights

- **Upgraded CodeQL CLI to v2.27.1** — All bundled CodeQL tool query packs were re-resolved against the v2.27.1 library set (`actions-all` 0.6.2, `cpp-all` 12.1.1, `csharp-all` 7.3.1, `go-all` 7.3.2, `java-all` 9.3.1, `javascript-all` 2.10.2, `python-all` 7.2.6, `ruby-all` 7.0.1, `rust-all` 0.2.22, `swift-all` 6.8.4). ([#369](https://github.com/advanced-security/codeql-development-mcp-server/pull/369))
- **Actions query unit tests now cover `.github/workflows/actions.lock`** — `codeql/actions-all` 0.6.2 is the first library version to ship `codeql/actions/Lock.qll`, so the Actions tool pack gained a dedicated test asserting that the lockfile is extracted and that `ActionsLock.pins` resolves the `uses:` steps it covers. ([#369](https://github.com/advanced-security/codeql-development-mcp-server/pull/369))

### Added

#### CodeQL Query Packs

- **Added an `actions` query unit test for `.github/workflows/actions.lock` extraction.** The new `server/ql/actions/tools/test/ActionsLock` test uses a `semmle-extractor-options: --file-type YAML` directive so `codeql test run` indexes the lockfile (which `codeql database create` picks up automatically via the Actions autobuilder path filters), then asserts that `ActionsLock.pins` resolves both a repository-level pin and a sub-action pin while leaving an unpinned `uses:` step uncovered. ([#369](https://github.com/advanced-security/codeql-development-mcp-server/pull/369))

### Fixed

- **C# `PrintAST` unit tests failed after the `csharp-all` 7.3.1 upgrade.** Regenerated the expected output for the upstream `ForeachStmt` → `ForEachStmt` AST class rename introduced with CodeQL CLI v2.27.1. ([#369](https://github.com/advanced-security/codeql-development-mcp-server/pull/369))
- **Rust `PrintAST` unit tests failed after the `rust-all` 0.2.22 upgrade.** Regenerated the expected output for the changed standard-library macro expansions — `format!` now expands through `$crate::intrinsics::must_use(...)` and `vec!` through `$crate::boxed::box_assume_init_into_vec_unsafe(...)`. The query implementation and MCP API are unchanged. ([#369](https://github.com/advanced-security/codeql-development-mcp-server/pull/369))
- **The `Create GitHub Release` job failed during release packaging.** `release.yml` now runs `actions/setup-node` with `node-version-file: '.node-version'` before packaging, and `release-npm.yml` sets `include-hidden-files: true` on the build artifact upload so `.node-version` is carried through. ([#368](https://github.com/advanced-security/codeql-development-mcp-server/pull/368))

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.27.1.** All version-bearing files (including `.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and all `codeql-pack.lock.yml` files were updated. ([#369](https://github.com/advanced-security/codeql-development-mcp-server/pull/369))
- Updated Go MCP client, Node.js server, VS Code extension, and repository tooling dependencies. ([#371](https://github.com/advanced-security/codeql-development-mcp-server/pull/371))

**Full Changelog**: [`v2.27.0...v2.27.1`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.0...v2.27.1)

---

## [v2.27.0] — 2026-09-13

### Highlights

- **Upgraded CodeQL CLI to v2.27.0** — All bundled CodeQL tool query packs were re-resolved against the v2.27.0 library set (`actions-all` 0.6.1, `cpp-all` 12.1.0, `csharp-all` 7.3.0, `go-all` 7.3.1, `java-all` 9.3.0, `javascript-all` 2.10.1, `python-all` 7.2.5, `ruby-all` 7.0.0, `rust-all` 0.2.21, `swift-all` 6.8.3). ([#353](https://github.com/advanced-security/codeql-development-mcp-server/pull/353))
- **Actions `PrintAST` and `PrintCFG` now support Models-as-Data source selection** — Both queries consume runtime data extensions to select workflow and composite-action files by exact relative path, basename, or path suffix. `PrintCFG` now requires `sourceFiles`, preventing unbounded repository-wide graph output. ([#360](https://github.com/advanced-security/codeql-development-mcp-server/pull/360))

### Changed

#### CodeQL Query Packs

- **Added Models-as-Data source-file selection to the Actions `PrintAST` and `PrintCFG` queries.** A shared `selectedSourceFiles` extensible predicate now receives the MCP server's runtime data extension, bringing Actions in line with the other language tool packs. Query tests cover workflows, composite actions, nested paths, and path-boundary matching. ([#360](https://github.com/advanced-security/codeql-development-mcp-server/pull/360))

### Fixed

- **Ruby `PrintCFG` unit tests failed after the `ruby-all` 7.0.0 upgrade.** Regenerated the expected output for the upstream shared CFG node-label convention (`Entry`, `Exit`, `Normal Exit`, `Before`, and `After`) introduced with CodeQL CLI v2.27.0. The query implementation and MCP API are unchanged. ([#355](https://github.com/advanced-security/codeql-development-mcp-server/pull/355))

### Security

- Upgraded `hono` from 4.13.2 to 4.13.7, incorporating fixes for query-parser cache/proxy interpretation differentials, static-site-generation path traversal, and `parseBody()` memory exhaustion. ([#354](https://github.com/advanced-security/codeql-development-mcp-server/pull/354))
- Upgraded `smol-toml` from 1.7.0 to 1.7.2, incorporating the fix for GHSA-7w5x-hrqm-74c2. ([#357](https://github.com/advanced-security/codeql-development-mcp-server/pull/357))
- Applied npm audit fixes by upgrading the transitive `fast-uri` (3.1.5 → 3.1.7), `js-yaml` (4.3.1 → 4.3.2), and `qs` (6.15.3 → 6.16.0) dependencies. ([#364](https://github.com/advanced-security/codeql-development-mcp-server/pull/364))

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.27.0.** All version-bearing files (including `.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and all `codeql-pack.lock.yml` files were updated. ([#353](https://github.com/advanced-security/codeql-development-mcp-server/pull/353))
- Upgraded Go MCP client dependencies: `github.com/cli/go-gh/v2` 2.13.0 → 2.16.0 and `github.com/mark3labs/mcp-go` 0.58.0 → 1.0.0, with accompanying transitive module updates. ([#361](https://github.com/advanced-security/codeql-development-mcp-server/pull/361))
- Upgraded the shared `vitest` devDependency from 4.1.10 to 4.1.11 across the server and VS Code extension workspaces. ([#358](https://github.com/advanced-security/codeql-development-mcp-server/pull/358))
- Bumped `softprops/action-gh-release` from 3.0.2 to 3.0.3. ([#362](https://github.com/advanced-security/codeql-development-mcp-server/pull/362))

**Full Changelog**: [`v2.26.4...v2.27.0`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.26.4...v2.27.0)

---

## [v2.26.4] — 2026-08-26

### Highlights

- **Upgraded CodeQL CLI to v2.26.4** — All bundled CodeQL tool query packs were re-resolved against the v2.26.4 library set (`actions-all` 0.6.0, `cpp-all` 12.0.3, `csharp-all` 7.2.0, `go-all` 7.3.0, `java-all` 9.2.4, `javascript-all` 2.10.0, `python-all` 7.2.4, `ruby-all` 6.0.4, `rust-all` 0.2.20, `swift-all` 6.8.2). ([#349](https://github.com/advanced-security/codeql-development-mcp-server/pull/349))

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.26.4.** All version-bearing files (including `.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and all `codeql-pack.lock.yml` files were updated. ([#349](https://github.com/advanced-security/codeql-development-mcp-server/pull/349))
- Bumped the Go MCP client dependency `github.com/mark3labs/mcp-go` from 0.57.0 to 0.58.0. ([#347](https://github.com/advanced-security/codeql-development-mcp-server/pull/347))
- Upgraded the shared devDependency `@types/node` from `^24.13.3` to `^26.2.0` across the root, `server`, and `extensions/vscode` workspaces, keeping the root `overrides` entry in sync. ([#348](https://github.com/advanced-security/codeql-development-mcp-server/pull/348))

**Full Changelog**: [`v2.26.3...v2.26.4`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.26.3...v2.26.4)

---

## [v2.26.3] — 2026-08-14

### Highlights

- **Upgraded CodeQL CLI to v2.26.3** — All bundled CodeQL tool query packs were re-resolved against the v2.26.3 library set (`actions-all` 0.5.0, `cpp-all` 12.0.2, `csharp-all` 7.1.2, `go-all` 7.2.3, `java-all` 9.2.3, `javascript-all` 2.9.0, `python-all` 7.2.3, `ruby-all` 6.0.3, `rust-all` 0.2.19, `swift-all` 6.8.1). ([#343](https://github.com/advanced-security/codeql-development-mcp-server/pull/343))

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.26.3.** All version-bearing files (including `.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and all `codeql-pack.lock.yml` files were updated. ([#343](https://github.com/advanced-security/codeql-development-mcp-server/pull/343))
- Upgraded server runtime dependencies: `@modelcontextprotocol/sdk` 1.29.0 → 1.30.0, `js-yaml` 5.2.2 → 5.3.0, and `sql.js` 1.14.1 → 1.14.2. ([#345](https://github.com/advanced-security/codeql-development-mcp-server/pull/345))
- Upgraded shared devDependencies across the root, `server`, and `extensions/vscode` workspaces: `eslint` 10.7.0 → 10.8.1, `esbuild` 0.28.1 → 0.28.2, `mocha` 11.7.6 → 11.8.0, `prettier` 3.9.5 → 3.9.6, and `typescript-eslint` 8.64.0 → 8.67.0. ([#345](https://github.com/advanced-security/codeql-development-mcp-server/pull/345))
- Upgraded the VS Code extension devDependency `@vscode/test-electron` from 3.0.0 to 3.1.0. ([#345](https://github.com/advanced-security/codeql-development-mcp-server/pull/345))
- Bumped the transitive `ip-address` dependency from 10.2.0 to 10.5.0. ([#339](https://github.com/advanced-security/codeql-development-mcp-server/pull/339))

**Full Changelog**: [`v2.26.2...v2.26.3`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.26.2...v2.26.3)

---

## [v2.26.2] — 2026-07-29

### Highlights

- **Upgraded CodeQL CLI to v2.26.2** — All bundled CodeQL tool query packs were re-resolved against the v2.26.2 library set (`actions-all` 0.4.40, `cpp-all` 12.0.1, `csharp-all` 7.1.1, `go-all` 7.2.2, `java-all` 9.2.2, `javascript-all` 2.8.2, `python-all` 7.2.2, `ruby-all` 6.0.2, `rust-all` 0.2.18, `swift-all` 6.8.0). ([#329](https://github.com/advanced-security/codeql-development-mcp-server/pull/329))
- **Realigned Node.js support with the LTS release line** — Node.js 24 is now the default development and CI runtime, Node.js 26 is tested across the build workflows, and the unsupported non-LTS Node.js 25 line has been removed from the package engine constraints. ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))

### Changed

#### Infrastructure & CI/CD

- **Realigned the supported Node.js versions with the Node.js LTS release line.** The `engines.node` constraint in the root, `server`, and `extensions/vscode` `package.json` files moved from `>=25.6.0` to `^24.15.0 || >=26.0.0`, and `.node-version` moved from `v25.6.0` to `v24.18.0`. Node.js 25 is no longer supported: it is a non-LTS ("Current") line, and transitive dependencies such as `ini` have already dropped support for it. ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))
- **Added Node.js matrix testing to the build workflows.** `build-server.yml`, `build-and-test-client.yml`, and `build-and-test-extension.yml` now run against both Node 24 (via `.node-version`) and Node 26, with the Node version surfaced in job names and `$GITHUB_STEP_SUMMARY` output. Each matrix entry uses two `if:`-guarded `actions/setup-node` steps so `node-version` is never passed as an empty string (which would otherwise take precedence over `node-version-file` and silently select the runner's default Node). ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))
- **Pinned `@types/node` repo-wide via a root `overrides` entry** (`^24.13.3`) so every workspace type-checks against a single Node typings version that matches the supported Node 24 LTS baseline. ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))

### Security

- Upgraded the transitive `brace-expansion` dependency from 1.1.14 to 1.1.16, incorporating the v1 backport for CVE-2026-13149. ([#320](https://github.com/advanced-security/codeql-development-mcp-server/pull/320))

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.26.2.** All version-bearing files (including `.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and all `codeql-pack.lock.yml` files were updated. ([#329](https://github.com/advanced-security/codeql-development-mcp-server/pull/329))
- Upgraded server runtime dependencies: `adm-zip` 0.5.17 → 0.6.0 and `js-yaml` 4.1.1 → 5.2.2 (5.2.2 carries a fix for a high-severity advisory affecting 5.2.1). Both packages now ship their own type declarations, so the `@types/adm-zip` and `@types/js-yaml` devDependencies were removed. ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))
- Upgraded shared devDependencies across the root, `server`, and `extensions/vscode` workspaces: `@types/node` 25.9.1 → 24.13.3, `eslint` 10.4.0 → 10.7.0, `eslint-plugin-prettier` 5.5.5 → 5.5.6, `prettier` 3.8.3 → 3.9.5, `typescript-eslint` 8.60.0 → 8.64.0, `vitest` / `@vitest/coverage-v8` 4.1.7 → 4.1.10, and `markdownlint-cli` 0.48.0 → 0.49.1. ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))
- Upgraded VS Code extension devDependencies: `@vscode/test-cli` 0.0.12 → 0.0.15, `@vscode/test-electron` 2.5.2 → 3.0.0, and `@vscode/vsce` 3.9.1 → 3.9.2. ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))
- Upgraded Go MCP client dependencies: `github.com/mark3labs/mcp-go` 0.56.0 → 0.57.0, plus refreshed transitive modules (`cli/safeexec`, `google/jsonschema-go`, `henvic/httpretty`, `lucasb-eyer/go-colorful`, `mattn/go-isatty`, `spf13/cast`, `spf13/pflag`, `thlib/go-timezone-local`, and `golang.org/x/{sys,term,text}`). ([#328](https://github.com/advanced-security/codeql-development-mcp-server/pull/328))
- Bumped `hono` from 4.12.25 to 4.12.31. ([#323](https://github.com/advanced-security/codeql-development-mcp-server/pull/323))
- Bumped `actions/setup-go` from 6.5.0 to 7.0.0, `actions/setup-node` from 6.4.0 to 7.0.0, and `softprops/action-gh-release` from 3.0.1 to 3.0.2. ([#325](https://github.com/advanced-security/codeql-development-mcp-server/pull/325))

**Full Changelog**: [`v2.26.1...v2.26.2`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.26.1...v2.26.2)

---

## [v2.26.1] — 2026-07-17

### Highlights

- **Upgraded CodeQL CLI to v2.26.1** — All bundled CodeQL tool query packs were re-resolved against the v2.26.1 library set (`actions-all` 0.4.39, `cpp-all` 12.0.0, `csharp-all` 7.1.0, `go-all` 7.2.1, `java-all` 9.2.1, `javascript-all` 2.8.1, `python-all` 7.2.1, `ruby-all` 6.0.1, `rust-all` 0.2.17, `swift-all` 6.7.2), and every language's query unit tests pass under the new CLI. ([#314](https://github.com/advanced-security/codeql-development-mcp-server/pull/314))
- **Ruby and Rust tool packs are back on their latest upstream library sets** — The `codeql/namebinding` dependency that blocked the `ruby-all` and `rust-all` upgrades in v2.26.0 is now published to the public GitHub Container Registry, so both packs move off their pinned versions (`ruby-all` 5.2.2 → 6.0.1, `rust-all` 0.2.15 → 0.2.17) and compile and test cleanly under 2.26.1. ([#314](https://github.com/advanced-security/codeql-development-mcp-server/pull/314))

### Fixed

- **Ruby `PrintAST` and `PrintCFG` unit tests failed after the `ruby-all` 6.0.1 upgrade.** Regenerated the ruby `PrintAST.expected` and `PrintCFG.expected` baselines to match the output produced by the new library set under CLI 2.26.1. ([#314](https://github.com/advanced-security/codeql-development-mcp-server/pull/314))

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.26.1.** All version-bearing files (`.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and the `codeql-pack.lock.yml` lock files were updated. ([#314](https://github.com/advanced-security/codeql-development-mcp-server/pull/314))
- Bumped the Go MCP client dependency `github.com/mark3labs/mcp-go` from 0.55.1 to 0.56.0. ([#313](https://github.com/advanced-security/codeql-development-mcp-server/pull/313))

**Full Changelog**: [`v2.26.0...v2.26.1`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.26.0...v2.26.1)

---

## [v2.26.0] — 2026-07-08

### Highlights

- **Upgraded CodeQL CLI to v2.26.0** — All bundled CodeQL tool query packs were re-resolved against the v2.26.0 library set (`actions-all` 0.4.38, `cpp-all` 11.0.0, `csharp-all` 7.0.0, `go-all` 7.2.0, `java-all` 9.2.0, `javascript-all` 2.8.0, `python-all` 7.2.0, `swift-all` 6.7.1), and every language's query unit tests pass under the new CLI. The Ruby and Rust tool packs are intentionally held at their last-compatible library versions (`ruby-all` 5.2.2, `rust-all` 0.2.15): the upstream `ruby-all` 6.0.0 and `rust-all` 0.2.16 releases for CLI 2.26.0 declare a dependency on `codeql/namebinding`, which is not yet published to the public GitHub Container Registry and therefore cannot be resolved. The pinned versions still compile and test cleanly under 2.26.0 and will be re-upgraded once `codeql/namebinding` is available.
- **Second supply-chain hardening pass for release workflows** — All release-generating workflows now opt out of every cache step, pin runners, strictly validate version inputs, and refuse mid-publish cancellation. See **Security** below for the full inventory. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- **First-class Rust toolchain support in CI** — `setup-codeql-environment` now installs a pinned Rust toolchain (default `1.80.0`, via a pinned `dtolnay/rust-toolchain` action with `rust-src`) for any matrix entry that includes `rust`, so the CodeQL rust extractor can expand `format!` / `println!` / `vec!` macros against the standard library on Linux runners. The `query-unit-tests.yml` workflow now passes `languages: ${{ matrix.language }}` so each matrix entry only installs its own runtime. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- **Diff-informed analysis & overlay database support** — New MCP primitives help developers make data-flow queries diff-informed (incremental) and build/evaluate overlay databases. A new `diff_informed_analysis_workflow` prompt and two reference resources walk through the query-side opt-in (`observeDiffInformedIncrementalMode`, `getASelectedSourceLocation`, `getASelectedSinkLocation`) and validation via `codeql test run --check-diff-informed`, while `codeql_database_create`, `codeql_database_analyze`, `codeql_query_run`, and `codeql_test_run` gained the corresponding advanced/experimental CLI parameters. ([#304](https://github.com/advanced-security/codeql-development-mcp-server/pull/304))
- **Client-free, server-and-extension-only VSIX build** — Organizations that mirror the MCP server and VS Code extension packages in their own internal registries can now build and package a VSIX with no dependency on the Go `client/` (which the recent conversion of `client/**` to Go otherwise pulled into the default `npm run build`). A new `build:server-and-extension` root script, combined with the existing `package:vsix`, provides a clean `install` → `build` → `package` path (`npm install` → `npm run build:server-and-extension` → `npm run package:vsix`) that never invokes the Go toolchain. ([#309](https://github.com/advanced-security/codeql-development-mcp-server/pull/309))

### Added

#### MCP Server Prompts

| Prompt                            | Description                                                                                                                                                                                                                                        |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `diff_informed_analysis_workflow` | End-to-end workflow to make a data-flow query diff-informed, validate it with `codeql test run --check-diff-informed`, and build/evaluate overlay databases for changed files. Requires `language`; optionally accepts `queryPath` and `database`. |

#### MCP Server Resources

| Resource                                   | Description                                                                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| `codeql://learning/diff-informed-analysis` | How to make data-flow queries diff-informed (incremental) and validate them locally with `--check-diff-informed`.                |
| `codeql://guides/overlay-databases`        | How to build and evaluate overlay databases (`overlay-base`, `overlay-changes`, `cache-cleanup=overlay`, `evaluate-as-overlay`). |

#### VS Code Extension

- **Built-in portable custom agents** — The extension now ships two `.agent.md` custom agents (`ql-mcp-ext-query-developer`, `ql-mcp-ext-workshop-author`) bundled inside the VSIX and contributed declaratively via `contributes.chatAgents`, so both agents are discoverable in VS Code Copilot Chat without any manual configuration. The `ql-mcp-ext-` prefix distinguishes extension-shipped customizations from repo-native `.github/agents/` definitions. No specific model is required — users choose their own. To add personal or team agents, set [`chat.agentFilesLocations`](https://code.visualstudio.com/docs/copilot/customization/custom-agents) to a workspace-relative path directly (VS Code rejects absolute paths there, so the extension does not write to that setting). ([#281](https://github.com/advanced-security/codeql-development-mcp-server/pull/281))
- **Build-time overlay for custom VSIXes** — A `--customizations-dir` CLI flag (or `CODEQL_MCP_CUSTOMIZATIONS_DIR` env var) on `bundle:customizations` enables building custom VSIXes with overlay agents and skills. ([#281](https://github.com/advanced-security/codeql-development-mcp-server/pull/281))
- **`codeql-mcp.showAgentsStatus` command** — New Command Palette entry (**CodeQL MCP: Show Built-in Custom Agents Status**) that reports the bundled directory and the agents contributed via `contributes.chatAgents`. ([#281](https://github.com/advanced-security/codeql-development-mcp-server/pull/281))
- **Bundled skills** — Two skills (`ql-mcp-ext-create-workshop`, `ql-mcp-ext-validate-tools-queries`) are copied into the VSIX as static `contributes.chatSkills` contributions so they are available to Copilot Chat alongside the bundled agents. Source dirs in `.github/skills/` retain their original names; the bundler renames on copy and rewrites the `name:` frontmatter so the VS Code skill registry resolves them under the bundled name. ([#281](https://github.com/advanced-security/codeql-development-mcp-server/pull/281))
- **`codeql-mcp.queryPackIncludeDirs` / `codeql-mcp.queryPackExcludeDirs` settings** — Two new array settings give explicit, workspace-folder-ordering-independent control over which directories the prompt-driven workflows resolve CodeQL query and pack paths against. `queryPackIncludeDirs` adds extra roots (e.g. a query repository that is not opened as the first folder, or not opened at all); `queryPackExcludeDirs` drops roots (matching directories and anything nested inside them). Absolute entries are used as-is; relative entries are resolved against every workspace folder. Both are folded into the `CODEQL_MCP_WORKSPACE_FOLDERS` and `CODEQL_ADDITIONAL_PACKS` environment variables. ([#308](https://github.com/advanced-security/codeql-development-mcp-server/pull/308))
- **`codeql-mcp.requireCodeqlWorkspace` setting (default `true`)** — Makes the extension aware of [CodeQL workspaces](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-workspaces): by default only workspace folders that contain a **top-level `codeql-workspace.yml`** are used as CodeQL query/pack resolution roots, so unrelated repositories opened in the same window are not scanned. `queryPackIncludeDirs` entries are always honored as the explicit opt-in for resolving CodeQL files outside this default pattern. When the setting is `true` but no open folder has a `codeql-workspace.yml` and no `queryPackIncludeDirs` are configured, the extension falls back to using every folder and logs a warning, so existing setups keep working. Set it to `false` to always use every open folder (legacy behavior). ([#308](https://github.com/advanced-security/codeql-development-mcp-server/pull/308))

#### Infrastructure & CI/CD

- **`build:server-and-extension` root script** — New client-free root `npm` script (`npm run build -w server && npm run build -w extensions/vscode`) that builds only the MCP server and the VS Code extension, with no dependency on the Go `client/`. Combined with the existing `package:vsix` script, this provides a complete server-and-extension-only `install` → `build` → `package` workflow for users who do not want (or cannot download) the Go client dependencies introduced by the conversion of `client/**` to Go. The root `README.md` and `docs/getting-started.md` now document this client-free path. ([#309](https://github.com/advanced-security/codeql-development-mcp-server/pull/309))

### Changed

#### MCP Server Tools

| Tool                      | Change                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `codeql_database_create`  | Added overlay-database parameters `overlay-base` (build a database usable as an overlay base), `overlay-changes` (build an overlay from a JSON changes file), and `cache-cleanup` (`clear`/`trim`/`fit`/`overlay`). Added an `extractorEnv` parameter for passing extractor environment variables (keys restricted to `LGTM_`/`CODEQL_EXTRACTOR_`), e.g. `LGTM_INDEX_XML_MODE=ALL` to extract SAP UI5 XML views. |
| `codeql_database_analyze` | Added overlay-evaluation parameters `evaluate-as-overlay` and `cache-at-frontier`. Now defaults `--rerun` on when model packs are requested, so model-pack changes are not masked by a stale cached BQRS (pass `rerun: false` to opt out).                                                                                                                                                                       |
| `codeql_query_run`        | Added overlay-evaluation parameters `evaluate-as-overlay` and `cache-at-frontier`.                                                                                                                                                                                                                                                                                                                               |
| `codeql_test_run`         | Added `check-diff-informed` (validate diff-informed query filtering) and `evaluate-as-overlay`.                                                                                                                                                                                                                                                                                                                  |

#### MCP Server Resources & Prompts

- **Diff-informed analysis docs now describe local diff-range injection** — The `codeql://learning/diff-informed-analysis` resource and the `diff_informed_analysis_workflow` prompt document the local mechanism used by Code Scanning: populate the `restrictAlertsTo` extensible predicate (`codeql/util`) via a data-extension pack and activate it with `--model-packs` (placing it only on `--additional-packs` resolves but does not apply it).
- **Refined prompt, resource, and tool descriptions from a real-world debugging session** — Clarified and tightened guidance across multiple MCP prompts, resources, and tool descriptions based on lessons learned while driving the server end-to-end. ([#294](https://github.com/advanced-security/codeql-development-mcp-server/pull/294))

#### VS Code Extension

- **Multi-root resolution is now CodeQL-workspace-aware by default** — The environment builder no longer treats _every_ open workspace folder as a CodeQL query/pack resolution root. By default (`codeql-mcp.requireCodeqlWorkspace = true`) only folders containing a top-level `codeql-workspace.yml` are auto-selected, matching the CodeQL CLI's own workspace model. The previous all-folders behavior remains available via `requireCodeqlWorkspace: false`, via `queryPackIncludeDirs` for targeted opt-in, and via an automatic fallback (with a logged warning) when no folder qualifies and no include dirs are set. To exclude specific sub-paths or globs within a workspace, use the `ignore:` block of that folder's `codeql-workspace.yml`. ([#308](https://github.com/advanced-security/codeql-development-mcp-server/pull/308))
- **Workflow prompts now come exclusively from the `ql-mcp` MCP server** — Previously the extension also bundled four `.prompt.md` files (`ql-mcp-ext-tdd-basic`, `ql-mcp-ext-tdd-advanced`, `ql-mcp-ext-tools-query-workflow`, `ql-mcp-ext-workshop-creation-workflow`) as `contributes.chatPromptFiles`. Those were byte-for-byte renamed copies of prompts the MCP server already serves via `prompts/list`, which Copilot Chat surfaces as slash commands (`/ql_tdd_basic`, etc.). The duplicate `chatPromptFiles` contributions have been removed; the two shipped agents now reference an expanded set of canonical MCP slash IDs (`/ql_tdd_basic`, `/ql_tdd_advanced`, `/ql_lsp_iterative_development`, `/tools_query_workflow`, `/explain_codeql_query`, `/document_codeql_query`, `/data_extension_development`, `/workshop_creation_workflow`) so users get a richer workflow palette without the duplicate-slash-command UX. ([#281](https://github.com/advanced-security/codeql-development-mcp-server/pull/281))

#### Infrastructure & CI/CD

- The `setup-codeql-environment` composite action gained an `enable-cache` input (default `true`) that gates every cache-related step it owns (gh-codeql, language-runtimes, .NET packages) and every `cache:` feature it passes to `actions/setup-*`. Release workflows now pass `enable-cache: false`. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- The `setup-codeql-environment` composite action now sets up Rust (default `1.80.0`, configurable via `rust-version`) when `rust` is in the `languages` input, including a dedicated cache for `~/.cargo`/`~/.rustup` and a Cargo dependency-file detector. **Rust is opt-in only** — it is intentionally NOT included in the default `languages` value (`csharp,go,java,javascript,python,ruby`) because the Rust toolchain (rustc + cargo + rust-src) is a several-hundred-megabyte download. Callers that need Rust support must pass an explicit `languages:` override that includes `rust` (e.g. `languages: ${{ matrix.language }}` from a per-language matrix entry). ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- The `setup-codeql-environment` composite action now matches the `languages` input with comma-bounded tokens (`contains(format(',{0},', inputs.languages), ',java,')`) instead of bare substring `contains()`. This fixes a latent bug where the JavaScript matrix entry triggered the Java setup steps because `contains('javascript', 'java')` was true. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- `query-unit-tests.yml` matrix entries now pass `languages: ${{ matrix.language }}` to the composite action so each language matrix entry installs only its own runtime instead of the full default set, and `runs-on` is pinned to `ubuntu-24.04`. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- All release workflow `version` inputs (in `release.yml`, `release-tag.yml`, `release-npm.yml`, `release-vsix.yml`, `release-codeql.yml`) now document the actual accepted format (`^vMAJOR.MINOR.PATCH(-PRERELEASE)?$` where `PRERELEASE` may contain alphanumerics, dots, and hyphens) and are validated against that regex via an `env:` intermediate variable. Validation also runs `git check-ref-format "refs/tags/${VERSION}"` so values that pass the regex but are rejected by git as a tag ref (e.g. `v1.2.3-..`, `v1.2.3-foo.`, `v1.2.3-foo.lock`, `v1.2.3-a..b`) are caught up front instead of failing later in `actions/checkout`. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- **`upgrade-packs.sh` now tolerates unpublished upstream transitive dependencies.** When `codeql pack upgrade` fails because a newly introduced transitive dependency of a `codeql/<lang>-all` pack has not yet been published to the registry, the script keeps that pack on its last-known-good pin, records it as skipped, and continues upgrading the remaining languages instead of aborting the entire run. This is what allows the CLI 2.26.0 upgrade to complete for every other language while Ruby and Rust wait on `codeql/namebinding`.

### Fixed

- **VS Code extension: MCP workflow prompts could not target queries outside the first workspace folder.** In a multi-root workspace, the prompt-driven workflows only surfaced and resolved CodeQL queries, packs, databases, and SARIF files in the first root folder. The MCP server's prompt-argument completion providers now scan **every** workspace root (`CODEQL_MCP_WORKSPACE_FOLDERS`) with an **independent per-root scan budget** so a populous first root cannot starve the later roots out of the completion dropdown, and the extension's environment builder folds the new `queryPackIncludeDirs`/`queryPackExcludeDirs` settings into the resolution roots, so a query that lives in a non-first root (or an out-of-workspace query repository) is found and usable regardless of folder order. ([#308](https://github.com/advanced-security/codeql-development-mcp-server/pull/308))
- **VS Code extension: identical relative paths in different workspace roots collided in MCP workflow completions.** When two workspace roots each contained a query, pack, or SARIF file at the **same relative path**, the de-duplication step collapsed them into a single dropdown entry, so a copy living in a non-first root silently disappeared and a picked value could resolve against the wrong root. In a multi-root workspace, completion entries are now prefixed with a short, collision-free **root label** (the folder's basename, extended with parent segments only when basenames clash) and shown as `label/relative/path`, keeping every root's copy distinct after de-duplication. `resolvePromptFilePath` understands the label prefix and resolves the value back to the exact root the user picked (a bare label resolves to a pack at the root of that folder); when a labeled target does not exist it transparently falls back to the generic multi-root search. Database completions are unchanged, since they already surface absolute paths. ([#308](https://github.com/advanced-security/codeql-development-mcp-server/pull/308))
- **Rust `PrintAST` and `PrintCFG` unit tests failed on CI.** Two distinct root causes: (1) CI had no Rust toolchain installed, so the extractor could not expand `format!`/`println!`/`vec!` and the entire `getMacroCallExpansion()` subtrees were missing from `PrintAST` output; (2) the legacy rust test extractor produces non-deterministic CFG entity ordering under parallel evaluation, which made the `PrintCFG` snapshot test flaky (5 distinct outputs across 5 runs with `--threads=-1`, identical output across every run with `--threads=1`). Fixes: install Rust in CI via the composite action; regenerate the rust `PrintAST.expected` baseline; and force `--threads=1` for the rust language entry in `run-query-unit-tests.sh` so `PrintCFG` produces deterministic output. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- **`run-query-unit-tests.sh` broke the Swift macOS workflow with `unbound variable`.** Bash 3.2 (the default `/bin/bash` on macOS GitHub Actions runners) errors when expanding an empty array under `set -u`. Replaced the `local _threads_arg=()` array with a plain scalar string and unquoted expansion so the script is portable across Bash 3.2 and 4+. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))

### Security

### Dependencies

- **Upgraded the CodeQL CLI dependency to v2.26.0.** All version-bearing files (`.codeql-version`, the root/server/extension `package.json` files, the per-language `codeql-pack.yml` manifests, and the server `VERSION` constant) and the `codeql-pack.lock.yml` lock files were updated. This release also rolls up the interim CodeQL CLI point upgrades to v2.25.5 ([#283](https://github.com/advanced-security/codeql-development-mcp-server/pull/283)) and v2.25.6 ([#290](https://github.com/advanced-security/codeql-development-mcp-server/pull/290)) and the accompanying Node.js dependency refresh ([#285](https://github.com/advanced-security/codeql-development-mcp-server/pull/285)).
- Bumped `actions/dependency-review-action` from 4.9.0 to 5.0.0. ([#278](https://github.com/advanced-security/codeql-development-mcp-server/pull/278))
- Added `dtolnay/rust-toolchain` (pinned to the `stable` branch commit SHA `29eef336d9b2848a0b548edc03f92a220660cdb8`) as a new dependency of `setup-codeql-environment` for the rust language. ([#279](https://github.com/advanced-security/codeql-development-mcp-server/pull/279))
- Bumped `actions/checkout` from 6.0.2 to 6.0.3 ([#289](https://github.com/advanced-security/codeql-development-mcp-server/pull/289)) and from 6.0.3 to 7.0.0 ([#297](https://github.com/advanced-security/codeql-development-mcp-server/pull/297)).
- Bumped `hono` from 4.12.18 to 4.12.25. ([#292](https://github.com/advanced-security/codeql-development-mcp-server/pull/292))
- Bumped the Go MCP client dependency `github.com/mark3labs/mcp-go`. ([#306](https://github.com/advanced-security/codeql-development-mcp-server/pull/306), [#310](https://github.com/advanced-security/codeql-development-mcp-server/pull/310))
- Bumped the `all-github-actions` group with three updates. ([#311](https://github.com/advanced-security/codeql-development-mcp-server/pull/311))
- Pinned additional GitHub Actions to commit SHAs and added a Dependabot cooldown window. ([#305](https://github.com/advanced-security/codeql-development-mcp-server/pull/305))
- Bumped dev dependencies: `esbuild` 0.28.0 → 0.28.1 ([#293](https://github.com/advanced-security/codeql-development-mcp-server/pull/293)), `vite` 8.0.14 → 8.0.16 ([#295](https://github.com/advanced-security/codeql-development-mcp-server/pull/295)), `form-data` 4.0.5 → 4.0.6 ([#296](https://github.com/advanced-security/codeql-development-mcp-server/pull/296)), `undici` 7.25.0 → 7.28.0 ([#298](https://github.com/advanced-security/codeql-development-mcp-server/pull/298)).

**Full Changelog**: [`v2.25.4...v2.26.0`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.25.4...v2.26.0)

---

## [v2.25.4] — 2026-05-08

### Highlights

- **Upgraded CodeQL CLI to v2.25.4** — Full compatibility with the latest CodeQL CLI release, including upgraded QL pack dependencies for all supported languages and re-baselined `PrintCFG` test expectations for C# (csharp-all 6.0.0 dropped the legacy `ControlFlow::Node` namespace) and Java (deterministic node-ordering change). ([#272](https://github.com/advanced-security/codeql-development-mcp-server/pull/272))
- **First-class Models-as-Data (MaD) authoring support** — New `data_extension_development` workflow prompt plus a `codeql://learning/data-extensions` overview resource and per-language `codeql://languages/<lang>/library-modeling` guides for every CodeQL language that supports MaD upstream (`cpp`, `csharp`, `go`, `java`, `javascript`, `python`, `ruby`, `rust`, `swift`). ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))
- **`codeql_query_run` auto-caches results for `@kind problem` / `path-problem` / `graph` queries by default** — The post-processor now infers `format` from the query's `@kind` metadata when the caller omits it, so SARIF (`sarif-latest`) and graph (`graphtext`) output is generated and added to the query results cache automatically, matching the documented behavior. ([#275](https://github.com/advanced-security/codeql-development-mcp-server/pull/275))

### Added

#### MCP Server Prompts

| Prompt                       | Description                                                                                                                                                                                                                                 |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `data_extension_development` | End-to-end workflow for authoring CodeQL data extensions (Models-as-Data) for third-party libraries; restricts `language` to MaD-supported languages. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271)) |

#### MCP Server Resources

| URI                                              | Description                                                                                                                                                                                             |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `codeql://learning/data-extensions`              | Models-as-Data (MaD) overview: YAML model formats, extensible predicates, and model-pack layout. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                  |
| `codeql://languages/cpp/library-modeling`        | C/C++-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                              |
| `codeql://languages/csharp/library-modeling`     | C#-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                                 |
| `codeql://languages/go/library-modeling`         | Go-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                                 |
| `codeql://languages/java/library-modeling`       | Java/Kotlin-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                        |
| `codeql://languages/javascript/library-modeling` | JavaScript/TypeScript-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))              |
| `codeql://languages/python/library-modeling`     | Python-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                             |
| `codeql://languages/ruby/library-modeling`       | Ruby-specific library-modeling guide for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))                               |
| `codeql://languages/rust/library-modeling`       | Rust-specific library-modeling guide (crate-path-based MaD format) for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271)) |
| `codeql://languages/swift/library-modeling`      | Swift-specific library-modeling guide (MaD tuple format) for the `data_extension_development` workflow. ([#271](https://github.com/advanced-security/codeql-development-mcp-server/pull/271))           |

With these additions, every CodeQL language that supports Models-as-Data upstream (`cpp`, `csharp`, `go`, `java`, `javascript`, `python`, `ruby`, `rust`, `swift`) now has a registered `codeql://languages/<lang>/library-modeling` resource. `actions` is intentionally excluded because it does not support data extensions.

### Fixed

- **`codeql_query_run` did not auto-cache results for `@kind problem` / `@kind path-problem` / `@kind graph` queries when `format` was not provided** — The query result post-processor only ran BQRS interpretation (and therefore only populated the query results cache) when the caller passed an explicit `format`. The tool description already documented that `format` defaults based on `@kind`, but the implementation returned early. The post-processor now reads the query's `@kind` metadata and defaults `format` to `sarif-latest` for `problem`/`path-problem` queries and `graphtext` for `graph` queries, so SARIF/graphtext output is generated and cached automatically. Explicitly-provided `format` values continue to take precedence. ([#275](https://github.com/advanced-security/codeql-development-mcp-server/pull/275))
- **C# `PrintCFG` query failed to compile against `codeql/csharp-all` 6.0.0** — The legacy `ControlFlow::Node` namespace was removed by the new pack; the query now uses `ControlFlowNode` directly and the `PrintCFG.expected` baseline has been regenerated against the new CFG (`Entry` / `Normal Exit` / `Exit` markers and explicit `Before <expr>` nodes). The Java `PrintCFG.expected` baseline was also re-generated to absorb a deterministic node-ordering change in CodeQL CLI v2.25.4 (same nodes and edges, reordered). ([#272](https://github.com/advanced-security/codeql-development-mcp-server/pull/272))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.25.4 and synchronized all `ql-mcp-*` pack dependencies to the matching upstream library packs. ([#272](https://github.com/advanced-security/codeql-development-mcp-server/pull/272))
- Bumped `hono` from 4.12.14 to 4.12.18. ([#273](https://github.com/advanced-security/codeql-development-mcp-server/pull/273))
- Bumped `fast-uri` (transitive) from 3.1.0 to 3.1.2. ([#277](https://github.com/advanced-security/codeql-development-mcp-server/pull/277))

### Changed

#### Infrastructure & CI/CD

- Tightened `on.paths` triggers for the `build-server`, `build-and-test-client`, and `build-and-test-extension` workflows so unrelated changes no longer re-run the matrix builds. ([#274](https://github.com/advanced-security/codeql-development-mcp-server/pull/274))

**Full Changelog**: [`v2.25.3...v2.25.4`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.25.3...v2.25.4)

---

## [v2.25.3] — 2026-05-04

### Highlights

- **Upgraded CodeQL CLI to v2.25.3** — Full compatibility with the latest CodeQL CLI release. The release also fixes `upgrade-packs.sh` so that pack lock files are actually refreshed on CLI bumps (previously a no-op for packs with pinned `codeql/<lang>-all` dependencies), regenerates all `codeql-pack.lock.yml` files, and re-baselines Ruby / Rust / Swift `PrintAST` and `PrintCFG` expected outputs for benign ordering and macro-expansion changes introduced by the upgraded upstream packs. ([#269](https://github.com/advanced-security/codeql-development-mcp-server/pull/269), [#270](https://github.com/advanced-security/codeql-development-mcp-server/pull/270))
- **Schema fix unblocks GitHub Copilot Chat** — Replaced `z.tuple([...])` parameters on `query_results_cache_retrieve` with `z.object({ start, end })` so the MCP SDK emits a valid JSON Schema accepted by Copilot Chat's strict validator. ([#263](https://github.com/advanced-security/codeql-development-mcp-server/pull/263))
- **Supply-chain hardening for npm and GitHub Actions** — Pinned npm install scripts, enforced `--ignore-scripts` on CI installs, and tightened action SHA pinning across workflows. ([#258](https://github.com/advanced-security/codeql-development-mcp-server/pull/258))

### Fixed

- **`query_results_cache_retrieve` rejected by GitHub Copilot Chat (HTTP 400 invalid schema)** — The `lineRange` and `resultIndices` parameters were defined with `z.tuple([...])`, which the MCP SDK serialized to a bare-array JSON Schema value (e.g. `[{"type":"integer"}, {"type":"integer"}]`). GitHub Copilot Chat enforces strict JSON Schema validation and rejected the entire `ql-mcp` server with `"... is not of type 'object', 'boolean'"`. Both parameters now use `z.object({ start, end })` so they serialize to a valid `type: "object"` JSON Schema. Tool callers must now pass `{ "lineRange": { "start": 1, "end": 10 } }` instead of `{ "lineRange": [1, 10] }`. ([#263](https://github.com/advanced-security/codeql-development-mcp-server/pull/263))
- **`upgrade-packs.sh` left pack lock files unchanged on CLI bumps** — `codeql pack upgrade` was a no-op for packs with pinned `codeql/<lang>-all` dependencies because the existing pin already satisfied the constraint. The script now temporarily rewrites the pinned dependency to a wildcard before running `codeql pack upgrade`, then restores the manifest pinned to the resolved version, so lock files are actually refreshed against the new CLI. ([#269](https://github.com/advanced-security/codeql-development-mcp-server/pull/269))
- **Scheduled `update-codeql` workflow could force-push over reviewer commits** — Added a `check-existing-branch` gate so that on `schedule` (cron) runs the workflow is skipped when the target `codeql/upgrade-to-vX.Y.Z` branch already exists on origin. The check is bypassed on `workflow_dispatch` so maintainers can still force a refresh manually. ([#269](https://github.com/advanced-security/codeql-development-mcp-server/pull/269))
- **Rust `PrintAST` / `PrintCFG` expected output mismatched CI** — Re-learned the Rust `.expected` baselines with `rustc`/`cargo` installed (matching the CI runner's `install-language-runtimes: true` setting) so that `println!`-style macros are expanded into their stdlib internals as they are on CI. ([#270](https://github.com/advanced-security/codeql-development-mcp-server/pull/270))

### Changed

#### Infrastructure & CI/CD

- Hardened the supply chain for npm dependencies and GitHub Actions workflows: stricter SHA pinning, `--ignore-scripts` on CI installs, and audit-trail improvements. ([#258](https://github.com/advanced-security/codeql-development-mcp-server/pull/258))
- Merged the `next` integration branch into `main` to consolidate release-prep history. ([#260](https://github.com/advanced-security/codeql-development-mcp-server/pull/260))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.25.3 and re-pinned all `ql-mcp-*` pack dependencies to the matching upstream library packs (with regenerated lock files for every supported language). ([#269](https://github.com/advanced-security/codeql-development-mcp-server/pull/269))
- Bumped the `all-npm-dependencies` group across 4 directories with 5 updates. ([#257](https://github.com/advanced-security/codeql-development-mcp-server/pull/257))
- Bumped the `all-npm-dependencies` dev-dependency group across 4 directories with 3 updates. ([#259](https://github.com/advanced-security/codeql-development-mcp-server/pull/259))
- Bumped `actions/cache` from 5.0.4 to 5.0.5. ([#256](https://github.com/advanced-security/codeql-development-mcp-server/pull/256))
- Bumped `actions/upload-artifact` from 7.0.0 to 7.0.1. ([#255](https://github.com/advanced-security/codeql-development-mcp-server/pull/255))
- Bumped `actions/setup-node` from 6.3.0 to 6.4.0. ([#264](https://github.com/advanced-security/codeql-development-mcp-server/pull/264))
- Bumped `actions/setup-go` from 5.6.0 to 6.4.0. ([#265](https://github.com/advanced-security/codeql-development-mcp-server/pull/265))
- Bumped `peter-evans/create-pull-request` from 8.1.0 to 8.1.1. ([#253](https://github.com/advanced-security/codeql-development-mcp-server/pull/253))
- Bumped `softprops/action-gh-release` from 2.6.1 to 3.0.0. ([#254](https://github.com/advanced-security/codeql-development-mcp-server/pull/254))

**Full Changelog**: [`v2.25.2...v2.25.3`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.25.2...v2.25.3)

---

## [v2.25.2] — 2026-04-15

### Highlights

- **Prompt auto-completions and optional language derivation** — All 14 workflow prompts now provide auto-complete suggestions for parameters like `queryPath`, `database`, `language`, and `sarifPath` via the MCP SDK's `completable()` function. Several prompts no longer require the `language` parameter, automatically deriving it from the nearest `codeql-pack.yml`. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))
- **LLM-friendly tool input validation** — CLI tools now silently normalize camelCase and snake_case parameter names to kebab-case, and report all validation errors at once instead of one-at-a-time, reducing failed tool invocations. ([#224](https://github.com/advanced-security/codeql-development-mcp-server/pull/224), [#227](https://github.com/advanced-security/codeql-development-mcp-server/pull/227))
- **SARIF analysis tools and persistent workflow state** — Added 5 SARIF analysis tools, annotation/audit/cache tools backed by a new `SqliteStore`, and first-class Rust language support with 10 languages now covered. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169), [#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195), [#204](https://github.com/advanced-security/codeql-development-mcp-server/pull/204))
- **Upgraded CodeQL CLI to v2.25.2** — Full compatibility with the latest CodeQL CLI release, including upgraded QL pack dependencies for all supported languages. Fixed `upgrade-packs.sh` to include Rust packs in the all-languages upgrade loop. ([#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195))

### Added

#### MCP Server Tools

| Tool                                                                                                                     | Description                                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `annotation_create`, `annotation_get`, `annotation_list`, `annotation_update`, `annotation_delete`, `annotation_search`  | General-purpose annotation tools for creating, managing, and searching notes and bookmarks on analysis entities. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))                                                                     |
| `audit_store_findings`, `audit_list_findings`, `audit_add_notes`, `audit_clear_repo`                                     | Repo-keyed audit tools for MRVA finding management and triage workflows. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))                                                                                                             |
| `query_results_cache_lookup`, `query_results_cache_retrieve`, `query_results_cache_clear`, `query_results_cache_compare` | Query result cache tools for lookup, subset retrieval, cache clearing, and cross-database comparison. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))                                                                                |
| `sarif_list_rules`, `sarif_extract_rule`, `sarif_rule_to_markdown`, `sarif_compare_alerts`, `sarif_diff_runs`            | SARIF analysis tools for rule discovery, per-rule extraction, Mermaid dataflow visualization, alert overlap comparison, and cross-run behavioral diffing. ([#204](https://github.com/advanced-security/codeql-development-mcp-server/pull/204))                            |
| `sarif_store`, `sarif_deduplicate_rules`                                                                                 | SARIF session cache ingest and cross-file rule deduplication tools. `sarif_compare_alerts` enhanced with `fingerprint` overlap mode with automatic fallback to full-path comparison. ([#234](https://github.com/advanced-security/codeql-development-mcp-server/pull/234)) |

#### MCP Server Resources

| URI                           | Description                                                                                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `codeql://languages/rust/ast` | Rust AST reference resource with verified accessor predicates for CodeQL query development. ([#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195)) |

#### MCP Server Prompts

| Prompt                       | Description                                                                                                                                                                                                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `compare_overlapping_alerts` | Multi-SARIF alert comparison workflow: compares alerts across rules, files, runs, databases, or CodeQL versions with 8-step guided analysis using SARIF tools. ([#204](https://github.com/advanced-security/codeql-development-mcp-server/pull/204)) |

#### CodeQL Query Packs

| Pack            | Description                                                                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rust tools pack | Added `PrintAST`, `PrintCFG`, `CallGraphFrom`, `CallGraphTo`, and `CallGraphFromTo` support for Rust. ([#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195)) |

#### Infrastructure & CI/CD

- Added Rust coverage to CI and release workflows, including query unit tests and VSIX bundling. ([#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195))
- Added client integration tests for the new Rust queries and for the annotation, audit, and cache tool suites, including an MRVA triage workflow end-to-end test. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169), [#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195))
- Added missing `Cargo.lock` files and `ext/` crate scaffolding for Rust query test fixtures (`CallGraphFromTo`, `CallGraphTo`, `PrintCFG`). ([#210](https://github.com/advanced-security/codeql-development-mcp-server/pull/210))
- Added `code-scanning` and `sarif` subcommand groups to `gh-ql-mcp-client` with GitHub REST API client integration via `go-gh` for Code Scanning alert lifecycle management. ([#234](https://github.com/advanced-security/codeql-development-mcp-server/pull/234))
- Added `gh` extension packaging support with cross-compilation targets for `darwin/amd64`, `darwin/arm64`, `linux/amd64`, `linux/arm64`, `windows/amd64`. ([#234](https://github.com/advanced-security/codeql-development-mcp-server/pull/234))

### Changed

#### MCP Server Tools

| Tool                                   | Change                                                                                                                                                                                                                                                                                    |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| All CLI tools                          | camelCase and snake_case parameter names are now silently normalized to kebab-case; unknown properties are rejected with the property name and a "did you mean?" suggestion. ([#224](https://github.com/advanced-security/codeql-development-mcp-server/pull/224))                        |
| All tools (validation)                 | Validation errors are now reported all-at-once instead of one-at-a-time, reducing iterative trial-and-error tool invocations. ([#227](https://github.com/advanced-security/codeql-development-mcp-server/pull/227))                                                                       |
| `codeql_query_run`                     | Query results are now auto-cached after SARIF interpretation, enabling later lookup and comparison workflows. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))                                                                                       |
| query metadata and database resolution | Added in-memory caching with mtime-based invalidation and deduplicated resolution logic for better performance. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))                                                                                     |
| `codeql_bqrs_interpret`                | Added optional `database` parameter mapped to `--source-archive` for SARIF source context; validates that `src.zip` or `src` exists. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))                                                                |
| `codeql_bqrs_info`                     | **Breaking**: renamed `files` (array) parameter to `file` (string) to match the CLI which accepts exactly one file. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))                                                                                 |
| `codeql_database_analyze`              | Results are now auto-cached after SARIF output for `query_results_cache_compare` and `query_results_cache_retrieve`; concurrent calls to the same database are serialized via a per-database mutex. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199)) |
| `audit_add_notes`                      | Added `findingId` as preferred lookup; `owner`/`repo`/`sourceLocation`/`line` are now optional fallback fields. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))                                                                                     |
| `annotation_search`                    | Category field is now matched with case-insensitive `COLLATE NOCASE` alongside the existing FTS index. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))                                                                                              |
| `query_results_cache_compare`          | SARIF content fallback for result count is now gated on SARIF output format, avoiding unnecessary JSON parsing of non-SARIF cache entries. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))                                                          |
| `sarif_list_rules`                     | Documented per-rule `resultCount` field in the `server-tools.md` MCP resource with JSON response schema and field reference table. ([#219](https://github.com/advanced-security/codeql-development-mcp-server/pull/219))                                                                  |

#### MCP Server Prompts

- All 14 workflow prompts now provide auto-complete suggestions for `queryPath`, `database`, `language`, `sarifPath`, `workspaceUri`, and `packRoot` parameters via `completable()`. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))
- `language` parameter is now optional on `workshop_creation_workflow`, `explain_codeql_query`, `document_codeql_query`, and `ql_lsp_iterative_development` prompts, with auto-derivation from `codeql-pack.yml`. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))

#### VS Code Extension

- `McpProvider.requestRestart()` now invalidates the environment cache and bumps a `+rN` revision suffix so VS Code reliably restarts the MCP server after configuration changes. ([#196](https://github.com/advanced-security/codeql-development-mcp-server/pull/196))
- Cached the extension version in the provider constructor to avoid repeated synchronous reads of `package.json`. ([#196](https://github.com/advanced-security/codeql-development-mcp-server/pull/196))
- New `codeql-mcp.enableAnnotationTools` setting (default: `true`) auto-sets `ENABLE_ANNOTATION_TOOLS` and `MONITORING_STORAGE_LOCATION` environment variables; `additionalEnv` overrides for advanced users. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- `CliResolver` ensures only one resolution runs at a time, validates PATH-discovered binaries, and uses generation tokens to prevent stale cache writes after invalidation. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))
- `PackInstaller` uses consistent "download" terminology for `codeql pack download` operations with detailed per-language logging. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))
- `McpProvider.fireDidChange` debounces rapid-fire notifications and clears pending timers on dispose/restart. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))
- File watchers use relative paths in log messages and no longer trigger MCP definition changes for content-only file events. ([#230](https://github.com/advanced-security/codeql-development-mcp-server/pull/230))
- The earlier `codeql-mcp.enableAnnotationTools` setting is no longer applicable and has been removed from the extension as annotation tools are now enabled by default. ([#223](https://github.com/advanced-security/codeql-development-mcp-server/pull/223))

#### Infrastructure & CI/CD

- Refactored monolithic server logic into focused `database-resolver`, `query-resolver`, `result-processor`, and `codeql-version` modules for maintainability and reuse. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))
- `extract-test-databases.sh` now defaults to `--scope integration` for efficient CI runs; `--language` implies `--scope all`. ([#228](https://github.com/advanced-security/codeql-development-mcp-server/pull/228))

### Fixed

- **Workspace folder changes could leave the MCP server stopped but not restarted** — The VS Code extension now rebuilds the environment and forces a proper restart when workspace folders change. ([#196](https://github.com/advanced-security/codeql-development-mcp-server/pull/196))
- **`codeql_bqrs_interpret` unusable through MCP interface** — Added `database` parameter mapped to `--source-archive` with `src.zip`/`src` fallback and clear error when neither exists. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- **`query_results_cache_compare` reported `totalResultCount: 0`** — Result count is now computed from SARIF `runs[0].results.length` at cache time; compare tool falls back to parsing cached SARIF content only for SARIF-format entries. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- **`annotation_search` ignored `category` field** — Extended FTS search condition to also match category with case-insensitive `COLLATE NOCASE`. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- **`audit_add_notes` ignored `findingId`** — Added `findingId` as preferred direct-lookup alternative to the composite key fields. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- **`codeql_bqrs_info` `files` array caused CLI error** — Changed parameter from `files` (array) to `file` (string) to match the CLI expectation. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- **Per-database mutex lock key not normalized** — Database lock key now uses `realpath` to prevent bypassing serialization with relative paths, symlinks, or different casing. ([#199](https://github.com/advanced-security/codeql-development-mcp-server/pull/199))
- **`upgrade-packs.sh` missing Rust from all-languages upgrade loop** — Added `upgrade_packs "server/ql/rust/tools"` to the script, fixing CI failures where `codeql/rust-all` was not found in the pack download cache during CodeQL CLI upgrades. ([#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195))
- **Stale `interpretedOutput` directories in integration tests** — The integration test runner now cleans up stale output before running directory comparison tests. ([#228](https://github.com/advanced-security/codeql-development-mcp-server/pull/228))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.25.2.
- Upgraded all `ql-mcp-*` pack dependencies and regenerated lock files for all supported languages.
- Replaced `lowdb` with `sql.js` as the persistence backend, removing the previous JSON-file storage dependency. ([#169](https://github.com/advanced-security/codeql-development-mcp-server/pull/169))
- Added `codeql/rust-all` support for the new Rust tool queries. ([#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195))
- Bumped `typescript` from 5.9.3 to 6.0.2, `esbuild` from 0.27.4 to 0.28.0, `@modelcontextprotocol/sdk` to 1.29.0, `dotenv` to 17.4.0, `typescript-eslint` to 8.58.0, and `adm-zip` to 0.5.17. ([#205](https://github.com/advanced-security/codeql-development-mcp-server/pull/205))
- Updated `eslint`, `prettier`, `@types/node`, `@types/vscode`, `@vitest/coverage-v8`, and `vitest` to latest compatible versions. ([#245](https://github.com/advanced-security/codeql-development-mcp-server/pull/245))
- Bumped minimum Node.js version from `>=24.13.0` to `>=25.6.0` across root, server, and VS Code extension workspaces. ([#240](https://github.com/advanced-security/codeql-development-mcp-server/pull/240))
- Bumped VS Code engine from `^1.110.0` to `^1.115.0` and `@types/vscode` to match. ([#240](https://github.com/advanced-security/codeql-development-mcp-server/pull/240))
- Updated devcontainer image from `typescript-node:24` to `typescript-node:25`. ([#240](https://github.com/advanced-security/codeql-development-mcp-server/pull/240))

### New Contributors

- [@Copilot](https://github.com/apps/copilot-swe-agent) made their first contribution in [#195](https://github.com/advanced-security/codeql-development-mcp-server/pull/195)

**Full Changelog**: [`v2.25.1...v2.25.2`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.25.1...v2.25.2)

---

## [v2.25.1] — 2026-03-29

### Highlights

- **Upgraded CodeQL CLI to v2.25.1** — Full compatibility with the latest CodeQL CLI release, including upgraded QL pack dependencies for all supported languages. ([#192](https://github.com/advanced-security/codeql-development-mcp-server/pull/192))
- **Added `CHANGELOG.md` with full release history** — Comprehensive changelog following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format, with a maintenance agent skill and `markdownlint` CI enforcement. ([#193](https://github.com/advanced-security/codeql-development-mcp-server/pull/193))

### Added

#### Infrastructure & CI/CD

- Added `CHANGELOG.md` covering all stable releases (v2.24.0 through v2.25.0) with Highlights, Added, Changed, Fixed, Dependencies, and other standard sections. ([#193](https://github.com/advanced-security/codeql-development-mcp-server/pull/193))
- Added `maintain-changelog` agent skill (`.github/skills/maintain-changelog/SKILL.md`) with a 5-phase workflow for drafting, classifying, and promoting changelog entries. ([#193](https://github.com/advanced-security/codeql-development-mcp-server/pull/193))
- Added `changelog_md.instructions.md` applied automatically when editing `CHANGELOG.md`. ([#193](https://github.com/advanced-security/codeql-development-mcp-server/pull/193))
- Added `markdownlint-cli` with `.markdownlint.yml` config and `.markdownlintignore`, enforced via `npm run lint:md` and the `lint-and-format.yml` CI workflow. ([#193](https://github.com/advanced-security/codeql-development-mcp-server/pull/193))

### Fixed

- **`upgrade-packs.sh` not enforcing explicit upgrades** — Fixed the pack upgrade script to always regenerate lock files and display output on failure, preventing silent staleness during CodeQL CLI upgrades. ([#192](https://github.com/advanced-security/codeql-development-mcp-server/pull/192))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.25.1. ([#192](https://github.com/advanced-security/codeql-development-mcp-server/pull/192))
- Upgraded all `ql-mcp-*` pack dependencies and regenerated lock files for all supported languages. ([#192](https://github.com/advanced-security/codeql-development-mcp-server/pull/192))
- Added `markdownlint-cli` as a root dev dependency. ([#193](https://github.com/advanced-security/codeql-development-mcp-server/pull/193))

**Full Changelog**: [`v2.25.0...v2.25.1`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.25.0...v2.25.1)

---

## [v2.25.0] — 2026-03-27

### Highlights

- **Duplicated code detection prompts and tools** — New workflow prompts and supporting tools for identifying and reporting duplicated code patterns across CodeQL databases, contributed by [@MichaelRFairhurst](https://github.com/MichaelRFairhurst). ([#109](https://github.com/advanced-security/codeql-development-mcp-server/pull/109))
- **CallGraphFromTo queries for all supported languages** — Unified call-graph entry-point queries added for every language pack. ([#168](https://github.com/advanced-security/codeql-development-mcp-server/pull/168))
- **Upgraded CodeQL CLI to v2.25.0** — Full compatibility with the latest CodeQL CLI release. ([#161](https://github.com/advanced-security/codeql-development-mcp-server/pull/161))

### Added

#### MCP Server Tools

| Tool                        | Description                                                                                                                                                                                    |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `check_for_duplicated_code` | Detects duplicated code patterns across CodeQL databases to support the duplicate-code workflow prompts. ([#109](https://github.com/advanced-security/codeql-development-mcp-server/pull/109)) |
| `find_overlapping_queries`  | Finds overlapping or redundant CodeQL queries to support the duplicate-code workflow prompts. ([#109](https://github.com/advanced-security/codeql-development-mcp-server/pull/109))            |

#### MCP Server Prompts

| Prompt                      | Description                                                                                                                                                                          |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `check_for_duplicated_code` | Guides agents through finding and reporting duplicated code patterns across a CodeQL database. ([#109](https://github.com/advanced-security/codeql-development-mcp-server/pull/109)) |
| `find_overlapping_queries`  | Guides agents through identifying overlapping or redundant CodeQL queries. ([#109](https://github.com/advanced-security/codeql-development-mcp-server/pull/109))                     |

#### CodeQL Query Packs

| Pack              | Description                                                                                                                                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CallGraphFromTo` | Unified call-graph entry-point queries added for all supported languages (actions, cpp, csharp, go, java, javascript, python, ruby, swift). ([#168](https://github.com/advanced-security/codeql-development-mcp-server/pull/168)) |

### Changed

#### Infrastructure & CI/CD

- Pinned all GitHub Actions to full-length commit SHAs for supply-chain integrity. ([#190](https://github.com/advanced-security/codeql-development-mcp-server/pull/190))
- Updated dependabot configuration to group related PRs. ([#191](https://github.com/advanced-security/codeql-development-mcp-server/pull/191))
- Improved prompt error handling and added relative path support for prompt resolution. ([#153](https://github.com/advanced-security/codeql-development-mcp-server/pull/153))
- Updated action versions and fixed the build-and-test step in the `update-codeql` workflow. ([#158](https://github.com/advanced-security/codeql-development-mcp-server/pull/158))
- Added support for a target upgrade version parameter in `update-codeql.yml`. ([#160](https://github.com/advanced-security/codeql-development-mcp-server/pull/160))

### Fixed

- `codeql_database_analyze` `additionalArgs` were silently dropped instead of being forwarded to the CLI. ([#188](https://github.com/advanced-security/codeql-development-mcp-server/pull/188))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.25.0. ([#161](https://github.com/advanced-security/codeql-development-mcp-server/pull/161))
- Upgraded NodeJS dependencies and rebuilt `server/dist/**`. ([#189](https://github.com/advanced-security/codeql-development-mcp-server/pull/189))
- Bumped `@vitest/coverage-v8` from 4.0.18 to 4.1.0. ([#141](https://github.com/advanced-security/codeql-development-mcp-server/pull/141))
- Bumped `softprops/action-gh-release` from 2.5.0 to 2.6.1. ([#146](https://github.com/advanced-security/codeql-development-mcp-server/pull/146))
- Updated `copilot-setup-steps` and NodeJS dependencies. ([#142](https://github.com/advanced-security/codeql-development-mcp-server/pull/142))
- Applied `npm audit fix` for NodeJS dependencies. ([#144](https://github.com/advanced-security/codeql-development-mcp-server/pull/144))
- Upgraded NodeJS dependencies to latest. ([#156](https://github.com/advanced-security/codeql-development-mcp-server/pull/156))

**Full Changelog**: [`v2.24.3...v2.25.0`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.24.3...v2.25.0)

---

## [v2.24.3] — 2026-03-11

### Highlights

- **Database lock contention fix** — Resolved a critical compatibility issue where `.lock` files created by the `GitHub.vscode-codeql` extension prevented the MCP server from running CLI commands. A new `DatabaseCopier` syncs databases into a managed, lock-free directory under the extension's `globalStorage`. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- **New CodeQL search and discovery tools** — Two new tools (`search_ql_code`, `codeql_resolve_files`) eliminate the need for LLMs to use `grep` or shell access for QL code search and file discovery. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- **Automatic CodeQL CLI discovery** — The MCP server now automatically finds the CodeQL CLI binary installed by the `GitHub.vscode-codeql` extension off-PATH, using `distribution.json` with a fallback to scanning `distribution*` directories. ([#91](https://github.com/advanced-security/codeql-development-mcp-server/pull/91))
- **Rewritten MCP resources as actionable LLM-oriented guides** — All static MCP resources rewritten with clearer URIs and actionable content. ([#113](https://github.com/advanced-security/codeql-development-mcp-server/pull/113))

### Added

#### MCP Server Tools

| Tool                   | Description                                                                                                                                            |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `search_ql_code`       | Searches QL source code by text or regex pattern across resolved CodeQL packs and workspace folders, returning matched lines with surrounding context. |
| `codeql_resolve_files` | Discovers files by extension or glob pattern within CodeQL databases and packs, enabling LLMs to find source files without CLI dependencies.           |

#### MCP Server Resources

| URI                                         | Description                                                               |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| `codeql://server/overview`                  | MCP server orientation guide (replaces getting-started.md)                |
| `codeql://server/queries`                   | PrintAST, PrintCFG, CallGraphFrom, CallGraphTo overview                   |
| `codeql://server/tools`                     | Complete default tool reference                                           |
| `codeql://server/prompts`                   | Complete prompt reference                                                 |
| `codeql://learning/query-basics`            | Practical query writing reference                                         |
| `codeql://learning/test-driven-development` | TDD theory overview with cross-links                                      |
| `codeql://learning/security-queries/*`      | Language-specific security query guides (migrated from `.github/skills/`) |

### Changed

#### MCP Server Tools

| Tool                             | Change                                                                                                                                                                                                                                                      |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `profile_codeql_query_from_logs` | Rewritten with two-tier design: compact inline JSON + line-indexed detail file. Parser now captures RA operations and pipeline-stage tuple progressions. Output is deterministic (no timestamps). Uses streaming async generators for large evaluator logs. |
| `codeql_query_run`               | `resolveDatabasePath` helper auto-resolves multi-language database roots and throws on ambiguity instead of silently picking the first candidate.                                                                                                           |
| `codeql_database_analyze`        | Same `resolveDatabasePath` helper applied for consistent database path resolution.                                                                                                                                                                          |
| `codeql_resolve_database`        | Now probes child directories for databases; uses `resolveDatabasePath` for ambiguity detection.                                                                                                                                                             |

#### MCP Server Prompts & Resources

- All existing workflow prompts and resources updated to remove `grep`/CLI references in favor of `search_ql_code` and `codeql_resolve_files`.

#### Infrastructure & CI/CD

- Added `CODEQL_MCP_TMP_DIR` and `CODEQL_MCP_WORKSPACE_FOLDERS` environment variables for workspace-local scratch directories. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- Added query-file-finder contextual hints for missing tests, documentation, and expected results. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- Set `ENABLE_MONITORING_TOOLS=false` for client integration tests to avoid CI interference. ([#115](https://github.com/advanced-security/codeql-development-mcp-server/pull/115))

### Fixed

- **Database lock contention with `vscode-codeql`** — `.lock` files created by the `vscode-codeql` query server prevented `codeql_query_run` and `codeql_database_analyze` from executing. A new `DatabaseCopier` syncs databases into a managed lock-free directory. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- **Version-bearing files not updated during release** — `update-release-version.sh` now tracks `server/src/codeql-development-mcp-server.ts` (`const VERSION`) alongside all other version files. ([#90](https://github.com/advanced-security/codeql-development-mcp-server/pull/90))
- **MCP resource content missing at runtime in VSIX** — Embedded MCP resource content at build time via esbuild loader for VSIX compatibility. ([#111](https://github.com/advanced-security/codeql-development-mcp-server/pull/111))
- **CODEQL_PATH tests failing on Windows CI** — Fixed robust binary search and MSYS2 FIFO skip for `windows-latest`. ([#115](https://github.com/advanced-security/codeql-development-mcp-server/pull/115))
- **TOCTOU race condition in `search_ql_code`** — Eliminated filesystem race (read-then-check instead of stat-then-read); added symlink cycle detection. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- **OOM risk with large files in `search_ql_code`** — Large files (>5 MB) are now streamed line-by-line instead of loaded into memory. ([#119](https://github.com/advanced-security/codeql-development-mcp-server/pull/119))
- **Transient HTTP 503 in `install-packs.sh`** — Added exponential backoff retry (3 attempts, 10s/20s/40s) for `codeql pack install` to handle GHCR.io rate limits. ([#121](https://github.com/advanced-security/codeql-development-mcp-server/pull/121))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.24.3. ([#114](https://github.com/advanced-security/codeql-development-mcp-server/pull/114))
- Upgraded NodeJS dependencies to latest available versions. ([#108](https://github.com/advanced-security/codeql-development-mcp-server/pull/108), [#114](https://github.com/advanced-security/codeql-development-mcp-server/pull/114))
- Bumped `actions/download-artifact` from 7 to 8. ([#94](https://github.com/advanced-security/codeql-development-mcp-server/pull/94))
- Bumped `actions/upload-artifact` from 6 to 7. ([#93](https://github.com/advanced-security/codeql-development-mcp-server/pull/93))

**Full Changelog**: [`v2.24.2...v2.24.3`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.24.2...v2.24.3)

---

## [v2.24.2] — 2026-02-24

### Highlights

- **New VS Code extension** — Introduced `advanced-security.vscode-codeql-development-mcp-server`, a VS Code extension distributed as a VSIX archive that bridges the [GitHub CodeQL extension](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-codeql) and the MCP server. It auto-discovers databases, query results, and MRVA results; bundles the server and all CodeQL tool packs; manages the server lifecycle; and registers an MCP Server Definition Provider. ([#61](https://github.com/advanced-security/codeql-development-mcp-server/pull/61))
- **Five new MCP server tools** — `list_codeql_databases`, `list_query_run_results`, `list_mrva_run_results`, `profile_codeql_query_from_logs`, and `read_database_source`. ([#61](https://github.com/advanced-security/codeql-development-mcp-server/pull/61), [#70](https://github.com/advanced-security/codeql-development-mcp-server/pull/70))
- **New FP/FN diagnosis prompt** — `run_query_and_summarize_false_positives` guides agents through running queries and diagnosing precision issues. ([#70](https://github.com/advanced-security/codeql-development-mcp-server/pull/70))

### Added

#### MCP Server Tools

| Tool                             | Description                                                                                                                                                                                                          |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_codeql_databases`          | Discovers CodeQL databases in configured base directories. Returns path, language, CLI version, and creation time for each database.                                                                                 |
| `list_query_run_results`         | Lists discovered query run result directories. Returns path, query name, timestamp, language, and available artifacts. Supports filtering by queryName, language, or queryPath.                                      |
| `list_mrva_run_results`          | Lists discovered MRVA run results. Returns run ID, timestamp, repositories scanned, analysis status, and available artifacts.                                                                                        |
| `profile_codeql_query_from_logs` | Parses CodeQL query evaluation logs into a performance profile without re-running the query. Works with logs from `codeql query run`, `codeql database analyze`, or `vscode-codeql` query history.                   |
| `read_database_source`           | Reads source file contents directly from a CodeQL database's source archive (`src.zip`) or extracted source directory (`src/`), enabling agents to inspect code at alert locations without the original source tree. |

#### MCP Server Prompts

| Prompt                                    | Description                                                                                                                                                                                            |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `run_query_and_summarize_false_positives` | Guides an agent through running a CodeQL query, reading source code from the database archive via `read_database_source`, and diagnosing false positives / false negatives to improve query precision. |

#### VS Code Extension

- Initial release of `advanced-security.vscode-codeql-development-mcp-server` VSIX. ([#61](https://github.com/advanced-security/codeql-development-mcp-server/pull/61))

### Changed

#### MCP Server Tools

| Tool                      | Change                                                                                                                                                                                         |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `codeql_bqrs_decode`      | Added `text` and `bqrs` output formats, `--result-set` selection, `--sort-key` / `--sort-direction` sorting, `--no-titles` flag, `--entities` column display control, and `--rows` pagination. |
| `codeql_bqrs_info`        | Enhanced description with cross-references to related tools and workflow guidance.                                                                                                             |
| `codeql_database_analyze` | Improved logging and error messages; auto-creates output directories.                                                                                                                          |
| `codeql_query_run`        | Minor logging improvements.                                                                                                                                                                    |
| `register_database`       | Error objects now chain the original cause for better debugging.                                                                                                                               |

#### MCP Server Prompts

- All existing workflow prompts updated to use `#tool_name` hashtag references (instead of backtick formatting) for tool mentions, improving consistency in VS Code Copilot Chat.
- Prompt templates embedded at build time via esbuild's `loader: { '.md': 'text' }`.

#### Infrastructure & CI/CD

- Refactored the release workflow into separate child workflows with isolated deployment environments. ([#45](https://github.com/advanced-security/codeql-development-mcp-server/pull/45))
- Added a nightly CodeQL CLI update workflow that automates version bumps across all packages. ([#58](https://github.com/advanced-security/codeql-development-mcp-server/pull/58))
- Added dedicated GitHub Actions workflows for building, testing (with coverage), linting, bundling, and packaging the VS Code extension. ([#61](https://github.com/advanced-security/codeql-development-mcp-server/pull/61))
- Added `stdio` transport support to the client integration test runner alongside SSE. ([#77](https://github.com/advanced-security/codeql-development-mcp-server/pull/77))
- Release artifacts now include version strings in filenames (e.g., `codeql-development-mcp-server-v2.24.2.vsix`). ([#81](https://github.com/advanced-security/codeql-development-mcp-server/pull/81))
- Release workflow uses a concurrency group keyed by version, preventing overlapping releases. ([#81](https://github.com/advanced-security/codeql-development-mcp-server/pull/81))
- Added `.md` documentation enforcement for all `.ql` tool queries. ([#81](https://github.com/advanced-security/codeql-development-mcp-server/pull/81))

### Fixed

- **VSIX bundle missing server dependencies** — esbuild `external` configuration excluded required Node.js dependencies (`express`, `cors`, `zod`, etc.) from the bundled VSIX, causing runtime failures. ([#71](https://github.com/advanced-security/codeql-development-mcp-server/pull/71))
- **Prompt templates not found at runtime** — Refactored prompt loading from `readFileSync` to build-time static imports for all deployment scenarios. ([#71](https://github.com/advanced-security/codeql-development-mcp-server/pull/71))
- **Client integration test timeouts** — Resolved timeout issues in client integration test fixtures that caused flaky CI runs. ([#74](https://github.com/advanced-security/codeql-development-mcp-server/pull/74))
- **VS Code extension version not tracked in release scripts** — `update-release-version.sh` and nightly CodeQL CLI update workflow now detect and update the version in `extensions/vscode/package.json`. ([#75](https://github.com/advanced-security/codeql-development-mcp-server/pull/75))
- **VSIX-bundled server pack installation** — Extension now prefers the bundled `server/` directory inside the VSIX for CodeQL pack resolution. ([#81](https://github.com/advanced-security/codeql-development-mcp-server/pull/81))
- **Error chaining in `register_database`** — All error paths now preserve the original `cause`. ([#61](https://github.com/advanced-security/codeql-development-mcp-server/pull/61))

### Dependencies

- Upgraded CodeQL CLI dependency to v2.24.2. ([#65](https://github.com/advanced-security/codeql-development-mcp-server/pull/65))
- Bumped `actions/download-artifact` from 6 to 7. ([#49](https://github.com/advanced-security/codeql-development-mcp-server/pull/49))
- Bumped `dotenv` from 17.2.4 to 17.3.0. ([#54](https://github.com/advanced-security/codeql-development-mcp-server/pull/54))
- Bumped `eslint` from ^10.0.0 to ^10.0.1 across all packages. ([#75](https://github.com/advanced-security/codeql-development-mcp-server/pull/75))

### New Contributors

- @dependabot\[bot\] made their first contribution in [#49](https://github.com/advanced-security/codeql-development-mcp-server/pull/49)
- [@MichaelRFairhurst](https://github.com/MichaelRFairhurst) made their first contribution in [#70](https://github.com/advanced-security/codeql-development-mcp-server/pull/70)
- @github-actions[bot] made their first contribution in [#65](https://github.com/advanced-security/codeql-development-mcp-server/pull/65)

**Full Changelog**: [`v2.24.1...v2.24.2`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.24.1...v2.24.2)

---

## [v2.24.1] — 2026-02-10

### Changed

- Release preparation and version-bearing file updates. ([#38](https://github.com/advanced-security/codeql-development-mcp-server/pull/38))

**Full Changelog**: [`v2.24.0...v2.24.1`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.24.0...v2.24.1)

---

## [v2.24.0] — 2026-02-09

_Initial public release of the CodeQL Development MCP Server._

### Highlights

- First public release, tested against CodeQL CLI v2.24.0.
- MCP server with tools for running CodeQL queries, decoding BQRS results, analyzing databases, and managing CodeQL packs.
- PrintAST, PrintCFG, CallGraphFrom, and CallGraphTo tool queries for all supported languages (actions, cpp, csharp, go, java, javascript, python, ruby, swift).
- Client integration test suite with SSE transport support.
- `npm`-installable package and tarball release artifacts.

### Added

- Core MCP server (`codeql-development-mcp-server`) with SSE and stdio transports.
- CodeQL query execution tools: `codeql_query_run`, `codeql_database_analyze`, `codeql_bqrs_decode`, `codeql_bqrs_info`, `register_database`, `codeql_resolve_database`.
- Tool query packs for all supported languages with PrintAST, PrintCFG, CallGraphFrom, and CallGraphTo queries.
- Client integration test runner (`ql-mcp-client.js`).
- Documentation: `README.md`, `docs/getting-started.md`, `docs/testing.md`, `docs/ql-mcp/tools.md`, `docs/ql-mcp/prompts.md`, `docs/ql-mcp/resources.md`.

### Fixed

- **Security: TOCTOU & OS tmp file vulnerabilities** — Fixed time-of-check-time-of-use races and insecure temporary file handling. ([#18](https://github.com/advanced-security/codeql-development-mcp-server/pull/18))

### Changed

- Cross-platform support ensured via CI integration tests on `ubuntu-latest` and `windows-latest`. ([#22](https://github.com/advanced-security/codeql-development-mcp-server/pull/22))
- Java PrintCFG query excludes exit nodes for deterministic test output. ([#23](https://github.com/advanced-security/codeql-development-mcp-server/pull/23))
- Dynamic package version resolution and `CODEQL_MCP_TMP_DIR` environment variable support. ([#27](https://github.com/advanced-security/codeql-development-mcp-server/pull/27))
- Improved MCP server integrations with `codeql execute *-server` servers. ([#29](https://github.com/advanced-security/codeql-development-mcp-server/pull/29))

### Dependencies

- Upgraded CodeQL CLI and dependencies to v2.24.0. ([#31](https://github.com/advanced-security/codeql-development-mcp-server/pull/31))

**Full Changelog**: [`v2.23.9...v2.24.0`](https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.23.9...v2.24.0)

---

<!-- Link definitions -->

[Unreleased]: https://github.com/advanced-security/codeql-development-mcp-server/compare/v2.27.7...HEAD
[v2.27.7]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.7
[v2.27.6]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.6
[v2.27.5]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.5
[v2.27.4]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.4
[v2.27.3]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.3
[v2.27.2]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.2
[v2.27.1]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.1
[v2.27.0]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.27.0
[v2.26.4]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.26.4
[v2.26.3]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.26.3
[v2.26.2]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.26.2
[v2.26.1]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.26.1
[v2.26.0]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.26.0
[v2.25.4]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.25.4
[v2.25.3]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.25.3
[v2.25.2]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.25.2
[v2.25.1]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.25.1
[v2.25.0]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.25.0
[v2.24.3]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.24.3
[v2.24.2]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.24.2
[v2.24.1]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.24.1
[v2.24.0]: https://github.com/advanced-security/codeql-development-mcp-server/releases/tag/v2.24.0
