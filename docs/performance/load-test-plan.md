# 부하 테스트 계획

> 결정 근거는 ADR이, 진행 현황과 미결 사항은 [roadmap.md](../roadmap.md)가, 재고 방식 비교의 측정 방법은
> [order-stock-concurrency.md](order-stock-concurrency.md)가 소유한다. 이 문서는 **무엇을 목표로, 어떻게 재고,
> 결과를 보고 어떻게 고쳐 나가는가**만 담는다.

무엇을 바꿀지는 미리 정하지 않는다. 기준선을 재고, 드러난 병목에 맞춰 하나씩 바꾼다.
대신 **목표·통과 조건·측정 방법은 측정 전에 고정한다** — 측정 후에 정하면 나온 숫자가 곧 목표가 된다.

## 측정 전에 고정하는 것

### 목표

- **상품당 도착률 ○ req/s** — 목표 시나리오에서 거꾸로 계산한다. 예: 한정판 1,000개에 1만 명이 10초 안에 몰리면 약 1,000 req/s.
  시나리오는 roadmap 미결 사항에서 정한다
- **p99 ○ms 이하** — 위 도착률에서의 주문 API 응답 시간

목표에 도달하면 루프를 끝낸다.

### 통과 조건

**음수 재고 0건, 과판매 0건.** 모든 실행에서 고정이다. 깨지면 처리량과 무관하게 그 실행은 실패이고 버그로 다룬다
([ADR 0016](../decisions/purchase/0016-stock-reserved-at-order-not-cart.md)).

### 지표

| 지표 | 부하 | 오르는 방법 |
|---|---|---|
| **분산 TPS** | 여러 상품에 흩어진 주문([시나리오 ①](order-stock-concurrency.md#시나리오)) | 서버·커넥션 자원 |
| **상품당 TPS** | 한 상품에 몰린 주문([시나리오 ②](order-stock-concurrency.md#시나리오)) | 재고 방식. 서버를 늘려도 오르지 않는다 |

나머지 지표 정의(p99, 커넥션 풀 포화 지점, 과판매)는 [order-stock-concurrency.md](order-stock-concurrency.md#지표-정의)를 따른다.

## 대상 API

| API | 역할 |
|---|---|
| `POST /api/orders/direct` *(선행 개발 2)* | 상품 1개 바로 주문. 재고 경합만 분리해 재는 주 측정 대상 |
| `POST /api/orders` | 장바구니 주문. carts 루트 락까지 포함한 실제 구매 경로 |
| `GET /api/products`, `GET /api/products/{id}` | 주문 부하가 무관한 조회까지 번지는지 보는 대조군 |
| `POST /api/cart/items` | 혼합 부하에서 장바구니 주문의 입력을 만든다 |

**혼합 부하 비율**: 조회 80 : 장바구니 담기 15 : 주문 5(가정값). 결과에 비율을 함께 적는다.

**제외**: 결제는 `perf` 프로필의 고정 지연 스텁으로 바꾸고 지연값을 기록한다. 카카오 로그인은 부하 대상이 아니다 —
부하용 회원은 일반 가입으로 만든다.

## 측정 방법

### 부하

**도착률 기반(open model)으로 건다**(k6 `ramping-arrival-rate`). VU 수를 고정하면 서버가 느려질 때 요청도 줄어
지연이 실제보다 작게 측정된다.

| 유형 | 부하 모양 | 쓰는 때 |
|---|---|---|
| Smoke | 1~5 req/s, 1분 | 매 실행 전. 실패하면 중단 |
| Load | 도착률을 계단식으로 올리고 단계당 3분 | 무릎(p99가 임계를 넘는 지점) 찾기 |
| Stress | 무릎을 넘어 계속 | 무너지는 순서(타임아웃·5xx·풀 고갈) |
| Spike | 0 → 목표 도착률을 수 초 안에 | 목표 시나리오가 순간 집중일 때 |
| Soak | 무릎의 70%, 1시간 | 누수·락 대기 누적 확인. Access Token 30분 만료는 `perf`에서 늘린다 |

### 환경

- **MySQL 실기동.** H2는 격리 수준과 gap lock을 재현하지 않는다([ADR 0020](../decisions/purchase/0020-cart-writes-use-read-committed.md))
- **부하기와 애플리케이션은 CPU를 나눠 쓰지 않는다.** 부하기 CPU가 80%를 넘은 실행은 무효다
- `show-sql`·general log는 끈다(`perf` 프로필)
- 실행마다 기록: [order-stock-concurrency.md의 환경값](order-stock-concurrency.md#환경)에 더해 앱 CPU·메모리, JVM 힙, 커밋 해시, 트래픽 비율, 스텁 지연값

### 관측

| 대상 | 보는 값 |
|---|---|
| 애플리케이션(Actuator + Prometheus) | `hikaricp_connections_pending`·`active`, `http_server_requests` 분위수, JVM 힙·GC |
| MySQL(`performance_schema`) | `data_lock_waits`, `Innodb_row_lock_time_avg`, 활성 스레드 수 |
| 부하기(k6) | 실제 도착률, `dropped_iterations`, 응답 코드 분포 |

`dropped_iterations`가 0이 아니면 목표 도착률을 내지 못한 것이므로 그 결과는 무효다.

### 시딩

- 회원 수는 동시성보다 충분히 크게 둔다. 같은 회원의 장바구니 주문은 carts 락에 직렬화되기 때문이다(ADR 0020)
- 장바구니 주문 측정은 주문마다 항목이 삭제되므로 **요청 수만큼 `cartItem`을 시딩한다**
- 요청마다 새 `Idempotency-Key`를 보낸다([ADR 0024](../decisions/purchase/0024-order-idempotency-key-in-header.md))
- 시딩 직후 DB 덤프를 떠 두고 실행마다 복원한다
- 시딩·k6 스크립트는 저장소 루트 `performance/`에 둔다(문서 디렉터리 `docs/performance/`와 별개)

### 실행 절차

1. DB 복원, 애플리케이션 재기동
2. Smoke
3. 워밍업 2분(목표의 30%). 집계에서 제외
4. 본 측정
5. 사후 검증 SQL
6. 결과 기록

같은 조건을 **3회 반복해 중앙값**을 쓴다. 편차가 10%를 넘으면 원인을 찾기 전에는 숫자를 쓰지 않는다.

### 자동 판정

k6 threshold(p99, 예상 밖 오류율, `dropped_iterations == 0`)와 사후 SQL이 통과/실패를 낸다.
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
| 1 | 일반 회원 가입·로그인 | 부하용 회원과 토큰을 만들 수단. 범위는 [roadmap "LOCAL 로그인"](../roadmap.md#미결-사항). [ADR 0001](../decisions/auth/0001-kakao-only-oauth.md)을 대체하는 ADR이 필요하고, `uk_users_email` 때문에 카카오 계정과 같은 이메일의 처리 규칙을 그 ADR에서 정한다 |
| 2 | 상품 1개 바로 주문 | `POST /api/orders/direct` — `productId`·`quantity`·배송지, `Idempotency-Key` 헤더. 재고 차감·가격 스냅샷은 장바구니 주문과 같은 코드를 탄다. carts 락이 없어 같은 키 동시 요청이 uk에 걸리므로, **ADR 0024의 uk 위반 재조회를 먼저 구현한다**(현재 `OrderService`에 없다) |
| 3 | 관측 기반 | `spring-boot-starter-actuator`, `micrometer-registry-prometheus`. 노출은 `health`·`prometheus`만 |
| 4 | `perf` 프로필 | 결제 스텁, Access Token 만료 연장, `show-sql: false`. **측정 대상이 아닌 외부 의존만** 바꾼다 |
| 5 | E2E 시나리오 테스트 | Testcontainers MySQL + `RANDOM_PORT`. 구매 흐름(가입 → 주문 → 결제 → 취소·환불), 바로 주문, [수용 기준](order-stock-concurrency.md#수용-기준) 3종, 인증(refresh·로그아웃). `./gradlew test`와 분리한 태스크로 둔다 |

## 개선 루프

```
기준선 측정 → 병목 진단 → 하나만 바꿈 → 재측정 → (목표 미달이면 진단으로)
```

진단에 맞는 후보를 모두 시도하고도 목표에 못 미치면 루프를 멈추고, 측정 결과를 근거로 목표 시나리오를 다시 정한다.

### 기준선 측정

**진입 조건: 목표(상품당 도착률·p99) 확정, 선행 개발 1~5 완료.** 워밍업 도착률도 목표에서 정해진다.

지금 구성 그대로(단일 인스턴스, 비관적 락, HikariCP 기본값 10) 시나리오 ①·② Load·Stress, 혼합 부하, 수용 기준 3종을 돌린다.
장바구니 주문으로도 한 번 재서 바로 주문과의 차이를 기록한다.

특히 볼 것: 시나리오 ② 중에 **상품 조회 API의 p99가 함께 무너지는가.** 무너지면 `FOR UPDATE` 대기자가 커넥션을 쥐고 있다는 뜻이다.

### 병목별 대응 후보

진단에 맞는 후보 하나를 고르고, **한 번에 하나만 바꾼다.** 둘을 같이 바꾸면 무엇이 효과를 냈는지 남지 않는다.

| 진단 | 근거 지표 | 대응 후보 |
|---|---|---|
| 커넥션 풀 고갈 | `hikaricp_connections_pending` 지속 | 풀 크기 조정, 락 보유 시간 단축 |
| 상품 행 락 대기 | `data_lock_waits` 증가, 상품당 TPS 정체 | 재고 방식 전환(ADR 0025의 후보, 비교는 [order-stock-concurrency.md](order-stock-concurrency.md)) |
| 쿼리 비용 | DB CPU, 느린 쿼리 | 인덱스, N+1 제거 |
| 앱 CPU | 앱 CPU 포화, DB 여유 | 수평 확장 |

- 풀을 키워도 상품당 TPS는 오르지 않는다. 대기자만 는다
- 수평 확장 시 **인스턴스 수 × 풀 크기**가 MySQL `max_connections`를 넘지 않는지 본다
- 재고 방식을 바꾸면 0025를 대체하는 새 ADR을 쓴다

### 가용성

처리량 병목과 별개라 루프에 넣지 않는다. 다중 인스턴스 구성이 생기면 부하 중 인스턴스 1대 종료와 롤링 배포를 검증한다
(스케줄러 중복은 [deployment.md](../deployment.md#서버를-여러-대로-늘릴-때--스케줄러)).

## 결과 기록

실행 하나당 파일 하나: `docs/performance/results/YYYY-MM-DD-<회차>-<바꾼 것>.md`. 진단, 바꾼 것과 이유, 환경값, 3회 결과와 중앙값,
판정을 담는다. 루프가 끝나면 요약을 roadmap.md에 반영한다.
