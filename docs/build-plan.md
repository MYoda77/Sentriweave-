# Sentriweave

A pentest studio for the apps MacroStudio builds. Working title, master build plan.

MS SW 26 v0

Plan drafted 5 December 2026, renamed 18 December\
Seven phases, about 14 weeks part-time

- [SW Overview](#overview)
- [0 Foundations](#phase-0)
- [1 Static lane](#phase-1)
- [2 Findings](#phase-2)
- [3 Dynamic lane](#phase-3)
- [4 Stack packs](#phase-4)
- [5 Triage and reports](#phase-5)
- [6 Automation](#phase-6)
- [UI UI/UX direction](#ui-ux)
- [ST Full stack](#stack)

SW

Overview

## One bench for testing everything we ship

Sentriweave is a local-first studio that runs proven open-source security scanners against our own apps, merges what they find into one list, and walks each finding from discovery to a verified fix.

The name is the method: several sentries, woven into one fabric. Every MacroStudio app goes through the same bench before a release, and a release that passes carries a stamped record of what was tested and how.

The detection work stays with tools that thousands of people already maintain: Semgrep, Gitleaks, Trivy, ZAP, Nuclei and testssl.sh. What we build is the part nobody gives us for free: strict scope control, one findings model, a fix-and-retest loop, and checks written for the exact stack we use.

### Principles

- **Orchestrate, do not reinvent** Scanners do detection. Sentriweave does scope, findings, workflow and reporting. We write no exploit code.
- **Scope is enforced by the network** Active scanners can only reach hosts we have proved we own. A typo in a hostname cannot hit a stranger.
- **Local first** Everything runs on our machine in Docker. Findings about our apps never leave it unless we export them.
- **One list of findings** Six tools, one schema, no duplicates. A finding has an owner, a status and a history.
- **Scanners are untrusted code** Images pinned by digest, no secrets inside, sandboxed. Trivy's release channel was compromised in March 2026, so this is not paranoia.

### How it fits together

Web app React, served on localhost

CLI same engine, for CI

↓

API projects, scope, scans, findings, reports

↓

Scope guard every job passes through it

Job queue inside Postgres

↓

Runner one sandboxed container per scanner run

↓

#### Static lane

Semgrep CE · Gitleaks · Trivy

No network. Repo mounted read-only.

#### Dynamic lane

ZAP · Nuclei · testssl.sh

Traffic leaves only through the scope proxy, to verified hosts.

#### Stack packs

Supabase · bundle · headers

Configuration and access-control checks for our stack.

↓

Normaliser and findings store dedupe, severity, lifecycle, retest, reports

### Roadmap

| Phase | Name | What we have at the end | Estimate |
| --- | --- | --- | --- |
| 0 | [Foundations](#phase-0) | Repo, Compose stack, schema, app shell, CLAUDE.md | 1 week |
| 1 | [Scope and the static lane](#phase-1) | First real findings from our own repos, live on screen | 2 weeks |
| 2 | [Findings engine](#phase-2) | One deduplicated list with a lifecycle and scan-to-scan diff | 2 weeks |
| 3 | [Dynamic lane](#phase-3) | Signed-in scans of running apps, fenced by the scope proxy | 3 weeks |
| 4 | [Stack packs](#phase-4) | Supabase, bundle and header checks no generic scanner has | 2 weeks |
| 5 | [Triage, retest and reports](#phase-5) | Fix, retest, verify loop, AI assist, release report, hallmark | 2 weeks |
| 6 | [Automation and beyond](#phase-6) | CLI, CI gates, schedules, and the product decision | 2 weeks, then open |

Estimates assume part-time solo work with Claude Code. Phases 1 and 2 give a useful tool on their own.

### Rules of engagement

1. **Verified targets only.** Localhost and private ranges are always allowed. A public host needs proof of control (DNS TXT record or a token file) before any active scan.
2. **Client work needs written permission.** The authorisation is a record in the data model, attached to the target, with a start and end date. In the UK, testing without permission falls under the Computer Misuse Act 1990.
3. **Staging first.** Production gets the Passive profile only, unless a scan is explicitly unlocked for it.
4. **We test our app, not our host.** Before active scans against anything on a managed platform, check that provider's testing policy and stay inside it.
5. **Everything is logged.** Who scanned what, when, with which profile. The audit log cannot be edited from the app.

### Deliberately out of scope

- Custom exploit development
- Rebuilding an intercepting proxy (ZAP desktop already does it)
- Network and infrastructure pentesting
- Scanning anything we cannot prove we own
- Multi-tenant hosting, until Phase 6 says otherwise

0

Phase 0 · 1 week

## Foundations

An empty but real app. It starts with one command, has the shell, the schema and the rules in place, and is ready for the first scanner.

### Build

- **Monorepo** pnpm workspaces: `apps/web`, `apps/api`, `apps/runner`, `packages/core`, `packages/adapters`, `packages/cli`. TypeScript strict throughout.
- **Compose stack** Postgres, API, runner and web. Every port bound to 127.0.0.1 so nothing is reachable from the network.
- **Schema v1** Drizzle migrations for project, target, authorisation, scan, scan_job, raw_result, finding, occurrence and audit_event.
- **Adapter contract** One interface in `packages/core` that every scanner implements: prepare, run, parse, normalise. Adding a scanner later is one folder.
- **Design tokens and app shell** Light and dark tokens, the left rail, top bar, command palette stub and an empty Bench view.
- **CLAUDE.md** Architecture, the adapter contract, the rules of engagement and an explicit list of things the codebase must never do. Claude Code reads it on every session.
- **Practice range** A Compose profile that starts OWASP Juice Shop locally. Adapter tests run against it, never against a live app.

#### Done when

`docker compose up` serves the shell on localhost, we can create a project, migrations run cleanly, and lint, types and tests pass in CI.

#### Watch for

- The runner needs to start containers. Give it a restricted Docker socket proxy, not the raw socket.
- Settle the finding fingerprint early. Changing it later invalidates history.

[Next: Phase 1, scope and the static lane →](#phase-1)

1

Phase 1 · 2 weeks

## Scope and the static lane

First real findings from our own repositories. Static scanning comes first because it needs no network and touches nothing live, so we get value in week two with zero risk.

### Build

- **Projects and targets** A project holds repo targets (local path or git URL) and URL targets, each tagged local, staging or production.
- **Scope guard v1** One module that every job must pass. It resolves the target, checks verification and environment, and refuses anything else.
- **Ownership verification** For public hosts: a DNS TXT record or a token file under `/.well-known/`. Verified state expires and is rechecked.
- **Runner** Job lifecycle, container start with a pinned image digest, timeouts, cancel, and live log streaming to the browser.
- **Three adapters** Gitleaks for secrets in code and git history, Trivy for vulnerable dependencies and IaC, Semgrep CE for code patterns.
- **Static sandbox** Containers run with no network, a read-only repo mount, dropped capabilities and no environment secrets.
- **Raw results kept** Every scanner's native output is stored untouched, so we can re-normalise later without rescanning.

#### Done when

We point Sentriweave at one of our repos, press Scan, watch three scanners run live, and read their results in a single list within five minutes.

#### Watch for

- Rule and vulnerability databases need updating without giving scan containers network access. Fetch them in a separate, scheduled updater job.
- Gitleaks on full history can be slow on old repos. Default to history, allow a working-tree-only mode.

[Next: Phase 2, findings engine →](#phase-2)

2

Phase 2 · 2 weeks

## Findings engine

Scanner output is noise until it is one trustworthy list. This phase is the heart of the product and the reason to build Sentriweave instead of running six CLIs by hand.

### Build

- **Unified finding schema** Rule, CWE, severity, location, evidence, source scanner and fingerprint. SARIF in where a scanner offers it, native JSON otherwise.
- **Fingerprint and dedupe** The same issue found twice, or by two scanners, is one finding with several occurrences.
- **Lifecycle** New, triaged, fixing, fixed, verified. Two side exits, accepted risk and false positive, each needing a reason and an expiry date.
- **Scan-to-scan diff** Every scan reports what is new, what is still open and what has gone since the last one.
- **One severity scale** Each scanner's scale mapped to five steps, with CWE and OWASP category attached for grouping.
- **Findings view** Table with filters and grouping by rule, file or severity. Detail drawer with evidence, code frame and history.
- **Suppressions as code** Ignores live in `.sentriweave/ignore.yml` inside the scanned repo, so they are reviewed in pull requests like anything else.

#### Done when

Scanning the same repo twice creates zero duplicates, a false-positive mark survives a rescan, and fixing one issue shows up as exactly one resolved finding in the diff.

#### Watch for

- Fingerprints based on line numbers break when code moves. Use rule, file and a normalised code snippet.
- Resist adding a score or grade yet. Counts by severity are honest; a single number hides things.

[Next: Phase 3, dynamic lane →](#phase-3)

3

Phase 3 · 3 weeks

## Dynamic lane

Testing running apps, signed in, without being able to touch anything outside scope. The longest phase, because the safety rails matter more than the scanners.

### Build

- **Scope proxy** Dynamic containers have one way out: an egress proxy that only forwards to verified hosts for this scan. Everything else is dropped and logged.
- **ZAP adapter** Sentriweave generates a ZAP Automation Framework plan per scan and runs ZAP headless. React front ends are crawled with ZAP's Client Spider.
- **Signed-in scanning** Dedicated test accounts per target. Credentials encrypted at rest and injected only into the container that needs them.
- **Nuclei adapter** A curated set of template tags for misconfiguration and exposure checks, plus a folder for our own templates.
- **Transport checks** testssl.sh for TLS, plus security headers and cookie flags.
- **API seeding** Import an OpenAPI or GraphQL schema so the scanner knows the endpoints instead of guessing.
- **Throttle and kill switch** Request rate and scan window per target. One button stops every running container.

### Scan profiles

Any environment **Passive**

Crawl, passive rules, headers and TLS. Sends nothing a normal visitor would not.

Staging **Standard**

Passive plus a tuned active scan and misconfiguration templates. The nightly default.

Staging, unlocked per scan **Deep**

Wider active policy and longer crawl, run before a major release.

#### Done when

A signed-in Standard scan of a staging app completes, the proxy log shows zero out-of-scope requests, and the results land in the same list as the static findings.

#### Watch for

- Active scans write data. Point them at staging with disposable data, and never at an environment with real users.
- Authentication is where dynamic scanning usually fails. Budget a full week for it.
- Third-party hosts our app calls (payment, email) are out of scope by default and stay blocked.

[Next: Phase 4, stack packs →](#phase-4)

4

Phase 4 · 2 weeks

## Stack packs

Checks that know our stack. Generic scanners do not understand row-level security or what belongs in a client bundle. This is where Sentriweave becomes ours.

### Build

- **Supabase pack: database** Tables in exposed schemas without RLS, policies that allow every row, `SECURITY DEFINER` functions without a fixed search path. Start from Supabase's own open-source lints where they fit.
- **Supabase pack: storage and auth** Public buckets, bucket policies, and auth settings such as email confirmation, password rules and token lifetimes.
- **Access-control matrix** Two test accounts per app. For each table and endpoint, confirm account B cannot read or change account A's data. Scanners miss this bug class more than any other.
- **Bundle pack** Built front-end output checked for privileged keys, exposed source maps and leaked environment values.
- **Headers pack** Content Security Policy quality, HSTS, CORS rules, cookie flags, and preview deployments left open.
- **Pack format** A versioned folder of checks with metadata and fix guidance. New packs (our self-hosted backend, Expo mobile) are added without touching the engine.

#### Done when

A pack run lists every table with its RLS status and access-matrix result, and a misconfiguration we plant in a test project is caught.

#### Watch for

- The database checks need a read-only database role made for Sentriweave. Never the service-role key.
- Each check needs a plain-language fix, with the SQL or config change. A finding without a fix is homework.

[Next: Phase 5, triage, retest and reports →](#phase-5)

5

Phase 5 · 2 weeks

## Triage, retest and reports

Finding issues is half the work. This phase closes the loop: understand it, fix it, prove it is fixed, and hand over a report.

### Build

- **Targeted retest** Re-run only the check that raised a finding. Verified status can only be set by a passing retest, never by hand.
- **Test notebook** A manual checklist per project, drawn from the OWASP testing guide, for business logic and auth flows that tools cannot judge. Notes and evidence attach to each item.
- **AI assist, opt-in per project** Explain a finding in the context of our code, draft a fix as a diff, and argue for or against a false positive. It sees only the stored evidence, with secrets redacted before anything is sent.
- **Release report** HTML and PDF: scope, profiles run, findings by severity, accepted risks with their reasons, and what was not tested.
- **Hallmark** A release that passes its gate gets a stamped record: project, profile, environment, date. It is generated, never edited.
- **Posture view** Open findings over time and time-to-fix by severity, per project and across the studio.

#### Done when

Fix, retest, verified takes two clicks, and we can send a client a PDF report generated from a real scan without editing it.

#### Watch for

- AI assist sends code snippets off the machine. Off by default, on per project, with a visible indicator.
- A report must state its limits. A clean scan is evidence, not a guarantee.

[Next: Phase 6, automation and beyond →](#phase-6)

6

Phase 6 · 2 weeks, then open

## Automation and beyond

Security testing that depends on remembering to do it does not happen. This phase makes it automatic, then asks how far Sentriweave should go.

### Build

- **`sentriweave` CLI** The same engine without the UI. Exit code follows the gate policy, so CI can block a merge.
- **Gate policy as code**`.sentriweave/policy.yml` in each repo, for example: fail on any new high or critical finding.
- **CI recipe** Static lane on every pull request, Passive on each deploy preview, Standard nightly on staging.
- **Schedules and alerts** Recurring scans per target, with email or webhook when something new appears.
- **SARIF export** So findings can also show up in GitHub code scanning.

### Then decide how far it goes

By now we will have used Sentriweave on every app for a couple of months. That experience should make the decision: keep it a studio tool, open-source it, or turn it into a product.

A product needs four things this plan leaves out on purpose: accounts and roles, tenant isolation, mandatory and stricter ownership verification for hosted scanning, and a licence review of every bundled scanner and rule set. Semgrep's community rules carry usage terms worth reading before anything is sold.

#### Done when

A pull request with a planted secret is blocked automatically, and a nightly scan emails us a new finding without anyone opening the app.

#### Watch for

- CI gates that fail on old findings get switched off within a week. Gate on new findings only.
- A hosted scanner is an abuse magnet. That alone may argue for staying self-hosted.

[Next: UI/UX direction →](#ui-ux)

UI

UI/UX direction

## Hallmark: a calm bench instrument

Security tools tend to dress up as hacker theatre. Sentriweave should feel like a precise instrument on a workbench: quiet until something needs attention, and exact about what it is about to do.

#### Feel

- No terminal green, no skulls, no fake console output.
- Dense where we scan lists, generous where we read evidence.
- Light and dark from day one, both designed, neither inverted.
- Tokens follow the EightShapes structure used across the studio.

#### Type

- Condensed display face for headings and large numbers, like stamped plate.
- Plain humanist sans for reading.
- Monospace only for what is literally machine text: paths, requests, rule IDs, evidence.
- Tabular figures in every table.

#### Colour

Silver and graphite neutrals with one cobalt accent for interaction. Severity colours mean severity and nothing else, and always come with a shape and a word.

Paper

Ink

Cobalt

Critical

High

Medium

Low

Verified

#### Interaction rules

- Every scan button names its target and profile: "Run Standard on staging.example.dev".
- Anything active against a non-local host asks us to type the hostname first.
- A scan in progress shows its lanes as live timelines, with one visible stop button.
- Keyboard first: command palette, and J and K to move through findings.

### Five views

| View | Job | What is on it |
| --- | --- | --- |
| **Bench** | Where does this project stand? | Open findings by severity, what changed since the last scan, last run per lane, current hallmark. |
| **Scans** | What is running, what ran? | Live lane timelines, logs, the scope the run was allowed, the proxy's blocked-request count. |
| **Findings** | What do we fix next? | Filterable table, grouping, detail drawer with evidence, fix guidance, history and retest. |
| **Scope** | What are we allowed to test? | Targets, environment, verification state and expiry, authorisation records, test accounts. |
| **Reports** | What do we hand over? | Release reports, hallmarks, posture trends, exports. |

### Findings table and hallmark, sketched

**Findings · example-app** *Sample data*

| Severity | Finding | Source | Status |
| --- | --- | --- | --- |
| Critical | Privileged API key present in the client bundle | bundle pack | Fixing |
| High | Row-level security disabled on table `invoices` | supabase pack | New |
| Medium | No Content Security Policy header on app routes | zap passive | Triaged |
| Low | Dev-only dependency has a published advisory | trivy | Accepted until 1 Mar |

EA S ST k

**The hallmark.** Four punches, read left to right: project, profile passed, environment, release letter. Only a passing gate can stamp one, and it links to the exact report behind it.

### Accessibility and motion

AA contrast in both themes. Severity is never colour alone: each level has its own shape and label, as in the sketch above. Live scan updates are announced politely to screen readers, and motion is limited to progress that is actually happening.

[Next: full stack →](#stack)

ST

Full stack

## One recommendation per layer

Built in VS Code with Claude Code, on the stack the studio already knows. Plain Postgres in Docker instead of a hosted backend, because a list of our own vulnerabilities should stay on our own machine.

### Application

| Layer | Choice | Why |
| --- | --- | --- |
| Language | TypeScript, strict, everywhere | One language across web, API, runner and CLI. Shared types for the finding schema. |
| Repo | pnpm workspaces monorepo | Core, adapters and CLI are packages the apps share. |
| Web | React, Vite, TanStack Router and Query, Tailwind, Radix primitives | Familiar, fast, and accessible components without a heavy kit. |
| API | Fastify with Zod validation | Small, typed, and easy to keep bound to localhost. |
| Database | PostgreSQL with Drizzle ORM | Relational fits findings and history. Migrations in the repo. |
| Queue | pg-boss | Jobs live in the same Postgres. No Redis to run or secure. |
| Runner | Node worker driving Docker through a restricted socket proxy | One short-lived container per scanner run, pinned by image digest. |
| Live updates | Server-sent events | One-way log and status streaming is all the UI needs. |
| Reports | HTML templates rendered to PDF with headless Chromium | The report is the same markup on screen and on paper. |
| Secrets | libsodium encryption, key held outside the repo and database | Test-account credentials are the most sensitive thing Sentriweave stores. |
| Packaging | Docker Compose, ports on 127.0.0.1 | One command to start. Nothing listens on the network. |
| Tests | Vitest, Playwright, and a local Juice Shop as the practice target | Adapters are tested against a deliberately vulnerable app, never a real one. |

### Scanners

| Lane | Tool | Covers | Note |
| --- | --- | --- | --- |
| Static | Semgrep CE | Insecure code patterns | Add our own rules for studio conventions. Read the rules licence before any commercial use. |
| Static | Gitleaks | Secrets in code and git history | Custom rule for backend service keys. |
| Static | Trivy | Dependencies, containers, IaC | Pin by digest and verify. Its release channel was compromised in March 2026. |
| Dynamic | ZAP 2.17 | Crawl, passive and active web scanning | Driven by generated Automation Framework plans. Client Spider for React apps. |
| Dynamic | Nuclei 3.x | Misconfiguration and exposure templates | Curated tags only. Official templates are signed. |
| Dynamic | testssl.sh | TLS configuration | Runs in every profile. |
| Packs | Our own checks | Supabase, bundles, headers, access matrix | Configuration and policy audits, written in TypeScript. |

### Data model, first cut

| Table | Holds |
| --- | --- |
| `project` | An app we own. Settings, AI-assist opt-in, gate policy. |
| `target` | A repo or URL in a project, with environment and verification state. |
| `authorisation` | Who permitted testing of a target, the evidence, start and end dates. |
| `scan`, `scan_job` | A run and its per-scanner jobs: profile, image digest, timings, exit state. |
| `raw_result` | Each scanner's untouched output. |
| `finding`, `occurrence` | The deduplicated issue, and every time and place it was seen. |
| `note`, `evidence` | Triage comments, manual test notes, attachments. |
| `report`, `hallmark` | Generated release reports and the stamped record of a passed gate. |
| `audit_event` | Append-only log of every scan and scope change. |

### Running cost

Nothing while it runs locally: every component above is open source. The only usage-based cost is AI assist, which is off unless a project turns it on.

Exact versions get pinned in Phase 0 and recorded in the lockfile and Compose file. The scanner versions named here are what was current when this plan was drafted.

[Back to the overview →](#overview)