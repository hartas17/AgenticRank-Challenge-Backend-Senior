# RDS-001: QuickBite API — Current State

**Status:** Draft
**Date:** 2026-07-24
**Scope:** Whole project, as of commit `c5b551b` (Initial commit: QuickBite API challenge)

This document describes what the codebase **actually does today**, based on direct code
reading (not on `README.md`, which contains claims not backed by the current implementation —
see "Documented vs Implemented" below). It is the baseline for any future RDS that tracks a
specific bug or feature.

## 1. Context

QuickBite is a food-delivery backend. The current implementation covers only the read/write
paths for orders, restaurants, and riders. Customer records exist in the database (via seed
data) but have no API surface. Analytics and caching described in `README.md` are not present
in the code.

## 2. Architecture

- **Runtime:** Node.js, Express 5 (`src/index.js`).
- **DB access:** Knex 3 as a query builder (not an ORM) against PostgreSQL 15, single shared
  instance (`src/models/db.js`), no repository/service layer — routes call `db(...)` directly.
- **Middleware chain:** `cors()` → `morgan('dev')` → `express.json()` → routers → 404 handler →
  centralized error handler (`src/index.js:14-37`).
- **No auth layer.** No middleware validates a token, session, or API key on any route.
- **No caching layer.** No Redis client is instantiated or imported anywhere in `src/`.
- **Migrations/seeds:** managed by Knex CLI (`src/migrations/`, `src/seeds/`), single migration
  file, single seed file.

## 3. Data Model (as migrated, `src/migrations/20240101000000_create_tables.js`)

| Table | Key columns | Notes |
|---|---|---|
| `restaurants` | `id`, `name` (NOT NULL), `cuisine`, `address`, `phone`, `rating` (default 0), `avg_prep_time_minutes` (default 30), `is_active` (default true) | No unique constraint on `name`. |
| `riders` | `id`, `name` (NOT NULL), `phone`, `vehicle_type` (default `bicycle`), `status` (default `available`), `rating` (default 5.0) | `status` is a free-text string, not an enum/check constraint. |
| `customers` | `id`, `name` (NOT NULL), `email` (NOT NULL), `phone`, `address` | **No unique constraint on `email`** — duplicate emails are allowed at the DB level. |
| `orders` | `id`, `restaurant_id` (FK, nullable), `customer_id` (FK, nullable), `rider_id` (FK, nullable), `status` (default `pending`), `items` (jsonb, NOT NULL), `subtotal`/`delivery_fee`/`total` (decimal), `special_instructions`, `confirmed_at`/`prepared_at`/`picked_up_at`/`delivered_at` | FKs on `restaurant_id`/`customer_id` are **not** `notNullable()` despite being conceptually required. **No indexes** beyond the primary key — no index on `status`, `customer_id`, `restaurant_id`, or `rider_id`. |

**Tables that `README.md` describes but do not exist:** `menu_items`, `reviews`. There is no
persisted menu — menu items only exist as an in-memory `MENU_ITEMS` map inside the seed script
(`src/seeds/001_seed_data.js:38-89`), used solely to generate fake order line-items.

## 4. Endpoints — Documented vs Implemented

| Endpoint (per `README.md`) | Implemented? | Location |
|---|---|---|
| `GET /orders` | ✅ | `src/routes/orders.js:6` |
| `GET /orders/:id` | ✅ | `src/routes/orders.js:53` |
| `POST /orders` | ✅ | `src/routes/orders.js:79` |
| `PATCH /orders/:id/status` | ✅ | `src/routes/orders.js:128` |
| `DELETE /orders/:id` | ❌ Not implemented | — |
| `GET /restaurants` | ✅ | `src/routes/restaurants.js:6` |
| `GET /restaurants/:id` | ✅ | `src/routes/restaurants.js:28` |
| `POST /restaurants` | ❌ Not implemented | — |
| `GET /restaurants/:id/menu` | ❌ Not implemented (no `menu_items` table to back it) | — |
| `GET /riders` | ✅ | `src/routes/riders.js:6` |
| `GET /riders/:id` | ✅ (includes `active_delivery`) | `src/routes/riders.js:25` |
| `GET /analytics/restaurants/:id` | ❌ Not implemented | — |
| `GET /analytics/overview` | ❌ Not implemented | — |
| `GET /customers` | ❌ Not implemented | — |
| `GET /customers/:id` | ❌ Not implemented | — |
| `POST /customers` | ❌ Not implemented | — |

`REDIS_URL` and `JWT_SECRET`, documented as env vars, are not referenced anywhere in `src/`.

## 5. Known Risks / Candidate Bugs (observed directly in code, not yet root-caused)

1. **Pagination `total` ignores the `status` filter.**
   `src/routes/orders.js:36` runs `db('orders').count('* as count')` with no `.where(...)`,
   while the actual page query (line 11-15) applies `status` when present. When a client calls
   `GET /orders?status=pending`, `data` is filtered but `pagination.total` reports the count of
   **all** orders, not just pending ones. Verifiable by comparing `data.length` across pages
   against the returned `total` for any filtered request.

2. **N+1 query pattern in `GET /orders`.**
   `src/routes/orders.js:19-34` issues up to 3 extra queries (restaurant, rider, customer) per
   order, inside a `for` loop, in addition to the count query. Default `limit=20` → up to 61
   sequential DB round-trips per request. With 10k seeded orders this is a plausible source of
   latency complaints; not yet confirmed as *the* reported issue.

3. **Race condition on rider assignment.**
   `src/routes/orders.js:151-157`: reading an available rider (`.first()`, no ordering) and
   updating their status are two separate, non-transactional statements. Two concurrent
   `PATCH .../status` requests transitioning different orders to `confirmed` could both read
   the same rider as available before either write lands, assigning one rider to two active
   orders.

4. **Client-supplied item prices are trusted verbatim.**
   `src/routes/orders.js:105` computes `subtotal` from `item.price` sent in the request body.
   There is no server-side menu to validate against (see §3) — a client can set an arbitrary
   price per item.

5. **No input validation/bounds on pagination params.**
   `page`/`limit` in `src/routes/orders.js:8` are used unvalidated (no numeric parsing, no
   min/max bounds) before being passed to `.limit()`/`.offset()`.

6. **Missing indexes** on `orders.status`, `orders.customer_id`, `orders.restaurant_id`,
   `orders.rider_id` (§3) — relevant given the filtering/join patterns in §5.1–5.2.

7. **No automated tests.** `package.json:12` — `test` script is a stub (`exit 1`).

## 6. Open Questions

- Is the reported/expected ticket about the pagination `total` bug (§5.1), the `GET /orders`
  performance pattern (§5.2), the rider race condition (§5.3), or something else entirely not
  yet surfaced? This RDS documents state, not a diagnosis — needs confirmation before fixing.
- Are `/customers`, `/analytics/*`, Redis caching, and JWT auth in-scope for this challenge, or
  is `README.md` describing a future/target state rather than a spec to implement now?
- Should `restaurant_id`/`customer_id` on `orders` be `notNullable()` given they are always
  required by `POST /orders` application logic (§4)?

## 7. Change Log

| Date | Change |
|---|---|
| 2026-07-24 | Initial version — baseline state after local environment setup (migrate + seed on commit `c5b551b`). |
