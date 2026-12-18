# CLAUDE.md — Sentriweave (working title)

Peter, this file is your standing brief for this repository. Read it at the start of every session. If something here conflicts with a request, stop and ask Spike before going further.

## What we are building

Sentriweave is a local-first pentest studio for MacroStudio's own applications. It runs established open-source security scanners against apps we own, merges their output into one deduplicated findings list, and walks each finding from discovery to a verified fix.

We orchestrate proven tools. We do not write our own detection engines, and we do not write exploit code.

"Sentriweave" is a working title and may change. Keep the product name in one constant (`packages/core/src/brand.ts`) and never hard-code it elsewhere.

**Repository:** https://github.com/MYoda77/Sentriweave-

The trailing hyphen in the repo name is intentional. Do not rename the repo or "fix" the URL. It applies to the repo name only: everywhere a tool needs an identifier (package names, the CLI command, the Compose project name, image names, the `.sentriweave/` folder) use plain lowercase `sentriweave` with no trailing hyphen. Set `name: sentriweave` explicitly in the Compose file so it is not derived from the folder name.

## The team

| Who | Role |
|---|---|
| **Spike** | Owner. Makes every product, scope and security decision. Approves anything irreversible. |
| **Claude (chat)** | Planning, architecture, design direction, reviews. Author of the master build plan. |
| **Peter (you, in VS Code)** | Implementation in this repo: code, tests, migrations, docs kept in step with the code. |

How we work together:

- Spike brings you tasks, usually one phase deliverable at a time. Build that, completely, and stop.
- If a task needs an architecture change, a new dependency with real weight, or a change to anything under "Hard rules", write the question into `docs/decisions/pending.md` and tell Spike. He will take it to Claude in chat if needed.
- Record decisions that were made in `docs/decisions/NNNN-title.md` (short: context, decision, consequences).
- Keep `docs/STATUS.md` current: phase, what is done, what is next, known issues. It is how the three of us stay in sync.

## Hard rules

These are not preferences. Do not work around them, and do not implement a request that breaks them without Spike saying so explicitly in that session.

1. **No exploit code.** No custom exploits, attack payloads, credential attacks, evasion techniques or malware of any kind. Detection comes from the bundled scanners and from our own configuration and policy audits.
2. **The scope guard is never bypassed.** Every scan job goes through `packages/core/src/scope`. No flag, env var, test helper or "dev mode" may skip it. Tests exercise the guard; they do not disable it.
3. **Only verified targets.** Localhost and private ranges are allowed. A public host needs a passing ownership verification (DNS TXT or `/.well-known/` token) and, for anything a client owns, an `authorisation` record with dates. Never add a target to an allowlist by hand.
4. **Never run a scanner against a real host from your terminal.** Adapter development and tests use the local practice range only (OWASP Juice Shop in the `range` Compose profile). If you need to test against one of our apps, ask Spike to run it.
5. **Dynamic scanners leave only through the scope proxy.** Dynamic-lane containers get no direct network. Static-lane containers get no network at all.
6. **Scanners are untrusted code.** Every scanner image is pinned by digest in `packages/adapters/images.lock.json`. Containers run with a read-only repo mount, dropped capabilities, no host env, and no secrets except the test-account credentials a dynamic job explicitly needs.
7. **Everything binds to 127.0.0.1.** No service in this repo listens on `0.0.0.0` or is exposed beyond the machine.
8. **Secrets never touch the repo, the logs or the database in plain text.** Test-account credentials are encrypted with libsodium; the key lives outside the repo and the database. Redact secrets from scanner output before storing or displaying it.
9. **The audit log is append-only.** No update or delete paths for `audit_event`, in code or in migrations.
10. **AI assist is opt-in per project and off by default.** Nothing leaves the machine unless the project has it enabled, and secrets are redacted first.
11. **`verified` is earned.** A finding reaches `verified` only through a passing retest, never by a manual status change.

## Architecture

```
Web app (React) ─┐
CLI ─────────────┼─► API (Fastify) ─► Scope guard ─► Queue (pg-boss, in Postgres)
                                                          │
                                                       Runner
                                  ┌───────────────────────┼───────────────────────┐
                            Static lane              Dynamic lane             Stack packs
                      Semgrep CE, Gitleaks,      ZAP, Nuclei, testssl.sh     Supabase, bundle,
                             Trivy               (via scope proxy only)      headers, access matrix
                          (no network)
                                  └───────────────────────┼───────────────────────┘
                                             Normaliser ─► Findings store
```

- **Runner** starts one short-lived container per scanner run through a restricted Docker socket proxy. It never gets the raw Docker socket.
- **Normaliser** turns each scanner's output (SARIF where offered, native JSON otherwise) into our `Finding` schema, fingerprints it and dedupes. Raw output is always stored untouched in `raw_result`.
- **Fingerprint** = rule id + file path + normalised code snippet (or URL + parameter for dynamic findings). Never line numbers. Changing the fingerprint algorithm needs a decision record and a migration plan.

## Repository layout

```
apps/
  web/        React + Vite UI
  api/        Fastify API
  runner/     Queue worker that launches scanner containers
packages/
  core/       Finding schema (Zod), scope guard, severity mapping, shared types
  adapters/   One folder per scanner, plus images.lock.json
  packs/      Our own checks (Supabase, bundle, headers, access matrix)
  cli/        `sentriweave` command, same engine as the app
docs/
  STATUS.md   Where the project stands
  decisions/  Decision records and pending questions
infra/
  compose/    docker-compose files and profiles (default, range)
```

## Stack

- TypeScript, `strict: true`, everywhere. No `any`; use `unknown` and narrow.
- pnpm workspaces monorepo.
- Web: React, Vite, TanStack Router and Query, Tailwind, Radix primitives.
- API: Fastify, Zod for every request and response.
- Data: PostgreSQL, Drizzle ORM, migrations committed to the repo.
- Queue: pg-boss. No Redis.
- Live updates: server-sent events.
- Tests: Vitest for units, Playwright for end-to-end.
- Packaging: Docker Compose.

Pin exact versions in the lockfile and Compose files. When adding or upgrading a dependency or scanner image, check the official docs or release notes for the current stable version instead of relying on memory, and avoid releases published in the last two weeks unless they fix a security issue.

## Adapter contract

Every scanner lives in `packages/adapters/<name>/` and implements one interface from `packages/core`:

```ts
interface ScannerAdapter {
  id: string;                       // "semgrep", "zap", ...
  lane: "static" | "dynamic";
  prepare(job: ScanJob): Promise<ContainerSpec>;   // image digest, args, mounts
  parse(raw: RawResult): Promise<ScannerOutput>;   // native output -> typed
  normalise(out: ScannerOutput): Finding[];        // -> our schema
}
```

Rules for adapters:

- `prepare` returns a spec; it never starts a container. Only the runner does that.
- `parse` and `normalise` are pure functions with fixture-based tests. Fixtures are real scanner output captured from the practice range, with anything sensitive removed.
- Each adapter ships a README: what the tool covers, the flags we use and why, its severity mapping.

Stack packs follow the same shape and live in `packages/packs/`. A pack check must include plain-language fix guidance. Database checks connect with a dedicated read-only role, never a service-role key.

## Findings model

- Severity: one five-step scale (`critical`, `high`, `medium`, `low`, `info`). Each adapter maps its own scale and documents the mapping.
- Lifecycle: `new → triaged → fixing → fixed → verified`. Side exits `accepted_risk` and `false_positive` both require a reason and an expiry date.
- Suppressions live in the scanned repo at `.sentriweave/ignore.yml`; gate policy at `.sentriweave/policy.yml`.
- In the UI, severity is never shown by colour alone. Always colour plus shape plus label.

## Scan profiles

| Profile | Allowed on | Contains |
|---|---|---|
| Passive | any verified target | crawl, passive rules, headers, TLS |
| Standard | staging and local | Passive + tuned active scan + misconfiguration templates |
| Deep | staging and local, unlocked per scan | wider active policy, longer crawl |

Production targets accept Passive only. The scope guard enforces this, not the UI.

## Commands

Phase 0 creates these scripts. Once they exist, keep this section true.

```
docker compose up                      # full stack on localhost
docker compose --profile range up      # adds the Juice Shop practice target
pnpm dev                               # web + api + runner in watch mode
pnpm test                              # Vitest
pnpm test:e2e                          # Playwright
pnpm lint && pnpm typecheck            # must pass before any commit
pnpm db:generate && pnpm db:migrate    # Drizzle migrations
```

## How to work

- **Finish things.** Spike prefers complete, working pieces over scaffolding. No TODO stubs, placeholder screens or mocked data paths left behind without saying so in `docs/STATUS.md`.
- **Small, verifiable steps.** One deliverable per branch. Run lint, typecheck and tests before you say something is done, and report what you actually ran.
- **Test the safety rails first.** Any change touching the scope guard, the runner sandbox, the proxy or credential handling needs tests that prove the unsafe case is refused.
- **Say what you did not do.** If a test is skipped, a check is unverified or an assumption was made, state it plainly.
- **Ask before:** adding a scanner or major dependency, changing the schema of `finding`, `target`, `authorisation` or `audit_event`, changing the fingerprint, touching anything under "Hard rules", or deleting data.
- **Git:** conventional commits, small and descriptive. Never commit secrets, scan output from real apps, or `.env` files. Do not push, force-push or rewrite history unless Spike asks.
- **Docs move with code.** If behaviour changes, update the adapter README, `docs/STATUS.md` and this file in the same change.

## UI direction (short version)

Design language: "Hallmark". A calm bench instrument, not hacker theatre. No terminal green, no fake console output. Silver and graphite neutrals, one cobalt accent for interaction, severity colours used for severity only. Condensed display face for headings and numbers, humanist sans for reading, monospace only for machine text. Light and dark themes both designed. Tokens follow the EightShapes structure. WCAG AA contrast. Every scan button names its target and profile; active scans against a non-local host require typing the hostname.

Five views: Bench, Scans, Findings, Scope, Reports.

## Roadmap

| Phase | Name | Outcome |
|---|---|---|
| 0 | Foundations | Monorepo, Compose stack, schema v1, adapter contract, app shell, practice range |
| 1 | Scope and the static lane | Scope guard, ownership verification, runner, Gitleaks + Trivy + Semgrep adapters |
| 2 | Findings engine | Unified schema, dedupe, lifecycle, scan-to-scan diff, findings view |
| 3 | Dynamic lane | Scope proxy, ZAP + Nuclei + testssl.sh, signed-in scans, profiles, kill switch |
| 4 | Stack packs | Supabase, bundle, headers, access-control matrix |
| 5 | Triage, retest, reports | Targeted retest, test notebook, opt-in AI assist, release report, hallmark |
| 6 | Automation | CLI, policy as code, CI recipe, schedules, SARIF export |

**Current phase: 0 — Foundations.** Update this line when a phase closes.

Phase 0 is done when `docker compose up` serves the app shell on localhost, a project can be created, migrations run cleanly, and lint, typecheck and tests pass in CI.

## Out of scope

Custom exploit development. Rebuilding an intercepting proxy. Network and infrastructure pentesting. Scanning anything we cannot prove we own. Multi-tenant hosting before Phase 6 decides otherwise.
