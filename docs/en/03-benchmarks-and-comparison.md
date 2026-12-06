# 03. Protocol Troubleshooting, 40/s & 60/s Benchmarks & Team Comparison

**Language**: **English** | [한국어](../ko/03-benchmarks-and-comparison.md)

## 1. Phase 2 Troubleshooting: Uvicorn `5s` Keep-Alive Half-Closed Socket Reset

Immediately after deploying PR #1, all HTTP 5xx rates were `0%` and API latencies dropped to `< 5 ms`. However, deep Grafana verification uncovered `~0.1 req/s` `CLIENT_ERROR ResourceAccessException` on `POST /payments` alongside `9.8s → 12.5s` approval P95 spikes.

- **Root Cause**: The upstream FastAPI payment container ran `uvicorn main:app` with its default `--timeout-keep-alive 5` (`5s`), while our Apache HttpClient 5 pool had `validateAfterInactivity(10s)` and no proactive idle eviction. Sockets idle for `5–9.9s` had already received TCP `FIN` from Uvicorn and threw socket reset errors upon reuse, adding `+2–3s` recovery delay.
- **Resolution (PR #2)**: Set `keepAliveStrategy(3s)`, `evictIdleConnections(3s)`, and `validateAfterInactivity(500ms)`, plus an immediate 1x idempotent retry after `GET /payments/{id}` `404` confirmation for non-timeout socket resets.
- **Outcome**: **`0` `ResourceAccessException` errors** across all subsequent `40 visits/s` and `60 visits/s` tests.

---

## 2. Live Cluster Benchmark Evidence

### 2.1 Official Surge + Chaos Test (`5 → 40 visits/s` + `SIGKILL` at `18:19:30`)
- **0% 5xx, 0 dropped visits**, `GET /api/products` P95 **`1.0 ms`**, `GET /api/statistics/sales` & presence P95 **`0.95 ms`**, `POST /api/orders` P95 **`4–8 ms`**, upstream payment **`200 none` 100%**, worker CPU **`6.5%`** (restart peak `13.7%`), CPU throttling **`0%`**, Hikari wait **`0`** (`59.1 µs`), MySQL buffer hit **`100%`**.

![Official 40/s k6 and Products](../assets/official-40-k6-products.png)
![Official 40/s Orders and Presence](../assets/official-40-orders-presence.jpg)

### 2.2 Extended Stress Test (`60 visits/s` + `1,200+ RPS` Spike + `SIGKILL` at `18:52`)
- Even under `60 visits/s` sustained load, a **`410 req/s` per-pod (`~1,200+ RPS` cluster-wide)** read burst, a `70 req/s` per-pod order spike, and mid-surge pod termination (`k5tcp` restart):
  - **HTTP 5xx `0%`**, read/stats P95 **`0.95 ms`**, order receipt P95 **`5.5–8.5 ms`**, upstream errors **`0`**, worker CPU **`~9%`** (restart peak `18.0%`), MySQL **`438 ops/s`**, Rollback **`0`**, buffer hit **`100%`**, PVC disk I/O busy **`30–35.3%`**.
- **Capacity Model Validation**: Pre-test projections derived from `40/s` data (`PENDING 65–85`, CPU `~10% / 20%`, DB `~390 ops/s`, disk `~40%`) matched live `60/s` telemetry (`PENDING 68–84`, CPU `~9% / 18.0%`, DB `424–438 ops/s`, disk `30–35.3%`) almost identically.

![Extended 60/s Orders and Payments](../assets/surge-60-orders.png)
![Extended 60/s Worker CPU and Memory](../assets/surge-60-node-cpu.png)
![Extended 60/s MySQL Throughput and Disk IO](../assets/surge-60-db-disk.png)

---

## 3. Comparative Architectural Analysis: Team A vs Team B vs Team C

All three teams operated under identical `8 vCPU / 16 GiB` quotas and rules. Comparing the actual design choices explains why Team A's simpler SSOT architecture outperformed both Redis-backed designs:

### vs Team B *(Redis Shared Snapshot + MySQL Outbox `payment_jobs`)*
1. **Global Single-Row Serialization Lock on Order Intake**: Team B serialized every new order behind `SELECT id FROM payment_admission WHERE id = 1 FOR UPDATE`, followed by `COUNT(*)` on `PENDING` orders and writes to 3 tables (7 SQL round-trips per order, `33 ms` P95 even at low load). Team A validated products in memory and executed a single `INSERT IGNORE` (`4–8 ms` under `40–60/s` surge).
2. **Unindexed Scans, Default `128 MB` DB Buffer Pool & Self-Inflicted `503`**: Team B left `db.yaml` (`512Mi`, default `128 MB` buffer pool) and `orders` covering indexes unchanged (DB CPU spiked to `7.28 cores` during backlog drains) and explicitly returned `503` whenever snapshot age exceeded `8s`. Team A used a `2G` buffer pool + online covering indexes + non-blocking 1s snapshots (`0%` 5xx).
3. **Unoptimized Presence Path & `2s` DB Lease Renewals**: Team B left `presence_sessions` unindexed (full scans + per-visit writes) and issued `2s` DB lease-extension `UPDATE`s for every active payment.

### vs Team C *(Redis Streams + Real-Time `product_sales_totals` Rollup Table)*
1. **Live DB Queries on Every Read Request**: Without an in-memory snapshot, every read hit MySQL through `Hikari 10` (pre-optimization surges reached `99.9%` node CPU, `82` waiting Hikari threads, and `1.1–2.37s` P95). Team A served reads with `0` DB queries (`0.95 ms` P95 even at `1,200+ RPS`).
2. **Hot-Row Lock Contention on Approval**: Updating `product_sales_totals` (`ON DUPLICATE KEY UPDATE`) inside every approval transaction created row-lock contention on popular items. Team A decoupled aggregation from the write path completely.
3. **`SIGKILL` Vulnerability (`replicas: 2`, `15s` Probe, `40s` Lease)**: Losing 1 of 2 pods immediately halved capacity, default `15s` readiness probes routed traffic into a dead pod, and a `40s` fixed lease prevented surviving pods from recovering orphaned approvals within the `10s` freshness SLA (vs Team A's `replicas: 3`, `4s` probe, and `+6s` / `1s` `SKIP LOCKED` recovery in `<= 5s`).
