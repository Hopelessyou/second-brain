---
notion_id: "41547586-31db-81ff-9cae-db2ab8c8ce59"
title: "AI 에이전트 만들기 1단계 | Codex·Claude·Gemini를 하나의 환경에서 쓰는 법"
type: "영상"
status: "보관"
areas:
  - "시스템/자동화"
  - "학습/자기계발"
  - "커리어/직무"
tags:
  - "AI"
  - "AI에이전트"
  - "Antigravity"
  - "ClaudeCode"
  - "Codex"
  - "하네스엔지니어링"
url: "https://youtube.com/watch?v=bSpwsDM5pqo"
importance: "A (70~79)"
quality_score: 77
quality_axes: "근거18/재현21/밀도19/지속19"
urgency: "🔥 즉시적용"
quality_reason: "agy·claude·codex 3대 CLI 통합 설치·OAuth·무승인 실행 플래그 및 도구 자가개발 하네스 입문 가이드"
synced_at: "2026-12-16"
---

# AI 에이전트 만들기 1단계 | Codex·Claude·Gemini를 하나의 환경에서 쓰는 법

> ⭐ **정보 품질 평가**: 77점 · A (70~79) · 🔥 즉시적용 (근거18/재현21/밀도19/지속19) — agy·claude·codex 3대 CLI 통합 설치·OAuth·무승인 실행 플래그 및 도구 자가개발 하네스 입문 가이드

- **원본**: https://youtube.com/watch?v=bSpwsDM5pqo

---

## 📌 핵심 요약 (Executive Summary)

- **핵심 명제**: AI를 단순 '채팅창 질문/답변 도구'로 쓰는 수준을 넘어 내 업무를 대신 수행하는 **'AI 동료(에이전트)'**로 만들려면, ① 인간은 **목표(Goal)와 기준(Track/Rule)**만 제시하는 지시자 포지션에 서고, ② 에이전트가 환각(Hallucination) 없이 일관된 결과를 내도록 **결정론적 프로그램(도구/UI 시스템)을 스스로 개발해 사용하게 만드는 하네스(Harness) 엔지니어링**이 필수적이다.
- **모델 독립적(Model-Agnostic) 통합 워크스페이스**: OpenAI의 **Codex CLI**, Anthropic의 **Claude Code**, Google의 **Antigravity(`agy` CLI)** 및 중국 오픈소스 모델(Kimi 등)의 성능 순위는 매달 뒤바뀐다. 따라서 특정 모델에 종속되지 않고 **하나의 로컬 워크스페이스에서 3대 CLI 에이전트를 동시에 띄워 동일한 기준과 슬래시(`/`) 명령어로 부리는 환경**을 구축해야 한다.
- **무승인 자율 실행(Autonomous Bypass Mode)**: 에이전트에게 작업을 지시할 때마다 매번 권한 승인(Allow/Submit)을 눌러주느라 사람이 컴퓨터 앞에 묶여 있는 병목을 제거하기 위해, 백업된 작업 환경에서 **무승인 실행 플래그(`--dangerously-skip-permissions`, `--dangerously-bypass-approvals-and-sandbox`)**를 활용해 에이전트가 끝까지 자율 완주하게 만든다.

---

## 🔍 핵심 내용 및 타임라인/기법 심층 분석

### 1. 3대 코딩 에이전트 CLI 통합 비교 및 실행 체계

| 구분 | Google Antigravity (`agy`) | Anthropic Claude Code (`claude`) | OpenAI Codex CLI (`codex`) |
| :--- | :--- | :--- | :--- |
| **초기 진입 비용** | **무료 티어 넉넉함** (입문용 최적, Flash 모델 초고속 응답) | 유료 구독 필수 (Pro $17~20 / Max 플랜) | 유료 구독 필수 (ChatGPT Plus/Pro 연동) |
| **실행 명령어** | `agy` | `claude` | `codex` |
| **인증 방식** | `Google OAuth` (1번 선택 후 브라우저 인증 코드 복사) | `Subscription (Claude Account)` (1번 선택 후 로그인) | `Sign in with ChatGPT` (브라우저 연동 로그인) |
| **무승인 자율 실행 플래그** | `agy --dangerously-skip-permissions` | `claude --dangerously-skip-permissions` | `codex --dangerously-bypass-approvals-and-sandbox` |

### 2. 타임라인별 핵심 아키텍처 및 에이전틱 엔지니어링 원리

- **00:00 ~ 05:00 | 인간의 역할 전환과 환각(Hallucination) 통제 원리**
  - **경주마와 트랙의 비유**: 인간은 경주마(에이전트)가 이탈하지 않도록 **트랙(가이드라인/하네스)과 결승선(목표 결과물)**만 설계하고 팔짱을 끼고 감독하는 포지션이어야 생산성이 극대화됨.
  - **왜 에이전트에게 '도구(프로그램)'를 개발시켜야 하는가?**: LLM에게 매번 추론으로만 일하게 하면 사람처럼 착각(환각)을 일으킨다. 반면 에이전트에게 **"네가 사용할 알고리즘 기반 프로그램(스크립트 및 검수용 웹 UI)을 먼저 코딩해서 만들고, 그 도구를 실행해서 결과를 내라"**고 지시하면 기계의 정확성과 AI의 유연성이 결합되어 환각이 사라진다.
- **05:01 ~ 12:39 | 특정 모델에 종속되지 않는 하네스(Harness) 구축**
  - Codex, Claude, Gemini, Kimi 등 SOTA 모델의 왕좌는 수시로 바뀌므로, 어떤 엔진을 끼워 넣더라도 일정 수준 이상의 산출물이 나오도록 **독립된 워크스페이스와 표준 작업 지침**을 구축하는 3단계 로드맵(1단계: 통합 환경 및 CLI 구축 → 2단계: 에이전틱/하네스 엔지니어링 → 3단계: 실무 도구 개발) 제시.
- **12:40 ~ 27:19 | Google Antigravity 기반 부트스트래핑(Bootstrapping)**
  - 복잡한 Node.js나 터미널 명령어를 사람이 직접 칠 필요 없이, 무료 쿼터가 넉넉한 **Antigravity 데스크톱 앱**을 먼저 설치한 뒤 대화창에서 에이전트에게 직접 환경 구축을 명령하는 메타 활용법 시연.
  - 코드만 보면 블랙박스처럼 이해하기 어려우므로, 항상 **"웹페이지(HTML/UI)로 바로 열어서 시각적으로 보여줘"**라고 지시하여 인간이 직관적으로 검수.
- **27:20 ~ 47:34 | 에이전트를 시켜 3대 CLI 최신 버전 자동 설치 및 OAuth 로그인**
  - LLM의 학습 시점 한계를 극복하기 위해 **"인터넷에서 가장 최신 버전을 설치하는 방법을 웹 검색으로 리서치해서 설치해줘"**라고 프롬프팅하여 `agy`, `claude`, `codex` CLI를 일괄 설치하고 시스템 환경 변수(PATH)까지 자동 등록.
  - PowerShell 또는 명령 프롬프트(`cmd`)에서 각 CLI를 최초 1회 실행해 브라우저 OAuth 로그인을 완료하면 이후 영구 유지됨.
- **47:35 ~ 1:12:45 | 무승인 자율 모드(Bypass Mode)와 3대 에이전트 동시 병렬 구동**
  - 작업마다 `Allow this time`을 누르는 시간 낭비를 없애기 위해 무승인 플래그로 3개의 터미널 창을 동시에 띄워 병렬 구동.
  - **실무용 슬래시(`/`) 명령어 시각화**: 각 CLI가 보유한 슬래시 명령어(`/plan`, `/goal`, `/learn`, `/schedule`, `/teamwork`, `/model` 등)를 스스로 분석해 강조된 HTML 매뉴얼 문서로 생성·비교하게 함으로써 도구 활용도를 극대화.

---

## 🛠️ 실전 적용 워크플로우 / 설정 및 명령어

### Step 1. 에이전트를 활용한 3대 CLI 최신 버전 자동 설치 프롬프트

```text
"우리 컴퓨터에 agy(Antigravity CLI), Claude Code, Codex CLI를 설치해줘.
기존 학습 데이터에만 의존하지 말고, 인터넷에서 현재 기준 가장 최신 버전을 설치하는 공식 방법을 검색(Research)해서 그 방법대로 설치하고 시스템 환경 변수(PATH) 등록까지 완료해줘.
설치가 끝나면 초보자도 바로 따라할 수 있게 PowerShell/CMD 실행 및 로그인 방법을 차근차근 설명해줘."
```

### Step 2. 무승인 자율 실행(Bypass Permissions) 터미널 명령어 모음

> ⚠️ **주의**: 에이전트가 파일 생성·수정·명령어 실행을 묻지 않고 즉시 수행하므로, 중요 원본 데이터는 백업하거나 전용 작업 폴더(Workspace) 안에서만 실행할 것.

```powershell
# 1. Google Antigravity CLI 무승인 실행
agy --dangerously-skip-permissions

# 2. Anthropic Claude Code 무승인 실행
claude --dangerously-skip-permissions

# 3. OpenAI Codex CLI 무승인 실행
codex --dangerously-bypass-approvals-and-sandbox
```

### Step 3. 슬래시(`/`) 명령어 마스터 가이드 자동 생성 프롬프트

```text
"네 안에 내장된 슬래시(/) 명령어들을 전수 조사해서 상세히 설명하는 매뉴얼을 깔끔한 HTML 파일로 만들어줘.
특히 실무에서 가장 자주 쓰는 핵심 명령어(/plan, /goal, /learn, /schedule, /teamwork, /model 등)는 별도 섹션으로 강조해서 사용 예시와 함께 정리하고, 완성되면 브라우저로 바로 열어서 보여줘."
```

---

## 🎯 메타인지 체화: 소크라테스식 핵심 유도 질문 & 셀프 점검

1. **[결정론적 도구(Tool) + 에이전트 분리 설계]** 현재 내가 AI에게 시킬 때 매번 결과물 포맷이 흔들리거나 환각이 발생하는 작업이 있다면, AI에게 바로 결과물을 달라고 하는 대신 **어떤 파이썬 스크립트나 검증용 대시보드(HTML UI)를 먼저 코딩해 도구를 만들게 한 뒤 그 도구를 쓰게(Tool-Use) 지시**할 수 있을까요?
2. **[3대 에이전트 멀티 터미널 병렬 운용]** 하나의 워크스페이스에 `agy`, `claude`, `codex`를 동시에 띄워 둘 수 있다면, 내 프로젝트에서 **기획/아키텍처 검증, 프론트엔드/시각화 UI 구축, 백엔드/크롤링 스크립트 디버깅**을 어떻게 교차 검증(Cross-Review)시켜 단 한 번에 무결점 MVP를 뽑아낼 수 있을까요?
3. **[무승인 자율 실행을 위한 안전 트랙(Harness) 설계]** `--dangerously-skip-permissions` 모드로 에이전트에게 전권을 위임하고 내가 다른 고부가가치 기획이나 휴식을 취하려면, 에이전트가 길을 잃거나 폭주하지 않도록 **작업 폴더 구조, 완료 조건(Definition of Done), 테스트 통과 기준**을 어떤 표준 지시서(`PROMPT.md` 또는 `RULE.md`)로 고정해 두어야 할까요?

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_01_AI에이전트_자동화]] · [[개념_하네스_에이전트루프]] · [[개념_무인자동화_가드레일]]
- [[20_원격홈서버_맥미니_N100_Tailscale_herdr_1인AI작업환경|노트북 하나로 집 서버 2대 굴리는 1인 개발자의 AI 작업환경 풀공개]]
- [[20_오버나잇_자율코딩_스킬_overnight|내가 빠져야 AI가 밤새 일합니다 (스킬 포함)]]
- [[48_실밸개발자_ChiefOfStaff_3층에이전트_오케스트레이션_병목해소|내가 병목인 이유 · 실리콘밸리 엔지니어가 에이전트를 관리하는 법 (Chief of Staff 스킬)]]
