---
updated: 2026-12-16
source: "G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\AUTOMATION_OVERVIEW.md"
tags:
  - 블로그
  - 자동화
---

# 🤖 전체 자동화 시스템 종합 현황 (`AUTOMATION_OVERVIEW.md`)

> **기준 일시**: 2026-12-12 (KST / `Asia/Seoul`)  
> **범위**: Antigravity 예약 자동화(**핵심 LLM 작업만 유지**) · Windows 작업 스케줄러(**Python 직결 2건 활성화 — 쿼터 0**) · 제미나이 태스크(**유튜브 트렌드 발굴 이관**) · Windows 시작 프로그램 상주 데몬(2건)

---

## 1. 🧭 전체 파이프라인 및 24시간 스케줄 한눈에 보기

```mermaid
flowchart LR
    subgraph NEWS["📰 뉴스 → 블로그 자동 발행 파이프라인 (신규)"]
        direction TB
        S1["구글 시트<br/>일일_뉴스_기록"] -->|"07:30 미사용 기사 필터"| A1["일일 뉴스 블로그 초안 자동 생성<br/>4개 주제별 원고 + 이미지 4장"]
        A1 -->|"초안 저장 + 사용완료 마킹"| S2["구글 시트<br/>블로그_초안"]
        S2 -->|"08:00 / 10:00 / 12:00 / 14:00<br/>2시간 간격 1편씩"| A2["일일 네이버 블로그<br/>2시간 간격 자동 발행"]
        A2 -->|"이슈 하위 카테고리 매핑<br/>+ AI 활용 체크"| NB["네이버 블로그 발행<br/>주식 / 코인 / AI 개발 / 자동화"]
        NB -->|"I열 발행완료 + K열 URL 기록"| S2
        NB -->|"매주 월 06:30<br/>blog.stat + A/B 순위조사"| A3["주간 네이버 블로그<br/>성과·순위 분석 & 수정 제안"]
        A3 -->|"L~O열 조회수 + 키워드_순위_비교<br/>+ 주간_전략_승인(대기 등록)"| S2
        S2 -->|"사용자가 F열 드롭다운<br/>'승인' 체크한 항목만"| A4["sync_approved_feedback.py<br/>→ WEEKLY_SEO_FEEDBACK.md"]
        A4 -->|"매일 07:30 자동 반영"| A1
    end

    subgraph NOTION["📚 Notion 지식화 파이프라인 (운영 중)"]
        direction TB
        YTK["구글 시트<br/>유튜브_키워드_설정"] -->|"매일 05:30<br/>고정4대+직접추가+AI확장"| YTC["일일 유튜브 트렌드 발굴<br/>하루 최대 3편 선별"]
        YTC -->|"상태=수집됨 투입"| N1["Notion Resources DB<br/>신규 유튜브 링크"]
        N1 -->|"00/06/12/18시"| B1["Notion YouTube 6h Summarizer<br/>중복제거 + 요약 + 소크라테스 질문"]
        N2["Notion Resources DB<br/>상태=조사 항목"] -->|"매시간 정각"| B3["Notion Resources Auto Research<br/>웹 심층 조사 → 보고서 추가"]
        B1 -->|"정리완료 → 사용자 검토"| H2(("👤 주 1회 분류<br/>보관 / 조사"))
        B3 -->|"정리완료 → 사용자 검토"| H2
        H2 -->|"상태=보관"| B2["Notion Knowledge Sync<br/>03/09/15/21시"]
        B2 -->|"카테고리별 .md 저장<br/>+ AI지식화=true"| SK["로컬 스킬<br/>notion-resources-knowledge"]
    end
```

---

## 2. 📅 전체 자동화 목록 요약표

| 구분 | 자동화 이름 (ID) | 실행 스케줄 (`Asia/Seoul`) | 현재 상태 | 핵심 역할 |
| :--- | :--- | :--- | :---: | :--- |
| **블로그 초안** | **일일 뉴스 블로그 초안 자동 생성**<br/>(`daily-blog-draft-generator`) | 매일 **07:30**<br/>`30 7 * * *` | 🟢 운영 중<br/>*(Antigravity 일원화)* | 미사용 뉴스 조회 + 승인 피드백 반영 → 4개 주제 중 순환 최우선 **1편** 원고 + 이미지 4장 생성 → 시트 기록 & 기사 `사용 완료` 마킹 |
| **블로그 발행** | **일일 네이버 블로그 1일 1포스팅 자동 발행**<br/>(`DailyNaverBlogPublisher`) | 매일 **08:17**<br/>Windows 작업 스케줄러 | 🔵 Windows 직결<br/>*(Antigravity 쿼터 0)* | `run_daily_publisher.ps1` → `publish_personal.py --limit 1 --max-per-day 1`로 하루 1편 안전 발행 및 시트 상태·URL 기록 *(Antigravity 대시보드에서 OFF 권장)* |
| **일일 모니터링** | **일일 네이버 블로그 상태 이슈 모니터링**<br/>(`DailyBlogHealthCheck`) | 매일 **21:00**<br/>Windows 작업 스케줄러 | 🔵 Windows 직결<br/>*(Antigravity 쿼터 0)* | `run_daily_health_check.ps1` → `daily_health_check.py --sync-sheet --notify-on-issue` 실행 및 이상 시 Windows 알림 *(Antigravity 대시보드에서 OFF 권장)* |
| **노션→블로그** | **노션 블로그 자동 초안 생성 및 배포**<br/>(`notion-to-blog-publisher`) | 매일 **18:00**<br/>`0 18 * * *` | 🟢 Antigravity 유지 | Notion `Resources` DB `상태=블로그` 세부내용·실사 이미지 로컬 다운로드 → 지정 위치(네이버/티스토리) 맞춤 시트 생성 & 자동 배포 (`AI표기 OFF`) |
| **주간 분석** | **주간 네이버 블로그 성과 분석 및 피드백 반영**<br/>(`weekly-blog-analytics-feedback`) | 매주 **월요일 06:30**<br/>`30 6 * * 1` | 🟢 Antigravity 유지 | 직전 7일 조회수·유입검색어 + A(블로그 API)/B(모바일 통합검색) 순위 비교 → `키워드_순위_비교` 기록 & `주간_전략_승인`에 수정 제안(`대기`) 등록 → 승인 항목만 07:30 초안 반영 |
| **유튜브 발굴** | **일일 유튜브 트렌드 키워드 자동 발굴**<br/>(`youtube-trend-collector`) | 매일 **05:30**<br/>제미나이 태스크 이관 대상 | 🟢 제미나이 태스크<br/>*(Antigravity OFF 권장)* | 제미나이 태스크에서 4대 주제 최신 유용 유튜브 최대 3편 브리핑(PC OFF 가능 · 쿼터 0) |
| **노션 리서치** | **Notion Resources Auto Research**<br/>(`notion-resources-auto-research`) | **매시간 정각**<br/>`0 * * * *` | 🟢 Antigravity 운영 중<br/>*(추후 GAS+Gemini API 1순위)* | Notion `Resources`에서 `상태=조사` 항목을 웹 심층 조사해 원문 아래 보고서 작성 후 `정리완료`로 변경 |
| **노션 유튜브** | **Notion YouTube 6-Hour Summarizer**<br/>(`notion-youtube-summarizer`) | 매일 **00:00, 06:00, 12:00, 18:00**<br/>`0 0,6,12,18 * * *` | 🟢 Antigravity 유지<br/>*(중복 Part B 제거 완료)* | Notion `Resources` 신규 유튜브 중복 검사·자막 요약·소크라테스 질문 추가·`정리완료` 처리 *(보관 동기화 분리)* |
| **노션 지식화** | **Notion Resources Knowledge Sync (Daily 22:00)**<br/>(`notion-knowledge-sync`) | 매일 **22:00**<br/>`0 22 * * *` | 🟢 Antigravity 유지<br/>*(6시간→1일 1회 축소)* | Notion `상태=보관` 항목을 로컬 `notion-resources-knowledge` 스킬(`.md`)로 하루 1회 동기화 및 `AI지식화` 체크 |
| **PC 상주 데몬** | **ASUS AI Supercomputer Bridge**<br/>(`ASUS_AI_Supercomputer.vbs`) | Windows 부팅 시 상주 | 🟢 시작 프로그램 등록 | 원격 AI 브리지 데몬(`ai_bridge_daemon.py`, 포트 `8765`) 실행 |
| **로컬 LLM** | **Ollama**<br/>(`Ollama.lnk`) | Windows 부팅 시 상주 | 🟢 시작 프로그램 등록 | 로컬 LLM 추론 서버 상시 실행 |

> **쿼터 절약 및 중복 정리 완료 (2026-12-12)**: LLM이 불필요한 2건(`DailyNaverBlogPublisher` 매일 08:17, `DailyBlogHealthCheck` 매일 21:00)을 **Windows 작업 스케줄러**로 직결 활성화(쿼터 0)했습니다. `notion-youtube-summarizer`의 중복된 `보관` 동기화(Part B)를 제거하고 `notion-knowledge-sync`를 **매일 22:00 1회**로 축소했습니다. Antigravity 대시보드(`sidecar://dashboard`)에서 `일일 네이버 블로그 1일 1포스팅 자동 발행`, `일일 네이버 블로그 상태 이슈 모니터링`, `일일 유튜브 트렌드 키워드 자동 발굴`(제미나이 태스크 등록 시) 3개를 비활성화하면 중복 실행 없이 깔끔하게 운영됩니다.

---

## 3. 📝 네이버 블로그 자동 발행 상세 스펙 (신규 구축)

### ① 실행 타임라인 (1일 1포스팅 안전 모드)
| 시각 | 작업 | 발행 대상 |
| :---: | :--- | :--- |
| **07:30** | 뉴스 초안 1편 생성 | 4개 주제(`주식`/`코인`/`AI 개발`/`자동화 시스템`) 순환 로테이션 최우선 **1편** + 이미지 4장 생성 *(미발행 2편 이상 누적 시 스킵)* |
| **08:17** | 네이버 1일 1회 자동 발행 (`--limit 1 --max-per-day 1`) | 대기 중인 원고 중 **하루 딱 1편만 발행** *(오늘 이미 1편 발행 완료 시 자동 스킵)* |
| **18:00** | 노션 `상태=블로그` 자동 변환·배포 | 노션 실사 글 1건 시트 생성 *(당일 네이버 미발행 시 즉시 발행, 이미 1편 발행됐으면 시트 대기→익일 08:17 발행)* |
| **21:00** | 일일 상태·이슈 모니터링 | 조회수·제목 색인·키워드 순위·발행 현황 점검 → `'일일_상태_모니터링'` 기록 |

> 신규 미사용 기사가 없는 주제는 건너뛰며, 대기 원고가 모두 소진된 시간대에는 즉시 스킵됩니다.

### ② 핵심 적용 기능 체크리스트
- **연동 구글 시트**: `일일 뉴스·이슈 브리핑 (주식·AI·코인·자동화)` (`1rD2FJStoi687w385LzHT7TsleCodca4JG9s-UfDC1-k`)
  - `일일_뉴스_기록`: 사용된 기사에 `H열=사용 완료`, `I열=사용된 초안`, `J열=사용 일시` 자동 기록 *(재사용 원천 차단)*
  - `블로그_초안`: `J열` 공백 제외 글자수 실시간 자동 수식 + 발행 완료 시 `I열=발행 완료` & **`K열=발행 URL`** 자동 기록
- **네이버 블로그 최적화 발행 엔진 (`personal_blog_publisher`)**:
  - **2026 네이버 V3 로그인 대응**: 첫 실행 시 `nid.naver.com` 직행, **IP보안(`#switchIP`) OFF** 전환, 로그인 상태 유지(`#loginStay`) ON, 공식 서명 Chrome CDP 제어 *(Windows 앱 제어 정책 호환 + 프로필 잠금 자동 정리)*
  - **콘텐츠 구성**: 네이버 홈판 4대 공식 적용 + **고품질 16:9 이미지 4장**을 **`이미지 → 글 → 이미지 → 글`** 순으로 드래그 꼬임 없이 교차 배치
  - **카테고리 자동 매핑**: 블로그 `이슈` 하위 4개 카테고리(`주식`, `코인`, `AI 개발`, `자동화 시스템`) 1:1 자동 선택
  - **AI 활용 표기**: 이미지 속성 툴바 및 발행 설정 드로어의 **`AI 활용`** 항목 자동 체크

### ③ 관련 주요 파일 경로
- 발행 엔진: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\naver_navigator.py`
- 메인 실행기: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\publish_personal.py`
- 초안 생성 자동화 설정: `C:\Users\USER\.gemini\config\sidecars\daily-blog-draft-generator\sidecar.json`
- 2시간 간격 발행 자동화 설정: `C:\Users\USER\.gemini\config\sidecars\daily-naver-blog-publisher\sidecar.json`
- 주간 성과 수집기: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\collect_blog_stats.py`
- A+B 키워드 순위 조사기: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\rank_checker.py`
- 승인 항목 전용 피드백 동기화기: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\sync_approved_feedback.py`
- 주간 피드백 룰셋: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\analytics\WEEKLY_SEO_FEEDBACK.md`
- 주간 분석 자동화 설정: `C:\Users\USER\.gemini\config\sidecars\weekly-blog-analytics-feedback\sidecar.json`

---

## 4. 👤 직접 체크 및 개선 루틴 주기 (Human-in-the-Loop)

> **운영 목표**: 취업 준비(1순위)를 방해하지 않도록 **주간 총 개입 시간 25~30분 이내**로 자동화 품질과 피드백 루프를 유지합니다.  
> **현재 인프라 상태 (2026-12-05 확인)**: `gsheets` / `gdrive` OAuth(`1gmlakd1@gmail.com`) 정상 연결 완료 · Antigravity 예약 자동화 6종 모두 활성화 완료.

### ① 주기별 체크 & 개선 매트릭스

| 주기 | 권장 시점 (소요) | 대상 자동화 | 내가 직접 할 일 (체크 & 개선) | 개선 반영 경로 |
| :--- | :--- | :--- | :--- | :--- |
| **일간**<br/>*(초경량 점검)* | **매일 14:15 이후**<br/>(2분) | `daily-blog-draft-generator`<br/>`daily-naver-blog-publisher` | • `'블로그_초안'`에서 당일 원고가 **`발행 완료` + URL(K열)**까지 기록됐는지 확인<br/>• `'일일_뉴스_기록'`에 미사용 뉴스가 정상 공급 중인지 확인<br/>• 발행 글 1편만 모바일로 열어 **이미지 4장·AI 활용 표기·카테고리** 스팟 체크 | 발행 실패·뉴스 고갈 조기 발견 |
| **주간 ①**<br/>*(블로그 핵심 개선)* | **매주 월요일 07:00 이후**<br/>(10~15분) | `weekly-blog-analytics-feedback`<br/>→ `daily-blog-draft-generator` | • `'주간_분석_리포트'` · `'키워드_순위_비교'`에서 **타겟 vs 실제 유입 갭** 확인<br/>• **`'주간_전략_승인'` F열에서 제안 3~5건 `승인` / `반려` 선택** (+ G열 메모)<br/>• 네이버 검색창에 최근 글 제목 2~3개 검색해 **노출 누락(AI 스팸 필터)** 체크 | 화요일 **07:30**부터 `승인` 규칙만 `WEEKLY_SEO_FEEDBACK.md`에 자동 반영 |
| **주간 ②**<br/>*(노션 지식 큐레이션)* | **매주 일요일 저녁**<br/>(10분) | `youtube-trend-collector`<br/>`notion-youtube-summarizer`<br/>`notion-resources-auto-research`<br/>`notion-knowledge-sync` | • Notion `Resources` DB의 **`정리완료`** 항목 훑기 (소크라테스 질문으로 핵심 흡수)<br/>• AI에게 영구 기억시킬 알짜만 상태를 **`보관`**으로 변경<br/>• 더 파고 싶은 주제는 본문에 질문 1~3줄 적고 상태를 **`조사`**로 변경<br/>• 시트 `'유튜브_키워드_설정'`에서 새 관심 주제 추가 또는 불필요한 **`AI확장`** 키워드 `OFF` 처리 | `보관` → 다음 03/09/15/21시 로컬 스킬 편입<br/>`조사` → 다음 정각 자동 리서치<br/>시트 변경 → 다음 05:30 발굴 즉시 반영 |
| **월간**<br/>*(구조·인프라 점검)* | **매월 첫째 주 일요일**<br/>(20~30분) | 전체 6종 + PC 데몬 2종<br/>(`ASUS_AI_Supercomputer.vbs`, `Ollama`) | • **블로그 패턴 점검**: 고정 템플릿·일 4편 발행 호흡 점검 및 AEO 구조(결론·비교표·FAQ) 보강 검토<br/>• **승인 규칙 정리**: `'주간_전략_승인'`에 누적된 오래되거나 충돌하는 규칙 정리<br/>• **세션·인증 점검**: 네이버 로그인 쿠키 만료·캡차 이력, Google/Notion 인증, 로컬 스킬 폴더 비대화, 로그 에러 확인<br/>• **백로그 판단**: 글 20~30편 누적 & 취업 루틴 안착 시 섹션 5 백로그 재개 결정 | `sidecar.json` 프롬프트 및 파이프라인 업그레이드 |

### ② 요일별 실행 캘린더
- [ ] **월요일 (15분)**: `'주간_전략_승인'` F열 `승인`/`반려` 결정 + 네이버 검색 노출 누락 2~3건 확인 *(※ 2026-12-05 기준 `대기` 5건 첫 검토 필요)*
- [ ] **화~토 (하루 2분)**: 오후 2시 이후 `'블로그_초안'` 발행 완료 여부만 스팟 체크
- [ ] **일요일 (10분)**: Notion `Resources` `정리완료` → **`보관`** / **`조사`** 분류
- [ ] **매월 첫째 주 일요일 (25분)**: 프롬프트 문체·규칙 다이어트 + 네이버/구글/노션 인증·로그·상주 데몬 헬스체크

---

## 5. 🧊 추후 개발 백로그 (보류 / Backlog)

> **기록 일시**: 2026-12-04  
> **현재 상태**: `보류 (On Hold)` — 취업 준비 최우선 진행 및 초기 블로그 발행 루틴 안착 후 착수

### 📌 네이버 블로그 통계·트렌드 연동 고도화 (`blog.stat.naver.com` · Creator Advisor)

| 우선순위 | 항목 | 목표 및 구현 방향 | 비고 / 리스크 |
| :---: | :--- | :--- | :--- |
| **1순위 (선행)** | **키워드·트렌드 발굴 파이프라인** | Creator Advisor(`creator-advisor.naver.com`)의 주제별 인기 유입 검색어 + **네이버 공식 API**(검색광고 API · 블로그 검색 Open API · 데이터랩 API) 조합으로 `월간 검색량 ÷ 발행 문서수(포화도)` 자동 검증 및 글감 후보 선별 | 초기 MVP는 **하이브리드(트렌드 수동 선별 + 공식 API 자동 검증)** 방식 권장 (계정 안전·개발 시간 최소화) |
| **2순위 (후행)** | **내 블로그 성과 트래킹 고도화** | `blog.stat.naver.com` / Creator Advisor 기반 조회수·유입 검색어·체류시간을 수집해 상위 노출 글 리라이팅 및 파생 글 기획으로 피드백 루프 확장 *(기존 `collect_blog_stats.py` 연동·보강)* | 글이 20~30편 이상 축적된 이후 본격 고도화 |

#### 기술적 메모 (착수 시 참고)
- `blog.stat.naver.com`과 `creator-advisor.naver.com`은 **네이버 공식 Open API가 아니며**, 로그인 세션(쿠키)을 전제로 동작하는 웹 대시보드 내부(Private) JSON API임.
- 비공식 내부 엔드포인트는 스키마 변경 및 과도한 호출 시 보안 제재(계정 보호 조치) 위험이 있으므로, **키워드 정량 분석은 공식 API(검색광고·블로그 검색·데이터랩)로 분리**하고 내부 통계 호출은 소량·저빈도로 제한할 것.

#### 재개 트리거 조건
- [ ] 취업 준비 핵심 루틴 안정화 및 12/15 주거 정리 완료
- [ ] 현재 자동 발행 파이프라인을 통해 블로그 글 **20~30편 이상 축적**
- [ ] 1순위(공식 API 기반 키워드 포화도 검증 MVP 스크립트)부터 단계적 개발 착수

---

## 6. 📡 네이버 블로그 지수·검색 알고리즘 최신 이슈 및 운영 체크포인트 (2025 말 ~ 2026)

> **조사 일시**: 2026-12-04  
> **핵심 요약**: ‘사설 지수 등급(최적/준최) + 키워드 반복(VIEW)’ 시대 종료 → **‘AI 신뢰도 기반 통합 랭킹 + AI 브리핑 출처(AEO) + 홈판 개인화 추천 피드’** 체제로 전환

### ① 최신 생태계·알고리즘 이슈 TOP 5

| # | 이슈 | 핵심 내용 | 운영 시사점 |
| :---: | :--- | :--- | :--- |
| **1** | **사설 블로그 지수 툴 붕괴**<br/>*(블덱스 등 중단 사태)* | 2025년 12월 네이버의 RSS 구형 프로토콜(HTTP/1.0) 및 비공식 수집 차단(`426` 에러)으로 블덱스 등 실시간 지수 조회 중단·환불 | ‘최적/준최’는 원래 네이버 비공식 개념. 사설 등급 점수보다 **실제 검색 노출 및 유입 검색어** 모니터링으로 전환 |
| **2** | **개별 문서 단위 통합 랭킹 전환** | VIEW 탭 소멸 후 **스마트블록 + 신뢰도 중심 통합 랭킹 + 신경망 매칭(Next N Search)** 정착 | 계정 등급 독점력 약화. **개별 글의 완성도 + 주제 전문성(C-Rank)** 비중 상승 |
| **3** | **AI 브리핑 확대 & 제로 클릭** | 검색 최상단 AI 요약 확대에 따라 단순 정보·요약 글은 클릭 없이 이탈하는 제로 클릭 심화 | 단순 뉴스 요약 지양. **첫 문단 핵심 결론 · 비교표 · FAQ(AEO)** 구조로 AI 출처 인용 및 클릭 유도 |
| **4** | **LLM 기반 AI 스팸 필터 강화** | 공식 입장: **AI 사용 자체는 제재 대상 아님** (`AI 활용` 표기는 블로그 자율 권장). 단, LLM 평가로 저질 자동 생성물 정밀 필터링 | **위험 패턴**: ① 무검수 대량 자동 발행, ② 동일 템플릿 양산, ③ 환각(팩트 오류), ④ 고유 관점·경험 부재 |
| **5** | **홈판(홈피드)·클립 추천 급부상** | 모바일 홈판이 개인화 추천 피드로 개편되고 숏폼(클립) 연계 유입 비중 확대 | 검색 키워드뿐 아니라 **홈판 클릭률(제목·썸네일)과 체류시간** 중심의 콘텐츠 구성 필수 |

### ② 현재 자동화 파이프라인 운영 체크포인트
- [x] **유지할 강점**: `AI 활용` 자동 표기, 2시간 간격 분산 발행, 테크·금융 4개 핵심 주제(`주식·코인·AI 개발·자동화`) 일관성 유지
- [ ] **초기 계정 과다·기계적 패턴 경계**: 개설 초기 일 4편 고정 템플릿 발행이 LLM 스팸 필터에 걸리지 않도록 문체·구조 변주 및 발행 호흡 점검
- [ ] **단순 뉴스 요약 → AEO 구조 강화**: 초안 프롬프트에 ① 첫 문단 3줄 핵심 결론, ② 핵심 수치/비교표, ③ 투자자·실무자 관점 체크포인트 및 FAQ 2~3개 반영 검토
- [ ] **주간 건강도 점검 루틴**: 사설 지수 사이트 대신 **주 1회 네이버 검색창 제목/키워드 노출 누락 체크** + `Creator Advisor` 유입 검색어 확인
