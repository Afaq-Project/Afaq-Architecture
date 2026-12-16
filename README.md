# Afaq Architecture & Central Documentation

Central documentation repository for the **Afaq** platform. This repository is the single source of truth for **system-wide architecture**, **cross-service ADRs**, **platform charters**, and **inter-service contracts**.

> **Documentation Governance Rule:**
> - **Cross-service decisions, platform charters, and shared architecture** live here in `Afaq-Architecture`.
> - **Service-local implementation details, specs, LLDs, and internal reports** remain inside their respective service repositories.

---

## Platform Repositories

| Repository | Role | Documentation Scope |
| :--- | :--- | :--- |
| [`Afaq-Architecture`](https://github.com/Afaq-Project/Afaq-Architecture) | Central platform documentation & cross-service ADRs | System overview, charters, cross-service ADRs |
| [`Afaq-Database-service`](https://github.com/Afaq-Project/Afaq-Database-service) | Sole PostgreSQL schema, migrations, reference seeds & RBAC authority | DB requirements, HLD, LLD, migration & seed runbooks |
| [`Afaq-Prisma-Clients`](https://github.com/Afaq-Project/Afaq-Prisma-Clients) | Generated Prisma client artifacts (`dist/ts` for TypeScript, `dist/py` for Python) | Release tags (`ts-vX.Y.Z`, `py-vX.Y.Z`) — code only, no OS binaries |
| [`Afaq-Back-End`](https://github.com/Afaq-Project/Afaq-Back-End) | NestJS / TypeScript core API (`prisma@6.19.2`, role `afaq_backend_app`) | Feature specs (`specs/`), REST API docs, Postman collections |
| [`Afaq-AI-Service`](https://github.com/Afaq-Project/Afaq-AI-Service) | FastAPI / Python scraping, Feature 3 cleaning & matching (`prisma==0.15.0` + `asyncpg`, role `afaq_ai_app`) | Feature 3 cleaning wiki, scraping pipeline specs, QA & test reports |
| [`Afaq-Front`](https://github.com/Afaq-Project/Afaq-Front) | Frontend web application | UI architecture & frontend guides |

---

## Navigation Index

### Active Charters
- [Central Database Unification Charter & 7-Phase Roadmap](./charters/central-database-unification.md)

### Architecture
- [System Overview, Data Ownership & Security Boundaries](./architecture/system-overview.md)
- [Pact Contract Catalog & Governance](./architecture/pact-contracts.md)

### Cross-Service Architecture Decision Records (ADRs)
- [ADR 0001: Central Database Repository as Sole Schema Authority](./adr/0001-central-database-repository.md)
- [ADR 0002: Database Ownership, Conflict Resolution & Schema Conventions](./adr/0002-database-ownership-and-schema-conventions.md)
- [ADR 0003: Least-Privilege Database Roles & Seed Separation](./adr/0003-least-privilege-roles-and-seed-separation.md)
- [ADR 0004: Prisma Client Distribution (`Afaq-Prisma-Clients`) & Phase 1 Resolutions](./adr/0004-prisma-client-distribution-and-phase1-resolutions.md)
