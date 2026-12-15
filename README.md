<!-- 로고 자리. 파일을 추가한 뒤 아래 img가 표시되도록 주석을 해제합니다.
<p align="center">
  <img src="docs/assets/nextkey-logo.png" alt="NEXTKEY 로고" width="128">
</p>
-->

<h1 align="center">NEXTKEY</h1>

<p align="center">
  <strong>Pleos 차량 앱의 렌터카 인수·이용·반납을 관리하는 백엔드</strong><br>
  <a href="https://appdevchallenge.auto-hmg.io/">2026 현대자동차그룹 차량용 앱 개발 공모전 참가작</a><br>
  <em>Code your App into Pleos App Market</em>
</p>

**담당** API 설계·구현 · 인증·권한 · MySQL 스키마 · 통합 테스트 · GCP 개발 배포

| MySQL 회귀 테스트 | DB 마이그레이션 | 실행 JAR |
| :---: | :---: | :---: |
| **135개 통과** | **Flyway V1~V9** | **개발·운영 프로필 검증** |

[서비스 화면](#서비스-화면) · [기술 스택](#기술-스택) · [공모전 환경](#공모전-환경) · [핵심 설계](#핵심-설계) · [실행과 검증](#실행과-검증)

## 서비스 화면

<img width="1165" height="656" alt="image" src="https://github.com/user-attachments/assets/4b07b6a6-6b5e-4e34-8a57-244eb777e3aa" />
<!-- 화면 파일을 추가한 뒤 위 빈 셀에 순서대로 삽입합니다.
![인수·인증 화면](docs/assets/screen-pickup.png)
![이용 중·반납 안내 화면](docs/assets/screen-active.png)
![이용 종료·차내 정리 화면](docs/assets/screen-return.png)
-->

## 서비스 구성

```mermaid
flowchart LR
    A["Pleos 차량 앱"] --> B["Spring Boot REST API"]
    C["HTTP Client<br/>휴대폰 요청 재현"] --> B
    B --> D[("MySQL · InnoDB")]
    B --> E["본인 이용 보고서 PDF"]

    classDef api fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
    class B api
    class D storage
```

## 기술 스택

<p>
  <img alt="Java 17" src="https://img.shields.io/badge/Java-17-B54C12?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white">
  <img alt="Spring Boot 4.1.2" src="https://img.shields.io/badge/Spring_Boot-4.1.2-2E7137?style=for-the-badge&amp;logo=springboot&amp;logoColor=white">
  <img alt="Spring Security" src="https://img.shields.io/badge/Spring_Security-2E7137?style=for-the-badge&amp;logo=springsecurity&amp;logoColor=white">
  <img alt="Gradle 9.8.2" src="https://img.shields.io/badge/Gradle-9.8.2-02303A?style=for-the-badge&amp;logo=gradle&amp;logoColor=white">
</p>
<p>
  <img alt="MySQL 8" src="https://img.shields.io/badge/MySQL-8-17567A?style=for-the-badge&amp;logo=mysql&amp;logoColor=white">
  <img alt="Spring JDBC" src="https://img.shields.io/badge/Spring_JDBC-2E7137?style=for-the-badge&amp;logo=spring&amp;logoColor=white">
  <img alt="Flyway" src="https://img.shields.io/badge/Flyway-V1~V9-AD1A22?style=for-the-badge&amp;logo=flyway&amp;logoColor=white">
  <img alt="Apache PDFBox 3.0.5" src="https://img.shields.io/badge/PDFBox-3.0.5-9A293F?style=for-the-badge&amp;logo=apache&amp;logoColor=white">
</p>
<p>
  <img alt="JUnit 6" src="https://img.shields.io/badge/JUnit-6-21644D?style=for-the-badge&amp;logo=junit5&amp;logoColor=white">
  <img alt="Docker Compose" src="https://img.shields.io/badge/Docker_Compose-166697?style=for-the-badge&amp;logo=docker&amp;logoColor=white">
  <img alt="Google Cloud: Cloud Run and Cloud SQL" src="https://img.shields.io/badge/Google_Cloud-Cloud_Run_%2B_Cloud_SQL-275ABB?style=for-the-badge&amp;logo=googlecloud&amp;logoColor=white">
</p>

## 이용 흐름

```mermaid
flowchart TD
    A["QR 또는 직접 로그인 · 추가 본인 확인"] --> B["ACTIVE · 이용 시작"]
    B --> C["END_PENDING · 종료값 고정"]
    C --> D["ENDED · 서버 종료 확인"]
    D --> E["미전송 기록 확인 → 차내 정리"]
    D --> F["본인 보고서 생성"]
    D --> G["업체 계약상 반납 확인"]
```

차량 앱이 재실행돼도 재인증으로 **같은 세션과 시작값**을 복구한다. 이용 종료, 차내 정리, 보고서, 계약상 반납은 각각 상태를 가진다.

## 공모전 환경

| 공모전 제공 도구 | NEXTKEY 백엔드와 연결한 범위 |
| --- | --- |
| Pleos Connect 에뮬레이터 | APK 시연용 가상 차량·고객·예약과 개발 서버 준비. 차량 앱의 직접 인증, 세션 복구, 반납 안내·제보 조회 연동 확인 |
| Pleos Playground · Vehicle SDK | 차량 앱의 계측값을 받을 스냅샷·이벤트 API 설계. 서버 시연 값은 `DEV_SIMULATOR`로 표시 |
| Pleos Playground · NaviHelper SDK | 차량 앱이 순정 내비에 전달할 목적지·반납 좌표와 유효 상태 제공. 내비 호출은 차량 앱에서 담당 |

[공모전 개발 범위 안내](https://appdevchallenge.auto-hmg.io/notice/c0a1a000-2026-4923-8000-000000000008) · [Pleos Playground](https://developers.pleos.ai/playground/discover/resources)

## 핵심 설계

| 해결한 문제 | 백엔드에서 적용한 방식 | 코드·검증 |
| --- | --- | --- |
| 같은 예약의 인증이 동시에 완료됨 | 트랜잭션에서 예약·세션을 다시 확인. 행 잠금과 고유 제약으로 이용을 한 건만 생성 | [인증 처리](src/main/java/pleos/nextkey/core/ChallengeService.java) · [DB 제약](src/main/resources/db/migration/V1__core.sql) |
| 예약 생성과 연장 승인이 겹침 | 고객·차량 행을 같은 순서로 잠근 뒤 확정 시간 충돌을 재검사 | [동시성 테스트](src/test/java/pleos/nextkey/lifecycle/BookingRaceTests.java) |
| 종료 응답이 유실됨 | 요청 ID·본문 해시로 종료 재전송 처리. 저장한 종료값을 반환하고 미전송 이벤트 수신 후 정리 확인 | [종료 처리](src/main/java/pleos/nextkey/lifecycle/EndController.java) · [HTTP 테스트](src/test/java/pleos/nextkey/MysqlFlowTests.java) |
| 보고서 생성이 늦어짐 | `REPEATABLE READ`로 집계하고 저장 시점에만 잠금. 최신 결과를 보호하고 차내 정리는 독립 진행 | [보고서 집계](src/main/java/pleos/nextkey/lifecycle/PersonalReports.java) · [지연 재현 테스트](src/test/java/pleos/nextkey/lifecycle/ReportPublicationTests.java) |

**접근 권한** 고객·업체·차량·이용 세션 자격을 분리한다. 개인 경로·보고서는 본인만 조회하며 운영 프로필에서는 개발 자격을 차단한다. [보안 설정](src/main/java/pleos/nextkey/core/SecurityConfig.java)

[예약·인증 API](docs/core.md) · [차량 기록·설정·제보 API](docs/records.md) · [종료·연장·교체·보고서 API](docs/lifecycle.md)

## 실행과 검증

| 일자 | 확인한 내용 |
| --- | --- |
| 2026-12-08 | MySQL 8.0.41에서 **31개 스위트·135개 테스트 통과**. 실패·오류·건너뜀 0건. 실행 JAR의 이용 복구와 운영 프로필의 개발 스키마·자격 차단 확인 |
| 2026-12-01 | 임시 MySQL과 실행 JAR에서 로컬 예제 12개 요청을 두 차례 재생. 같은 세션 ID와 시작값 유지 확인 |
| 2026-11-24 | Cloud Run 서비스 삭제, Cloud SQL 중지, 프로젝트 결제 연결 해제로 개발 배포 종료 |

[HTTP 요청 예제](http/nextkey.http) · [테스트 안내](scripts/README.md) · [요구사항별 검증 범위](docs/coverage.md)

<details>
<summary><strong>로컬 MySQL 회귀 테스트</strong></summary>

Windows에서 JDK 17과 MySQL Server 8.0 바이너리를 준비한 뒤 실행한다. 스크립트는 별도 임시 DB를 만들고 검증 후 정리한다.

```powershell
.\scripts\test-mysql.ps1 -JavaHome 'C:\Program Files\Java\jdk-17'
```

</details>

<details>
<summary><strong>개발 서버 실행 및 첫 API 호출</strong></summary>

JDK 17과 Docker Compose가 필요하다. 아래 설정은 같은 PowerShell 창에서 진행한다. [환경변수 예시](.env.example)

```powershell
$env:JAVA_HOME = 'C:\Program Files\Java\jdk-17'
$env:SPRING_PROFILES_ACTIVE = 'dev'
$env:NEXTKEY_DB_URL = 'jdbc:mysql://127.0.0.1:3307/nextkey?connectionTimeZone=UTC&forceConnectionTimeZoneToSession=true'
$env:NEXTKEY_DB_USER = 'nextkey_app'
$env:NEXTKEY_DB_PASSWORD = [Net.NetworkCredential]::new('', (Read-Host 'MySQL 앱 비밀번호' -AsSecureString)).Password
$env:NEXTKEY_MYSQL_ROOT_PASSWORD = [Net.NetworkCredential]::new('', (Read-Host 'MySQL root 비밀번호' -AsSecureString)).Password
$env:NEXTKEY_DEV_PASSWORD = [Net.NetworkCredential]::new('', (Read-Host '시연 비밀번호 (12자 이상, UTF-8 72바이트 이하)' -AsSecureString)).Password
$env:NEXTKEY_DEV_OTP = [Net.NetworkCredential]::new('', (Read-Host '시연 OTP (6~12자리 숫자)' -AsSecureString)).Password

docker compose up -d mysql
docker compose logs --tail 15 mysql
```

1. MySQL 준비가 끝나면 `.\gradlew.bat bootRun`을 실행한다. 첫 기동 시 Flyway가 스키마를 만든다.
2. 환경변수를 상속한 IntelliJ에서 HTTP 요청 파일을 순서대로 실행한다. 기본 주소는 `http://127.0.0.1:8080/api`, 시연 계정은 `demo-customer`와 `demo-car`, 예약 ID는 `demo-reservation`이다. [HTTP 요청 예제](http/nextkey.http)

설치된 MySQL을 쓰는 경우 전용 빈 스키마의 연결값을 지정해 실행한다. IntelliJ에서 서버를 띄울 때는 JDK 17과 같은 환경변수를 설정한다. [IntelliJ 실행 구성](.run/NEXTKEY%20dev.run.xml)

</details>
