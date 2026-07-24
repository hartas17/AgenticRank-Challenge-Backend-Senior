# TODO — QuickBite API

Tracks every finding from [RDS-001](./RDS-001-project-current-state.md), so nothing gets fixed
or investigated without a record of *why* it was flagged. Update `Status` as items move, don't
delete closed rows — mark them `Done` and keep the trail.

**Status values:** `Open` (not started) · `Investigating` (root-causing) · `In Progress` (fix
underway) · `Done` · `Deferred` (explicitly out of scope, with reason in Notes).

## Bugs / Risks (from RDS-001 §5)

| ID | Priority | Description | Source | Status | Notes |
|---|---|---|---|---|---|
| BUG-01 | High | `pagination.total` in `GET /orders` ignores the `status` filter — count query has no `.where()` while the data query does | `orders.js:36`, RDS-001 §5.1 | **Done** | Confirmed via Postman: `?status=pending` returned `total: 10000` instead of `1660` before the fix. Fixed by sharing a single filtered `baseQuery`, cloned for data vs count (`Promise.all`). Re-validated in Postman after fix. |
| BUG-02 | Medium | N+1 query pattern in `GET /orders`: up to 3 extra queries per order inside a loop | `orders.js:19-34`, RDS-001 §5.2 | **Done** | Confirmed via `DEBUG=knex:query`: `?status=pending&limit=5` fired 12 queries (2 base + 2 per order, no rider query since pending orders never have one). Fixed with batch loading (`whereIn` per related table + in-memory `Map` lookup) instead of the per-order loop. Re-validated: same request now fires 5 queries total, constant regardless of `limit`. |
| BUG-03 | Medium | Race condition assigning a rider on order confirmation (read-then-write, no transaction) | `orders.js:151-157`, RDS-001 §5.3 | Confirmed | Reproduced by firing 8 concurrent `PATCH /orders/:id/status {status: confirmed}` on 8 pending orders (ids 2,14,20,21,43,49,63,66) against 5 `available` riders. All 8 landed on the **same** `rider_id: 1` — confirmed via `SELECT rider_id, COUNT(*) ... GROUP BY rider_id`. Fix proposed: wrap rider read+update+order update in a `db.transaction()` with `.forUpdate()` on the rider row. |
| BUG-04 | Low | Client-supplied `item.price` trusted with no server-side menu to validate against | `orders.js:105`, RDS-001 §5.4 | Open | Blocked on product decision: is a `menu_items` table in scope? |
| BUG-05 | Low | `page`/`limit` query params unvalidated before use in `.limit()`/`.offset()` | `orders.js:8`, RDS-001 §5.5 | Open | |
| BUG-06 | Low | Missing indexes on `orders.status`, `customer_id`, `restaurant_id`, `rider_id` | migration file, RDS-001 §5.6 | Open | Depends on BUG-02 fix direction — index choice should match final query shape |
| BUG-07 | Low | No automated tests (`npm test` is a stub) | `package.json:12`, RDS-001 §5.7 | Open | |

## Documentation / Scope Gaps (from RDS-001 §4, §2)

| ID | Priority | Description | Source | Status | Notes |
|---|---|---|---|---|---|
| GAP-01 | Medium | `README.md` documents `/customers`, `/analytics/*`, Redis caching, JWT auth — none implemented | RDS-001 §4 | Open | Needs product/interviewer confirmation: target state vs out-of-scope |
| GAP-02 | Low | `menu_items` and `reviews` tables documented in README but absent from schema | RDS-001 §3, §4 | Open | Tied to BUG-04 |
| GAP-03 | Low | `orders.restaurant_id` / `orders.customer_id` are nullable FKs despite being required by app logic | migration file, RDS-001 §3 | Open | |
| GAP-04 | Low | `customers.email` has no unique constraint | migration file, RDS-001 §3 | Open | |

## Next Action

BUG-01 and BUG-02 closed. Moving to **BUG-03** (race condition on rider assignment) — proposing
corroboration scenarios before any fix.

## Change Log

| Date | Change |
|---|---|
| 2026-07-24 | Initial TODO created from RDS-001 findings. |
| 2026-07-24 | BUG-01 confirmed and fixed. Moving to BUG-02. |
| 2026-07-24 | BUG-02 confirmed and fixed. Moving to BUG-03. |
