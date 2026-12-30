# StockPilot — Intent

**Status:** DRAFT — awaiting your review (Phase 1 gate)
**Version:** 0.1 · **Date:** 2026-12-30

## 1. Purpose
Understand *why* StockPilot exists before deciding *what* to build. This document is the root of all later specs; every requirement must trace back to an intent stated here.

## 2. Problem in one paragraph
Small and medium businesses run inventory and purchasing on spreadsheets, notebooks and disconnected tools. They cannot see what stock they hold, what it is worth, what is running low, which supplier is cheapest, where stock is being lost, or what a product really costs to make. Physical stock counts are slow and their results are rarely reconciled.

## 3. Intent statement
> Give small businesses of **any industry** a single, trustworthy system of record for **what they have, what they bought, what they used, and what they should buy next**, with every stock change traceable and AI advice grounded only in their real data.

## 4. Target users
| Role | Description | Primary need |
|---|---|---|
| Owner / Admin | Runs the business, makes buying decisions | Visibility, valuation, spend control |
| Inventory / Purchase Manager | Day-to-day stock and PO operations | Fast, accurate stock and PO workflows |
| Staff / Operator | Records inward, consumption, assembly, counts | Simple, low-error data entry |
| Viewer (read-only, optional) | Accountant or partner | Reports only |

Details in [user-personas.md](user-personas.md).

## 5. Business objectives
| # | Objective | Measure |
|---|---|---|
| O1 | One central record of all items and quantities | 100% of stock changes come from recorded transactions |
| O2 | Eliminate surprise stock-outs | Low and out-of-stock items surfaced automatically with suggested reorder qty |
| O3 | Know true inventory value | Valuation report reconciles to ledger (difference = 0) |
| O4 | Control procurement | Every purchase has a PO, supplier and received-quantity trail |
| O5 | Know real product cost | BOM cost computed from current material costs |
| O6 | Reduce audit effort | A full count and reconciliation completed in one session |
| O7 | Decision-grade insight | Reports and AI answers use only stored data |

## 6. Core use cases (summary)
UC-01 Register items · UC-02 Record purchase and receive goods (incl. partial) · UC-03 Consume or assemble from a BOM · UC-04 Adjust, damage or waste stock · UC-05 Replenishment review · UC-06 Physical audit and reconciliation · UC-07 Compare suppliers · UC-08 Ask the AI assistant · UC-09 View dashboard and reports. Full detail in [use-cases.md](use-cases.md).

## 7. Expectations
**Functional (headline):** the 10 modules in your brief: dashboard, catalogue, inventory ledger, suppliers, procurement, alerts, BOM, audit, reports, AI assistant.
**Non-functional (headline):**
- *Integrity:* append-only stock ledger; stock is never changed without a transaction; atomic DB transactions.
- *Security:* authentication, role-based access, secrets out of the repo.
- *Usability:* premium, responsive SaaS feel; clear empty, loading and error states; accessible forms.
- *Maintainability:* modular code, automated tests, CI/CD, docs kept current.
- *Performance:* list screens usable with ~10k items and ~500k movements (target; to be validated in SRS).
- *Portability:* industry-neutral terminology; no hard-coded business vocabulary.
- *Simplicity:* minimal dependencies; no technology without a documented reason.

## 8. Scope boundaries
**In scope:** inventory, procurement, suppliers, BOM/consumption, audits, reports, AI insights.
**Out of scope (primary focus):** order management, customer billing/invoicing, accounting/GST, e-commerce, payroll. Items marked "Deferred" below are possible later releases.

## 9. Confirmed decisions (from your answers)
| ID | Decision |
|---|---|
| D-01 | Stack: React, TypeScript, Tailwind, shadcn/ui, Recharts; Node.js with Express or NestJS (decided in Phase 3); PostgreSQL |
| D-02 | **Single organisation** in MVP. Schema is designed so that an `organisation_id` can be added later without a rewrite |
| D-03 | **Single stock location** in MVP. **Stock transfers are deferred**. The data model keeps a `location` concept so adding locations does not break the ledger |
| D-04 | Timeline: **20 working days, intensive (4+ h/day)** |
| D-05 | LLM provider **undecided**. Decide in Phase 3 and hide it behind a provider-agnostic interface |
| D-06 | **One configurable currency** per organisation (default INR). **No tax/GST handling** in MVP |
| D-07 | No GNP branding or terminology anywhere in the product. GNP is only a validation scenario |

> [!NOTE]
> D-03 changes your brief: Module 3 lists "stock transfers between locations". It moves to a future release because you chose a single location. Say so if you want it back in the MVP.

## 10. Assumptions (unconfirmed, to be validated)
| ID | Assumption | Risk if wrong |
|---|---|---|
| A-01 | Quantities may be decimal (kg, litres), so quantities use `NUMERIC`, not integers | Low |
| A-02 | Inventory valuation uses **weighted average cost** (simplest sound method; FIFO is deferred) | Medium: affects valuation and BOM cost |
| A-03 | Negative stock is **blocked by default**, with an organisation setting to allow it | Medium |
| A-04 | "Reserved" stock is created manually or by BOM production plans in MVP, not by sales orders (none exist) | Low |
| A-05 | Expiry tracking is **optional per item** at batch/lot-lite level (expiry date on a receipt line). Full lot traceability is deferred | Medium |
| A-06 | Users are created by an Admin (no public self-registration) | Low |
| A-07 | Product images are stored as files on object/volume storage, and the DB holds only the path | Low |
| A-08 | Export format in MVP is CSV (PDF deferred) | Low |
| A-09 | A BOM is single-level in MVP (a component cannot itself have a BOM). Multi-level is deferred | Medium |
| A-10 | English UI only; one time zone per organisation | Low |
| A-11 | AI assistant is **read-only** in MVP. It answers and recommends but never changes data | Low (safety) |
| A-12 | Hosting cost target is a free or low tier (e.g. a managed Postgres plus a small Node host) | Medium |

## 11. Constraints
- Solo developer working with AI agents; 20-day timeline.
- Standard stack only, with minimal dependencies.
- The AI must not fabricate data: it answers from tool or SQL results, or says it doesn't know.
- No placeholder UI: every visible button works or is not shipped.

## 12. Success criteria (measurable)
| ID | Criterion |
|---|---|
| S-01 | All 10 MVP modules reachable and functional end to end by Day 15 |
| S-02 | Ledger invariant: for every item, `current_qty = SUM(movements)`, verified by an automated test |
| S-03 | A PO cannot raise stock before receipt; a partial receipt changes stock by exactly the received quantity (automated tests) |
| S-04 | Every adjustment, audit reconciliation, damage and waste entry yields a ledger record with user, time and reason |
| S-05 | The "two jars + one box + ribbon + decor" scenario passes: availability check, consumption, and correct remaining stock |
| S-06 | Role tests: Staff cannot approve POs or reconcile audits; Viewer cannot write |
| S-07 | AI answers on a seeded dataset match SQL ground truth in at least 9 of 10 benchmark questions, with no invented figures |
| S-08 | CI pipeline runs lint, tests and build on each push; deployment is automated to a live URL |
| S-09 | Dashboard loads in under 2 s on the seeded dataset (about 500 items) |
| S-10 | A non-GNP sample dataset (e.g. bakery) loads without any code changes (industry independence) |

## 13. Missing or ambiguous items I found in the brief
These are carried into Phase 2 as open items. None block Phase 1.
1. **Roles and permissions matrix** is not defined (proposed in personas).
2. **Negative stock policy** is not stated (A-03).
3. **Costing method** is not stated (A-02). It is critical for "actual valuation" and BOM cost.
4. **PO approval** is unclear: required always, or only above a threshold? (Proposed: configurable, default required.)
5. **Reserved stock** has no source without orders (A-04).
6. **Expiry** depth is unclear (A-05).
7. **Slow-moving and overstock thresholds** are undefined (proposed: configurable days and "months of cover").
8. **Production run** semantics: does it also create finished-product stock? (Proposed: yes, optionally. Finished goods inward at BOM cost.)
9. **Material cost change tracking** (Module 7): proposed as price history per item plus BOM cost snapshots.
10. **Audit freeze:** are stock movements blocked while an audit is open? (Proposed: allowed, with the audit comparing against a snapshot, and reconciliation applying the difference as of the count.)
11. **Archive vs delete:** archived items hold history and cannot be deleted. (Proposed.)
12. **AI data privacy:** the LLM provider will receive business data. This needs your acceptance.

## 14. Next step
Review the five companion documents. When you approve them (or send changes), I mark Phase 1 done in [PROGRESS.md](../../PROGRESS.md) and begin Phase 2 (Day 2).
