# KochiCart design document

## Scope
A fictional Kochi online grocery platform decomposes order handling into Order, Inventory and Notification services. Each service owns its code and responsibility. For this demonstration, the services share one PostgreSQL server/database but use separate tables; production deployments should isolate credentials and preferably databases per service.

## Event flow
1. Client posts an order with an `Idempotency-Key` and optional `X-Correlation-Id`.
2. Order service validates items and inserts the order plus `OrderCreated` outbox record in one local database transaction.
3. A scheduled publisher reads unpublished outbox rows and sends persistent messages to the RabbitMQ topic exchange.
4. Inventory consumes the event, checks `processed_inventory_events`, then reserves all requested SKUs and records the event ID in one DB transaction. A duplicate event is acknowledged without reserving again.
5. If any SKU is missing or insufficient, inventory records rejection and publishes `OrderCancelled` as a compensating event.
6. Notification consumes order events and logs mock email/SMS templates. Notification event IDs are persisted to prevent duplicate sends in the demo.

## Delivery guarantees
RabbitMQ delivery is at-least-once, not exactly-once. The transactional outbox prevents the order database commit and event intent from separating. A publisher crash after sending but before setting `published=true` can cause redelivery; this is expected. Inventory and notification consumers use event-ID uniqueness to make repeated delivery harmless. For production, enable publisher confirms and only mark an outbox row published after a positive confirm; add a lease/claim mechanism for multiple publisher instances. The current publisher is a simple single-instance teaching implementation.

## Consistency
Order creation is locally atomic: order and outbox row commit together. Inventory reservation is locally atomic: stock changes and processed-event record commit together. Cross-service consistency is eventual. An order starts PENDING and later has a reservation or cancellation outcome. A compensation event is a saga-style action; it does not create a distributed ACID transaction.

## Retry and poison messages
Inventory listener retries up to five attempts with exponential backoff (1s, 2s, 4s, 8s, capped at 16s). When retries are exhausted, the message is rejected without requeue and routed by the queue's dead-letter exchange to `inventory.dlq`. Notification has a DLQ route; configure an equivalent retry advice for production parity. Inspect DLQ payload and RabbitMQ `x-death` headers to trace failures.

## Synchronous trade-off
A synchronous HTTP chain (Order → Inventory → Notification) is simpler to understand and can return a combined result immediately. However, one unavailable downstream service increases latency or fails the entire request, and tight runtime coupling makes deployments harder. Messaging buffers work, allows independent scaling and absorbs temporary outages, but introduces eventual consistency, duplicate delivery, ordering concerns, operational complexity and the need for idempotency, retries and DLQ handling.

## Correlation and sequencing
Every event carries a correlation ID and event ID. RabbitMQ message properties also carry both identifiers. The order service publishes outbox rows in creation order. This is not a strict global/per-order ordering guarantee with multiple publishers or competing consumers. If strict per-order sequencing is required, partition/rout by order ID, use a single-active-consumer or ordered partition strategy, include an aggregate version/sequence number and reject/defer gaps. The stretch test must verify this rather than assuming it.

## Eight+ integration scenarios to execute
1. Happy path with known in-stock SKU.
2. Duplicate HTTP submission with same idempotency key.
3. Duplicate RabbitMQ delivery with same event ID.
4. Unknown SKU causes cancellation event.
5. Quantity exceeds available stock causes cancellation.
6. RabbitMQ temporarily unavailable: outbox remains pending and publishes after recovery.
7. Inventory consumer stopped then restarted: queued message is processed.
8. Poison/malformed event is routed to inventory DLQ after retries.
9. Notification consumer restart and duplicate event does not create a second durable processed record.
10. Concurrent orders for the last units never drive stock below zero (add pessimistic/optimistic locking before production use).

## Known limitations
- The starter has unit tests and local container setup, but no executed test report is included; run `mvn clean verify` and retain Surefire output.
- Notification dedupe record is persisted before mock output. A crash between commit and output could suppress a mock message; a production sender needs a transactional notification outbox and provider idempotency where available.
- Inventory currently does not lock stock rows, so concurrent reservations can race. Add `@Version` optimistic locking or `PESSIMISTIC_WRITE` before claiming concurrency safety.
- Order cancellation status is not yet projected back into the Order service database; a cancellation event is emitted and visible to notification. Add an order-event consumer for a complete status lifecycle.
- Correlation IDs are propagated in event payload and RabbitMQ properties; structured JSON logging/MDC filters are recommended as a next hardening step.
