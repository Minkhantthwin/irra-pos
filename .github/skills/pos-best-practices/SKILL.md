---
name: pos-best-practices
description: "Apply this skill whenever building POS (Point of Sale) system features. This includes product/inventory management, sales transactions, receipts, payment processing, RBAC (cashier/manager/owner/superadmin roles), API endpoints for POS terminals, offline resilience, cash register sessions, refunds, discounts, tax calculations, reporting, multi-tenancy, and back-office/admin pages. Trigger when creating or modifying models, controllers, migrations, or APIs related to products, categories, orders, payments, registers, shifts, stock movements, tenants, domains, or any POS domain concept. Also activate for offline sync, idempotent API design, terminal authentication, stancl/tenancy configuration, tenant identification, global scopes, tenant middleware, scoped resources, and multi-tenant or multi-store patterns."
license: MIT
metadata:
  author: irra-digital
---

# POS System Best Practices

Guidelines for building a multi-tenant POS back-office admin and terminal API system. This workspace uses `stancl/tenancy` with single-database separate-schema (PostgreSQL) isolation. It produces admin/back-office Inertia React pages and JSON APIs consumed by POS terminals. Roles: cashier, manager, owner, superadmin.

## Consistency First

Before applying any rule, check what the application already does. Follow existing patterns in sibling files, related controllers, and models. These rules are defaults for when no pattern exists yet.

## Quick Reference

### 1. Domain Model & Database → `rules/domain-model.md`

- Core entities: Product, Category, Variant, StockMovement, Order, OrderItem, Payment, Register, Shift, Customer, Discount, TaxRate, Store
- Use UUIDs for all models synced with terminals (`HasUuids` trait)
- Soft deletes on products, categories, customers — never hard-delete referenced data
- `decimal(10,2)` for monetary columns, integer cents for API responses
- Timestamps + `synced_at` on all terminal-syncable models
- Index `sku`, `barcode`, `updated_at` columns for fast lookup and sync queries

### 2. RBAC & Authorization → `rules/rbac.md`

- Four roles: `cashier`, `manager`, `owner`, `superadmin`
- Role stored on User model via `role` enum column
- Gate/Policy-based authorization — never check roles inline in controllers
- Middleware groups: `role:cashier,manager,owner,superadmin` for cascading access
- Cashier: process sales, view own shift — Manager: +refunds, +reports, +stock adjustments — Owner: +user management, +settings — Superadmin: full system access
- API token scoping per role for terminal authentication

### 3. POS Terminal API → `rules/api-design.md`

- Versioned API under `/api/v1/pos/`
- Sanctum token auth with role-scoped abilities
- All responses follow consistent envelope: `{ data, meta, errors }`
- Idempotent order creation via client-generated `idempotency_key`
- Pagination with cursor-based pagination for product sync
- Rate limiting per terminal token
- Thin resource controllers + Form Requests for validation

### 4. Offline Resilience & Sync → `rules/offline-sync.md`

- Terminals store transactions locally when offline
- Sync endpoint accepts batched operations with conflict resolution
- `updated_at` comparison for last-write-wins on non-critical data
- Server-authoritative for inventory — terminal quantities are advisory
- Idempotency keys prevent duplicate order creation on retry
- Delta sync: terminals request changes since last `synced_at` timestamp
- Webhook/polling for real-time stock updates when online

### 5. Transaction & Payment Processing → `rules/transactions.md`

- Orders are immutable after completion — corrections via refund + new order
- Support multiple payment methods per order (split tender)
- All monetary math in integer cents internally, display formatting at view layer
- Register sessions (shifts) track opening/closing balances
- Cash drawer operations logged: open, close, cash-in, cash-out, float
- Receipt data stored as JSON for offline reprint capability
- Atomic order+payment+stock creation via database transactions

### 6. Inventory Management → `rules/inventory.md`

- Stock tracked via `StockMovement` ledger, not mutable quantity column
- Current stock = sum of movements (sale, purchase, adjustment, transfer, return)
- Low stock alerts via configurable thresholds per product
- Stock adjustments require manager+ role and a reason
- Batch/lot tracking optional per product
- Multi-store stock isolation — movements scoped to store

### 7. Admin/Back-Office Pages → `rules/admin-pages.md`

- Inertia React pages under `resources/js/pages/admin/`
- Server-side filtering, sorting, pagination via query parameters
- Reusable DataTable component for list views
- Form pages use Inertia `useForm` with server-side validation
- Dashboard with role-appropriate widgets (sales today, low stock, active registers)
- All admin routes behind `auth` + `verified` + `role:manager,owner,superadmin` middleware

### 8. Reporting & Analytics → `rules/reporting.md`

- Reports computed from order/payment data, never from mutable counters
- Date range filtering with timezone-aware queries
- Export to CSV/PDF for manager+ roles
- Key reports: daily sales summary, product performance, cashier performance, inventory valuation
- Use database views or materialized query patterns for heavy aggregations
- Cache expensive report queries with tagged cache invalidation

### 9. Multi-Tenancy (stancl/tenancy) → `rules/tenancy.md`

- Single database, separate PostgreSQL schemas per tenant
- Central schema (`public`): tenants, domains, plans, superadmin users
- Tenant schemas: all POS domain tables (products, orders, stock, registers, etc.)
- Tenant identification via subdomain (web) and Sanctum token (API)
- `BelongsToTenant` trait for central models referencing tenants; schema isolation for tenant models
- Tenant middleware groups: `InitializeTenancyByDomain` (web), `InitializeTenancyByRequestData` (API)
- Scoped resources: Eloquent queries, file storage, cache, queues auto-scoped to current tenant
- Tenant migrations in `database/migrations/tenant/`, run via `tenants:migrate`
- Superadmin cross-tenant access for management
- Always test tenant isolation boundaries