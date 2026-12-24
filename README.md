# Marketplace Microservices

Distributed marketplace backend built as NestJS services. Clients talk to a single HTTP edge (`api-gateway`). Domain services own their data stores. Checkout and payments communicate asynchronously through RabbitMQ. Prometheus and Grafana scrape and visualize HTTP and business metrics.

This document describes the system as implemented in this repository.

## Overview

The runtime is composed of five NestJS applications, one RabbitMQ broker, four PostgreSQL databases, and an observability stack:

| Process | Default port | Role |
| --- | --- | --- |
| `api-gateway` | `3005` | Public HTTP edge, JWT validation, proxying, resilience, rate limiting |
| `users-service` | `3000` | Registration, login, JWT issuance, user lookup |
| `products-service` | `3001` | Public catalog and seller-only product creation |
| `checkout-service` | `3003` | Cart, order creation, payment-result consumption |
| `payments-service` | `3004` | Payment processing from the queue and payment lookup |
| RabbitMQ (`messaging-service`) | `5672` / `15672` | Topic exchange `payments` |
| Prometheus | `9090` | Metric scrape and alert evaluation |
| Grafana | `3010` | Provisioned dashboards |

Synchronous calls are HTTP. Order payment is event-driven: `checkout-service` publishes `payment.order`, `payments-service` consumes it, then publishes `payment.result` so checkout can move the order from `pending` to `paid` or `failed`.

`JWT_SECRET` must be the same value on `api-gateway`, `users-service`, `products-service`, `checkout-service`, and `payments-service`. Tokens are issued by `users-service` with a 24-hour expiry and validated locally by each service with Passport JWT.

## Architecture Diagram

```mermaid
flowchart LR
  Client["Client"]

  subgraph Edge["api-gateway :3005"]
    GW["HTTP proxy<br/>JWT / Helmet / Throttler<br/>circuit breaker, retry, timeout"]
  end

  subgraph Services["Domain services"]
    US["users-service :3000"]
    PS["products-service :3001"]
    CS["checkout-service :3003"]
    PAY["payments-service :3004"]
  end

  subgraph Data["PostgreSQL"]
    UDB[("users_db :5433")]
    PDB[("products_db :5436")]
    CDB[("checkout_db :5436")]
    PAYDB[("payments_db :5437")]
  end

  subgraph MQ["RabbitMQ"]
    EX["exchange payments<br/>type: topic, durable"]
    QO["payment_queue<br/>routing key payment.order"]
    QR["checkout_payment_result_queue<br/>routing key payment.result"]
  end

  subgraph Obs["observability-stack"]
    PROM["Prometheus :9090"]
    GRAF["Grafana :3010"]
  end

  Client -->|"HTTP"| GW
  GW -->|"/auth, /users"| US
  GW -->|"/products"| PS
  GW -->|"/cart, /orders"| CS
  GW -->|"/payments"| PAY

  CS -->|"GET /products/:id"| PS

  US --> UDB
  PS --> PDB
  CS --> CDB
  PAY --> PAYDB

  CS -->|"publish payment.order"| EX
  EX --> QO
  QO --> PAY
  PAY -->|"publish payment.result"| EX
  EX --> QR
  QR --> CS

  PROM -->|"GET /metrics"| GW
  PROM -->|"GET /metrics"| US
  PROM -->|"GET /metrics"| PS
  PROM -->|"GET /metrics"| CS
  PROM -->|"GET /metrics"| PAY
  GRAF --> PROM
```

## Services & Responsibilities

| Component | Responsibility |
| --- | --- |
| `api-gateway` | Exposes `/auth`, `/users`, `/products`, `/cart`, `/orders`, `/payments`, `/health`, and `/metrics`. Proxies to downstream services through `ProxyService`. Serves Scalar API reference at `/api`. |
| `users-service` | `POST /auth/register`, `POST /auth/login`, `GET /auth/validate-token`, `GET /users/profile`, `GET /users/sellers`, `GET /users/:id`. Hashes passwords with bcrypt (`BCRYPT_ROUNDS = 10`). Roles are `seller` and `buyer`. |
| `products-service` | Public catalog reads (`GET /products`, `GET /products/:id`, `GET /products/seller/:sellerId`). `POST /products` requires a JWT with role `seller` (`SellerRoleGuard`). |
| `checkout-service` | Authenticated cart (`GET /cart`, `POST /cart/items`, `DELETE /cart/items/:itemId`), checkout (`POST /cart/checkout`), and order reads (`GET /orders`, `GET /orders/:id`). Resolves product snapshots over HTTP against `PRODUCTS_SERVICE_URL`. |
| `payments-service` | Consumes `payment_queue`, persists a payment row, publishes the result, and exposes `GET /payments/:orderId` for the token owner. |
| `messaging-service` | Docker Compose definition for `rabbitmq:3-management` (`marketplace-rabbitmq`), credentials `admin` / `admin`. |
| `observability-stack` | Docker Compose for Prometheus and Grafana, including scrape config, alert rules, datasource provisioning, and dashboards. |

Each NestJS domain service exposes `GET /health` (Terminus) and `GET /metrics` (`prom-client`). Catalog and health/metrics routes that must stay public are marked with `@Public()`.

PostgreSQL host ports from the service Compose files:

| Database | Container | Host port | Database name |
| --- | --- | --- | --- |
| Users | `users-db` | `5433` | `users_db` |
| Products | `products-db` | `5436` | `products_db` |
| Checkout | `checkout-db` | `5436` | `checkout_db` |
| Payments | `payments-db` | `5437` | `payments_db` |

`products-db` and `checkout-db` both publish host port `5436`. They cannot run at the same time with the Compose files as written unless one mapping or the matching `.env` port is changed.

## Resilience & Observability Highlights

### Gateway resilience

`ProxyService` wraps every downstream HTTP call with a custom circuit breaker, retry, timeout, and fallback:

- Circuit breaker states are `CLOSED`, `OPEN`, and `HALF_OPEN` (`CircuitBreakerStateEnum`). Proxy calls use `failureThreshold: 3`, `timeout: 30000`, and `resetTimeout: 30000`. After the reset window, the circuit moves to `HALF_OPEN` and the next operation is attempted. A success returns the circuit to `CLOSED`. HTTP 4xx responses are rethrown and do not count as circuit failures.
- Retry uses exponential backoff with jitter. `ProxyService` calls `executeWithExponentialBackoff(..., 4)` (up to five attempts). Defaults in `RetryService` are `baseDelay: 1000`, `maxDelay: 30000`, `backoffMultiplier: 2`. HTTP 4xx is not retried.
- Timeout is applied per downstream via `TimeoutService.executeWithCustomTimeout`. `serviceConfig` sets a 10 second timeout for `users`, `products`, `checkout`, and `payments`.
- Successful `GET` responses are stored in an in-process `Map` by `CacheFallbackService` (default TTL 300000 ms). When the products circuit is open or the call fails, `GET` product routes use that cache and fall back to `{ products: [], total: 0, page: 1, limit: 10 }` if the cache is empty. Users, checkout, payments, and product writes use an error fallback instead of cached data.

Circuit state, retry counters, and the response cache live in the gateway process memory. They are not shared across instances.

### Edge protection

- Helmet is applied in `api-gateway` `main.ts` (CSP, HSTS, `crossOriginEmbedderPolicy: false`).
- `@nestjs/throttler` is registered globally through `CustomThrottlerGuard`. Tracker key is `ip` plus `user-agent`. Default windows: `short` 10 requests / 1s, `medium` 100 / 60s, `long` 1000 / 15min, overridable with `RATE_LIMIT_SHORT`, `RATE_LIMIT_MEDIUM`, and `RATE_LIMIT_LONG`. `POST /auth/login` is limited to 5 requests / 60s; `POST /auth/register` to 3 requests / 60s.
- JWT Bearer authentication is enforced on protected gateway routes (`JwtAuthGuard`). Downstream services register `JwtAuthGuard` as a global `APP_GUARD` and skip routes marked `@Public()`.
- RBAC in the running request path is the `seller` role check on `POST /products`. The gateway also contains `RoleGuard` and `SessionGuard` classes; proxy controllers currently apply `JwtAuthGuard`, not those two guards.

### Health checks

Terminus is used on every NestJS service:

- `api-gateway` `GET /health` pings `/health` on users, products, checkout, and payments (`HEALTH_CHECK_TIMEOUT_MS`, default 10000). `GET /health/services` and `GET /health/services/:serviceName` use the gateway `HealthCheckService`.
- `users-service` and `products-service` ping PostgreSQL.
- `checkout-service` and `payments-service` ping PostgreSQL and RabbitMQ (`Transport.RMQ`, queue `health_check_queue`).

### Metrics, dashboards, and alerts

Every NestJS service exposes Prometheus metrics at `GET /metrics` using `prom-client`:

- Default process metrics via `collectDefaultMetrics`
- `http_requests_total` and `http_request_duration_seconds` labeled by `method`, `route`, `status_code` (`/metrics` is excluded from HTTP recording)
- `checkout-service` also exports `orders_created_total` and `rabbitmq_messages_published_total`
- `payments-service` also exports `payments_processed_total`, `payments_approved_total`, and `payments_rejected_total` (rejection label `reason`)

Prometheus (`observability-stack/prometheus/prometheus.yml`) scrapes `host.docker.internal` on ports `3005`, `3000`, `3001`, `3003`, and `3004` every 10s. Grafana is provisioned with the Prometheus datasource and two dashboards in the `Marketplace` folder: **Marketplace Overview** and **Service Details**. Overview includes service up status, throughput, HTTP errors, P95 latency, memory, payment rates, orders created, published messages, and firing alerts (`ALERTS{alertstate="firing"}`).

`observability-stack/prometheus/alert.rules.yml` defines:

| Alert | Condition |
| --- | --- |
| `ServiceDown` | scrape `up == 0` for 30s |
| `HighErrorRate` | HTTP 5xx ratio `> 0.1` over 1m |
| `HighLatencyP95` | P95 of `http_request_duration_seconds` `> 2` over 1m |
| `HighMemoryUsage` | `process_resident_memory_bytes > 536870912` (512 MiB) for 2m |
| `NoPaymentsProcessed` | no increase of `payments_processed_total` for 5m |
| `HighPaymentRejectionRate` | rejected / processed `> 0.5` over 2m |

The Compose stack evaluates these rules in Prometheus. It does not include Alertmanager, so there is no Slack, email, or webhook delivery.

## Async Payment Flow

Checkout is synchronous until the order row exists. Payment is asynchronous.

1. The authenticated client calls `POST /cart/checkout` with `paymentMethod` (`credit_card`, `debit_card`, `pix`, or `boleto`).
2. `OrdersService.checkout` opens a transaction, locks the active cart (`pessimistic_write`), writes an order with status `pending`, and marks the cart `completed`.
3. `PaymentQueueService.publishPaymentOrderSafe` validates `orderId`, `userId`, `amount`, and `items`, then publishes to exchange `payments` with routing key `payment.order`.
4. If RabbitMQ publish fails after the order is stored, checkout returns HTTP 503: the order exists, but the payment message was not queued.
5. `payments-service` consumes queue `payment_queue` bound to `payments` / `payment.order`.
6. `FakePaymentGatewayService.decideStatus` approves the payment unless the amount in cents ends with `99` (for example `99.99`), in which case the payment is `rejected`.
7. The payment is stored with a unique `orderId`. A duplicate message for the same `orderId` is ignored.
8. `payments-service` publishes `{ orderId, userId, status }` to exchange `payments` with routing key `payment.result`.
9. `checkout-service` consumes `checkout_payment_result_queue`. Status `approved` sets the order to `paid`; `rejected` sets it to `failed`. Invalid payloads and unknown orders are logged and skipped. Re-delivery of the same terminal status is a no-op.

Queue and consumer settings implemented in both RabbitMQ clients:

- Exchange `payments` is `topic` and `durable`.
- Queues are `durable` with `x-message-ttl: 86400000` (24 hours) and `x-max-length: 10000`.
- Published messages use `persistent: true` and `contentType: application/json`.
- Consumers call `channel.prefetch(1)`.
- Successful handling calls `ack`. Handler or parse failures call `nack(msg, false, false)` (no requeue). There is no dead-letter exchange or queue.

If RabbitMQ is unreachable at boot, both services log a warning and continue without a consumer. Checkout then cannot complete the payment publish path.

## Testing

The repository contains **42** test files:

| Kind | Count | Location |
| --- | --- | --- |
| Unit (`*.spec.ts`) | 21 | under each service `src/` |
| In-process e2e (`*.e2e-spec.ts`, excluding live) | 18 | under each service `test/` |
| Live gateway e2e | 3 | `api-gateway/test/gateway-*-live.e2e-spec.ts` |

Unit files by service: `api-gateway` 5, `users-service` 4, `products-service` 3, `checkout-service` 5, `payments-service` 4.

In-process e2e files by service: `api-gateway` 2 (`app`, `health`), `users-service` 6, `products-service` 4, `checkout-service` 4, `payments-service` 2.

Domain-service e2e suites use in-memory SQLite (`better-sqlite3`) instead of PostgreSQL. `products-service` enables that path with `PRODUCTS_E2E_SQLITE=1`. `api-gateway` `npm run test:e2e` ignores the three live files through `testPathIgnorePatterns`.

Run from each service directory after `npm install`:

```bash
# unit tests
npm test

# in-process e2e
npm run test:e2e
```

Live gateway tests require a running stack. Defaults in the spec files:

- `gateway-users-live.e2e-spec.ts` and `gateway-checkout-live.e2e-spec.ts`: `E2E_GATEWAY_URL` or `http://127.0.0.1:3011`
- `gateway-payments-live.e2e-spec.ts`: `E2E_GATEWAY_URL` or `http://127.0.0.1:3005`

The only live npm script in the repository is in `api-gateway`:

```bash
npm run test:e2e:live
```

That script runs `gateway-users-live` only (`--testPathPatterns=gateway-users-live --runInBand`). The checkout and payments live files are present and excluded from `test:e2e`; they are not wired to an npm script.

Coverage scripts that exist in every service `package.json`: `npm run test:cov`.

## Running Locally

### Prerequisites

- Node.js and npm
- Docker with Compose
- One terminal (or process) per NestJS service

There is no root `docker-compose.yml` and no root `package.json`. Infrastructure and services are started from their own directories.

### Environment files

Copy each example file and set a shared `JWT_SECRET`:

```bash
cp api-gateway/.env.example api-gateway/.env
cp users-service/.env.example users-service/.env
cp products-service/.env.example products-service/.env
cp checkout-service/.env.example checkout-service/.env
cp payments-service/.env.example payments-service/.env
```

Variables declared in those examples:

| Service | Variables |
| --- | --- |
| `api-gateway` | `PORT`, `JWT_SECRET`, `USERS_SERVICE_URL`, `PRODUCTS_SERVICE_URL`, `CHECKOUT_SERVICE_URL`, `PAYMENTS_SERVICE_URL`, `CORS_ORIGIN` |
| `users-service` | `PORT`, `NODE_ENV`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`, `JWT_SECRET` |
| `products-service` | `PORT`, `NODE_ENV`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`, `JWT_SECRET` |
| `checkout-service` | `PORT`, `NODE_ENV`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `USERS_SERVICE_URL`, `PRODUCTS_SERVICE_URL`, `PAYMENTS_SERVICE_URL`, `RABBITMQ_URL`, `RABBITMQ_QUEUE_PAYMENTS`, `RABBITMQ_EXCHANGE` |
| `payments-service` | `PORT`, `JWT_SECRET`, `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME`, `RABBITMQ_URL` |

`checkout-service` reads `PRODUCTS_SERVICE_URL` and `RABBITMQ_URL` from the environment. Queue and exchange names used at runtime are the constants `payment.order`, `payment.result`, `payment_queue`, `checkout_payment_result_queue`, and `payments`. `JWT_EXPIRES_IN`, `USERS_SERVICE_URL`, and `PAYMENTS_SERVICE_URL` appear in `checkout-service/.env.example` and are not read by checkout application code.

TypeORM `synchronize` is enabled when `NODE_ENV !== 'production'`.

### Start infrastructure

From the repository root:

```bash
docker-compose -f users-service/docker-compose.yml up -d
docker-compose -f products-service/docker-compose.yml up -d
docker-compose -f checkout-service/docker-compose.yml up -d
docker-compose -f payments-service/docker-compose.yml up -d
docker-compose -f messaging-service/docker-compose.yml up -d
docker-compose -f observability-stack/docker-compose.yml up -d
```

Because `products-db` and `checkout-db` both bind `5436`, start only one of those Compose files until the port mapping is adjusted, or remap one host port and update the matching `DB_PORT`.

RabbitMQ AMQP is on `5672`. The management UI is on `http://localhost:15672` (`admin` / `admin`).

### Start services

```bash
cd users-service && npm install && npm run start:dev
cd products-service && npm install && npm run start:dev
cd checkout-service && npm install && npm run start:dev
cd payments-service && npm install && npm run start:dev
cd api-gateway && npm install && npm run start:dev
```

Useful local URLs after boot:

| URL | Purpose |
| --- | --- |
| `http://localhost:3005` | API gateway |
| `http://localhost:3005/api` | Scalar API reference |
| `http://localhost:3005/health` | Aggregated Terminus health |
| `http://localhost:3005/metrics` | Gateway Prometheus metrics |
| `http://localhost:3000/api` | users-service Swagger |
| `http://localhost:3001/api` | products-service Swagger |
| `http://localhost:3003/api` | checkout-service Swagger |
| `http://localhost:3004/api` | payments-service Swagger |
| `http://localhost:9090` | Prometheus |
| `http://localhost:3010` | Grafana (`admin` / `admin`) |

Stop observability containers and volumes with the command documented in `observability-stack/README.md`:

```bash
docker-compose -f observability-stack/docker-compose.yml down -v
```

## Trade-offs & Known Limitations

**Simulated payment gateway.** `payments-service` does not call Stripe, Adyen, or any external processor. `FakePaymentGatewayService` rejects amounts whose cent value is `99` and approves every other amount. That keeps the checkout-to-payment loop deterministic for local runs and live e2e tests (`100.00` approved, `99.99` rejected), and it is not a production authorization, capture, or PCI flow. Rejected payments are recorded with reason `insufficient_funds`.

**No dead-letter queue.** Failed consumer handling uses `nack(msg, false, false)`. The message is dropped rather than requeued or routed to a DLQ. Combined with the 24-hour TTL and `x-max-length: 10000`, poison messages and prolonged consumer outages can lose payment work. A durable DLQ, retry policy, and replay path are the next messaging improvements.

**Checkout can persist an unpaid order.** Order creation commits before the RabbitMQ publish. If the broker is down, the API returns 503 and the order remains `pending` with no automatic republish.

**Host port clash on PostgreSQL.** `products-service/docker-compose.yml` and `checkout-service/docker-compose.yml` both map `5436:5432`. Local bring-up of the full stack needs a port change that is not in the repository today.

**In-process resilience state.** Gateway circuit breakers, caches, throttler counters, and health caches are memory-local. Horizontal scaling of `api-gateway` would not share that state.

**Observability without tracing or alert routing.** Metrics and Grafana dashboards are in place. There is no OpenTelemetry, Jaeger, Tempo, or correlation-id propagation across HTTP and RabbitMQ. Prometheus evaluates `alert.rules.yml`, and Grafana shows firing alerts, but Alertmanager is not part of the Compose stack.

**No CI pipeline.** The repository has no GitHub Actions workflows. Unit, in-process e2e, and live e2e commands exist per service and are run locally.

**Partial live-test wiring.** Three live e2e files exist under `api-gateway/test/`. Only `gateway-users-live` is executed by `npm run test:e2e:live`. Users and checkout live specs default to port `3011`, while the gateway default listen port is `3005`.

**Auth helpers that are not on the request path.** `api-gateway` includes `RoleGuard` and `SessionGuard`. `SessionGuard` calls `GET /sessions/validate/:sessionToken` on `users-service`, and that route is not implemented in `users-service`. Login currently returns a JWT used as `Authorization: Bearer`.

**Operational defaults.** RabbitMQ and Grafana credentials in Compose are `admin` / `admin`. `.env.example` files contain development secrets. Those values are for local use only.
