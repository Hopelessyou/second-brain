---
updated: 2026-12-16
source: "G:\내 드라이브\AI_Supercomputer\00_Obsidian_Vault\노트북_AI_자동화_전수조사_보고서.md"
tags:
  - 전수조사
  - 최적화
  - 리포트
---

# 🔬 게이밍 노트북(ASUS TUF F17) Antigravity · 로컬 AI · 월페이퍼 전수 조사 및 심층 최적화 보고서

- **감사 일시**: `2026-12-15 05:45 KST`
- **대상 장비**: `ASUS TUF Gaming F17 (FX707VV4)` · `Intel Core i9-13900H (14C/20T)` · `RAM 31.63 GB` · `NVIDIA GeForce RTX 4060 Laptop GPU (8,188 MiB VRAM)`
- **디스크 현황**: `C:\` **409.9 GB 사용 / 65.7 GB 여유** *(위험 구간 근접)* · `G:\` (Google Drive FS) 413.2 GB 사용 / 62.4 GB 여유

> 📚 **지식 베이스 적용**:
> - [21_앤트로픽_단일루프_통합_서브에이전트_최적화.md](file:///C:/Users/USER/.gemini/config/skills/notion-resources-knowledge/references/01_ai_agents/21_앤트로픽_단일루프_통합_서브에이전트_최적화.md) — 미사용 스킬/플러그인 정리(`skill doctor`), 불필요한 에이전트·프로세스 통합(Folding), 비가역적 위험의 하드 가드레일(Deny/Auth) 적용
> - [08_AI_1인기업_자동화_비용최적화.md](file:///C:/Users/USER/.gemini/config/skills/notion-resources-knowledge/references/02_monetization_youtube/08_AI_1인기업_자동화_비용최적화.md) — 작업 난이도별 클라우드↔로컬 AI·규칙 기반 파이썬 라우팅을 통한 쿼터·전기세 런웨이 방어
> - [14_맥미니_AI홈서버_가성비_원격연결.md](file:///C:/Users/USER/.gemini/config/skills/notion-resources-knowledge/references/05_hardware_env/14_맥미니_AI홈서버_가성비_원격연결.md) — 8GB VRAM 물리 한계 내 모델 적재 원칙 및 프라이빗·상시 반복 워커의 하이브리드 분리 전략

---

## 0. 핵심 진단 요약 (Executive Summary)

현재 노트북에는 **5개 계층의 자동화·로컬 AI·대시보드**가 공존하며 상당히 완성도 높은 생태계를 이루고 있으나, 실측 결과 **즉시 조치가 필요한 7대 치명적 병목**이 확인되었습니다.

|    심각도    | 발견 항목                          | 실측 수치 / 현장 증거                                                                                                                                                                                                                                       | 영향                                                                               |
| :-------: | :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------- |
| 🔴 **P0** | **Antigravity 사이드카 공회전 93.8%** | 전체 대화 380건 중 자동화 240건(63.2%), 그중 **225건(93.8%)이 0건/스킵 No-Op** (`notion-resources-auto-research` 단독 174회 중 169회 공회전 = **97.1%**)                                                                                                                     | 클라우드 쿼터·토큰 대량 낭비 + `brain/` 비대화(2.0GB) + 15분마다 구글 드라이브 동기화 부하                    |
| 🔴 **P0** | **무인증 원격 명령 서버 상시 노출**         | [ai_bridge_daemon.py](file:///G:/내%20드라이브/AI_Supercomputer/02_Active_Projects/ai_server/ai_bridge_daemon.py) (`PID 22456`)가 `0.0.0.0:8765`로 열려 있고 **`POST /api/cmd` 인증 없음**. 마지막 실사용은 **44일 전(2026-11-01)**                                         | 동일 Wi-Fi/LAN·Tailscale 망에서 누구나 PowerShell 원격 실행 가능 + 5초마다 `nvidia-smi`/구글드라이브 폴링 |
| 🔴 **P0** | **Nova 봇 중복 실행 + 좀비 스케줄러**     | [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py)가 **PID 19820(05:27)과 PID 3276(05:34) 2개 동시 기동** + 삭제된 `jabi-assistant\bot.py`를 호출하는 `JabiAssistantBot` 태스크 잔존(`LastResult: -1`)                                                                 | Telegram `getUpdates` 충돌 + Windows `SO_REUSEADDR`로 포트 `8766` 이중 점유 + 메모리 2배 소모   |
| 🟠 **P1** | **월페이퍼 GPU 영구 고장 + GPU 수면 방해** | [status_server.py](file:///G:/내%20드라이브/nova-assistant/status_server.py#L154-L167)가 4초마다 `nvidia-smi`를 `timeout=1.5s`로 호출 → Optimus GPU 콜드웨이크 타임아웃으로 **`gpu_ok: false` 영구 실패** + `ai_bridge_daemon`(5초 주기)과 합쳐져 RTX 4060을 **유휴 50°C / 14.9W**로 상시 각성 | 월페이퍼 `GPU --°C` 고장 + 배터리·발열·전력 상시 낭비                                             |
| 🟠 **P1** | **MCP 중복 기동 & 플러그인 51개 스킬 팽창** | `notion`([mcp_config.json](file:///C:/Users/USER/.gemini/config/mcp_config.json)) + `notion_notion`(플러그인) **이중 실행**(노션 툴 48개 중복 로딩) + 미사용 `vercel-plugin` 단독 **38개 스킬** 매 턴 주입                                                                      | 매 Antigravity 대화마다 수천 토큰 시스템 프롬프트 낭비 + Node 프로세스 중복                              |
| 🟠 **P1** | **C 드라이브 용량 고갈 임박 (65.7 GB)**  | `C:\Windows.old`(43.8GB) + 미사용 ComfyUI 모델(~35GB) + 미사용 `codellama:13b`(7.4GB) + `browser_recordings`(1.51GB) = **약 90 GB 즉시 회수 가능**                                                                                                                 | Windows 업데이트/임시 렌더링/가상메모리 병목 위험                                                  |
| 🟡 **P2** | **월페이퍼 정보 구조 왜곡 & I/O 과부하**    | 화면 56%를 유휴 Jarvis 코어가 차지, **취업 4% 🔴 경고**는 탭 4에 은닉, `/todo`·`/watch`·사이드카·에러 큐 미표시. 매 5초 380개 JSONL 전수 스캔(330ms/회) + `Lively.UI.WinUI.exe` 257MB 방치                                                                                                 | 본래 목적(취업 50% 방어 + 운영 관제) 상실 + 불필요한 CPU/RAM(~1.4GB) 소모                            |

---

## 1. 전체 시스템 전수 조사 현황 (5계층 인벤토리)

```mermaid
flowchart TB
    subgraph L1["계층 1: Antigravity 클라우드 & 플러그인"]
        SC["Sidecar 9종 (활성 7 / 비활성 2)"]
        MCP["MCP 6종 (Notion 2중 기동!)"]
        PLG["플러그인 6종 / 스킬 51개 (Vercel 38개!)"]
    end

    subgraph L2["계층 2: Windows 스케줄러 & 시작프로그램"]
        TS_ACT["활성 태스크 5종 (블로그 2 · Nova · FocusHUD · ChatLog 15m)"]
        TS_DEAD["좀비/비활성 4종 (Jabi 깨짐 · 구 PS1 3종)"]
        ST["시작프로그램: ASUS_AI_Supercomputer.vbs · Ollama · Lively"]
    end

    subgraph L3["계층 3: 로컬 AI 엔진 (RTX 4060 8GB)"]
        OL["Ollama :11434 (qwen2.5:7b · gemma4 9.6G · codellama 13b)"]
        WH["faster-whisper large-v3-turbo (격리 서브프로세스)"]
        CF["ComfyUI 온디맨드 :8188 (53GB / Juggernaut-XL만 사용)"]
        CDX["Codex CLI/App (Ollama gemma4 연동 · 11/04 이후 미사용)"]
    end

    subgraph L4["계층 4: 로컬 봇 & 데몬"]
        NOVA["Nova bot.py (중복 2개 실행!) + SQLite + :8766"]
        BRIDGE["ai_bridge_daemon.py (:8765 무인증 · 11/01 이후 미사용)"]
    end

    subgraph L5["계층 5: 데스크톱 관제 UI"]
        LIV["Lively Wallpaper (WebView2 24개+ · ~1.4GB RAM)"]
        FHUD["focus_hud.py (미실행 · 세션% 기준 불일치)"]
    end

    SC -->|"240회 중 225회 No-Op"| L1
    NOVA --> OL
    NOVA --> WH
    NOVA -->|"http://127.0.0.1:8766"| LIV
    NOVA -.->|"agy_runtime.json (재기동 시 만료 위험)"| L1
    SC -->|"comfyui_image_gen.py"| CF
    BRIDGE -->|"5초마다 nvidia-smi + GDrive"| OL
    NOVA -->|"4초마다 nvidia-smi (1.5s 타임아웃)"| LIV
```

### 1-1. Antigravity Sidecar 9종 전수 감사 (실측 로그 기준)

| 사이드카                             | 상태 (`config.json`) | 실행 주기 (KST)              | 실측 누적 실행 | No-Op (공회전) |    낭비율    | 비고 / 핵심 문제                                              |
| :------------------------------- | :----------------: | :----------------------- | :------: | :---------: | :-------: | :------------------------------------------------------ |
| `notion-resources-auto-research` |        ✅ 활성        | **매시간 정각 (`0 * * * *`)** | **174회** |  **169회**   | **97.1%** | 24회/일 클라우드 LLM 기동. 1MB 로그, 대화 목록 오염 주범                  |
| `notion-youtube-summarizer`      |        ✅ 활성        | 6시간마다 (`0,6,12,18시`)     |   28회    |     27회     | **96.4%** | 신규 영상이 없어도 매일 4회 풀 컨텍스트 세션 생성                           |
| `notion-knowledge-sync`          |        ✅ 활성        | 매일 `22:00`               |   22회    |     21회     | **95.5%** | 신규 `보관` 항목이 없어도 매일 세션 기동 (`SKILL.md`는 6h로 오기)           |
| `daily-blog-draft-generator`     |        ✅ 활성        | 매일 `07:30`               |    7회    |     6회      | **85.7%** | 미사용 뉴스 없거나 초안 2건 누적 시 스킵 (프롬프트만 5,201자)                 |
| `youtube-trend-collector`        |        ✅ 활성        | 매일 `05:30`               |    9회    |     2회      |   22.2%   | Python 수집 후 후보 필터링·Notion 등록을 클라우드 LLM이 수행              |
| `notion-to-blog-publisher`       |        ✅ 활성        | 매일 `18:00`               |    3회    |      -      |     -     | Notion `상태=블로그` 항목을 원고화 + 네이버/티스토리 발행                   |
| `weekly-blog-analytics-feedback` |        ✅ 활성        | 매주 월 `06:30`             |    2회    |      -      |     -     | 주간 SEO 분석 + `주간_전략_승인` 시트 등록 (고부가가치·적정)                 |
| `daily-blog-health-check`        |       ⏸ 비활성        | *(Windows 스케줄러 이전)*      |    1회    |      -      |     -     | `21:00` 순수 Python(`daily_health_check.py`)으로 이미 성공적 이관됨 |
| `daily-naver-blog-publisher`     |       ⏸ 비활성        | *(Windows 스케줄러 이전)*      |   16회    |      -      |     -     | `08:17` 순수 Python(`publish_personal.py`)으로 이미 성공적 이관됨   |

> [!IMPORTANT]
> **12/12에 `DailyBlogHealthCheck`와 `DailyNaverBlogPublisher`를 Antigravity Sidecar에서 순수 Python Windows 스케줄러로 전환한 것은 매우 훌륭한 최적화였습니다.** 나머지 5개 공회전 사이드카에도 동일한 **"Python 사전 게이트(Pre-Gate) + 로컬 AI 이관"** 패턴을 확장해야 합니다.

---

### 1-2. Antigravity MCP · 플러그인 · 스킬 팽창 감사

| 구분 | 구성 요소 | 현재 상태 | 문제점 및 토큰/리소스 낭비 |
| :--- | :--- | :--- | :--- |
| **MCP (중복!)** | `notion` ([mcp_config.json](file:///C:/Users/USER/.gemini/config/mcp_config.json)) + `notion_notion` (플러그인) | **2개 동시 실행 (`PID 13344`, `PID 2724`, 총 92MB)** | 완전히 동일한 `@notionhq/notion-mcp-server` 24개 도구가 **48개로 중복 등록**. 또한 `mcp_config.json`에 Notion 토큰과 Stitch API 키가 평문 하드코딩됨 |
| **MCP (커스텀)** | `desktop-computer-use` (`PID 16924`, 31MB), `youtube-transcript` (`PID 26244`, 57MB), `stitch`, `supabase_mcp` | 상시 대기 | `supabase_mcp`는 33개 도구 스키마를 상시 주입 중 (현재 활성 Supabase 프로젝트 부재) |
| **플러그인 스킬** | 총 **51개 스킬** (사용자 1 + 플러그인 50) | **`vercel-plugin` 단독 38개!** (`notion` 7, `supabase` 2, `gdrive` 1, `gsheets` 1, `youtube-studio` 1) | 현재 최우선 과제(취업·블로그·유튜브·노바)와 무관한 Vercel 38개 스킬 + 서브에이전트 3종이 **매 대화 첫 턴 시스템 프롬프트에 무조건 로드됨** |

---

### 1-3. Windows 작업 스케줄러 & 시작프로그램 감사

| 이름                             | 위치     | 상태 / 최근 결과                     | 실행 대상                                                                                                                             |                판정                 |
| :----------------------------- | :----- | :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------: |
| `DailyNaverBlogPublisher`      | 스케줄러   | ✅ Ready / `0` (12/14 08:17)    | `run_daily_publisher.ps1` → 순수 Python 발행                                                                                          |            **유지 (우수)**            |
| `DailyBlogHealthCheck`         | 스케줄러   | ✅ Ready / `0` (12/14 21:00)    | `run_daily_health_check.ps1` → 순수 Python 점검                                                                                       |            **유지 (우수)**            |
| `Antigravity_ChatLog_Sync`     | 스케줄러   | ✅ Ready / `0` (15분마다)          | [sync_chat_logs.ps1](file:///G:/내%20드라이브/AI_Supercomputer/0_AI_Bridge/sync_chat_logs.ps1)                                         | **주기 완화 (15m→1h/4h) + 자동화 로그 제외** |
| `NovaAssistantBot`             | 스케줄러   | ⚠️ Ready / **`-1`** + 중복 2개 기동 | [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py)                                                                               |    **단일 인스턴스 락(Mutex) 추가 필수**     |
| `AntigravityFocusHUD`          | 스케줄러   | ⚠️ Ready (로그온 트리거 / 현재 미실행)    | [focus_hud.py](file:///C:/Users/USER/.gemini/config/focus_hud.py)                                                                 |       **월페이퍼로 통합 후 제거 권장**        |
| `JabiAssistantBot`             | 스케줄러   | ❌ Ready / **`-1` (폴더 없음!)**    | `G:\내 드라이브\jabi-assistant\bot.py`                                                                                                 |             **즉시 삭제**             |
| `DailyBlogDraftGenerator` 외 2종 | 스케줄러   | ⏸ Disabled (미실행 10~41회 누적)     | 구 `agy.exe` PS1 래퍼 3종                                                                                                             |     **정리 또는 Python 게이트용 재활용**     |
| `ASUS_AI_Supercomputer.vbs`    | 시작폴더   | ❌ **실행 중 (`PID 22456`)**       | [ai_bridge_daemon.py](file:///G:/내%20드라이브/AI_Supercomputer/02_Active_Projects/ai_server/ai_bridge_daemon.py) (ComfyUI python 사용!) |   **중지/제거 또는 Nova로 통합 (보안 P0)**   |
| `Ollama.lnk` / `Lively`        | 시작폴더/앱 | ✅ 실행 중                         | `ollama serve` (`:11434`) / Lively (`:8766`)                                                                                      |          **유지 + 경량화 설정**          |

---

### 1-4. 로컬 AI 스택 전수 조사 (RTX 4060 8GB VRAM 기준)

#### ① Ollama 설치 모델 현황 (`20.17 GB`)

| 모델명                  |     크기     | 파라미터 / 양자화                   | 기능                             |          RTX 4060 (8GB VRAM) 적합성          | 진단 및 조치                                                      |
| :------------------- | :--------: | :--------------------------- | :----------------------------- | :---------------------------------------: | :----------------------------------------------------------- |
| `qwen2.5:7b`         | **4.7 GB** | 7.6B · Q4_K_M · 32K          | Completion, Tools              | 🟢 **100% VRAM 적재** *(16K ctx 포함 ~6.3GB)* | **주력 유지** (JSON·도구 호출·요약·교정 최적)                              |
| `gemma4:latest`      | **9.6 GB** | 8.0B 멀티모달 · Q4_K_M · 131K    | Vision, Audio, Tools, Thinking |       🔴 **VRAM 초과 (CPU 오프로드 발생)**        | 8GB VRAM에서 속도 급감. 실사용 시 **`gemma4:e4b`(또는 `e2b`)** 경량 모델로 교체 |
| `gpt-5.6-sol:latest` | *(공유 0B)*  | `gemma4:latest` 동일 해시 별칭     | Codex CLI 우회용                  |       🟡 미사용 (11/04 이후 Codex 기록 없음)       | Codex 미사용 시 `ollama rm`으로 정리                                 |
| `codellama:13b`      | **7.4 GB** | 13B · Q4_0 · 16K (Llama2 세대) | Completion 전용 (Tools 없음)       |           🔴 **VRAM 초과 + 구세대**            | **즉시 삭제 (+7.4 GB 회수)**                                       |

#### ② Nova 로컬 AI 비서 ([[NOVA_SYSTEM_GUIDE|nova-assistant]]) 실측 감사
- **강점 (매우 잘 설계됨)**:
  - 텔레그램 원격 제어 + SQLite 영속 기억 + 3색 HITL 승인 게이트(GREEN/YELLOW/RED) + ReAct 자율 도구 10종 + 로컬 노션 RAG(70건) + `faster-whisper (large-v3-turbo)` 격리 서브프로세스 + `video_pipeline.py` NVENC(`h264_nvenc`) 지원 + 3인 콘텐츠 공장 디스크 체크포인트(`resume`).
- **발견된 코드·운영 결함 8건**:
  1. **싱글톤 락 부재**: `bot.py`에 PID/Mutex 락이 없고 `status_server.py`가 `allow_reuse_address = True`를 사용하여 Windows에서 **동일 포트 `8766`과 Telegram 폴링에 2개 프로세스(`PID 19820`, `PID 3276`)가 동시 충돌 실행**.
  2. **`memory.py` 메서드 중복 정의**: [memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py#L651-L723)와 [memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py#L783-L855)에 `session_key`, `get_active_project`, `switch_project`, `list_projects` 4개 메서드가 완전히 중복 선언됨.
  3. **`video_editor.py` CPU 인코딩 방치**: `video_pipeline.py`(`/edit`)는 `h264_nvenc`로 개선됐으나 [video_editor.py](file:///G:/내%20드라이브/nova-assistant/video_editor.py#L94-L99)(`/cut`, `/autocut`)는 여전히 CPU `libx264` 하드코딩.
  4. **자가 치유(`agy_bridge.py`) 실전 미작동**: `agy_inbox/`의 `error_1.json`, `error_2.json` 2건이 `PENDING` 방치. Antigravity 재시작 시 변경되는 `agy_runtime.json`에 의존하는 구조적 취약성 (`agy.exe` CLI 폴백 없음).
  5. **구 경로 & 빈 DB 잔존**: 활성 DB(`C:\Users\USER\.jabi\jabi.db`) 내 `factory_jobs #1` 경로가 삭제된 `G:\내 드라이브\jabi-assistant\drafts\...`를 가리키고 있고, `G:\내 드라이브\nova-assistant\jabi.db`(49KB 빈 파일)가 구글 드라이브에 방치됨.
  6. **신규 자율 기능 미활성**: DB 실측 결과 `user_profile_facts: 0건`, `tasks: 0건`, `watchers: 0건` — 구축한 B안 기능에 아직 시드 데이터(프로필·취업 워처·할일)가 비어 있음.
  7. **RAG 단순 키워드 한계**: [rag.py](file:///G:/내%20드라이브/nova-assistant/rag.py)가 2글자 접두/접미 집합 매칭만 수행(동의어·의미 검색 불가, 본문 상위 2,500자만 색인, 파일 변경 시 런타임 재로드 안 됨).
  8. **모든 일반 대화에 2단계 Reviewer 강제 호출**: `len(reply) >= 80`이면 `qwen2.5:7b`를 매 턴 2회 호출 → 응답 지연 2배 증가(가벼운 질문은 단일 패스로 충분).

#### ③ ComfyUI (`52.99 GB`) & 영상/가상환경
- [comfyui_image_gen.py](file:///G:/내%20드라이브/AI_Supercomputer/02_Active_Projects/personal_blog_publisher/comfyui_image_gen.py#L35)는 온디맨드 기동·종료 방식으로 VRAM 반환이 매우 깔끔하며, **`Juggernaut-XL_v9_RunDiffusionPhoto_v2.safetensors` (6.62 GB) 1종만 사용**합니다.
- 반면 `ComfyUI\models` 내 나머지 **~35 GB**(`8StepsCreartHyperFlux` 11.08GB, `coffeemixV1Royal` 9.18GB, `speciosaRealistica` 6.62GB, ControlNet/IPAdapter/LivePortrait 등)는 현재 어떤 자동화에서도 참조하지 않는 유휴 파일입니다.

---

## 2. 로컬 AI 이관 및 클라우드↔로컬 하이브리드 라우팅 전략

> 핵심 원칙 ([08_AI_1인기업_자동화_비용최적화.md](file:///C:/Users/USER/.gemini/config/skills/notion-resources-knowledge/references/02_monetization_youtube/08_AI_1인기업_자동화_비용최적화.md)): **"LLM이 아예 필요 없는 감시·폴링은 Python(0원)으로, 정형 분류·요약·초안은 로컬 RTX 4060(0원)으로, 클라우드 Antigravity(Gemini 4)는 오직 고난도 추론·웹 리서치·취업 전략에만 집중 투입한다."**

### 2-1. 작업별 이관 매트릭스 (4-Tier Routing)

| 계층 | 담당 엔진 | 비용 | 이관/유지 대상 작업 | 기대 효과 |
| :---: | :--- | :---: | :--- | :--- |
| **Tier 0**<br>**규칙 엔진** | 순수 Python<br>*(Windows 스케줄러 / Nova 루프)* | **토큰 0원** | ① Notion DB 변경 감지 게이트 (`상태=조사`, `상태=수집됨`, `상태=보관`, `상태=블로그`)<br>② 네이버 블로그 발행 (`publish_personal.py`) · 상태 점검 (`daily_health_check.py`) *(완료)*<br>③ 유튜브 후보 메타데이터 수집 (`youtube_trend_collector.py`)<br>④ Antigravity 대화 로그 동기화 (`sync_chat_logs.ps1` — 자동화 세션 필터링) | **Sidecar 공회전 225건 → 0건 (93.8% 낭비 원천 제거)** |
| **Tier 1**<br>**로컬 AI** | Ollama `qwen2.5:7b` (4.7GB)<br>+ `faster-whisper`<br>+ `ComfyUI SDXL` | **클라우드 0원**<br>*(전기세만)* | ① **유튜브 트렌드 후보 필터링 & 점수화** (`youtube-trend-collector`의 6단계 평가 → `qwen2.5:7b` JSON 모드로 100% 이관)<br>② **유튜브 자막 1차 요약 + 메타데이터 태깅 + 소크라테스 질문 생성** (`notion-youtube-summarizer` → Python이 `youtube_transcript_api` + Notion API 직접 호출 + 로컬 LLM 요약)<br>③ **노션 `보관` → Markdown 정규화 & `sync_manifest.json` 동기화** (`notion-knowledge-sync` → Python + 로컬 LLM 정제 100% 이관)<br>④ **Nova 텔레그램 비서** (일상 대화, RAG, `/todo`, `/watch` 공고 1차 필터링, `/factory` 초안, `/edit`·`/autocut` 영상 편집)<br>⑤ **블로그 이미지 생성** (`ComfyUI` 온디맨드 SDXL 유지) | **매일 5~6회 클라우드 세션 완전 제거** · 일일 백그라운드 토큰 소모 **~85% 절감** |
| **Tier 2**<br>**하이브리드** | Python/로컬 1차 처리<br>→ 조건 충족 시만<br>Antigravity(`agy.exe` / Sidecar) | **필요 시만 과금** | ① **`notion-resources-auto-research`**: Python 워처가 2시간마다 Notion REST API(`상태=조사`)만 조회(0토큰) → **1건 이상 있을 때만** `agy.exe` 호출해 웹 심층 조사 수행<br>② **`daily-blog-draft-generator`**: Python이 시트 미사용 뉴스·초안 재고 확인(0토큰) → 조건 충족 시에만 실행 (향후 초안은 로컬, 최종 SEO 제목/톤 검수만 클라우드)<br>③ **`notion-to-blog-publisher`**: Python이 `상태=블로그` 확인 후 있을 때만 원고 생성 호출<br>④ **Nova `/watch` 채용 공고**: 로컬 1차 스캔·매칭 → 적합도 높은 공고만 `/pro`로 이력서 맞춤 지원서 정밀 작성<br>⑤ **Nova 자가 치유 & `/pro`**: `agy_runtime.json` 실패 시 `agy.exe` CLI 자동 폴백 | **공회전 0%** 유지하면서 **웹 검색·고품질 글쓰기·코드 수정 품질 100% 보존** |
| **Tier 3**<br>**클라우드 전용** | Antigravity<br>*(Gemini 4 Neon / Argon)* | 유료 쿼터 집중 투자 | ① **취업 준비 (최우선 50% 목표)**: 이력서·포트폴리오 고도화, 모의 면접, 기업 분석<br>② **주간 블로그 전략 분석** (`weekly-blog-analytics-feedback`, 주 1회)<br>③ **복잡한 아키텍처 설계·멀티파일 코드 리팩토링·디버깅**<br>④ **Nova 최종 검수(AGY Gate) 및 고난도 사진/문서 분석** | 한정된 클라우드 쿼터와 사용자 에너지를 **취업·고부가가치 의사결정**에 몰아주기 |

### 2-2. 8GB VRAM 최적화 로컬 모델 포트폴리오 재편안

| 슬롯 | 변경 전 (20.17 GB) | 변경 후 권장 (~11.5 GB, **-8.7 GB 절감**) | 용도 |
| :--- | :--- | :--- | :--- |
| **주력 (일상/도구/요약)** | `qwen2.5:7b` (4.7 GB) | `qwen2.5:7b` (4.7 GB) **유지** | Nova 비서, JSON 도구 호출, 유튜브 자막 요약/교정, 트렌드 필터링 (100% VRAM 적재) |
| **멀티모달/추론 보조** | `gemma4:latest` (9.6 GB, VRAM 초과) + `gpt-5.6-sol` 별칭 | `gemma4:e4b` (약 5~6 GB급, 8GB VRAM 완전 적재) *(필요 시 교체)* | 사진/캡처 로컬 1차 분석(지금은 사진도 무조건 AGY 위임 중!), 사고(Thinking) 모드 작업 |
| **임베딩 (RAG 고도화)** | *(없음 — 2글자 키워드 매칭)* | `nomic-embed-text` (0.3 GB) 또는 `bge-m3` (1.2 GB) | 노션 지식베이스 70건 + 이력서/포트폴리오 **시맨틱 벡터 RAG** 업그레이드 |
| **삭제 대상** | `codellama:13b` (7.4 GB) + `gpt-5.6-sol` | **영구 삭제** | 구세대 + 8GB VRAM 초과 + 7개월 미사용 |

---

## 3. 라이브 월페이퍼 (`wallpaper.html` + `status_server.py`) 심층 진단 및 개선안

### 3-1. 현재 월페이퍼의 8가지 구체적 문제점

1. **공간 배분 왜곡 (정보 밀도 실패)**: 우측 62% 워크스페이스의 **상단 56% 전체**를 하루 중 99% `STANDBY` 상태인 장식용 방사형 Jarvis 코어 + 정적 4개 위성 카드가 점유하고 있습니다.
2. **가장 중요한 경고(취업 4% 🔴)가 탭 4에 숨겨짐**: 현재 7일 실측 비율이 **취업 4% (목표 50%) · 자동화 50% (목표 15%) · 기타 39% (목표 5%)**로 심각한 적신호인데, 기본 탭(`LIVE FLOW`)에 가려져 바탕화면을 봐도 전혀 보이지 않습니다.
3. **`GPU --°C` 영구 고장 + 전력 낭비**: `status_server.py`가 4초마다 `nvidia-smi`를 `timeout=1.5s`로 호출해 Optimus GPU 콜드웨이크 타임아웃이 반복 발생(`gpu_ok: false`).
4. **지표 불일치 (`focus_hud.py` vs `wallpaper.html`)**: `focus_hud.py`는 **세션 수 기준**(취업 6%, 자동화 33%)이고, `status_server.py`는 **턴 수 기준**(취업 4%, 자동화 50%)으로 같은 "7일 할당제"가 서로 다른 숫자를 표시합니다.
5. **실제 운영 핵심 데이터 5종 완전 누락**:
   - Nova의 신규 **할일/마감(`tasks`)** 및 **채용 워처(`watchers`)** 현황
   - **오늘 블로그 자동 발행/헬스체크 결과** (`daily_health_latest.json`, 오늘 발행 URL)
   - **Antigravity Sidecar 7종 상태** (최근 실행 시각 / 에러 여부)
   - **미처리 에러 큐** (`agy_tasks` PENDING 2건 — 현재 타임아웃 에러가 쌓여도 월페이퍼엔 0건처럼 보임!)
   - **C 드라이브 잔여 용량 경고** (현재 65.7 GB)
6. **과도한 폴링 & 디스크 I/O 폭주**:
   - `wallpaper.html`: **매 1초마다** `/api/status` 폴링 + 매초 `innerHTML` 전체 DOM 재조립.
   - `status_server.py`: **매 5초마다** `compute_balance()`로 **380개 `transcript.jsonl` 파일을 디스크에서 전수 파싱**(실측 **330ms/회**, 하루 17,280회 = CPU/디스크 낭비).
7. **보안/안정성 결함**: `wallpaper.html`이 `m.content`, `it.title`, `j.topic`을 이스케이프 없이 `innerHTML`에 직접 삽입(XSS 취약).
8. **Lively Wallpaper 메모리 낭비 (~1.4 GB)**: 설정창 프로세스 `Lively.UI.WinUI.exe`(257.5 MB)가 닫히지 않고 상주 중이며, `WallpaperLayout.json`에 만료된 원격 모니터(`DISPLAY97` 2880x1800)와 노트북 패널(`DISPLAY1` 2560x1440) 2개 항목이 모두 `isStale: true`로 꼬여 있음.

---

### 3-2. 월페이퍼 v2 개편 설계안: **"Daily Command Center HUD"**

> 사용자의 **공간지각 상위 1%** 강점을 살려, "예쁘지만 99% 멈춰 있는 장식" 대신 **"바탕화면을 1초만 봐도 오늘의 취업 진도 · 할일 · 자동화 건강 · 로컬 AI 가동 상태를 한눈에 장악하는 실전 관제판"**으로 재설계합니다.

```text
┌──────────────────────┬─────────────────────────────────────────────────────────────┐
│                      │ [1] 상단 알람 & 포커스 스트립 (상시 노출 — 숨김 금지!)      │
│                      │  🔴 취업 4%/50% [▓░░░░░░░░░] | 자동화 50% | D-Day / 12/15   │
│                      │  ● TG  ● Ollama  ● AGY  ● Sidecars 7/7  💾 C: 65.7G  05:45 │
│                      ├──────────────────────────────┬──────────────────────────────┤
│   좌측 35%           │ [2A] 🎯 오늘의 취업 & 할일    │ [2B] 🤖 로컬 AI & 파이프라인 │
│   순수 블랙 여백     │  (Nova tasks + watchers)     │  (컴팩트 상태 코어 + 4단계바) │
│   (바탕화면 아이콘   │  • #1 [job] 이력서 수정 D-3   │  ◉ IDLE / WORKING (실시간)    │
│    전용 보호 구역)   │  • 👁️ 채용 워처 2개 감시 중   │  [1 조사]─[2 작성]─[3 QA]─[4 승인]│
│                      │  • ⚠️ AGY 에러/승인 대기: 2건  │  VRAM 0.0/8G (SLEEP/50°C)    │
│                      ├──────────────────────────────┴──────────────────────────────┤
│                      │ [3] 하단 실전 관제 탭 (Zero-Scroll · 기본 탭: OPS OVERVIEW) │
│                      │  [OPS & 자동화] [승인/에러 (2)] [콘텐츠/블로그] [로그/통계] │
│                      │  • 05:30 트렌드 발굴  ✅ (05:30)  • 08:17 블로그 발행  ⏳   │
│                      │  • 07:30 뉴스 초안    ⏳          • 21:00 헬스체크     ✅   │
│                      │  • 09:00 Nova 브리핑  ⏳ (3h15m)  • 22:00 노션 지식화  ✅   │
│                      ├─────────────────────────────────────────────────────────────┤
│                      │ [4] 퀵 액션 바 (2회 클릭 확인)                              │
│                      │  [🧹 VRAM 비우기] [🔎 워처 스캔] [🧹 대화 초기화] [🔄 재시작] │
└──────────────────────┴─────────────────────────────────────────────────────────────┘
```

#### 월페이퍼 v2 핵심 변경 명세 (백엔드 + 프론트엔드)

| 영역 | 현재 (v1) | 개선안 (v2) | 기대 효과 |
| :--- | :--- | :--- | :--- |
| **상단 포커스 바** | 탭 4에 은닉 (`focus_hud.py` 별도 창 중복) | **최상단 상시 고정 스트립** (세션%/턴% 동시 표기 + 목표선 표시) → `focus_hud.py` 폐기 가능 | 취업 50% 목표 이탈 즉시 인지 + 불필요한 Tkinter 프로세스 제거 |
| **코어 시각화** | 화면 56% 고정 점유 (유휴 시 공간 낭비) | **적응형 컴팩트 카드(높이 28%)**: 평소엔 할일·워처·블로그 현황과 2열 배치, 작업(`WORKING`) 시에만 네온 프로그레스 강조 | 정보 밀도 2.5배 향상, 한눈에 오늘 할 일과 자동화 현황 파악 |
| **자동화 & 블로그 관제** | 미표시 (Nova 정보만 표시) | `sidecar_data/*/events`, `daily_health_latest.json`, `daily-naver-blog-publisher/logs/latest.log`, `agy_tasks` 에러 큐 자동 통합 표시 | 아침에 로그 파일 열지 않고도 **오늘 블로그 발행·검색 노출·사이드카 이상** 즉시 확인 |
| **GPU/전력 최적화** | 4초마다 `nvidia-smi` (`timeout=1.5s` 실패 + 15W 낭비) | ① `pynvml`(또는 `timeout=3.5s`) 적용 + **폴링 주기 30초(작업 중일 때만 5초)**<br>② Ollama `/api/ps`로 모델 미적재 시 `nvidia-smi` 호출 자체를 생략하고 `GPU: SLEEP (0W)` 표시 | **`gpu_ok` 100% 복구 + 노트북 유휴 전력 ~10~14W 절감 & 팬 소음 감소** |
| **백엔드 캐시 계층화** | 매 1초 HTTP 폴링 / 매 5초 380개 JSONL 전수 스캔 | ① 프론트 폴링: `WORKING` 시 1.5초, `IDLE` 시 **5초** (또는 SSE 푸시)<br>② `compute_balance()` 캐시: **60초 주기 + 파일 `mtime` 변경 시에만 재파싱**<br>③ `C:\` 잔여 용량 캐시: **5분 주기** | 백그라운드 디스크 I/O **98% 감소** (하루 17,280회 → 필요 시만 스캔) |
| **보안 & 상호작용** | Raw `innerHTML` (XSS 취약), 버튼 2개뿐 | `escapeHtml()` 전면 적용 + **`VRAM 비우기` / `워처 즉시 스캔`** 원클릭 버튼 추가 | 렌더링 안전성 확보 + 바탕화면에서 즉시 제어 가능 |
| **Lively 설정** | `Lively.UI.WinUI.exe` 257MB 상주 + 만료 디스플레이 2개 | UI 창 자동 종료 + `WallpaperLayout.json` 초기화(현재 주 모니터 1개만 바인딩) + `AppFocusPause`/`BatteryPause` 최적화 | RAM **300~500 MB 즉시 절감** |

---

## 4. 심층 최적화 과제 전수 정리 (카테고리별)

### 4-1. 보안 및 안정성 (P0 — 최우선)
1. **[ai_bridge_daemon.py](file:///G:/내%20드라이브/AI_Supercomputer/02_Active_Projects/ai_server/ai_bridge_daemon.py) (`:8765`) 처리**:
   - 마지막 사용일이 **2026-11-01**이며, 현재 기능(원격 PC 제어·Ollama 실행)이 **Nova 텔레그램 봇(허가된 User ID + RED 승인 게이트)**에 의해 더 안전하게 완벽 대체되었습니다.
   - **권장**: `ASUS_AI_Supercomputer.vbs` 시작프로그램 제거 및 데몬 중지. *(만약 갤럭시북 웹 대시보드가 꼭 필요하다면 `127.0.0.1` 또는 Tailscale IP 전용 바인딩 + Bearer 토큰 인증 추가 + `POST /api/cmd` 비활성화 + 5초 `nvidia-smi` 루프 60초 완화 필수)*
2. **Nova 봇 단일 인스턴스 강제 (Windows Named Mutex)**:
   - `bot.py` 시작 최상단에 `ctypes.windll.kernel32.CreateMutexW(None, False, "Global\\NovaAssistantBotMutex")` + 기존 프로세스 감지 시 즉시 종료 적용.
   - `status_server.py`에서 `allow_reuse_address = False` (Windows `SO_EXCLUSIVEADDRUSE`)로 포트 `8766` 이중 바인딩 원천 차단.
3. **시크릿 노출 정리**:
   - [mcp_config.json](file:///C:/Users/USER/.gemini/config/mcp_config.json)의 중복 `notion` 서버 항목 제거(플러그인 `notion` 1개로 일원화 → 평문 `NOTION_TOKEN` 제거 + Node 프로세스 1개 절감 + 중복 24개 툴 제거).

### 4-2. Antigravity 토큰·컨텍스트·속도 최적화 (P1)
1. **미사용 플러그인 비활성화 (`config.json`)**:
   - `vercel-plugin` (38개 스킬 + 3개 서브에이전트) 및 `supabase` (2개 스킬 + 33개 MCP 도구)를 당장 쓰지 않는 동안 비활성화 → **매 대화 첫 턴 시스템 프롬프트 대폭 슬림화 및 응답 속도 향상**. *(필요할 때 1초 만에 재활성화 가능)*
2. **Sidecar 공회전 93.8% 제거 (Python Pre-Gate Wrapper)**:
   - `notion-resources-auto-research` (174회 중 169회 공회전), `notion-youtube-summarizer` (28회 중 27회), `notion-knowledge-sync` (22회 중 21회), `daily-blog-draft-generator` (7회 중 6회)를 **Windows 스케줄러 → 초경량 Python Gate 스크립트(Notion/GSheets API 직접 1회 조회, 0토큰)**로 감싸고, **실제 처리 대상이 1건 이상일 때만** 로컬 Ollama 또는 `agy.exe` 호출!
3. **`Antigravity_ChatLog_Sync` 최적화**:
   - 현재 15분마다(96회/일) 380개 대화를 순회해 Google Drive에 업로드 중이며, 그중 **63.2%가 사이드카 자동화 공회전 로그**입니다.
   - 동기화 주기를 **1~2시간**으로 완화하고, `AUTO_PREFIXES`(사이드카 자동 실행 대화)를 동기화 대상에서 제외하면 Google Drive 쓰기/네트워크 트래픽 **80% 이상 감소**.

### 4-3. 로컬 AI 파이프라인 코드 최적화 (P1~P2)
1. **Nova `video_editor.py` NVENC 통일**: `video_pipeline.py`의 `_run_ffmpeg_encode`(`h264_nvenc` 우선 + `libx264` 폴백)를 공용 유틸로 추출해 `/cut`, `/autocut`도 RTX 4060 하드웨어 가속(3~5배 속도 향상).
2. **Nova `agy_bridge.py` 영구 안정화**: `agy_runtime.json` HTTP 호출 실패 시 `C:\Users\USER\.gemini\bin\agy.exe` CLI로 자동 폴백하도록 보강 → Antigravity 재시작 후에도 `/pro` 및 자가 치유 100% 작동.
3. **Nova `llm.py` Reviewer 조건 정교화**: 단순 잡담·단답(GREEN 일반 대화)에서는 Reviewer 2차 호출을 건너뛰고, `YELLOW`/`RED`/RAG 문서 참조/`/factory`일 때만 2단계 검수 실행 → 체감 응답 속도 **~1.8배 향상**.
4. **Nova `memory.py` 정리 + 시드 데이터 주입**: 중복 메서드 4개 제거, Google Drive 내 빈 `nova-assistant/jabi.db` 삭제, `factory_jobs #1` 깨진 경로 정리, `/remember`에 핵심 취업 프로필·이력서 강점 초기 등록.

### 4-4. 디스크 공간 회수 계획 (`C:\` 여유 65.7 GB → **~150+ GB 확보**)

| 대상 경로 | 현재 점유 | 회수 가능량 | 위험도 | 조치 방법 |
| :--- | :---: | :---: | :---: | :--- |
| `C:\Windows.old` | **43.80 GB** | **~43.8 GB** | 🟢 안전 | Windows 디스크 정리(`cleanmgr` → 이전 Windows 설치 정리, 11/15 업그레이드 잔여분) |
| `ComfyUI_windows_portable\ComfyUI\models` | **52.99 GB** | **~30~35 GB** | 🟡 확인 후 | `Juggernaut-XL_v9`(6.62GB) 외 미사용 체크포인트 3종(Flux 11.1GB · coffeemix 9.2GB · speciosa 6.6GB 등) 외장/삭제 |
| `C:\Users\USER\.ollama` | **20.17 GB** | **~7.4~11 GB** | 🟢 안전 | `codellama:13b`(7.4GB) 즉시 삭제, `gemma4:latest`(9.6GB) 경량화 교체 |
| `C:\Users\USER\.gemini\antigravity\browser_recordings` | **1.51 GB** | **~1.5 GB** | 🟢 안전 | 30일 이상 오래된 브라우저 녹화 파일 정리 |
| `C:\Users\USER\AppData\Local\Temp` | **2.33 GB** | **~2.0 GB** | 🟢 안전 | 오래된 임시 파일 정리 |
| **합계** | **120.8 GB** | **약 85~93 GB 회수** | — | **`C:\` 여유 공간 65.7 GB → 150+ GB로 쾌적화** |

---

## 5. 의사결정 레드팀 분석 & A/B/C 실행 전략 비교

### 5-1. 놓치기 쉬운 맹점 & 실패 시나리오 3가지 (Red-Team)

> [!WARNING]
> **"최적화 자체가 또 다른 자동화 늪(자동화 비율 50% 초과)이 되지 않도록 반드시 경계해야 합니다."**

1. **실패 시나리오 ① — '취업 시간 잠식' 역설 (가장 치명적!)**:
   - 현재 7일 실측 **취업 4% vs 자동화 50%** 상태이며, 오늘(`2026-12-15`)은 서울 반전세 만료·본가 이주 시점입니다.
   - 만약 모든 Sidecar를 한꺼번에 로컬 Ollama 파이프라인으로 재개발하다가 2~3일을 쓰면, **토큰 몇 천 원 아끼려다 최우선 과제인 취업 준비 골든타임을 날리는 최악의 ROI 역전**이 발생합니다.
   - **방어선**: P0 보안·버그 정리(15~20분)만 즉시 처리하고, 나머지 이관·월페이퍼 개편은 하루 **최대 1시간 타임박스** 내 단계적 실행!
2. **실패 시나리오 ② — 7B 로컬 모델 이관 시 품질 급락 (블로그 저품질/노션 오염)**:
   - `qwen2.5:7b`는 요약·분류·JSON 추출엔 탁월하지만, **네이버 블로그 SEO 장문 원고**나 **복잡한 웹 리서치 보고서**를 전담시키면 반복 문장·환각·어색한 번역투가 발생해 애써 키운 네이버 블로그 노출이 떨어질 위험이 큽니다.
   - **방어선**: **조회/필터링/1차 요약(Tier 0~1)**만 로컬로 넘기고, **최종 대외 발행 원고(블로그 본문)와 심층 웹 리서치**는 반드시 Python 게이트 뒤에 **클라우드 모델**을 유지합니다.
3. **실패 시나리오 ③ — 로컬 GPU(RTX 4060 8GB) 동시 경합 OOM**:
   - 오전 `07:30~09:00` 사이 `daily-blog-draft-generator`(ComfyUI SDXL ~6.8GB VRAM)와 `Nova`(Ollama `qwen2.5:7b` ~5~6GB VRAM + 09:00 콘텐츠 공장)가 동시에 실행되면 **8GB VRAM OOM 크래시**가 발생합니다.
   - **방어선**: ① 스케줄 시간대 분리(트렌드 05:30 → 초안/ComfyUI 07:30 → 블로그 발행 08:17 → Nova 브리핑 09:00, 이미 잘 분리됨) + ② `comfyui_image_gen.py` 실행 직전 Ollama `keep_alive: 0` VRAM 해제 1줄 추가!

---

### 5-2. 실행 전략 A / B / C 비교표

| 비교 항목 | **A안: 초경량 긴급 수술 (추천 · 취업 최우선)** | **B안: 하이브리드 풀 최적화 (균형형)** | **C안: 100% 로컬 AI 전면 이관 (극단적 0원형)** |
| :--- | :--- | :--- | :--- |
| **핵심 내용** | P0 보안/버그 수정 + 공회전 1위(`auto-research`)만 게이트화 + 미사용 플러그인/중복 MCP 제거 + `C:\` 50GB+ 정리 + 월페이퍼 상단 취업 경고/GPU 버그 수정 | A안 전체 + 공회전 Sidecar 4종 Python 게이트/로컬 이관 + **월페이퍼 v2 전면 개편** + Nova 코드 정리(`video_editor` NVENC, `agy_bridge` CLI 폴백, Mutex) | B안 전체 + 블로그 원고/리서치까지 로컬 모델(Ollama + 검색 스크립트)로 완전 대체, 클라우드 Sidecar 0개화 |
| **예상 작업 시간** | **약 30~45분** (1세션 완료) | **약 2~3시간** (2회 분할 가능) | 1~2일 이상 (유지보수 지속 발생) |
| **토큰/쿼터 절감** | **~75% 절감** (공회전 대부분 제거 + 시스템 프롬프트 다이어트) | **~90% 절감** (사실상 필요한 작업에만 클라우드 호출) | ~98% 절감 |
| **품질·안정성 리스크** | **매우 낮음** (기존 잘 도는 파이프라인 무손상) | **낮음** (단계별 pytest/실행 검증 가능) | **높음** (7B 모델 한계로 블로그/리서치 품질 하락 위험) |
| **가역성 (되돌리기)** | **즉시 100% 가역** (`config.json`/스케줄러 토글) | **높음** (기존 sidecar.json 백업 유지) | 낮음 (복잡한 커스텀 코드 누적) |
| **적합 상황** | **현재(12/15 이주·취업 최우선) 가장 현실적** | 월페이퍼 v2와 로컬 이관까지 깔끔히 끝내고 싶을 때 | 유료 구독을 아예 해지해야 하는 극단적 상황 |

---

## 6. 단계별 실행 로드맵 체크리스트 (승인 후 순차 실행)

### Phase 0: 15분 긴급 안정화 & 보안 봉합 (즉시 강력 권장)
- [ ] `ai_bridge_daemon.py` (`:8765`) 중지 및 시작폴더 `ASUS_AI_Supercomputer.vbs` 비활성화 *(무인증 원격 실행 제거 + GPU 5초 폴링 제거)*
- [ ] 중복 실행 중인 `nova-assistant/bot.py` 정리 + `bot.py`에 Windows Named Mutex 싱글톤 락 추가
- [ ] 삭제된 경로를 가리키는 좀비 스케줄러 `JabiAssistantBot` 삭제 + `G:\내 드라이브\nova-assistant\jabi.db` 빈 파일 제거
- [ ] `mcp_config.json`의 중복 `notion` 서버 제거(플러그인 1개로 단일화) + `config.json`에서 미사용 `vercel-plugin`, `supabase` 비활성화
- [ ] `ollama rm codellama:13b` (+7.4 GB) 및 `C:\Windows.old` 정리 안내 (+43.8 GB)

### Phase 1: Antigravity 공회전 93.8% 제거 & 로컬 AI 이관
- [ ] **Python Pre-Gate 통합 워처** 구축 (Notion REST API 0토큰 조회):
  - `상태=조사` ≥ 1건일 때만 `agy.exe` 심층 리서치 호출 (`notion-resources-auto-research` 사이드카 비활성화 → 매시간 공회전 169회 제거!)
  - `상태=수집됨` 유튜브 영상 발견 시 로컬 `youtube_transcript_api` + Ollama `qwen2.5:7b`로 1차 요약·태깅·소크라테스 질문 작성 (클라우드 0토큰)
  - `상태=보관` 신규 항목 발견 시 Python + 로컬 LLM으로 `notion-resources-knowledge` 자동 동기화
- [ ] `youtube-trend-collector` 후보 평가(6단계)를 `qwen2.5:7b` JSON 모드로 이관
- [ ] `Antigravity_ChatLog_Sync` 주기 `15분 → 2시간` 완화 및 자동화 대화 제외
- [ ] `comfyui_image_gen.py` 기동 직전 Ollama VRAM 자동 언로드(`keep_alive: 0`) 추가

### Phase 2: 월페이퍼 v2 ("Daily Command Center HUD") 개편
- [ ] `status_server.py` 개편:
  - GPU 조회 `timeout=3.5s` + Ollama 모델 로드 시에만 폴링(유휴 시 `GPU: SLEEP` 표기) → **GPU 영구 실패 해결 & 14W 절전**
  - `compute_balance()` 60초 캐시 + 세션%/턴% 동시 반환 (`focus_hud.py` 통합 후 중복 태스크 비활성화)
  - 신규 API 필드 추가: `tasks`(할일), `watchers`(워처), `agy_errors`(에러 큐), `sidecars`(9개 자동화 최근 실행/상태), `blog_today`(오늘 발행/헬스), `disk_c_free_gb`
- [ ] `wallpaper.html` UI 리디자인:
  - **최상단 상시 취업 할당제 경고 바(🔴 4%/50%)** + 시스템 상태 배지
  - 상단 2열 컴팩트 카드(좌: 오늘 할일/워처/에러 큐 · 우: 컴팩트 Nova 코어 & 4단계 파이프라인)
  - 하단 탭(`OPS & 자동화` / `승인·에러 큐` / `콘텐츠·블로그` / `로그·텔레메트리`) + `escapeHtml()` XSS 방어 + `IDLE` 시 5초 폴링
  - 퀵 액션 추가: `🧹 VRAM 비우기`, `🔎 워처 스캔`, `🧹 대화 초기화`, `🔄 안전 재시작`
- [ ] Lively Wallpaper 정리 (`WallpaperLayout.json` 중복/stale 모니터 정리, UI 창 백그라운드 점유 해제)

### Phase 3: Nova 코드 품질·성능 마무리 & 저장공간 정리
- [ ] `video_editor.py`에 `h264_nvenc` GPU 가속 적용 + `memory.py` 중복 메서드 4개 제거
- [ ] `agy_bridge.py`에 `agy.exe` CLI 폴백 추가 + 방치된 `error_1/2.json` 정리
- [ ] `llm.py` Reviewer 조건 최적화(단순 GREEN 응답 지연 50% 단축) + Nova `/remember`·`/watch` 취업 시드 데이터 등록
- [ ] ComfyUI 미사용 모델(~35GB) 및 `browser_recordings`(1.51GB) 선택적 정리
