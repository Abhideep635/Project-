# Sequence diagrams

## Happy path
```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant O as Order Service
    participant DB as PostgreSQL
    participant R as RabbitMQ
    participant I as Inventory Service
    participant N as Notification Service
    C->>O: POST /api/orders + Idempotency-Key
    O->>DB: BEGIN; insert order + outbox event
    DB-->>O: COMMIT
    O-->>C: 202 Accepted + orderId
    O->>DB: poll unpublished outbox
    O->>R: publish OrderCreated (eventId, correlationId)
    R->>I: inventory.orders
    I->>DB: check processed event; reserve stock; record eventId
    DB-->>I: COMMIT
    R->>N: notification.orders
    N->>DB: record processed eventId
    N-->>N: mock email + SMS templates
```

## Failure / compensation path
```mermaid
sequenceDiagram
    autonumber
    participant O as Order Service
    participant DB as PostgreSQL
    participant R as RabbitMQ
    participant I as Inventory Service
    participant DLQ as inventory.dlq
    participant N as Notification Service
    O->>DB: persist order + outbox atomically
    O->>R: publish OrderCreated
    R->>I: deliver event
    I->>DB: check stock
    DB-->>I: SKU missing / insufficient quantity
    I->>DB: record rejected eventId
    I->>R: publish OrderCancelled
    R->>N: deliver cancellation
    N-->>N: mock cancellation email + SMS
    Note over R,DLQ: Repeated processing exception: retry with backoff; after limit route to DLQ
    R-->>DLQ: poison message after retry exhaustion
```
