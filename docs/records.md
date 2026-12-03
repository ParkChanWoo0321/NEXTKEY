# 차량 기록, 설정, 개인 경로, 제보 API

아래 경로는 `/api/sessions/{id}` 기준이다. `SESSION`은 인증이 끝난 차량 이용 세션 토큰이고 `CUSTOMER`는 해당 이용자의 휴대폰 토큰이다. 인증 헤더는 `Authorization: Bearer <token>`이다. 계정 로그인에 사용한 차량 기본 토큰으로는 개인 데이터를 읽을 수 없다. 입력 시각은 시간대가 있는 ISO 8601 형식이다. 예제의 숫자와 경로는 가상 시연 데이터이며 시각은 요청 시 실제 수집 시각으로 바꿔야 한다.

[예약·인증](core.md) · [종료·계약·보고서](lifecycle.md) · [구현·검증 대응표](coverage.md)

## 동기화

`POST /events` (SESSION)은 클라이언트가 부여한 `eventId`를 받는다. ID는 영문자·숫자·하이픈·밑줄 1~64자다. 기기는 저장한 ID와 원본 요청을 재전송하고 ACK의 같은 ID를 확인한 후 해당 항목을 전송 대기열에서 제거한다.

```json
{"eventId":"ev-001","kind":"MEASUREMENT","collectedAt":"2026-11-12T11:00:00Z","source":"DEV_SIMULATOR","channel":"BATTERY","value":62,"unit":"%"}
```

```json
{"eventId":"ev-001","receivedAt":"2026-11-12T11:00:01Z","status":"VALID","acknowledged":true,"replayed":false}
```

| kind | 추가 필드 | 기록 |
|---|---|---|
| MEASUREMENT | channel, value, unit | ODOMETER는 km, BATTERY·FUEL은 %. 차량 동력원과 단위를 확인한다. 잘못된 값은 UNKNOWN, UNSUPPORTED, UNIT_MISMATCH 또는 OUT_OF_RANGE이며 계산용 value는 null이다. |
| WARNING | warningCode | SDK 원본 코드 `[A-Za-z0-9_.-]{1,64}`. 시작·종료 스냅샷과 같은 형식이며 대소문자나 하이픈을 임의 변환하지 않는다. 차량 점검 결과처럼 확정하지 않는다. |
| GAP | reason | POWER_OFF, HIDDEN, UNAVAILABLE, SIGNAL_LOST, STORAGE_FAILURE |
| SYNC | reason | OFFLINE, UNSENT, RETRYING, STORAGE_FAILURE. 로컬 장애를 서버가 스스로 감지할 수 없으므로 연결 복구 후 기기가 알린다. |
| LOCATION | 아래 위치 필드 | 유효하면 좌표를 저장한다. 거부·철회·품질 문제 등은 좌표 없는 공백으로 남긴다. |

수집 시각과 서버 수신 시각을 별도 보관하며, 화면 순서는 수집 시각 기준이다. 출처는 `VEHICLE_SDK` 또는 개발 프로필의 `DEV_SIMULATOR`, 검증 수준은 `CLIENT_REPORTED`다. 앱이 받은 ACK는 서버의 저장 확인이다. 연결 자체가 끊긴 동안에는 서버가 저장 여부를 알 수 없다.

`GAP`·`SYNC`는 선택 필드 `intervalId`, `intervalKind`, `from`, `to`로 구간을 보낼 수 있다. `intervalId`는 영문·숫자·`_`·`-` 1~64자, `intervalKind`는 같은 문자 1~32자다. 시작 알림은 `to:null`, 복구 알림은 같은 구간 ID·종류·사유·시작 시각과 종료 `to`를 보낸다. 각 알림의 `eventId`는 서로 달라야 한다. `from`·`to`는 이용 구간 내이며 해당 알림의 `collectedAt` 이하여야 한다. 복구 알림이 먼저 도착해도 하나의 닫힌 구간으로 합친다. 다른 종료 시각·사유·시작 시각을 재사용하면 `409 INTERVAL_ID_CONFLICT`다. 기존 사유만 있는 이벤트는 시점 기록으로 유지하며 기간을 추정하지 않는다. 보고서의 `privateRoute.dataGaps`와 `privateRoute.syncDelays`에서 수집 공백과 전송 지연을 별도로 읽는다.

같은 이용의 동일 이벤트를 재전송하면 `replayed:true`를 반환한다. 다른 이용에서 같은 ID를 제출하거나 같은 ID로 내용을 바꾸면 409 `EVENT_ID_CONFLICT`다. 수집 시각은 시작부터 확정 종료까지여야 한다. 종료 요청 후 추가 전송은 최종 확인 때 선언한 `pendingEventIds`만 받는다. `GET /cleanup`의 `RETRY_UPLOADS`가 해소된 후 차내 정리를 완료한다. 위험한 미전송 기록을 폐기하거나 정리 실패를 성공으로 바꾸는 API는 없다.

## 위치 선택과 조회

| 호출 | 권한 | 요청 또는 결과 |
|---|---|---|
| GET /location/consent | CUSTOMER, SESSION | policyVersion, latest, collectionAllowed, requiresDecision. 최초 latest는 빈 객체다. |
| PUT /location/consent | 본인 CUSTOMER, 해당 SESSION | `{"granted":true,"policyVersion":"v1","expectedConsentId":""}` 또는 false. 선택마다 `Idempotency-Key` 사용. 차량 앱에서도 선택·철회하며 성공한 동의의 latest.id를 사용한다. |
| POST /events | SESSION | kind=LOCATION, consentId, permissionGranted, supported, fixAt 또는 timestampMillis, collectedAt, latitude, longitude, 아래 품질 필드 |
| GET /location/route | CUSTOMER | segments(연속 유효 샘플 배열), gaps, estimatedStops |

위치가 허용된 동안에만 기기가 수집한다. 철회 후 도착한 미전송 좌표는 저장하지 않는다. 이전 동의 ID, 변경된 정책 버전, 권한·지원 확인 실패, 수신 불가, 낮은 정확도, 오래된 위치는 공백이다. 수신 불가 이벤트에는 좌표를 넣지 않아도 된다. `fixAt`은 수신한 위치 자체의 시각이며, `collectedAt`은 앱이 그 값을 관측한 시각이다. 오프라인 업로드는 당시 유효한 동의와 최신 동의가 일치할 때 허용한다. 위치 데이터 권한을 거부해도 세션과 기본 차량 기록은 유지된다.

SDK가 무차원 `confidence`를 제공하면 0~1 범위의 실제 값과 `qualityAccepted:true`를 보낸다. 이 경우 `accuracyMeters`는 필수가 아니며 신뢰도를 미터로 바꾸지 않는다. `qualityAccepted`가 없거나 false이거나 신뢰도가 범위 밖이면 `LOW_CONFIDENCE`다. 기존 미터 정확도 방식은 `accuracyMeters` 0~50m를 그대로 지원한다. 두 품질 방식을 함께 보냈다면 둘 다 유효해야 한다. 유효한 저장값에 `qualityBasis=SDK_CONFIDENCE|ACCURACY_METERS`를 붙인다. `timestampMillis`는 Unix 밀리초 시각이며 `fixAt`을 대신할 수 있다. 둘 다 보내면 같은 밀리초여야 하며 다르면 좌표 없는 `FIX_TIME_MISMATCH`로 기록한다. 거부한 위치는 어떤 품질 경로든 좌표를 저장하지 않는다.

구간은 동의 변경, 명시적인 공백, 긴 샘플 간격에서 끊는다. 가까운 좌표에 충분한 시간 머무른 구간에는 `ESTIMATED_STOP`만 표시한다. 방문 장소 이름이나 책임 판단은 생성하지 않는다. 기기가 시작·종료 시점이나 전원이 꺼진 구간의 데이터를 보내지 않으면 서버는 해당 위치를 추측하지 않는다.

신규 클라이언트는 먼저 동의를 조회한 뒤 `expectedConsentId`에 그때의 `latest.id`를 넣고, 아직 선택 이력이 없으면 빈 문자열 `""`을 넣는다. 사용자 선택 한 번마다 새 `Idempotency-Key`와 원본 본문을 보관하고 재전송 시 같은 키·본문을 쓴다. 다른 선택이 먼저 반영되면 `409 CONSENT_STATE_CHANGED`이므로 재조회 후 사용자가 다시 선택하게 한다. 이때 새 키를 자동 생성해 옛 동의를 강제로 적용하지 않는다. 성공했던 과거 키를 재전송하면 선택은 다시 실행하지 않고 **현재** 동의 상태를 반환한다. 따라서 이전 동의 응답을 잃은 뒤 철회하고 재시작해도 옛 요청이 철회를 뒤집지 않는다. 기존 두 필드 요청은 호환을 위해 받지만 새 클라이언트는 두 보호 필드를 생략하지 않는다. 세션 종료 후 `latest.granted` 이력은 남아도 `collectionAllowed`는 false다.

## 개인 설정

설정 값은 차량 앱이 보고한 관측값이다. 백엔드는 Pleos SDK를 호출하지 않는다. 차량 앱은 SDK 쓰기 전에 권한·주차 및 조작 가능 상태·전원·계정과 세션을 다시 확인하고, 조건이 바뀌면 중단한 뒤 취소 또는 재조회 근거를 전송한다.

| 호출 | 권한 | 요청 또는 결과 |
|---|---|---|
| GET /settings | CUSTOMER, SESSION | `hasSavedProfile`, `compatibleProfile`, 기존 `vehicleCapabilities`, 상세 `capabilityDetails`, `manufacturerUnconfirmed` |
| POST /settings | SESSION | `observedAt, source, readings`, 선택 `readingDetails, memoryReference, reason`. `{id,state,detail}`에 SAVED 또는 NEWER_PROFILE_KEPT 반환 |
| POST /settings/applications | SESSION | `permissionGranted:true, safeToOperate:true, observedAt`, 선택 `desired, retryOf, fields, memoryReference`. REQUESTED 또는 모든 명시 대상이 불가하면 FAILED |
| POST /settings/applications/{app}/applying | SESSION | 최신 권한·안전 확인 필드. 지원 조건을 재검증하고 APPLYING 응답 후 차량 앱이 SDK 쓰기를 시작 |
| POST /settings/applications/{app}/readback | SESSION | `observedAt, source, readings`, 선택 `statuses, permissionGranted, safeToOperate, safetyObservedAt`. APPLIED, PARTIAL, FAILED 또는 CANCELLED 반환 |
| POST /settings/applications/{app}/cancel | SESSION | `reason, observedAt`. POWER_OFF, DRIVE, PERMISSION_REVOKED, ACCOUNT_CHANGED, USER_CANCELLED 등의 사유와 미완료 항목 기록 |
| GET /settings/applications/{app} | CUSTOMER, SESSION | 적용 요청의 진행 상태·대상·실제 재조회값·항목별 결과 복구 |
| GET /settings/applications?limit=50 | CUSTOMER, SESSION | 최신순 `{applications:[{id,state,detail}]}`, limit 1~100 |
| PUT /api/operator/vehicles/{vehicle}/setting-capabilities | OPERATOR | `setting, values`, 선택 `accessType, area, minValue, maxValue, step` |

저장과 적용 요청 생성에 `Idempotency-Key`를 사용할 수 있다. 통신 재전송은 같은 키와 본문을 사용하며 같은 키의 본문 변경은 충돌이다. 실패 항목을 새 적용 요청으로 재시도할 때는 새 키와 `retryOf`를 사용한다.

서버 종료 확인 후 ENDED 상태의 SESSION은 적용 이력 조회 등 허용된 복구 경로만 사용할 수 있다. 기본 설정 조회·새 저장·새 적용은 거부한다. 차내 정리 COMPLETE 이후 기존 세션 자격으로 개인 설정을 조회할 수 없으며, 본인 CUSTOMER 자격의 서버 프로필 조회는 별도로 유지된다.

`accessType`은 READ, WRITE, READ_WRITE, NONE이다. 허용 값 목록과 선택 범위·간격은 읽기와 별개로 쓰기를 제한한다. 목록과 범위를 함께 등록하면 모든 목록 값이 범위·간격에도 맞아야 하며 모순된 등록은 INVALID_SETTING_RANGE로 거부한다. 읽기 관측값은 쓰기 범위 밖이어도 보관할 수 있다. 기존 지원 행의 기본 접근은 READ_WRITE다. 기존 형식의 빈 목록은 등록을 삭제하지만 명시한 NONE은 미지원 상태를 보관한다.

설정 이름은 `CLIMATE_TARGET_C`, `CLIMATE_FAN_LEVEL`, `SEAT_MEMORY_SLOT`, `SEAT_FORE_AFT_POSITION`이다. `SEAT_FORE_AFT_POSITION`은 정수형 원시 위치 관측이며 READ/NONE만 지원한다. 이 숫자를 쓰기 대상으로 전달하지 않는다. 지원 등록이 없는 원시 시트 읽기도 관측 근거로 남길 수 있으나 제어 권한을 부여하지 않는다. 미러·핸들 지원은 제조사 확인 필요 상태다.

```json
{"observedAt":"2026-11-15T10:04:00Z","source":"DEV_SIMULATOR","readings":{"CLIMATE_TARGET_C":22,"SEAT_FORE_AFT_POSITION":48},"readingDetails":{"CLIMATE_TARGET_C":{"status":"OK","unit":"C"},"SEAT_FORE_AFT_POSITION":{"status":"OK","unit":"native-position","area":"ROW_1_LEFT"}},"memoryReference":{"vehicleId":"demo-car","slot":1,"referenceSource":"VERIFIED_EXISTING_VEHICLE_MEMORY_REFERENCE","expectedSeatPosition":48},"reason":"MANUAL_ADJUSTMENT"}
```

`compatibleProfile`에는 기존 키 `source_vehicle_id, compatibility_key, observed_at, source, readings`와 `observation_details, memory_reference`가 있다. 이전 행의 새 필드는 빈 객체다. 이는 저장 당시의 관측이며 현재 차량 값이 아니다.

`readingDetails`는 항목별 상태(OK, READ_FAILED, UNSUPPORTED, PERMISSION_DENIED, UNVERIFIED), 단위와 영역을 숫자 값과 별도로 보관한다. 유효하게 읽힌 항목이 하나도 없으면 422 NO_SUPPORTED_READINGS다. 관측은 해당 이용 중이며 기본 120초 이내여야 한다. 출처는 VEHICLE_SDK 또는 개발 전용 DEV_SIMULATOR다. 저장 프로필과 저장 이력은 관측 시각·출처를 유지하고 늦게 온 과거 값은 최신 프로필을 덮어쓰지 않는다. 명시적인 MANUAL_ADJUSTMENT 저장은 진행 중 적용 요청을 취소한다.

시트 메모리는 같은 차량의 기존 슬롯 참조다. 프로필의 source_vehicle_id와 memoryReference.vehicleId가 현재 차량과 같고 슬롯이 지원돼야 한다. 다른 차량의 호환 키나 슬롯 번호가 같아도 시트 이동을 허용하지 않는다. referenceSource는 VERIFIED_EXISTING_VEHICLE_MEMORY_REFERENCE 또는 CLIENT_REPORTED_EXISTING_MEMORY이며 둘 다 기기 보고 근거다. 서버가 검증한 하드웨어 증명이 아니다. 새 저장의 SEAT_MEMORY_SLOT은 현재 차량 참조를 만들고 참조가 없는 과거 프로필은 적용에서 제외한다. 슬롯 번호만 재조회하면 UNVERIFIED다. 시트 MATCHED 판정에는 참조의 expectedSeatPosition과 일치하는 실제 SEAT_FORE_AFT_POSITION 읽기가 필요하다.

```json
{"permissionGranted":true,"safeToOperate":true,"observedAt":"2026-11-15T10:05:00Z","desired":{"CLIMATE_TARGET_C":23}}
```

`desired`는 저장값 22에서 요청값 23으로 바꾸는 것처럼 사용자가 선택한 목표다. 생략하면 호환되는 저장 목표를 쓴다. 권한·안전 관측은 기본 15초 동안 유효하다. `detail.fieldResults[name]`에는 requested, status, attempted와 수신한 경우 actual/observedAt이 있다. `detail.desired`에는 실제 쓰기 가능한 대상만, requested/skipped에는 제외 항목과 사유도 보관한다.

항목별 결과는 MATCHED, MISMATCH, NO_SUPPORTED_READBACK, READ_FAILED, UNSUPPORTED, PERMISSION_DENIED, WRITE_FAILED, UNVERIFIED, WRITE_UNAVAILABLE, OUT_OF_RANGE, READ_ONLY_SETTING, MEMORY_REFERENCE_INCOMPATIBLE, CANCELLED를 구분한다. 클라이언트는 재조회 상태로 MATCHED를 주장할 수 없으며 실제 읽기 값과 목표 비교로 판정한다. 모든 항목이 일치하면 APPLIED, 일부만 확인되면 PARTIAL, 확인된 일치가 없으면 FAILED다. 기존 슬롯 번호만 있는 응답은 PARTIAL/UNVERIFIED로 남긴다.

재시도 예는 `{permissionGranted:true,safeToOperate:true,observedAt:"...",retryOf:"application-id",fields:["CLIMATE_FAN_LEVEL"]}`다. 기본 대상은 모든 미일치 항목이다. 실패·미확인·취소 항목만 다시 시도하고 기존 MATCHED 항목은 SDK에 다시 보내지 않는다. 선택하지 않은 항목의 결과를 보존하며 연속 부분 재시도에서도 requested는 원래 대상 전체를 유지한다. 재시도는 명시적인 새 memoryReference가 없으면 원래 메모리 참조·원본 차량 근거를 이어받는다. 나중의 온도 저장이 이 참조를 지우지 않는다. 과거 적용 이력은 유지하고 취소 뒤 늦게 온 결과는 확정 상태를 덮어쓰지 않는다. 이용 종료 시 진행 중 요청은 자동 취소된다.

보고서에는 목표·실제 재조회·원본 읽기·항목 상태·시각을 근거로 남긴다. 23으로 적용된 재조회가 저장 프로필을 자동으로 바꾸지는 않는다. 프로필은 명시적 저장이나 유효한 종료 스냅샷으로 갱신한다. 종료값이 읽히지 않으면 NO_READINGS 또는 END_SAVE_UNAVAILABLE이며 검증된 최종 온도로 표시하지 않는다. 적용 재조회 결과와 finalSettings는 별개 근거다.

## 제보와 사진

| 호출 | 권한 | 요청 또는 결과 |
|---|---|---|
| POST /damage | CUSTOMER | category, description, discoveredAt, 선택 partCode. 종료 전에는 parked=true, safetyObservedAt 추가. id, UNVERIFIED, reportedAt, support 반환 |
| GET /damage | CUSTOMER | 이전 차량 제보 요약과 본인 이용의 제보·사진 ID |
| GET /damage/vehicle | 본인 CUSTOMER, 해당 SESSION | 기본·view=summary는 해당 차량의 category·verification별 reportCount 배열. view=handover는 인수 전 제보의 기준 시각·가용 상태·익명 기록 목록. |
| POST /damage/{report}/photos | CUSTOMER | multipart/form-data의 file. 종료 전에는 parked, safetyObservedAt을 폼 필드로 추가 |
| GET /damage/photos/{photo} | CUSTOMER | 해당 이용 본인의 JPEG/PNG 바이트, Cache-Control: no-store |
| PUT /api/operator/damage/{report}/verification | OPERATOR | `{"result":"CONFIRMED"}` 또는 DISMISSED. 처리자와 처리 시각을 서버에 보관 |
| GET /support | CUSTOMER, SESSION | 업체 연락처 상태 및 설정된 경우 phone |
| GET /api/support | VEHICLE, CUSTOMER, SESSION, OPERATOR | 세션이 아직 없는 인증·도움 화면에서 같은 업체 연락처 상태 조회 |

제보 분류는 SCRATCH, DENT, GLASS, TIRE, CABIN, ACCIDENT, BREAKDOWN, OTHER이다. 발견 시각과 신고 시각을 별도 보관한다. 안전하게 주차했는지는 신고자가 전달한 확인이다. 이용이 끝난 뒤 등록된 내용은 제보·사진에만 추가된다. 이전 이용자의 자유 입력 내용과 사진은 차량 요약에 포함하지 않는다. `nextkey.support.phone`에 업체 연락처를 설정하면 사고·고장 제보 응답에 제공하며 초기 상태는 UNCONFIGURED이다.

파일은 선언된 MIME, 실제 이미지 형식, 가로·세로 및 총 픽셀 수, 크기, 건수를 확인하고 픽셀만 다시 인코딩한다. 원본 경로와 사진 메타데이터는 저장하지 않는다. 한 장은 기본 2,000,000바이트 이내, 가로·세로 각각 최대 4096, 총 800만 픽셀, 한 제보당 기본 최대 4장이다. 사진을 배포하는 URL이나 공개 접근용 토큰은 발급하지 않는다.

### 인수 시점에 이미 접수된 제보

`GET /api/sessions/{id}/damage/vehicle?view=handover`에서 `asOf`는 해당 이용의 고정된 실제 시작 시각이다. 같은 차량의 다른 이용에서 `recordedAt < asOf`일 때만 포함한다. `records`는 접수 시각 내림차순이며 비어 있으면 `availability="UNAVAILABLE"`, 하나라도 있으면 `AVAILABLE`이다.

각 기록은 `recordId`, `partCode`, `category`, `verification`, `recordedAt`, `occurredAt`, `source`, `publicDescription`, `discoveredAt`, `reportedAt`을 제공한다. `publicDescription`은 부위·분류의 고정 어휘로 만든 공개 설명(예: `왼쪽 앞 · 찌그러짐 제보`)이며 이전 이용자의 자유 서술을 복사하지 않는다. `discoveredAt`은 신고자가 전달한 발견 시각, `reportedAt`은 `recordedAt`과 같은 서버 접수 시각이다. 발견을 실제 발생 시각으로 단정하지 않는다. 목록 표시용 `recordId`는 같은 이용에서만 같은 기록을 가리킨다. `partCode`는 진행 방향 기준 FRONT, REAR, LEFT_FRONT, RIGHT_FRONT, LEFT_REAR, RIGHT_REAR, HOOD, ROOF, UNKNOWN 중 하나다. 제보 등록 시 생략하거나 null이면 UNKNOWN, 허용되지 않은 값이면 400 `INVALID_DAMAGE_PART`다. 부위 미확인 기록은 목록에 표시한다. 자유 서술·사진으로 부위를 추정하지 않는다.

`recordedAt`은 UTC 서버 접수 시각, `occurredAt`은 null이다. `verification`은 인수 시점 상태 UNVERIFIED, CONFIRMED, DISMISSED 또는 과거 상태를 복원할 수 없는 UNKNOWN이다. 출처는 CUSTOMER_REPORT이고 충격 센서 연동 상태는 `impactAvailability="UNAVAILABLE"`이다. 빈 응답은 확인할 인수 전 자료가 없다는 의미다. 잘못된 view는 400 `INVALID_DAMAGE_VIEW`를 반환한다.

본인 제보 상세와 개인 보고서의 `damage`에는 기존 두 필드 외에 `existingAtStart:{asOf,records}`와 `allUnverifiedAtEnd:{asOf,availability,records,unknownVerificationRecords}`가 추가된다. 시작 전 접수 여부와 시작·종료 당시 검증 이력을 기준으로 복원하므로 뒤늦은 업체 판정이 과거 상태를 바꾸지 않는다. 종료되지 않았다면 종료 목록은 `PENDING`이다. 과거 검증 이력이 없는 자료는 `unknownVerificationRecords`와 `availability:PARTIAL`로 표시하고 미검증이었다고 추정하지 않는다. 종료 뒤 새 제보는 본인 추가 제보에만 들어가며 종료 당시 목록에는 소급하지 않는다.

## 조정 가능한 기본값

아래 값은 개발 시나리오의 판정 기준이다. 운영 정책·차종별 공조 범위·보관 기간은 업체와 별도 확정해야 한다. Spring 설정 키 또는 대응 환경변수로 변경한다.

| 설정 키 | 기본값 |
|---|---|
| nextkey.location.policy-version | v1 |
| nextkey.location.max-fix-age-seconds / max-accuracy-meters | 30초 / 50m |
| nextkey.location.segment-gap-seconds | 120초 |
| nextkey.location.stop-radius-meters / stop-dwell-seconds | 30m / 60초 |
| nextkey.settings.max-reading-age-seconds / safety-age-seconds | 120초 / 15초 |
| nextkey.records.energy-max-age-seconds | 300초 |
| nextkey.damage.parked-age-seconds / max-photos / max-bytes | 30초 / 4장 / 2,000,000바이트 |
