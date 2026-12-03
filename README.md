# NEXTKEY 렌터카 백엔드

NEXTKEY는 휴대폰에서 예약한 렌터카와 Pleos 차량 앱을 연결하는 Spring Boot 백엔드다. 이용자가 차량에서 본인 확인을 마치면 서버가 예약과 차량을 대조해 이용을 시작한다. 차량 앱이 재시작되면 같은 이용을 복구하고, 이용을 마치면 휴대폰에서 주행 기록과 개인 보고서를 확인할 수 있다.

[로컬 검증 스크립트](scripts/README.md) · [로컬 QR 인증·세션 조회 요청](http/nextkey.http) · [환경변수 예시](.env.example)

API 문서: [예약·인증](docs/core.md) · [차량 기록·설정·제보](docs/records.md) · [종료·계약·보고서](docs/lifecycle.md) · [요구사항 대응표](docs/coverage.md)

Cloud Run·Cloud SQL 개발 환경은 2026년 11월 24일 API 서비스 삭제, DB 중지와 프로젝트 결제 연결 해제로 종료했다. 아래 실행·호출 예시는 로컬 서버를 기준으로 한다.

## 백엔드에서 다룬 문제

| 상황 | 처리 방식 | 관련 코드 |
| --- | --- | --- |
| 같은 예약의 인증 완료 요청이 동시에 들어온다. | 추가 본인 확인이 끝난 시점에 예약과 점유 상태를 다시 읽는다. MySQL 행 잠금과 고유 제약으로 같은 차량·예약자의 이용이 두 개 생기는 것을 막는다. | [인증 처리](src/main/java/pleos/nextkey/core/ChallengeService.java) · [MySQL 제약](src/main/resources/db/migration/V1__core.sql) |
| 차량 앱이 종료 요청을 보낸 직후 응답을 잃는다. | 차량이 생성한 요청 ID와 본문을 대조해 같은 요청에는 고정해 둔 종료값을 돌려준다. 미전송 이벤트가 남아 있으면 재전송을 먼저 요청하고, 서버가 저장을 확인한 뒤 차내 캐시를 정리하도록 응답한다. | [이용 종료와 정리](src/main/java/pleos/nextkey/lifecycle/EndController.java) · [HTTP 통합 테스트](src/test/java/pleos/nextkey/MysqlFlowTests.java) |
| 위치 동의를 철회하거나 차량이 오래된 좌표를 전송한다. | 해당 좌표를 경로에서 제외하고 공백을 보존한다. 재동의한 뒤 유효한 위치를 받으면 새 구간으로 기록해 앞뒤 지점을 임의로 잇지 않는다. | [차량 이벤트 처리](src/main/java/pleos/nextkey/records/VehicleEvents.java) · [저장·조회 테스트](src/test/java/pleos/nextkey/records/RecordPersistenceTests.java) |

백엔드 구현과 검증 대상은 계정·예약·세션·기록·계약 상태 및 개인 보고서다. 휴대폰·Pleos 화면은 이 저장소의 구현 범위에 포함하지 않는다. 차량 SDK 호출은 차량 앱의 역할이며 제조사 주행 승인과 실제 업체·결제사 연동은 별도 검증 대상이다.

## 실행 환경

| 실행 환경 | 구성 |
| --- | --- |
| 애플리케이션 | Java 17, Spring Boot 4.1.2, Spring MVC, Spring Security, Gradle Wrapper 9.8.2 |
| 저장 | MySQL 8, InnoDB, Flyway, Spring JDBC. 서버 기동 시 `db/migration`의 변경 사항을 적용한다. |
| 개발 인증 | BCrypt 계정, 만료되는 불투명 Bearer 토큰, 차량별 일회용 QR 또는 직접 로그인, 추가 본인 확인 |
| 결과물 | 인증된 JSON API, 비공개 JPEG/PNG, 한국어 PDF, IntelliJ HTTP 요청 파일 |

## 이 PC에서 먼저 검증하기

프로젝트 루트에서 아래 명령을 실행한다. Windows용 MySQL Server 8.0과 JDK 17이 설치되어 있으면 Docker, 기존 MySQL 비밀번호, 사전 스키마 생성 없이 진행할 수 있다.

```powershell
.\scripts\test-mysql.ps1 -JavaHome 'C:\Program Files\Java\jdk-17'
```

스크립트는 새 임시 경로와 로컬 전용 임의 포트에 MySQL을 시작한다. 테스트 계정 비밀번호와 OTP는 실행마다 새로 생성해 프로세스 환경변수로 전달한다. Flyway 마이그레이션, 실제 HTTP·서비스 테스트, 실행 JAR 빌드 및 프로필별 기동 점검을 마친 뒤 자신이 만든 DB를 정리한다. MySQL 설치 위치가 다르면 `-MysqlBin '설치경로\bin'`을 추가한다. 평소 `.\gradlew.bat test`만 실행하면 DB가 필요 없는 테스트를 실행하고 전용 MySQL 테스트는 건너뛴다.

2026년 11월 29일 MySQL 8.0.41에서 31개 스위트·135개 테스트가 통과했다(실패·오류·건너뜀 0개). 실행 JAR의 개발 이용 내역 복구, 운영 프로필의 개발 스키마 거부, 별도 빈 스키마에서 개발 로그인·이전 Bearer 거부도 확인했다. 이는 로컬 가상 데이터 검증 결과다.

테스트 보고서는 `build/reports/tests/test/index.html`, 성공 요약은 `build/reports/mysql-verification.json`에 생성된다. 캐시된 Gradle·의존성만 사용하려면 검증 명령에 `-Offline`을 추가한다. 이 검증용 DB는 종료 시 정리되므로 아래 HTTP 예제를 실행하려면 별도의 개발 DB와 서버를 준비한다.

## 개발용 DB를 두고 실행하기

반복 개발에서는 데이터가 유지되는 별도 `nextkey` 스키마를 사용한다. 필요한 환경변수 이름은 [.env.example](.env.example)에 있다. 이 파일은 설정 예시이며 Spring Boot가 자동으로 읽는 비밀값 파일이 아니다. 실제 값은 셸 또는 IntelliJ 실행 환경변수로 전달한다.

### Docker로 새 MySQL 준비

아래 명령은 **같은 PowerShell 창**에서 실행한다. 먼저 Docker Desktop의 Linux 엔진을 시작한다. 비밀번호 입력은 화면과 명령 기록에 표시되지 않는다.

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-17'
$env:SPRING_PROFILES_ACTIVE = 'dev'
$env:NEXTKEY_DB_URL = 'jdbc:mysql://127.0.0.1:3307/nextkey?connectionTimeZone=UTC&forceConnectionTimeZoneToSession=true'
$env:NEXTKEY_DB_USER = 'nextkey_app'
$env:NEXTKEY_DB_PASSWORD = [Net.NetworkCredential]::new('',(Read-Host 'MySQL app password' -AsSecureString)).Password
$env:NEXTKEY_MYSQL_ROOT_PASSWORD = [Net.NetworkCredential]::new('',(Read-Host 'MySQL root password' -AsSecureString)).Password
$env:NEXTKEY_DEV_PASSWORD = [Net.NetworkCredential]::new('',(Read-Host 'Demo login password (12+ characters)' -AsSecureString)).Password
$env:NEXTKEY_DEV_OTP = [Net.NetworkCredential]::new('',(Read-Host 'Demo OTP (6-12 digits)' -AsSecureString)).Password
$env:NEXTKEY_PDF_FONT = 'C:/Windows/Fonts/malgun.ttf'
docker compose up -d mysql
docker compose logs --tail 15 mysql
.\gradlew.bat bootRun
```

MySQL이 연결을 받을 준비가 됐을 때 애플리케이션을 실행한다. 시연 로그인 비밀번호의 상한은 UTF-8 기준 72바이트다. Compose는 호스트의 127.0.0.1:3307에만 MySQL을 열고 전용 볼륨을 사용한다. 포트를 변경하면 `NEXTKEY_MYSQL_PORT`와 JDBC URL을 함께 변경한다. 중지는 `docker compose stop mysql`, 재시작은 `docker compose start mysql`이다. 재시작할 때는 처음 만든 DB 계정과 비밀번호를 사용한다.

### 설치된 MySQL 서비스 사용

MySQL Workbench 또는 관리 계정으로 새 **전용 빈 스키마**를 만든다. 스키마 이름은 예를 들어 `nextkey_dev`, 문자 집합은 `utf8mb4`로 설정한다. 별도 앱 계정에 이 스키마의 DDL·DML 권한을 부여한다. 위 환경변수 중 JDBC URL을 `jdbc:mysql://127.0.0.1:3306/nextkey_dev?connectionTimeZone=UTC&forceConnectionTimeZoneToSession=true`로 바꾸고 해당 앱 계정·비밀번호를 입력한다. 이 방식에서는 Docker와 `NEXTKEY_MYSQL_ROOT_PASSWORD`가 필요 없다.

첫 기동 시 Flyway가 [버전별 SQL](src/main/resources/db/migration)을 적용한다. `flyway_schema_history`에서 버전·체크섬·성공 여부를 확인할 수 있다. 기본 설정은 비어 있지 않은 미관리 DB에 자동으로 기준 버전을 붙이지 않는다. 마이그레이션 변경은 새 버전 파일에 추가한다. DB 초기화, `create-drop`, Flyway clean을 실행할 필요가 없다.

### IntelliJ에서 실행

1. 프로젝트를 Gradle 프로젝트로 열고 Project SDK와 Gradle JVM을 JDK 17로 지정한다. 이 PC의 기본 `java`와 프로젝트용 JDK가 다를 수 있다.
2. 상단 실행 구성에서 [NEXTKEY dev](.run/NEXTKEY%20dev.run.xml)를 선택한다. 개발 DB의 `NEXTKEY_DB_URL`, `NEXTKEY_DB_USER`, `NEXTKEY_DB_PASSWORD`, `NEXTKEY_DEV_PASSWORD`, `NEXTKEY_DEV_OTP`를 환경변수로 전달한다. 운영체제 환경 또는 개인 환경 파일을 연결할 수 있다. 비밀값이 담긴 실행 구성을 프로젝트에 공유하지 않는다.
3. HTTP Client를 사용할 수 있는 IntelliJ에서 [nextkey.http](http/nextkey.http)를 위에서부터 실행한다. API 기본 주소는 `http://127.0.0.1:8080/api`다. 비밀번호·OTP는 **IntelliJ 프로세스의 환경변수**를 읽는다. 서버 실행 구성에만 넣은 값은 HTTP Client에 전달되지 않으므로 같은 환경을 상속해 IDE를 실행한다. [JetBrains 환경변수 문서](https://www.jetbrains.com/help/idea/http-client-variables.html#system_environment_variables)
4. CLI에서는 `.\gradlew.bat bootRun`으로 같은 서버를 띄울 수 있다. JAR로 실행하려면 `.\gradlew.bat bootJar` 후 `& "$env:JAVA_HOME/bin/java.exe" -jar build/libs/NEXTKEY-0.0.1-SNAPSHOT.jar`를 사용한다.

## 개발 데이터와 API

| 주체 | 로그인 이름 | 용도 |
| --- | --- | --- |
| 예약자와 다른 이용자 | `demo-customer`, `demo-customer-2` | 본인 예약·보고서 조회, 타인 접근 거절 |
| 차량 장치 | `demo-car`, `demo-car-2` | QR·직접 인증, 교체 시 새 차량 인증 |
| 업체 시연 계정 | `demo-operator` | 안내 금액·업체 결정, 제보 확인, 교체 절차 |

`demo-reservation`은 첫 기동 당시 1시간 전부터 24시간 후까지 유효한 가상 예약이다. 기본 로컬 시연은 `NEXTKEY_DEV_PASSWORD`를 공통 비밀번호로, `NEXTKEY_DEV_OTP`를 추가 인증 코드로 사용한다. 모두 직접 지정하는 환경변수이며 저장소에 기본 비밀번호나 코드를 넣지 않는다. `NEXTKEY_DEV_SIMPLE_CUSTOMER_LOGIN`과 `NEXTKEY_DEV_REVIEW_HANDOFF`는 기본값 `false`로 두고 아래 예제를 실행한다.

이미 사용한 예약과 스냅샷은 재기동해도 보존된다. ACTIVE 상태의 재인증은 같은 이용을 복구한다. 종료·정리를 마친 예약이나 만료된 예약으로 새 이용을 시작하려면 업체 또는 고객 예약 API로 유효한 새 예약을 준비하고 HTTP 파일의 `@reservation`을 변경한다. **32,230km → 32,412km → 182km는 가상 시연 데이터다.**

HTTP 파일은 고객·차량 로그인 → QR 발급 → 고객의 예약 연결·추가 인증 → 차량 claim → 세션 상태·복구·반납 안내·인수 전 제보 조회 순서다. 휴대폰 앱이 없어도 고객 역할의 API 요청을 HTTP Client에서 보낼 수 있다. QR 발급 후 연결은 기본 60초 안에 진행하고, 추가 인증 성공 후 claim도 기본 60초 안에 완료한다. 만료되면 QR 발급부터 다시 진행한다.

2026년 12월 1일 이 파일의 요청 12개와 응답 처리 스크립트를 임시 MySQL·실행 JAR에 두 번 연속 재생했다. 24회 호출이 성공했고 재인증 후에도 같은 세션·시작 시각·시작 스냅샷이 유지됐다. 실행 도구는 Node 기반 HTTP 재생기이며 IntelliJ UI에서의 직접 실행은 별도 확인 대상이다.

차량의 일반 `VEHICLE` 토큰으로 복구하면 개인 식별 정보 없이 재인증 필요 상태를 받는다. 실제 이용 식별 정보와 시작 시각은 claim으로 받은 `SESSION` 토큰으로 조회한다. 요청에는 [JetBrains `@no-log`](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html#view_request_history)를 붙여 요청 이력 저장을 막는다. 토큰은 응답 처리 스크립트의 세션 변수로 다음 요청에 전달하며 값 자체를 로그로 출력하지 않는다.

이 예제는 이용을 ACTIVE 상태로 남긴다. 종료·정리와 개인 보고서/PDF는 아래 코드와 전체 MySQL 통합 테스트에서 별도로 다룬다.

| 기능 | 구현 위치 |
| --- | --- |
| 예약·차량 인증·QR·직접 로그인·복구 | [예약 API](src/main/java/pleos/nextkey/core/ReservationController.java) · [인증 API](src/main/java/pleos/nextkey/core/VehicleAuthController.java) |
| 개인 설정·제보·사진·동의·이벤트 | [기록 API](src/main/java/pleos/nextkey/records/RecordApi.java) · [차량 이벤트 API](src/main/java/pleos/nextkey/records/VehicleEventController.java) |
| 종료·재전송·차내 정리 | [종료 API](src/main/java/pleos/nextkey/lifecycle/EndController.java) |
| 연장·요금 동의·업체 승인·교체 | [계약 API](src/main/java/pleos/nextkey/lifecycle/ContractController.java) |
| 본인 이용 내역·보고서·PDF | [개인 보고서 API](src/main/java/pleos/nextkey/lifecycle/ReportController.java) |

인증 정보는 HTTP Authorization 헤더로 전달한다. DB에는 로그인 비밀번호의 BCrypt 해시와 토큰·QR 비밀값의 해시를 저장한다. 실사용 시 앱과 서버·DB 사이의 암호화 및 인증서 검증, 장치 자격 발급, DB와 백업의 접근 제어는 배포 환경에 구성해야 한다. 요청 본문·바인딩 값·쿼리 원문을 액세스 로그로 남기는 설정은 사용하지 않는다.

## 연동과 운영 결정사항

- 개발 프로필은 MySQL을 예약 원장으로 사용한다. 운영 기본값은 외부 원장이며 `ReservationSource`에 업체 검증·변경 결과를 연결해야 한다. MySQL이 실제 원장인 배포에서는 `nextkey.reservations.source=LOCAL`을 명시한다. 운영 프로필은 시연 계정이 들어 있는 스키마로 기동하면 중단된다.
- `IdentityFactor`와 `RentalOffice`가 추가 본인 확인과 업체의 요금·승인·반납 업무 경계다. 운영 인증 공급자, 요금 산식, 결제·환불, 업체 연락처, 보관·삭제 기간은 확정되지 않았다. 금액 안내·이용자 동의·업체 승인은 각각 별도로 보관한다.
- 차량 SDK 읽기와 실제 적용, 순정 내비 호출, 운전 중 조작 제한, 시동 후 복구, 안전한 로컬 저장 및 캐시 삭제는 차량 앱에서 수행한다. 서버는 차량이 보고한 출처·시각·검증 수준을 저장한다. 개인 보고서는 본인 인증 뒤 파일로 받으며 공유는 휴대폰에서 선택한다.
- 자동 전면 표시·실차 주행 승인·미러 및 핸들 제어는 플랫폼·제조사 확인 사항이다. 차량별 지원 항목은 차량별로 등록하고, 시트는 지원되는 기존 메모리 선택만 전달한다. 음악·지도·Bluetooth 인증을 별도로 구현하지 않는다.
- PDF에는 한국어 글리프를 포함하는 임베딩 가능한 TTF 글꼴이 필요하다. Windows 기본 경로 이외의 서버는 `NEXTKEY_PDF_FONT`를 설정한다. 글꼴 사용 권한도 배포 전 확인한다.
