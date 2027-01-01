# Test plan and report template

Run `mvn clean verify` from the repository root. Unit tests currently cover order creation/outbox write, repeated idempotency key, empty item list, zero quantity, generated key, duplicate event delivery, successful stock reservation and out-of-stock compensation.

| # | Scenario | Expected result | Evidence to capture |
|---|---|---|---|
| 1 | Valid order, available SKU | 202 response, outbox row, stock decremented once | API response + DB query |
| 2 | Repeat same Idempotency-Key | Same order ID, no second outbox event | API responses + DB query |
| 3 | Redeliver same event ID | No second stock decrement | processed_inventory_events + stock |
| 4 | Unknown SKU | OrderCancelled event | RabbitMQ queue / notification log |
| 5 | Insufficient stock | No partial reservation; cancellation | Stock table + event |
| 6 | RabbitMQ unavailable during publish | Outbox remains pending and is retried | outbox_events before/after recovery |
| 7 | Inventory consumer down | Message remains queued and processes after restart | RabbitMQ queue depth + stock |
| 8 | Poison message | Retry then inventory.dlq | DLQ message and x-death headers |
| 9 | Notification consumer restart | Event ID remains deduplicated in DB | processed_notification_events |
| 10 | 200 orders/minute with consumer killed | No lost events; verify per-order sequence | load output, DB, RabbitMQ and logs |

No test report is pre-populated because tests must be run in the user's environment; do not claim a successful run until Maven/Docker execution confirms it.
