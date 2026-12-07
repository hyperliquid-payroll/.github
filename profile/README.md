# Hyper-Liquid Payroll

**Autonomous Cross-Border Treasury & Yield-Streaming Protocol**

Employers deposit USDC into a Soroban vault (`payroll_vault`) and register
employees against a per-second streaming rate. Idle treasury balance can be
routed into a yield source (`treasury_pool`, a fixed-APR share-based
reference implementation) between pay cycles. Employees claim their
streamed salary at any time and withdraw to their local currency through a
Stellar anchor (SEP-24).

## Repositories

| Repo | Purpose |
|---|---|
| `contracts` | Soroban contracts: `payroll_vault` (treasury, streaming, claims, fees, admin) and `treasury_pool` (the yield source it allocates into). |
| `backend` | `treasury-router` - indexes vault events into a queryable read model and brokers SEP-24 interactive withdrawals against a real anchor. |
| `frontend` | Web client (Next.js) - wallet connect (Freighter), direct contract calls, and the backend's read model, across employer/employee/admin/directory/events pages. |
| `.github` | Org-wide templates and this profile. |

## Stack

- Soroban (Rust) - share-based (NAV) yield accounting, per-second streaming accrual
- `treasury-router` (Rust/Axum) - a hand-rolled Soroban RPC indexer, SQLite read model, SEP-24 broker
- Next.js/TypeScript - wallet-signed contract calls plus the indexed read model

## Status

Each repo is a complete, working implementation with real test coverage
(unit, integration, and HTTP/component tests - not stubs), CI (build,
lint/clippy/fmt, test) and, for `backend`, a working Docker image. See
each repo's own README and CHANGELOG for what's implemented and what
isn't yet - notably, no SEP-10 (Web Authentication) and no real Blend
lending-pool adapter; `treasury_pool`'s fixed-APR pool stands in as the
reference yield source until one exists.
