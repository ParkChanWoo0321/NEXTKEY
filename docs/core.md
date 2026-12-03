# 예약과 차량 인증 API

모든 경로의 접두사는 `/api`다. 로컬 기본 주소는 `http://127.0.0.1:8080/api`이며 배포 시에는 HTTPS를 적용한다. 금액·결제·실차 기능을 인증 API가 판단하지 않는다. Authorization 헤더로 `Bearer <token>`을 전달한다. 인증 결과, QR, 폴링 비밀값, 계정 비밀번호, OTP는 로그에 남기지 않는다. 날짜는 ISO 8601 UTC를 쓴다. DB에서 예약·이용 시각은 UTC DATETIME(6)이다. 오류 본문에는 `code`가 있으며 인증 제한·이른 탑승 등 일부 오류는 재시도 시각과 상태 필드를 추가한다.

[실행 안내](../README.md) · [차량 기록](records.md) · [종료·계약·보고서](lifecycle.md) · [구현·검증 대응표](coverage.md)

## 역할

| 자격 | 범위 |
| --- | --- |
| CUSTOMER | 본인 예약 생성·조회·목적지 변경, QR 연계, 휴대폰용 본인 데이터 |
| VEHICLE | 프로비저닝된 한 차량의 장치. 인증 시작·직접 로그인 입력 전달·토큰 수령, 개인정보 없는 복구 분기 조회 |
| SESSION | 본인 확인과 예약 검증으로 부여된 한 이용의 차량용 자격. 종료 확인 뒤에는 상태 조회·미전송 이벤트·정리 등 허용된 복구 동작만 가능 |
| OPERATOR | 업체의 예약 생성·반납 장소 변경·취소. 업체 의사 확인이 필요한 연장·교체·계약 반납은 별도의 업체 어댑터 사용 |

운영 계정은 서비스 운영자가 프로비저닝한다. `account.password_hash`에는 BCrypt 해시를 넣고, 차량 장치 계정의 id를 해당 `vehicle.id`와 일치시킨다. 데모 계정은 `is_demo`로 표시되며 `dev`에서만 로그인·토큰 사용이 가능하다. `prod`와 `dev`가 함께 활성화되어도 데모 인증은 거절된다. 초기 관리자 생성 및 장치 자격증명 발급은 운영 주체와 협의해야 한다.

## 예약과 목적지

| 메서드·경로 | 입력 | 응답 |
| --- | --- | --- |
| POST /auth/token | username, password | token, type, role |
| POST /reservations | CUSTOMER. vehicleId, startsAt, confirmedEndAt, 선택 destination | 생성된 예약. 예약자 id는 로그인 계정에서 읽음 |
| GET /reservations | CUSTOMER | 본인 예약 목록 |
| GET /reservations/{id} | CUSTOMER 본인 또는 OPERATOR | 예약 한 건 |
| POST /operator/reservations | OPERATOR. accountId, vehicleId, startsAt, confirmedEndAt, 선택 destination·returnPlace | 생성된 예약 |
| PUT /reservations/{id}/destination | CUSTOMER 본인 또는 OPERATOR. 장소 객체 또는 빈 본문 | 갱신된 예약 |
| PUT /operator/reservations/{id}/return-place | OPERATOR. 장소 객체 또는 빈 본문 | 갱신된 예약 |
| POST /operator/reservations/{id}/cancel | OPERATOR. 이용 시작 전 | 취소된 예약 |
| POST /operator/sessions/{oldSessionId}/replacement-reservations | OPERATOR. 새 예약 입력 | 새 예약. 이전 예약과 시간이 겹치는 교체는 이 경로로 생성. 업체 승인 전 신규 인증 차단 |
| GET /sessions/{id}/return-guide | 해당 SESSION 또는 CUSTOMER 본인 | sessionId, reservationId, vehicleId, startedAt, state, sessionState, confirmedEndAt, asOf, remainingSeconds, overdue, suggestedReminderMinutes, destination, returnPlace, energy, returnState |

장소 입력 예는 `{"name":"가상 반납점","address":"시연 주소","latitude":null,"longitude":null}`이다. 응답 좌표 상태는 두 값이 모두 유한하며 위도 ±90, 경도 ±180 이내인 경우 AVAILABLE, 그 외 UNKNOWN이다. UNKNOWN의 좌표는 둘 다 null이다. 차량 앱에서 AVAILABLE 좌표로 순정 내비를 호출한다. 서버는 길안내 성공을 기록하지 않는다.

일반 예약은 같은 차량이나 이용자의 확정된 예약과 시간이 겹치면 409 RESERVATION_OVERLAP을 반환한다. 취소됐거나 종료 절차가 시작된 예약의 장소 변경은 409다. 교체 예약의 이전 구간·종료·차내 정리·업체 승인 조건은 이용 종료 API와 함께 검사한다. 업체가 직접 발급한 새 예약이 이미 있다면 기존 예약을 연결하는 교체 요청 API를 사용한다.

개발 전용 프로필은 MySQL 예약 원장인 LOCAL을 기본으로 쓴다. 그 밖의 프로필은 EXTERNAL이 기본이다. 운영에서 MySQL을 원장으로 확정하면 `nextkey.reservations.source=LOCAL`을 명시한다. 외부 원본은 `ReservationSource.verify/change`를 구현한 빈을 설치한다. 어댑터 반환값에서 원본 식별자·예약자·차량을 대조한 뒤 시각, 상태, 장소를 반영한다. 미연결 시 예약 검증·변경은 503 RESERVATION_PROVIDER_UNAVAILABLE이다. 실제 원본 시스템은 변경 명령의 재시도를 동일한 작업으로 처리해야 한다.

개발용 계정·예약과 가상 업체 처리가 있는 DB는 개발 전용이다. 시연 계정 표시가 남아 있는 DB로 운영 프로필을 시작하면 DEVELOPMENT_SCHEMA_NOT_ALLOWED로 기동을 중단한다. 개발 이력이 없는 운영 전용 스키마를 지정한다.

## 인증과 재인증

1. 차량이 장치 토큰으로 `POST /vehicle/challenges`에 `{"method":"QR","snapshot":{...}}` 또는 DIRECT를 보낸다. 응답에는 id, expiresAt, pollSecret이 있고 QR 방식에는 qrToken이 있다. QR에는 id와 qrToken만 담는다. pollSecret은 발급받은 차량에만 보관한다. 새 인증을 시작하면 같은 차량의 이전 미완료 요청과 기존 이용 토큰을 무효화한다.
2. QR 방식은 휴대폰의 로그인된 CUSTOMER가 `POST /auth/challenges/{id}/qr`에 qrToken, reservationId를 보낸다. DIRECT 방식은 해당 VEHICLE이 `POST /auth/challenges/{id}/direct`에 username, password, reservationId를 보낸다. 첫 단계 응답은 SECOND_FACTOR_REQUIRED, expiresAt, serverTime, attemptLimit, remainingAttempts, lockSeconds이다. 신규 이용은 아직 시작되지 않으며 재인증이면 기존 세션과 기록을 유지한다.
3. 같은 주체가 `POST /auth/challenges/{id}/verify`에 `{"code":"본인 확인 코드"}`를 보낸다. 서버가 OTP와 예약·차량·시간을 확인하고 첫 이용이면 시작 스냅샷과 ACTIVE를 한 트랜잭션에 저장한다. 응답은 sessionId, state, scope=APP_SESSION이다. 추가 확인은 계정 전체에서 3회 실패하면 15초간 제한한다. 새 인증 요청으로 실패 횟수를 초기화할 수 없으며 잠금 중에는 추가 확인을 발송하지 않는다. 실패 응답은 remainingAttempts를, 잠금 응답은 retryAt, retryAfterSeconds, serverTime과 HTTP Retry-After를 제공한다. 예상 코드·비밀번호는 응답하지 않는다. 위치 동의와 개인 설정은 이후에 진행한다.
4. 차량이 `POST /auth/challenges/{id}/claim`에 pollSecret을 보내 sessionId, token, type을 받는다. 클레임은 일회용이다. 응답을 잃으면 새 인증으로 동일 이용을 복구한다. 휴대폰으로 차량용 토큰을 보내지 않는다.

스냅샷 입력은 odometer, battery 또는 fuel, warnings이다. 계측값에는 value, unit(km 또는 %), source, collectedAt, status=VALID를 보낸다. warnings는 codes 배열을 사용한다. 예를 들어 **가상 시연 값**인 시작 32,230 km를 보낼 때 `{"odometer":{"value":32230,"unit":"km","source":"DEV_SIMULATOR","collectedAt":"<현재 UTC>","status":"VALID"}}`를 쓴다. 데모 입력은 dev 전용이다. 결측·단위 오류·미지원 값은 상태로 남는다. 검증 중 오래된 시작값도 STALE로 기록한다.

| 실패 | HTTP / 기계 판독 코드 |
| --- | --- |
| 잘못된 자격, 계정 잠금 | 401 INVALID_CREDENTIALS / 429 LOGIN_ATTEMPT_LIMIT |
| QR 위조, 만료, 재사용 | 401 INVALID_QR / 410 QR_EXPIRED / 409 QR_ALREADY_USED |
| 추가 확인 오류, 만료, 시도 제한 | 401 SECOND_FACTOR_INVALID / 410 SECOND_FACTOR_EXPIRED / 429 SECOND_FACTOR_ATTEMPT_LIMIT |
| 예약 없음, 타인 예약, 취소 | 404 RESERVATION_NOT_FOUND / 403 RESERVATION_FORBIDDEN / 409 RESERVATION_CANCELLED |
| 다른 차량, 시작 전, 최초 인증 시 이미 종료 시각 경과 | 409 VEHICLE_MISMATCH / BOARDING_TOO_EARLY / RESERVATION_EXPIRED |
| 교체 승인 대기, 이전 세션 미정리 | 409 REPLACEMENT_PENDING / PREVIOUS_SESSION_REQUIRES_CLEANUP |
| 본인 확인 업체 미연결 | 503 IDENTITY_PROVIDER_UNAVAILABLE |

기본 인증 창은 60초, 추가 확인 창은 120초, 토큰 유효시간은 120분이다. `nextkey.auth.challenge-seconds`, `nextkey.auth.factor-seconds`, `nextkey.auth.token-minutes`로 변경한다. 화면의 남은 시간은 서버가 반환한 expiresAt과 serverTime을 기준으로 계산한다. 개발 프로필에서만 사용할 OTP를 `NEXTKEY_DEV_OTP`로 주입한다. 운영에서는 `IdentityFactor.begin/verify`를 구현해 실제 인증 기관의 challenge와 계정을 바인딩해야 한다. 개발용 고정 OTP가 운영의 대체 수단으로 선택되지 않는다.

## 복구와 반납 안내

앱 재실행 시 `GET /vehicle/recovery`를 호출한다. 장치 토큰에는 이용 식별자나 개인 데이터를 반환하지 않는다. 유효한 SESSION 토큰이면 서버가 예약 원본과 이용을 확인하고 ACTIVE, END_PENDING 또는 CLEANUP_PENDING을 반환한다. CLEANUP_PENDING은 이용이 ENDED이며 차내 정리가 남았다는 뜻이다. 새 자격이 필요하면 차량이 인증을 재개하고, 본인과 예약이 일치하면 같은 이용을 이어간다. ACTIVE 예약의 시작 시각이 미래로 변경되면 복구와 재인증을 BOARDING_TOO_EARLY로 거절하고 availableAt, serverTime을 반환한다. 종료 시각이 지난 기존 이용은 원래 시작 스냅샷과 함께 보존한다. END_PENDING과 CLEANUP_PENDING은 종료·정리 처리를 이어갈 수 있다. 정리 완료 후 동일 예약으로 새 이용을 만들 수 없다.

개발 전용 `NEXTKEY_DEV_REVIEW_HANDOFF=true`는 로컬 예약 원본과 고정 시연 계정·차량에서만 반복 시연용 별도 예약을 연결한다. 기존 이용을 다시 ACTIVE로 되돌리는 기능은 아니다. 기본값은 false이며, 실서비스의 업체 승인·계약 반납을 대체하지 않는다. 해당 검증은 [대응표](coverage.md)에 구분했다.

반납 안내의 최상위 `sessionId`, `reservationId`, `vehicleId`가 해당 이용을 식별한다. `startedAt`은 신규 인증 성공 시 DB에 저장한 실제 시작 시각이다. 같은 이용의 재인증·복구에서도 유지된다. `asOf`는 서버가 이번 응답을 계산한 시각이며, `state`와 `sessionState`는 같은 이용 상태다.

반납 안내는 확정 종료 시각, 현재 시각과의 차, 반납 장소와 목적지 좌표 상태, 최신 잔량도 내준다. 수신이 없으면 시작 잔량의 출처·시각을 유지한다. 값이 오래되면 STALE이다. `nextkey.return.reminder-minutes`는 1~1440분의 쉼표 구분 목록(시연 기본 30,10)이며 알림 권한과 실제 표시 시점은 클라이언트에서 처리한다. `nextkey.records.energy-max-age-seconds`(시연 기본 300)로 최신 잔량의 신선도를 설정한다.
