# Screenshots

### Test suite run

![Test suite run](01_tests.png)

### API call: event waiting in the retry queue

`GET /events?status_filter=retry_pending` returns an event whose simulated CRM delivery timed out (attempt 1 of 3).

![API call: event waiting in the retry queue](03_api_call1_get-events-retry-pending.png)

### API call: retry sweep delivers the pending event

`POST /events/retry-pending` re-delivers the same event, which moves to `delivered` on attempt 2.

![API call: retry sweep delivers the pending event](03_api_call2_post-events-retry-pending.png)

### Swagger UI: API endpoints and schemas

![Swagger UI: API endpoints and schemas](03_api_docs.png)

### CLI help

![CLI help](04_cli_1.png)
