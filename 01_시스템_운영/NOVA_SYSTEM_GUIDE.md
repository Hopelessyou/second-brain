---
updated: 2026-12-24
source: "G:\내 드라이브\nova-assistant\NOVA_SYSTEM_GUIDE.md"
type: 실행자산
tags:
  - 노바
  - 텔레그램봇
  - 로컬AI
---

# 🤖 노바(Nova) AI 비서 작동 원리 & 실전 가이드

> 🔗 **전체 PC 자동화·로컬 AI 통합 운영 문서**: [[SYSTEM_OPERATION_GUIDE]] · **고도화 진행 현황**: [[NOVA_UPGRADE_LOG]]

노바(Nova)는 **내 PC(RTX 4060 · Ollama · Whisper · FFmpeg)의 로컬 0원 실행 엔진**과 **Antigravity 지속 세션(`--resume`)**을 결합한 **C안 3단 하이브리드 1인 크리에이터 전용 AI 비서**입니다. 텔레그램으로 원격 지시하고 라이브 월페이퍼(`:8766`)와 Nova Dojo(`:8766/dojo`)로 실시간 관제합니다.

---

## 1. 전체 시스템 구조 (한눈에 보기)

```mermaid
flowchart LR
    Phone["📱 폰 텔레그램"] -->|"명령/영상/음성"| Bot["🤖 bot.py (메인 컨트롤러 · /mode)"]
    Bot -->|"0토큰 의도 라우터"| Router{"C안 3단 라우팅"}
    Router -->|"Tier 0: 노션 CRUD·로컬 도구·인사·상한 폴백"| Ollama["⚡ Ollama (qwen2.5:7b · 0원)"]
    Router -->|"Tier 1: 일반 대화·리서치·전략·기획"| AGY["🧠 Antigravity 지속 세션 (--resume · 기본 flash)"]
    Router -->|"Tier 2: /pro 단발 고난도 위임"| AGY2["🚀 Antigravity 워크스페이스 작업"]
    Bot -->|"음성/영상 전사"| Whisper["🎙️ faster-whisper (large-v3-turbo)"]
    Bot -->|"컷/자막/무음정리"| FFmpeg["🎬 FFmpeg + auto-editor"]
    Bot -->|"상태/기억/지속세션/상한"| DB["💾 SQLite (jabi.db)"]
    Bot -->|"내장 웹서버 :8766"| HUD["🖥️ 월페이퍼 (/) · Nova Dojo (/dojo)"]
    Bot -->|"부품 바인더·모의고사"| DOJO["🥋 Nova Dojo (dojo/ · 6대 직무 2층 팩)"]
```

| 핵심 모듈 | 역할 |
| :--- | :--- |
| [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py) | 텔레그램 명령 수신(`/mode`, `/dojo`, `/overnight`, `/lessons` 등), C안 하이브리드 파이프라인, 인라인 버튼 승인(HITL)·원클릭 티어 전환 |
| [agy_bridge.py](file:///G:/내%20드라이브/nova-assistant/agy_bridge.py) | **0토큰 의도 라우터(`classify_chat_route`)**, 프로젝트별 **AGY 지속 세션(`--resume`, 만료 시 자동 복구)**, Google Grounding 리다이렉트 URL 병렬 치환(`<0.5s`), `/pro` 단발 위임 브릿지 |
| [llm.py](file:///G:/내%20드라이브/nova-assistant/llm.py) | Ollama 네이티브 Function Calling(최대 6스텝), 동적 도구 필터링, 서킷 브레이커(연속 3오류 차단), 자동 `/pro` 에스컬레이션, 자가학습 `lessons` 주입, 2단계 검수 |
| [assistant_tools.py](file:///G:/내%20드라이브/nova-assistant/assistant_tools.py) | 자율 도구 19종(노션 CRUD·우체통·화이트리스트 CLI·문서비교·교훈저장·웹검색·할일·워처), 코드 레벨 시크릿/폐기 차단, `/overnight` 야간 작업 실행기, 고도화 모닝 브리핑 |
| [rag.py](file:///G:/내%20드라이브/nova-assistant/rag.py) | B안 `quality_score`·`🔥즉시적용` 가중치 + 60초 mtime Hot-Reload 로컬 RAG (`notion-resources-knowledge` + `second-brain/00_MOC` 통합 색인) |
| [memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py) | SQLite 기반 프로젝트별(P1~P4) 기억, **모드/상한 설정(`chat_settings`)**, **AGY 지속 세션(`agy_sticky_threads`)**, **일일 호출량(`agy_daily_usage`)**, 영구 기억(`user_profile_facts`), 자가학습 교훈(`lessons`), 야간 큐(`overnight_jobs`) |
| [dojo/store.py](file:///G:/내%20드라이브/nova-assistant/dojo/store.py) · [engine.py](file:///G:/내%20드라이브/nova-assistant/dojo/engine.py) · [packs_catalog.py](file:///G:/내%20드라이브/nova-assistant/dojo/packs_catalog.py) | **Nova Dojo 2층 부품 바인더(`공통+분야팩`, 1회 1,500t 상한)**, 불변 스냅샷·무손실 롤백, 로컬 `qwen2.5:7b` 자동 모의고사·배치 코칭, 파인튜닝 답안지(`distill_logs.jsonl`) 자동 축적 |
| [dojo/naver_analyzer.py](file:///G:/내%20드라이브/nova-assistant/dojo/naver_analyzer.py) | 네이버 검색 상위 1~10위 제목 구조·글자수·이미지 수·글-이미지 배치 간격 Python 정량 측정 + 로컬 7B 조합 분석(24시간 캐시) |
| [video_editor.py](file:///G:/내%20드라이브/nova-assistant/video_editor.py) | `/autocut` · `/cut` 9:16 세로 쇼츠 NVENC 변환 + **Whisper 쇼츠 안전영역(`MarginV=420`) ASS 자막 번인** + **`-14 LUFS` 오디오 표준화** |
| [media_tools.py](file:///G:/내%20드라이브/nova-assistant/media_tools.py) | 오디오 잡음/음량 전처리 + `large-v3-turbo` 전사 + 환각 필터 + LLM 문맥 교정 |
| [video_pipeline.py](file:///G:/내%20드라이브/nova-assistant/video_pipeline.py) | `/edit` C안(요약+3안 기획), 전사 캐시, 하단 25% 자막 감지, 스토리 아크 편집, B안 파일명 |
| [content_factory.py](file:///G:/내%20드라이브/nova-assistant/content_factory.py) | 3인 콘텐츠 공장(리서처→작가→검수자) 및 **단계별 디스크 체크포인트/이어하기** |
| [status_server.py](file:///G:/내%20드라이브/nova-assistant/status_server.py) · [wallpaper.html](file:///G:/내%20드라이브/nova-assistant/wallpaper.html) · [dojo_ui.html](file:///G:/내%20드라이브/nova-assistant/dojo/dojo_ui.html) | `127.0.0.1:8766` 비차단 상태 API · Concept C 월페이퍼(`/`) · **Stitch 기반 Nova Dojo 관제실(`/dojo`)** |

---

## 1-1. C안 3단 하이브리드 라우팅 & AGY 지속 세션 (기본 `hybrid` 모드)

일반 대화를 보내면 기본적으로 **AGY 지속 세션(Tier 1)**이 문맥을 이어받아 응답하며, 정형 로컬 업무·짧은 인사·일일 상한 도달 시에만 **로컬 7B(Tier 0 · 0원)**로 자동 분기됩니다.

| 구분 | 라우팅 대상 | 대화 연속성 | 처리 대상 예시 |
| :--- | :--- | :---: | :--- |
| **Tier 0 (로컬 7B)** | Ollama `qwen2.5:7b` (0원 · 1~3초) | 로컬 `jabi.db` 기억 | 짧은 인사(`안녕`/`확인`), 노션 PARA 일정·할일 CRUD, 우체통·할당제·기억·교훈·로컬 도구, **일일 상한 도달 시 자동 폴백** |
| **Tier 1 (일반 대화)** | Antigravity `agy.exe --resume` (기본 `flash`) | **지속 세션 유지** (`P1~P4`별 `conversation_id` 저장) | 일반 대화, 조건부 유튜브/웹 리서치, 취업·전략·기획·코드 질의 *(응답 내 리다이렉트 URL 자동 복원)* |
| **Tier 2 (`/pro`)** | Antigravity `CreateConversation` (`agy_inbox`) | **단발성** (매번 새 대화 생성) | 독립적인 워크스페이스 코드 수정·파일 작업·디버깅 위임 |

- **일일 비용 가드레일**: 기본 상한 **40회/일**(KST 기준). 75%(30회) 도달 시 경고 표시, 100%(40회) 도달 시 로컬 7B로 자동 전환(`/mode limit <5~200>`으로 조정).
- **원클릭 상호 전환**: 모든 응답 하단에 **`[⚡ 로컬 7B로 다시 처리]`** 또는 **`[🧠 AGY로 다시 묻기]`** 버튼이 붙어 필요 시 즉시 다른 엔진으로 재실행할 수 있습니다.
- **세션 초기화**: `/mode reset`은 현재 프로젝트의 AGY 지속 세션만 초기화하며, `/reset`은 로컬 대화 기억과 AGY 지속 세션을 함께 초기화합니다.

---

## 2. '자비'형 자율 비서 루프 & 안전장치 (Tool-Calling + 3색 게이트)

슬래시 명령어를 쓰지 않고 **자연어로 말만 걸어도** 노바가 스스로 필요한 도구를 호출해 처리합니다.

1. **기억 & 컨텍스트 로드**: 활성 프로젝트(`P1`~`P4`) 대화 + **영구 개인 기억(`/remember`)** + 미완료 할일 + `persona.md` + RAG 노션 지식 2건
2. **ReAct 자율 도구 루프 (최대 3단계)**:
   - 필요 시 `web_search`(실시간 웹/채용 검색), `read_file` / `write_note`(`drafts/` 저장), `list_inbox`, `add_todo` / `list_todos` / `complete_todo`, `remember_fact`, `add_watcher` / `list_watchers`를 스스로 실행한 뒤 결과를 취합해 답변합니다.
3. **2단계 검수 & 3색 게이트**:
   - 🟢 **GREEN**: 일반 질문·리서치·할일 등록·노트 저장 → 즉시 실행 및 답변
   - 🟡 **YELLOW**: 영상 편집점 선택, 기획안(1~3안) 비교 → **인라인 버튼으로 사용자 선택 대기**
   - 🔴 **RED**: 실제 사람에게 보낼 답장·지원서 발송, PC 명령 실행, 코드 자가 수정 → **승인 버튼 누르기 전까지 실행 원천 차단**

---

## 2-1. 능동형 모닝 브리핑 · `/overnight` 야간 자율 큐 · 자가학습 (`/lessons`)

- **매일 `09:00` (`CRON_HOUR`) 통합 모닝 브리핑 (`/briefing`)**: 미완료 할일, **오늘 바로 써먹을 S/A+ `🔥 즉시적용` 지식 Top 3**, **공유 우체통(`AGENT_INBOX.md`) 대기 여부**, 야간 `/overnight` 완료 내역, 활성 워처·자가학습 교훈 수를 1장으로 푸시합니다.
- **🌙 `/overnight [지금] <목표>` 야간 자율 작업 큐**: 취침 전 목표를 등록하면 **가역 경계(로컬 `drafts/` 초안 저장 전용 — 삭제·발행·외부전송 금지)** 안에서 새벽(01:00~06:00) 자동 처리 후, 독립 검수자(Reviewer)가 **아침 5칸 브리핑(결과물·완료/잔여·검증/미검증·막힌 점·최종 결정)**과 `.md` 파일을 텔레그램으로 보냅니다.
- **🧠 `/lessons` 자가학습 메모리**: `/lessons 추가 <규칙>` 또는 대화 중 *"앞으로는 ~해줘"* 피드백을 주면 SQLite `lessons`에 영구 저장되어 매 턴 시스템 프롬프트에 자동 반영됩니다.
- **🚀 1클릭 `/pro` 자동 에스컬레이션**: 고난도 아키텍처·리팩토링 또는 도구 연속 오류(서킷 브레이커) 감지 시 응답 하단에 **`[🚀 안티그래비티(/pro)로 넘기기]`** 버튼이 자동 표시됩니다.
- **주기적 워처 스캔 (`JABI_WATCH_INTERVAL_MIN`, 기본 120분)**: `/watch 추가`로 등록한 채용 사이트/RSS/검색 키워드에 새 항목이 뜨면 맞춤형 지원/제안 초안을 작성해 텔레그램으로 푸시합니다.

---

## 3. `/edit` 영상 편집 워크플로우 (C안 스마트 흐름)

단순히 편집점만 던지지 않고, **영상 선택 → 내용 파악 → 방향 선택 → 편집점 → 렌더링** 순으로 진행됩니다.

```mermaid
flowchart TD
    Cmd["/edit 입력"] --> Check{"inbox_media/ 영상 수"}
    Check -->|"1개"| Auto["자동 선택"]
    Check -->|"2개 이상"| Pick["📱 어떤 영상을 쓸지 버튼 선택 (개별 / 전체 합본)"]
    Auto --> Analyze
    Pick --> Analyze["🎙️ 전사(캐시 저장) + LLM 교정 → 📋 전체 요약 + 🎯 강조 방향 3안 제시"]
    Analyze --> Choice["📱 1안 / 2안 / 3안 또는 ✍️ 직접 방향 입력"]
    Choice --> Plan["✂️ 캐시 재사용 → Hook→Body→Outro 편집점(경계 ±0.15s 스냅) 생성"]
    Plan --> Confirm{"📱 계획서 승인"}
    Confirm -->|"✅ 제작 시작"| Render["🎬 컷·효과 가드레일 → auto-editor 무음정리 → 원본자막 감지 시 스킵 / 없으면 넷플릭스 자막"]
    Render --> Out["📁 YYYYMMDD_HHMM_제목_FULL.mp4 저장"]
```

- **전사 캐시(`.transcript.txt`)**: 분석 단계에서 뽑은 전사본을 파일로 저장해 두므로, 방향을 고른 뒤 편집점을 만들 때 Whisper를 다시 돌리지 않습니다.
- **이중 자막 방지**: `ffprobe` 소프트 자막 트랙 확인 + 영상 **하단 25% 영역** 고대비 텍스트 변화량 검사로 이미 자막이 있으면 `.ass` 자막 입히기를 자동 생략합니다.
- **출력 파일명 (B안)**: `20261215_0515_영상제목_FULL.mp4` 형식으로 `output_clips/`에 저장됩니다.

---

## 4. `/factory` 3인 콘텐츠 공장 & 오류 복구

`/factory <주제>`를 입력하면 **① 리서처 → ② 작가 → ③ 로컬 검수자**가 순서대로 블로그 초안 + 60초 쇼츠 대본을 작성합니다.

- **단계별 체크포인트**: 각 단계가 끝날 때마다 `drafts/*.md`와 `.ckpt.json`을 즉시 디스크에 저장합니다.
- **오류 발생 시**: Ollama 타임아웃/오류가 나도 이전 단계 작업물은 날아가지 않으며, 텔레그램 안내에 따라 `/factory resume <job_id>`를 입력하면 **실패한 단계부터만 이어서 실행**됩니다.

---

## 5. 라이브 월페이퍼 (Concept C · 포트 `8766`)

- **접속 주소**: `http://127.0.0.1:8766/` (Lively Wallpaper URL 등록)
- **실행 방법**: [start_nova.vbs](file:///G:/내%20드라이브/nova-assistant/start_nova.vbs) 더블클릭
- **화면 구성**:
  - **상단 방사형 허브**: 중앙 Jarvis 코어와 4개 위성 노드(`01. RESEARCHER` → `02. WRITER` → `03. REVIEWER` → `04. AGY GATE`) 중 **현재 실행 중인 단계만 네온 글로우 + 흐르는 테더 라인**으로 강조됩니다.
  - **중앙 컨트롤 필**: `TG / LLM / AGY` 상태, `GPU / MEM / CRON` 요약, `🧹 대화 초기화`, `🔄 봇 재시작` 버튼 제공(2회 클릭 확인).
  - **하단 4개 탭**: `LIVE FLOW & LOGS` / `APPROVAL QUEUE` / `CONTENT FACTORY` / `TELEMETRY & AGY 7D`.

---

## 5-1. 🥋 Nova Dojo — 2층 부품 바인더 · 배치 수련장 · 롤백 관제실 (`:8766/dojo`)

소형 로컬 모델(`qwen2.5:7b`)이 자유 창작에서 흔들리는 약점을 보완하기 위해, **검증된 실무 규칙을 번호 매긴 ‘부품 카드’로 자산화하고 Antigravity(팀장)가 오답 묶음만 배치 코칭해 고도화**하는 시스템입니다.

- **웹 관제실 주소**: `http://127.0.0.1:8766/dojo` *(Stitch 기반 Linear/Vercel 다크 톤 UI)*
  - **좌측 고정 사이드바**: 6대 직무 도메인 현황(`승인대기` / `운영중` · 점수 · 버전) + 하단 파인튜닝 준비 데이터(`distill_logs.jsonl` / 목표 300건) 진행률
  - **4개 탭**: `승인 대기 Diff`(팀장 3열 코칭 요약 + 취소선 없는 **2열 비교 카드**) · `부품 카드 바인더`(팩 필터) · `모의고사 오답노트`(로컬 AI 생각 과정) · `버전 이력 · 롤백`
- **2층 동적 로딩 & Google Drive 무손실 롤백**:
  - 모든 직무 카드를 **`공통 코어 카드` + `분야/상황별 팩`** 2층으로 분리해 로컬 7B 1회 호출 시 항상 **1,500토큰 이하**로 슬림하게 유지합니다.
  - `.git` 동기화 충돌을 막기 위해 `dojo/components/<직무>/history/vNNN_*.json` **불변 스냅샷**으로 보관하며, 롤백 시 과거 버전을 새 버전 번호로 복원해 **롤백 자체도 되돌릴 수 있습니다(100% 무손실)**.

| 실무 직무 (`domain`) | 부품 카드 구성 | 권장 고도화 주기 | 주요 실전 연동 |
| :--- | :--- | :---: | :--- |
| **📚 리서치 조사원 (`resources`)** | 공통 5장 + 6개 분야팩 12장 (1회 7장 동적 로드) | 주 1회 (보관 10건+) | [notion_pre_gate.py](file:///C:/Users/USER/.jabi/notion_pre_gate.py) 4시간 유튜브 요약 자동 로드 |
| **🎓 국비지원·직종 탐색 (`career_edu`)** | 적성·부적합영업·함정 vs 고장벽·4단등급·맞춤확인 7장 | 주 1~2회 (탐색 10건+) | 국비(KDT·내일배움카드) & 다각도 직종 비교·검증 |
| **🎬 영상 편집 PD (`video`)** | 공통 3장 + 기획·촬영 3장(`KIVYwLln9Ks`) + 오디오 3장(`LUFS/EQ/컴프`) | 격주 (영상 3~5편 후) | 쇼츠 자막/효과·3열 Shot List·1분 20~30클립 기준 |
| **📝 블로그 작가 (`blog`)** | 공통 3장 + 네이버 SERP 1~10위 분석 4장 | 주 1회 (월 순위 점검 후) | `/dojo naver <키워드>` 실제 1~10위 제목·글자수·이미지 배치 분석 |
| **💰 경리·정산 (`finance`)** | 공통 3장 + 정산기초 4장(세금3종·선입선출·증빙4종·표준보고) | 월 1~2회 (새 유형 시) | 암산 금지(Python 위임) + 애매한 줄 질문 분리 |
| **🛠️ 문의·에러 (`ops_support`)** | 공통 + 에러 6대 + 콜센터 CS 매뉴얼 4장(4단계·쿠션어·LESS·에스컬레이션) | 신규 문의/에러 5건+ | 안전 답장(`[사장님 확인]` 빈칸) + 고위험 즉시 이관 |

---

## 6. 자주 쓰는 텔레그램 명령어 요약

| 명령어 | 기능 |
| :--- | :--- |
| `/mode` | C안 응답 모드(`local`·`hybrid`·`agy`)·일일 상한(`limit N`)·AGY 모델(`flash`/`lite`/`pro`/`high`)·지속 세션(`reset`) 제어 |
| `/p1` ~ `/p4` | 프로젝트별 대화 기억 및 AGY 지속 세션 전환 (맥락 섞임 방지) |
| `/dojo` | Nova Dojo 6대 직무 바인더 현황 조회 (`list` · `show` · `history` · `diff` · `approve` · `rollback`) |
| `/dojo naver <키워드>` | 네이버 블로그 상위 1~10위 제목·글자수·이미지 배치 실측 + 로컬 7B 조합 분석 |
| `/pro <요청>` | 고난도 리서치·코드 작업을 Antigravity에 **단발성**으로 즉시 원격 위임 |
| `/improve` (`/fix`) | 최근 대화를 로컬 AI가 자체 진단 → 문제점·원문을 Antigravity에 전달해 개선 요청 (`바로`·`미리보기` 지원) |
| `/overnight [지금] <목표>` | 가역 경계(`drafts/`) 내 무인 야간 작업 예약 및 5칸 브리핑 |
| `/lessons [추가\|삭제]` | 자가학습 영구 교훈 메모리 관리 |
| `/todo` | 할일/마감 관리 (`/todo 추가 제목 \| 마감일 \| 분류`, `/todo 완료 번호`) |
| `/remember` | 영구 개인 기억 저장 (`/remember 희망직무=국비지원 다직종 탐색`) |
| `/watch` | 채용/국비과정/리드 모니터링 (`/watch 추가 이름 \| URL 또는 검색어 \| 키워드`, `/watch check`) |
| `/briefing` | 오늘 할일·S/A+ 지식 Top 3·우체통·워처 통합 브리핑 |
| `/reset` | 현재 프로젝트 대화 기억 초기화 (`persona.md` 유지) |
| `/edit [목표]` | 영상 선택 → 전체 요약 & 강조 3안 → 본편 편집 렌더링 |
| `/autocut` · `/cut 00:05~00:35` | 9:16 세로 쇼츠 NVENC 변환 + Whisper 안전영역 자막 + `-14 LUFS` 정규화 |
| `/factory <주제>` | 3인 콘텐츠 공장(블로그+쇼츠 대본) 가동 (`/factory resume <번호>` 이어하기) |
| `/yt <URL>` | 유튜브/릴스 영상 `inbox_media/`에 다운로드 |
| `/pc info \| top \| lock` | PC 상태 조회 및 원격 제어(위험 명령은 승인 게이트) |

---

## 7. 🚀 차세대 고도화 로드맵 (더 똑똑한 비서로 진화하기)

현재 노바(B안 1·2단계)는 **자율 도구 실행 + 영구 기억 + 모닝 브리핑 + 워처**까지 갖춘 상태입니다. 여기서 한 단계 더 도약해 **완전한 1인 기업/취업 파트너 비서**가 되려면 아래 6가지 영역을 순차적으로 고도화하는 것이 좋습니다.

| 우선순위 | 고도화 영역 | 현재 한계 | 개선 방향 (목표 모습) |
| :---: | :--- | :--- | :--- |
| **1순위** | **멀티모델 지능 라우팅** | ✅ **1차 MVP 완료 (2026-12-23 · Phase 5)** | C안 3단 하이브리드(`Tier 0 로컬 7B` · `Tier 1 AGY 지속 세션 --resume` · `Tier 2 /pro`) + `/mode`·일일 상한(40회)·원클릭 전환 버튼 적용 완료 |
| **2순위** | **이메일·캘린더·노션 양방향 동기화** | `tasks`(할일)가 로컬 SQLite에만 있어 외부 일정·메일과 단절됨 | Gmail(중요 메일/채용 답장 감지), Google Calendar(면접·마감 일정 방어), Notion DB와 양방향 연동해 **일정 충돌 경고 + 즉각 답장 초안 푸시** |
| **3순위** | **자가 검증(Self-Verify) 에이전트 루프** | 도구 실행 결과가 비어 있거나 실패해도 단순 1회 보고로 끝나는 경우가 있음 | 웹 검색 결과가 부족하면 검색어를 바꿔 재검색하고, 초안·파일 생성 후 체크리스트 기준으로 스스로 1회 검증·보완한 뒤 보고 |
| **4순위** | **결과 피드백 학습 (Outcome Memory)** | 사용자가 어떤 제안/편집안을 승인·거절했는지 선호 패턴을 장기 학습하지 못함 | 승인(`approve`)·거절(`reject`)·수정 지시 이력을 `user_profile_facts`에 누적 반영해 **사용자 취향과 합격률/반응률이 높은 패턴을 우선 추천** |
| **5순위** | **반자동 웹/GUI 실행 (Browser/Computer Use)** | API가 없는 채용 사이트·네이버 블로그·크몽 등은 초안 작성까지만 가능 | Playwright/접근성 트리 기반으로 **로그인·입력·임시저장까지 자동 수행**하고, 최종 '제출/발행' 버튼 직전에만 `RED` 승인 카드로 사람 확인 받기 |
| **6순위** | **음성 비서화 (양방향 보이스 + PDF/문서 심층 독해)** | 텍스트·짧은 음성 위주이며 긴 PDF·포트폴리오 문맥 파악이 제한적 | 긴 PDF/공고문을 구조화 파싱해 Q&A하고, 필요 시 `Qwen3-TTS` 등 로컬 음성으로 **운전·이동 중 브리핑 청취** 지원 |

---

## 📚 적용된 지식 (Applied Knowledge)
- [[NOVA_UPGRADE_LOG]]
- [[12_AI비서_자비_크몽_105만원_수익화실험]]
- [[16_로컬AI_파인튜닝_AI직원_만들기]]
- [[13_클로드코드_영상편집_8단계_자동화]]
- [[개념_로컬AI_비용최적화]]
- [[개념_유튜브_쇼츠_영상자동화]]
