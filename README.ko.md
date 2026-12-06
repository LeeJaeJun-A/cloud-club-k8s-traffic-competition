# 단일 K8s 노드(`8 vCPU / 16 GiB`) 트래픽 챌린지 — 고부하·무중단 아키텍처 재설계

**언어 선택**: [English](./README.md) | **한국어**

> **기여 범위 및 출처 안내 (Attribution & Scope)**
> 초기 커머스 앱, 외부 결제 시뮬레이터, `k6` 부하 스크립트, 기본 Kubernetes 매니페스트(`c59538f`)는 **Cloud Club 10th System Design Study** 운영진이 대회 공통 환경으로 제공한 베이스라인입니다.
> **본인의 작업은 초기 베이스라인 커밋 이후부터 시작되며**, 문제 진단 → 아키텍처 재설계 → 백엔드·인프라 구현 → 프로토콜 트러블슈팅 → 벤치마크 비교 분석의 전 과정을 3개의 단계별 PR([PR #1](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/1) → [PR #2](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/2) → [PR #3](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/3))로 투명하게 기록했습니다.

---

## 프로젝트 개요

블랙프라이데이 오픈 시점의 급격한 트래픽 폭주를 가정한 관리형 Kubernetes 챌린지에서, 3개 팀이 동일한 코드베이스와 **고정 단일 워커 노드(`8 vCPU / 16 GiB`, 노드 오토스케일링 비활성)** 조건으로 경쟁했습니다. Kafka·Redis 같은 외부 미들웨어를 추가하지 않고 MySQL 단일 원본(SSOT)과 런타임·커널·프로토콜 전 구간 정렬만으로 공식 폭주(`40 방문/s` + `SIGKILL`)와 확장 한계 실험(`60 방문/s` · 순간 `1,200+ RPS` + `SIGKILL`) 모두 **실패 0건, 방문 누락 0건, 조회 P95 1ms 이하, 주문 접수 P95 4~8ms, CPU 스로틀링 0%** 수준을 달성하며 3개 팀 중 가장 우수한 결과를 기록했습니다.

![TO-BE 시스템 아키텍처](./docs/assets/architecture-to-be.png)

---

## 단계별 해결 과정 (Pull Requests 타임라인)

상단 **Pull Requests** 탭에서 베이스라인부터 최종 결과까지의 실제 코드 변경과 의사결정 근거를 순서대로 확인할 수 있습니다.

| 단계 | Pull Request | 핵심 변경 사항 및 의도 |
| :--- | :--- | :--- |
| **초기 환경** | `main` (`c59538f`) | 운영진 제공 베이스라인 (`be ×1`, 동기 결제 `2~10초`, 시드 3만 건 위 N+1 조회, `1 vCPU` 스로틀링, `15초` 프로브, `45초` 복구 지연) |
| **1차 개선** | [**PR #1** — 아키텍처·K8s 용량 재설계](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/1) | 비동기 발신 제어(`PaymentPacer`: Token Bucket `65/s/Pod` + Semaphore `400`), `SKIP LOCKED`(`+6s` 리스/`1s` 주기), 온라인 커버링 인덱스(`INPLACE, LOCK=NONE`) + 1초 불변 스냅샷, `250ms` 접속 배칭, 고정 3중화(`replicas: 3`), 전용 노드 CPU Limit 해제, JVM Heap `1.20 GiB` 고정, MySQL `2G` 버퍼 풀 적용 |
| **2차 핫픽스** | [**PR #2** — Uvicorn Keep-Alive 트러블슈팅](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/2) | 1차 배포 후 5xx `0%`인데도 포착된 `ResourceAccessException 0.1 req/s`와 승인 P95 `12.5s` 스파이크 추적 → 외부 결제 Uvicorn 기본 Keep-Alive(`5초`) vs HttpClient(`10초`) 불일치 규명 → `3초` 선제 정리 및 `GET 404` 확인 후 즉시 재시도로 `0건` 해소 |
| **3차 문서화** | [**PR #3** — 40/60s 실측 결과 및 비교 분석](https://github.com/LeeJaeJun-A/cloud-club-k8s-traffic-competition/pull/3) | 공식 `40 방문/s` + `SIGKILL` 및 확장 `60 방문/s`(`1,200+ RPS`) 실측 Grafana 증빙, Team B·Team C 아키텍처 비교 분석, 영문·국문 기술 문서 및 PDF 포트폴리오 수록 |

---

## 단계별 실측 결과 요약

| 관측 지표 | 개선 전 (AS-IS)<br/>평시 `5 방문/s` | 개선 후 (TO-BE)<br/>평시 `5 방문/s` | **공식 폭주 + `SIGKILL`**<br/>`40 방문/s` (`~216 RPS`) | **확장 한계 + `SIGKILL`**<br/>`60 방문/s` (`1,200+ RPS` 피크) |
| :--- | :---: | :---: | :---: | :---: |
| **HTTP 5xx / 방문 누락** | `0%` *(폭주 시 마비)* | **`0%` / `0건`** | **`0%` / `0건`** | **`0%` / `0건`** |
| **상품·통계·접속 조회 P95** | `135 ~ 150 ms` | **`< 2 ms`** | **`0.95 ~ 1.0 ms`** | **`0.95 ms (< 1 ms)`** |
| **주문 접수 P95** | `~9.8 s` | **`< 5 ms`** | **`4 ~ 8 ms`** | **`5.5 ~ 8.5 ms`** |
| **외부 결제 오류 (`429`/`504`/소켓)** | `0` *(미풀링)* / `0.1/s` *(1차)* | **`0건`** | **`0건`** (`200` 100%) | **`0건`** (`200` 100%) |
| **워커 CPU / 코어당 Load1** | `20.5%` / `0.24` | **`2.28%` / `0.01`** | **`6.5%`** *(재기동 피크 `13.7%`)* / `0.106` | **`~9%`** *(재기동 피크 `18.0%`)* / `0.136` |
| **BE CPU 스로틀링 / OOM** | `4.3%` / OOM 위험(`3.77 GiB`) | **`0%` / `0건`** | **`0%` / `0건`** | **`0%` / `0건`** |
| **Hikari 대기 / MySQL 버퍼 적중률** | `0` (`13ms` 점유) / `100%` | **`0` (`2.23ms`) / `100%`** | **`0` (`2.11ms`) / `100%`** | **`0` (`2.67ms`) / `100%`** |

---

## 경쟁 아키텍처(Team B · Team C) 대비 우위 요약

| 비교 항목 | **Team A (본 설계)** | **Team B** *(Redis 스냅샷 + Outbox)* | **Team C** *(Redis Streams + 집계 테이블)* |
| :--- | :--- | :--- | :--- |
| **추가 미들웨어** | **없음** (MySQL SSOT + JVM 메모리) | Redis + `payment_jobs` Outbox | Redis (5Gi PVC, AOF) |
| **조회 경로** | 온라인 커버링 인덱스 + **1초 로컬 스냅샷 (DB `0회`)** | 3초 Redis 스냅샷 (**8초 초과 시 `503`**, 인덱스 미적용) | **캐시 없음** — 매 요청 실시간 DB 조회 (`Hikari 10`) |
| **주문 입구 잠금** | 단일 `INSERT IGNORE` (`4~8 ms`) | 전역 단일 행 `payment_admission(id=1) FOR UPDATE` (`33 ms+`) | `products FOR SHARE` + `orders` + Redis `XADD` |
| **접속자(`Presence`)** | 복합 인덱스 + 1초 스냅샷 + `250ms` 배칭 | 미개선 (매 조회 Full Scan + 매 방문 단건 쓰기) | `last_seen` 인덱스만 추가 (매 조회 실시간 스캔) |
| **강제 종료(`SIGKILL`) 대응** | `replicas: 3`, `4s` 프로브, **`+6s` 리스 / `1s` `SKIP LOCKED`** (`<= 5s` 회수) | `replicas: 3`, `4s` 프로브, `8s` 리스 + `2s` DB 연장 쓰기 | **`replicas: 2`**, **`15s` 프로브**, **`40s` 리스** (`10s` 기준 초과) |

---

## 상세 기술 문서

- **한국어 문서 (`docs/ko/`)**
  - [01. 대회 제약 조건 및 AS-IS 병목 진단](./docs/ko/01-challenge-and-bottlenecks.md)
  - [02. 아키텍처 의사결정(ADR), 용량 산정 및 조건별 대안(What-If)](./docs/ko/02-architecture-and-decisions.md)
  - [03. 프로토콜 트러블슈팅, 40/s·60/s 실측 결과 및 B·C팀 비교 분석](./docs/ko/03-benchmarks-and-comparison.md)
- **영문 문서 (`docs/en/`)**
  - [English README](./README.md)
  - [01. Competition Constraints & AS-IS Bottlenecks](./docs/en/01-challenge-and-bottlenecks.md)
  - [02. Architecture Decisions (ADRs), Capacity Math & What-If Boundaries](./docs/en/02-architecture-and-decisions.md)
  - [03. Protocol Troubleshooting, 40/s & 60/s Benchmarks & Team Comparison](./docs/en/03-benchmarks-and-comparison.md)
- **PDF 포트폴리오 (A4 9p)**: [FINAL-PORTFOLIO.pdf](./portfolio/FINAL-PORTFOLIO.pdf)
