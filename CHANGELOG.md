# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.2] - 2026-11-30

### Maintenance
- Fixed the two moderate advisories carried over from 0.4.1 via `npm audit fix`: `hono` (bumped transitively 4.13.13 → 4.13.23) and `@hono/node-server` (2.1.4 → 2.1.11), resolving GHSA-qv5m-9pm6-hqp3, GHSA-jpvv-r467-5p4w, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6, GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v. `npm audit` is now clean (0 vulnerabilities).
- Absorbed Dependabot PRs #22 (`hono` 4.13.13 → 4.13.21), #23 (`@hono/node-server` 2.1.4 → 2.1.11), and #24 (`@types/node` 26.6.6 → 26.6.11, `vitest` 5.1.1 → 5.1.2) via the fixes above; all three PRs will auto-close.
- Fixed a critical and a high transitive advisory via `npm audit fix`: `cross-spawn` (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f) and `ws` (GHSA-37g9-w4hg-h9qr, memory exhaustion DoS via unbounded pong responses), both pulled in transitively via `@kubernetes/client-node`. `npm audit` is clean (0 vulnerabilities). No patch/minor bumps were available (`npm outdated` empty); no open Dependabot PRs; GitHub Actions pins already current.
- Routine weekly maintenance: `npm audit` (both `--omit=dev --audit-level=moderate` and `--audit-level=high`) is clean (0 vulnerabilities, no fix needed). Bumped `@types/node` 26.6.11 → 26.6.12 and `tsx` 4.23.15 → 4.23.16 (patch, within existing ranges). No open Dependabot PRs; GitHub Actions pins (`actions/checkout@v7`, `actions/setup-node@v7`) already current.
- Routine weekly maintenance: `npm audit` (both `--omit=dev --audit-level=moderate` and `--audit-level=high`) is clean (0 vulnerabilities, no fix needed). Bumped `@kubernetes/client-node` 2.0.2 → 2.0.3, `@modelcontextprotocol/sdk` 1.32.2 → 1.32.3, and `typescript` 7.0.2 → 7.1.2 (patch, within existing ranges). Absorbed Dependabot PR #25 (`@kubernetes/client-node` 2.0.2 → 2.0.3) via the same bump; it will auto-close. GitHub Actions pins (`actions/checkout@v7`, `actions/setup-node@v7`, `codeql-action@v4`, `gitleaks-action@v3`, `action-gh-release@v3`) already current.

## [0.4.1] - 2026-11-23

### Maintenance
- Bumped `vitest` from 5.1.0 to 5.1.1 (patch, within existing `^5.1.0` range) as part of routine dependency maintenance.
- `npm audit` shows 2 moderate advisories (`@hono/node-server`, `hono` — transitive dev/build tooling) with no high/critical severity; left unaddressed since no high/critical fix is required.

## [0.4.0] - 2026-11-11

### Security
- Strict mode (`*_REQUIRE_HUMAN_APPROVAL`) now refuses an action whose target's version cannot be read (it used to proceed unpinned), and the approval prompt no longer calls reversible changes (moves, config changes) irreversible.
- **Approval prompts are fully reviewable.** Arguments are shown in full up to 16 000 characters (previously cut at 1500, so a padded prefix could hide the tail of a long statement); a longer action is refused instead of approved blind. Secret redaction in prompts matches whole words (`bypass`/`tokenizer` are no longer shown as `[redacted]`).
- laya-guard now receives the secret-redacted arguments (`canonicalArgs`) instead of `JSON.stringify(args)`, so credentials in tool arguments no longer reach the guard prompt, the guard daemon, or its log.
- **Approval no longer fails open on timeout.** The human-approval prompt used the MCP SDK's default
  60 s request timeout, and a timeout fell through to "approved" (the `PERCONA_ALLOW_*` gate had already
  passed). A prompt nobody answered therefore auto-approved a destructive operation. A timeout is now a
  refusal, and the wait defaults to 5 minutes.

### Added
- **Approvals are bound to the exact action.** The prompt shows the tool, the full (secret-redacted)
  arguments and a fingerprint; every approval and refusal is written to the audit log as
  `"audit":"approval"` with the fingerprint, resource version and `approvedBy` (`human` / `flag-only`).
- **Approvals are bound to the target's version.** `restore_cluster`, `promote_standby`, `upgrade_cluster`,
  `delete_cluster` and `delete_backup` read a version token (the object's `uid` plus a hash of its `spec`)
  before the prompt and again after the human answers, and refuse if it changed. `delete_cluster` and
  `delete_backup` also pass the approved `uid` as a delete precondition.
- `PERCONA_REQUIRE_HUMAN_APPROVAL=true` — refuse destructive ops when the client cannot elicit.
- `delete_cluster` asks the human to type the cluster name.

Tracking issue: https://github.com/dockndevai/mcp-core/issues/1

## [0.3.5] - 2026-11-09

### Changed
- Routine weekly dependency maintenance: `npm audit --audit-level=high` reported 0 high/critical advisories. Took safe in-range bumps for `@kubernetes/client-node` (2.0.1 → 2.0.2, patch) and `vitest` (5.0.5 → 5.1.0, minor, dev-only); no direct dependency crossed a major version boundary. `npm audit` reports 0 vulnerabilities. No behavior change.

## [0.3.4] - 2026-11-02

### Changed
- Routine dependency maintenance: `npm audit --audit-level=high` reported 0 advisories (no high/critical findings). Took in-range patch bump for `@types/node` (26.6.5 → 26.6.6). `npm audit` reports 0 vulnerabilities. No behavior change.

## [0.3.3] - 2026-10-26

### Changed
- Dependency/security maintenance: `npm audit fix` cleared 3 advisories (2 high: `body-parser` DoS via trailing bytes after a compressed body — GHSA-27r3-jxmh-p828; `undici` EventSource/SRI/content-encoding advisories — GHSA-4qv8-2p9j-2685, GHSA-f72v-6w45-q472, GHSA-xjj6-f33q-929c; 1 moderate: `fast-uri` scheme/host confusion — GHSA-w74x-v6f9-j3xg, GHSA-xhq7-xmqj-769h, GHSA-wjr9-j795-jxcr, GHSA-333x-w4r6-6crp). In-range patch bumps: `@kubernetes/client-node` 2.0.0 → 2.0.1, `@modelcontextprotocol/sdk` 1.32.1 → 1.32.2. `npm audit` reports 0 vulnerabilities. No behavior change.

## [0.3.2] - 2026-10-19

### Changed
- Routine weekly dependency maintenance: `npm audit --audit-level=high` reported 0 advisories (no high/critical findings). Took safe in-range patch bumps for `vitest` (5.0.3 → 5.0.5) and `zod` (4.6.6 → 4.6.7); no direct dependency crossed a major version boundary. `npm audit` reports 0 vulnerabilities after the bumps.

## [0.3.1] - 2026-10-12

### Security
- `npm audit fix`: resolves a high-severity `@modelcontextprotocol/sdk` advisory (OAuth client could send credentials to an attacker-chosen authorization server) plus transitive moderate/high/critical advisories in `hono`, `ip-address`, `proxy-addr`, and `source-map-js`. `npm audit` reports 0 vulnerabilities.

### Changed
- Take in-range patch/minor bumps: `@types/node`, `tsx`, `vitest`, `zod`. No API or behavior changes; typecheck, build, and test suite pass.

## [0.3.0] - 2026-09-29

### Added
- **Optional AI risk guard (laya-guard).** Mutating tools can consult a local [laya-guard](https://github.com/dockndevai/laya-guard) daemon that classifies each operation allow / confirm / block before it runs. Runs after the deterministic policy gates and can only *tighten*, never grant; fails closed. Off by default (`PERCONA_GUARD_MODE=monitor|enforce`).

## [0.2.3] - 2026-09-12

### Changed
- Bump `@kubernetes/client-node` 1→2 (the last open Dependabot update). Build, tests, and `npm audit` (0 vulns) green.

## [0.2.2] - 2026-09-12

### Changed
- Bring dependencies and CI to current majors: `zod` ^4, TypeScript ^7, `@types/node` ^26, `tsx` ^4.23, and GitHub Actions (checkout v7, setup-node v7, action-gh-release v3, gitleaks v3, codeql-action v4). Clears the open Dependabot updates; `npm audit` reports 0 vulnerabilities.

## [0.2.1] - 2026-09-10

### Documentation
- Document the interactive-confirmation (MCP elicitation) behaviour in the safe-by-default section.

## [0.2.0] - 2026-09-10

### Added
- **Human-in-the-loop confirmation for destructive actions**, via MCP [elicitation](https://modelcontextprotocol.io/specification/draft/client/elicitation). When the connected client supports elicitation, `delete_cluster`, `delete_backup`, `restore_cluster`, `upgrade_cluster`, and `promote_standby` now pause and ask the **human** to approve the exact action before it runs — a model can echo a confirmation string, but it cannot approve a prompt shown to the user. Clients that don't advertise elicitation fall back to the existing `*_ALLOW_*` flag gate, so enabling this is never *more* permissive than before.

## [0.1.2] - 2026-09-09

### Changed
- Require **Node 22** (previously Node 20); the updated dependency tree needs Node ≥ 22.19. CI and release workflows, the Dockerfile base image, and `engines` were updated.
- Bump the test runner `vitest` to ^5.0.0.

### Security
- Refresh the dependency tree so `npm audit` reports **0 vulnerabilities**.

## [0.1.1] - 2026-08-30

### Changed
- Bump `@modelcontextprotocol/sdk` to ^1.30.0 to clear known dependency advisories flagged by supply-chain scanners.

## [0.1.0]

### Added
- Initial release: a safe-by-default MCP server for the Percona Operator for
  PostgreSQL. 20 tools across read/read-write/admin covering cluster discovery
  and status, PgBouncer connection pooling, PostgreSQL tuning, scaling,
  pause/resume, built-in extensions, on-demand backups, restore/PITR, standby
  promotion, major-version upgrades, and deletes.
- Security model: access modes, namespace/cluster allowlists, protected
  clusters, restore/upgrade/delete opt-ins, typed confirmation for high-impact
  operations, dry-run, and JSON audit logging.
- MCP tool annotations derived from each tool's access capability, with a test
  keeping them consistent.
