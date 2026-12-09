# 🔗 CRM Webhook Sync Bridge (`crm-webhook-sync-bridge`)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![Storage: SQLite](https://img.shields.io/badge/Storage-SQLite-003B57.svg)](https://www.sqlite.org/)
[![License: Proprietary Commercial](https://img.shields.io/badge/License-Proprietary%20Commercial-blue.svg)](#-commercial-licensing--deployment)

> **Public Architecture & Showcase Repository:** This repository presents the architecture, capabilities, and API/CLI previews of the commercial `crm-webhook-sync-bridge` package. Source code is maintained privately and provided under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

An auditable **FastAPI webhook ingestion, normalization, and retry/Dead-Letter Queue (DLQ) middleware** written in Python. It verifies constant-time **HMAC-SHA256** signatures, deduplicates repeated deliveries against a persistent **SQLite** audit ledger, maps heterogeneous payloads (payment gateways, dropship partner sheets, and landing-page forms) into a canonical `UnifiedCRMEvent`, and exposes REST endpoints and a CLI runner to inspect, retry, and replay failed deliveries.

---

## 🎯 Who It Is For

Designed for **e-commerce operators, digital product businesses, dropshipping networks, and B2B operations teams** connecting external webhook senders to internal CRMs or fulfillment pipelines:
- **Prevent spoofed orders & fake payment callbacks** with constant-time `X-Webhook-Signature` (`sha256=<hex>`) verification before any mapping or downstream action occurs.
- **Eliminate duplicate CRM deals & double access grants** when payment providers retry webhook deliveries after network jitter.
- **Normalize multi-channel payloads** from payment gateways, partner order sheets, and web lead forms into one validated Pydantic v2 schema (`UnifiedCRMEvent`).
- **Survive transient CRM outages** by capturing failed deliveries in a `retry_pending` queue, escalating exhausted events to a `dead_letter` queue (DLQ), and replaying them via REST API or CLI.

---

## ✨ Key Features

- **Constant-Time HMAC-SHA256 Verification (`security.py`)**:
  - Validates the `X-Webhook-Signature: sha256=<hex>` header using `hmac.compare_digest` over either the raw HTTP request bytes or canonical compact JSON (`sort_keys=True, separators=(",", ":")`).
  - Missing or forged signatures return `HTTP 401 Unauthorized` and are recorded in the SQLite audit log as `rejected_signature` under a timestamp-suffixed audit ID so tampered traffic never overwrites legitimate event records.
- **Deterministic Idempotency & Deduplication (`mapper.py`, `storage.py`)**:
  - Derives a deterministic `event_id` (`{source_type}:{id}`) from `event_id`, `orderReference`, `lead_id`, or `order_no`, falling back to a 16-character SHA-256 digest of the canonical JSON payload.
  - Repeated deliveries of an already `delivered` event return `duplicate_ignored` immediately without re-running downstream delivery.
  - Also bundles `RedisIdempotencyManager` (`SET crm_bridge:idempotency:{event_id} 1 NX EX 86400` with automatic in-memory TTL fallback when Redis is not installed or unreachable) for custom high-concurrency deployments.
- **Multi-Source Payload Normalization (`mapper.py` -> `UnifiedCRMEvent`)**:
  - Normalizes heterogeneous JSON webhooks into a 13-field `UnifiedCRMEvent` (`event_id`, `source_type`, `order_or_lead_ref`, `customer_name`, `customer_email`, `customer_phone`, `product_or_offer`, `gross_amount`, `partner_payout`, `currency`, `payment_status`, `grant_telegram_access`, `tracking_number`):
    - `payment_gateway`: maps `Approved` / `paid` / `succeeded` / `completed` transactions to `payment_status="paid"` and sets `grant_telegram_access=True`.
    - `dropship_sheet_sync`: computes `partner_payout = max(0.0, selling_price - drop_price)` and extracts `tracking_ttn` into `tracking_number` (default currency `UAH`).
    - `landing_form` (default fallback): captures web leads (`lead_id`, `name`, `email`, `phone`, `product_slug`, `budget`) with `payment_status="lead_captured"`.
- **Retry Queue, Dead-Letter Queue & Manual Replay (`service.py`)**:
  - Failed deliveries enter `retry_pending` and promote to `dead_letter` once `attempt_count >= MAX_RETRY_ATTEMPTS` (default `3`).
  - On-demand retry sweeps run via `POST /events/retry-pending` or `python -m crm_webhook_sync_bridge.cli --retry-pending`.
  - Operators can manually replay `retry_pending` or `dead_letter` events via `POST /events/{event_id}/replay` (`HTTP 409 Conflict` protects `delivered` and `rejected_signature` records from invalid replay).
- **Built-In Outage Simulation & Operational Telemetry (`main.py`, `cli.py`)**:
  - Supports per-payload outage simulation (`"_simulate_fail": true`) and service-wide `simulate_downstream_outage` testing without external dependencies.
  - Exposes `GET /metrics` for total ingested count, delivered count, DLQ depth, signature rejections, skipped duplicates, and delivery success rate percentage.

---

## 🏗 System Architecture

```mermaid
flowchart LR
    subgraph Sources["External Webhook Senders"]
        PG["Payment Gateway\n(payment_gateway)"]
        DS["Dropship Sheet Sync\n(dropship_sheet_sync)"]
        LF["Landing Form / Generic\n(landing_form)"]
    end

    subgraph Core["FastAPI Bridge Engine (src/crm_webhook_sync_bridge)"]
        API["FastAPI Router\n(main.py / api.py)"]
        SEC["HMAC-SHA256 Verifier\n(security.py)"]
        SVC["WebhookBridgeService\n(service.py)"]
        MAP["Source Field Mapper\n(mapper.py -> UnifiedCRMEvent)"]
    end

    subgraph StorageAndOps["Persistence & Operator Controls"]
        DB[("BridgeStorage SQLite\n(webhook_events table)")]
        REDIS["RedisIdempotencyManager\n(Redis SET NX / Memory Fallback)"]
        OPS["REST Inspection, Metrics,\nRetry Sweep & DLQ Replay"]
        CLI["CLI Demo & Retry Runner\n(cli.py)"]
    end

    PG --> API
    DS --> API
    LF --> API
    API --> SVC
    SVC --> SEC
    SVC --> MAP
    SVC --> DB
    DB --- REDIS
    OPS --> API
    CLI --> SVC
```

---

## 🔄 Webhook Ingestion, Retry & DLQ Data Flow

```mermaid
sequenceDiagram
    participant S as Webhook Sender
    participant A as FastAPI (/webhooks/{source_type})
    participant V as security.py (HMAC-SHA256)
    participant B as WebhookBridgeService
    participant M as mapper.py
    participant DB as BridgeStorage (SQLite)

    S->>A: POST JSON + X-Webhook-Signature
    A->>B: ingest_webhook(source_type, payload, sig, raw_body)
    B->>V: verify_hmac_signature(raw_body or canonical JSON)
    alt Invalid or missing signature
        B->>DB: upsert_event(status="rejected_signature")
        A-->>S: HTTP 401 Unauthorized
    else Valid signature
        B->>DB: get_event(event_id)
        alt Already delivered
            A-->>S: HTTP 200 (status="duplicate_ignored")
        else New or pending event
            B->>M: map_payload_to_unified_event()
            M-->>B: UnifiedCRMEvent
            alt Downstream healthy
                B->>DB: upsert_event(status="delivered")
                A-->>S: HTTP 200 (status="delivered")
            else Downstream timeout / simulated outage
                B->>DB: upsert_event(status="retry_pending" or "dead_letter")
                A-->>S: HTTP 200 (queued for retry / DLQ)
            end
        end
    end
```

Every ingested webhook resolves to one of five `DeliveryStatus` values: `delivered`, `retry_pending`, `dead_letter`, `duplicate_ignored`, or `rejected_signature`.

---

## 🌐 REST API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/` | Redirects directly to the interactive Swagger UI (`/docs`). |
| `GET` | `/health` | Container health check (`{"status": "ok", "service": "crm-webhook-sync-bridge", "version": "2.0.0"}`). |
| `POST` | `/webhooks/{source_type}` | Verify `X-Webhook-Signature`, deduplicate, map to `UnifiedCRMEvent`, and persist audit record (`401` on invalid HMAC). |
| `GET` | `/events` | List persisted `WebhookAuditRecord` entries (ordered newest first), with optional `?status_filter=` query parameter. |
| `GET` | `/metrics` | Aggregate telemetry (`total_webhooks_ingested`, `delivered_count`, `dead_letter_queue_count`, `signature_rejections`, `duplicate_events_skipped`, `success_rate_pct`). |
| `POST` | `/events/retry-pending` | Trigger an immediate retry sweep across all `retry_pending` events. |
| `POST` | `/events/{event_id}/replay` | Manually replay a `dead_letter` or `retry_pending` event (`404` if missing, `409` if not failed). |

Interactive OpenAPI 3.1 documentation is served at `/docs` (Swagger UI, pre-populated with a signed example webhook using the default demo secret) and `/redoc`.

---

## 🚀 Quick Start (Licensed Package Deployment)

> The commands below apply after receiving access to the licensed source package or private repository. This public repository contains documentation and visual previews only.

### 1. Set Up Environment & Install Dependencies

From the root directory of the delivered source package:

```bash
python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
pip install -e .   # installs `src/crm_webhook_sync_bridge` in editable mode
cp .env.example .env
```

Replace `WEBHOOK_HMAC_SECRET` in `.env` with a strong secret before exposing the API outside local testing.

### 2. Start the FastAPI Server

```bash
uvicorn crm_webhook_sync_bridge.main:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000/docs` to inspect schemas and test signed webhooks directly in Swagger UI.

### 3. Run the 5-Event CLI Simulation & Retry Sweep

```bash
# Simulate 5 webhook deliveries (approved payment, exact duplicate, tampered HMAC, dropship sync, transient outage):
python -m crm_webhook_sync_bridge.cli --run-demo

# Sweep RETRY_PENDING events and promote recovered deliveries to DELIVERED:
python -m crm_webhook_sync_bridge.cli --retry-pending
```

Available CLI flags (`python -m crm_webhook_sync_bridge.cli --help`):
- `--run-demo` — clears the demo database and runs the 5-scenario simulation across `payment_gateway`, `dropship_sheet_sync`, and `landing_form`.
- `--retry-pending` — runs the retry worker over all `RETRY_PENDING` records in SQLite.

### 4. Run with Docker

```bash
# Standalone container (FastAPI + local SQLite volume):
docker build -t crm-webhook-sync-bridge .
docker run --rm -p 8000:8000 -v "${PWD}/data:/app/data" --env-file .env crm-webhook-sync-bridge

# Or launch the multi-container stack (FastAPI + Redis 7 + PostgreSQL 16):
docker compose up --build
```

---

## ⚙️ Configuration (`.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `WEBHOOK_HMAC_SECRET` | `demo_bridge_hmac_secret_2026` | Shared secret used for HMAC-SHA256 verification (`X-Webhook-Signature`). Replace with a high-entropy secret in production (do not set to an empty value). |
| `BRIDGE_DB_PATH` | `data/webhook_bridge.db` | SQLite database file path used by `BridgeStorage` for the audit ledger, retry queue, and DLQ. |
| `MAX_RETRY_ATTEMPTS` | `3` | Maximum failed delivery attempts before a `retry_pending` event transitions to `dead_letter`. |
| `DOWNSTREAM_CRM_URL` | `""` (empty) | Configuration field reserved for custom outbound HTTP CRM connectors (core runs in local sandbox delivery mode). |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL for `RedisIdempotencyManager` (falls back to in-memory TTL cache when Redis is unavailable). |
| `DATABASE_URL` | `sqlite:///data/webhook_bridge.db` | Connection URL loaded into `BridgeConfig` and `docker-compose.yml` for custom SQL storage adapters. |

---

## 🖥 Sample CLI Output

```text
$ python -m crm_webhook_sync_bridge.cli --run-demo --retry-pending
=== CRM Webhook Sync Bridge — Audit Ledger ===
  [RETRY_PENDING     ] landing_form:LEAD-5501           | Source: landing_form        | Attempts: 1 | Note: Downstream CRM timeout (attempt 1/3).
  [DELIVERED         ] dropship_sheet_sync:DS-2027-0104 | Source: dropship_sheet_sync | Attempts: 1 | Partner Payout: 750.00 UAH
  [REJECTED_SIGNATURE] payment_gateway:WFP-2026-HACK:rejected:094427 | Source: payment_gateway     | Attempts: 1 | Note: Invalid or missing X-Webhook-Signature HMAC-SHA256 header.
  [DELIVERED         ] payment_gateway:WFP-2026-901     | Source: payment_gateway     | Attempts: 1 | TG Access: True

Retried 1 pending event(s):
  -> landing_form:LEAD-5501 is now DELIVERED (attempts=2)
```

*(During `--run-demo`, the exact duplicate replay of `payment_gateway:WFP-2026-901` is intercepted as `DUPLICATE_IGNORED` without mutating or duplicating the persisted `DELIVERED` ledger row.)*

---

## 🧪 Running Tests & Linter

```bash
pytest -v
ruff check src tests
```

---

## 📌 Known Limitations & Custom Integrations

- **Sandbox Delivery Stage in Core**: The core package validates, deduplicates, normalizes, and persists events locally without making outbound HTTP calls to third-party CRMs (`DOWNSTREAM_CRM_URL` is a configuration hook for custom connectors).
- **SQLite Default Persistence**: `BridgeStorage` stores the audit log in SQLite (`BRIDGE_DB_PATH`). While `RedisIdempotencyManager` and `docker-compose.yml` (Redis 7 + PostgreSQL 16) are included in the repository scaffold, wiring `RedisIdempotencyManager` into the main ingestion path or swapping `BridgeStorage` to async PostgreSQL is performed per deployment when horizontal scaling is required.
- **Custom Integrations Available on Request**:
  - **Downstream CRM connectors**: KeyCRM, SalesDrive, HubSpot, Pipedrive, or custom internal REST APIs.
  - **Provider-specific signature & payload adapters**: Monobank, Stripe, LiqPay, WayForPay, Shopify, and custom webhook senders.
  - **Background retry schedulers** with exponential backoff and alerting webhooks.

---

## 🖼️ User Interface & System Preview

*Captured directly from the FastAPI OpenAPI/Swagger UI, live retry-queue REST responses, CLI runner, and automated pytest suite.*

![FastAPI Swagger UI v2.0.0 showing endpoints and schemas](screenshots/03_api_docs.png)

![GET /events?status_filter=retry_pending showing an event queued after a simulated CRM timeout](screenshots/03_api_call1_get-events-retry-pending.png)

![POST /events/retry-pending re-delivering the queued event on attempt 2](screenshots/03_api_call2_post-events-retry-pending.png)

![CLI help output listing --run-demo and --retry-pending options](screenshots/04_cli_1.png)

![Automated test suite output: 7 pytest checks passing](screenshots/01_tests.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This production module is developed and maintained by **Nataliia Zyma**.

The core engine is closed-source proprietary software available for **commercial licensing**, **custom enterprise integration**, or **turnkey business deployment**:
- **Direct Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)
- **Turnkey Integration:** Full setup with your existing infrastructure, payment/CRM connectors, custom business rules, and SLA monitoring within 48–72 hours.
- **SLA & Response:** Enterprise inquiries are reviewed and answered within 2–4 business hours.

---

## 🔗 Related Solutions

- [**Digital Product Store Bot**](https://github.com/zymaneta-eng/digital-product-store-bot) — a Telegram storefront that issues digital license keys after verified payment confirmation (available as a standalone product or connected to this webhook bridge via custom integration).
