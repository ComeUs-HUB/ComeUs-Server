# 부하 테스트 계획

> 결정 근거는 ADR이, 진행 현황과 미결 사항은 [roadmap.md](../roadmap.md)가, 재고 동시성 방식 비교의 측정 방법은
> [order-stock-concurrency.md](order-stock-concurrency.md)가 소유한다. 이 문서는 **단계마다 무엇을 바꾸고,
> 어떤 테스트를 돌려, 어떤 숫자를 넘으면 다음 단계로 가는가**만 담는다.

실제 트래픽이 없으므로 부하 목표는 예측값이 아니라 **정하는 값**이다. 그래서 순서를 고정한다.
먼저 지금 시스템을 재서 기준선을 얻고, 단계마다 바꾼 것 하나와 그로 인해 넘어야 할 숫자를 함께 적는다.
근거 없는 숫자는 이 문서에 들어오지 않는다. 아직 정하지 않은 목표는 `○`로 남긴다.

## 원칙

1. **처리량은 두 지표로 나눈다.**
   - **분산 TPS** — 여러 상품에 흩어진 주문. 서버를 늘리면 오른다([시나리오 ①](order-stock-concurrency.md#시나리오))
   - **상품당 TPS** — 한 상품에 몰린 주문. DB 행 하나가 병목이라 서버를 늘려도 오르지 않고, 재고 방식을 바꿔야 오른다([시나리오 ②](order-stock-concurrency.md#시나리오))
2. **정합성은 목표치가 아니라 통과 조건이다.** 음수 재고 0건, 과판매 0건은 모든 단계·모든 실행에서 고정이다.
   깨지면 처리량과 무관하게 그 실행은 실패이고 버그로 다룬다([ADR 0016](../decisions/purchase/0016-stock-reserved-at-order-not-cart.md))
3. **목표 수치는 시나리오에서 거꾸로 계산한다.** 숫자를 고르지 않고 상황을 먼저 정한다.
   예: 한정판 1,000개에 1만 명이 10초 안에 몰리면 상품당 도착률 약 1,000 req/s
4. **한 번에 하나만 바꾼다.** 풀 크기와 인덱스를 같은 실행에서 바꾸면 어느 쪽이 효과를 냈는지 남지 않는다

## 대상 API와 트래픽 모델

| 분류 | API | 역할 |
|---|---|---|
| 핵심 쓰기 | `POST /api/orders/direct` *(신규, 선행 개발 2)* | 상품 1개 바로 주문. 재고 경합만 분리해 재는 주 측정 대상 |
| 핵심 쓰기 | `POST /api/orders` | 장바구니 기반 주문. carts 루트 락을 포함한 실제 구매 경로 전체를 재는 대조군 |
| 읽기 | `GET /api/products`, `GET /api/products/{id}` | 커넥션 풀 고갈이 무관한 요청까지 번지는지 확인하는 대조군 |
| 보조 쓰기 | `POST /api/cart/items` | 장바구니 주문의 입력(`cartItemId`)을 만든다. 혼합 부하에서만 쓴다 |
| 인증 | `POST /api/auth/refresh` | 장시간 테스트의 토큰 갱신 경로 |

**혼합 부하 비율(가정)**: 조회 80 : 장바구니 담기 15 : 주문 5. 실측 근거가 없는 가정이므로 결과에 비율을 함께 적고,
바꾸면 바꿨다는 사실을 적는다.

**측정에서 제외하는 것**

- **결제(토스페이먼츠)** — 외부 PG의 지연·한도는 이 시스템의 용량이 아니다. 결제가 포함되는 시나리오에서는
  `perf` 프로필에서 `PaymentGateway`를 고정 지연(예: 300ms) 스텁으로 바꾸고 그 지연값을 기록한다(선행 개발 4)
- **카카오 로그인** — 카카오 API에 부하를 줄 수 없고 줘서도 안 된다. 부하용 회원은 일반 회원 가입으로 만든다(선행 개발 1)
- **Access Token 만료(30분, `jwt.access-expiration`)** — 30분을 넘는 테스트(Soak)는 `perf` 프로필에서 만료를 늘리거나
  refresh를 시나리오에 넣는다. 어느 쪽을 택했는지 기록한다

## 테스트 유형

| 유형 | 부하 모양 | 답하려는 질문 | 사용 단계 |
|---|---|---|---|
| Smoke | 1~5 req/s, 1분 | 스크립트·시딩·판정이 맞게 동작하는가 | 매 실행 전 |
| Load(계단) | 도착률을 단계적으로 올리고 단계당 3분 유지 | p99가 임계를 넘는 지점(무릎)은 어디인가 | 0~3 |
| Stress | 무릎을 넘어 계속 올림 | 무너질 때 어떤 순서로 무너지는가(타임아웃·5xx·풀 고갈) | 0, 2 |
| Spike | 0 → 목표 도착률을 수 초 안에 | 한정판 오픈처럼 갑자기 몰릴 때 정합성과 거절 처리가 유지되는가 | 3 |
| Soak | 무릎의 70%, 1시간 | 커넥션 누수, 메모리 증가, 락 대기 누적이 있는가 | 1, 2 |

**도착률 기반(open model)으로 부하를 건다.** k6의 `constant-arrival-rate`·`ramping-arrival-rate`를 쓴다.
VU 수를 고정하는 방식(closed model)은 서버가 느려지면 요청도 줄어 지연이 실제보다 작게 측정된다(coordinated omission).
[지표 정의](order-stock-concurrency.md#지표-정의)의 "최대 도착률"도 이 방식이어야 맞는다.

## 환경

- **MySQL 실기동.** H2로는 격리 수준과 gap lock이 재현되지 않는다([ADR 0020](../decisions/purchase/0020-cart-writes-use-read-committed.md))
- **부하 생성기와 애플리케이션을 다른 머신(최소한 다른 컨테이너·CPU 할당)에 둔다.** 같은 CPU를 나눠 쓰면
  서버가 아니라 부하기의 한계를 재게 된다. k6 머신의 CPU가 80%를 넘은 실행은 무효다
- general log·`show-sql`은 끈다. `show-sql`은 `application.yml` 기본값이 `true`라 선행 개발 4(`perf` 프로필)가 있어야 끌 수 있다
- 실행마다 기록할 환경값: [order-stock-concurrency.md의 목록](order-stock-concurrency.md#환경)(인스턴스 수, HikariCP
  `maximum-pool-size`, `innodb_lock_wait_timeout`, DB 사양, DB 왕복 지연)에 더해 **애플리케이션 CPU·메모리 할당,
  JVM 힙 설정, 커밋 해시, 트래픽 비율, 스텁 지연값**

### 관측

| 대상 | 수단 | 보는 값 |
|---|---|---|
| 애플리케이션 | Actuator + Micrometer Prometheus(선행 개발 3) | `hikaricp_connections_pending`, `hikaricp_connections_active`, `http_server_requests` 분위수, JVM 힙·GC |
| MySQL | `performance_schema` | `data_lock_waits`(락 대기), `Innodb_row_lock_time_avg`, 활성 스레드 수 |
| 부하기 | k6 결과 JSON | 도착률, `dropped_iterations`, 응답 코드 분포 |

`dropped_iterations`가 0이 아니면 k6가 목표 도착률을 내지 못한 것이다. `maxVUs`를 올리거나 그 도착률의 결과를 무효로 본다.

## 데이터 시딩과 초기화

- **회원 수는 요청 동시성보다 충분히 크게 둔다.** 장바구니 주문은 같은 회원의 요청이 carts 루트 락에 직렬화되므로(ADR 0020)
  회원이 적으면 상품 행이 아니라 장바구니 락을 재게 된다
- 바로 주문을 쓰는 측정은 `cartItem` 시딩이 필요 없다. 장바구니 주문 대조 측정에서만, 주문이 성립하면 항목이 삭제되므로
  **요청 수만큼 `cartItem`을 미리 만든다**(시나리오 ② 10,000 요청이면 10,000개)
- 회원·토큰: 일반 회원 가입 API로 회원을 일괄 생성하고, 로그인으로 받은 access token을 파일로 저장해 k6에 넘긴다.
  로그인은 측정 구간에 넣지 않는다
- **요청마다 새 `Idempotency-Key` 헤더를 보낸다**([ADR 0024](../decisions/purchase/0024-order-idempotency-key-in-header.md)). 멱등성 시나리오에서만 고정한다
- **실행마다 DB를 같은 상태로 되돌린다.** 시딩 직후 덤프(또는 볼륨 스냅숏)를 떠 두고 실행 전에 복원한다
- 시딩 스크립트는 **저장소 루트**의 `performance/seed/`에 둔다(k6 스크립트도 같은 `performance/` 아래). 문서 디렉터리 `docs/performance/`와 다르다. 시딩 규모가 측정 규모의 실제 상한이므로 시딩 소요 시간도 기록한다

## 선행 개발

0단계 측정 전에 필요하다. 1·2는 부하 테스트만을 위한 우회로가 아니라 **정식 기능**으로 만든다 —
테스트 전용 경로는 운영 코드와 다르게 동작해 측정값의 의미를 흐린다. 3·4는 측정 기반이고,
5는 기능이 맞는지를 부하 전에 확인하는 관문이다.

```
1 일반 회원 가입 ─┐
2 바로 주문      ─┼─→ 5 E2E 통과 ─→ 0단계 기준선 ─→ 1 → 2 → 3단계
3 관측 기반      ─┤
4 perf 프로필    ─┘   (5는 4의 결제 스텁을 같은 구현으로 쓴다)
```

### 1. 일반 회원 가입·로그인

| 항목 | 내용 |
|---|---|
| 필요한 이유 | 인증이 카카오 전용이라 부하용 회원 수천 명을 만들고 토큰을 받을 방법이 없다 |
| API | `POST /api/auth/signup`(이메일·비밀번호·이름), `POST /api/auth/login`. 기존과 같이 Access Token은 응답 바디, Refresh Token은 `HttpOnly` 쿠키 |
| 변경 범위 | [roadmap 미결 사항 "LOCAL 로그인"](../roadmap.md#미결-사항)과 같다. 이메일 중복은 기존 `U001` |
| 결정 | [ADR 0001](../decisions/auth/0001-kakao-only-oauth.md)(카카오 전용)을 뒤집는다. ADR은 고치지 않으므로 **새 ADR이 0001을 대체**한다 |
| 같은 이메일 | `users.email`에 uk가 있다(`uk_users_email`). 카카오로 가입한 이메일로 일반 가입하면 uk에 걸리므로, 거절(`U001`)할지 계정을 연결할지 새 ADR에서 정한다 |
| 측정 영향 | BCrypt는 의도적으로 느리다. 로그인은 시딩 단계에서만 호출한다 |
| 완료 조건 | 가입 → 로그인 → `GET /api/users/me` 통과. 같은 이메일 규칙 테스트 |

### 2. 상품 1개 바로 주문

| 항목 | 내용 |
|---|---|
| 필요한 이유 | 주문 입력이 `cartItemId` 목록뿐이라 요청 수만큼 장바구니 항목을 시딩해야 하고, 장바구니 락이 측정에 섞인다 |
| API | `POST /api/orders/direct` — 바디 `productId`·`quantity`·배송지, 헤더 `Idempotency-Key`. 상품 옵션은 없다([ADR 0018](../decisions/purchase/0018-no-product-options-yet.md)) |
| 재사용 | 재고 차감(id 오름차순 비관적 락, [ADR 0025](../decisions/purchase/0025-pessimistic-lock-as-stock-concurrency-baseline.md)), 가격 스냅샷, `SOLD_OUT` 전환은 장바구니 주문과 같은 코드를 탄다. 입력 변환만 다르다 |
| ⚠️ 멱등 처리 | 바로 주문은 carts 루트 락을 거치지 않으므로 같은 키 2건이 모두 조회를 통과해 `uk_orders_user_id_idempotency_key`에 걸린다. [ADR 0024](../decisions/purchase/0024-order-idempotency-key-in-header.md) "uk가 실제로 터지는 경로"대로 **uk 위반을 잡아 별도 트랜잭션에서 기존 주문을 재조회해 반환한다.** 회원 행 잠금은 재조회로 부족할 때의 대안이다. 이 재조회 경로는 아직 `OrderService`에 없으므로 바로 주문보다 먼저 구현한다 |
| 측정 영향 | carts 루트 락을 거치지 않아 상품 행 경합만 분리해 잴 수 있다. 실제 구매 경로 전체의 숫자는 아니므로 0단계에서 장바구니 주문으로도 재서 차이를 기록한다 |
| 완료 조건 | [수용 기준](order-stock-concurrency.md#수용-기준) 3종(재고 10에 200건, 같은 멱등키 2건, 강제 종료)을 이 API로 통과 |

### 3. 관측 기반

| 항목 | 내용 |
|---|---|
| 필요한 이유 | Actuator·Micrometer 의존성이 없어 커넥션 풀·지연 분위수를 볼 수 없다. [deployment.md](../deployment.md#prod-프로파일)의 actuator 설정도 아직 없다 |
| 변경 범위 | `spring-boot-starter-actuator`, `micrometer-registry-prometheus`. 노출은 `health`·`prometheus`만. Prometheus·Grafana는 부하 환경에만 띄운다 |
| 비고 | Phase 7의 "actuator 헬스체크 엔드포인트 노출"과 같은 작업이라 함께 처리한다 |

### 4. `perf` 프로필

| 항목 | 내용 |
|---|---|
| 내용 | `PaymentGateway` 고정 지연 스텁, Access Token 만료 연장(택한 경우), `show-sql: false` |
| 규칙 | `perf` 프로필은 결제처럼 **측정 대상이 아닌 외부 의존**만 바꾼다. 주문·재고 경로는 운영과 같은 코드다 |

### 5. E2E 시나리오 테스트

| 항목 | 내용 |
|---|---|
| 필요한 이유 | 자동 테스트는 모두 H2·MockMvc라 락 동작과 실제 HTTP 경로를 검증하지 못한다. 도메인별 MySQL 실기동은 수동이라 다시 돌릴 수 없고, 가입부터 환불까지 이어서 검증한 적이 없다. 기능이 틀린 상태에서 잰 TPS는 의미가 없다 |
| 도구 | Testcontainers MySQL 8 + `@SpringBootTest(webEnvironment = RANDOM_PORT)` + RestAssured 또는 `TestRestTemplate` |
| 외부 의존 | 결제는 `PaymentGateway` 스텁(선행 개발 4와 같은 구현), 카카오는 제외하고 일반 가입을 쓴다. 토스 결제창 인증은 브라우저가 필요해 자동화 대상이 아니다 |
| 시나리오 A — 구매 흐름 | 가입 → 로그인 → 상품 조회 → 장바구니 담기 → 주문 → 결제 승인 → 주문 상세 `PAID` → 취소·환불 → 재고 복구 |
| 시나리오 B — 바로 주문 | 바로 주문 → 결제 → 상태 확인. 가격 스냅샷·재고 차감 결과가 장바구니 주문과 같아야 한다 |
| 시나리오 C — 수용 기준 | [수용 기준](order-stock-concurrency.md#수용-기준) 3종. 같은 멱등키 2건은 장바구니 주문과 바로 주문 둘 다 확인한다 |
| 시나리오 D — 인증 | refresh → 로그아웃 → 이전 Refresh Token 거절 |
| 실행 | `./gradlew test`와 분리한 태스크(예: `e2eTest`). Docker가 필요하고 느리므로 기본 테스트에 섞지 않는다 |
| 강제 종료 | 프로세스를 죽여야 하므로 이 시나리오만 앱도 컨테이너로 띄워 `docker kill`로 재현한다 |
| 완료 조건 | A~D 통과. **0단계 진입 조건이다** |

E2E가 검증한 요청 순서·헤더·응답 분류를 k6 스크립트로 옮긴다. 배포 환경을 대상으로 다시 돌리면
Phase 7 "배포 후 검증 — 전체 시나리오"의 자동화로도 쓴다.

## 단계별 계획

### 0단계 — 기준선

| 항목 | 내용 |
|---|---|
| 진입 조건 | 선행 개발 1~4 완료, 선행 개발 5(E2E) 통과 |
| 구성 | 지금 그대로. 단일 인스턴스, 비관적 락, HikariCP 기본값 10(설정 없음) |
| 실행 | Smoke → 시나리오 ① Load·Stress → 시나리오 ② Load·Stress → 혼합 부하 Load → 수용 기준 3종 |
| 측정 | 분산 TPS, 상품당 TPS, p99, 커넥션 풀 포화 지점, 무관한 조회 API의 p99 변화 |
| 목표 | 없음. 재는 것이 목표다 |
| 종료 조건 | 측정표가 채워지고 1단계의 `○`를 정할 수 있음 |
| 산출물 | 기준선 결과와 **첫 병목에 대한 한 줄 진단**(풀 고갈 / DB CPU / 앱 CPU / 락 대기) |

특히 확인할 것: 시나리오 ② 부하 중에 **상품 조회 API의 p99가 함께 무너지는가.** 무너진다면 `FOR UPDATE` 대기자가
커넥션을 쥐고 있다는 뜻이고, 비관적 락의 1차 실패 모드라는 [order-stock-concurrency.md의 가설](order-stock-concurrency.md#지표-정의)을 확인한 것이다.

### 1단계 — 단일 서버 최적화

| 항목 | 내용 |
|---|---|
| 구성 | 0단계 진단에 따라 하나씩: 커넥션 풀 크기, 인덱스, 쿼리(N+1·불필요한 조회) |
| 실행 | 변경 하나마다 시나리오 ① Load 재측정. 마지막에 Soak 1시간 |
| 목표 | 분산 TPS 기준선의 ○배, p99 ○ms 이하(0단계 후 결정) |
| 종료 조건 | 마지막 두 변경이 분산 TPS를 의미 있게(예: 5% 이상) 올리지 못함 → 튜닝 한계 확인 |
| 산출물 | 변경 이력과 변경별 효과표 |

풀 크기를 키우는 것은 공짜가 아니다. 커넥션마다 MySQL 스레드가 생기고, 시나리오 ②에서는 대기자만 늘 뿐 상품당 TPS는
오르지 않는다. **시나리오 ②가 1단계에서 개선되지 않는 것은 정상이며**, 그것을 확인하는 것도 산출물이다.

### 2단계 — 수평 확장·가용성

| 항목 | 내용 |
|---|---|
| 구성 | 인스턴스 N대 + 로드밸런서, 스케줄러 중복 실행 대응([deployment.md](../deployment.md#서버를-여러-대로-늘릴-때--스케줄러)), Redis(Refresh Token·캐시) |
| 전제 | 컨테이너 이미지와 로드밸런서가 필요하다. Phase 7의 Dockerfile·docker-compose 작업이 먼저다 |
| 실행 | 인스턴스 1·2·N대에서 시나리오 ① Load. 부하 중 인스턴스 1대 강제 종료. 부하 중 롤링 배포. Soak |
| 목표 | 분산 TPS가 인스턴스 수에 비례(효율 ○% 이상). 1대 종료 시 5xx 비율 ○% 이하, ○초 내 회복 |
| 종료 조건 | 무중단 배포와 장애 1대 상황 검증 통과 |
| 산출물 | 인스턴스 수–TPS 그래프, 장애 주입 결과 |

확인할 것: **DB 총 커넥션 = 인스턴스 수 × 풀 크기**가 MySQL `max_connections`를 넘지 않는가. 비례 확장이 깨지는 지점은
대개 여기다. 시나리오 ②는 인스턴스를 늘려도 오르지 않아야 정상이다 — 오른다면 측정이 잘못된 것이다.

### 3단계 — 피크 집중 대응

| 항목 | 내용 |
|---|---|
| 구성 | 재고 방식 전환 후보(원자적 감소 / 분산 락 + DB 차감 / Redis 재고 게이트) — ADR 0025의 전환 조건 |
| 실행 | 네 방식 각각 시나리오 ② Load·Spike, 수용 기준 3종(프로세스 강제 종료 포함) |
| 목표 | 피크 시나리오에서 계산한 상품당 도착률 ○ req/s를 정합성 위반 없이 처리 |
| 종료 조건 | [order-stock-concurrency.md 결과표](order-stock-concurrency.md#결과) 완성, ADR 0025 전환 조건과 대조 |
| 산출물 | 방식 비교표. 전환한다면 0025를 대체하는 새 ADR |

## 실행 절차

모든 측정 실행은 같은 순서를 따른다.

1. DB 스냅숏 복원, 애플리케이션 재기동
2. Smoke 1분 — 실패하면 중단
3. 워밍업 2분(목표의 30% 도착률) — JIT와 풀 초기화가 측정에 섞이지 않게. 집계에서 제외
4. 본 측정
5. 사후 검증 SQL
6. 결과 기록

같은 조건을 **3회 반복하고 중앙값**을 기록한다. 세 값의 편차가 10%를 넘으면 환경이 불안정한 것이므로 원인을 찾기 전에는 숫자를 쓰지 않는다.

## 자동 판정

수용 기준은 사람이 그래프를 보고 판단하지 않는다. k6 threshold와 사후 SQL이 통과/실패를 낸다.

**응답 분류**: `P002`(재고 부족) 거절은 정상 응답이다. 오류율에는 5xx, 타임아웃, 예상하지 못한 4xx만 센다.
이 분류가 없으면 시나리오 ②의 정상 거절이 오류로 집계된다.

```js
// k6 — 판정 부분만
export const options = {
  scenarios: {
    concentrated: {
      executor: 'ramping-arrival-rate',
      startRate: 10, timeUnit: '1s',
      preAllocatedVUs: 200, maxVUs: 2000,
      stages: [ /* 단계별 도착률 */ ],
    },
  },
  thresholds: {
    'http_req_duration{api:order}': ['p(99)<○'],   // 단계별 임계
    'unexpected_errors': ['rate<0.001'],           // 5xx·타임아웃·예상 밖 4xx
    'dropped_iterations': ['count==0'],            // 목표 도착률을 실제로 냈는가
  },
};
```

```sql
-- 사후 검증: 하나라도 0이 아니면 실패
SELECT COUNT(*) AS negative_stock FROM products WHERE stock_quantity < 0;

-- 재고를 돌려받는 상태는 CANCELLED뿐이라 그것만 제외한다.
-- REFUND_IN_PROGRESS는 아직 재고가 복구되지 않았으므로 포함한다. 상태가 추가되면 이 조건을 다시 본다
SELECT GREATEST(SUM(oi.quantity) - :initial_stock, 0) AS oversold
FROM order_items oi JOIN orders o ON o.id = oi.order_id
WHERE oi.product_id = :product_id AND o.status <> 'CANCELLED';
```

## 결과 기록

실행 하나당 파일 하나: `docs/performance/results/YYYY-MM-DD-<단계>-<시나리오>.md`(문서 디렉터리 기준). 환경값, 커밋 해시, 3회 결과와 중앙값,
판정 결과, 관측한 병목 한 줄을 담는다. 단계를 마치면 요약을 roadmap.md에 반영한다.
