# 02. Architecture Decisions (ADRs), Capacity Math & What-If Boundaries

**Language**: **English** | [한국어](../ko/02-architecture-and-decisions.md)

![TO-BE System Architecture](../assets/architecture-to-be.png)

## 1. Single-Node Kubernetes Capacity Plan (`8 vCPU / 16 GiB`)

After kubelet and system daemon reservations, allocatable capacity was `~7.5 vCPU / ~14.5 GiB`. Requests were sized so even a `RollingUpdate (maxSurge: 1)` never hits `Insufficient cpu` (`Pending`):

| Workload | Replicas | CPU Req / Limit | Mem Req / Limit | Runtime & Probe Rationale |
| :--- | :---: | :---: | :---: | :--- |
| **`fe` (NGINX)** | `2` | `50m` / `200m` | `32Mi` / `128Mi` | Reclaimed idle `1 vCPU`; zero-downtime proxy redundancy (`maxUnavailable: 0`) |
| **`db` (MySQL 8.4)** | `1` *(PVC)* | `1500m` / **none** | `2Gi` / `4Gi` | `--innodb-buffer-pool-size=2G --max-connections=250` (100% buffer hit rate) |
| **`be` (Spring Boot)** | **3 (pre-warmed)** | `1200m` / **none** | `1536Mi` / `2Gi` | `-XX:InitialRAMPercentage=60 -XX:MaxRAMPercentage=60` (`1.20 GiB` fixed heap), `Tomcat 200`, `Hikari 20`, `readinessProbe 2s × 2 (<= 4s)`, `preStop: sleep 5`, `hikari.initialization-fail-timeout: 60000` |
| **Total** | **6 Pods** | **`5.2 vCPU` steady**<br/>*(`6.4 vCPU` rollout)* | **`6.56 GiB` req**<br/>*(`10.25 GiB` limit)* | Safely inside `~7.5 vCPU` allocatable; retains 67% capacity immediately on `SIGKILL` |

## 2. Key Architectural Decisions (Why This Over That)

### ADR-01: Why No Kafka and No Redis? (MySQL SSOT + 1s Immutable JVM Snapshot)
- **Alternatives Considered**: Kafka/RabbitMQ order queue; Redis shared cache/stream.
- **Why Rejected**:
  1. **Dual-Write Disqualification Risk**: Publishing to a broker before DB commit risks `404` order loss on `SIGKILL` (instant disqualification). Committing to DB first still requires a DB polling recovery worker for crash-before-publish windows — duplicating the exact mechanism while adding `1–2 vCPU` overhead, a single-broker SPOF, and `app=be` `NetworkPolicy` friction.
  2. **Tiny Working Set & Relaxed Freshness**: The entire read cache is **15 products + 1 sales total + 16 presence counters (`< 10 KB`)**, with `10s / 30s` staleness explicitly allowed. Swapping an immutable `volatile` snapshot every `1s` via 3 covering-index queries delivers `< 1 ms` reads, zero Cache Stampede, zero network hops, and zero external reset steps. Single-order lookups (`GET /api/orders/{id}`) bypass the snapshot and read MySQL by PK directly.

### ADR-02: Why Fixed `replicas: 3` + No CPU Limit Instead of HPA?
- A `0s` step-function jump (`5 → 40/60 visits/s`) outruns HPA (`15s` metrics + scheduling + Spring/JIT warmup = `40–55s`). On an already-allocated dedicated node, pre-warming 3 replicas costs zero extra infrastructure, and removing `limits.cpu` eliminates CFS throttling (`0%`) while cutting post-`SIGKILL` startup time in half.

### ADR-03: Token Bucket (`65/s/pod`) + Semaphore (`400`) + `SKIP LOCKED` (`+6s` / `1s`)
- Because the upstream `30s` timeout starts upon **arrival at the payment server**, using only a concurrency Semaphore allows burst floods to queue inside the payment server and expire with `504 FAILED`.
- Pacing `POST /payments` at `65 × 3 = 195/s` (`< 200/s` upstream cap) keeps excess orders safely in MySQL `PENDING` where the `30s` timer has not started. `GET /payments/{id}` bypasses the pacer (does not consume `starts_per_second`).
- Shortening initial lease to `+6s` with `1s` `FOR UPDATE SKIP LOCKED` batch recovery ensures that even a `SIGKILL` at `t=0.5s` on a `2s`-latency approval reflects in `<= 5s` (half of the `10s` SLA).

### ADR-04: Online DDL, Session-Pinned `GET_LOCK`, and `250ms` Presence Micro-Batching
- Existing MySQL PVC data required online schema migration (`ALTER TABLE ... ADD INDEX ... ALGORITHM=INPLACE, LOCK=NONE`) guarded by MySQL `GET_LOCK` executed on a **single pinned physical JDBC `Connection`** (`ConnectionCallback`, preventing HikariCP connection-pool lock leaks).
- Heartbeats are validated in memory and flushed in `250ms` `batchUpdate` transactions, cutting redo log `fsync` writes by >90%.

## 3. What-If Engineering Boundaries (When I Would Choose Differently)

| Changed Condition | Architecture I Would Choose Instead | Reasoning |
| :--- | :--- | :--- |
| **Multi-tenant cluster + gradual daily traffic curve** | Burstable **CPU limits** + **KEDA / HPA** (RPS or pending-queue depth) | Prevents Noisy Neighbor CPU starvation and saves node cost during off-peak hours |
| **Limited-stock flash sales or 500k+ SKU catalog** | **Redis Cluster/Sentinel** (Lua atomic stock decrement + L1/L2 two-tier cache) | Full in-memory snapshot does not fit RAM and strong millisecond inventory consistency is required |
| **Multiple downstream consumers (billing, push, shipping)** | **Transactional Outbox (Debezium CDC) + Kafka** | Independent consumer offsets, replayability, and domain decoupling cannot be served by single-table polling |
| **`200+ visits/s` write scale or Node/AZ failure SLA** | Multi-AZ **Managed RDB (Read Replicas)** + `podAntiAffinity` + `PDB` + Redis Presence | At `60 visits/s`, single-PVC disk write I/O (`35.3%`) grew fastest; write/storage HA becomes the next boundary |
