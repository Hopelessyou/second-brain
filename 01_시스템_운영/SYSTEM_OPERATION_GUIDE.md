---
updated: 2026-12-25
source: "G:\내 드라이브\AI_Supercomputer\SYSTEM_OPERATION_GUIDE.md"
type: 실행자산
tags:
  - 시스템
  - 자동화
  - 로컬AI
---

# 🖥️ ASUS TUF AI 워크스테이션 · 전체 자동화 & 로컬 AI 통합 운영 가이드

> **최종 업데이트**: `2026-12-23`  
> **하드웨어**: `ASUS TUF Gaming F17 (FX707VV4)` · `Intel i9-13900H (14C/20T)` · `RAM 31.63 GB` · `RTX 4060 Laptop GPU (8 GB VRAM)`  
> **상세 비서 매뉴얼**: [[NOVA_SYSTEM_GUIDE]]

---

## 1. 전체 시스템 아키텍처 (4-Tier 하이브리드 라우팅)

```mermaid
flowchart TB
    subgraph T0["Tier 0: 규칙 엔진 (토큰 0원 · Windows 스케줄러)"]
        PG["NotionPreGate (2h/4h/6h/18:00)"]
        PUB["DailyNaverBlogPublisher (08:17)"]
        HC["DailyBlogHealthCheck (21:00)"]
        RANK["DailyBlogKeywordRankSync (21:30)"]
        SYNC["Antigravity_ChatLog_Sync (2h)"]
    end

    subgraph T1["Tier 1: 로컬 AI (클라우드 0원 · RTX 4060 8GB)"]
        NOVA["Nova 봇 (bot.py · Mutex 단일 실행)"]
        OL["Ollama :11434 (qwen2.5:7b · 16K)"]
        WH["faster-whisper (large-v3-turbo)"]
        CF["ComfyUI 온디맨드 :8188 (Juggernaut-XL)"]
        WALL["월페이퍼 v2 (status_server :8766 + Lively)"]
    end

    subgraph T2["Tier 2/3: 클라우드 AI (Antigravity · 고부가가치 집중)"]
        AGY["Antigravity (Gemini 4)"]
        SC_ON["활성 사이드카: youtube-trend (05:30) · weekly-blog (월 06:30)"]
    end

    PG -->|"수집됨 영상 발견 시"| OL
    PG -->|"조사/보관/블로그 1건 이상 시"| AGY
    NOVA -->|"Tier 0: 정형 노션·로컬 도구·상한 폴백"| OL
    NOVA -->|"Tier 1: 일반 대화·리서치·전략 (지속 세션 --resume)"| AGY
    NOVA --> WH
    NOVA -->|":8766 JSON (월페이퍼 · /dojo)"| WALL
    NOVA -.->|"Tier 2: /pro 단발 위임 · 자가치유"| AGY
    CF -->|"기동 전 Ollama VRAM 언로드"| OL
```

---

## 2. 로컬 AI 스택 세팅 현황 (RTX 4060 8GB 기준)

| 구성 요소 | 역할 | 핵심 설정 및 위치 | 비고 |
| :--- | :--- | :--- | :--- |
| **Ollama** | 로컬 LLM 추론 서버 (`:11434`) | `qwen2.5:7b` (4.7GB, 주력 · 100% VRAM 적재)<br>`gemma4:latest` (9.6GB, 보조) | `codellama:13b`(7.4GB) 제거 완료 |
| **Nova 봇** | 텔레그램 1인 비서 · **C안 3단 하이브리드 라우팅** (`/mode`) | [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py) · [agy_bridge.py](file:///G:/내%20드라이브/nova-assistant/agy_bridge.py) · DB: `C:\Users\USER\.jabi\jabi.db` | 일반 대화=AGY 지속 세션(`--resume`, 일 40회 가드) / 정형·로컬=7B 0원 / `/pro`=단발 위임 · Mutex 단일 실행 |
| **faster-whisper** | 음성/영상 한국어 STT | [media_tools.py](file:///G:/내%20드라이브/nova-assistant/media_tools.py) (`large-v3-turbo`) | 격리 `python.exe` 서브프로세스 실행 |
| **FFmpeg (NVENC)** | 쇼츠(`/cut`, `/autocut`) & 본편(`/edit`) | [video_editor.py](file:///G:/내%20드라이브/nova-assistant/video_editor.py) · [video_pipeline.py](file:///G:/내%20드라이브/nova-assistant/video_pipeline.py) | `h264_nvenc` GPU 가속 우선 + `libx264` 폴백 |
| **ComfyUI** | 블로그 16:9 이미지 온디맨드 생성 | [comfyui_image_gen.py](file:///G:/내%20드라이브/AI_Supercomputer/02_Active_Projects/personal_blog_publisher/comfyui_image_gen.py) | 기동 직전 Ollama VRAM 자동 언로드(`keep_alive: 0`) |
| **라이브 월페이퍼 v2** | 데스크톱 실시간 관제 HUD (`:8766`) | [wallpaper.html](file:///G:/내%20드라이브/nova-assistant/wallpaper.html) · [status_server.py](file:///G:/내%20드라이브/nova-assistant/status_server.py) | 취업 할당제 경고 상시 노출 · 60초 캐시 · 절전 GPU |

---

## 3. 전체 자동화 실행 타임라인 (Windows 스케줄러 + Antigravity)

### 3-1. 일일 & 주간 정기 자동화

| 시각 (KST) | 작업명 | 실행 방식 | 비용 | 주요 동작 |
| :--- | :--- | :--- | :---: | :--- |
| **05:30** | `youtube-trend-collector` | Antigravity Sidecar | 클라우드 | 시트 키워드 기반 최신 유튜브 발굴 → Notion `수집됨` 투입 *(로컬 1차 랭킹 `--local-rank` 지원)* |
| **08:17** | `DailyNaverBlogPublisher` | Windows 스케줄러 (Python) | **0원** | 시트 `'블로그_초안'` 미발행 1편 네이버 블로그 자동 발행 |
| **09:00** | Nova 모닝 브리핑 & 공장 | `bot.py` 내부 크론 | **0원** | 할일·워처 브리핑 발송 + 3인 콘텐츠 공장 초안 생성 |
| **18:00** | `NotionPreGate_Blog_18H` | Windows 스케줄러 (Python Gate) | **0원 체크** | Notion `상태=블로그` 1건 이상일 때만 `agy.exe` 원고/발행 호출 |
| **21:00** | `DailyBlogHealthCheck` | Windows 스케줄러 (Python) | **0원** | 조회수 급락·검색 누락 점검 → `'일일_상태_모니터링'` 기록 |
| **21:30** | `DailyBlogKeywordRankSync` | Windows 스케줄러 (Python) | **0원** | 최근 7일 A(블로그 API)+B(모바일 통합검색) 순위 조사 → `'블로그_초안'` L~O열 & **`'키워드_순위_비교'` 매일 누적 기록** |
| **월 06:30** | `weekly-blog-analytics-feedback` | Antigravity Sidecar | 클라우드 | 주간 성과 분석 + `'주간_전략_승인'` 탭 수정 제안 등록 |

### 3-2. 주기적 백그라운드 워처 (0토큰 Pre-Gate)

| 주기 | 작업명 | 실행 스크립트 | 동작 방식 |
| :---: | :--- | :--- | :--- |
| **2시간** | `NotionPreGate_Research_2H` | [notion_pre_gate.py](file:///C:/Users/USER/.jabi/notion_pre_gate.py) `--mode research` | Notion `상태=조사` 1건 이상일 때만 `agy.exe` 심층 조사 실행 |
| **4시간** | `NotionPreGate_YouTube_4H` | [notion_pre_gate.py](file:///C:/Users/USER/.jabi/notion_pre_gate.py) `--mode youtube` | Notion `상태=수집됨` 유튜브 → **로컬 `qwen2.5:7b` 요약 후 `정리완료` 전환** *(자막 없을 때만 `agy.exe` 폴백)* |
| **6시간** | `NotionPreGate_Sync_6H` | [notion_pre_gate.py](file:///C:/Users/USER/.jabi/notion_pre_gate.py) `--mode sync` | Notion `상태=보관` & `AI지식화=false` 발견 시만 `agy.exe` 지식화 동기화 |
| **2시간** | `Antigravity_ChatLog_Sync` | [sync_chat_logs.ps1](file:///G:/내%20드라이브/AI_Supercomputer/0_AI_Bridge/sync_chat_logs.ps1) | 자동화 로그 제외 후 실대화만 `0_AI_Bridge\chat_logs` 동기화 |

---

## 4. Antigravity 설정 & 정리된 레거시 항목

- **활성 사이드카 (2개)**: `youtube-trend-collector`, `weekly-blog-analytics-feedback`
- **비활성 사이드카 (7개)**: `notion-resources-auto-research`, `notion-youtube-summarizer`, `notion-knowledge-sync`, `notion-to-blog-publisher` *(이상 Pre-Gate 이관)* · `daily-blog-health-check`, `daily-naver-blog-publisher` *(Python 스케줄러 이관)* · `daily-blog-draft-generator` *(공회전 방지로 중지)*
- **MCP / 플러그인 최적화 ([config.json](file:///C:/Users/USER/.gemini/config/config.json) · [mcp_config.json](file:///C:/Users/USER/.gemini/config/mcp_config.json))**:
  - Notion MCP는 플러그인(`notion_notion`) 1개로 단일화 완료.
  - 미사용 `vercel-plugin`(38스킬) · `supabase` 비활성화 완료.
- **중지·제거된 레거시**:
  - 구 원격 서버 `ai_bridge_daemon.py` (`:8765`) 중지 및 시작프로그램 격리(`C:\Users\USER\.jabi\ASUS_AI_Supercomputer.vbs.disabled`)
  - 좀비 태스크 `JabiAssistantBot`, 중복 창 `AntigravityFocusHUD` 정리 완료.

---

## 5. 운영 & 빠른 점검 치트시트

| 목적 | 명령 / 방법 |
| :--- | :--- |
| **월페이퍼 상태 확인** | 브라우저/PowerShell에서 `http://127.0.0.1:8766/api/status` 확인 (안 보이면 트레이 **Lively 새로고침**) |
| **Nova 봇 재기동** | `Start-ScheduledTask -TaskName "NovaAssistantBot"` (중복 실행은 Mutex가 자동 차단) |
| **Notion 대기 건수 0토큰 조회** | `python "C:\Users\USER\.jabi\notion_pre_gate.py" --mode check-all` |
| **키워드 순위 수동 즉시 기록** | `python "G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\collect_blog_stats.py" --days 7 --yesterday --check-ranks --sync-sheet` |
| **원격 접속 (Tailscale 주력 + SSH 우회)** | RDP: `100.73.170.12` (`ASUS_TUF_원격데스크톱_사운드포함.rdp`) · SSH 우회: `ssh USER@100.73.170.12` *(갤럭시북 IP: `100.104.118.1`)* |
| **멀티 PC AI 공유 우체통** | `G:\내 드라이브\AI_Supercomputer\0_AI_Bridge\AGENT_INBOX.md` *(원격 먹통 시 게이밍 PC ⮀ 갤럭시북 비동기 작업 인계)* |
| **갤럭시북 옵시디언 원클릭 세팅** | `G:\내 드라이브\AI_Supercomputer\갤럭시북_옵시디언_원클릭세팅.bat` *(열람 전용 15분 자동 Pull + 우체통 규칙 연동)* |

---

## 📚 적용된 지식 (Applied Knowledge)
- [[21_앤트로픽_단일루프_통합_서브에이전트_최적화]]
- [[08_AI_1인기업_자동화_비용최적화]]
- [[14_맥미니_AI홈서버_가성비_원격연결]]
- [[개념_로컬AI_비용최적화]]
- [[개념_하네스_에이전트루프]]
