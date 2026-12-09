# Screenshots

### Automated Test Suite Summary (`pytest -q`)

![Automated test suite output: 7 pytest checks passing](01_tests.png)

### REST API: Event Waiting in the Retry Queue (`GET /events?status_filter=retry_pending`)

`GET /events?status_filter=retry_pending` returns an ingested `payment_gateway` event (`payment_gateway:ORD-DEMO-1002`) whose simulated downstream CRM delivery timed out on attempt 1 of 3 (`status: "retry_pending"`).

![GET /events?status_filter=retry_pending returning an event waiting in the retry queue on attempt 1 of 3](03_api_call1_get-events-retry-pending.png)

### REST API: Retry Sweep Delivers Pending Event (`POST /events/retry-pending`)

`POST /events/retry-pending` executes an on-demand retry sweep and promotes `payment_gateway:ORD-DEMO-1002` to `status: "delivered"` on attempt 2 with `last_error` cleared.

![POST /events/retry-pending re-delivering the queued event on attempt 2](03_api_call2_post-events-retry-pending.png)

### FastAPI Interactive OpenAPI / Swagger UI (`/docs`)

Swagger UI (`CRM Webhook Sync Bridge API v2.0.0`, OpenAPI 3.1) displaying `System`, `Webhook Ingestion`, `Audit & Inspection`, `Analytics`, and `Dead-Letter Queue & Retries` endpoints alongside `DeliveryStatus`, `UnifiedCRMEvent`, and `WebhookAuditRecord` schemas.

![FastAPI Swagger UI v2.0.0 showing all REST endpoints and Pydantic v2 schemas](03_api_docs.png)

### CLI Help & Available Options (`--help`)

![CLI help output listing --run-demo and --retry-pending options](04_cli_1.png)
