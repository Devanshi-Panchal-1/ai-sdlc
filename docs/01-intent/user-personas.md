# User Personas

Personas are industry-neutral archetypes. Example businesses are illustrative only.

## P1 — Owner / Admin ("Asha, business owner")
- **Context:** runs a 3–10 person business (e.g. a bakery or a gift business), buys materials, sets prices.
- **Goals:** know stock value and spend; avoid stock-outs; pick good suppliers; know product costs.
- **Frustrations:** spreadsheets out of date; surprises at the time of production; cannot tell where money goes.
- **Uses:** dashboard, reports, AI assistant, PO approval, user management, settings.
- **Success looks like:** a 5-minute weekly review replaces an hour of spreadsheet work.

## P2 — Inventory / Purchase Manager ("Ravi")
- **Context:** handles supplier contact, POs, receiving, stock health. May be the owner in very small firms.
- **Goals:** create accurate POs fast; receive partial deliveries correctly; keep stock levels healthy; run audits.
- **Frustrations:** re-typing data; unclear PO status; discrepancies with no explanation.
- **Uses:** catalogue, suppliers, POs and receiving, alerts, audits, adjustments.

## P3 — Staff / Operator ("Meera")
- **Context:** assembles or makes products, issues materials, counts stock.
- **Goals:** check that materials are available before starting; record consumption quickly; record damage or waste.
- **Frustrations:** complex screens; fear of "breaking" data.
- **Uses:** stock out, production (BOM), damage and waste, audit counting. A mobile-friendly UI matters.
- **Limits:** cannot approve POs, reconcile audits or change prices (proposed).

## P4 — Viewer ("Accountant or partner", optional)
- **Goals:** read valuation, spend and movement reports.
- **Limits:** read-only; no write actions.

## Proposed permission summary (to be finalised in Phase 2)
| Capability | Admin | Manager | Staff | Viewer |
|---|---|---|---|---|
| Manage users, settings | ✔ | | | |
| Create/edit items, suppliers | ✔ | ✔ | | |
| Create PO | ✔ | ✔ | | |
| Approve PO | ✔ | ✔ (configurable) | | |
| Receive goods | ✔ | ✔ | ✔ | |
| Stock out, damage, waste, production | ✔ | ✔ | ✔ | |
| Manual adjustment | ✔ | ✔ | | |
| Run audit counts | ✔ | ✔ | ✔ | |
| Reconcile audit | ✔ | ✔ | | |
| View reports, dashboard | ✔ | ✔ | ✔ | ✔ |
| Use AI assistant | ✔ | ✔ | ✔ | ✔ (read-only data) |
