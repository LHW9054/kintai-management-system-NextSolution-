<img src="docs/banner.png" width="100%" alt="勤怠管理システム">

# 勤怠管理システム

<img src="https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA"> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"> <img src="https://img.shields.io/badge/JavaScript-C9A400?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript">

[日本語](#日本語) | [한국어](#한국어)

## 日本語

Excel で管理していた勤怠を Web に置き換える、という想定で作った勤怠管理システムです。会社名や社員はすべて架空のものです。

| | |
|---|---|
| **練習した技術** | REST API、JPA、権限ごとのアクセス制御、時間の集計 |
| **期間** | 2026.07 〜 2026.09 ／ 2026.11 権限チェックを追加 |
| **人数** | 1名（社内の個人開発課題） |
| **技術** | Java 17, Spring Boot, Spring Data JPA, MySQL, HTML / CSS / JavaScript |

### 🙋 担当したこと

- 出勤・退勤・休憩の打刻
- 勤務・残業・深夜時間と遅刻の集計、月別カレンダー
- 休暇申請・勤務修正申請と承認
- 部下の勤怠確認、ユーザー・部署管理、操作ログ

### 💡 ポイント

- 一般社員・上司・人事・管理者の 4 つの権限で使える機能を分けています
- 画面だけでなく API 側でも権限を確認し、一般社員は自分のデータだけを扱えます
- 時刻を固定できる設定を用意し、月末などの動作を確認しやすくしました

### 🖼️ 画面

| 打刻 | 勤務カレンダー |
|---|---|
| ![打刻](docs/main.png) | ![勤務カレンダー](docs/summary.png) |

| 休暇申請 | 部下の勤怠 |
|---|---|
| ![休暇申請](docs/leave.png) | ![部下の勤怠](docs/team-status.png) |


### 🚀 動かし方

```bash
mysql -u root -p < sql/reset_and_dummy_data.sql
DB_PASSWORD=<password> APP_TIME_FIXED_ENABLED=true ./mvnw spring-boot:run
```

http://localhost:8080/login.html

| ID | PW |
|---|---|
| `e001` | `Employee123!` |
| `m001` | `Manager123!` |
| `hr001` | `HR123456!` |
| `admin` | `Admin123!` |

アカウントはダミーデータ用です。SQL は `kintai_db` のテーブルを作り直すので、既存のデータがある場合は注意してください。

---

## 한국어

엑셀로 관리하던 근태를 웹으로 바꾼다는 가정으로 만든 근태 관리 시스템입니다. 회사와 직원은 모두 가상입니다.

| | |
|---|---|
| **연습한 기술** | REST API, JPA, 권한별 접근 제어, 시간 집계 |
| **기간** | 2026.07 ~ 2026.09 / 2026.11 권한 검사 추가 |
| **인원** | 1명 (사내 개인 개발 과제) |
| **기술** | Java 17, Spring Boot, Spring Data JPA, MySQL, HTML / CSS / JavaScript |

### 🙋 담당한 부분

- 출근·퇴근·휴식 기록
- 근무·잔업·심야 시간과 지각 집계, 월별 달력
- 휴가 신청·근무 수정 신청과 승인
- 부하 직원 근태 확인, 사용자·부서 관리, 작업 로그

### 💡 포인트

- 일반사원·상사·인사·관리자 4가지 권한으로 기능을 나눴습니다
- 화면뿐 아니라 API에서도 권한을 확인해 일반사원은 본인 데이터만 다룰 수 있습니다
- 시각을 고정하는 설정을 두어 월말 같은 상황을 쉽게 확인할 수 있습니다

### 🖼️ 화면

| 출퇴근 기록 | 근무 달력 |
|---|---|
| ![출퇴근 기록](docs/main.png) | ![근무 달력](docs/summary.png) |

| 휴가 신청 | 부하 직원 근태 |
|---|---|
| ![휴가 신청](docs/leave.png) | ![부하 직원 근태](docs/team-status.png) |


### 🚀 실행 방법

```bash
mysql -u root -p < sql/reset_and_dummy_data.sql
DB_PASSWORD=<password> APP_TIME_FIXED_ENABLED=true ./mvnw spring-boot:run
```

http://localhost:8080/login.html

| ID | PW |
|---|---|
| `e001` | `Employee123!` |
| `m001` | `Manager123!` |
| `hr001` | `HR123456!` |
| `admin` | `Admin123!` |

계정은 더미 데이터용입니다. SQL은 `kintai_db` 테이블을 새로 만들기 때문에 기존 데이터가 있으면 주의하세요.
