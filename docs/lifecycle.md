# 종료, 연장, 교체, 개인 보고서 API

모든 시각은 오프셋을 포함하는 ISO 8601을 사용하고 서버는 UTC로 저장한다. 인증은 `Authorization: Bearer <token>`을 사용한다. 아래 `SESSION`은 현재 이용에 한정한 차량 토큰이다. 차량 장치 토큰으로 개인 보고서를 조회할 수 없다.

[예약·인증](core.md) · [차량 기록](records.md) · [구현·검증 대응표](coverage.md)

## 종료와 차내 정리

|메서드와 경로|권한|요청과 응답|
|---|---|---|
|GET `/api/sessions/{id}/state`|해당 SESSION|`sessionId, reservationId, vehicleId, startedAt, state`와 고정된 시작·종료 스냅샷·차이, 설정 저장 결과, 종료·정리·보고서 상태를 복구한다. 종료 요청이 있으면 `details`에 과거 시점의 제보 건수·검증 상태, 경고 관측, 수집 공백과 전송 지연을 각각 제공한다. 경로·좌표·개인 제보 내용·사진은 제외한다.|
|GET `/api/sessions/{id}/end-preview`|SESSION|ACTIVE에서만 확인 화면을 열 수 있다. 상태와 안전 재확인 필요 여부를 반환한다.|
|POST `/api/sessions/{id}/end/cancel`|SESSION|확정 전 취소. 시각·스냅샷·요청을 저장하지 않고 ACTIVE를 반환한다. 화면에서 요청 없이 닫아도 같다.|
|POST `/api/sessions/{id}/end`|SESSION|아래 본문으로 최종 확인을 접수한다. 응답은 `requestId, sessionId, endedAt, state=END_PENDING, cleanupState, reportState, returnState`다.|
|POST `/api/sessions/{id}/end/ack`|SESSION|`{"requestId":"동일 UUID"}`. 서버 종료를 확정한다. 응답에서 `state=ENDED`를 확인하고 차내 정리를 진행한다. 보고서는 PENDING부터 처리한다.|
|POST `/api/sessions/{id}/report/retry`|해당 SESSION|ENDED 이후 생성 실패를 재시도한다. 응답은 보고서 상태·선언 이벤트 수신 건수·기준 시각만 포함한다. 선언 이벤트가 누락되면 PENDING이며 개인 보고서 원문은 차내에 전달하지 않는다.|
|GET `/api/sessions/{id}/cleanup`|SESSION|`action=RETRY_UPLOADS`면 선언한 미전송 이벤트를 재전송한다. `CLEAR_PERSONAL_CACHE_THEN_ACK`면 모든 선언 ID가 해당 세션에 저장됐다.|
|POST `/api/sessions/{id}/cleanup/ack`|SESSION|`{"requestId":"동일 UUID","localRecordsSettled":true,"personalCacheCleared":true}`. 서버가 선언한 ID 저장을 재확인한 뒤 COMPLETE를 반환한다. 같은 확인을 다시 보낼 수 있다.|

아래 값은 **가상 시연 데이터**다. 시각은 실제 요청에서 탑승 이후의 확인·수집 시각으로 바꾼다.

`startedAt`은 예약 시작 시각이나 앱 로그인 시각이 아닌 최초 이용 검증 성공 시각이다. 응답 계산 시각 `asOf`가 필요하면 [반납 안내](core.md)의 `GET /api/sessions/{id}/return-guide`를 사용한다. 일반 VEHICLE 복구 응답의 개인 식별 정보 제한은 유지된다.

`state`와 차량용 `report/retry`는 차내 정리가 COMPLETE가 되기 전까지만 허용된다. 재시작 뒤에도 새로 수집한 값으로 최초 스냅샷을 덮어쓰지 않고 서버의 `startSnapshot`을 사용한다. 종료 상세의 수집 공백(`dataGaps`)과 전송 지연(`syncDelays`)은 시간·기간·사유만 포함하며, 종료 시각이 알려지지 않은 구간은 `to`와 지속 시간을 미확인으로 남긴다.

```json
{
  "requestId": "c0acac11-abac-45c4-b924-47560e35cf10",
  "confirmed": true,
  "confirmedAt": "2026-11-12T06:01:00Z",
  "safety": {
    "parked": true, "interactionAllowed": true,
    "source": "DEV_SIMULATOR", "collectedAt": "2026-11-12T06:00:59Z"
  },
  "snapshot": {
    "odometer": {"value":32412,"unit":"km","source":"DEV_SIMULATOR","collectedAt":"2026-11-12T06:00:59Z","status":"VALID"},
    "battery": {"value":50,"unit":"%","source":"DEV_SIMULATOR","collectedAt":"2026-11-12T06:00:59Z","status":"VALID"},
    "warnings": {"codes":[],"source":"DEV_SIMULATOR","collectedAt":"2026-11-12T06:00:59Z","status":"VALID"}
  },
  "settings": {},
  "pendingEventIds": []
}
```

차량 앱은 운전자 최종 확인 순간에 안전 상태를 다시 읽고 UUID와 본문 전체를 안전한 로컬 저장소에 고정한다. 통신 장애 시 같은 본문을 재전송한다. `confirmedAt`을 포함하면 최초 서버 도착이 늦어져도 당시 수집한 안전 상태를 기준으로 검사한다. 생략 시 최초 서버 수신 시각을 쓴다. 실제 종료 확인 시각과 서버 수신 시각은 보고서의 `endedAt`과 `endReceivedAt`에 따로 보관한다. 미래 시각, 시작 전 시각, 이미 받은 이벤트보다 앞선 종료 시각은 거절한다. 주차·조작 가능 여부와 기기 시계는 차량 앱이 제공한 값이며 서버가 실차를 독립 검증한 결과가 아니다. 안전 상태 유효 기간은 `nextkey.end.safety-max-age-seconds`의 개발 기본값 30초다.

유효한 계기 값에는 단위·출처·수집 시각이 모두 필요하다. 출처는 `VEHICLE_SDK`, 개발 프로필에서만 `DEV_SIMULATOR`를 받는다. 현재 스냅샷은 기준 시각 이전 120초 안의 값을 사용한다. 누락, 오래된 값, 차종 미지원, 단위 불일치는 상태로 기록한다. 주행거리는 km, 잔량은 %다. 보고서의 `energyChange.value`는 종료 잔량에서 시작 잔량을 뺀 부호 있는 **퍼센트포인트**다. 충전 또는 주유를 포함할 수 있다. 누적 주행거리 역전·측정 시각 역전·출처 변경 때는 차이를 계산하지 않는다.

동일 요청 재전송은 앞서 고정한 종료 시각과 같은 세션 상태를 반환한다. 다른 UUID는 `END_REQUEST_MISMATCH`, 같은 UUID의 내용 변경은 `END_PAYLOAD_CHANGED`다. 안전 재확인 실패는 `NOT_SAFE_TO_END` 또는 `STALE_FINAL_SAFETY`다. END_PENDING은 서버가 종료 요청을 보관한 상태다. 사용자에게 종료 완료를 표시하는 기준은 ENDED 응답 또는 복구 응답이다.

차량 앱은 종료 시 모든 미전송 이벤트 ID를 `pendingEventIds`에 포함한다. 서버에 아직 없는 ID는 해당 이용의 원래 이벤트 ID로 재전송한다. 서버 확인까지 필요한 토큰과 최소 재전송 큐를 기기 보안 저장소에 유지하고 개인 화면 접근은 닫는다. 로컬 저장 실패·전원 OFF로 수집하지 못한 자료는 실제 관측된 공백으로 기록한다. 유실된 원본으로 성공 응답을 만들 수 없다. 정리 확인 응답이 유실되면 정리 요청 UUID와 최소 인증 자료로 확인만 다시 보낸다. 다음 이용은 정리 완료 이후 새 인증으로 시작한다. 서버의 설정 프로필과 본인 보고서는 별도로 보관한다.

## 휴대폰 연장과 업체 권한

|메서드와 경로|권한|주요 입력과 상태 변화|
|---|---|---|
|POST `/api/reservations/{rid}/extensions`|예약자 CUSTOMER|`requestId`(UUID), `requestedEndAt`. 응답의 `id`가 이 UUID이며 상태는 REQUESTED.|
|GET `/api/reservations/{rid}/extensions`|예약자 또는 OPERATOR|신청·요금·동의·결정 이력을 반환한다.|
|GET `/api/sessions/{sid}/contract-status`|해당 SESSION 또는 예약자 CUSTOMER|차량 화면용 연장 상태와 교체 승인·정리 대기 상태를 반환한다. 금액·통화·동의 이력·업체 메모·다음 예약자 식별자는 포함하지 않는다.|
|POST `/api/extensions/{eid}/quote`|OPERATOR|`{"amount":1000.00,"currency":"KRW"}`. 안내 금액을 고정하고 WAITING_CONSENT로 변경한다.|
|POST `/api/extensions/{eid}/agree`|예약자 CUSTOMER|사용자가 확인한 `amount, currency`를 다시 보낸다. 두 값이 일치하면 PENDING_APPROVAL로 변경한다.|
|POST `/api/extensions/{eid}/decision`|OPERATOR|`{"approved":true,"note":"..."}` 또는 false. 승인 시점에만 확정 종료 시각을 변경한다. 거절은 동의 전에도 가능하다.|

모든 변경 응답에 `id, reservationId, status, previousEndAt, requestedEndAt, amount, currency, requestedAt, quotedAt, agreedAt, decidedAt, feeConsent, operatorDecision, decisionNote, payment`가 있다. 한 예약에는 미결 연장 하나만 허용한다. 종료 시각이 달라졌거나 후속 예약과 충돌하면 승인하지 않는다. 승인·거절과 별도로 원래 또는 변경된 확정 시간과 현재/종료 시각을 비교해 초과 여부를 판단한다.

차량은 `contract-status.extension`의 `status, effectiveEndAt, requestedEndAt, decisionAt`으로 신청 없음(NONE), 대기, 승인, 거절 화면을 구분한다. `effectiveEndAt`은 실제 확정 기한이며, 요청 기한을 승인된 기한으로 표시하지 않는다. 최신 신청 한 건의 상태만 제공한다. 종료 후 정리가 PENDING인 동안에는 같은 세션 토큰으로 조회할 수 있고, 정리 COMPLETE 이후에는 기존 차량 세션 토큰으로 조회할 수 없다. 30·10분 알림과 초과 표시는 기존 `return-guide`의 확정 기한 기준을 사용한다.

개발 요금은 권한 있는 시연용 업체 계정이 직접 입력한다. 요금 계산, 결제·정산, 제조사 권한은 연결하지 않았다. `RentalOffice` 인터페이스를 실제 업체 권한·요금·계약 검증에 연결해야 한다. 기본 구현은 `dev & !prod`와 로컬 예약 원본에서만 활성화된다. 지원할 어댑터가 없는 운영 환경은 `RENTAL_OFFICE_UNAVAILABLE`로 닫힌다. 외부 어댑터 구현 시 확정된 업체 결과만 반환하고 업무 ID 기반 재시도가 가능해야 한다.

## 교체와 계약상 반납

- 기존 차량 또는 예약자를 유지해 시간이 겹치는 교체 예약을 준비할 때는 OPERATOR가 `POST /api/operator/sessions/{oldId}/replacement-reservations`에 새 예약 입력을 전달한다. 신규 예약과 PENDING 연결을 함께 만든다. 같은 기존 이용 ID와 같은 예약 내용으로 재시도하면 최초 생성 응답을 그대로 반환한다. 내용이 다르면 `REPLACEMENT_CONFLICT`로 거절한다. 이후 예약 내용이 바뀌어도 최초 응답 복구 결과는 바뀌지 않는다.
- OPERATOR가 `POST /api/operator/sessions/{oldId}/replacement`에 `{"newReservationId":"..."}`를 전달한다. 차량이나 예약자가 달라야 하고 이미 사용한 예약은 지정할 수 없다. PENDING인 새 예약은 신규 이용 시작이 제한된다.
- 업체의 사전 승인은 같은 본문을 `POST /api/operator/sessions/{oldId}/replacement/preapprove`로 전달한다. 기존 이용이 ACTIVE일 때 승인할 수 있으며, `contract-status.handoff`는 `PREAPPROVED`, `priorApproval=true`, `mayCloseCurrentSession=true`로 기존 이용 종료 안내를 허용한다. 사전 승인만으로 새 인증이 가능해지지는 않는다.
- 기존 이용 종료를 서버에서 확인하고 차내 개인 데이터 정리를 마치면 같은 본문으로 `POST /api/operator/sessions/{oldId}/replacement/approve`를 호출한다. 승인 이후에도 새 예약자·차량으로 새 인증을 거쳐야 한다. 기존 경로·스냅샷은 기존 이용에 남는다.
- OPERATOR는 `GET /api/operator/sessions/{oldId}/replacement`로 연결 상태와 `newReservationId`를 복구한다. 차량용 `handoff`에는 다음 예약 ID나 예약자 식별자 없이 `priorApproval, mayCloseCurrentSession, newAuthenticationReady, vehicleChanged, userChanged`만 포함한다. `READY_FOR_NEW_AUTH`는 최종 승인·기존 이용 ENDED·정리 COMPLETE·유효한 새 예약·미사용·예약 시작 시각 도달을 모두 만족한 상태다. 정리 완료 후 차량은 장치 자격으로 복구·새 인증 절차에 진입하며 기존 개인 토큰을 유지하지 않는다.
- 업체 계약 반납 확인은 OPERATOR의 `POST /api/operator/sessions/{id}/return`으로 별도 처리한다. 개발 시연용 업체 어댑터가 승인 결과를 반환해야 `returnState=CONFIRMED`가 된다.

## 본인 보고서

- CUSTOMER의 `GET /api/me/history?offset=0&limit=50`은 자신의 이용 목록과 상태를 반환한다. 기본 50, 최대 100개다.
- `GET /api/me/reports/{sessionId}`은 본인 확인 후 서버 종료가 확정된 이용의 JSON 보고서를 반환한다. 차량·예약 식별자, 이용 및 서버 수신 시각, 출처별 스냅샷·차이, 시작·종료·신규 경고, 시작·종료 시점 기준 제보·검증 이력, 개인 설정 결과, 위치 선택·경로·추정 정차, 별도로 구분한 수집 공백·전송 지연, 연장·초과·계약상 반납 상태가 포함된다. 종료 시 선언한 이벤트가 아직 없으면 HTTP 202와 `reportState=PENDING, dataComplete=false`를 반환하고, 완성된 보고서만 HTTP 200으로 제공한다.
- `GET /api/me/reports/{sessionId}/pdf`는 같은 권한으로 `application/pdf` 파일을 내려준다. 미완성 보고서는 `REPORT_NOT_READY`로 거절한다. 폰에서 다운로드·공유할 때도 이 인증된 응답을 쓴다. 한글을 포함하는 임베딩 가능한 TrueType 글꼴 경로를 `NEXTKEY_PDF_FONT`로 설정한다. Windows에서는 기본 설치된 맑은 고딕을 찾는다. 서버에 글꼴이 없으면 `PDF_FONT_UNAVAILABLE`다.
- 백그라운드 생성 주기는 `nextkey.report.interval-ms`로 정한다. 종료 확인 시 PENDING, 생성 성공 시 READY, 실패 시 FAILED다. 개인 조회 시 다시 집계해 지연 업로드·종료 후 제보를 반영한다. 같은 세션의 MySQL 보고서 한 건을 갱신하며 시작·종료 스냅샷은 고정된다. 정리나 계약상 반납은 PDF 렌더링과 별도로 진행된다.
- 집계는 MySQL의 `REPEATABLE READ` 일관 읽기를 사용해 세션 행 잠금 없이 수행한다. 응답의 `asOf`는 집계 기준이며 `generatedAt`은 문서 생성 시각이다. 저장할 때만 세션 행을 짧게 잠그고 선언 이벤트 수신 여부와 기존 보고서의 기준 시각을 재확인하므로 먼저 시작한 느린 집계가 새 결과를 덮어쓰지 않는다. 첫 생성 실패는 FAILED로 표시한다. 갱신만 실패하고 이전 READY 보고서가 완성본이면 해당 문서를 `servedFromCache=true, refreshState=FAILED`와 원래 기준 시각으로 제공한다.
