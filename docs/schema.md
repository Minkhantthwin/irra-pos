# Irra POS — PostgreSQL Database Schema

> **Multi-tenant architecture**: single database, separate PostgreSQL schemas per tenant via `stancl/tenancy`.
> All primary keys are **UUID v7** (`uuid` type). User-facing entities carry a **slug** column for URL-friendly identifiers.
> Monetary columns use `NUMERIC(12,2)`. Timestamps are `TIMESTAMPTZ`.

---

## Table of Contents

1. [Central Schema (`public`)](#1-central-schema-public)
2. [Tenant Schema (per-tenant)](#2-tenant-schema-per-tenant)
3. [Enum Types](#3-enum-types)
4. [Index Summary](#4-index-summary)
5. [Audit Trail](#5-audit-trail)

---

## 1. Central Schema (`public`)

Tables that live in the shared `public` schema — visible across all tenants.

### 1.1 `tenants`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `VARCHAR(36)` | `PRIMARY KEY` | Tenant identifier (slug-style, e.g. `acme`) |
| `name` | `VARCHAR(255)` | `NOT NULL` | Display name |
| `plan` | `VARCHAR(50)` | `NOT NULL DEFAULT 'free'` | Subscription plan |
| `settings` | `JSONB` | `NOT NULL DEFAULT '{}'` | Tenant-level config |
| `data` | `JSONB` | `NOT NULL DEFAULT '{}'` | stancl/tenancy extra data |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE public.tenants (
    id          VARCHAR(36) PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    plan        VARCHAR(50)  NOT NULL DEFAULT 'free',
    settings    JSONB        NOT NULL DEFAULT '{}',
    data        JSONB        NOT NULL DEFAULT '{}',
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

### 1.2 `domains`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `domain` | `VARCHAR(255)` | `NOT NULL UNIQUE` | e.g. `acme.irra-pos.com` |
| `tenant_id` | `VARCHAR(36)` | `NOT NULL REFERENCES tenants(id) ON DELETE CASCADE` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE public.domains (
    id          UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    domain      VARCHAR(255) NOT NULL UNIQUE,
    tenant_id   VARCHAR(36)  NOT NULL REFERENCES public.tenants(id) ON DELETE CASCADE,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_domains_tenant_id ON public.domains(tenant_id);
```

### 1.3 `users`

Central user table. Users belong to a tenant (except superadmins).

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `tenant_id` | `VARCHAR(36)` | `REFERENCES tenants(id) ON DELETE CASCADE` | `NULL` for superadmins |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `email` | `VARCHAR(255)` | `NOT NULL` | Unique per tenant (partial unique index) |
| `email_verified_at` | `TIMESTAMPTZ` | | |
| `password` | `VARCHAR(255)` | `NOT NULL` | bcrypt/argon2 hash |
| `role` | `VARCHAR(20)` | `NOT NULL DEFAULT 'cashier'` | `CHECK (role IN ('cashier','manager','owner','superadmin'))` |
| `store_id` | `UUID` | | FK to tenant-schema `stores` — resolved at app level |
| `phone` | `VARCHAR(20)` | | |
| `avatar_path` | `VARCHAR(500)` | | S3/Minio path |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Soft-disable without delete |
| `two_factor_secret` | `TEXT` | | Encrypted TOTP secret |
| `two_factor_recovery_codes` | `TEXT` | | Encrypted recovery codes |
| `two_factor_confirmed_at` | `TIMESTAMPTZ` | | |
| `remember_token` | `VARCHAR(100)` | | |
| `last_login_at` | `TIMESTAMPTZ` | | Audit |
| `last_login_ip` | `INET` | | Audit |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE public.users (
    id                          UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   VARCHAR(36)  REFERENCES public.tenants(id) ON DELETE CASCADE,
    name                        VARCHAR(255) NOT NULL,
    email                       VARCHAR(255) NOT NULL,
    email_verified_at           TIMESTAMPTZ,
    password                    VARCHAR(255) NOT NULL,
    role                        VARCHAR(20)  NOT NULL DEFAULT 'cashier'
                                CHECK (role IN ('cashier','manager','owner','superadmin')),
    store_id                    UUID,
    phone                       VARCHAR(20),
    avatar_path                 VARCHAR(500),
    is_active                   BOOLEAN      NOT NULL DEFAULT TRUE,
    two_factor_secret           TEXT,
    two_factor_recovery_codes   TEXT,
    two_factor_confirmed_at     TIMESTAMPTZ,
    remember_token              VARCHAR(100),
    last_login_at               TIMESTAMPTZ,
    last_login_ip               INET,
    created_at                  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Unique email per tenant (NULLable tenant_id for superadmins)
CREATE UNIQUE INDEX idx_users_email_tenant
    ON public.users(email, COALESCE(tenant_id, '__global__'));

CREATE INDEX idx_users_tenant_id ON public.users(tenant_id);
CREATE INDEX idx_users_role      ON public.users(role);
CREATE INDEX idx_users_store_id  ON public.users(store_id);
CREATE INDEX idx_users_is_active ON public.users(is_active) WHERE is_active = TRUE;
```

### 1.4 `password_reset_tokens`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `email` | `VARCHAR(255)` | `PRIMARY KEY` | |
| `token` | `VARCHAR(255)` | `NOT NULL` | |
| `created_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE public.password_reset_tokens (
    email       VARCHAR(255) PRIMARY KEY,
    token       VARCHAR(255) NOT NULL,
    created_at  TIMESTAMPTZ
);
```

### 1.5 `sessions`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `VARCHAR(255)` | `PRIMARY KEY` | |
| `user_id` | `UUID` | `REFERENCES users(id) ON DELETE CASCADE` | |
| `ip_address` | `VARCHAR(45)` | | IPv4 or IPv6 |
| `user_agent` | `TEXT` | | |
| `payload` | `TEXT` | `NOT NULL` | |
| `last_activity` | `INTEGER` | `NOT NULL` | Unix timestamp |

```sql
CREATE TABLE public.sessions (
    id              VARCHAR(255) PRIMARY KEY,
    user_id         UUID REFERENCES public.users(id) ON DELETE CASCADE,
    ip_address      VARCHAR(45),
    user_agent      TEXT,
    payload         TEXT NOT NULL,
    last_activity   INTEGER NOT NULL
);

CREATE INDEX idx_sessions_user_id        ON public.sessions(user_id);
CREATE INDEX idx_sessions_last_activity  ON public.sessions(last_activity);
```

### 1.6 `personal_access_tokens` (Sanctum)

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `BIGSERIAL` | `PRIMARY KEY` | |
| `tokenable_type` | `VARCHAR(255)` | `NOT NULL` | Polymorphic (usually `App\Models\User`) |
| `tokenable_id` | `UUID` | `NOT NULL` | |
| `name` | `VARCHAR(255)` | `NOT NULL` | e.g. `terminal-{register_id}` |
| `token` | `VARCHAR(64)` | `NOT NULL UNIQUE` | SHA-256 hash |
| `abilities` | `TEXT` | | JSON array of scoped abilities |
| `expires_at` | `TIMESTAMPTZ` | | |
| `last_used_at` | `TIMESTAMPTZ` | | Terminal heartbeat tracking |
| `created_at` | `TIMESTAMPTZ` | | |
| `updated_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE public.personal_access_tokens (
    id              BIGSERIAL    PRIMARY KEY,
    tokenable_type  VARCHAR(255) NOT NULL,
    tokenable_id    UUID         NOT NULL,
    name            VARCHAR(255) NOT NULL,
    token           VARCHAR(64)  NOT NULL UNIQUE,
    abilities       TEXT,
    expires_at      TIMESTAMPTZ,
    last_used_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ
);

CREATE INDEX idx_pat_tokenable ON public.personal_access_tokens(tokenable_type, tokenable_id);
```

### 1.7 `cache`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `key` | `VARCHAR(255)` | `PRIMARY KEY` | |
| `value` | `TEXT` | `NOT NULL` | |
| `expiration` | `INTEGER` | `NOT NULL` | Unix timestamp |

```sql
CREATE TABLE public.cache (
    key         VARCHAR(255) PRIMARY KEY,
    value       TEXT    NOT NULL,
    expiration  INTEGER NOT NULL
);
```

### 1.8 `cache_locks`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `key` | `VARCHAR(255)` | `PRIMARY KEY` | |
| `owner` | `VARCHAR(255)` | `NOT NULL` | |
| `expiration` | `INTEGER` | `NOT NULL` | |

```sql
CREATE TABLE public.cache_locks (
    key         VARCHAR(255) PRIMARY KEY,
    owner       VARCHAR(255) NOT NULL,
    expiration  INTEGER NOT NULL
);
```

### 1.9 `jobs`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `BIGSERIAL` | `PRIMARY KEY` | |
| `queue` | `VARCHAR(255)` | `NOT NULL` | |
| `payload` | `TEXT` | `NOT NULL` | |
| `attempts` | `SMALLINT` | `NOT NULL DEFAULT 0` | |
| `reserved_at` | `INTEGER` | | |
| `available_at` | `INTEGER` | `NOT NULL` | |
| `created_at` | `INTEGER` | `NOT NULL` | |

```sql
CREATE TABLE public.jobs (
    id           BIGSERIAL    PRIMARY KEY,
    queue        VARCHAR(255) NOT NULL,
    payload      TEXT         NOT NULL,
    attempts     SMALLINT     NOT NULL DEFAULT 0,
    reserved_at  INTEGER,
    available_at INTEGER      NOT NULL,
    created_at   INTEGER      NOT NULL
);

CREATE INDEX idx_jobs_queue ON public.jobs(queue);
```

### 1.10 `job_batches`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `VARCHAR(255)` | `PRIMARY KEY` | |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `total_jobs` | `INTEGER` | `NOT NULL` | |
| `pending_jobs` | `INTEGER` | `NOT NULL` | |
| `failed_jobs` | `INTEGER` | `NOT NULL` | |
| `failed_job_ids` | `TEXT` | `NOT NULL` | |
| `options` | `TEXT` | | |
| `cancelled_at` | `INTEGER` | | |
| `created_at` | `INTEGER` | `NOT NULL` | |
| `finished_at` | `INTEGER` | | |

```sql
CREATE TABLE public.job_batches (
    id              VARCHAR(255) PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    total_jobs      INTEGER NOT NULL,
    pending_jobs    INTEGER NOT NULL,
    failed_jobs     INTEGER NOT NULL,
    failed_job_ids  TEXT    NOT NULL,
    options         TEXT,
    cancelled_at    INTEGER,
    created_at      INTEGER NOT NULL,
    finished_at     INTEGER
);
```

### 1.11 `failed_jobs`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `BIGSERIAL` | `PRIMARY KEY` | |
| `uuid` | `UUID` | `NOT NULL UNIQUE` | |
| `connection` | `TEXT` | `NOT NULL` | |
| `queue` | `TEXT` | `NOT NULL` | |
| `payload` | `TEXT` | `NOT NULL` | |
| `exception` | `TEXT` | `NOT NULL` | |
| `failed_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE public.failed_jobs (
    id          BIGSERIAL   PRIMARY KEY,
    uuid        UUID        NOT NULL UNIQUE,
    connection  TEXT        NOT NULL,
    queue       TEXT        NOT NULL,
    payload     TEXT        NOT NULL,
    exception   TEXT        NOT NULL,
    failed_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 2. Tenant Schema (per-tenant)

Every table below is created inside each tenant's PostgreSQL schema (e.g. `tenant_acme.stores`). Schema isolation provides data separation — no `tenant_id` column needed.

### 2.1 `stores`

Physical business locations.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `slug` | `VARCHAR(255)` | `NOT NULL UNIQUE` | URL-friendly identifier |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `address_line_1` | `VARCHAR(255)` | | |
| `address_line_2` | `VARCHAR(255)` | | |
| `city` | `VARCHAR(100)` | | |
| `state` | `VARCHAR(100)` | | |
| `postal_code` | `VARCHAR(20)` | | |
| `country_code` | `CHAR(2)` | `NOT NULL DEFAULT 'MM'` | ISO 3166-1 alpha-2 |
| `phone` | `VARCHAR(20)` | | |
| `email` | `VARCHAR(255)` | | |
| `timezone` | `VARCHAR(50)` | `NOT NULL DEFAULT 'Asia/Yangon'` | IANA timezone |
| `currency_code` | `CHAR(3)` | `NOT NULL DEFAULT 'MMK'` | ISO 4217 |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |
| `settings` | `JSONB` | `NOT NULL DEFAULT '{}'` | Store-specific config (receipt header, etc.) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `synced_at` | `TIMESTAMPTZ` | | Terminal sync tracking |

```sql
CREATE TABLE stores (
    id              UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    address_line_1  VARCHAR(255),
    address_line_2  VARCHAR(255),
    city            VARCHAR(100),
    state           VARCHAR(100),
    postal_code     VARCHAR(20),
    country_code    CHAR(2)      NOT NULL DEFAULT 'MM',
    phone           VARCHAR(20),
    email           VARCHAR(255),
    timezone        VARCHAR(50)  NOT NULL DEFAULT 'Asia/Yangon',
    currency_code   CHAR(3)      NOT NULL DEFAULT 'MMK',
    is_active       BOOLEAN      NOT NULL DEFAULT TRUE,
    settings        JSONB        NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    synced_at       TIMESTAMPTZ
);

CREATE INDEX idx_stores_is_active   ON stores(is_active) WHERE is_active = TRUE;
CREATE INDEX idx_stores_updated_at  ON stores(updated_at);
```

### 2.2 `categories`

Self-referencing hierarchy for product grouping.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `parent_id` | `UUID` | `REFERENCES categories(id) ON DELETE SET NULL` | Self-referencing for nesting |
| `slug` | `VARCHAR(255)` | `NOT NULL UNIQUE` | |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `description` | `TEXT` | | |
| `sort_order` | `SMALLINT` | `NOT NULL DEFAULT 0` | Display ordering |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |
| `image_path` | `VARCHAR(500)` | | S3/Minio path |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `deleted_at` | `TIMESTAMPTZ` | | Soft delete |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE categories (
    id          UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id   UUID         REFERENCES categories(id) ON DELETE SET NULL,
    slug        VARCHAR(255) NOT NULL UNIQUE,
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    sort_order  SMALLINT     NOT NULL DEFAULT 0,
    is_active   BOOLEAN      NOT NULL DEFAULT TRUE,
    image_path  VARCHAR(500),
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ,
    synced_at   TIMESTAMPTZ
);

CREATE INDEX idx_categories_parent_id  ON categories(parent_id);
CREATE INDEX idx_categories_sort_order ON categories(sort_order);
CREATE INDEX idx_categories_updated_at ON categories(updated_at);
CREATE INDEX idx_categories_deleted_at ON categories(deleted_at) WHERE deleted_at IS NOT NULL;
```

### 2.3 `tax_rates`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `slug` | `VARCHAR(255)` | `NOT NULL UNIQUE` | |
| `name` | `VARCHAR(100)` | `NOT NULL` | e.g. "Commercial Tax 5%" |
| `rate` | `NUMERIC(5,4)` | `NOT NULL` | e.g. `0.0500` for 5% |
| `is_inclusive` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Tax included in price? |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `deleted_at` | `TIMESTAMPTZ` | | Soft delete |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE tax_rates (
    id           UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    slug         VARCHAR(255) NOT NULL UNIQUE,
    name         VARCHAR(100) NOT NULL,
    rate         NUMERIC(5,4) NOT NULL CHECK (rate >= 0 AND rate <= 1),
    is_inclusive BOOLEAN      NOT NULL DEFAULT FALSE,
    is_active    BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at   TIMESTAMPTZ,
    synced_at    TIMESTAMPTZ
);

CREATE INDEX idx_tax_rates_is_active  ON tax_rates(is_active) WHERE is_active = TRUE;
CREATE INDEX idx_tax_rates_updated_at ON tax_rates(updated_at);
```

### 2.4 `products`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `category_id` | `UUID` | `REFERENCES categories(id) ON DELETE SET NULL` | |
| `tax_rate_id` | `UUID` | `REFERENCES tax_rates(id) ON DELETE SET NULL` | |
| `slug` | `VARCHAR(255)` | `NOT NULL UNIQUE` | |
| `sku` | `VARCHAR(100)` | `NOT NULL UNIQUE` | Stock-keeping unit |
| `barcode` | `VARCHAR(100)` | `UNIQUE` | EAN/UPC |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `description` | `TEXT` | | |
| `price` | `NUMERIC(12,2)` | `NOT NULL CHECK (price >= 0)` | Selling price |
| `cost` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (cost >= 0)` | Purchase/cost price |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |
| `is_trackable` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Track inventory? |
| `low_stock_threshold` | `INTEGER` | `NOT NULL DEFAULT 10 CHECK (low_stock_threshold >= 0)` | |
| `image_path` | `VARCHAR(500)` | | |
| `sort_order` | `SMALLINT` | `NOT NULL DEFAULT 0` | |
| `metadata` | `JSONB` | `NOT NULL DEFAULT '{}'` | Flexible extra attributes |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `deleted_at` | `TIMESTAMPTZ` | | Soft delete |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE products (
    id                   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id          UUID          REFERENCES categories(id) ON DELETE SET NULL,
    tax_rate_id          UUID          REFERENCES tax_rates(id) ON DELETE SET NULL,
    slug                 VARCHAR(255)  NOT NULL UNIQUE,
    sku                  VARCHAR(100)  NOT NULL UNIQUE,
    barcode              VARCHAR(100)  UNIQUE,
    name                 VARCHAR(255)  NOT NULL,
    description          TEXT,
    price                NUMERIC(12,2) NOT NULL CHECK (price >= 0),
    cost                 NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (cost >= 0),
    is_active            BOOLEAN       NOT NULL DEFAULT TRUE,
    is_trackable         BOOLEAN       NOT NULL DEFAULT TRUE,
    low_stock_threshold  INTEGER       NOT NULL DEFAULT 10 CHECK (low_stock_threshold >= 0),
    image_path           VARCHAR(500),
    sort_order           SMALLINT      NOT NULL DEFAULT 0,
    metadata             JSONB         NOT NULL DEFAULT '{}',
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    deleted_at           TIMESTAMPTZ,
    synced_at            TIMESTAMPTZ
);

CREATE INDEX idx_products_category_id  ON products(category_id);
CREATE INDEX idx_products_tax_rate_id  ON products(tax_rate_id);
CREATE INDEX idx_products_barcode      ON products(barcode) WHERE barcode IS NOT NULL;
CREATE INDEX idx_products_is_active    ON products(is_active) WHERE is_active = TRUE;
CREATE INDEX idx_products_updated_at   ON products(updated_at);
CREATE INDEX idx_products_deleted_at   ON products(deleted_at) WHERE deleted_at IS NOT NULL;
CREATE INDEX idx_products_metadata     ON products USING GIN(metadata);
```

### 2.5 `product_variants`

Size, color, or other product variations.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id) ON DELETE CASCADE` | |
| `slug` | `VARCHAR(255)` | `NOT NULL` | Unique per product |
| `sku` | `VARCHAR(100)` | `NOT NULL UNIQUE` | |
| `barcode` | `VARCHAR(100)` | `UNIQUE` | |
| `name` | `VARCHAR(255)` | `NOT NULL` | e.g. "Large / Red" |
| `price_override` | `NUMERIC(12,2)` | `CHECK (price_override >= 0)` | `NULL` = inherit product price |
| `cost_override` | `NUMERIC(12,2)` | `CHECK (cost_override >= 0)` | `NULL` = inherit product cost |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |
| `sort_order` | `SMALLINT` | `NOT NULL DEFAULT 0` | |
| `metadata` | `JSONB` | `NOT NULL DEFAULT '{}'` | Variant-specific attributes |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `deleted_at` | `TIMESTAMPTZ` | | |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE product_variants (
    id              UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID          NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    slug            VARCHAR(255)  NOT NULL,
    sku             VARCHAR(100)  NOT NULL UNIQUE,
    barcode         VARCHAR(100)  UNIQUE,
    name            VARCHAR(255)  NOT NULL,
    price_override  NUMERIC(12,2) CHECK (price_override >= 0),
    cost_override   NUMERIC(12,2) CHECK (cost_override >= 0),
    is_active       BOOLEAN       NOT NULL DEFAULT TRUE,
    sort_order      SMALLINT      NOT NULL DEFAULT 0,
    metadata        JSONB         NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,
    synced_at       TIMESTAMPTZ,

    UNIQUE (product_id, slug)
);

CREATE INDEX idx_product_variants_product_id  ON product_variants(product_id);
CREATE INDEX idx_product_variants_barcode     ON product_variants(barcode) WHERE barcode IS NOT NULL;
CREATE INDEX idx_product_variants_updated_at  ON product_variants(updated_at);
```

### 2.6 `customers`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `slug` | `VARCHAR(255)` | `NOT NULL UNIQUE` | |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `email` | `VARCHAR(255)` | `UNIQUE` | |
| `phone` | `VARCHAR(20)` | `UNIQUE` | |
| `address` | `TEXT` | | |
| `loyalty_points` | `INTEGER` | `NOT NULL DEFAULT 0 CHECK (loyalty_points >= 0)` | |
| `notes` | `TEXT` | | |
| `metadata` | `JSONB` | `NOT NULL DEFAULT '{}'` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `deleted_at` | `TIMESTAMPTZ` | | Soft delete |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE customers (
    id              UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            VARCHAR(255) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    email           VARCHAR(255) UNIQUE,
    phone           VARCHAR(20)  UNIQUE,
    address         TEXT,
    loyalty_points  INTEGER      NOT NULL DEFAULT 0 CHECK (loyalty_points >= 0),
    notes           TEXT,
    metadata        JSONB        NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,
    synced_at       TIMESTAMPTZ
);

CREATE INDEX idx_customers_email      ON customers(email) WHERE email IS NOT NULL;
CREATE INDEX idx_customers_phone      ON customers(phone) WHERE phone IS NOT NULL;
CREATE INDEX idx_customers_updated_at ON customers(updated_at);
CREATE INDEX idx_customers_deleted_at ON customers(deleted_at) WHERE deleted_at IS NOT NULL;
```

### 2.7 `discounts`

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `slug` | `VARCHAR(255)` | `NOT NULL UNIQUE` | |
| `name` | `VARCHAR(255)` | `NOT NULL` | |
| `type` | `VARCHAR(20)` | `NOT NULL CHECK (type IN ('percentage','fixed'))` | |
| `value` | `NUMERIC(12,2)` | `NOT NULL CHECK (value > 0)` | % value or fixed amount |
| `min_order_amount` | `NUMERIC(12,2)` | `CHECK (min_order_amount >= 0)` | Minimum order to qualify |
| `max_discount_amount` | `NUMERIC(12,2)` | `CHECK (max_discount_amount >= 0)` | Cap for percentage discounts |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | |
| `starts_at` | `TIMESTAMPTZ` | | |
| `expires_at` | `TIMESTAMPTZ` | | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `deleted_at` | `TIMESTAMPTZ` | | Soft delete |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE discounts (
    id                  UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    slug                VARCHAR(255)  NOT NULL UNIQUE,
    name                VARCHAR(255)  NOT NULL,
    type                VARCHAR(20)   NOT NULL CHECK (type IN ('percentage','fixed')),
    value               NUMERIC(12,2) NOT NULL CHECK (value > 0),
    min_order_amount    NUMERIC(12,2) CHECK (min_order_amount >= 0),
    max_discount_amount NUMERIC(12,2) CHECK (max_discount_amount >= 0),
    is_active           BOOLEAN       NOT NULL DEFAULT TRUE,
    starts_at           TIMESTAMPTZ,
    expires_at          TIMESTAMPTZ,
    created_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    deleted_at          TIMESTAMPTZ,
    synced_at           TIMESTAMPTZ,

    CHECK (expires_at IS NULL OR starts_at IS NULL OR expires_at > starts_at)
);

CREATE INDEX idx_discounts_is_active  ON discounts(is_active) WHERE is_active = TRUE;
CREATE INDEX idx_discounts_updated_at ON discounts(updated_at);
CREATE INDEX idx_discounts_date_range ON discounts(starts_at, expires_at)
    WHERE starts_at IS NOT NULL;
```

### 2.8 `registers`

Physical POS terminal/register devices.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `store_id` | `UUID` | `NOT NULL REFERENCES stores(id) ON DELETE CASCADE` | |
| `slug` | `VARCHAR(255)` | `NOT NULL` | Unique per store |
| `name` | `VARCHAR(255)` | `NOT NULL` | e.g. "Register 1" |
| `status` | `VARCHAR(20)` | `NOT NULL DEFAULT 'inactive' CHECK (status IN ('active','inactive','maintenance'))` | |
| `last_synced_at` | `TIMESTAMPTZ` | | Last successful sync timestamp |
| `sync_status` | `JSONB` | `NOT NULL DEFAULT '{}'` | Per-entity sync timestamps |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE registers (
    id              UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    store_id        UUID         NOT NULL REFERENCES stores(id) ON DELETE CASCADE,
    slug            VARCHAR(255) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(20)  NOT NULL DEFAULT 'inactive'
                    CHECK (status IN ('active','inactive','maintenance')),
    last_synced_at  TIMESTAMPTZ,
    sync_status     JSONB        NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    synced_at       TIMESTAMPTZ,

    UNIQUE (store_id, slug)
);

CREATE INDEX idx_registers_store_id ON registers(store_id);
CREATE INDEX idx_registers_status   ON registers(status);
```

### 2.9 `shifts`

Cash register sessions — opened when a cashier starts, closed when they finish.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `register_id` | `UUID` | `NOT NULL REFERENCES registers(id) ON DELETE CASCADE` | |
| `user_id` | `UUID` | `NOT NULL` | FK to central `users` (resolved at app level) |
| `opened_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `closed_at` | `TIMESTAMPTZ` | | `NULL` = shift is open |
| `opening_balance` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (opening_balance >= 0)` | Cash in drawer at open |
| `closing_balance` | `NUMERIC(12,2)` | `CHECK (closing_balance >= 0)` | Counted cash at close |
| `expected_balance` | `NUMERIC(12,2)` | `CHECK (expected_balance >= 0)` | System-calculated expected |
| `notes` | `TEXT` | | Close notes / discrepancy explanation |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE shifts (
    id                UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    register_id       UUID          NOT NULL REFERENCES registers(id) ON DELETE CASCADE,
    user_id           UUID          NOT NULL,
    opened_at         TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    closed_at         TIMESTAMPTZ,
    opening_balance   NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (opening_balance >= 0),
    closing_balance   NUMERIC(12,2) CHECK (closing_balance >= 0),
    expected_balance  NUMERIC(12,2) CHECK (expected_balance >= 0),
    notes             TEXT,
    created_at        TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

-- Only one open shift per register at a time
CREATE UNIQUE INDEX idx_shifts_open_per_register
    ON shifts(register_id) WHERE closed_at IS NULL;

CREATE INDEX idx_shifts_register_id ON shifts(register_id);
CREATE INDEX idx_shifts_user_id     ON shifts(user_id);
CREATE INDEX idx_shifts_opened_at   ON shifts(opened_at);
```

### 2.10 `cash_drawer_operations`

Immutable log of every cash movement within a shift.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `shift_id` | `UUID` | `NOT NULL REFERENCES shifts(id) ON DELETE CASCADE` | |
| `user_id` | `UUID` | `NOT NULL` | Who performed the operation |
| `type` | `VARCHAR(20)` | `NOT NULL CHECK (type IN ('open','close','cash_in','cash_out','float'))` | |
| `amount` | `NUMERIC(12,2)` | `NOT NULL CHECK (amount >= 0)` | |
| `reason` | `VARCHAR(500)` | | Required for `cash_in`/`cash_out` |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE cash_drawer_operations (
    id          UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    shift_id    UUID          NOT NULL REFERENCES shifts(id) ON DELETE CASCADE,
    user_id     UUID          NOT NULL,
    type        VARCHAR(20)   NOT NULL
                CHECK (type IN ('open','close','cash_in','cash_out','float')),
    amount      NUMERIC(12,2) NOT NULL CHECK (amount >= 0),
    reason      VARCHAR(500),
    created_at  TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_cash_drawer_ops_shift_id ON cash_drawer_operations(shift_id);
CREATE INDEX idx_cash_drawer_ops_type     ON cash_drawer_operations(type);
```

### 2.11 `orders`

Immutable after completion. Corrections via refund + new order.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `idempotency_key` | `UUID` | `NOT NULL UNIQUE` | Client-generated, prevents duplicate orders |
| `order_number` | `VARCHAR(50)` | `NOT NULL` | Sequential per store (e.g. `S001-00042`) |
| `store_id` | `UUID` | `NOT NULL REFERENCES stores(id)` | |
| `register_id` | `UUID` | `REFERENCES registers(id)` | `NULL` for admin-created orders |
| `shift_id` | `UUID` | `REFERENCES shifts(id)` | |
| `cashier_id` | `UUID` | `NOT NULL` | FK to central `users` |
| `customer_id` | `UUID` | `REFERENCES customers(id) ON DELETE SET NULL` | |
| `discount_id` | `UUID` | `REFERENCES discounts(id) ON DELETE SET NULL` | Order-level discount applied |
| `refund_reference_id` | `UUID` | `REFERENCES orders(id) ON DELETE SET NULL` | Points to original order if refund |
| `status` | `VARCHAR(20)` | `NOT NULL DEFAULT 'pending' CHECK (status IN ('pending','completed','voided','refunded'))` | |
| `subtotal` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (subtotal >= 0)` | Sum of line items before tax/discount |
| `tax_total` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (tax_total >= 0)` | |
| `discount_total` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (discount_total >= 0)` | |
| `total` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (total >= 0)` | Final amount charged |
| `notes` | `TEXT` | | |
| `receipt_data` | `JSONB` | | Snapshot for offline reprint |
| `source` | `VARCHAR(20)` | `NOT NULL DEFAULT 'pos' CHECK (source IN ('pos','admin','online'))` | Where the order originated |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |
| `completed_at` | `TIMESTAMPTZ` | | When payment was finalized |
| `synced_at` | `TIMESTAMPTZ` | | |

```sql
CREATE TABLE orders (
    id                   UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key      UUID          NOT NULL UNIQUE,
    order_number         VARCHAR(50)   NOT NULL,
    store_id             UUID          NOT NULL REFERENCES stores(id),
    register_id          UUID          REFERENCES registers(id),
    shift_id             UUID          REFERENCES shifts(id),
    cashier_id           UUID          NOT NULL,
    customer_id          UUID          REFERENCES customers(id) ON DELETE SET NULL,
    discount_id          UUID          REFERENCES discounts(id) ON DELETE SET NULL,
    refund_reference_id  UUID          REFERENCES orders(id) ON DELETE SET NULL,
    status               VARCHAR(20)   NOT NULL DEFAULT 'pending'
                         CHECK (status IN ('pending','completed','voided','refunded')),
    subtotal             NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (subtotal >= 0),
    tax_total            NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (tax_total >= 0),
    discount_total       NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (discount_total >= 0),
    total                NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (total >= 0),
    notes                TEXT,
    receipt_data         JSONB,
    source               VARCHAR(20)   NOT NULL DEFAULT 'pos'
                         CHECK (source IN ('pos','admin','online')),
    created_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at           TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    completed_at         TIMESTAMPTZ,
    synced_at            TIMESTAMPTZ
);

-- Order number unique per store
CREATE UNIQUE INDEX idx_orders_store_order_number
    ON orders(store_id, order_number);

CREATE INDEX idx_orders_store_id             ON orders(store_id);
CREATE INDEX idx_orders_register_id          ON orders(register_id);
CREATE INDEX idx_orders_shift_id             ON orders(shift_id);
CREATE INDEX idx_orders_cashier_id           ON orders(cashier_id);
CREATE INDEX idx_orders_customer_id          ON orders(customer_id);
CREATE INDEX idx_orders_status               ON orders(status);
CREATE INDEX idx_orders_refund_reference_id  ON orders(refund_reference_id)
    WHERE refund_reference_id IS NOT NULL;
CREATE INDEX idx_orders_created_at           ON orders(created_at);
CREATE INDEX idx_orders_completed_at         ON orders(completed_at)
    WHERE completed_at IS NOT NULL;
CREATE INDEX idx_orders_updated_at           ON orders(updated_at);
-- Composite for daily sales reports
CREATE INDEX idx_orders_store_status_date
    ON orders(store_id, status, created_at);
```

### 2.12 `order_items`

Line items within an order. Snapshot pricing at time of sale.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `order_id` | `UUID` | `NOT NULL REFERENCES orders(id) ON DELETE CASCADE` | |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id)` | |
| `variant_id` | `UUID` | `REFERENCES product_variants(id)` | |
| `product_name` | `VARCHAR(255)` | `NOT NULL` | Snapshot — product may be renamed later |
| `variant_name` | `VARCHAR(255)` | | Snapshot |
| `sku` | `VARCHAR(100)` | `NOT NULL` | Snapshot |
| `quantity` | `INTEGER` | `NOT NULL CHECK (quantity > 0)` | |
| `unit_price` | `NUMERIC(12,2)` | `NOT NULL CHECK (unit_price >= 0)` | Price at time of sale |
| `discount` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (discount >= 0)` | Line-level discount |
| `tax` | `NUMERIC(12,2)` | `NOT NULL DEFAULT 0 CHECK (tax >= 0)` | Computed tax |
| `tax_rate` | `NUMERIC(5,4)` | `NOT NULL DEFAULT 0` | Snapshot of rate applied |
| `total` | `NUMERIC(12,2)` | `NOT NULL CHECK (total >= 0)` | `(unit_price * quantity) - discount + tax` |
| `notes` | `VARCHAR(500)` | | Line item notes |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE order_items (
    id            UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id      UUID          NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id    UUID          NOT NULL REFERENCES products(id),
    variant_id    UUID          REFERENCES product_variants(id),
    product_name  VARCHAR(255)  NOT NULL,
    variant_name  VARCHAR(255),
    sku           VARCHAR(100)  NOT NULL,
    quantity      INTEGER       NOT NULL CHECK (quantity > 0),
    unit_price    NUMERIC(12,2) NOT NULL CHECK (unit_price >= 0),
    discount      NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (discount >= 0),
    tax           NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (tax >= 0),
    tax_rate      NUMERIC(5,4)  NOT NULL DEFAULT 0,
    total         NUMERIC(12,2) NOT NULL CHECK (total >= 0),
    notes         VARCHAR(500),
    created_at    TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_order_items_order_id   ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);
CREATE INDEX idx_order_items_variant_id ON order_items(variant_id) WHERE variant_id IS NOT NULL;
```

### 2.13 `payments`

Payment records — one order can have multiple payments (split tender).

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `order_id` | `UUID` | `NOT NULL REFERENCES orders(id) ON DELETE CASCADE` | |
| `method` | `VARCHAR(20)` | `NOT NULL CHECK (method IN ('cash','card','mobile_pay','other'))` | |
| `amount` | `NUMERIC(12,2)` | `NOT NULL CHECK (amount > 0)` | |
| `tendered` | `NUMERIC(12,2)` | | Cash tendered (for change calculation) |
| `change_amount` | `NUMERIC(12,2)` | `DEFAULT 0 CHECK (change_amount >= 0)` | Change given back |
| `reference` | `VARCHAR(255)` | | External transaction ref (card terminal, mobile pay) |
| `status` | `VARCHAR(20)` | `NOT NULL DEFAULT 'completed' CHECK (status IN ('pending','completed','failed','refunded'))` | |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE payments (
    id              UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID          NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    method          VARCHAR(20)   NOT NULL
                    CHECK (method IN ('cash','card','mobile_pay','other')),
    amount          NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    tendered        NUMERIC(12,2),
    change_amount   NUMERIC(12,2) DEFAULT 0 CHECK (change_amount >= 0),
    reference       VARCHAR(255),
    status          VARCHAR(20)   NOT NULL DEFAULT 'completed'
                    CHECK (status IN ('pending','completed','failed','refunded')),
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_payments_order_id ON payments(order_id);
CREATE INDEX idx_payments_method   ON payments(method);
CREATE INDEX idx_payments_status   ON payments(status);
```

### 2.14 `stock_movements`

Immutable ledger — current stock = `SUM(quantity)` per product/store.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `product_id` | `UUID` | `NOT NULL REFERENCES products(id)` | |
| `variant_id` | `UUID` | `REFERENCES product_variants(id)` | |
| `store_id` | `UUID` | `NOT NULL REFERENCES stores(id)` | |
| `user_id` | `UUID` | `NOT NULL` | Who performed the action |
| `type` | `VARCHAR(20)` | `NOT NULL CHECK (type IN ('sale','return','purchase','adjustment','transfer'))` | |
| `quantity` | `INTEGER` | `NOT NULL CHECK (quantity <> 0)` | Positive = in, Negative = out |
| `reason` | `VARCHAR(500)` | | Required for `adjustment` type |
| `reference_type` | `VARCHAR(255)` | | Polymorphic: `App\Models\Order`, etc. |
| `reference_id` | `UUID` | | FK to source document |
| `batch_number` | `VARCHAR(100)` | | Optional batch/lot tracking |
| `cost_per_unit` | `NUMERIC(12,2)` | `CHECK (cost_per_unit >= 0)` | Cost at time of movement |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | |

```sql
CREATE TABLE stock_movements (
    id              UUID          PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID          NOT NULL REFERENCES products(id),
    variant_id      UUID          REFERENCES product_variants(id),
    store_id        UUID          NOT NULL REFERENCES stores(id),
    user_id         UUID          NOT NULL,
    type            VARCHAR(20)   NOT NULL
                    CHECK (type IN ('sale','return','purchase','adjustment','transfer')),
    quantity        INTEGER       NOT NULL CHECK (quantity <> 0),
    reason          VARCHAR(500),
    reference_type  VARCHAR(255),
    reference_id    UUID,
    batch_number    VARCHAR(100),
    cost_per_unit   NUMERIC(12,2) CHECK (cost_per_unit >= 0),
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);

-- Current stock query: SUM(quantity) WHERE product_id AND store_id
CREATE INDEX idx_stock_movements_product_store
    ON stock_movements(product_id, store_id);

CREATE INDEX idx_stock_movements_variant_id ON stock_movements(variant_id)
    WHERE variant_id IS NOT NULL;
CREATE INDEX idx_stock_movements_store_id   ON stock_movements(store_id);
CREATE INDEX idx_stock_movements_type       ON stock_movements(type);
CREATE INDEX idx_stock_movements_reference  ON stock_movements(reference_type, reference_id)
    WHERE reference_type IS NOT NULL;
CREATE INDEX idx_stock_movements_created_at ON stock_movements(created_at);
CREATE INDEX idx_stock_movements_batch      ON stock_movements(batch_number)
    WHERE batch_number IS NOT NULL;
```

---

## 3. Enum Types

PostgreSQL native enums for reference. The schema uses `VARCHAR` + `CHECK` constraints so Laravel string-backed enums map directly without custom pg types.

| Enum | Values | Used In |
|------|--------|---------|
| `UserRole` | `cashier`, `manager`, `owner`, `superadmin` | `users.role` |
| `OrderStatus` | `pending`, `completed`, `voided`, `refunded` | `orders.status` |
| `PaymentMethod` | `cash`, `card`, `mobile_pay`, `other` | `payments.method` |
| `PaymentStatus` | `pending`, `completed`, `failed`, `refunded` | `payments.status` |
| `StockMovementType` | `sale`, `return`, `purchase`, `adjustment`, `transfer` | `stock_movements.type` |
| `DiscountType` | `percentage`, `fixed` | `discounts.type` |
| `RegisterStatus` | `active`, `inactive`, `maintenance` | `registers.status` |
| `CashDrawerOperationType` | `open`, `close`, `cash_in`, `cash_out`, `float` | `cash_drawer_operations.type` |
| `OrderSource` | `pos`, `admin`, `online` | `orders.source` |

---

## 4. Index Summary

### Performance-Critical Indexes

| Table | Index | Purpose |
|-------|-------|---------|
| `orders` | `(store_id, status, created_at)` | Daily sales reports |
| `orders` | `(idempotency_key) UNIQUE` | Duplicate order prevention |
| `orders` | `(store_id, order_number) UNIQUE` | Order number lookup |
| `stock_movements` | `(product_id, store_id)` | Current stock calculation |
| `products` | `(sku) UNIQUE` | SKU lookup |
| `products` | `(barcode) UNIQUE` | Barcode scan |
| `products` | `(updated_at)` | Delta sync |
| `categories` | `(updated_at)` | Delta sync |
| `shifts` | `(register_id) WHERE closed_at IS NULL` | One open shift per register |

### Partial Indexes (WHERE clause)

Used to keep index size small — only index rows that matter:

- `idx_products_is_active WHERE is_active = TRUE` — most queries filter active products
- `idx_products_deleted_at WHERE deleted_at IS NOT NULL` — only index soft-deleted rows
- `idx_orders_completed_at WHERE completed_at IS NOT NULL` — reporting queries
- `idx_orders_refund_reference_id WHERE refund_reference_id IS NOT NULL` — sparse refunds
- `idx_shifts_open_per_register WHERE closed_at IS NULL` — enforces one open shift per register

---

## 5. Audit Trail

### 5.1 `audit_logs` (Tenant Schema)

General-purpose audit trail for sensitive operations.

| Column | Type | Constraints | Notes |
|--------|------|-------------|-------|
| `id` | `UUID` | `PRIMARY KEY DEFAULT gen_random_uuid()` | |
| `user_id` | `UUID` | | Actor (`NULL` for system events) |
| `action` | `VARCHAR(50)` | `NOT NULL` | e.g. `created`, `updated`, `deleted`, `restored`, `login`, `refund` |
| `auditable_type` | `VARCHAR(255)` | `NOT NULL` | Model class (polymorphic) |
| `auditable_id` | `UUID` | `NOT NULL` | |
| `old_values` | `JSONB` | | Previous state (changed fields only) |
| `new_values` | `JSONB` | | New state (changed fields only) |
| `ip_address` | `INET` | | |
| `user_agent` | `VARCHAR(500)` | | |
| `metadata` | `JSONB` | `NOT NULL DEFAULT '{}'` | Extra context |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | Immutable — no `updated_at` |

```sql
CREATE TABLE audit_logs (
    id              UUID         PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID,
    action          VARCHAR(50)  NOT NULL,
    auditable_type  VARCHAR(255) NOT NULL,
    auditable_id    UUID         NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      VARCHAR(500),
    metadata        JSONB        NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_logs_auditable
    ON audit_logs(auditable_type, auditable_id);
CREATE INDEX idx_audit_logs_user_id    ON audit_logs(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_audit_logs_action     ON audit_logs(action);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
```

### Audit Policy

| Entity | Audited Actions |
|--------|----------------|
| `products` | create, update, delete, restore |
| `orders` | create, void, refund |
| `stock_movements` | create (all types) |
| `users` | create, update, delete, role change, login |
| `shifts` | open, close |
| `cash_drawer_operations` | all operations |
| `discounts` | create, update, delete |
| `tax_rates` | create, update, delete |
| `registers` | create, update, status change |

---

## Entity Relationship Diagram (Text)

```
tenants 1──* domains
tenants 1──* users

stores 1──* registers
stores 1──* stock_movements
stores 1──* orders

categories ?──* categories (parent)
categories 1──* products

tax_rates 1──* products

products 1──* product_variants
products 1──* order_items
products 1──* stock_movements

product_variants ?──* order_items
product_variants ?──* stock_movements

customers ?──* orders

registers 1──* shifts
registers ?──* orders

shifts 1──* cash_drawer_operations
shifts ?──* orders

orders 1──* order_items
orders 1──* payments
orders ?──1 orders (refund_reference)
orders ?──1 discounts

users ──* shifts
users ──* orders (cashier)
users ──* stock_movements
users ──* cash_drawer_operations
users ──* audit_logs
```
