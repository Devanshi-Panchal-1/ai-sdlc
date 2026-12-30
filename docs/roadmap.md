# StockPilot — 20-Day AI-Native SDLC Roadmap

Pace: intensive, 4+ h/day. Each day ends only when its Definition of Done (DoD) is met. **Review gates** sit at the end of Days 1, 3, 5, 15, 17 and 19. I won't start the next phase until you approve the gate.

Agent names refer to [agents-and-skills.md](agents-and-skills.md).

## Phase map
| Phase | Days | Gate |
|---|---|---|
| 1 Intent | 1 | G1 end of Day 1 |
| 2 Specification | 2–3 | G2 end of Day 3 |
| 3 Architecture & Design | 4–5 | G3 end of Day 5 |
| 4 Build | 6–15 | G4 end of Day 15 |
| 5 Testing & QA | 16–17 (plus tests written continuously in Phase 4) | G5 end of Day 17 |
| 6 Deployment | 18–19 | G6 end of Day 19 |
| 7 Maintenance | 20 | Final review |

> [!NOTE]
> Testing is compressed because tests are written alongside each build day. Days 16–17 consolidate, fill gaps, and run E2E and QA. Phase 6 can start CI early (Day 6) so deployment on Day 18 is a small step.

---

## Day 1 — Phase 1: Intent
- **Objective:** Understand the problem; lock intent and scope.
- **Concepts:** intent vs requirements; personas; success metrics; assumption logging.
- **Tasks:** analyse the brief; ask clarifications; write intent docs; set up repo structure and tracker.
- **AI tools:** PM Agent, BA Agent.
- **Deliverables:** intent.md, problem-statement.md, product-vision.md, user-personas.md, use-cases.md, PROGRESS.md, roadmap.
- **Validation:** you review the docs; every objective has a measure; assumptions are listed.
- **DoD:** you approve Gate G1.
- **Status: documents produced, awaiting your review.**

## Day 2 — Phase 2: Specification (part 1)
- **Objective:** Turn intent into a prioritised, testable requirement set.
- **Concepts:** MoSCoW; FR vs NFR; traceability IDs.
- **Tasks:** resolve the 12 open items from intent §13; write PRD (scope, MVP vs future) and SRS (FR-xxx, NFR-xxx).
- **Agents:** PM, BA.
- **Deliverables:** PRD.md, SRS.md.
- **Validation:** each FR traces to a use case; MVP vs future clearly marked.
- **DoD:** no requirement lacks priority or ID.

## Day 3 — Phase 2: Specification (part 2) · Gate G2
- **Objective:** Detail stories, acceptance criteria, rules and data.
- **Concepts:** Given/When/Then; invariants; entity relationships.
- **Tasks:** user stories per module; acceptance criteria; business rules (BR-xxx); data entities and relationships; edge cases and validations.
- **Agents:** BA (lead), QA reviews criteria for testability.
- **Deliverables:** user-stories.md, acceptance-criteria.md, business-rules.md, data-requirements.md.
- **Validation:** every MVP story has ≥1 testable criterion; the inventory invariants are written as rules.
- **DoD:** you approve G2.

## Day 4 — Phase 3: Architecture (part 1)
- **Objective:** Choose and justify the technical structure.
- **Concepts:** modular monolith; ledger and double-entry-style design; weighted-average costing; transactions; Express vs NestJS tradeoff.
- **Tasks:** evaluate Express vs NestJS (ADR); ORM or query builder choice (ADR); auth approach (ADR); LLM abstraction (ADR); DB schema (tables, constraints, indexes); system diagrams.
- **Agents:** Architect.
- **Deliverables:** architecture.md, database-schema.md, system-diagrams/ (context, container, ER, sequence for receive-goods and produce flows).
- **Validation:** schema supports all FRs; ledger invariants are enforceable by constraints and transactions.
- **DoD:** each FR maps to a table or service.

## Day 5 — Phase 3: Architecture (part 2) · Gate G3
- **Objective:** Define the API and UI design.
- **Tasks:** REST API spec (OpenAPI-style); error format and logging; RBAC matrix; frontend state strategy (server state with TanStack Query, minimal client state); component architecture; UI/UX guidelines; wireframes and navigation.
- **Agents:** Architect, Frontend.
- **Deliverables:** api-specification.md, component-architecture.md, ui-ux-guidelines.md, wireframes.
- **Validation:** each story has an endpoint and a screen.
- **DoD:** you approve G3.

## Day 6 — Phase 4: Foundation
- **Objective:** Runnable skeleton, with auth and layout, tested.
- **Concepts:** monorepo layout; migrations; JWT/session; RBAC middleware.
- **Tasks:** init repo (web, api); Docker Compose for Postgres; migrations framework; auth and roles; app shell (sidebar, topbar, theme); CI (lint, test, build); seed script skeleton.
- **Agents:** Backend, Frontend, DevOps.
- **Deliverables:** running app with login; first migration; CI green; dev docs.
- **Validation:** login and role-guard tests pass; `docker compose up` works from a clean clone.
- **DoD:** a clean-clone setup under 10 minutes.

## Day 7 — Module 2: Catalogue
- **Tasks:** items CRUD and archive; SKU generator; categories; units; images upload; table with search, filter, sort; opening-stock ledger entry.
- **Deliverables:** API and UI; tests; seed items.
- **Validation:** duplicate SKU rejected; archive keeps history; opening stock creates a movement.
- **DoD:** acceptance criteria for catalogue pass.

## Day 8 — Module 3: Inventory ledger
- **Tasks:** movement service (single entry point); inward, outward, adjustment, damage, waste, reserve and release; movement history UI; negative-stock policy.
- **Validation:** property test: stock = sum of movements; negative blocked; concurrent update test.
- **DoD:** no code path updates stock outside the movement service (enforced by a test).

## Day 9 — Module 4: Suppliers
- **Tasks:** supplier CRUD; item–supplier price list; payment terms; active status; supplier detail with history (stub filled once POs exist).
- **Validation:** inactive suppliers are not selectable on new POs.

## Day 10 — Module 5: Procurement
- **Tasks:** PO lifecycle (draft → pending → approved → ordered → partially received → completed / cancelled); line items; totals; goods receipts with partial delivery; weighted average cost update; supplier performance data.
- **Validation:** the PO creation test shows stock unchanged; a partial receipt adds exactly the received quantity; over-receipt is handled per rule.
- **DoD:** the UC-02 acceptance test passes end to end.

## Day 11 — Modules 6 and 1: Alerts and Dashboard
- **Tasks:** thresholds; low/out/overstock/slow-moving/expiry computation; reorder suggestion with working; create a draft PO from suggestions; dashboard KPIs, charts (Recharts), alerts.
- **Validation:** dashboard numbers equal SQL ground truth on seed data.

## Day 12 — Module 7: BOM and production
- **Tasks:** BOM CRUD (configurable components); cost roll-up; availability check; production run (atomic consume and optional finished goods inward); cost snapshots; item price history.
- **Validation:** the "2 jars + box + ribbon + decor" scenario; shortage blocked; rollback on failure.

## Day 13 — Module 8: Stock audit
- **Tasks:** audit sessions; snapshot; count entry; discrepancy list; reasons; reconcile (atomic); audit report.
- **Validation:** reconciliation posts one adjustment per discrepancy; a closed audit is immutable.

## Day 14 — Module 9: Reports
- **Tasks:** valuation, movement, procurement spend, consumption, supplier history, wastage, turnover, slow-moving, discrepancies; date filters; CSV export.
- **Validation:** the valuation report equals the ledger total; the CSV opens correctly.

## Day 15 — Module 10: AI assistant · Gate G4
- **Tasks:** LLM provider interface; read-only tool functions (reorder list, valuation, top spend, supplier price comparison, consumption, unused items); system prompt with grounding rules; chat UI with source citations; refusal behaviour; benchmark set of 10 questions.
- **Validation:** ≥9/10 benchmark answers match SQL truth; no invented values; prompt-injection test.
- **DoD:** you review the working MVP and approve G4.

## Day 16 — Phase 5: QA (part 1)
- **Tasks:** test-plan.md; test-cases.md; coverage analysis; fill unit and API gaps; integration tests for the inventory invariants; role and permission matrix tests; form validation tests.
- **Agents:** QA.
- **Deliverables:** test-plan.md, test-cases.md, expanded suites.

## Day 17 — Phase 5: QA (part 2) · Gate G5
- **Tasks:** Playwright E2E (login, PO → receive → produce → audit); responsive and accessibility checks; edge-case sweep; bug fixing; bug-reports.md; test-summary.md.
- **DoD:** no open critical or high bugs; you approve G5.

## Day 18 — Phase 6: Deployment (part 1)
- **Tasks:** production env vars; managed Postgres; backend and frontend hosting; migrations in the pipeline; CD workflow; structured logging; CORS and security headers; backups.
- **Deliverables:** deployment-guide.md, environment-configuration.md; live staging.

## Day 19 — Phase 6: Deployment (part 2) · Gate G6
- **Tasks:** production verification (auth, DB connectivity, APIs, AI); smoke test suite; rollback rehearsal; seed demo data on a demo account.
- **Deliverables:** deployment verification report; production-ready app; you approve G6.

## Day 20 — Phase 7: Maintenance
- **Tasks:** maintenance-plan.md; changelog.md; release-notes.md (v1.0.0); known-issues.md; future-roadmap.md; dependency audit; monitoring and uptime check; retrospective.
- **DoD:** all docs consistent with the shipped product; v1.0.0 tagged.

---

## Risks
| Risk | Mitigation |
|---|---|
| 20 days is tight for 10 modules | MVP cut list: PDF export, expiry alerts, supplier performance metrics, and AI chart answers are first to drop |
| AI scope creep | Read-only assistant; fixed tool set |
| Costing complexity | Weighted average only |
| Testing squeezed | Tests required as part of each build day's DoD |
