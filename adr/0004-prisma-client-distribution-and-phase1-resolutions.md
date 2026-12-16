# ADR 0004: Prisma Client Distribution (`Afaq-Prisma-Clients`) and Phase 1 Conflict Resolutions

- **Status:** Accepted
- **Date:** 2026-12-16
- **Related Documents:**
  - [Central Database Unification Charter](../charters/central-database-unification.md)
  - [ADR 0001](./0001-central-database-repository.md) | [ADR 0002](./0002-database-ownership-and-schema-conventions.md) | [ADR 0003](./0003-least-privilege-roles-and-seed-separation.md)

---

## Context

During Phase 1 of the central database unification effort, we audited 18 cross-repository clashes across `Afaq-Back-End`, `Afaq-AI-Service`, and `Afaq-Database-service`, plus 4 additional technical edge cases discovered directly in the codebases:

1. **Client Distribution Across Separate Repositories:** Removing local `prisma/` directories from `Afaq-Back-End` and `Afaq-AI-Service` requires a reliable, low-friction way to distribute generated Prisma client artifacts for both TypeScript (`prisma@6.19.2`) and Python (`prisma-client-py==0.15.0`, internal engine `5.17.0`). GitHub Packages does not natively host Python PyPI wheels and adds unnecessary registry auth complexity.
2. **Package Manager Standardization:** `Afaq-Database-service` will use **`npm`** (matching standard Node tooling on the server) rather than `pnpm`.
3. **Reference Data Size vs. CI Determinism:** `Afaq-Back-End/scripts/load-reference-data.ts` downloads large live datasets from external URLs (GitHub, GeoNames `cities1000.zip`, Hipo, NCES) at runtime, making CI brittle while committing full raw datasets into Git would bloat the repository.
4. **Referential Integrity (`ON DELETE`) Clash:** `Afaq-AI-Service/prisma/schema.prisma` sets `onDelete: Cascade` on `Source -> RawGrantDetail` and `ScrapeOperation -> RawGrantDetail`, contradicting Feature 3's `ON DELETE RESTRICT` constraints on downstream cleaning and opportunity tables.
5. **Timestamp Consistency:** Core backend and Feature 3 tables use `TIMESTAMPTZ(6)`, whereas scraping tables in `Afaq-AI-Service/prisma/schema.prisma` use timezone-naive `TIMESTAMP`, creating timezone drift risks in reconciliation sweeps.
6. **Prisma Extensions & `migrate diff` Limitations:** `Afaq-Back-End/prisma/schema.prisma` declares only `extensions = [vector]` (missing `citext` and `pg_trgm`). Furthermore, `prisma migrate diff --exit-code` cannot natively represent PostgreSQL partial indexes (`WHERE ...`), `CHECK` constraints, `HNSW` vector indexes, `pg_trgm` GIN indexes, or SQL views (`v_user_profiles_matching`), which would cause false-positive drift failures if used as the sole schema integrity check.

All decisions below were evaluated against the project's governing constraints: **minimal breaking changes**, **keeping `Afaq-AI-Service` unchanged wherever possible**, **pragmatic value-over-perfection**, and **incremental, testable phases**.

---

## Decisions

### 1. Dedicated Client Distribution Repository (`Afaq-Project/Afaq-Prisma-Clients`)
- Publish generated Prisma client artifacts to [`Afaq-Project/Afaq-Prisma-Clients`](https://github.com/Afaq-Project/Afaq-Prisma-Clients) using **two dedicated branches** and **branch-prefixed release tags**:
  - **`dist/ts`** — TypeScript client artifact (`prisma@6.19.2`), tagged as `ts-vX.Y.Z`.
  - **`dist/py`** — Python client / projected schema artifact (`prisma-client-py==0.15.0`), tagged as `py-vX.Y.Z`.
- **Code-Only Policy (No OS Binaries in Git):** Only code/schema files are committed to `Afaq-Prisma-Clients`. Each service's Docker container fetches/generates its OS-specific Prisma Query Engine binary at container build time using its pinned Prisma version (`6.19.2` in `Afaq-Back-End`, `0.15.0` / `5.17.0` in `Afaq-AI-Service`).
- **Schema Projection:** `Afaq-Database-service` remains the single hand-edited source (`prisma/schema.prisma`), and deterministically generates `prisma/schema.python.prisma` (stripping `postgresqlExtensions` and `AiMessageEmbeddings`) via `scripts/project-python-schema.ts`, verified in CI with `prisma==0.15.0`.

### 2. Curated Small Reference Snapshot for CI/Test + Full Loader for Production
- Separate dev/test user fixtures (`seed-dev-fixtures.ts`, strictly fail-closed to loopback + `*_test` DBs) from reference seeding (`seed-reference.ts`).
- Commit a **small, referentially complete test snapshot** inside `Afaq-Database-service/prisma/data/` (covering all required taxonomies, `opportunity_types`, `system_settings`, plus a curated subset of `countries`, `cities`, `institutions`, `major_categories`, and `majors`) so CI and local tests run 100% offline, deterministically, and fast.
- Keep the **full reference loader** for production deployments, loading complete datasets idempotently (`ON CONFLICT DO UPDATE` / `DO NOTHING`).

### 3. Standardize `ON DELETE RESTRICT` on `RawGrantDetail` Provenance
- Replace `onDelete: Cascade` with `onDelete: Restrict` on `Source -> RawGrantDetail` and `ScrapeOperation -> RawGrantDetail` in the canonical schema to align with Feature 3's downstream `RESTRICT` guarantees.
- Any affected deletion test in `Afaq-AI-Service` (if any exists) will be audited and resolved minimally during Phase 3.

### 4. Unify Scraping Timestamps to `TIMESTAMPTZ(6)`
- Standardize all `DateTime` columns on scraping models (`sources`, `source_configs`, `scraping_templates`, `scrape_operations`, `raw_listings`, `raw_grant_details`, `api_keys`) to `@db.Timestamptz(6)` in the greenfield central schema so all domains share consistent timezone-aware timestamps.

### 5. Enforce 3-Role Security Model + Dedicated PostgreSQL Catalog & RBAC Verification
- Apply the 3-role least-privilege model (`afaq_migrator`, `afaq_backend_app`, `afaq_ai_app`) and the non-PII `v_user_profiles_matching` view starting in Phase 2 (`sql/views/` and `sql/roles/`).
- Declare all three extensions explicitly in `prisma/schema.prisma`: `extensions = [citext, vector, pg_trgm]`.
- Pair `prisma validate` and fresh `prisma migrate deploy` with a **dedicated PostgreSQL integration test suite** (`pgvector/pgvector:pg16`) that inspects `pg_catalog` / `information_schema` to assert all tables, extensions, partial/GIN/HNSW indexes, `CHECK` constraints, `v_user_profiles_matching`, and RBAC `42501` denials rather than relying blindly on `prisma migrate diff --exit-code`.

### 6. Standardize on `npm` in `Afaq-Database-service`
- Use `npm` (`package-lock.json`) for `Afaq-Database-service` scripts, tooling, and CI workflows.

---

## Alternatives Considered

- **GitHub Packages for Client Distribution:** Rejected because GitHub Packages does not natively support Python PyPI wheels and adds unnecessary registry auth overhead compared to `Afaq-Prisma-Clients` (`dist/ts`, `dist/py`).
- **Upgrading `prisma-client-py` to Prisma 6 or Replacing It in `Afaq-AI-Service`:** Rejected because `prisma-client-py 0.15.0` is coupled to Prisma `5.17.0` (no Prisma 6 release exists), and rewriting `Afaq-AI-Service` violates the constraint to keep `Afaq-AI-Service` unchanged.
- **Committing Full GeoNames/NCES/Hipo Datasets to Git:** Rejected due to repository bloat; mitigated by the small referentially complete test snapshot + full production loader.

---

## Consequences

### Positive
- Zero external package registry overhead; works natively with `npm`/`pnpm` and `uv` across Linux/macOS/Docker without OS binary conflicts.
- `Afaq-AI-Service` business logic remains completely untouched.
- Fast, deterministic, offline CI validation on `pgvector/pgvector:pg16` with real PostgreSQL catalog and RBAC verification.

### Trade-offs & Follow-ups
- Release automation in `Afaq-Database-service` must consistently tag `dist/ts` as `ts-vX.Y.Z` and `dist/py` as `py-vX.Y.Z`.
- Consuming Dockerfiles must pin exact Prisma versions (`6.19.2` in `Afaq-Back-End`, `0.15.0` in `Afaq-AI-Service`) so container-fetched query engines match the distributed code.
