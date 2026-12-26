---
notion_id: "43447586-31db-8095-94ee-f5e450dd5ce4"
title: "AI 비서 '자비(J.A.B.I)' 100% 기능 복제 + 내 자원 기반 자체 구현 설계서"
type: "코딩"
status: "보관"
areas:
  - "시스템/자동화"
  - "부업/비즈니스"
tags:
  - "AI비서"
  - "자비JABI"
  - "Tailscale"
  - "로컬에이전트"
  - "승인게이트"
  - "ComputerUse"
  - "n8nNod"
url: null
importance: "A+ (80~89)"
quality_score: 86
quality_axes: "근거21/재현23/밀도21/지속21"
urgency: "📌 참고보관"
quality_reason: "AI 비서 자비(J.A.B.I) 전체 기능 해부 및 로컬 PC 오케스트레이터·Tailscale 모바일 원격 UI·3단계 승인 게이트·Computer Use 자체 구현 설계서"
synced_at: "2026-12-17"
---

# AI 비서 '자비(J.A.B.I)' 100% 기능 복제 + 내 자원 기반 자체 구현 설계서

> ⭐ **정보 품질 평가**: 86점 · A+ (80~89) · 📌 참고보관 (근거21/재현23/밀도21/지속21) — AI 비서 자비(J.A.B.I) 전체 기능 해부 및 로컬 PC 오케스트레이터·Tailscale 모바일 원격 UI·3단계 승인 게이트·Computer Use 자체 구현 설계서

---

조사 내용
1. 궁금한점
  1. [https://jabi.pages.dev/?utm_source=yt&utm_medium=social&utm_campaign=epro_ai&utm_content=desc_ep1](https://jabi.pages.dev/?utm_source=yt&utm_medium=social&utm_campaign=epro_ai&utm_content=desc_ep1) 사이트에서 운용하는 비서 내 자원에서 구현화 방법
  2.
  3.
2. 집중적으로 조사를 할것
  1. 사이트가 제공하는 기능은 무조건 제공
  2. 구체적 구현화 계획
  3.
---
> 📚 기존 지식 연계: `19_n8n_무료_자율에이전트_Nod_설치가이드.md` (오픈소스 개인 비서 Nod·Vault·승인 게이트·Computer Use 구조), `21_앤트로픽_단일루프_통합_서브에이전트_최적화.md` (단일 메인 루프 통합 + Deny Rules/Hooks 하드 가드레일), `08_AI_1인기업_자동화_비용최적화.md` (로컬 Ollama + Flash 모델 라우팅), `18_AI_스마트폰유즈_미러링_자동화.md` (접근성 트리+스크린샷 하이브리드 제어)
## 1. 핵심 요약
- **자비(J.A.B.I)의 실체**: `jabi.pages.dev`(아워픽스/제로켓)를 전수 분석한 결과, 자비는 신기술 클라우드 AI가 아니라 **① 로컬 PC에 설치되는 오케스트레이터 앱 + ② Claude/ChatGPT 구독 연동 + ③ Tailscale(무료) 기반 폰 원격 UI(QR 1회 스캔) + ④ 3단계 승인 게이트(자동/확인후실행/금지) + ⑤ 보고 카드·Computer Use·스케줄러**를 패키징한 로컬 실행형 비서입니다.
- **내 자원의 완성도**: 현재 보유 중인 **i9-13900H / 32GB RAM / RTX 4060 8GB** + **Ollama(**`gemma4`**)** + **ComfyUI** + **Antigravity & MCP** + **`0_AI_Bridge`****(**`COMMAND_QUEUE.json`**, **`HEALTH_CHECK.json`**)** + **`personal_blog_publisher`****(Chrome CDP 영구 로그인)** + **Remotion 44개 코드**를 조합하면, 자비의 **모든 기능을 누락 없이 100% 제공**하면서도 **자비의 제약(유료 Pro ₩9,900 동시 3작업 제한, Claude/ChatGPT 유료 구독 강제)까지 없앤 상위 호환 시스템(**`MyJabi`**)**을 무료로 구축할 수 있습니다.
- **2가지 구현 경로**: ① **30분 초고속 대안** — 오픈소스 **n8n Nod (Apache 2.0)** 설치 후 내 Python 스크립트 연결, ② **완전 커스텀 구현** — 기존 `0_AI_Bridge`를 확장해 FastAPI + Mobile PWA + Tailscale + Policy Guard로 직접 제작(4단계 로드맵).
---
## 2. 요청 항목별 상세 답변
### ① [집중 조사 1] `jabi.pages.dev` 제공 기능 100% 누락 없는 1:1 구현 매핑표
사이트에 명시된 **12개 전체 기능**을 하나도 빠짐없이 내 자원 구현 방식으로 매핑했습니다.

| # | 자비(`jabi.pages.dev`) 제공 기능 | 자비의 구현 방식 / 제약 | 내 자원 기반 100% 구현 방식 (`MyJabi`) | 기존 보유 여부 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **폰 한 줄 지시 & 실시간 화면 동기화** (`Tailscale + QR 1회 스캔`) | PC+폰 Tailscale 설치 후 QR 스캔으로 로컬 웹 UI 원격 접속 | **Tailscale(무료) + FastAPI/Next.js 모바일 PWA**(포트 `8765`, WebSocket 실시간 로그) + PC 실행 시 Tailscale 접속 **QR 자동 표시** (+ 선택: 텔레그램 봇 푸시) | 🟡 `0_AI_Bridge` 확장 |
| **2** | **총괄 비서 + 멀티 워커 동시 실행** (`Chief of Staff`) | 기본 2개 동시 실행, 3개 이상은 **Pro ₩9,900/월 유료** | Python `asyncio`  • SQLite 작업 큐(`COMMAND_QUEUE` 업그레이드)로 **3~5개 이상 동시 실행 ₩0 무제한** *(단, 순차 의존 작업은 단일 루프 통합)* | 🟡 `0_AI_Bridge` 확장 |
| **3** | **3단계 권한·보안 게이트** (`알아서 처리` / `내 확인 뒤 실행` / `아예 금지`) | 발송·결제·발행·삭제 직전에서 멈추고 사용자 확인 대기 | 코드 레벨 **`policy_guard.py`**** (Pre-Tool Hook + Deny Rules)**: `AUTO`(리서치·정리) / `CONFIRM`(발송·결제·발행·삭제 → 폰 승인 카드) / `DENY`(비밀키·시스템삭제·송금 원천 차단) | 🆕 신규 핵심 모듈 |
| **4** | **보고 카드 UI** (`결과 한 줄 + 정할 것 하나`  • 원탭 버튼) | 장문 대신 1줄 요약 + 의사결정 1개 + 원탭 후속 버튼 + `.md` 보기 | LLM 최종 응답을 **강제 JSON 스키마**(`summary`, `decision_prompt`, `quick_buttons[]`, `file_links[]`)로 출력 → 모바일 PWA 카드 UI 렌더링 | 🆕 신규 UI 모듈 |
| **5** | **애매한 항목 질문 UI** (`카드 결제·정산 정리`, `고치기`/`열기`) | 항목별 합계표 출력 후 애매한 거래만 사용자에게 재질문 | Pandas + Ollama(`gemma4`) 분류기에서 **신뢰도 **`< 0.85`** 행만 **`ambiguous[]`** 추출** → 모바일 카드에서 원탭 카테고리 지정 후 엑셀/시트 반영 | 🆕 신규 모듈 |
| **6** | **직접 PC 조종 (마우스·키보드·파일·브라우저)** (`Computer Use`) | 필요 시 마우스 이동·파일 폴더 정리·웹 직접 조작 | **웹**: Playwright + Chrome CDP 영구 프로필(`naver_navigator.py` 검증 완료) / **OS·앱**: `desktop-computer-use` MCP 또는 `pywinauto`+`pyautogui` / **파일**: Python `pathlib` 샌드박스 | 🟢 상당 부분 보유 |
| **7** | **고정 업무 스케줄링** (`매일 아침 업무 자동 보고` 등) | 지정 시각 자동 실행 후 폰으로 보고 | **Windows 작업 스케줄러**(LLM 불필요 Python 직결) + **APScheduler(Cron)** 통합 관리 및 완료 시 모바일 보고 카드 자동 전송 | 🟢 이미 운영 중 |
| **8** | **6대 업무 모듈 — ① 블로그 작성→발행** | 키워드→글→발행까지 자동화 | 기존 **`personal_blog_publisher`** (`daily-blog-draft-generator`  • `publish_personal.py`  • `publish_tistory.py`) 그대로 연결 | 🟢 100% 보유 |
| **9** | **6대 업무 모듈 — ② 쇼츠 분석→샘플 영상** | 잘된 쇼츠 분석 후 샘플 영상 생성 | 기존 **`youtube-transcript`****  • **`faster-whisper`**  • **`FFmpeg(NVENC)`**  • **`remotion_44_examples`**(44개 코드) + `ComfyUI`** 연결 | 🟢 90% 보유 |
| **10** | **6대 업무 모듈 — ③ 문의 답장 / ④ 광고 분석 / ⑤ 세금계산서·정산 / ⑥ 1줄 홈페이지·상세페이지** | 초안→버튼 1번 발송, 3개 소스 광고비-결제 매칭 보고서, 홈택스/검색등록, 1줄 웹·상세페이지 3안 | ③ Gmail/네이버 API + `CONFIRM` 원탭 발송<br>④ CSV/API 통합 Pandas + 차트 리포트<br>⑤ Playwright 홈택스/검색등록(`CONFIRM` 필수)<br>⑥ Antigravity/LLM HTML+Tailwind 3안 생성기 | 🟡 모듈별 순차 연결 |
| **11** | **완전 로컬 프라이버시 & 비밀번호 미저장** | 로컬 앱 설치, 개발자 접근 0, 직접 로그인 | 100% 내 PC 실행 + Chrome 영구 프로필에 **본인이 직접 1회 로그인**  • API 키는 Windows 자격증명/로컬 `.env` 격리(LLM 미노출) | 🟢 100% 보장 |
| **12** | **백그라운드 상주 + **`Alt+Q`** 창 숨김 + BYOM 모델 자유 선택** | Windows/Mac 앱, `Alt+Q` 숨김, Claude($20)/GPT(₩29k) 구독 필수 | **`pystray`**** 시스템 트레이 + **`Alt+Q`** 글로벌 단축키**  • 시작프로그램(`VBS`) 상주 + **Ollama(0원) / Gemini Flash / Antigravity / Claude 3단 자유 라우팅** | 🟢 자비보다 우위 |

---
### ② [비교표] 빠른 지름길(`n8n Nod`) vs 직접 제작(`MyJabi`) 비교

| 비교 항목 | 경로 A: **오픈소스 **`n8n Nod`**  • 내 스크립트 연결** *(추천 MVP)* | 경로 B: **`MyJabi`**** 자체 제작 (**`0_AI_Bridge`** 확장)** |
| :--- | :--- | :--- |
| **구축 기간** | **30분 ~ 반나절** (Chat·Scheduled·Vault·Computer Use·Telegram·승인 게이트 기본 내장) | **1~2주** (UI·승인 카드·트레이 앱·워커 큐 직접 구현) |
| **자비 기능 충족률** | 약 **85~90%** (`Alt+Q` 전용 창·커스텀 보고 카드 버튼 UI만 소폭 다름) | **100%+** (자비 UX 그대로 + 내 블로그/ComfyUI/Remotion 네이티브 통합) |
| **비용** | ₩0 (Apache 2.0 오픈소스 + Ollama/기존 AI 구독 연동) | ₩0 (로컬 Python/FastAPI + Tailscale 무료) |
| **취업 준비 병행 적합도** | **★★★★★** (시간 투입 최소, 바로 실전 사용) | **★★★☆☆** (개발 포트폴리오로도 활용 가능 — 취업 포트폴리오 겸용 시 강추!) |

> 💡 **전략 제안**: 김대호님은 **파이썬 자동화 개발자 포트폴리오**가 취업의 핵심 무기입니다. **경로 B의 핵심 뼈대(FastAPI + Policy Guard + 모바일 승인 카드 + Tailscale)**를 깔끔한 GitHub 프로젝트로 만들면, **① 자비 ₩50만 원 대체 실사용 비서**와 **② 취업 면접용 압도적 AI 에이전트 포트폴리오** 두 마리 토끼를 동시에 잡을 수 있습니다!
---
### ③ [집중 조사 2] `MyJabi` 구체적 구현화 계획 (4단계 아키텍처 & 로드맵)
#### 전체 시스템 아키텍처

```text
[스마트폰 (어디서나 Tailscale VPN)]
   └── Mobile PWA (한 줄 지시 / 보고 카드 / [승인·수정·취소] 원탭 / 애매한 줄 확인)
         ▲  HTTPS + WebSocket (Tailscale 내부망, 외부 포트포워딩 불필요)
         ▼
[내 PC: Windows 11 · i9-13900H · 32GB · RTX 4060 8GB]
   ├── tray_app.py (시스템 트레이 상주 + Alt+Q 창 숨김/복귀 + QR 코드 표시)
   ├── server.py (FastAPI + SQLite Task Queue + APScheduler 고정 업무)
   ├── orchestrator.py (총괄 비서: 단일 메인 루프 + 병렬 워커 3~5개 + BYOM 라우터)
   │     ├── Model Router: 단순분류=Ollama(gemma4, 0원) / 일반=Gemini Flash / 고난도=상위 LLM
   │     └── policy_guard.py (3단계 하드 가드레일: AUTO / CONFIRM 일시정지 / DENY 원천차단)
   └── workers/ (기존 자산 100% 재사용 플러그인)
         ├── blog_worker.py      → personal_blog_publisher 연동
         ├── video_worker.py     → faster-whisper + FFmpeg(NVENC) + remotion_44_examples + ComfyUI
         ├── inquiry_worker.py   → Gmail/네이버메일 초안 → CONFIRM 원탭 발송
         ├── finance_worker.py   → 카드/정산 엑셀 분류 + 애매한 줄(confidence<0.85) 질문 카드
         ├── marketing_worker.py → 광고/방문/결제 3종 통합 리포트 + 1줄 HTML 상세/랜딩 3안
         └── pc_control_worker.py→ Chrome CDP 영구 프로필 + pywinauto/pyautogui (CONFIRM 필수)
```

#### 폴더 구조 (`G:\내 드라이브\AI_Supercomputer\02_Active_Projects\my_jabi\`)

```text
my_jabi/
├── app/
│   ├── server.py           # FastAPI + WebSocket + QR 생성 엔드포인트
│   ├── tray_app.py         # pystray + Alt+Q 글로벌 단축키
│   ├── db.py               # SQLite (tasks, approvals, schedules, audit_logs)
│   ├── policy_guard.py     # AUTO / CONFIRM / DENY 규칙 엔진 (YAML 정책 파일)
│   ├── model_router.py     # Ollama / Gemini API / Claude CLI 라우팅
│   ├── orchestrator.py     # 총괄 비서 + JSON 보고 카드 강제 포매터
│   └── workers/            # 6대 업무 워커 모듈
├── web/                    # 모바일 퍼스트 PWA (React/Vite 또는 경량 HTML+HTMX+Tailwind)
├── policies/
│   └── permissions.yaml    # 허용/승인대기/금지 액션 화이트리스트·블랙리스트
└── scripts/
    └── register_startup.bat# Windows 시작 프로그램 등록
```

#### 단계별 실행 로드맵 (총 2주, 하루 1~2시간 MVP 페이스)
- **Phase 1 (Day 1~3) — 원격 코어 & QR 페어링 MVP**:
  - PC+폰 Tailscale 설치 및 동일 계정 로그인.
  - `server.py` (FastAPI + WebSocket) + 경량 모바일 채팅 UI + 접속 QR 표시 구현.
  - 테스트 완료 기준: 폰에서 `"오늘 블로그 상태 확인해줘"` 한 줄 전송 → PC에서 `daily_health_check.py` 실행 → 폰에 1줄 보고 카드 수신.
- **Phase 2 (Day 4~6) — 3단계 보안 게이트 & 보고 카드 UI**:
  - `policy_guard.py` 구현 (`CONFIRM` 액션 호출 시 DB에 `WAITING_APPROVAL` 저장 후 일시 정지, 폰 승인 버튼 클릭 시 재개).
  - `DENY` 규칙(시크릿 파일, 시스템 삭제, 결제 버튼) 하드 블록 + 모든 실행 로그 `audit_logs` 테이블 기록.
  - 보고 카드 JSON 스키마(`1줄 결과 + 1개 질문 + 원탭 버튼`) & 애매한 줄 질문 UI 완성.
- **Phase 3 (Day 7~10) — 6대 업무 모듈 + Computer Use 연결**:
  - 기존 `personal_blog_publisher`, `remotion_44_examples`, `ComfyUI`를 `workers/` 플러그인으로 연결 (RTX 4060 8GB VRAM 순차 잠금 `gpu_lock` 적용).
  - Gmail/네이버 답장 초안(`CONFIRM` 발송), 카드/정산 엑셀 분류기, 광고 통합 리포트, Chrome CDP 브라우저 워커 연결.
- **Phase 4 (Day 11~14) — **`Alt+Q`** 트레이 앱 + 스케줄러 통합 + 안정화**:
  - `tray_app.py`(시스템 트레이 + `Alt+Q` 숨김) 및 Windows 시작 프로그램 등록.
  - 고정 업무 스케줄러(매일 아침 08:30 브리핑 카드 자동 전송) + 10개 대표 시나리오 회귀 테스트 완료.
---
## 3. 바로 실행해볼 수 있는 다음 액션 체크리스트
- [ ] PC와 스마트폰에 **Tailscale** 설치 및 동일 계정 로그인 (5분, 무료)
- [ ] **경로 선택 확정**: ① 30분 만에 쓸 **n8n Nod**로 먼저 체험할지, ② 취업 포트폴리오 겸용 **`my_jabi`**** Phase 1 MVP**부터 바로 코딩할지 결정
- [ ] `permissions.yaml`에 내 기준 **금지(DENY) 5가지 / 승인필수(CONFIRM) 5가지** 먼저 적어두기
- [ ] Phase 1 첫 테스트 작업 1개 지정: *"폰에서 한 줄 → 내 PC **`daily_health_check.py`** 실행 → 폰에 1줄 보고 카드 반환"*
---
## 4. 참고 출처
- AI 비서 자비(J.A.B.I) 공식 안내 페이지: [https://jabi.pages.dev/](https://jabi.pages.dev/)
- Tailscale 공식 사이트 (무료 개인 VPN): [https://tailscale.com/](https://tailscale.com/)
- n8n Nod 오픈소스 개인 비서 (대안 비교): [https://github.com/n8n-io/nod](https://github.com/n8n-io/nod)
- Anthropic 에이전트 하네스 최적화 가이드: [https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_01_AI에이전트_자동화]] · [[개념_로컬AI_비용최적화]] · [[개념_무인자동화_가드레일]]
- [[12_AI비서_자비_크몽_105만원_수익화실험|AI에게 7일 동안 돈을 벌어 오라고 시키면 얼마나 벌까?]]
- [[08_구형스마트폰_Termux_무료_홈서버|서랍 속 안 쓰는 폰으로 홈서버를 만들어봤습니다 (추가 비용 0원)]]
- [[14_맥미니_AI홈서버_가성비_원격연결|ai 홈서버 맥 미니]]
