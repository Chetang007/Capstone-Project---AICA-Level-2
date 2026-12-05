# OpenTally

**© 2026 CA Chetan Gupta. All rights reserved.** Proprietary: no one may copy or use it for any
purpose without written permission ([LICENSE](LICENSE), [NOTICE](NOTICE.md)).

An independent accounting and inventory application for Indian businesses, built to
reproduce the **observable workflows** of TallyPrime: company masters, double-entry vouchers,
inventory movements, GST computation and the report set a small business runs on.

> **Status: early, working shell.** The repository contains the accounting **domain core** (money,
> posting rules, invariants), its report engine, the SQLite **store** (company folders, migrations,
> seeded groups, masters, vouchers with per-FY numbering, alter/reverse, append-only audit log,
> bill-wise allocations), a read-only Tally XML preview/reconcile, an Electron + React desktop shell,
> and an optional AI agent harness (BYOK model or MCP tools) that executes the same action registry.
> TallyPrime parity is still unverified — see `docs/FEATURE_INVENTORY.md`; nothing outside its notes
> is claimed.

Not affiliated with Tally Solutions Pvt. Ltd. No Tally source, assets or proprietary data formats
are used. Interoperability is through Tally's public XML/HTTP integration surface.

## What works today

| Area | State |
|---|---|
| Integer-paise money, GST rate maths, Indian digit grouping, lossless allocation | implemented, tested |
| Voucher validation: balance, period, ledger/stock references, both-sides guard | implemented, tested |
| Reports served from the store with validated periods: Trial Balance, Balance Sheet, P&L, Day Book, Ledger, Stock Summary (moving average), Bills Receivable/Payable with ageing | implemented, tested; six report screens in the shell |
| SQLite store: migrations, company folders, 28 seeded groups, masters, append-only audit log | implemented, tested |
| Vouchers: 9 types, per-type/FY numbering, single posting path, alter revisions, reversals | implemented, tested |
| Bill-wise tracking: per-ledger flag, NEW/AGAINST_REF/ADVANCE/ON_ACCOUNT/OPENING allocations, due dates, outstanding + ageing | implemented, tested (store, registry, assistant) |
| Desktop UI (Electron + React): Gateway, Chart of Accounts, report screens, company create/open, reconcile panel | implemented, smoke/journey-tested |
| AI agent harness: BYOK (OpenAI-/Anthropic-compatible) with model discovery + ping, MCP stdio/HTTP tools, deterministic offline planner, greyed chat button until connected | implemented, tested at the seams |
| Tally XML import/export | read-only preview (single file, several files or a directory), read-only reconcile against an open company, fuzz/limit-tested parser; import writes not built |
| GST returns, payroll, banking, cost centres, budgets, multi-currency | **not built** (inventoried) |

## Prerequisites

- Node.js >= 22.19 (developed on 24.19.0) and npm 11+

## Setup, test, typecheck

```sh
npm ci          # install exactly what package-lock.json pins
npm test        # vitest: domain core and report tests
npm run typecheck   # tsc --noEmit
npm run tally:preview -- "C:/path/to/tally-export.xml"   # read-only dry run of a Tally XML export
npm run tally:preview -- --json "C:/path/to/export.xml" # same summary as JSON for scripts
npm run tally:preview -- --json "C:/exports"           # batch: every top-level *.xml, totals, duplicates
npm run desktop:start   # build the Electron shell and open it
npm run desktop:smoke   # headless launch check: store + window, exit 0/1
npm run desktop:screenshot   # render the shell and save Target/screenshots/shell.png
npm run desktop:journey      # separate harness bundle: temp company + ledgers + stock item + voucher, then assert
                             # Gateway, Chart of Accounts, Day Book, Balance Sheet, P&L, Stock Summary and Trial Balance,
                             # plus Alt+F/Alt+C/Alt+F3 and the greyed AI gate (screenshot per screen); not in dist/
```

The AI chat button stays disabled until a provider is tested and a model answers a live ping (navbar
**AI: Setup**). API keys are kept in the main process and encrypted with Electron `safeStorage` where
available; without a keystore they are held in memory only and the UI says so. With no model or no
network the chat falls back to a deterministic planner over the same registry actions.

In the unpackaged dev app, copy `.env.example` to `.env` and set `AI_BaseURL` and `AI_APIKey`; **AI:
Setup** then works with the key field left blank. The live provider test is opt-in (it sends real
requests):

```powershell
$env:OPENTALLY_LIVE_AI="1"; $env:OPENTALLY_LIVE_MODEL="<model id>"; npx vitest run apps/desktop/test/agent-live.test.ts
```

## Repository layout

```
packages/core        domain types, money, posting rules, report engine
packages/store       SQLite schema + migrations, company lifecycle, masters, vouchers, reports, audit log
packages/tally-xml   limited XML parser + read-only Tally dry-run summary
apps/desktop         Electron shell, sandboxed IPC and typed action registry; React shell screen
tools/cli            headless commands: tally:preview dry run / batch
packages/store/migrations   0001..0004, applied in order with PRAGMA user_version
docs/                reconnaissance, feature inventory, architecture, data model, plan, tier matrix, research prompts
.agents/             operating standard, skills, gate (project-preset)
```

The journey harness builds to `apps/desktop/harness/` (gitignored), not into `dist/`.

## Documentation

| File | Contents |
|---|---|
| `docs/RECONNAISSANCE.md` | everything verified about the installed TallyPrime target |
| `docs/FEATURE_INVENTORY.md` | 76-row target feature matrix with honest status |
| `docs/TALLY_TIERS.md` | Free/Edu/Enterprise + add-on mapping, offline alternatives, gaps |
| `docs/presentation/OpenTally-Overview.pptx` | project overview and annotated how-to |
| `docs/screenshots/` | annotated screenshots of the app (fictional data) |
| `docs/RESEARCH_PROMPTS.md` | detailed evidence-gathering prompts for TallyPrime |
| `docs/RESEARCH_DIGEST.md` | what the returned research can and cannot be used for |
| `DECISION.md` | architecture decisions (DEC-012 reconcile identity, DEC-013 harness split, DEC-014 bills, DEC-015 agent harness, DEC-016 licence) |
| `docs/ARCHITECTURE.md` | layering, action registry, trust boundaries |
| `docs/DATA_MODEL.md` | tables, types, invariants |
| `docs/UI_SPECIFICATION.md` | screens and metrics (pending live observation) |
| `docs/API_SPECIFICATION.md` | observed Tally envelope, export steps, reconcile, error-code catalogue |
| `docs/USER_FLOWS.md` | release-1 journeys |
| `docs/IMPLEMENTATION_PLAN.md` | ordered milestones with acceptance criteria |
| `docs/PARITY_CHECKLIST.md` | what "release 1 done" means |

## Licence

Proprietary, all rights reserved — see [LICENSE](LICENSE).

Author and sole owner: **CA Chetan Gupta** · myca@cgaca.in ·
[LinkedIn](https://www.linkedin.com/in/chetang007/) · [cgaca.in](https://cgaca.in/) ·
MRN: ______________

---

© 2026 CA Chetan Gupta. All rights reserved. No copying or use without written permission — see `LICENSE`.
