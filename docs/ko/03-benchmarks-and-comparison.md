# 03. 프로토콜 트러블슈팅, 40/s·60/s 실측 결과 및 Team B·C 비교 분석

**언어 선택**: [English](../en/03-benchmarks-and-comparison.md) | **한국어**

## 1. 2차 개선 트러블슈팅: Uvicorn `5초` Keep-Alive 반쯤 닫힌 소켓 리셋

1차 개선(PR #1) 배포 직후 모든 HTTP 5xx는 `0%`, API 지연은 `< 5ms`로 떨어졌으나 Grafana 세부 패널에서 `POST /payments`의 **`ResourceAccessException` `0.1 req/s` 발생**과 **승인 P95 `9.8s → 12.5s` 스파이크**를 포착했습니다.

- **원인**: 외부 결제 서버(Python Uvicorn)의 기본 `--timeout-keep-alive`는 `5초`인 반면, 1차 배포본 HttpClient 5의 비활성 검증 주기는 `10초`였습니다. `5~10초` 유휴 연결은 이미 Uvicorn이 `FIN`을 보낸 반쯤 닫힌 소켓이었고, 이를 재사용하다 소켓 리셋과 복구 스케줄러 대기(`+2~3초`)가 추가되고 있었습니다.
- **조치 (PR #2)**: `keepAliveStrategy(3s)`, `evictIdleConnections(3s)`, `validateAfterInactivity(500ms)` 적용 및 비타임아웃 소켓 리셋 시 `GET /payments/{id}` `404` 확인 후 즉시 1회 멱등 재시도 추가.
- **결과**: 이후 모든 공식 `40 방문/s` 및 확장 `60 방문/s` 실험에서 **`ResourceAccessException` 0건**, 승인 P95 **`<= 9.9s`** 안정화.

---

## 2. 실운영 클러스터 단계별 실측 증빙

### 2.1 공식 본 시나리오 (`5 → 40 방문/s` + `18:19:30` `SIGKILL`)
- **5xx `0%`, 방문 누락 `0건`**, 상품 조회 P95 **`1.0 ms`**, 접속·통계 P95 **`0.95 ms`**, 주문 접수 P95 **`4~8 ms`**, 외부 결제 **`200 none` 100%**, 워커 CPU **`6.5%`**(재기동 피크 `13.7%`), CPU 스로틀링 **`0%`**, Hikari 대기 **`0`**(`59.1 µs`), MySQL 버퍼 풀 적중률 **`100%`**.

![공식 40 방문/s 부하 및 상품 조회](../assets/official-40-k6-products.png)
![공식 40 방문/s 주문 결제 및 접속 통계](../assets/official-40-orders-presence.jpg)

### 2.2 확장 한계 실험 (`60 방문/s` + `1,200+ RPS` 스파이크 + `18:52` `SIGKILL`)
- `60 방문/s` 지속 부하 중 **Pod당 `410 req/s`(합산 `1,200+ RPS`) 조회 스파이크**, Pod당 `70 req/s` 주문 버스트, 그리고 `18:52` 실행 중 BE 강제 종료(`k5tcp` 재기동)가 겹쳤음에도 **5xx 0%, 조회 P95 0.95 ms, 주문 접수 P95 5.5~8.5 ms, 외부 결제 오류 0건, 워커 CPU ~9%(피크 18.0%), MySQL 438 ops/s(Rollback 0, 버퍼 풀 100%), 디스크 busy 30~35.3%** 수치를 기록했습니다.
- **용량 예측 모델 검증**: 실험 전 `40/s` 지표로 추산했던 예측(`PENDING 65~85건`, CPU `~10%/20%`, DB `~390 ops/s`, 디스크 `~40%`)과 실측(`PENDING 68~84건`, CPU `~9%/18.0%`, DB `424~438 ops/s`, 디스크 `30~35.3%`)이 거의 정확히 일치했습니다.

![확장 60 방문/s 주문 결제 무결성](../assets/surge-60-orders.png)
![확장 60 방문/s 워커 CPU 및 메모리](../assets/surge-60-node-cpu.png)
![확장 60 방문/s MySQL 쿼리 및 디스크 IO](../assets/surge-60-db-disk.png)

---

## 3. 경쟁 아키텍처 비교 분석 (Team A vs Team B vs Team C)

### vs Team B *(Redis 공유 스냅샷 + MySQL Outbox `payment_jobs`)*
1. **주문 입구 전역 단일 행 직렬화 락**: Team B는 미처리 주문 상한을 세기 위해 모든 신규 주문이 `SELECT id FROM payment_admission WHERE id = 1 FOR UPDATE` 단일 행 락을 먼저 잡고 `COUNT(*)`와 3개 테이블 쓰기(총 7회 SQL)를 직렬 실행했습니다(저부하에서도 `33 ms`). Team A는 락 없는 단일 `INSERT IGNORE` 1회로 `60/s` 폭주에서도 `5.5~8.5 ms`를 기록했습니다.
2. **인덱스·버퍼 풀(`128MB`) 미조정 및 `8초` 초과 시 `503` 반환**: Team B는 `db.yaml`(`512Mi`)과 `orders` 커버링 인덱스를 기본값으로 두어 적체 시 DB CPU가 `7.28 코어`까지 치솟았고 스냅샷 지연 시 자발적으로 `503`을 반환했습니다. Team A는 `2G` 버퍼 풀 + 온라인 커버링 인덱스 + 무중단 1초 스냅샷으로 `5xx 0%`를 지켰습니다.
3. **`Presence` 경로 미개선 및 `2초` 주기 DB Lease 갱신 쓰기**: Team B는 `presence_sessions` Full Scan·단건 쓰기를 그대로 두었고 진행 중 결제마다 2초마다 DB `UPDATE`를 날렸습니다.

### vs Team C *(Redis Streams + 실시간 집계 테이블 `product_sales_totals`)*
1. **캐시 부재로 인한 매 조회 DB 직접 타격**: 인메모리 스냅샷 없이 모든 조회가 `Hikari 10`과 MySQL을 직접 타격했습니다(사전 폭주 시 노드 CPU `99.9%`, Hikari 대기 `82개`, P95 `1.1~2.37s`). Team A는 조회 API DB 접근 `0회`로 `1,200+ RPS`에서도 `0.95 ms`를 유지했습니다.
2. **승인 시점 인기 상품 Hot Row 잠금 경합**: 승인 트랜잭션마다 `product_sales_totals`의 같은 상품 행에 `ON DUPLICATE KEY UPDATE` 경합이 걸려 주문 확정이 지연되었습니다. Team A는 쓰기 경로에서 집계를 완전히 분리했습니다.
3. **`SIGKILL` 취약성 (`replicas: 2`, `15s` 프로브, `40s` 고정 리스)**: 2대 중 1대 종료 시 즉시 용량 50% 상실, `15초` 기본 프로브 동안 죽은 Pod로 요청 유입, 그리고 `40초` 리스로 인해 `SIGKILL`된 Pod의 승인 건이 `10초` 실시간성 기준을 구조적으로 초과했습니다(Team A는 `3대`, `4초` 격리, `+6s`/`1s` `SKIP LOCKED`로 `<= 5초` 회수).
