# Implementation plan
Proposed sequence, subject to verified HLD/LLD and user approval:
1. Local solution foundation.
2. Order contracts and domain entities.
3. OrderController and OrderService validation/reservation calculation.
4. OrderStore: SQL schema, atomic conditional reservation, order, ledger, outbox, idempotency.
5. OutboxPublisher.
6. ExchangeWorker with simulated exchange.
7. ExecutionProcessor.
8. Cancellation and reconciliation.
9. Stock Price Service after its LLD is finalized.
10. Portfolio Service after its LLD is finalized.

Each step requires a focused scope, class/method contracts, numbered sequence, implementation, tests, walkthrough and explicit user confirmation before advancing. No implementation has started. Use local resources; no paid cloud.
