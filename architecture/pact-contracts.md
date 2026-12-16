# Afaq Platform — Pact Contract Catalog & Governance

- **Last Updated:** 2026-12-16
- **Pact Specification Version:** `2.0.0`
- **Local Pact Broker:** `http://localhost:9292` (Docker container `pact-broker`, image `pactfoundation/pact-broker:latest`)
- **Related Docs:** [System Overview & Shared Data Boundaries](./system-overview.md)

---

## 1. Repository & Contract Inventory

An audit of `Afaq-AI-Service`, `Afaq-Back-End`, `Afaq-Database-service`, and `Afaq-Architecture` shows that **all existing executable Pact contracts and verification tests currently reside in `Afaq-AI-Service`**.

| Repository | Consumer | Provider | Contract / Artifact Path | Test / Script / CI Reference | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Afaq-AI-Service` | `afaq-ai-service-contract-guard` | `afaq-ai-service` | `pacts/afaq-ai-service-contract-guard-afaq-ai-service.json` (11 interactions) | `tests/contracts/test_pact_contracts.py`, `scripts/pact_check.sh`, `scripts/codespaces_test.sh` (`run_contracts`), `.github/workflows/pr-validation.yml` (`uv run pytest tests/ --cov=src`) | **Active** — Verified by pytest & published to local Pact Broker |
| `Afaq-AI-Service` | `afaq-main-service` | `afaq-ai-service` | `pacts/afaq-main-service-afaq-ai-service.json` (2 interactions) | *None* (not referenced by `test_pact_contracts.py` or `pact_check.sh`) | **Orphaned / Unpublished** — Present on disk only; not registered in Pact Broker |
| `Afaq-Back-End` | *None* | *None* | *None* (`specs/*/contracts/` contains static OpenAPI/Markdown design specs, not Pact files) | No Pact dependencies in `package.json`; no Pact steps in `.github/workflows/` | **Not Covered** |
| `Afaq-Database-service` | *None* | *None* | *None* | No Pact files, dependencies, or CI references | **N/A** (Schema/migration repo, no HTTP API) |
| `Afaq-Architecture` | *None* | *None* | `architecture/pact-contracts.md` (this catalog) | Documentation only | **Catalog** |

### Dependencies & Tooling Notes

- **`Afaq-AI-Service/pyproject.toml`**: Does **not** declare `pact-python`. Instead, `tests/contracts/test_pact_contracts.py` loads the Pact `2.0.0` JSON file directly and executes each interaction against the FastAPI `app` via `httpx.AsyncClient`, `pytest`, `pytest-asyncio`, FastAPI `dependency_overrides`, and `unittest.mock.patch`.
- **Host CLI**: `pact-broker-cli` (`v1.0.1`, installed at `/home/abood/.local/bin/pact-broker-cli`) is used by `scripts/pact_check.sh` alongside `curl` and `jq`.

---

## 2. Detailed Contract Interactions

### Matching Rules & Verification Semantics

Neither Pact JSON file currently defines explicit Pact `matchingRules` blocks. Verification in `Afaq-AI-Service/tests/contracts/test_pact_contracts.py` enforces:

1. **1:1 Route Completeness (`test_pact_contract_covers_every_application_api_route`)**: Every FastAPI application route (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, excluding `/openapi.json`, `/docs`, `/docs/oauth2-redirect`, and `/redoc`) must have a matching `(method, path)` entry in `pacts/afaq-ai-service-contract-guard-afaq-ai-service.json`. Path parameters are substituted with deterministic fixture UUIDs:
   - `operation_id` = `11111111-1111-4111-8111-111111111111`
   - `source_id` = `22222222-2222-4222-8222-222222222222`
2. **Exact Status & Declared Headers**: `response.status_code` must equal `response.status`, and every header declared in `response.headers` (e.g., `Content-Type: application/json`) must match exactly.
3. **Subset Body Matching (`_assert_contract_subset`)**:
   - **Objects (`dict`)**: Every key declared in the contract must exist in the actual JSON response and match recursively; **provider-added extra keys are allowed** (e.g., `validated_at`, `started_at`, `completed_at`, `aborted_at`).
   - **Arrays (`list`)**: Exact equality (`actual == expected`).
   - **Primitives (`str`, `int`, `float`, `bool`, `null`)**: Exact equality (`actual == expected`).

---

### 2.1 `afaq-ai-service-contract-guard` → `afaq-ai-service` (Active — 11 Interactions)

- **Source File:** `Afaq-AI-Service/pacts/afaq-ai-service-contract-guard-afaq-ai-service.json`
- **Pact Specification:** `2.0.0`
- **Explicit `matchingRules`:** None declared (verified via `_assert_contract_subset`)

#### Summary Table

| # | Method | Path | Query Params | Auth / Key Headers | Status | Provider State |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `GET` | `/health` | — | — | `200` | `database is healthy` |
| 2 | `POST` | `/api/v1/security/inspect-url` | — | `Content-Type`, `X-API-Key` | `200` | `safe URL validation result is available` |
| 3 | `POST` | `/api/v1/webhook/scrape-complete` | — | `Content-Type`, `X-API-Key` | `200` | `valid API key and scrape completion payload` |
| 4 | `POST` | `/api/v1/scrape/run` | — | `Content-Type`, `X-API-Key`, `Idempotency-Key` | `202` | `source is available and operation can be queued` |
| 5 | `GET` | `/api/v1/scrape/operations` | `limit=10`, `offset=0` | `X-API-Key` | `200` | `operation log is empty` |
| 6 | `GET` | `/api/v1/scrape/operations/latest` | — | `X-API-Key` | `200` | `no scrape operations exist` |
| 7 | `GET` | `/api/v1/scrape/operations/{operation_id}` | — | `X-API-Key` | `200` | `completed operation exists` |
| 8 | `POST` | `/api/v1/scrape/operations/{operation_id}/abort` | — | `X-API-Key` | `200` | `running operation exists with one source lock` |
| 9 | `POST` | `/api/v1/scrape/sources/{source_id}/abort` | — | `X-API-Key` | `200` | `source is currently locked by a scrape operation` |
| 10 | `POST` | `/api/v1/scrape/sources/onboard` | — | `Content-Type`, `X-API-Key` | `200` | `valid educational portal is reachable and source configuration is discovered` |
| 11 | `GET` | `/api/v1/scrape/dead-letter` | `entity_type=listings`, `limit=10`, `offset=0` | `X-API-Key` | `200` | `dead letter queue is empty` |

---

#### Interaction 1: Health Check
- **Description:** `health endpoint reports database connectivity`
- **Provider State:** `database is healthy`
- **Request:** `GET /health` (no headers, query, or body)
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "ok",
    "database": "connected"
  }
  ```

#### Interaction 2: Security URL Inspection
- **Description:** `security endpoint inspects a safe URL`
- **Provider State:** `safe URL validation result is available`
- **Request:** `POST /api/v1/security/inspect-url`
  - **Headers:** `Content-Type: application/json`, `X-API-Key: pact-test-key`
  - **Body:**
    ```json
    {
      "url": "https://example.edu/scholarships",
      "allow_redirects": true
    }
    ```
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "original_url": "https://example.edu/scholarships",
      "canonical_url": "https://example.edu/scholarships",
      "scheme": "https",
      "host": "example.edu",
      "port": 443,
      "resolved_ip": "203.0.113.10",
      "is_https": true,
      "redirect_hops": 0,
      "redirect_chain": [],
      "dns_pinned_rule": "MAP example.edu 203.0.113.10"
    },
    "message": "URL verified as safe."
  }
  ```

#### Interaction 3: Scrape Completion Webhook
- **Description:** `webhook receiver acknowledges scrape completion`
- **Provider State:** `valid API key and scrape completion payload`
- **Request:** `POST /api/v1/webhook/scrape-complete`
  - **Headers:** `Content-Type: application/json`, `X-API-Key: pact-test-key`
  - **Body:**
    ```json
    {
      "batch_id": "batch-contract-001",
      "total_opportunities": 2,
      "succeeded_sources": ["https://example.edu"],
      "failed_sources": []
    }
    ```
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "received",
    "batch_id": "batch-contract-001"
  }
  ```

#### Interaction 4: Trigger Scrape Operation
- **Description:** `scrape run accepts a source and returns an operation identifier`
- **Provider State:** `source is available and operation can be queued`
- **Request:** `POST /api/v1/scrape/run`
  - **Headers:** `Content-Type: application/json`, `X-API-Key: pact-test-key`, `Idempotency-Key: 33333333-3333-4333-8333-333333333333`
  - **Body:**
    ```json
    {
      "source_ids": ["22222222-2222-4222-8222-222222222222"]
    }
    ```
- **Response (`202`, `Content-Type: application/json`):**
  ```json
  {
    "status": "accepted",
    "operation_id": "11111111-1111-4111-8111-111111111111",
    "sources_queued": 1,
    "sources_skipped_locked": 0,
    "message": "Scrape operation started in background; a webhook notification will be dispatched on completion."
  }
  ```

#### Interaction 5: Paginated Operations Log
- **Description:** `operations endpoint returns a paginated operation log`
- **Provider State:** `operation log is empty`
- **Request:** `GET /api/v1/scrape/operations?limit=10&offset=0`
  - **Headers:** `X-API-Key: pact-test-key`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "total_count": 0,
      "limit": 10,
      "offset": 0,
      "operations": []
    },
    "message": "Operations log retrieved successfully."
  }
  ```

#### Interaction 6: Latest Scrape Operation (Empty Log)
- **Description:** `latest operation endpoint reports no operation when the log is empty`
- **Provider State:** `no scrape operations exist`
- **Request:** `GET /api/v1/scrape/operations/latest`
  - **Headers:** `X-API-Key: pact-test-key`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": null,
    "message": "No scraping operations have been executed yet."
  }
  ```

#### Interaction 7: Scrape Operation Status & Telemetry
- **Description:** `operation endpoint returns operation status and telemetry`
- **Provider State:** `completed operation exists`
- **Request:** `GET /api/v1/scrape/operations/11111111-1111-4111-8111-111111111111`
  - **Headers:** `X-API-Key: pact-test-key`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "operation_id": "11111111-1111-4111-8111-111111111111",
      "status": "completed",
      "is_currently_active": false,
      "triggered_by": "admin_api",
      "sources_attempted": ["22222222-2222-4222-8222-222222222222"],
      "sources_succeeded": ["22222222-2222-4222-8222-222222222222"],
      "sources_failed": [],
      "total_listings_found": 2,
      "total_details_extracted": 2,
      "total_files_downloaded": 1,
      "error_summary": {}
    },
    "message": "Operation status retrieved successfully."
  }
  ```

#### Interaction 8: Abort Scrape Operation
- **Description:** `abort endpoint confirms operation cancellation and lock release`
- **Provider State:** `running operation exists with one source lock`
- **Request:** `POST /api/v1/scrape/operations/11111111-1111-4111-8111-111111111111/abort`
  - **Headers:** `X-API-Key: pact-test-key`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "operation_id": "11111111-1111-4111-8111-111111111111",
      "status": "aborted",
      "sources_released": 1,
      "message": "Scrape operation aborted successfully. All acquired source locks have been released."
    },
    "message": "Operation aborted."
  }
  ```

#### Interaction 9: Abort Locked Source
- **Description:** `source abort confirms selective cancellation and lock release`
- **Provider State:** `source is currently locked by a scrape operation`
- **Request:** `POST /api/v1/scrape/sources/22222222-2222-4222-8222-222222222222/abort`
  - **Headers:** `X-API-Key: pact-test-key`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "source_id": "22222222-2222-4222-8222-222222222222",
      "is_locked": false,
      "status": "aborted",
      "message": "Source crawl halted successfully. Lock released."
    },
    "message": "Source halted."
  }
  ```

#### Interaction 10: Onboard New Scraping Source
- **Description:** `source onboarding returns discovered portal configuration`
- **Provider State:** `valid educational portal is reachable and source configuration is discovered`
- **Request:** `POST /api/v1/scrape/sources/onboard`
  - **Headers:** `Content-Type: application/json`, `X-API-Key: pact-test-key`
  - **Body:**
    ```json
    {
      "url": "https://example.edu/scholarships",
      "name": "Example Scholarships"
    }
    ```
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "source_id": "22222222-2222-4222-8222-222222222222",
      "domain": "example.edu",
      "site_name": "Example Scholarships",
      "supported_languages": ["en"],
      "pagination_type": "url_param",
      "pagination_config": {
        "param": "page",
        "step": 1
      },
      "ordering_strategy": "chronological_descending",
      "rate_limit_delay_sec": 1.0,
      "is_active": true
    },
    "message": "Source onboarded and technical configuration populated successfully."
  }
  ```

#### Interaction 11: Dead-Letter Failure Queue
- **Description:** `dead letter endpoint returns a paginated listing failure queue`
- **Provider State:** `dead letter queue is empty`
- **Request:** `GET /api/v1/scrape/dead-letter?entity_type=listings&limit=10&offset=0`
  - **Headers:** `X-API-Key: pact-test-key`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "success",
    "data": {
      "total_count": 0,
      "entity_type": "listings",
      "items": []
    },
    "message": "Dead letter items retrieved successfully."
  }
  ```

---

### 2.2 `afaq-main-service` → `afaq-ai-service` (Orphaned / Unpublished — 2 Interactions)

- **Source File:** `Afaq-AI-Service/pacts/afaq-main-service-afaq-ai-service.json`
- **Pact Specification:** `2.0.0`
- **Explicit `matchingRules`:** None declared
- **Verification Status:** Not executed by `tests/contracts/test_pact_contracts.py`, not published by `scripts/pact_check.sh`, and not present in the Pact Broker.

#### Interaction 1: Health Check
- **Description:** `a health check query to check service and database status`
- **Provider State:** `service and database are healthy`
- **Request:** `GET /health`
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "ok",
    "database": "connected"
  }
  ```

#### Interaction 2: Scrape Completion Webhook
- **Description:** `a notification that scraping has completed`
- **Provider State:** `valid API key and valid scrape complete payload`
- **Request:** `POST /api/v1/webhook/scrape-complete`
  - **Headers:** `Content-Type: application/json`, `X-API-Key: test-key`
  - **Body:**
    ```json
    {
      "batch_id": "batch-12345",
      "total_opportunities": 10,
      "succeeded_sources": ["https://almin7.com"],
      "failed_sources": []
    }
    ```
- **Response (`200`, `Content-Type: application/json`):**
  ```json
  {
    "status": "received",
    "batch_id": "batch-12345"
  }
  ```

---

## 3. Verification & Governance Workflow

### `Afaq-AI-Service/scripts/pact_check.sh` Pipeline

`scripts/pact_check.sh [VERSION] [BRANCH]` defaults `BROKER_URL` to `${PACT_BROKER_URL:-http://localhost:9292}`, `VERSION` to `${GITHUB_SHA:-$(git rev-parse --short HEAD)}`, and `BRANCH` to `${GITHUB_REF_NAME:-$(git branch --show-current)}`. It operates on `CONSUMER=afaq-ai-service-contract-guard`, `PROVIDER=afaq-ai-service`, and `PACT_FILE=pacts/afaq-ai-service-contract-guard-afaq-ai-service.json`:

1. **Local Pytest Contract Verification**:
   - Runs `uv run pytest tests/contracts/ -v`.
   - Enforces 1:1 route coverage against all FastAPI application routes and verifies all 11 interactions against the provider with mocked dependencies (`require_api_key`, `get_scraper_service`, `get_discovery_service`, `health.get_client`, and `LinkValidatorService.validate_url`).
2. **Publish Pact to Broker**:
   - Runs `pact-broker-cli publish --broker-base-url "$BROKER_URL" --consumer-app-version "$VERSION" --branch "$BRANCH" --validate --strict "$PACT_FILE"`.
3. **Record Provider Verification Result**:
   - Fetches `$BROKER_URL/pacts/provider/$PROVIDER/consumer/$CONSUMER/version/$VERSION` with `Accept: application/hal+json` and extracts `._links["pb:publish-verification-results"].href` via `jq`.
   - `POST`s `{ "success": true, "providerApplicationVersion": "$VERSION", "providerBranch": "$BRANCH", "executionDate": "<UTC ISO-8601>" }` to the HAL verification URL.
4. **`can-i-merge` Compatibility Gate**:
   - Runs `pact-broker-cli can-i-merge --broker-base-url "$BROKER_URL" --pacticipant "$PROVIDER" --version "$VERSION"`.
5. **`can-i-deploy` Gate (Test Environment — Dry Run)**:
   - Runs `pact-broker-cli can-i-deploy --pacticipant "$PROVIDER" --version "$VERSION" --to-environment test --broker-base-url "$BROKER_URL" --dry-run`.

### Local Pact Broker State Snapshot (2026-12-16)

- **Endpoint:** `http://localhost:9292` (HTTP Basic Auth enabled; unauthenticated requests return `401 Unauthorized`)
- **Environments:** `test` (`production: false`), `production` (`production: true`)
- **Registered Pacticipants:**

| Pacticipant | Display Name | `mainBranch` | Created At (UTC) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `afaq-ai-service` | `Afaq Ai Service` | `null` | `2026-12-16T11:48:42+00:00` | Active Afaq provider |
| `afaq-ai-service-contract-guard` | `Afaq Ai Service Contract Guard` | `null` | `2026-12-16T11:48:42+00:00` | Active Afaq internal consumer guard |
| `Example API` | `Example API` | `main` | `2026-11-30T11:48:11+00:00` | Default Pact Broker seed sample |
| `Example App` | `Example App` | `main` | `2026-11-30T11:48:11+00:00` | Default Pact Broker seed sample |

- **Latest Published Contract Versions & Matrix:**
  - `afaq-ai-service-contract-guard` v`ff81877` (branch `chore/ci-trigger-all-prs`) → `afaq-ai-service` v`ff81877` (`providerBranch: null`): published and verified `2026-12-16T11:48:42+00:00`, `verificationSuccess: true`, matrix `deployable: true` (`All required verification results are published and successful`).
  - `Example App` v`5556b8149bf8bac76bc30f50a8a2dd4c22c85f30` → `Example API`: published `2026-12-15T23:48:13+00:00` (default broker sample).

---

## 4. Current Coverage & Gaps

### Covered Boundaries
- **`afaq-ai-service-contract-guard` → `afaq-ai-service` (Internal API Guard):** Full route coverage (11/11 FastAPI endpoints) verified in `Afaq-AI-Service` via pytest (`tests/contracts/test_pact_contracts.py`), runnable locally via `scripts/codespaces_test.sh` and `scripts/pact_check.sh`, and executed in GitHub Actions PR validation (`uv run pytest tests/ --cov=src`).

### Identified Gaps
1. **No Pact Coverage in `Afaq-Back-End`:** `Afaq-Back-End` currently has zero Pact tests, zero `@pact-foundation/pact` dependencies in `package.json`, and zero Pact CI steps. Its `specs/*/contracts/` files are static Markdown/OpenAPI specifications rather than executable Pact contracts.
2. **No True Cross-Service Consumer-Driven Contracts:** The only verified contract is self-hosted inside `Afaq-AI-Service` (`afaq-ai-service-contract-guard`). Neither `Afaq-Back-End` → `Afaq-AI-Service` nor `Afaq-Front` → `Afaq-Back-End` has live consumer-generated Pact contracts.
3. **Orphaned `afaq-main-service` Pact File:** `Afaq-AI-Service/pacts/afaq-main-service-afaq-ai-service.json` is not verified in pytest, not published by `scripts/pact_check.sh`, and not registered in the Pact Broker.
4. **No Declarative Pact `matchingRules`:** Both JSON contracts rely on exact fixture values and a custom subset helper (`_assert_contract_subset`) rather than Pact type/regex matchers (e.g., UUID, ISO-8601 timestamp, array-element matchers).
5. **Broker Gate Not Wired in GitHub Actions CI:** `Afaq-AI-Service/.github/workflows/pr-validation.yml` runs `pytest tests/` locally against the committed JSON file, but does not invoke `scripts/pact_check.sh`, publish pacts/verifications to the Pact Broker, or enforce `can-i-merge` / `can-i-deploy`.
6. **Broker Script Operational Caveats:**
   - The local Pact Broker enforces HTTP Basic Auth, whereas `scripts/pact_check.sh` Step 3 (`curl`) does not explicitly pass credentials (requiring `.netrc` or auth flags when running against an authenticated broker).
   - `can-i-deploy` in Step 5 runs with `--dry-run`.
   - Neither `afaq-ai-service` nor `afaq-ai-service-contract-guard` currently has `mainBranch` configured on the Pact Broker (`mainBranch: null`), which limits branch-aware `can-i-merge` checks against `main`.
