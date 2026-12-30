# Changelog

## [v0.6.0] - 2026-12-30

- **why:** The memory skill saved facts that belonged in `README.md`, `CODEBASE.md`, or `CONTRIBUTING.md`, and gave decision rationale no permanent home
- **model:** kompis/qwen3.8-flash-next-unsloth-ud-q3_k_xl
- **tags:** memory, adr, docs, routing

### Added

- "Where facts belong" routing table in `.opencode/skills/memory/SKILL.md` sends each new fact to `README.md`, `CONTRIBUTING.md`, `CODEBASE.md`, `BLUEPRINT.md`, or an ADR; the nearest document wins when unsure.
- ADR support: numbered records in `docs/adr/NNNN-<slug>.md` with Context, Decision, Alternatives, and Consequences sections, an index in `docs/adr/README.md`, and a two-way supersede flow. The bar: reversing the choice later would cost real work.
- Category mapping for transient entries: `warning` for a footgun, `pattern` for a workaround, `fact` for unfinished state.

### Changed

- Memory now stores only user preferences and transient context in `docs/memory/`. Transient entries require `expires`; the `decision` category moved to ADRs.
- Load and lookup steps read `docs/adr/README.md` and grep `docs/adr/*.md`, so past decisions surface at session start and mid-session.
- The skill treats template files (`AGENTS.md`, `opencode.json`, `.opencode/**`) as read-only because `update.sh` re-downloads them on every run.
- The memory description in `README.md` now reflects the routing behavior and ADR storage.

## [v0.5.0] - 2026-12-19

- **why:** Plan-marker citations go dead when the plan is deleted, and rules 1 and 3 had no defined priority
- **model:** openrouter/z-ai/glm-5.3
- **tags:** docs, rules, references

### Added

- Rule 29 "Self-Contained References" in `.opencode/RULES.md`. Code, identifiers, and committed docs must state intent in plain language. A durable citation (issue tracker ID, ADR, changelog entry) may supplement the statement, never replace it.

### Changed

- Rule 19 "Verification Gate" now requires grepping changed files for task-local shorthand and rewriting any findings.
- Rule 20 "Workspace Hygiene & Gitignore" now requires grepping the repository for a planning artifact's markers before deleting it.
- The conflict-resolution order now ranks the whole "Workflow & Scoping" section, so rules 1 and 3 have a defined rank.

## [v0.4.2] - 2026-12-07

- **why:** The agent checked plain language only after writing; the rule now also guides how it writes
- **model:** kompis/qwen3.8-flash-next-unsloth-ud-iq3_xxs
- **tags:** docs, agent, tone

### Changed

- Added "Use clear language." to the Tone & Brevity rule in `.opencode/agents/vibe.md`
- Responses now favor plain words while writing, not only in the post-write compliance check

## [v0.4.1] - 2026-12-03

- **why:** Rule 10 requires kebab-case file names, but the verify script reference used snake_case
- **model:** kompis/qwen3.8-flash-next-iq3_s
- **tags:** docs, naming, rules

### Fixed

- Renamed the `scripts/verify_codebase_sync.sh` reference to `scripts/verify-codebase-sync.sh` in `AGENTS.md` and `.opencode/agents/vibe.md`
- Naming now matches Rule 10 and the existing kebab-case scripts in `scripts/`

## [v0.4.0] - 2026-11-12

- **why:** Agents need time-gated deadlines, and the sorting rule broke on UTF-8 locales
- **model:** kompis/qwen3.8-flash-next-iq3_s
- **tags:** skills, todo-txt, sorting, docs

### Added

- `duehr:HHMM` key in `.opencode/skills/todo-txt/SKILL.md`. It stores a 24-hour local time without a colon, and pairs with `due:` to mark a time-gated deadline.
- Rule against writing a time inside `due:`. That form is invalid todo.txt, and parsers drop the due date.

### Changed

- The `Add` operation now records `due:` for a named deadline and `duehr:` for a named hour.
- The `Filter` operation explains how to compare date and hour together for an exact overdue check.
- `README.md` lists `duehr:` among the supported `key:value` metadata.

### Fixed

- Sorting now runs `LC_ALL=C sort todo.txt -o todo.txt`. Plain `sort` follows the machine locale, so a UTF-8 locale collated `(` after digits and placed tasks without a priority above every prioritised task.

## [v0.3.2] - 2026-11-11

- **why:** `opencode.json` carried a config key that V2 does not support
- **model:** kompis/qwen3.8-flash-next-iq3_s
- **tags:** config, v2

### Fixed

- Removed the `lsp` key from `opencode.json`; OpenCode V2 has no `lsp` config option

## [v0.3.1] - 2026-11-11

- **why:** The vibe agent told the model to use a tool V2 does not provide
- **model:** openrouter/deepseek-flash-latest
- **tags:** agents, skills, v2

### Fixed

- Replaced the dead `TodoWrite` instruction in `.opencode/agents/vibe.md` with the bundled `todo-txt` skill, because V2 hides `todowrite` unless `experimental.todo` is enabled

## [v0.3.0] - 2026-11-11

- **why:** Make the bundled agents and config use native OpenCode V2 permissions
- **model:** openrouter/deepseek-flash-latest
- **tags:** agents, permissions, config, v2

### Changed

- Converted `facts`, `linux-expert`, `reflect`, and `vibe` frontmatter from the V1 `tools` map to ordered V2 `permissions` rules
- Renamed V1 actions in those agents: `bash` to `shell`, `task` to `subagent`, and `write` plus `edit` to `edit`
- Removed `temperature` and `top_p` from agent frontmatter; V2 ignores them, so they are dropped instead of moved to model variants
- Renamed `snapshot` to `snapshots` and `autoupdate` to `update` in `opencode.json`
- Reshaped the commented Playwright MCP block to `mcp.servers` with `disabled: true`
- Updated README agent blurbs to describe permissions instead of tools

## [v0.2.5] - 2026-10-16

- **why:** Remove leftover references to the retired worklog flow
- **model:** kompis/qwen3.8-flash-next-iq3_s
- **tags:** docs, rules, skills

### Changed

- Rule 25 in `.opencode/RULES.md` drops the worklog front-matter example
- Wrap-up skill in `.opencode/skills/wrap-up/SKILL.md` no longer names `docs/worklogs/` in its gitignore safety rule
- `README.md` now says the wrap-up skill writes a changelog, not a worklog

## [v0.2.4] - 2026-10-09

- **why:** Keep README user-facing and move developer docs to CONTRIBUTING.md
- **model:** kompis/qwen3.8-flash-next-iq3_s
- **tags:** docs, rules

### Added

- Rule 28 `Documentation Separation` in `.opencode/RULES.md`: `README.md` holds user docs only, `CONTRIBUTING.md` holds developer docs

### Changed

- Rule 24 now documents `scripts/` usage in `CONTRIBUTING.md` instead of `README.md`
- Rule 26 now names `README.md` (user-facing) and `CONTRIBUTING.md` (developer guides, scripts, tooling) as separate sync targets

## [v0.2.3] - 2026-09-02

- **why:** Restructure project rules for agent reliability and require explicit commit consent
- **model:** z-ai/glm-5.3-flash
- **tags:** docs, rules

### Changed

- Rewrote `.opencode/RULES.md`: merged layer, presentation, and state rules into `Layer Boundaries` and `State Ownership & Concurrency`, added `Verification Gate` and `Commit Consent`, removed `Protocol Alignment`
- Removed the Builder-to-QA handoff trigger from the wrap-up skill so commits require a direct user request

## [v0.2.2] - 2026-07-29

- **why:** Add intent-based commenting rule to project rules
- **model:** kompis/gemma-4-26b
- **tags:** docs, rules

### Added

- Rule 27 for intent-based commenting in `.opencode/RULES.md`

## [v0.2.1] - 2026-07-19

- **why:** Disable Playwright MCP server
- **model:** qwen-3.6-think-coding-mtp
- **tags:** mcp, playwright, config

### Changed

- Commented out Playwright MCP server configuration in `opencode.json`

## [v0.2.0] - 2026-07-18

- **why:** Add Playwright MCP server for browser automation
- **model:** opencode/deepseek-v4-flash-free
- **tags:** mcp, playwright, config

### Added

- Playwright MCP server configuration to `opencode.json` — enables browser automation via the `@playwright/mcp` package

### Changed

- `autoupdate` set to `false` in `opencode.json` to prevent automatic update notifications

## [v0.1.5] - 2026-07-05

- **why:** Fix documentation casing and file formatting
- **model:** qwen-3.6-think-coding
- **tags:** docs, formatting

### Fixed

- Capitalized `CODEBASE.md` in AGENTS.md synchronization protocol
- Added missing trailing newline to `.opencode/agents/vibe.md`

## [v0.1.4] - 2026-06-07

- **why:** Replace separate worklog files with standardized CHANGELOG.md entries per Keep a Changelog format
- **model:** opencode/deepseek-v4-flash
- **tags:** wrap-up, skill, changelog, documentation

### Changed

- Rewrote `.opencode/skills/wrap-up/SKILL.md` to prepend CHANGELOG.md entries instead of creating standalone worklog files in `docs/worklogs/`
- Updated execution sequence: worklog step replaced by "prepend changelog entry to CHANGELOG.md"
- Updated staging rules to include `CHANGELOG.md` in architecture files list

### Added

- `scripts/bump-version.sh` — version bumping utility supporting patch/minor/major
- `scripts/validate-changelog.sh` — validates CHANGELOG.md structure and metadata presence
- `VERSION` file — single-source version tracking
