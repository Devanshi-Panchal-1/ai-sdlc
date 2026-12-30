# StockPilot — Progress Tracker

_Last updated: 2026-12-30_

**Current phase:** 2 — Specification (Day 2 next)
**Current day:** 2 of 20
**Overall:** 1 / 20 days complete

> Rule: a task is ticked only when its deliverable exists **and** has been validated. "Created" is not "validated".

## Day tracker
| Day | Phase | Focus | Status |
|---|---|---|---|
| 1 | 1 Intent | Intent docs, roadmap, structure | ✅ Complete (G1 approved 2026-12-30) |
| 2 | 2 Spec | PRD, SRS | ⚪ |
| 3 | 2 Spec | Stories, criteria, rules, data (G2) | ⚪ |
| 4 | 3 Arch | Architecture, schema, diagrams | ⚪ |
| 5 | 3 Arch | API, components, UI/UX (G3) | ⚪ |
| 6 | 4 Build | Foundation, auth, layout, CI | ⚪ |
| 7 | 4 Build | Catalogue | ⚪ |
| 8 | 4 Build | Inventory ledger | ⚪ |
| 9 | 4 Build | Suppliers | ⚪ |
| 10 | 4 Build | Procurement | ⚪ |
| 11 | 4 Build | Alerts and Dashboard | ⚪ |
| 12 | 4 Build | BOM and production | ⚪ |
| 13 | 4 Build | Stock audit | ⚪ |
| 14 | 4 Build | Reports | ⚪ |
| 15 | 4 Build | AI assistant (G4) | ⚪ |
| 16 | 5 QA | Test plan and suites | ⚪ |
| 17 | 5 QA | E2E, bugs, summary (G5) | ⚪ |
| 18 | 6 Deploy | Environments, CD | ⚪ |
| 19 | 6 Deploy | Verification (G6) | ⚪ |
| 20 | 7 Maint | Maintenance docs, v1.0.0 | ⚪ |

## Deliverables
### Phase 1
| Deliverable | Created | Validated (you) |
|---|---|---|
| [intent.md](docs/01-intent/intent.md) | ✔ | ✔ |
| [problem-statement.md](docs/01-intent/problem-statement.md) | ✔ | ✔ |
| [product-vision.md](docs/01-intent/product-vision.md) | ✔ | ✔ |
| [user-personas.md](docs/01-intent/user-personas.md) | ✔ | ✔ |
| [use-cases.md](docs/01-intent/use-cases.md) | ✔ | ✔ |
| [roadmap.md](docs/roadmap.md) | ✔ | ✔ |
| [agents-and-skills.md](docs/agents-and-skills.md) | ✔ | ✔ |
| PROGRESS.md and folder structure | ✔ | ✔ |

Phases 2–7 deliverables: not started.

## Pending tasks
- Confirm the 12 open items during Day 2.
- Answer or confirm the 12 open items (intent §13) and assumptions A-01 to A-12.

## Blockers
None.

## Next day (Day 2) objective
Write PRD.md and SRS.md; resolve the open items; split the MVP from future releases.

## Decision log
| ID | Decision | Date |
|---|---|---|
| D-02 | Single organisation in MVP, `organisation_id`-ready schema | 2026-12-30 |
| D-03 | Single location in MVP, transfers deferred | 2026-12-30 |
| D-04 | 20-day intensive plan | 2026-12-30 |
| D-05 | LLM provider decided in Phase 3, abstracted | 2026-12-30 |
| D-06 | Single configurable currency (default INR), no tax in MVP | 2026-12-30 |
