---
updated: 2026-12-27
type: 실행자산
tags:
  - 로컬AI
  - Ollama
  - 오픈소스
  - AI에이전트
  - 자동화
  - 시스템운영
---

# 🤖 로컬 AI 운영 · 오픈소스 · 검증 총정리 (2026-12-27)

> **최종 업데이트**: `2026-12-27` | **환경**: Windows 11 · RTX 8GB VRAM · Ollama `qwen2.5:7b` + AGY 하이브리드  
> **관련 문서**: [[NOVA_SYSTEM_GUIDE]] · [[NOVA_UPGRADE_LOG]] · [[로컬_오픈소스_설치_현황]] · [[SYSTEM_OPERATION_GUIDE]] · [[00_Connect_AI_인덱스]]

---

## 1. 핵심 버그 수정 및 안정화 내역 (2026-12-27)

| 대상 | 문제 원인 | 조치 내용 | 검증 |
| :--- | :--- | :--- | :---: |
| **`bot.py` AGY 전송 누락** | `typing_task.cancel()` 후 `await` 시 발생하는 `asyncio.CancelledError`가 Python 3.13에서 `BaseException`이라 `except Exception:`에 잡히지 않음 → 월페이퍼 `AGY_REVIEW` 고정 | `except (asyncio.CancelledError, Exception): pass` + 전송 실패 시 `ERROR/IDLE` 안전 전환 | `py_compile` · 봇 재기동 OK |
| **`bot.py` Hermes 자동 기억** | `nudge_memory_from_turn`이 로컬 7B(`GREEN`) 분기에만 존재 | `AGY` 분기에도 백그라운드 자동 넛지 추가 + `#115` 표 선호 규칙 `USER.md` 반영 | `pytest test_hermes_loop.py` 3/3 |
| **`llm.py` 중국어 이탈** | `qwen2.5:7b`가 노션 등록 요청에 중국어로 응답 | `_CJK_HAN_RE`로 한자 3자+ 감지 시 1회 한국어 자동 재작성 보정 | 실측 감지 `True` |
| **모닝 브리핑 분리** | 오늘/미래 할일이 섞여 표시됨 | `오늘 할일(<= 오늘, [지연] 표기)` / `내일 이후 예정(> 오늘)` 분리 | 실 노션 출력 확인 |
| **`run_missed_catchup.ps1`** | `-File` 호출 시 쉼표 목록이 단일 문자열로 전달돼 밀린 자동화 전량 스킵 | `,` 분리 · 따옴표/공백/중복 제거 로직 추가 | 파싱 에러 `0` · 3건 분리 |
| **방치 `factory_jobs` 정리** | `AGY_REVIEW_PENDING` 9건 적체 | 9건 일괄 `REJECTED` 폐기 | `APPROVED 1 / FAILED 1 / REJECTED 9` |
| **YouTube IP 차단 보호** | 실패 시 AGY 10건 폴백이 더해져 4시간마다 13건 연속 호출 | ① `pre_gate_yt_ip_cooldown.json` **12h 전역 서킷 브레이커** ② AGY 대량 폴백 차단 ③ `yt_transcript_cache` 로컬 캐시 + `ip_blocked` 플래그 | 호출 생략(`0건/0토큰`) 확인 |

---

## 2. 로컬 AI 오픈소스 키트 (`1~9번` 적용 현황)

> **통합 래퍼**: `G:\내 드라이브\nova-assistant\local_ai_kit.py` (호출 시점 지연 로딩으로 봇 기동 영향 0)  
> **벤치마크·테스트**: `eval/promptfoo.yaml` · `eval/smoke_test_local_kit.py` · `tests/test_local_ai_kit.py`

| # | 리포지토리 | 버전 / 상태 | 적용 위치 및 역할 |
| :-: | :--- | :---: | :--- |
| 1 | `ggml-org/llama.cpp` | 내장 (`Ollama`) | 모든 로컬 Tier 0 추론 엔진 |
| 2 | `SYSTRAN/faster-whisper` | `1.2.1` | `transcribe_audio_local()` — 오프라인 STT (CUDA 우선, CPU 폴백) |
| 3/6 | `promptfoo/promptfoo` | `npx.cmd` | `eval/promptfoo.yaml` — 모델별 한국어·JSON·오타 회귀 채점 |
| 4 | `jxnl/instructor` | `1.18.0` | `extract_structured_local()` — Ollama Pydantic JSON 강제 |
| 5 | `unclecode/crawl4ai` | `0.9.7` + Chromium | `assistant_tools.fetch_url()` — 본문 `120자 미만` JS/SPA 페이지 자동 폴백 |
| 7 | `BerriAI/litellm` | `1.115.1` | `litellm_chat_local()` — 통합 모델 호출 게이트웨이 |
| 8 | `chroma-core/chroma` | `1.5.9` | `chroma_upsert_docs()` / `chroma_query_docs()` — 영구 벡터 DB *(영어 기본 임베딩 주의)* |
| 9 | `DS4SD/docling` | `2.159.2` | `assistant_tools.execute_tool("read_file")` — `.pdf/.docx/.pptx/.xlsx` 표 보존 Markdown 변환 |

> [!WARNING] ChromaDB 한국어 임베딩 한계
> 기본 임베딩(`all-MiniLM-L6-v2`)은 영어 전용이라 한국어 질의에서 오매칭이 발생합니다. 한국어 RAG 본 연동 시 Ollama `bge-m3` 등 다국어 모델로 교체해야 합니다.

---

## 3. `promptfoo` 3모델 벤치마크 결과

| 모델 | 통과율 | 출력 토큰(4문항) | 핵심 발견 |
| :--- | :---: | :---: | :--- |
| **`qwen2.5:7b` (기본 유지)** | **3 / 4 (75%)** | **140** | JSON 한 줄·표 요약·한국어 즉시 통과. 실패 1건도 정상 재질문 문구(실질 4/4) |
| `qwen3:8b` | 3 / 4 (75%) | **2,781 (20배)** | 기본 `Thinking:` 영어 추론이 본문에 섞여 JSON 파싱 실패 |
| `gemma4:latest` | 3 / 4 (75%) | **2,130 (15배)** | 동일하게 `Thinking:` 영어 추론 누수로 JSON 파싱 실패 |

- **결론**: 8GB VRAM 실시간 비서(`Tier 0`)는 **`qwen2.5:7b` 유지가 최적**.

---

## 4. 로컬 AI 가능 영역 요약표

| 영역 | 기능 | 엔진 / 도구 | 비용 |
| :--- | :--- | :--- | :---: |
| **일상·노션·기억** | 할일 등록/조회, `/briefing`, Hermes `USER.md` 자동 기억, `/watch`, 우체통 | 로컬 7B + Notion API | 0원 |
| **대화·전략·코딩** | 빠른 인사(로컬 7B) / 심층·표 요약·오타 재확인(AGY 지속 세션) | Tier 0 / Tier 1 하이브리드 | 최소 |
| **문서·웹·음성** | JSON 강제(`instructor`), SPA 크롤링(`crawl4ai`), PDF 표(`docling`), STT(`faster-whisper`) | `local_ai_kit.py` | 0원 |
| **무인 자동화** | `NotionPreGate`(2/4/6/18H), 블로그 생성/발행/순위, 게임모드 복구, HUD(`:8766`) | Windows 작업 스케줄러 | 0원 |
| **영상·드라마** | `/drama` 실사/2D 컷 생성 + TTS 감정 보이스 + 조립 | ComfyUI + FFmpeg | 0원 |

---

## 5. 스케줄 자동화 현황 (활성 10건)

| 작업 이름 | 주기 / 시간 | 비고 |
| :--- | :--- | :--- |
| `NovaAssistantBot` | 상시 (로그인 시) | 봇 + 월페이퍼 `:8766` |
| `Antigravity_ChatLog_Sync` | 2시간마다 (`06:06~`) | 대화 로그 동기화 |
| `NotionPreGate_Research_2H` | 2시간마다 (`06:04~`) | 0토큰 체크 후 리서치 |
| `NotionPreGate_YouTube_4H` | 4시간마다 (`06:12~`) | 12h IP 서킷 브레이커 적용 |
| `NotionPreGate_Sync_6H` | 6시간마다 (`06:22~`) | 지식 동기화 |
| `NotionPreGate_Blog_18H` | 매일 `18:00` | 블로그 연계 |
| `DailyBlogDraftGenerator` | 월·수·금 `07:30` | 주중 초안 생성 |
| `DailyNaverBlogPublisher` | 매일 `08:17` | 네이버 자동 발행 |
| `DailyBlogHealthCheck` / `KeywordRankSync` | 매일 `21:00` / `21:30` | 헬스·순위 점검 |

*(비활성 레거시 3건: `NotionKnowledgeSyncScheduler`, `NotionYouTubeDailySummarizer`, `AntigravityFocusHUD`)*

---

## 6. 최종 전수 검증 결과

| 점검 항목 | 결과 | 근거 |
| :--- | :---: | :--- |
| 핵심 구문 (`py_compile`) | **✅ PASS** | 9개 핵심 모듈 + `local_ai_kit.py` 오류 0 |
| 실시간 통합 테스트 | **✅ 11 / 12 PASS** | `instructor`, `docling`, `litellm`, 라우팅, 브리핑, Hermes 통과 (`crawl4ai`도 본문 500자 정상 수집) |
| 전체 단위 테스트 (`pytest tests/`) | **⚠️ 56 / 57** | 1건 기존 레거시 실패 (`tests/test_jabi.py:765` — `add_todo` 구 SQLite DB 기대) |
| 봇 & Ollama 라이브 상태 | **✅ PASS** | `bot_online: True`, `state: IDLE`, `ollama_ok: True`, `AGY_REVIEW_PENDING: 0건` |

---

## 7. 핵심 운영 원칙 (냉정한 평가 기반)

1. **고도화보다 실전 투입**: 인프라 설계는 상위권이지만 실제 누적 데이터와 취업 기여도를 높이는 것이 최우선.
2. **가벼운 구조 유지**: Dify·RAGFlow·vLLM·Langfuse 같은 Docker 대형 스택은 8GB VRAM 개인 PC에 올리지 않음.
3. **자주 쓰는 검증 명령**:
   - `python "G:\내 드라이브\nova-assistant\eval\smoke_test_local_kit.py"`
   - `npx.cmd promptfoo eval -c "G:\내 드라이브\nova-assistant\eval\promptfoo.yaml"`
   - `python "C:\Users\USER\.jabi\notion_pre_gate.py" --mode check-all`
