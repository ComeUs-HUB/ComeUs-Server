# 부하 테스트 계획

> 결정 근거는 ADR이, 진행 현황과 미결 사항은 [roadmap.md](../roadmap.md)가, 재고 방식 비교의 측정 방법은
> [order-stock-concurrency.md](order-stock-concurrency.md)가 소유한다. 이 문서는 **무엇을 목표로, 어떻게 재고,
> 결과를 보고 어떻게 고쳐 나가는가**만 담는다.

무엇을 바꿀지는 미리 정하지 않는다. 기준선(아무것도 바꾸지 않은 지금 구성의 측정값)을 재고, 드러난 병목에 맞춰 하나씩 바꾼다.
대신 **목표·통과 조건·측정 방법은 측정 전에 고정한다** — 측정 후에 정하면 나온 숫자가 곧 목표가 된다.

## 측정 전에 고정하는 것

### 목표

**한정판 드롭.** 재고 **100개**인 상품 1개에 몰리는 인원을 계단식으로 늘려 **상품당 최대 TPS**를 찾는다. **p99 임계는 1초**다.

- **도착률** — 1초에 서버로 들어오는 요청 수(req/s). 몰리는 인원이 늘면 도착률이 오른다
- **p99** — 요청 100건을 응답 시간 순으로 세웠을 때 99번째 값. 99%의 요청이 이 시간 안에 끝났다는 뜻이다
- **상품당 최대 TPS** — p99가 1초 이하인 최대 도착률. 정의와 p99의 집계 범위는 [order-stock-concurrency.md](order-stock-concurrency.md#지표-정의)가 소유한다
- 재고가 소진된 뒤의 요청도 상품 행을 잠그고 재고를 확인한 뒤 거절되므로 경합은 실행이 끝날 때까지 이어진다

### 통과 조건

**음수 재고 0건, 과판매 0건.** 과판매는 재고보다 많이 팔린 수량이다. 상품당 최대 TPS를 재는 기준이 아니라
**모든 실행의 전제**다. 깨지면 그 실행은 실패이고 용량이 아니라 버그로 다룬다([ADR 0016](../decisions/purchase/0016-stock-reserved-at-order-not-cart.md)).

### 지표

**TPS**는 1초에 처리를 끝낸 요청 수다. 응답이 밀리지 않는 구간에서는 도착률과 같으므로, 최대 TPS는 p99를 지키는 최대 도착률로 잰다.

| 지표 | 부하 | 오르는 방법 |
|---|---|---|
| **분산 TPS** | 여러 상품에 흩어진 주문([시나리오 ①](order-stock-concurrency.md#시나리오)) | 서버·커넥션 자원 |
| **상품당 TPS** | 한 상품에 몰린 주문([시나리오 ②](order-stock-concurrency.md#시나리오)) | 재고 방식. 서버를 늘려도 오르지 않는다 |

지표 정의는 [order-stock-concurrency.md](order-stock-concurrency.md#지표-정의)를 따른다.

## 대상 API

| API | 역할 |
|---|---|
| `POST /api/orders/direct` *(선행 개발 2)* | 상품 1개 바로 주문. 재고 경합만 분리해 재는 주 측정 대상 |
| `POST /api/orders` | 장바구니 주문. carts 행 잠금까지 포함한 실제 구매 경로 |
| `GET /api/products`, `GET /api/products/{id}` | 주문 부하 중에 조회 API의 p99가 함께 오르는지 비교한다 |
| `POST /api/cart/items` | 혼합 부하에서 장바구니 주문의 입력을 만든다 |

**혼합 부하 비율**: 조회 80 : 장바구니 담기 15 : 주문 5(가정값). 혼합 부하는 실제 사용자처럼 여러 API 요청을 섞어 보내는 측정이다.
결과에 비율을 함께 적는다.

**제외**: 결제는 `perf` 프로필의 고정 지연 스텁(실제 토스 대신 정해진 시간만큼 기다렸다 성공을 돌려주는 가짜 구현)으로
바꾸고 지연값을 기록한다. 카카오 로그인은 부하 대상이 아니다 — 부하용 회원은 일반 가입으로 만든다.

## 측정 방법

### 부하

부하 도구는 **k6**(스크립트로 정한 양만큼 HTTP 요청을 보내고 결과를 집계하는 부하 테스트 도구)다.

**도착률 기반으로 건다.** 도착률 기반은 "1초에 몇 건을 보낼지"를 정하고 서버 응답과 상관없이 그 속도로 요청을 보내는 방식이다
(k6 `constant-arrival-rate`). 반대는 **VU 기반**이다. VU(Virtual User)는 k6가 흉내 내는 가상 사용자로, 응답을 받아야 다음 요청을 보낸다.
VU 수를 고정하면 서버가 느려질 때 요청도 함께 줄어 지연이 실제보다 작게 측정된다. 한정판 오픈에서는 서버가 느려져도 사람이 덜 몰리지 않는다.

| 유형 | 부하 모양 | 쓰는 때 |
|---|---|---|
| Smoke | 1~5 req/s, 1분 | 스크립트·데이터가 맞게 동작하는지 확인. 매 실행 전, 실패하면 중단 |
| Load | 도착률 하나를 3분 유지. **도착률마다 별도 실행**으로 계단을 올린다 | 상품당 최대 TPS 찾기 |
| Stress | 상품당 최대 TPS를 넘는 도착률로 실행 | 타임아웃·5xx·커넥션 풀 고갈이 어떤 순서로 나타나는지 |
| Spike | 0에서 측정할 도착률까지 수 초 안에 | 오픈 순간처럼 한꺼번에 몰릴 때도 통과 조건이 지켜지는지 |
| Soak | 상품당 최대 TPS의 70%, 1시간 | 오래 돌릴 때 메모리·커넥션이 새거나 락 대기가 쌓이는지. Access Token 30분 만료는 `perf`에서 늘린다 |

계단 하나가 실행 하나이므로 **실행마다 재고가 100으로 복원되고 사후 검증 SQL도 실행마다 돈다**(아래 실행 절차).
그래서 모든 계단에서 과판매를 검증한다.

### 환경

- **MySQL 실기동.** H2는 격리 수준과 gap lock을 재현하지 않는다([ADR 0020](../decisions/purchase/0020-cart-writes-use-read-committed.md))
- **부하기(k6를 돌리는 머신)와 애플리케이션은 CPU를 나눠 쓰지 않는다.** 부하기 CPU가 80%를 넘은 실행은 무효다
- `show-sql`·general log(실행한 SQL을 모두 남기는 로그)는 끈다(`perf` 프로필)
- 실행마다 기록: [order-stock-concurrency.md의 환경값](order-stock-concurrency.md#환경)에 더해 앱 CPU·메모리, JVM 힙(애플리케이션이 쓰는 메모리 상한), 커밋 해시, 트래픽 비율, 스텁 지연값

### 관측

| 대상 | 보는 값 |
|---|---|
| 애플리케이션 — Actuator(앱 상태·지표를 HTTP로 내보내는 Spring 모듈) + Prometheus(그 지표를 주기적으로 수집해 저장하는 도구) | `hikaricp_connections_pending`(DB 커넥션을 기다리는 요청 수)·`active`(사용 중인 커넥션 수), `http_server_requests` 응답 시간 분위수, JVM 힙·GC(메모리 회수) |
| MySQL — `performance_schema`(MySQL 내부 동작을 조회하는 시스템 테이블) | `data_lock_waits`(락을 기다리는 트랜잭션), `Innodb_row_lock_time_avg`(행 락 평균 대기 시간), 활성 스레드 수 |
| 부하기(k6) | 실제 도착률, `dropped_iterations`(정한 도착률을 내지 못해 못 보낸 요청 수), 응답 코드 분포 |

`dropped_iterations`가 0이 아니면 목표 도착률을 내지 못한 것이므로 그 결과는 무효다.

### 시딩

시딩은 측정 전에 회원·상품·장바구니 같은 테스트 데이터를 미리 넣어 두는 작업이다.

- 회원 수는 동시 요청 수보다 충분히 크게 둔다. 같은 회원의 장바구니 주문은 carts 행 잠금 때문에 한 줄로 처리되기 때문이다(ADR 0020)
- 장바구니 주문 측정은 주문마다 항목이 삭제되므로 **요청 수만큼 `cartItem`을 시딩한다**
- 요청마다 새 `Idempotency-Key`(같은 주문의 중복 요청을 구분하는 키)를 보낸다([ADR 0024](../decisions/purchase/0024-order-idempotency-key-in-header.md))
- 시딩 직후 DB 덤프(DB 전체를 파일로 떠 둔 사본)를 만들어 두고 실행마다 복원한다
- 시딩·k6 스크립트는 저장소 루트 `performance/`에 둔다(문서 디렉터리 `docs/performance/`와 별개)

### 실행 절차

1. DB 복원(재고 100개 포함), 애플리케이션 재기동
2. Smoke
3. 워밍업 2분(낮은 도착률, 별도 상품). 기동 직후에는 JVM이 코드를 최적화하는 중이라 느리므로 이 구간은 집계에서 제외한다
4. 본 측정
5. 사후 검증 SQL
6. 결과 기록

같은 조건을 **3회 반복해 중앙값**(세 값 중 가운데 값)을 쓴다. 편차가 10%를 넘으면 원인을 찾기 전에는 숫자를 쓰지 않는다.

### 자동 판정

k6 threshold(실행이 끝나면 k6가 지표를 기준값과 비교해 통과/실패를 내는 설정)로 p99, 예상 밖 오류율,
`dropped_iterations == 0`을 판정하고, 사후 SQL로 통과 조건을 판정한다.
`P002`(재고 부족) 거절은 정상 응답이다 — 오류율에는 5xx, 타임아웃, 예상 밖 4xx만 센다.

```sql
-- 하나라도 0이 아니면 실패
SELECT COUNT(*) AS negative_stock FROM products WHERE stock_quantity < 0;

-- 재고를 돌려받는 상태는 CANCELLED뿐이다. REFUND_IN_PROGRESS는 아직 복구 전이라 포함한다
SELECT GREATEST(COALESCE(SUM(oi.quantity), 0) - :initial_stock, 0) AS oversold
FROM order_items oi JOIN orders o ON o.id = oi.order_id
WHERE oi.product_id = :product_id AND o.status <> 'CANCELLED';
```

## 선행 개발

기준선 측정 전에 필요하다. 1·2는 테스트용 우회로가 아니라 **정식 기능**으로 만든다 — 운영과 다른 경로로 잰 숫자는 의미가 없다.

```
1 일반 회원 가입 ─┐
2 바로 주문      ─┼─→ 5 E2E 통과 ─→ 기준선 측정
3 관측 기반      ─┤
4 perf 프로필    ─┘
```

| # | 작업 | 내용 |
|---|---|---|
| 1 | 일반 회원 가입·로그인 | 부하용 회원과 토큰을 만들 수단. 범위는 [roadmap "LOCAL 로그인"](../roadmap.md#미결-사항). [ADR 0001](../decisions/auth/0001-kakao-only-oauth.md)을 대체하는 ADR이 필요하고, `uk_users_email`(이메일 중복을 막는 DB 제약) 때문에 카카오 계정과 같은 이메일의 처리 규칙을 그 ADR에서 정한다 |
| 2 | 상품 1개 바로 주문 | `POST /api/orders/direct` — `productId`·`quantity`·배송지, `Idempotency-Key` 헤더. 재고 차감·가격 스냅샷은 장바구니 주문과 같은 코드를 탄다. carts 행 잠금이 없는 경로라 **착수 전에 [ADR 0027](../decisions/purchase/0027-idempotency-uk-violation-responds-conflict.md)(uk 위반 409)을 다시 보는 ADR을 쓴다** |
| 3 | 관측 기반 | `spring-boot-starter-actuator`, `micrometer-registry-prometheus`(Actuator 지표를 Prometheus 형식으로 내보내는 라이브러리). 노출은 `health`·`prometheus`만 |
| 4 | `perf` 프로필 | 부하 측정용 설정 묶음. 결제 스텁, Access Token 만료 연장, `show-sql: false`. **측정 대상 로직(주문·재고)은 바꾸지 않는다** |
| 5 | E2E 시나리오 테스트 | E2E는 실제 서버를 띄워 HTTP 요청으로 가입부터 결제까지 이어서 확인하는 테스트다. Testcontainers(테스트 중에 Docker로 실제 MySQL을 띄우는 라이브러리) + `RANDOM_PORT`(테스트용 서버를 빈 포트로 실제 기동). 구매 흐름(가입 → 주문 → 결제 → 취소·환불), 바로 주문, [수용 기준](order-stock-concurrency.md#수용-기준) 3종, 인증(refresh·로그아웃). `./gradlew test`와 분리한 태스크로 둔다 |

## 개선 루프

```
기준선 측정(상품당 최대 TPS) → 병목 진단 → 하나만 바꿈 → 재측정 → (최대 TPS가 올랐으면 다시 진단으로)
```

진단에 맞는 후보가 남지 않거나, 바꿔도 상품당 최대 TPS가 오르지 않으면 루프를 끝낸다. 마지막 상품당 최대 TPS가 이 구성의 용량이다.

### 기준선 측정

**진입 조건: 선행 개발 1~5 완료.**

지금 구성 그대로(단일 인스턴스, 비관적 락, HikariCP 커넥션 풀 기본값 10개) 시나리오 ①·② Load·Stress, 혼합 부하, 수용 기준 3종을 돌린다.
장바구니 주문으로도 한 번 재서 바로 주문과의 차이를 기록한다.

특히 볼 것: 시나리오 ② 중에 **상품 조회 API의 p99가 1초를 넘는가.** 넘으면서 `hikaricp_connections_pending`이 0보다 크면
`FOR UPDATE`(행을 잠그고 읽는 SQL)로 대기 중인 주문 요청이 커넥션을 쥐고 있어 조회 요청이 커넥션을 받지 못한다는 뜻이다.

### 병목별 대응 후보

진단에 맞는 후보 하나를 고르고, **한 번에 하나만 바꾼다.** 둘을 같이 바꾸면 무엇이 효과를 냈는지 남지 않는다.

| 진단 | 근거 지표 | 대응 후보 |
|---|---|---|
| 커넥션 풀 고갈 | `hikaricp_connections_pending`이 계속 0보다 큼 | 풀 크기 조정, 락 보유 시간 단축 |
| 상품 행 락 대기 | `data_lock_waits` 증가, 상품당 TPS가 더 오르지 않음 | 재고 방식 전환(ADR 0025의 후보, 비교는 [order-stock-concurrency.md](order-stock-concurrency.md)) |
| 쿼리 비용 | DB CPU 사용률, 느린 쿼리 | 인덱스, N+1(목록 1번 조회 후 항목마다 쿼리가 1번씩 더 나가는 문제) 제거 |
| 앱 CPU | 앱 CPU 포화, DB는 여유 | 수평 확장(같은 애플리케이션 서버를 여러 대로 늘림) |

- 풀을 키워도 상품당 TPS는 오르지 않는다. 같은 행을 기다리는 요청만 는다
- 수평 확장 시 **인스턴스 수 × 풀 크기**가 MySQL `max_connections`(MySQL이 받는 최대 커넥션 수)를 넘지 않는지 본다
- 재고 방식을 바꾸면 0025를 대체하는 새 ADR을 쓴다

### 가용성

처리량 병목과 별개라 루프에 넣지 않는다. 다중 인스턴스 구성이 생기면 부하 중 인스턴스 1대 종료와 롤링 배포(서버를 한 대씩 차례로
새 버전으로 바꾸는 배포)를 검증한다(스케줄러 중복은 [deployment.md](../deployment.md#서버를-여러-대로-늘릴-때--스케줄러)).

## 결과 기록

실행 하나당 파일 하나: `docs/performance/results/YYYY-MM-DD-<회차>-<바꾼 것>.md`. 진단, 바꾼 것과 이유, 환경값, 3회 결과와 중앙값,
판정을 담는다. 루프가 끝나면 요약을 roadmap.md에 반영한다.
