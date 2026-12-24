# Changelog

All notable changes to repo-memory are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

Entries for 0.7.0 through 0.17.0 were back-filled from git tags and merged pull
request titles (PR numbers in parentheses). Tagging began at v0.7.0; earlier
published versions have no git tags and are not covered. From the next release
on, every version bump must add an entry here (see the Releases section of
[CONTRIBUTING.md](CONTRIBUTING.md)).

## [Unreleased]

## [0.17.0] - 2026-06-12

### Added
- Record a `search_miss` for zero-result queries and surface failed searches in `repo-memory report` (#193, #194).

### Fixed
- Windows CI uses the better-sqlite3 prebuilt deterministically (#190).

### Changed
- The `report --json` contract consumed by chroxy is pinned by a test (#191).

## [0.16.0] - 2026-06-12

### Fixed
- Count `summary_served` events in the estimated tokens saved (#187).
- Add the missing `@vitest/coverage-v8` dev dependency (#185).

### Changed
- Update in-range dependencies and clear audit findings (#182).
- Bump `actions/checkout` to 6 and `actions/setup-node` to 6 (#183, #184).
- Perf test fixtures disable git background work (#186).

## [0.15.0] - 2026-06-10

### Added
- `repo-memory report` CLI subcommand for telemetry (#179).
- CI matrix for Node 20, 22 and 26, plus a non-blocking Windows job (#180).

## [0.14.0] - 2026-06-10

### Changed
- Word-boundary relevance scoring for `search_by_purpose` (#177).

## [0.13.0] - 2026-06-10

### Added
- Token-budget response shaping for navigation tools (#175).
- The persisted dependency graph is now the read path (#172).

### Fixed
- Relevance ranking uses live signals, relationships and centrality (#174).
- Harden multi-process and multi-version persistence concurrency (#173).
- Validate search results before serving and fix telemetry inflation (#171).
- Resolve import targets to real file paths at write time (#170).
- Never store a summary under a hash it was not computed from (#169).

## [0.12.0] - 2026-06-09

### Changed
- The AST summarizer is the default (#157).

## [0.11.0] - 2026-06-09

### Added
- AST summarization for Kotlin and Java (#154).
- Post-merge hook snippet for automated cache prewarming (#155).

### Fixed
- Suppress cache telemetry events during index prewarm (#153).

## [0.10.0] - 2026-06-09

### Added
- `repo-memory index` command to prewarm the cache (#151).
- AST summarization for Python, Go and Rust (#150).

## [0.9.0] - 2026-06-09

### Added
- AST summarizer for TypeScript and JavaScript using tree-sitter WASM (#146).
- Tree-sitter grammars are vendored into `dist` at build time (#148).

### Fixed
- The regex summarizer matches async exported functions (#147).

## [0.8.0] - 2026-06-09

### Changed
- Compact `get_project_map` output (#144).

### Fixed
- Fill tool reference gaps and fix the config validation description in the docs (#143).

## [0.7.0] - 2026-06-09

### Added
- Tool group configuration; tasks and telemetry groups are off by default (#130).
- `search_by_purpose` can be scoped to a directory with `pathPrefix` (#140).
- Token savings tracking is wired into telemetry (#120).

### Fixed
- Normalize stored paths and `pathPrefix` to POSIX form (#142).
- Validate server config per key (#137).
- The server reports its version from `package.json` rather than a hard-coded literal (#134).
- Bump better-sqlite3 to ^12.10.0 for Node 26 prebuilts (#126).

[Unreleased]: https://github.com/blamechris/repo-memory/compare/v0.17.0...HEAD
[0.17.0]: https://github.com/blamechris/repo-memory/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/blamechris/repo-memory/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/blamechris/repo-memory/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/blamechris/repo-memory/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/blamechris/repo-memory/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/blamechris/repo-memory/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/blamechris/repo-memory/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/blamechris/repo-memory/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/blamechris/repo-memory/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/blamechris/repo-memory/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/blamechris/repo-memory/releases/tag/v0.7.0
