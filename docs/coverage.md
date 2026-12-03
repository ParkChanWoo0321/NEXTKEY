# 요구사항 대응표

NEXTKEY 기획의 백엔드 역할을 기준으로 구현 위치, 저장소 테스트가 다루는 범위와 실제 외부 연동 경계를 정리한다. 휴대폰·Pleos 화면과 차량 SDK 제어는 이 저장소의 구현 범위에 포함하지 않는다. 테스트 범위와 실제 실행 날짜는 구분해 아래에 기록했다.

[실행 안내](../README.md) · [예약·인증](core.md) · [차량 기록](records.md) · [종료·계약·보고서](lifecycle.md) · [Java 소스](../src/main/java/pleos/nextkey) · [테스트 소스](../src/test/java/pleos/nextkey)

| 요구사항 | 구현 위치와 데이터 | 검증 범위 | 실제 연동이 필요한 부분 |
| --- | --- | --- | --- |
| 1. MySQL·설정·기존 데이터 보존 | `application.properties`, `db/migration`, `scripts/test-mysql.ps1`. V1~V9로 기본 업무·차량 설정·교체 재요청·개발 시연 복구·개발 보고서 실패 상태를 보관한다. | 2026-11-29 격리 MySQL 8.0.41에서 V1~V9 적용 및 전체 135개 테스트 성공. 실제 데이터가 있는 외부 DB의 초기화는 수행하지 않는다. | 기존 운영 DB 마이그레이션 |
| 2. 주체, 장치, 이용자 권한 | `core/SecurityConfig`, `Credentials`, `ProviderConfig`, `common/Actor`, `Access`; 고객·업체·차량 장치·해당 이용에 한정된 자격 | HTTP 401/403, 잘못된 로그인, 타인 예약·경로·PDF 제한, 개발 자격의 운영 사용 차단 | 실제 고객·직원 가입, 기기 자격 발급, 본인 확인 기관·업체 어댑터 |
| 3. 예약·목적지·반납 | `core/BookingService`, `BookingAvailability`, `ReservationSource`, `CoreController`; 예약 원장과 접근 제어, 좌표 유효 상태, 최근 잔량과 남은 시간 | 권한별 예약, 좌표 오류·미확인, 동시 예약 충돌, 초과 안내 HTTP 응답 | 외부 예약 원장과 순정 내비에서 길안내 동작 |
| 4. 인증과 즉시 시작 | `core/ChallengeService`, `IdentityFactor`, `lifecycle/Snapshots`; QR 1회 사용·만료, 추가 인증, 계정·차량·예약·시간 검증, 유일한 활성 구간 | `AuthenticationEdgesTests` 및 `MysqlFlowTests`. 정상 QR·직접 로그인, 재사용·만료·시도 제한, 취소·이른 탑승·차량 불일치, 동시 확인 후 세션 1개, 위치 동의 없이 시작 | 제조사 실차 주행 승인·최초 자동 전면 표시 |
| 5. 복구·기록 동기화 | `ChallengeService`, `records/VehicleEvents`, `lifecycle/EndController`; 이벤트 ID, 수집/수신 시각, 출처, 공백, 종료 요청 ID, 차내 정리 ACK | ACTIVE·END_PENDING·CLEANUP_PENDING 복구, 재인증 실패 뒤 시작값 보존, 재전송·지연 업로드·단위 오류, 미전송 ID가 남으면 정리 보류 | 실제 단말의 시동·전원·통신·저장 실패, 보안 저장소와 캐시 삭제 |
| 6a. 설정 프로필 | `records/PersonalSettings`, `RentalRecords`; 계정·원본 차량·호환 키, 지원값 목록, 저장·적용 요청·재조회 상태 | `RecordPersistenceTests`에서 지원값 저장, 부분 실패 및 재조회 판정. 서버 저장과 실제 적용 결과는 구분 | 지원 공조·시트 메모리 목록 확인, 실차 재조회. 미러·핸들 자동 복원 미확인 |
| 6b. 위치 동의·경로 | `VehicleEvents`, `VehicleEventController`; 동의 변경 이력과 버전, 위치 권한·지원·신선도·신뢰도, 구간·정차 추정, 본인 조회 | 철회 이후 좌표 미저장, 재동의 이후 구간 분리, 공백 전후 정차 분리 및 타인 접근 거절 | OS 권한·실제 위치 수신 여부. 정차는 추정값 |
| 6c. 차량 제보·사진·사고 | `records/DamageRecords`, `RecordRequests`; 주차 확인, 신고/발견 시각·검증 상태, 개인 사진, 차량별 분류·집계, 지원 연락처 | 종료 후 신고·사진, 스냅샷 불변, 형식 오류 거부, 재전송, 차량 요약에서 자유 입력·개인 식별자 제외 | 주차 여부는 기기/신고자 전달값. 사고 접수·업체 연락 및 책임 판단은 별도 업무 |
| 7a. 연장·요금 동의·초과 | `lifecycle/ContractController`, `RentalOffice`, `BookingAvailability`; 제시 금액·통화, 동의 시각, 업체 결정, 확정 종료 시각과 초과 별도 관리 | 대기·거절 시 원래 시각 유지, 본인 동의, 타인·고객의 업체 승인 거절, 승인 후 갱신, 차량·고객의 후속 예약 충돌 | 실제 업체 요금 산식·승인·결제·알림 송신. 개발용 제시 금액과 알림 제안 시간만 제공 |
| 7b. 교체 | `BookingService`, `ContractController`, `ChallengeService`; 교체 예약 연결, 이전 구간 보존, 정리 후 업체 확인 | 교체 대기 중 신규 시작 거절, 정리 전 승인 거절, 승인 후 새 인증과 별도 세션·이력 | 실차 인도·교체·업체 계약 절차 |
| 8a. 종료와 정리 | `EndController`, `Snapshots`, `RentalRecords`; 최종 안전 재확인·스냅샷·미전송 목록 고정, 종료/계약상 반납/정리 분리 | 최종 확인 취소·안전 실패 때 미고정, 동일 ID 재전송, 변경된 본문 거절, 서버 종료 ACK, 미전송 기록 재시도, 보고서 상태와 독립적인 정리 | 차량 주차와 조작 가능 상태, 로컬 삭제의 실제 수행 |
| 8b. 개인 보고서·PDF | `lifecycle/PersonalReports`, `ReportController`, `ReportPdf`; MySQL 보고서, 시작·종료·이용거리, 잔량 전후 차이, 경고·제보·경로·설정·연장·공백 | 가상 시연 32,230 → 32,412 km의 182 km, 종료 후 제보 반영, 본인 다운로드·타인 차단, 한글 PDF 페이지·텍스트 검증 | 휴대폰 다운로드 저장 위치·공유 UI, 실사용 데이터 규모에서의 성능 |
| 9. 재현 자료와 실행 | [README](../README.md), [HTTP 요청](../http/nextkey.http), [.run](../.run), [인증](core.md)·[기록](records.md)·[종료 API](lifecycle.md) | 실제 Java 17·Spring Boot·MySQL 기반 통합 테스트 및 실행 JAR 점검. API 수동 요청과 같은 경로를 HTTP로 호출 | IntelliJ UI에서 버튼을 누르는 동작, Docker Compose 기동, 실차·모바일 통합 및 운영 배포는 별도 점검 대상 |

## 개발 전용 시연과 운영 경계

| 기능 | 구현·검증 근거 | 범위 |
| --- | --- | --- |
| 격리된 시연 실행·초기화 | `PleosDemoService`, V8, `PleosDemoFlowTests`, `PleosClaimDeadlineTests` | 개발 프로필·로컬 원본의 새 계정/차량/예약만 생성한다. 초기화는 이전 기록을 보존하고 이전 토큰과 지연 claim을 차단한다. |
| 개발 보고서 실패·재시도 | `DevelopmentReportFaults`, V9, `DevelopmentReportFaultTests` | 명시적으로 지정한 시연 이용에서만 실패를 준비한다. 운영 프로필에는 서비스가 등록되지 않는다. |
| 간편 고객 로그인 | `DemoData`, `DemoPasswordsTests`, `.env.example` | 명시적으로 켠 개발 옵션에서만 로그인 이름을 test로 선택한다. 비밀번호는 환경변수이며 기존 계정·예약·해시 충돌을 검사한다. |
| 같은 차량의 다음 이용자·재이용 | `DevelopmentReviewHandoff`, `DevelopmentReviewFlowTests`, `DevelopmentReviewBoundaryTests` | 개발 프로필·로컬 원본·고정 시연 계정에서만 동작한다. 종료·정리 전 다음 이용을 막고 반복 이용은 별도 예약으로 남긴다. 이전 목적지·스냅샷과 계약상 반납 상태를 덮어쓰지 않는다. |

이 기능들은 실제 본인 확인 기관·렌터카 업체·제조사 승인을 완료한 연동이 아니다. 운영 프로필과 개발 프로필을 함께 선택해도 개발 인증과 시연 서비스로 우회할 수 없다.

## 실제 실행해서 확인한 기록

| 날짜 | 실행 환경·결과 | 확인의 한계 |
| --- | --- | --- |
| 2026-11-29 | Windows JDK 17, MySQL 8.0.41의 새 임시 인스턴스에서 V1~V9 마이그레이션과 31개 스위트·135개 테스트 성공. 실패·오류·건너뜀 0개. 실행 JAR의 개발 이용 내역 복구, 운영 프로필의 개발 스키마 거부, 별도 빈 스키마의 운영 기동과 개발 로그인·이전 Bearer HTTP 401 확인. | 로컬 가상 데이터와 테스트 어댑터를 사용했다. 실제 차량/휴대폰 앱·업체 연동 결과가 아니다. |
| 2026-12-01 | 로컬 HTTP 파일의 12개 요청과 응답 JavaScript를 임시 MySQL·실행 JAR에 2회 재생해 총 24회 성공. 로그인·QR·추가 인증·claim·장치/세션 복구·반납 안내·인수 요약과 동일 시작값 보존 확인. | Node 기반 요청 재생이며 IntelliJ UI 직접 실행은 별도 확인 대상이다. |
| 2026-11-24 | 기존 GCP 개발 환경의 API 서비스 삭제, DB 중지, 프로젝트 결제 연결 해제를 당시 확인했다. | 과거 종료 이력이다. 현재 문서는 로컬 실행을 기준으로 하며 이 문서 작성 중 GCP를 재시작하거나 재조회하지 않았다. |

문서만 변경한 현재 커밋에서는 전체 JUnit을 재실행하지 않는다. 위 날짜의 실행 결과와 현재 코드의 경로·권한·응답 계약 대조를 구분한다. 최신 실행 결과는 다음 명령으로 새로 생성한다.

```powershell
.\scripts\test-mysql.ps1 -JavaHome 'C:\Program Files\Java\jdk-17'
```

검증 스크립트는 기존 MySQL 대신 임의 포트·새 임시 경로의 DB를 사용한다. 종료 시 생성한 프로세스와 경로만 정리하고 호출 환경변수를 복원한다. JUnit 결과는 `build/test-results/test/TEST-*.xml`, HTML 보고서는 `build/reports/tests/test/index.html`, 모든 점검의 성공 요약은 `build/reports/mysql-verification.json`에 남는다.

자동화가 확인하는 대상은 서버의 인증·저장·응답이다. 차량이 전달한 데이터는 출처와 검증 수준을 가진 관측으로 보관한다. 실차 안전 상태·설정 적용·내비 호출·차내 정리는 차량 앱과 장치에서 추가 확인해야 한다. 운영 주체, 실제 요금 산식·결제, 보관·삭제 기간과 차량별 지원 항목은 확정된 운영 정책으로 간주하지 않는다.
