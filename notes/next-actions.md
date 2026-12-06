## 다음 작업

1. **관련 파일 후보 확인 및 변경 범위 정리**
   - 입력 파일: `notes/order-status-request.md`, `src/store.ts`, `src/orders.ts`, `src/payments.ts`, `src/admin.ts`, `src/server.ts`
   - 확인 대상: 요청 정책(재고 차감 시점 변경, 결제 실패 주문 보존, 관리자 실패 정보 조회)과 완료 조건을 기준으로, 실제로 수정이 필요한 파일 후보와 각 파일의 변경 대상 함수/타입을 정리한다.

2. **현재 동작 정리 (주문·결제·재고·관리자 흐름)**
   - 입력 파일: `src/store.ts`, `src/orders.ts`, `src/payments.ts`, `src/admin.ts`
   - 확인 대상: `POST /orders`의 생성 시점 재고 차감, `POST /orders/:id/pay`의 `FAIL` 토큰 판정 및 `orders.delete(orderId)` 삭제 동작, `GET /admin/orders`의 `deriveDisplayStatus` 및 `paymentAttempts` 처리 등 현재 코드 동작을 흐름별로 정리한다.

3. **테스트가 안 잡는 것 정리**
   - 입력 파일: `tests/orders.test.ts`, `notes/order-status-request.md`
   - 확인 대상: 기존 테스트 4건이 상태 코드나 키 존재 여부만 확인해 놓치고 있는 공백(결제 실패 후 `GET /orders/:id` 200 및 `payment_failed` 상태 유지, 실패 주문 재고 미차감, 성공 결제 시점 재고 차감, 관리자 실패 정보 반환, 재결제·중복 차감 여부 등)을 정리한다.

## 사람이 정해야 할 지점

- 정책 선택이 필요한 항목은 `notes/pending-decisions.md`에서 확인한다. 이 선택과 구현·정책 확정은 다음 작업의 범위가 아니다.
