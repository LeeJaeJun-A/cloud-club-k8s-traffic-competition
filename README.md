# Single-Node Kubernetes Traffic Challenge (`8 vCPU / 16 GiB`) — High-Throughput & Zero-Downtime Redesign

**Language**: **English** | [한국어](./README.ko.md)

> **Attribution & Scope of Contribution**
> The starter storefront, external payment simulator, `k6` load scripts, and initial Kubernetes manifests (`c59538f`) were **provided by the organizers of the Cloud Club 10th System Design Study** as a shared competition baseline.
> **My work starts after the initial baseline commit** and is structured as three incremental pull requests ([PR #1](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/1) → [PR #2](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/2) → [PR #3](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/3)): bottleneck diagnosis, architecture redesign, backend implementation, single-node Kubernetes capacity tuning, post-deploy protocol troubleshooting, and benchmark analysis.

---

## Overview

In a Black Friday storefront traffic competition on Managed Kubernetes, three teams started from the exact same codebase and were each allocated **one fixed worker node (`8 vCPU / 16 GiB`, node autoscaling disabled)**. Without adding nodes or external middleware (no Kafka, no Redis), this design achieved **1st place performance** across both the official surge + chaos test (`40 visits/s` + mid-surge `SIGKILL`) and an extended stress test (`60 visits/s` with `1,200+ RPS` read bursts + `SIGKILL`), maintaining **0 failed requests, 0 dropped visits, `< 1 ms` read P95, `4–8 ms` order P95, and `0%` CPU throttling**.

![TO-BE System Architecture](./docs/assets/architecture-to-be.png)

---

## Engineering Journey (Pull Request Timeline)

Inspect the **Pull Requests** tab to follow the exact commit-by-commit progression from the organizer's baseline to final verification:

| Phase | Pull Request | What Changed & Why |
| :--- | :--- | :--- |
| **Baseline** | `main` (`c59538f`) | Organizer-provided starter environment (`be ×1`, synchronous `2–10s` payment calls, N+1 queries over 30k seeded rows, `1 vCPU` limit throttling, `15s` readiness probe, `45s` recovery delay). |
| **Phase 1** | [**PR #1** — Architecture & K8s Redesign](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/1) | Async order dispatch (`PaymentPacer`: Token Bucket `65/s/pod` + Semaphore `400`), `FOR UPDATE SKIP LOCKED` (`+6s` lease / `1s` poll), 1s immutable JVM snapshot over online covering indexes (`ALGORITHM=INPLACE, LOCK=NONE`), `250ms` presence micro-batching, fixed `replicas: 3`, CPU limit removal on dedicated node, pinned `1.20 GiB` JVM heap, and `2G` InnoDB buffer pool. |
| **Phase 2** | [**PR #2** — Uvicorn Keep-Alive Hotfix](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/2) | Caught intermittent `0.1 req/s` `ResourceAccessException` and `12.5s` approval P95 spikes after PR #1 despite `0%` 5xx. Root-caused to Python Uvicorn's default `5s` keep-alive timeout vs HttpClient's `10s` inactivity check. Fixed with `3s` proactive idle eviction + immediate 1x idempotent retry after `GET 404`. |
| **Phase 3** | [**PR #3** — Benchmarks & Architecture Analysis](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/3) | Added official `40 visits/s` + `SIGKILL` results, extended `60 visits/s` (`1,200+ RPS`) stress results, objective comparison against Team B & Team C architectures, and bilingual (EN / KO) documentation. |

---

## Key Benchmark Results (Before → Official `40/s` → Extended `60/s`)

| Metric | Baseline (AS-IS)<br/>`5 visits/s` | Redesigned (TO-BE)<br/>`5 visits/s` | **Official Surge + `SIGKILL`**<br/>`40 visits/s` (`~216 RPS`) | **Extended Stress + `SIGKILL`**<br/>`60 visits/s` (`1,200+ RPS` spike) |
| :--- | :---: | :---: | :---: | :---: |
| **HTTP 5xx / Dropped Visits** | `0%` *(collapses on surge)* | **`0%` / `0`** | **`0%` / `0`** | **`0%` / `0`** |
| **Read & Stats P95** | `135 – 150 ms` | **`< 2 ms`** | **`0.95 – 1.0 ms`** | **`0.95 ms (< 1 ms)`** |
| **Order Receipt P95** | `~9.8 s` | **`< 5 ms`** | **`4 – 8 ms`** | **`5.5 – 8.5 ms`** |
| **Upstream Errors (`429`/`504`/Socket)** | `0` *(unpooled)* / `0.1/s` *(v1)* | **`0`** | **`0`** (`200` 100%) | **`0`** (`200` 100%) |
| **Worker CPU / Load1 per Core** | `20.5%` / `0.24` | **`2.28%` / `0.01`** | **`6.5%`** *(restart peak `13.7%`)* / `0.106` | **`~9%`** *(restart peak `18.0%`)* / `0.136` |
| **BE CPU Throttling / OOMKilled** | `4.3%` / High Risk (`3.77 GiB` heap) | **`0%` / `0`** | **`0%` / `0`** | **`0%` / `0`** |
| **Hikari Wait / MySQL Buffer Hit** | `0` (`13ms` hold) / `100%` | **`0` (`2.23ms`) / `100%`** | **`0` (`2.11ms`) / `100%`** | **`0` (`2.67ms`) / `100%`** |

---

## Why This Design Outperformed Team B and Team C

| Dimension | **Team A (This Repo)** | **Team B** *(Redis Snapshot + Outbox)* | **Team C** *(Redis Streams + Rollup Table)* |
| :--- | :--- | :--- | :--- |
| **Extra Middleware** | **None** (MySQL SSOT + JVM memory) | Redis + `payment_jobs` Outbox | Redis (5Gi PVC, AOF) |
| **Read Path** | Online covering index + **1s local snapshot (`0` DB hits/req)** | 3s Redis snapshot (returns **`503`** if >8s stale; no covering index) | **No cache** — live DB query per HTTP request (`Hikari 10`) |
| **Order Write Lock** | Single `INSERT IGNORE` (`4–8 ms`) | Global single-row `payment_admission(id=1) FOR UPDATE` (`33 ms+` even at low load) | `products FOR SHARE` + `orders` + Redis `XADD` |
| **Presence Path** | Composite index + 1s snapshot + `250ms` micro-batching | Unmodified (full table scans + per-visit `fsync`) | `last_seen` index only (live `COUNT DISTINCT` + per-visit writes) |
| **`SIGKILL` Failover** | `replicas: 3`, `4s` probe, **`+6s` lease / `1s` `SKIP LOCKED`** (`<= 5s` recovery) | `replicas: 3`, `4s` probe, `8s` lease + `2s` DB renew writes | **`replicas: 2`**, **`15s` probe**, **`40s` lease** (exceeds `10s` freshness SLA) |

---

## Deep-Dive Documentation

- **English Docs (`docs/en/`)**
  - [01. Competition Constraints & AS-IS Bottlenecks](./docs/en/01-challenge-and-bottlenecks.md)
  - [02. Architecture Decisions (ADRs), Capacity Math & What-If Boundaries](./docs/en/02-architecture-and-decisions.md)
  - [03. Protocol Troubleshooting, 40/s & 60/s Benchmarks & Team Comparison](./docs/en/03-benchmarks-and-comparison.md)
- **Korean Docs (`docs/ko/`)**
  - [한국어 README](./README.ko.md)
  - [01. 대회 제약 조건 및 AS-IS 병목 진단](./docs/ko/01-challenge-and-bottlenecks.md)
  - [02. 아키텍처 의사결정(ADR), 용량 산정 및 조건별 대안(What-If)](./docs/ko/02-architecture-and-decisions.md)
  - [03. 프로토콜 트러블슈팅, 40/s·60/s 실측 결과 및 B·C팀 비교 분석](./docs/ko/03-benchmarks-and-comparison.md)
- **Downloadable Case Study (PDF)**: [FINAL-PORTFOLIO.pdf](./portfolio/FINAL-PORTFOLIO.pdf)
