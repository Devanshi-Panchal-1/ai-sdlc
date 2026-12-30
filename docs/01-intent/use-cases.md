# Core Use Cases

Format: Actor · Goal · Trigger · Main flow · Key rules · Alternatives. Rules are refined in Phase 2.

## UC-01 Register and maintain catalogue items
- **Actor:** Manager/Admin. **Trigger:** new material or product is to be tracked.
- **Flow:** create item with name, type, unit, category, purchase price, optional selling price, minimum threshold, preferred supplier, image → SKU is generated or entered → optional opening stock is recorded as an *opening-balance movement*.
- **Rules:** SKU unique; opening stock must create a ledger entry; archive instead of delete.
- **Alt:** duplicate SKU → validation error; archive item with stock → warned, allowed, hidden from pickers.

## UC-02 Purchase and receive goods
- **Actor:** Manager (create/approve), Staff (receive).
- **Flow:** create PO draft → add supplier and lines (item, qty, price) → submit → approve → mark ordered → goods arrive → record receipt of quantities actually delivered → stock increases by received qty only → PO becomes *partially received* or *completed*.
- **Rules:** no stock change before a receipt; received qty ≤ remaining (or over-receipt flagged by setting); receipt updates weighted average cost; every receipt creates ledger rows.
- **Alt:** cancel PO; short or over delivery; price differs at receipt.

## UC-03 Assemble a product from a BOM (consume materials)
- **Actor:** Staff. **Example:** a customised product = 2 jars + 1 box + ribbon + decor.
- **Flow:** choose BOM → enter quantity to produce → system shows requirement vs availability per component → if all available, confirm production → components are consumed (ledger out) → optionally finished product stock goes in at BOM cost.
- **Rules:** blocked if any component is short, unless negative stock is allowed; BOM cost snapshot stored; whole operation is atomic.
- **Alt:** shortage report with suggested purchase quantities.

## UC-04 Adjust, damage, waste or remove stock
- **Actor:** Staff/Manager. **Flow:** choose item and type (outward, damaged, wasted, adjustment) → quantity and mandatory reason → ledger entry written and stock updated.
- **Rules:** reason required for adjustment/damage/waste; adjustment is Manager+; negative stock blocked by default.

## UC-05 Review replenishment
- **Actor:** Manager/Owner. **Flow:** open alerts → see low-stock, out-of-stock, overstock, slow-moving and expiring items → view suggested reorder qty with the working shown → create a draft PO from selected suggestions grouped by preferred supplier.
- **Rules:** thresholds configurable per item; suggestion formula is transparent; an alert clears once stock is restored.

## UC-06 Physical audit and reconciliation
- **Actor:** Staff (count), Manager (reconcile).
- **Flow:** create audit session → system snapshots quantities → staff enter physical counts → system lists discrepancies → manager enters reasons → reconcile → adjustments posted to ledger → audit report generated.
- **Rules:** reconciliation is atomic and posts one ledger row per discrepancy; a closed audit is immutable.

## UC-07 Compare suppliers
- **Actor:** Manager/Owner. **Flow:** open an item → see price per supplier, last purchase price and date → choose the best for a PO. Supplier profile shows history and performance (on-time rate, fill rate, price trend).

## UC-08 Ask the AI assistant
- **Actor:** any role. **Flow:** ask in natural language → assistant calls approved read-only data tools → answers with figures and the source (which report or query) → says "I don't have data for that" when appropriate.
- **Rules:** no invented numbers; no data modification in MVP; questions logged for quality review.

## UC-09 Review dashboard and reports
- **Actor:** Owner/Manager/Viewer. **Flow:** open dashboard (KPIs, alerts, trends) → drill into reports → filter by date range → export CSV.

## UC-10 Administer users and settings
- **Actor:** Admin. **Flow:** create users, assign roles, set currency, negative-stock policy, PO-approval rule, SKU format, slow-moving thresholds.

## Validation scenario traceability (GNP-style test)
Register jars, boxes, ribbon, décor → buy via PO with partial delivery → produce 10 customised units → record a few damaged jars → monthly audit → reorder suggestions. This exercises UC-01 to UC-08. It uses only generic terms; a bakery dataset must work equally well (S-10).
