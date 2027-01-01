# KochiCart — Reliable Order Processing with Java & RabbitMQ

Internship project reference implementation. Java 21, Spring Boot 3.4, Maven, PostgreSQL, RabbitMQ and Docker Compose.

## Architecture
- `order-service` (8081): REST API, order persistence and transactional outbox publisher.
- `inventory-service`: idempotent stock reservation using a unique event ID; emits `OrderCancelled` when stock is insufficient.
- `notification-service`: mock email/SMS output for order-created and order-cancelled events.
- RabbitMQ topic exchange `kochicart.events`; queues `inventory.orders` and `notification.orders`; dead-letter queues `inventory.dlq` and `notification.dlq`.
- PostgreSQL stores orders, outbox rows, stock and processed inventory event IDs.

## Run
Requires Docker Desktop / Docker Engine and Docker Compose.

```bash
docker compose up --build
```

RabbitMQ management: http://localhost:15672 (guest / guest)

Create an order:
```bash
curl -i -X POST http://localhost:8081/api/orders \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: demo-order-001' \
  -H 'X-Correlation-Id: demo-correlation-001' \
  -d '{"customerEmail":"demo@example.com","customerPhone":"9000000000","items":[{"sku":"RICE-1","quantity":2},{"sku":"MILK-1","quantity":1}]}'
```

Use `RICE-1`, `MILK-1`, `BREAD-1` for seeded stock. A missing SKU or quantity above available stock triggers cancellation. Repeating the same Idempotency-Key returns the original order rather than creating another.

## Important implementation notes / limitations
This is an educational starter, not a production-certified system. The order DB and outbox row are committed in one transaction. The outbox publisher can publish more than once if the process crashes after broker confirmation but before the published flag commits; consumers therefore must deduplicate by event ID. The inventory consumer does this transactionally with stock changes. The notification consumer currently uses an in-memory dedupe set, so it is not durable across restart; use a notification processed-events table in a production implementation. Publisher confirms should be enabled and explicitly awaited before marking an outbox row published for a stronger broker hand-off guarantee. A full production implementation should also use database migrations, auth, schema validation, metrics, and durable notification idempotency.

## Build locally
Install Maven 3.9+ and JDK 21, then run `mvn clean verify` from this directory. Build/test reports are generated under each module's `target/surefire-reports` after tests run.
