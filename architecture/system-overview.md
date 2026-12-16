# Afaq Platform — System Overview & Shared Data Boundaries

- **Last Updated:** 2026-12-16
- **Governing ADRs:** [ADR 0001](../adr/0001-central-database-repository.md), [ADR 0002](../adr/0002-database-ownership-and-schema-conventions.md), [ADR 0003](../adr/0003-least-privilege-roles-and-seed-separation.md), [ADR 0004](../adr/0004-prisma-client-distribution-and-phase1-resolutions.md)

---

## 1. High-Level Topology

```mermaid
flowchart TB
    subgraph Governance["Schema & Client Authority"]
        DBRepo["Afaq-Database-service\n(Canonical schema.prisma, migrations/, seeds/, roles/)"]
        ClientsRepo["Afaq-Prisma-Clients\n(dist/ts @ ts-vX.Y.Z | dist/py @ py-vX.Y.Z)"]
    end

    subgraph Runtime["Application Services (DML-Only)"]
        Front["Afaq-Front"]
        Backend["Afaq-Back-End (NestJS / TS)\nprisma@6.19.2 | Role: afaq_backend_app"]
        AI["Afaq-AI-Service (FastAPI / Python)\nprisma==0.15.0 + asyncpg | Role: afaq_ai_app"]
    end

    DB[("Unified PostgreSQL 16\n(citext, vector, pg_trgm)")]

    DBRepo -->|"CI: migrate deploy + seeds + grants\n(Role: afaq_migrator)"| DB
    DBRepo -->|"Publishes code-only clients"| ClientsRepo
    ClientsRepo -->|"dist/ts"| Backend
    ClientsRepo -->|"dist/py"| AI

    Front -->|"REST API"| Backend
    Backend -->|"DML (Core/Drafts) + SELECT (Ref/Opportunities/MatchScores)"| DB
    AI -->|"DML (Scraping/Cleaning/Opportunities/MatchScores) + SELECT (Ref/v_user_profiles_matching)"| DB
```

---

## 2. Logical Data Domains & Ownership

| Domain | Tables / Views | Primary Writer | Readers |
| :--- | :--- | :--- | :--- |
| **Auth, Users & Billing** | `users`, `roles`, `user_roles`, `oauth_identities`, `invitations`, `subscriptions`, `payments`, `notifications` | `Afaq-Back-End` | `Afaq-Back-End` |
| **User Profiles & Docs** | `user_profiles`, `user_educations`, `user_languages`, `user_test_results`, `user_special_statuses`, `user_target_degrees`, `user_target_majors`, `user_target_institutions`, `documents` | `Afaq-Back-End` | `Afaq-Back-End`; `Afaq-AI-Service` reads non-PII `v_user_profiles_matching` + matching child tables only |
| **Drafts & AI Assistant** | `draft_spaces`, `draft_pages`, `draft_page_versions`, `draft_attachments`, `draft_tags`, `draft_page_tags`, `draft_templates`, `ai_conversations`, `ai_messages`, `ai_configs`, `ai_message_embeddings`, `ai_edit_proposals` | `Afaq-Back-End` | `Afaq-Back-End` |
| **Shared Reference & Ops** | `countries`, `cities`, `institutions`, `major_categories`, `majors`, `education_levels`, `marital_statuses`, `special_statuses`, `standardized_tests`, `languages_master`, `proficiency_levels`, `document_types`, `notification_types`, `opportunity_types`, `system_settings`, `change_log` | `Afaq-Database-service` seeds / `Afaq-Back-End` (admin ops) | `Afaq-Back-End`, `Afaq-AI-Service` |
| **Scraping & Service Auth** | `sources`, `source_configs`, `scraping_templates`, `scrape_operations`, `raw_listings`, `raw_grant_details`, `api_keys` | `Afaq-AI-Service` | `Afaq-AI-Service` |
| **Feature 3 Cleaning & Opportunities** | `opportunity_cleaning_states`, `opportunities`, `cleaning_results`, `opportunity_countries`, `opportunity_cities`, `opportunity_education_levels`, `opportunity_majors`, `opportunity_special_statuses` | `Afaq-AI-Service` | `Afaq-AI-Service`, `Afaq-Back-End` (`SELECT` on `opportunities` & junctions) |
| **Matching & User Saves** | `match_scores`, `saved_opportunities` | `Afaq-AI-Service` (`match_scores`), `Afaq-Back-End` (`saved_opportunities`) | Both (scoped per table) |

---

## 3. PostgreSQL Least-Privilege Role Summary

- **`afaq_migrator` (CI/CD Only):** Full DDL, extensions, migrations, and reference seeding. Never mounted in app containers.
- **`afaq_backend_app` (`Afaq-Back-End`):** Zero DDL. DML on core/profile/draft/billing/saves/settings; `SELECT` on reference tables, `opportunities`, `opportunity_*`, and `match_scores`; explicitly denied scraping, cleaning, and `api_keys`.
- **`afaq_ai_app` (`Afaq-AI-Service`):** Zero DDL. DML on scraping, cleaning, `opportunities`, `opportunity_*`, `match_scores`; `SELECT` + `UPDATE(last_used_at)` on `api_keys`; `SELECT` on reference tables, `system_settings`, `v_user_profiles_matching`, and matching child tables; explicitly denied `users`, `oauth_identities`, `ai_configs`, billing, drafts, documents, and PII columns of `user_profiles`.
