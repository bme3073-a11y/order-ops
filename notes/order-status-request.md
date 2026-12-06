## 요청 원문

주문 상태는 사업 기준으로 다섯 개가 필요합니다:  
pending(결제 전) · paid(결제 성공) ·  
payment_failed(결제 실패, 주문 보존 필수) · cancelled(취소) · refunded(환불)

지켜야 할 정책:  
1) 재고는 주문 생성이 아니라 결제 성공 시점에 차감한다.
2) 결제가 실패해도 주문을 삭제하지 않고 payment_failed로 보존한다.
3) 관리자 목록에 실패 주문이 실패 정보와 함께 조회되어야 한다.

완료 조건 — 아래가 모두 만족되면 끝난 것으로 봅니다:
- OrderStatus에 payment_failed가 존재한다
- 결제 실패 후에도 GET /orders/:id가 200을 반환하고 status가 payment_failed다
- 실패한 주문의 재고가 차감되지 않은 채 남는다
- npm test와 npm run typecheck가 통과한다

주문 상태 처리 개선해줘

이전에 정한 대로 결제 실패 처리 이어서 해줘

결제 실패 상태 처리해줘

## 확인된 사실

- **진입점·라우터 (`src/server.ts`)**  
  `app`을 생성하고 `/orders`(`ordersRouter`, `paymentsRouter`), `/admin`(`adminRouter`)을 등록하며,  
  `NODE_ENV !== 'test'`일 때 서버를 실행함.<br><br>

- **타입·저장소 (`src/store.ts`)**  
  `OrderStatus`는 현재 `'pending' | 'paid' | 'cancelled'` 세 개뿐임.  
  인메모리 `Map`(`products`, `orders`)과 `paymentAttempts` 배열을 정의함.<br><br>

- **주문 API (`src/orders.ts`, `src/server.ts`)**  
  `POST /orders`, `GET /orders/:id`를 처리함.  
  주문 생성(`POST /`) 시 `items` 반복문에서 `product.stock -= item.quantity`를 실행해 재고를 차감함.<br><br>

- **결제 API (`src/payments.ts`, `src/server.ts`)**  
  `POST /orders/:id/pay`를 처리하며, `cardToken`이 `'FAIL'`로 시작하면 실패(`shouldFail`)로 판정함.  
  결제 실패 시 `recordAttempt(order, false)`를 호출한 뒤 `orders.delete(orderId)`로 주문을 `Map`에서 삭제함.<br><br>

- **관리자 API (`src/admin.ts`, `src/server.ts`)**  
  `GET /admin/orders`를 처리함.  
  `deriveDisplayStatus`에서 `paymentAttempts` 중 `!attempt.ok`가 있으면 표시 상태를 `'결제실패'`로 유도함.<br><br>

- **테스트·스크립트 (`tests/orders.test.ts`, `package.json`)**  
  `tests/orders.test.ts`에 테스트 파일이 존재하며,  
  `package.json`에 `dev`, `start`, `test`, `lint`, `typecheck` 스크립트가 정의되어 있음.

## 추정

- 수정 대상은 다섯 곳입니다.<br><br>

- **`src/store.ts`**  
  `OrderStatus`에 `payment_failed`, `refunded`를 추가합니다.<br><br>

- **`src/orders.ts`**  
  `POST /orders`에서 재고를 차감하는 반복문을 제거합니다.<br><br>

- **`src/payments.ts`**  
  실패 시 주문을 삭제하는 대신 상태를 `payment_failed`로 바꾸고 실패 이력을 남깁니다.  
  성공 처리에서만 재고를 차감합니다.<br><br>

- **`src/admin.ts`**  
  결제 이력의 실패를 `payment_failed`로 표시하고, 실패 금액과 시각을 함께 응답합니다.<br><br>

- **`tests/orders.test.ts`**  
  실패 주문의 200 조회, 상태 보존, 재고 유지, 관리자 실패 정보와 성공 결제 시 재고 차감을 검증합니다.<br><br>

- **`npm test` / `npm run typecheck`**  
  완료 조건을 확인합니다.<br><br>

- **결제 실패 처리 및 재결제 제안**  
  결제 실패 시 주문을 삭제하지 않고 `payment_failed`로 보존하겠습니다.  
  `FAIL`로 시작하는 카드 토큰은 결제 이력에 실패 기록을 남기고 `402 Payment Required`를 반환하도록 처리합니다.  
  `payment_failed` 주문은 새 카드 토큰으로 재결제할 수 있게 하며,  
  재결제 성공 시에만 재고를 한 번 차감하고 상태를 `paid`로 전환합니다.<br><br>

- **테스트 5개 흐름 제안**  
  테스트는 다음 다섯 흐름을 포함합니다:  
  실패 주문 조회, 실패 시 재고 유지, 관리자 실패 정보 조회, 재결제 성공, 성공 후 중복 재고 차감 방지.
