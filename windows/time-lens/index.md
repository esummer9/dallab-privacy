---
layout: default
title: "PC/MAC 워킹트래커 개인정보 처리방침"
permalink: /windows/time-lens/
---

# PC/MAC 워킹트래커 개인정보 처리방침 (Privacy Policy)

**최종 수정일 / Last Updated**: 2026년 12월 23일 (December 23, 2026)  
**적용 대상 / Applies To**: PC/MAC 워킹트래커 (`working_tracker`) Windows / macOS 데스크톱 앱

---

PC/MAC 워킹트래커(이하 "본 앱")는 사용자의 개인정보와 프라이버시를 최우선으로 생각합니다.  
본 개인정보 처리방침은 본 앱이 사용자 데이터를 어떻게 수집, 저장, 전송 및 보호하는지 투명하게 안내하기 위해 작성되었습니다.

> [!NOTE]  
> **핵심 요약 (Summary)**:  
> 본 앱은 기본적으로 **로컬 우선(Local-first)** 방식으로 동작하며, 모든 상세 사용 기록은 사용자의 PC 로컬 데이터베이스에만 저장됩니다.  
> 사용자가 **`통계 > 모든 사용자`** 조회를 위해 **데이터 제공에 명시적으로 동의한 경우에만** 개인을 식별할 수 없는 익명 일별 요약 통계가 `https://api.dallab.kr`로 전송됩니다.  
> 창 제목(Window Title), 방문 URL, 키보드 입력 내용, 사용자 계정, 호스트명 등 개인 식별 정보는 일체 수집하지 않습니다.

---

## 1. 수집 및 처리하는 정보 항목

### 1.1 로컬 PC 내부에서만 처리하는 항목 (기본 동작)

본 앱은 사용자의 PC 사용 패턴 분석 및 대시보드 시각화를 위해 설정된 주기(기본 60초, 10~300초)마다 다음 정보를 로컬 SQLite 데이터베이스에 기록합니다.

1. **활성 앱 및 추정 활성 시간**
   - 내용: 현재 포커스된 전면 앱의 실행 파일(프로세스) 이름, 입력 유휴 시간 기준 추정 활성 시간(초)
   - 미수집 항목: 창 제목(Window Title), 문서 파일명, 브라우저 URL, 키보드·마우스 입력 내용
2. **시스템 리소스 지표**
   - 내용: 전체 CPU 사용률(%), 물리 메모리 사용률(%), 네트워크 인터페이스 송수신 바이트 합계(가상 어댑터 포함 가능)
3. **앱 환경 설정 및 동의 이력**
   - 내용: 수집 간격, 비활동 판정 기준, 기본 조회 모드, 주 시작 요일, 트레이 숨김 여부, 로그인 시 자동 실행 여부, 데이터 제공 동의/철회 일시, 마지막 제공 시각

> 모든 활성 시간 수치는 표본 기반 **추정치**이며 정밀 계측값이 아닙니다.

### 1.2 선택적 외부 서버 전송 항목 (`모든 사용자` 통계 동의 시)

사용자가 **`통계 > 모든 사용자`** 메뉴에서 **사용자 데이터 제공 동의**를 승인한 경우에만, 마지막 제공 시각 이후 새로 생성된 날짜의 익명 요약 데이터를 `https://api.dallab.kr`로 전송합니다.

- **전송 항목**:
  - 앱에서 무작위로 생성한 익명 식별자(`client_uuid`, UUID v4)
  - 타임존(예: `Asia/Seoul`, `UTC`), OS 종류(`windows` / `macos`), 앱 버전
  - 동의 일시, 해당 날짜(`local_date`), 일별 총 추정 활성 시간(초), 표본 수
  - 일별 상위 사용 앱 목록(프로세스 이름 및 앱별 추정 활성 시간, 최대 30개)
- **전송 보안**: HTTPS 암호화 통신, Bearer 토큰 인증, HMAC-SHA256 요청/응답 무결성 검증(`X-Payload-Hash`) 적용

---

## 2. OS 시스템 API 및 권한 사용 목적

본 앱은 Windows 10/11 및 macOS 데스크톱 환경에서 사용량 측정과 백그라운드 상주에 필요한 최소한의 OS API만 사용합니다.

| 구분 | 사용 API / 기능 | 사용 목적 |
| :--- | :--- | :--- |
| **전면 앱 확인** | Windows `GetForegroundWindow` / `QueryFullProcessImageNameW`<br>macOS `NSWorkspace.frontmostApplication` | 현재 사용 중인 전면 앱의 프로세스 이름만 조회합니다. 창 제목이나 화면 내용은 읽지 않습니다. |
| **입력 유휴 감지** | Windows `GetLastInputInfo`<br>macOS `CGEventSource.secondsSinceLastEventType` | 마지막 입력 이후 경과 시간(초)만 확인해 비활동 상태를 판정합니다. 입력된 키나 클릭 좌표는 수집하지 않습니다. |
| **시스템 자원 조회** | Windows `GetSystemTimes`, `GlobalMemoryStatusEx`, `GetIfTable2`<br>macOS Mach `host_statistics`, BSD `getifaddrs` | 전체 CPU·메모리 사용률 및 네트워크 송수신 바이트 합계를 조회합니다. 통신 패킷 내용은 확인하지 않습니다. |
| **백그라운드 상주** | 시스템 트레이, 창 숨김, 로그인 시 자동 실행 | 창을 닫아도 트레이에서 수집을 유지하며, 사용자가 설정한 경우 로그인 시 자동 시작합니다. |

---

## 3. 데이터의 저장, 보관 및 파기

- **로컬 저장 위치**: OS 표준 앱 데이터 폴더 내 SQLite 데이터베이스(`usage_tracker.db`)에 저장됩니다.
- **로컬 자동 정리**: 조회 성능과 디스크 효율을 위해 **30일이 지난 원본 표본(`usage_samples`)은 자동 정리**되며, 요약 집계 테이블(시간별·일별·앱별)만 로컬에 유지됩니다.
- **로컬 파기**: 앱을 제거하거나 로컬 데이터베이스 파일을 삭제하면 저장된 모든 기록이 즉시 파기됩니다.
- **서버 보관**: 동의 후 전송된 익명 일별 통계는 타임존별 전체 사용자 평균 통계 산출 목적으로만 `api.dallab.kr` 서버에 보관됩니다.

---

## 4. 제3자 제공 및 외부 추적기

- 본 앱은 사용자의 어떠한 개인정보나 사용 기록도 **제3자에게 판매, 대여, 공유 또는 제공하지 않습니다**.
- 본 앱에는 광고(Ad), 서드파티 사용자 추적기(Tracker), 외부 분석 SDK(Google Analytics 등)가 일체 포함되어 있지 않습니다.

---

## 5. 사용자의 권리 및 관리 방법

사용자는 언제든지 본인의 데이터에 대해 다음과 같은 권리를 가집니다.

- **동의 거부 및 철회**: 데이터 제공에 동의하지 않아도 **`대시보드`**와 **`통계 > 나`** 기능을 제한 없이 사용할 수 있습니다. 동의한 이후에도 **`통계 > 모든 사용자`** 상단의 **`동의철회`** 버튼을 눌러 언제든지 즉시 철회할 수 있으며, 철회 일시가 기록되고 추가 전송이 중단됩니다.
- **데이터 내보내기/가져오기**: `설정` 화면에서 선택한 날짜의 기록을 CSV 파일로 내보내거나 기존 CSV 기록을 가져올 수 있습니다.
- **수집 일시중지 및 완전 종료**: 대시보드 또는 시스템 트레이 메뉴에서 언제든지 수집을 일시중지하거나 앱을 완전히 종료할 수 있습니다.

---

## 6. 개인정보 처리방침의 변경

본 개인정보 처리방침은 법령 또는 앱 기능 변경에 따라 개정될 수 있습니다. 중요한 변경 사항이 발생할 경우 프로젝트 저장소 및 개인정보 처리방침 페이지를 통해 공지합니다.

---

## 7. 문의처 (Contact Us)

본 개인정보 처리방침 또는 앱 사용과 관련하여 질문이나 의견이 있으신 경우 아래로 문의해 주시기 바랍니다.

- **프로젝트 저장소 (GitHub)**: [windowsPC-usage Issues](https://github.com/dallab-studio/windowsPC-usage/issues)
- **문의 이메일**: `smartup.kr@gmail.com`

---
---

# Privacy Policy (English Version)

**Last Updated**: December 23, 2026  
**Application Name**: Working Tracker (`working_tracker`, PC/MAC Working Tracker)

Working Tracker ("the App") values and respects your privacy. This Privacy Policy explains how your information is handled, stored, transmitted, and protected when you use our Windows and macOS desktop application.

> [!NOTE]  
> **Summary**:  
> The App is **local-first** by default—all detailed usage records are stored only in a local SQLite database on your device.  
> Anonymized daily summary statistics are transmitted to `https://api.dallab.kr` **only if you explicitly consent** to data sharing in **Stats > All Users**.  
> We never collect window titles, visited URLs, keystrokes, account names, hostnames, or other personally identifiable information.

### 1. Data Collection and Usage

#### Local Processing (Default)
- **Active App & Estimated Active Time**: Foreground process name and idle-based estimated active seconds (sample-based estimate). Window titles, file names, URLs, and input contents are never collected.
- **System Metrics**: Overall CPU %, physical memory %, and total network Rx/Tx bytes (may include virtual adapters).
- **Preferences & Consent Records**: Collection interval, idle threshold, default dashboard range, week start day, tray/autostart settings, consent/revocation timestamps, and last upload timestamp.

#### Optional Server Telemetry (Only After Explicit Consent)
When you approve **Data Sharing Consent** to view **Stats > All Users**, the App uploads anonymized daily summaries for dates with new samples since your last upload to `https://api.dallab.kr`:
- Randomly generated anonymous `client_uuid` (UUID v4)
- Timezone, OS type (`windows` / `macos`), app version, consent timestamp
- Local date, total estimated active seconds, sample count, and top foreground process names with estimated active seconds (up to 30 apps)
- Secured via HTTPS, Bearer token authentication, and HMAC-SHA256 payload integrity verification (`X-Payload-Hash`).

### 2. OS APIs and Permissions

- **Foreground Process Detection**: Reads only the executable/app name of the active foreground window.
- **Idle Time Detection**: Reads only elapsed seconds since the last input event to determine idle status.
- **System Resource Metrics**: Reads aggregate CPU, memory, and network byte counters without inspecting packet contents.
- **Desktop Integration**: System tray presence, hide-on-close, and optional launch-at-startup controlled by the user.

### 3. Data Storage, Retention & Deletion

- All detailed records are stored locally in `usage_tracker.db` inside the OS application support directory.
- Raw samples older than **30 days** are automatically pruned locally while compact summary tables remain available.
- You can export/import CSV files or delete the local database at any time.

### 4. Consent Revocation & User Rights

- You can use **Dashboard** and **Stats > Me** without consenting to data sharing.
- After consenting, you can click **Revoke** in **Stats > All Users** at any time to record your revocation timestamp, immediately stop further uploads, and return to personal-only mode.
- **No Third-Party Sharing / No Trackers**: We do not sell, rent, or share data with third parties, and the App contains no ads or third-party analytics SDKs.

### 5. Contact Information

For inquiries, bug reports, or privacy concerns regarding Working Tracker, please contact:
- **GitHub Issues**: [windowsPC-usage Repository](https://github.com/dallab-studio/windowsPC-usage/issues)
- **Email**: `smartup.kr@gmail.com`
