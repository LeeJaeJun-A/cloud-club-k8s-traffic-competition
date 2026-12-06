# 02. 아키텍처 의사결정(ADR), 단일 노드 용량 산정 및 조건별 대안(What-If)

**언어 선택**: [English](../en/02-architecture-and-decisions.md) | **한국어**

![TO-BE 시스템 아키텍처](../assets/architecture-to-be.png)

## 1. 단일 노드(`8 vCPU / 16 GiB`) 용량 배분 설계

kubelet·시스템 예약분을 제외한 실가용 자원(`~7.5 vCPU / ~14.5 GiB`) 안에서 `RollingUpdate (maxSurge: 1)` 중에도 `Pending`이 발생하지 않도록 예약량을 역산했습니다.

| 워크로드 | 복제본 | CPU Req / Limit | Mem Req / Limit | 런타임·프로브 핵심 설계 |
| :--- | :---: | :---: | :---: | :--- |
| **`fe` (NGINX)** | `2` | `50m` / `200m` | `32Mi` / `128Mi` | 유휴 1코어 회수, 프록시 무중단 이중화(`maxUnavailable: 0`) |
| **`db` (MySQL 8.4)** | `1` *(PVC)* | `1500m` / **미설정** | `2Gi` / `4Gi` | `--innodb-buffer-pool-size=2G --max-connections=250` (버퍼 풀 적중률 100%) |
| **`be` (Spring Boot)** | **3 (상시 예열)** | `1200m` / **미설정** | `1536Mi` / `2Gi` | `-XX:InitialRAMPercentage=60 -XX:MaxRAMPercentage=60` (`1.20 GiB` 고정), `Tomcat 200`, `Hikari 20`, `readinessProbe 2s × 2 (<= 4s)`, `preStop: sleep 5`, `hikari.initialization-fail-timeout: 60000` |
| **합계** | **6 Pods** | **상시 `5.2 vCPU`**<br/>*(롤아웃 피크 `6.4 vCPU`)* | **상시 `6.56 GiB` req**<br/>*(Limit `10.25 GiB`)* | 가용 `7.5 vCPU` 이내 안착, `SIGKILL` 시 2대(67% 용량) 즉시 흡수 |

## 2. 핵심 의사결정 (Why This Over That)

### ADR-01. 왜 Kafka와 Redis를 모두 배제하고 MySQL SSOT + 1초 불변 스냅샷을 택했는가?
- **Dual-Write 실격 리스크와 중복 구현**: 브로커에 먼저 발행하고 DB 커밋 전 `SIGKILL`을 맞으면 주문 조회 시 `404`로 즉시 실격됩니다. 반대로 DB 선커밋 후 발행하면 크래시 누락 대비 DB 폴링 복구 워커를 어차피 똑같이 만들어야 하므로, 1:1 소비 구조에서 브로커는 자원 잠식과 단일 브로커 SPOF만 늘렸습니다.
- **데이터 크기와 허용 최신성**: 캐시 대상이 **상품 15개 + 거래액 1개 + 접속자 16개**(10KB 미만)뿐이고 `10s / 30s` 지연이 허용되므로, 1초마다 커버링 인덱스 쿼리 3회로 JVM 내 `volatile` 불변 스냅샷을 교체하는 방식이 Redis보다 빠르고(`< 1ms`) Cache Stampede와 수동 초기화 부담을 원천 제거했습니다. 단건 주문 조회(`GET /api/orders/{id}`)는 DB PK 직조회를 유지했습니다.

### ADR-02. 왜 HPA 대신 고정 3중화(`replicas: 3`)와 CPU Limit 해제를 택했는가?
- `0초` 만에 8~12배로 뛰는 계단 함수 부하에서는 HPA 기동·예열(`40~55초`) 동안 초기 폭주를 놓칩니다. 이미 고정 할당된 전용 노드에서는 상시 3대 예열 비용이 없고, CPU Limit을 해제해 CFS 스로틀링(`0%`)과 `SIGKILL` 직후 재기동 지연을 없앴습니다.

### ADR-03. Token Bucket(`65/s/Pod`) + Semaphore(`400`) + `SKIP LOCKED`(`+6s` / `1s`)
- 외부 결제의 `30초` 기한은 **외부 서버 도착 시각**부터 카운트되므로, Semaphore만 두면 버스트 시 상대 대기열에 쌓여 `504 FAILED` 만료 손실이 발생합니다.
- 3대 합산 `195/s`(한도 `200/s` 직하)로 발신 속도를 조율하고 초과분은 30초 타이머가 돌지 않는 자체 MySQL `PENDING`에서 순차 소화했습니다. `GET /payments/{id}`는 한도를 소모하지 않으므로 제어기에서 분리했고, `+6초` 초기 리스 + `1초` `SKIP LOCKED` 복구로 `SIGKILL` 최악 조건에서도 `5초` 이내(목표 10초) 상태 반영을 보장했습니다.

### ADR-04. 온라인 무잠금 DDL, 커넥션 고정 `GET_LOCK`, Heartbeat `250ms` 배칭
- 기존 PVC 데이터 위에서 무중단으로 커버링 인덱스 3종을 생성하도록 앱 기동 시 **단일 물리 JDBC `Connection`(`ConnectionCallback`) 안에서 `GET_LOCK` → `ALTER TABLE ... ALGORITHM=INPLACE, LOCK=NONE` → `RELEASE_LOCK` 절차**를 자동 실행했습니다.
- Heartbeat는 메모리 선검증 후 `250ms` 단위로 `batchUpdate`하여 디스크 redo log `fsync`를 90% 이상 절감했습니다.

## 3. 조건이 달랐다면 어떻게 설계했을 것인가 (What-If)

| 달라진 조건 | 채택했을 대안 아키텍처 | 전환 근거 |
| :--- | :--- | :--- |
| **공용 멀티테넌트 클러스터 + 완만한 일간 파형** | Burstable **CPU Limit 유지 + KEDA / HPA** | 이웃 워크로드로의 Noisy Neighbor 방지 및 비피크 시간대 노드 비용 절감 |
| **선착순 한정 재고 차감 또는 수십만 SKU 카탈로그** | **Redis Cluster/Sentinel** (Lua 원자적 재고 차감 + L1/L2 2계층 캐시) | 전수 로컬 스냅샷 적재 불가 및 밀리초 단위 강한 일관성 필수 |
| **정산·알림·배송 등 다수 하류 서비스 구독** | **Transactional Outbox(Debezium CDC) + Kafka** | 다수 컨슈머의 독립 오프셋 관리·재처리(Replay)·도메인 결합도 분리 필요 |
| **`200+ 방문/s` 쓰기 확장 또는 노드(AZ) 전체 장애 대응** | **관리형 Multi-AZ RDB(Read Replica)** + `podAntiAffinity` + `PDB` + Redis Presence | `60 방문/s`에서 단일 PVC 디스크 쓰기(`35.3%`)가 가장 먼저 상승; 스토리지 HA 및 쓰기 분리가 다음 경계 |
