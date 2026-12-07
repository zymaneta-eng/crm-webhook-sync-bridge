# CRM Webhook Sync Bridge

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](#)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688.svg)](#)
[![Storage: SQLite](https://img.shields.io/badge/Storage-SQLite-003B57.svg)](#)
[![License](https://img.shields.io/badge/License-Proprietary%20Commercial-orange.svg)](#-commercial-licensing--deployment)

Webhook ingestion middleware built with **FastAPI**. It verifies HMAC-SHA256 signatures, deduplicates repeated deliveries, normalizes payloads from different sources into one canonical CRM event, and keeps every event in an auditable SQLite log with a retry queue and a Dead-Letter Queue (DLQ) that operators can inspect and replay through a REST API.

> This repository is a public showcase. The source code is closed and available under a commercial license (see [Commercial Licensing & Deployment](#-commercial-licensing--deployment)).

---

## 🎯 Problem

Payment providers, landing pages, and partner systems send webhooks once and expect a fast answer. When a request is forged, sent twice, or arrives while the CRM is unavailable, a naive integration either loses the event or processes it twice. The bridge puts a verification, deduplication, and audit layer between the webhook source and the CRM, so every event is accounted for and failed deliveries can be retried or replayed instead of disappearing.

---

## 🏗 How It Works

```mermaid
flowchart LR
    SRC["Webhook source<br/>(payment gateway, landing form, partner sync)"]
    API["POST /webhooks/{source_type}<br/>FastAPI"]
    SIG{"HMAC-SHA256<br/>valid?"}
    DUP{"Already<br/>delivered?"}
    MAP["Mapper<br/>→ UnifiedCRMEvent"]
    DEL["Delivery stage"]
    LOG[("SQLite audit log")]

    SRC --> API --> SIG
    SIG -- "no → 401, REJECTED_SIGNATURE" --> LOG
    SIG -- yes --> DUP
    DUP -- "yes → DUPLICATE_IGNORED" --> LOG
    DUP -- no --> MAP --> DEL
    DEL -- "success → DELIVERED" --> LOG
    DEL -- "failure → RETRY_PENDING / DEAD_LETTER" --> LOG
```

Every event ends in one of five statuses: `DELIVERED`, `RETRY_PENDING`, `DEAD_LETTER`, `DUPLICATE_IGNORED`, or `REJECTED_SIGNATURE`.

---

## ⚡ What the Core Engine Includes

- **Signature verification**
  - HMAC-SHA256 over the request body, sent in the `X-Webhook-Signature: sha256=<hex>` header.
  - Constant-time comparison with `hmac.compare_digest`. Both the raw body and its canonical JSON form are accepted.
  - Requests with a missing or invalid signature are rejected with HTTP 401 and recorded in the audit log.
- **Idempotent ingestion**
  - Each event gets a deterministic ID from the source identifier (`event_id`, `orderReference`, `lead_id`, `order_no`) or, if none is present, from a SHA-256 hash of the payload.
  - A repeated delivery of an already delivered event is returned as `DUPLICATE_IGNORED` and is not processed again.
  - The package also includes a Redis `SET NX` idempotency helper with an in-memory fallback. It is unit-tested and available for custom deployments; the default ingestion path deduplicates against the SQLite audit log.
- **Payload mapping**
  - Three built-in source types are normalized into one `UnifiedCRMEvent` model (customer, contact fields, product, amount, currency, payment status):
    - `payment_gateway`: payment status mapping and a `grant_telegram_access` flag for approved payments.
    - `dropship_sheet_sync`: partner payout calculated as selling price minus wholesale price, plus tracking number.
    - `landing_form` (default): lead capture from web forms.
- **Retry queue and Dead-Letter Queue**
  - A failed delivery is stored as `RETRY_PENDING` and moves to `DEAD_LETTER` after `MAX_RETRY_ATTEMPTS` (default: 3).
  - A retry sweep runs on demand through the API (`POST /events/retry-pending`) or the CLI (`--retry-pending`).
  - Any `RETRY_PENDING` or `DEAD_LETTER` event can be replayed manually (`POST /events/{event_id}/replay`). Delivered or rejected events cannot be replayed.
- **Failure simulation for testing**
  - Downstream outages can be simulated per event (`_simulate_fail` in the payload) or for the whole service, so the retry and DLQ paths can be demonstrated without a real CRM.
- **Audit and metrics**
  - Every event is stored with its raw payload, mapped event, attempt count, last error, and timestamps.
  - `GET /metrics` returns totals for ingested, delivered, DLQ, rejected, and duplicate events, and the success rate.

### Delivery stage: scope of the core

The core engine ships with a **sandbox delivery stage**: it does not make outbound HTTP calls to a CRM. A connector for your CRM is added during a turnkey deployment (see below).

---

## 🔌 Custom Integrations (Available on Request)

The following are **not part of the core engine**. They are built per project on top of the mapping and delivery stages:

- **CRM connectors:** KeyCRM, SalesDrive, HubSpot, Pipedrive, or any CRM with an HTTP API.
- **Source-specific adapters:** Monobank, Stripe, LiqPay, and other payment providers with their own signature schemes and payload formats.
- **Scheduled retry worker** and a production database setup for your infrastructure.

---

## 🌐 REST API

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/health` | Health check |
| `POST` | `/webhooks/{source_type}` | Receive a signed webhook |
| `GET` | `/events?status_filter=...` | List audit records, optionally by status |
| `GET` | `/metrics` | Event totals and success rate |
| `POST` | `/events/retry-pending` | Run a retry sweep over `RETRY_PENDING` events |
| `POST` | `/events/{event_id}/replay` | Replay a failed event |

Interactive OpenAPI documentation is served at `/docs` (Swagger UI) and `/redoc`.

---

## 🧰 Technology Stack

- Python 3.10+, FastAPI, Uvicorn, Pydantic v2
- SQLite for the audit log, retry queue, and DLQ
- Argparse CLI for demo runs and retry sweeps
- Pytest test suite and Ruff linting, run in GitHub Actions CI
- Dockerfile and Docker Compose configuration included

---

## 🚀 Running the Core (Licensed Customers)

The source code is delivered under a commercial license. With the source in place:

```bash
# Install
pip install -e . -r requirements.txt
cp .env.example .env   # set WEBHOOK_HMAC_SECRET

# Start the API (Swagger UI at http://localhost:8000/docs)
uvicorn crm_webhook_sync_bridge.main:app --port 8000

# Run the built-in demo scenario, then a retry sweep
python -m crm_webhook_sync_bridge.cli --run-demo
python -m crm_webhook_sync_bridge.cli --retry-pending

# Tests and lint
pytest -v
ruff check src tests
```

The demo scenario sends five synthetic webhooks: a valid payment, an exact duplicate, a forged signature, a partner order sync, and a lead that hits a simulated outage.

### Configuration

| Variable | Purpose | Default |
| :--- | :--- | :--- |
| `WEBHOOK_HMAC_SECRET` | Shared secret for signature verification | demo value; replace it |
| `BRIDGE_DB_PATH` | SQLite database path | `data/webhook_bridge.db` |
| `MAX_RETRY_ATTEMPTS` | Attempts before an event moves to the DLQ | `3` |
| `REDIS_URL` | Redis URL for the optional idempotency helper | `redis://localhost:6379/0` |

---

## 🖼️ Screenshots

![Swagger UI: API endpoints and schemas](screenshots/03_api_docs.png)

![API call: event waiting in the retry queue](screenshots/03_api_call1_get-events-retry-pending.png)

![API call: retry sweep delivers the pending event](screenshots/03_api_call2_post-events-retry-pending.png)

![CLI help](screenshots/04_cli_1.png)

All screenshots (5): [screenshots/](screenshots/README.md)

---

## 💼 Commercial Licensing & Deployment

This module is developed and maintained by **Nataliia Zyma**.

The source code is proprietary and available for **commercial licensing** or as a **turnkey deployment** with connectors for your payment providers and CRM:

- **Email:** [`zymaneta@gmail.com`](mailto:zymaneta@gmail.com)
- **GitHub:** [@zymaneta-eng](https://github.com/zymaneta-eng)

---

## 🔗 Related Solutions

- [**Digital Product Store Bot**](https://github.com/zymaneta-eng/digital-product-store-bot): a Telegram storefront that issues license keys only after a signed payment confirmation. It is a separate product; connecting it to this bridge is a custom integration.
