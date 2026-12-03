# Quicken Replacement — Product Catalog & Implementation Plan

## Context

This builds on prior research into Quicken's feature set, nine direct competitors, and modern fintech trends. The ask now is twofold: (1) reorganize the consolidated feature list into five priority tiers (Critical/Essential/High/Medium/Low) instead of MVP/Phase2/Phase3, and (2) produce a concrete implementation plan for a new C# application that can run either as a native desktop app or as a Docker container installable on TrueNAS via a pasted YAML file — with financial-calculation correctness treated as the top engineering priority, backed by intensive automated testing. Three additional research passes (TrueNAS app packaging, C#/.NET dual-deployment architecture, and financial-accuracy testing practices) directly inform the architecture and testing sections below.

---

## Part 1: Product Catalog by Priority Tier

**Critical** — the product is not viable without these; nothing ships until these work and are correct.
**Essential** — required to be taken seriously as a Quicken replacement; most switching users expect these on day one.
**High** — meaningful competitive differentiation versus Quicken and modern rivals (Monarch, Copilot, YNAB, etc.).
**Medium** — valuable, improves retention/competitiveness, but can follow after launch.
**Low** — niche, long-tail, or purely nice-to-have; backlog.

### Critical
- Secure account aggregation (primary provider + automatic failover to a second provider), read-only OAuth connections, no credential storage
- Manual accounts (cash, collectibles, private loans) rolled into net worth
- Transaction ledger: import, auto + manual categorization, rules/memorized payees, splits, tags
- Transfer handling with a net-zero invariant between linked accounts (double-entry-safe)
- Running balance tracking and statement reconciliation
- Category-based budgeting with rollover (at least one budgeting mode at launch)
- Net worth calculation (assets − liabilities) with historical trend
- Core security: encryption at rest/in transit, biometric/MFA app lock
- Runtime data-integrity self-auditing (independent balance/total recomputation with visible mismatch warnings)
- Data export (CSV/OFX/QFX) and backup/restore
- A single, heavily-tested financial-core engine shared by both deployment targets

### Essential
- Investment portfolio tracking (stocks/ETFs/mutual funds/bonds/options), cost basis, TWR/IRR performance
- Bill and subscription detection with due-date reminders
- Debt/loan tracking with amortization schedules and a payoff planner
- Property and asset tracking (home/vehicle/other) with manual valuation
- Custom reports: spending, income/expense, cash flow, net worth, investment performance
- Tax schedule reports (Schedule A/B/D equivalents) and TurboTax-compatible export
- Savings goals
- Projected cash flow (12-month forward balance projection)
- Free multi-user household sharing (no per-seat charge)
- Credit score monitoring via a licensed data partner (not ad/lead-gen monetized)

### High
- Dual-mode budgeting: strict zero-based *and* automated spending-plan, user-selectable
- Conversational AI assistant answering questions grounded in the user's own linked data, with a published no-retention/no-third-party-training policy
- Multi-aggregator reliability marketed explicitly as a trust/reliability feature
- Native crypto tracking (wallets, exchanges, DeFi)
- Role-based shared-household permissions (view-only, category-limited, advisor access)
- AI-assisted transaction cleanup and anomaly/duplicate-charge detection
- Multi-currency account support

### Medium
- Calendar-based long-horizon balance forecasting (10–60 years)
- Retirement planner with Monte Carlo scenario modeling
- Lifetime/goal planning (college costs, large purchases)
- Bill-pay integration (pay bills directly from the app)
- Automated home-value estimate integration
- Teen/kid sub-accounts (allowance, parent-approved spending)
- Selectable AI assistant tone/personality
- Quarterly tax planner

### Low
- Bill-negotiation / cancel-for-you concierge (success-fee revenue add-on)
- Alternative investments tracking (VC, PE, employee stock options)
- Business/self-employed tools (invoicing, mileage tracking, Schedule C/E/F)
- Receipt scanning/OCR
- User-facing API/webhooks for automation (Zapier-style, spreadsheets)
- Rental property management tools

---

## Part 2: Technical Architecture

### Solution structure

| Project | Responsibility |
|---|---|
| `QFin.Core` | Domain model + financial calculation engine: `Money`/`Currency` value type, transaction/account/budget/investment logic, centralized rounding policy, split-allocation logic, data-integrity self-auditing service. The most heavily tested layer in the solution. |
| `QFin.Data` | EF Core `DbContext` shared across targets; two separate migrations projects — SQLite (desktop) and Npgsql/PostgreSQL (server/Docker) — against the same model; repository pattern. |
| `QFin.Shared` | Razor Class Library containing all UI components/pages, shared between the Blazor Web App and the desktop shell. |
| `QFin.Web` | ASP.NET Core Blazor Web App host, Interactive Server render mode, ASP.NET Core Identity auth, Docker entry point, backed by PostgreSQL. |
| `QFin.Desktop` | .NET MAUI Blazor Hybrid host (Windows + Mac Catalyst) wrapping `QFin.Shared`, backed by local SQLite — no network required. |
| `QFin.Aggregation` | Bank-data aggregation abstraction (`IAggregatorProvider`) with a primary provider (e.g., Plaid) and automatic failover to a secondary (e.g., MX or Finicity). |
| `QFin.Tests` | xUnit + FsCheck + Verify + Stryker.NET configuration, concentrated on `QFin.Core`. |

This mirrors Microsoft's own `maui-blazor-web` template pattern (shared Razor UI consumed by both a Blazor Web App and a MAUI Blazor Hybrid shell) rather than building two separate UIs. Linux desktop users are served by the web/Docker build rather than a native Linux desktop binary — MAUI does not cover Linux desktop today.

### Deployment

**Desktop**: MAUI Blazor Hybrid app (Windows installer + Mac Catalyst package), single-user, local SQLite database, no server dependency.

**Docker / TrueNAS**: `QFin.Web` plus a PostgreSQL sidecar container, shipped as a single `docker-compose.yaml` designed for TrueNAS's **Install via YAML** flow (Apps → Discover → Install via YAML), per the TrueNAS packaging research:
- Plain Compose Spec syntax (top-level `services:`, no `version:` key), pinned image tags (no `:latest`) so updates are a deliberate tag edit + restart, since YAML-installed apps get no automatic update detection.
- `user: "568:568"` by default to match TrueNAS's "apps" UID/GID convention, with an entrypoint that starts as root, `chown`s the bind-mounted data directory to the target UID/GID, then drops to the unprivileged user before launching — removes the single most common TrueNAS support failure (permission-denied on bind-mounted storage).
- Bind mounts (`/mnt/<pool>/.../qfin-data:/data`) rather than top-level named Docker volumes, so data stays visible to TrueNAS's dataset/snapshot tooling. README documents the one-time pre-install step of creating that dataset.
- `healthcheck:` and `deploy.resources.limits.{cpus,memory}` set to sane defaults (works without Swarm mode under TrueNAS's compose engine).
- README explicitly states the version requirement (TrueNAS 24.10 "Electric Eel" or later — the Docker-based Apps backend) and gives the literal `http://<truenas-host>:<port>` URL, since YAML installs don't get a generated "Open Web UI" button.
- Stretch goal (Low tier / Phase 5): submit to `github.com/truenas/apps` (community train) for a native catalog listing with a guided install form, once the product has stabilized.

### Testing strategy for financial accuracy

This is the non-negotiable core of the plan, directly informed by the financial-testing research:

- **Money type**: an immutable `Money` struct (`decimal` amount + ISO 4217 `Currency`), either via the NodaMoney package or hand-rolled to the same contract. Arithmetic between mismatched currencies throws rather than silently coercing. No raw `decimal`/`double` money fields anywhere in the domain model.
- **Rounding**: centralized behind a single injectable `IRoundingPolicy`, applied exactly once at the persistence/display boundary — never mid-calculation. N-way splits (transaction splits, bill divisions) use the largest-remainder allocation method so `sum(parts) == original total` always holds exactly.
- **Unit tests** (xUnit, data-driven `[Theory]`/`[MemberData]`): a mandatory edge-case matrix per calculation module — zero/negative amounts, currency minor-unit boundary (`.xx5`) values, leap years, day-count convention edge cases for amortization, duplicate-import idempotency.
- **Property-based tests** (FsCheck, run on every PR with a logged seed): split-sum invariant, running-balance invariant, double-entry net-zero invariant, currency round-trip tolerance.
- **Approval/golden-master tests** (Verify.Xunit): amortization schedules, tax reports, and net-worth/account statements verified against committed fixtures, each hand-checked once against an external reference (e.g., a published amortization table) before being accepted as a baseline.
- **Mutation testing** (Stryker.NET), scoped to `QFin.Core`'s money/ledger/calculation namespaces only, with a high `break` threshold (~80%), run as a required but path-filtered CI check — validates the test suite actually catches injected bugs, not just executes lines.
- **Runtime self-auditing**: a background/on-demand integrity-check service that independently recomputes account balances, budget totals, and net worth from underlying transactions and raises a visible warning on mismatch, plus a user-facing "Verify data integrity" diagnostic screen — catches data corruption that pure-function unit tests cannot.
- **CI gating**: a modest coverage floor solution-wide (~75–80%), with a materially stricter coverage (90%+) and mutation-score gate scoped specifically to `QFin.Core`; any approval-test (`Verify`) mismatch blocks merge pending explicit human review of the diff.

---

## Part 3: Phased Delivery Plan

- **M0 — Foundation**: solution skeleton (all seven projects), `Money`/`Currency` type, rounding policy, EF Core model with both migration providers, FsCheck/Verify/Stryker wired into CI, aggregator abstraction interface — no UI yet. Exit criteria: 90%+ coverage and a passing mutation gate on `QFin.Core` before any screen is built.
- **M1 — Critical tier**: all Critical-tier features above, with both deployment shells standing end-to-end (Blazor Web App in Docker against Postgres; MAUI Blazor Hybrid against local SQLite), sharing `QFin.Shared`.
- **M2 — Essential tier**: investments, debt/loan planning, reporting, tax export, household sharing, credit monitoring.
- **M3 — High tier**: AI assistant, dual-mode budgeting, multi-aggregator failover as a marketed feature, crypto tracking, role-based permissions.
- **M4 — Medium tier**: long-horizon forecasting, retirement planner, teen accounts, bill pay, home-value integration.
- **M5 — Low tier / backlog**: bill-negotiation concierge, business/self-employed tools, receipt OCR, public API, TrueNAS catalog submission.

## Open Questions to Confirm Before/During M0

1. Aggregation vendor choice and budget — Plaid, MX, and Finicity all charge per-connection; this needs a cost decision before `QFin.Aggregation` work starts (out of scope for this technical plan, but blocking).
2. Bundle PostgreSQL as a sidecar in the shipped compose file (simpler for TrueNAS users) versus requiring an external database the user provides — plan assumes bundling.
3. AI assistant: integrate a third-party LLM API with strict no-retention data handling (recommended) versus building/hosting a custom model — plan assumes API integration.
4. Desktop platform priority — Windows + Mac via MAUI, with Linux users served by the Docker/web build instead — confirm this is acceptable rather than requiring a native Linux desktop binary.

## Verification

Each milestone's exit criteria above is the verification checkpoint for that phase. End-to-end smoke test for the architecture itself (before feature work begins): build and run the desktop shell locally, run `docker compose up` against the shipped TrueNAS YAML, and confirm both can create an account, import transactions, generate a net-worth report, and pass the data-integrity diagnostic — proving the shared-core/dual-shell architecture actually works before investing in the full feature set.
