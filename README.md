# order-processor

Orchestrates the order fulfillment workflow for Tonelab Music. Consumes payment confirmation events and drives orders through pick → pack → ship states.

## Stack

- **Runtime**: Node.js 20 (TypeScript)
- **Framework**: Fastify
- **Queue**: AWS SQS (event-driven state machine)
- **Database**: PostgreSQL
- **CI/CD**: GitHub Actions → AWS Lambda

## Order lifecycle

```
payment.confirmed
       │
       ▼
   [warehouse_pick]
       │
       ▼
   [packing]
       │
       ▼
   [shipped] ──→ email-service (order.shipped event)
       │
       ▼
   [delivered]
```

## Events produced

| Event | When |
|---|---|
| `order.picked` | All items picked from warehouse |
| `order.packed` | Order packed and labeled |
| `order.shipped` | Carrier scan received |
| `order.delivered` | Delivery confirmed |
| `order.failed` | Fulfillment failed — triggers refund |

## Local development

```bash
npm install
cp .env.example .env
npm run dev        # starts on :3002
```

## Project structure

```
src/
  handlers/       # SQS event handlers (one per event type)
  queues/         # SQS producer + consumer setup
  models/         # Order, fulfillment step types
  services/       # Carrier integrations, WMS connector
  types/          # Shared TypeScript types
tests/
  unit/           # Handler unit tests
  integration/    # End-to-end state machine tests
```
