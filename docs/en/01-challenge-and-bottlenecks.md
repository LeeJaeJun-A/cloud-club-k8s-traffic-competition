# 01. Competition Constraints & AS-IS Bottleneck Analysis

**Language**: **English** | [한국어](../ko/01-challenge-and-bottlenecks.md)

## 1. Competition Rules & Fixed Infrastructure Constraints

Organized by the **Cloud Club 10th System Design Study**, this challenge simulated a Black Friday flash-traffic event on a Managed Kubernetes cluster. Every team started from the exact same starter application (NGINX frontend, Spring Boot 4.2 / Java 21 backend, MySQL 8.4, and an organizer-managed FastAPI + SQLite payment simulator) under strict constraints:

1. **Single Fixed Worker Node (`8 vCPU / 16 GiB`)**: Node autoscaling was disabled, and each team's workloads were pinned to a dedicated worker node via `NoSchedule` taint.
2. **Step-Function Surge + Unannounced `SIGKILL`**: Steady traffic (`5 visits/s`, ~`27 RPS`) jumped with **zero ramp-up (`0s`)** to `40 visits/s` (~`216 RPS`) in the official test — and `60 visits/s` (~`324 RPS`, with `1,200+ RPS` read bursts) in the extended test. Mid-surge, organizers killed one live `be` container with `SIGKILL` (recovery target: `<= 60s`).
3. **Immutable Upstream Payment Gateway**: Fixed at `200 starts/s`, `2–10s` processing latency (mean `6s`), and a **`30s` deadline counted from HTTP arrival at the payment server (`504 FAILED`)**.
4. **Zero-Tolerance Correctness (Instant Disqualification)**: Slow responses or explicit rejections only reduced scores, whereas **any single duplicate charge, wrong amount, false-positive approval, or lost order (`404` after returning `200 OK`) triggered instant disqualification**.

## 2. Hidden Topology Facts Discovered Before Writing Code

Inspecting the cluster provisioning configs before designing avoided three costly mistakes:
- **`k6` Bypassed NGINX (`fe`)**: While browser users hit `fe → be`, the official `k6` load runner called `http://be.team-a:8080` directly. Tuning NGINX `proxy_cache` alone would have yielded zero benefit during grading.
- **`NetworkPolicy` (`store-payment`) Restricted Egress to `app=be`**: Only pods carrying `app=be` in `team-a` were allowed to reach `team-a-payment`. Spinning up a separate payment-worker Deployment with a different label would have been blocked at the network layer.
- **Single-Target Prometheus Scraping**: Prometheus scraped `Service/be.team-a:8080` rather than individual pods. Scaling `be` to `N` replicas therefore displayed per-pod `1/N` request rates in Grafana — verified by cross-checking `k6` arrival rates.

## 3. AS-IS Bottlenecks (RED & USE Diagnosis)

1. **Synchronous Payment Blocking → Thread-Pool Starvation**: `POST /api/orders` held Tomcat threads (`max=50`) for `2–10s`. By Little's Law (`L = λW`), just `8 orders/s × 6s = 48` threads exhausted Tomcat and cascaded into read API timeouts.
2. **N+1 Queries & Unindexed Scans on 30,000+ Seeded Orders**: `GET /api/products` ran `1 + 15` aggregate queries per request without covering indexes (`~135 ms` P95 at idle); `GET /api/statistics/sales` scanned all rows (`~150 ms` P95); `presence_sessions` had no `last_seen` index or retention cleanup, causing full scans and per-visit `fsync` writes.
3. **Resource Misallocation & Linux CFS Throttling**: Idle `fe` (`< 0.005` cores) reserved `1 vCPU`, while `be` suffered `4.3%` CFS throttling under `limits.cpu: 1` even when node CPU averaged `2.4%`.
4. **JVM Host-RAM Heap Miscalculation & Default DB Buffer Pool**: Without `limits.memory`, JVM Ergonomics set Max Heap to `3.77 GiB` (~25% of 16 GiB host RAM), risking OOM on scale-out; MySQL ran with default `128 MB` `innodb_buffer_pool_size`.
5. **SPOF, 15s Probe Blackhole & 45s Recovery Delay**: `be` ran `replicas: 1` with `readinessProbe` `5s × 3` (`15s`) and a `+45s` serial recovery loop — structurally unable to meet the `10s` state-reflection SLA after `SIGKILL`.
