---
updated: 2026-12-23
type: 실행자산
tags:
  - 노바
  - 로컬AI
  - 고도화
  - 진행현황
  - 자동화
  - NovaDojo
---

# 🚀 노바(Nova) 로컬 AI 고도화 진행 현황 보고서

> **최종 업데이트**: `2026-12-26 00:18` | **진행 상태**: **Phase 0 ~ Phase 7 (`AI 드라마 B안 3계층 고도화` · 한국 상업 라이선스 차단기 · Stage A 연락지 HITL / Stage B `/overnight` 야간 GPU · `HandDetailer` · `InpaintCropAndStitch` · `Wan 2.2 shift=8.0/cfg=3.5` · Pass 4 `4x-UltraSharp`+`Practical-RIFE 48fps` · `_evidence/` 저작권 증빙 · B안 `:8189` 0GB 모델 공유) 완료 & 실측 검증**  
> **실행 환경**: `ASUS TUF Gaming F17` (`i9-13900H` · `32GB RAM` · `RTX 4060 8GB VRAM`) · Ollama `qwen2.5:7b` (`16K`) · 포트 `127.0.0.1:8766` (`/` 월페이퍼 · `/dojo` 관제실)  
> **관련 문서**: [[NOVA_SYSTEM_GUIDE]] · [[SYSTEM_OPERATION_GUIDE]]

---

## 1. 전체 진행 현황 요약 (Before / After)

| 항목 | 고도화 전 | 고도화 후 (현재) | 상태 |
| :--- | :--- | :--- | :---: |
| **기본 로컬 LLM** | `gemma4:latest` (`9.6GB`, 8GB VRAM 초과 → CPU 스필) | **`qwen2.5:7b`** (`4.7GB`, RTX 4060 VRAM 100% 상주) | ✅ 완료 |
| **도구 호출 방식** | 프롬프트 문자열 JSON 파싱 (1도구/턴, 최대 4스텝) | **Ollama 네이티브 Function Calling** (다중 도구, 최대 6스텝) + **동적 도구 필터링** | ✅ 완료 |
| **보유 자율 도구** | 11종 (파일·웹·할일·기억·워처) | **19종** (+노션 CRUD 3종 · 공유 우체통 2종 · 안전 CLI 4잡 · 문서 비교 · 교훈 저장) | ✅ 완료 |
| **로컬 RAG 지식 검색** | 봇 기동 시 1회 정적 로딩, 단순 단어 겹침 | **60초 mtime Hot-Reload** + **B안 `quality_score`·`🔥즉시적용` 가중 정렬** (92건 색인) | ✅ 완료 |
| **보안 & 안정성 가드레일** | 프롬프트 문구 의존 (`.env` 읽기 가능 취약점 존재) | **코드 레벨 시크릿 차단**(`.env`/키/`.git`) · 노션 `'폐기'` 차단 · 화이트리스트 CLI · **서킷 브레이커(연속 3오류 중단)** | ✅ 완료 |
| **고난도 작업 대응** | 수동 `/pro` 명령 입력 필요 | **자기 한계 감지 → `[🚀 안티그래비티(/pro)로 넘기기]` 원클릭 버튼 자동 제안** | ✅ 완료 |
| **자가학습 & 야간 자율** | 없음 | SQLite **`lessons`** (`/lessons` + 자연어 자동학습) · **`/overnight`** 야간 큐 + **아침 5칸 브리핑** | ✅ 완료 |
| **쇼츠 후처리 (`/autocut`)** | 9:16 컷(NVENC)만 수행 | **Whisper 쇼츠 안전영역(`MarginV=420`) ASS 자막 번인** + **`-14 LUFS` 보이스 정규화** | ✅ 완료 |
| **로컬 AI 직무 고도화 (`Nova Dojo`)** | 단일 하드코딩 프롬프트 (영상 규칙 1종만 존재) | **6대 실무 직무 2층 부품 바인더(`공통+분야팩`, 1회 1,500t 상한)** + AutoResearch 배치 수련 + **`distill_logs.jsonl` 자동 축적 (`53/300건`)** | ✅ 완료 |
| **버전 관리 · 웹 관제실 (`:8766/dojo`)** | 변경 비교·롤백 수단 없음 | **불변 JSON 스냅샷 무손실 롤백** + **Stitch 기반 다크 UI(사이드바·KPI·2열 Diff·팩 필터)** + 텔레그램 `/dojo` | ✅ 완료 |
| **네이버 블로그 로직 분석** | 일반 글쓰기 규칙 3장만 존재 | **[naver_analyzer.py](file:///G:/내%20드라이브/nova-assistant/dojo/naver_analyzer.py)**: 공식 API+모바일 본문 1~10위 정량 측정(제목·글자수·이미지·배치 간격) + 로컬 7B 조합 분석 (`/dojo naver`) | ✅ 완료 |
| **대화 라우팅 & 지속 세션 (Phase 5)** | 모든 일반 대화가 로컬 7B 단일 처리 (조건부 리서치·복합 질문 한계) | **C안 3단 하이브리드** (`Tier 0 로컬 7B 0원` · `Tier 1 AGY 지속 세션 --resume` · `Tier 2 /pro`) + **`/mode`·일일 상한(40회)·1클릭 티어 전환** + 리다이렉트 URL 자동 복원 | ✅ 완료 |
| **AI 드라마 제작 모듈 (`/drama`, Phase 6)** | 없음 (장비·편집 파이프라인만 존재) | **시리즈별 독립 폴더(`drama_projects/<slug>/`)** · **Plan A 삼위일체 2-Pass**(FaceID Plus v2 + ControlNet Union + FaceDetailer `SAM Prefer CPU`) · **`phone_ui`(Pillow 0초)·`insert`(FaceID OFF)·180° 대화 시선** · **`Wan 2.2 TI2V 5B Q4_K_M` I2V 워크플로우(+LivePortraitKJ 자동 폴백)** · **D단조 BGM/SFX + `apad` 정밀 싱크** | ✅ 완료 |
| **자동화 테스트 (`pytest`)** | 25 passed | `test_jabi.py` + `test_dojo.py` + `test_drama.py` (**AI 드라마 8건 포함 전항목 통과**) | ✅ 완료 |

---

## 2. 최종 고도화 아키텍처

```mermaid
flowchart TB
    IN["📱 텔레그램 / 크론 / AGENT_INBOX"] --> RAG["Hot-Reload B안 RAG (92건: 85 지식 + 7 MOC)"]
    RAG --> FILTER["동적 도구 필터링 (읽기 질문엔 쓰기 도구 비노출)"]
    FILTER --> LLM["🧠 Ollama qwen2.5:7b (4.7GB VRAM 상주 · Native Tool Calling)"]
    LLM --> LOOP{"Plan -> Execute -> Verify (최대 6스텝)"}
    LOOP -->|"연속 오류 3회 / 고난도 요청"| ESC["🚀 1클릭 안티그래비티(/pro) 에스컬레이션 버튼"]
    LOOP -->|"안전·가역 작업"| GUARD{"코드 레벨 Deny Rules & 화이트리스트"}
    GUARD -->|"통과"| TOOLS["19개 자율 도구 (노션·우체통·CLI·웹·파일·교훈)"]
    GUARD -->|"차단 (.env / 폐기 / 미허용 CLI)"| DENY["즉시 차단 및 로그 반환"]
    TOOLS --> MEM["💾 SQLite (messages · facts · lessons · tasks · watchers · overnight_jobs)"]
    MEM --> NIGHT["🌙 /overnight 야간 큐 -> 독립 검수 5칸 브리핑"]
    IN --> MEDIA["🎬 /autocut -> Whisper ASS 안전영역 자막 + -14 LUFS + NVENC"]
```

---

## 3. 단계별 상세 진행 내역

### ✅ Phase 0 — 기반 안정화 & 월페이퍼 v2 (2026-12-14 ~ 12-15)
- **싱글톤 락**: Windows `Local\NovaAssistantBotMutex` 적용으로 중복 프로세스 기동 원천 차단 ([bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
- **상태 서버 & 월페이퍼 v2**: `:8766` 포트 `allow_reuse_address` · Optimus GPU 절전 대응(4.0s 타임아웃 + 60s 캐시) · OPS/스케줄러/워처/에러 API 통합 ([status_server.py](file:///G:/내%20드라이브/nova-assistant/status_server.py), [wallpaper.html](file:///G:/내%20드라이브/nova-assistant/wallpaper.html))
- **코드 정리**: `memory.py` 중복 메서드 4건 제거, `video_editor.py` `h264_nvenc` GPU 가속, `agy_bridge.py` CLI 폴백 보강

### ✅ Phase 1 — VRAM 최적화 · B안 Hot-Reload RAG · 핵심 도구 7종 · 보안 가드레일 (2026-12-16)
1. **VRAM 모델 최적화** ([.env](file:///G:/내%20드라이브/nova-assistant/.env), [llm.py](file:///G:/내%20드라이브/nova-assistant/llm.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - 기본 모델 `gemma4:latest`(9.6GB) → `qwen2.5:7b`(4.7GB) 전환 및 중복 태그 `gpt-5.6-sol:latest` 삭제.
2. **B안 품질 가중 · Hot-Reload RAG** ([rag.py](file:///G:/내%20드라이브/nova-assistant/rag.py))
   - YAML 프론트매터(`quality_score`, `importance`, `urgency`, `tags`) 파싱 및 가중 랭킹(`S 90+` 최대 `+1.8`, `🔥 즉시적용` `+0.8`).
   - 60초 주기 파일 mtime/개수 변화 감지 자동 리로드 + `second-brain/00_MOC` 통합 색인(**총 92건**).
3. **자율 도구 7종 추가 & 코드 레벨 Deny Rules** ([assistant_tools.py](file:///G:/내%20드라이브/nova-assistant/assistant_tools.py))
   - 추가 도구: `notion_search`, `notion_add`, `notion_set_status`, `mailbox_read`, `mailbox_send`, `run_safe_job`, `compare_notes`.
   - 보안 차단: `SECRET_BLOCK_RE`로 `.env`·`*.key`·`*.pem`·`credentials*`·`.git/` 읽기/비교 물리 차단, 노션 `'폐기'` 상태 변경 차단, `SAFE_CLI_JOBS` 4종 외 셸 실행 차단.

### ✅ Phase 2 — 네이티브 Tool Calling · 동적 필터링 · 서킷 브레이커 · 자가학습 (2026-12-16)
1. **네이티브 Function Calling & 동적 도구 필터링** ([assistant_tools.py](file:///G:/내%20드라이브/nova-assistant/assistant_tools.py), [llm.py](file:///G:/내%20드라이브/nova-assistant/llm.py))
   - 19개 도구 공식 JSON Schema(`TOOL_SCHEMAS`) 정의 및 `OllamaClient.chat_with_tools` 구현.
   - `select_tools_for_query()`로 **읽기 질문에는 쓰기 도구를 아예 비노출** → 라이브 테스트에서 발견된 7B 모델의 쓰기 도구 오호출을 근본 해결.
2. **Plan→Execute→Verify 루프 & 서킷 브레이커** ([llm.py](file:///G:/내%20드라이브/nova-assistant/llm.py))
   - 최대 6스텝 다중 도구 호출, 동일 인자 중복 호출 차단, 연속 오류 3회 시 즉시 중단(`circuit_broken=True`).
3. **자기 한계 감지 → 1클릭 `/pro` 에스컬레이션** ([llm.py](file:///G:/내%20드라이브/nova-assistant/llm.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - `detect_escalation_needed()`가 서킷 브레이커·반복 오류·고난도 아키텍처/리팩토링 요청 감지 시 텔레그램 응답 하단에 **`[🚀 안티그래비티(/pro)로 넘기기]`** 버튼 자동 부착 (`esc_pro:<id>`).
4. **자가학습 교훈 메모리 (`lessons`)** ([memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py), [assistant_tools.py](file:///G:/내%20드라이브/nova-assistant/assistant_tools.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - SQLite `lessons` 테이블 신설(중복 방지), 매 턴 시스템 프롬프트 자동 주입, `save_lesson` 자율 도구 + `/lessons [추가|삭제]` 명령 등록.

### ✅ Phase 3 — 쇼츠 자막·`-14 LUFS` · `/overnight` 야간 큐 · 능동 모닝 브리핑 (2026-12-16)
1. **쇼츠 Whisper 자막 번인 & `-14 LUFS` 오디오 정규화** ([video_editor.py](file:///G:/내%20드라이브/nova-assistant/video_editor.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - `write_shorts_ass()`로 1080×1920 세로 쇼츠 하단 UI 회피 안전영역(`MarginV=420`) ASS 자막 자동 생성(타임스탬프 오프셋 보정).
   - `cut_video_clip()` 단일 패스 렌더에 `highpass=f=100,afftdn=nr=12:nf=-25,loudnorm=I=-14:TP=-1.0:LRA=11` + ASS 번인 통합 *(생략 시 `/autocut nosub`)*.
2. **`/overnight` 야간 자율 작업 큐 + 아침 5칸 브리핑** ([memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py), [assistant_tools.py](file:///G:/내%20드라이브/nova-assistant/assistant_tools.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - SQLite `overnight_jobs` 테이블 + 가역 경계(`로컬 drafts/ 초안 저장 전용`) 고정.
   - 새벽 유휴 시간(01:00~06:00) 자동 실행 또는 `/overnight 지금 <목표>` 즉시 실행 → 독립 검수자(Reviewer)가 **5칸 브리핑(결과물·완료/잔여·검증/미검증·막힌점·최종결정)**과 `.md` 파일 전송.
3. **능동형 모닝 브리핑 고도화** ([assistant_tools.py](file:///G:/내%20드라이브/nova-assistant/assistant_tools.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - `/briefing` 및 매일 09:00 자동 푸시에 **오늘 바로 써먹을 S/A+ 지식 Top 3 + 공유 우체통(`AGENT_INBOX.md`) 대기 여부 + Overnight 큐 + 자가학습 교훈 수** 통합.

### ✅ Phase 4 — Nova Dojo 2층 부품 바인더 · 배치 수련장 · 네이버 1~10위 분석기 · Stitch 웹 UI (2026-12-23)
1. **불변 버전 · 무손실 롤백 · 2층 카드팩 저장소** ([dojo/store.py](file:///G:/내%20드라이브/nova-assistant/dojo/store.py), [dojo/packs_catalog.py](file:///G:/내%20드라이브/nova-assistant/dojo/packs_catalog.py))
   - Google Drive 동기화 충돌 방지를 위해 `.git` 없이 `history/vNNN_*.json` 불변 스냅샷 + 원자적 `active.json` + `CATALOG.md` 자동 생성 구현. 롤백 시에도 새 버전 번호로 복원되어 롤백 자체를 되돌릴 수 있음(100% 무손실).
   - 7B 컨텍스트 과부하를 막기 위해 **`공통 카드` + `분야/상황별 카드팩`** 2층 동적 로딩 구조 도입(단일 호출 최대 1,500토큰·12부품 상한 강제).
2. **6대 실무 직무 부품 바인더 & 확장 현실 정답지 구축** ([dojo/golden.py](file:///G:/내%20드라이브/nova-assistant/dojo/golden.py), [dojo/engine.py](file:///G:/내%20드라이브/nova-assistant/dojo/engine.py), [persona.md](file:///G:/내%20드라이브/nova-assistant/persona.md))
   - **🎓 국비지원·직종 탐색 (`career_edu`)**: `persona.md`에 **국비지원 교육 이수 후 취업(직종 미결정 · 다각도 탐색)** 맥락 반영 + 부적합 영업 배제·정상 고장벽 vs 사기 과장 학원 분리 (`v002` 적용).
   - **📚 리서치 조사원 (`resources`)**: 공통 5장 + 6개 분야팩 12장(AI·부업미디어·취업국비·건강·재정·하드웨어교양) 세분화 + [notion_pre_gate.py](file:///C:/Users/USER/.jabi/notion_pre_gate.py) 4시간 유튜브 요약에 자동 팩 로딩 연동.
   - **🎬 영상 편집 PD (`video`)**: `00_기초_오디오_음향원리`(dBFS/dBTP/LUFS·공간흡음·EQ/컴프) 3장 + `KIVYwLln9Ks` 후반부 1인 제작 6단계(3열 Shot List·1분 20~30클립·번호폴더/썸네일) 3장 추가.
   - **📝 블로그 작가 (`blog`)**: [dojo/naver_analyzer.py](file:///G:/내%20드라이브/nova-assistant/dojo/naver_analyzer.py) 신설(공식 Open API+모바일 본문 파싱, 24시간 캐시, 한국어 강제 패치) + 네이버 1~10위 제목·본문배치·조합비교·저품질방어 4장 추가.
   - **💰 경리·정산 (`finance`)**: 세금 3종 구분(3.3%·일용직·부가세10%)·선입선출 미수금·적격증빙 4종·표준 보고 분리 4장 추가.
   - **🛠️ 문의·에러 (`ops_support`)**: 한국 콜센터 CS 표준 매뉴얼 4장(상담 4단계·쿠션어/금지어·클레임 LESS·에스컬레이션 4기준) 추가.
3. **Stitch 기반 웹 관제실(`:8766/dojo`) & 텔레그램 `/dojo` 통합** ([dojo/dojo_ui.html](file:///G:/내%20드라이브/nova-assistant/dojo/dojo_ui.html), [status_server.py](file:///G:/내%20드라이브/nova-assistant/status_server.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - Linear·Vercel·Raycast 스타일 다크 톤 UI로 전면 재구성: 좌측 6대 직무 사이드바, 4종 KPI, 4개 언더라인 탭(`승인 대기 Diff` · `부품 카드 바인더` · `모의고사 오답노트` · `버전 이력 · 롤백`), 취소선 없는 2열 Diff 카드, 우측 하단 빠른 롤백 바.
   - 텔레그램 `/dojo` (`list`·`show`·`history`·`diff`·`approve`·`rollback`) 및 `/dojo naver <키워드>` 실시간 1~10위 분석 명령 추가.
   - 로컬 `qwen2.5:7b` Structured Outputs 호출 시 출력 토큰 상한(`num_predict: 700`, `repeat_penalty: 1.1`, 45초 타임아웃)으로 JSON 무한 반복 버그 원천 차단.

### ✅ Phase 5 — C안 3단 하이브리드 라우팅 & AGY 지속 세션 1차 MVP (2026-12-23)
1. **0토큰 결정론적 의도 라우터 (`Tier 0 / Tier 1 / Tier 2`)** ([agy_bridge.py](file:///G:/내%20드라이브/nova-assistant/agy_bridge.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - **Tier 0 (`LOCAL` · `qwen2.5:7b` · 0원/즉시)**: 정형 노션 PARA 일정·할일·상태 CRUD, 우체통·워처·기억·교훈·할당제·로컬 파일/도구, 짧은 인사·확인.
   - **Tier 1 (`AGY` · 지속 세션 · 기본 `flash`=`gemini-4-hydrogen-medium`)**: 일반 대화, 조건부 유튜브/웹 리서치, 취업·전략·기획·코드 질의는 로컬 7B를 거치지 않고 AGY로 직통 처리.
   - **원클릭 상호 전환 & 안전 폴백**: 모든 응답 하단에 출처·지연·일일 누적 배지와 `[⚡ 로컬 7B로 다시 처리]` / `[🧠 AGY로 다시 묻기]` 버튼 부착, AGY 일시 오류 시 로컬 7B 자동 폴백.
2. **프로젝트별 AGY 지속 세션(Sticky Thread) & Google Grounding URL 자동 복원** ([memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py), [agy_bridge.py](file:///G:/내%20드라이브/nova-assistant/agy_bridge.py))
   - SQLite `agy_sticky_threads`에 `P1~P4` 프로젝트별 `conversation_id`를 영속화하고 `agy.exe --output-format json --resume <id>` + UTF-8 stdin으로 이어쓰기(IDE 포트 변경에 무영향, 프롬프트 캐시 히트). 만료 시 1회 새 세션 자동 복구, `/reset` 시 동시 초기화.
   - 1차 라이브 테스트에서 발견된 PowerShell `Invoke-WebRequest` 타임아웃을 프롬프트 가드레일(75초 상한)로 차단하고, 응답 내 `vertexaisearch.cloud.google.com/grounding-api-redirect/...` 링크는 Python `httpx` 병렬 `Location` 조회(`_resolve_grounding_redirects`, <0.5초)로 실제 `youtube.com/watch?v=...` URL로 자동 치환.
3. **`/mode` 실시간 토글 & 일일 호출 상한 가드레일** ([memory.py](file:///G:/내%20드라이브/nova-assistant/memory.py), [bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))
   - SQLite `chat_settings` + `agy_daily_usage`(KST 기준) 신설. `/mode` (`local` · `hybrid` · `agy`), `/mode limit <5~200>` (기본 40회, 75% 경고, 100% 도달 시 `LOCAL` 자동 폴백), `/mode model flash|lite|pro|high`, `/mode reset` 지원 및 `/status`·`/help`·봇 명령 메뉴 등록.
4. **핫픽스 (2026-12-23 21:25) — 월페이퍼 채팅 C안 우회 버그** ([bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py), [agy_bridge.py](file:///G:/내%20드라이브/nova-assistant/agy_bridge.py), [llm.py](file:///G:/내%20드라이브/nova-assistant/llm.py))
   - **증상**: 월페이퍼 채팅에서 `"웹 검색으로 영상 편집 순서 조사 후 노션 기록"` 요청 시 AGY 호출 0건, 로컬 7B가 내부 Dojo 팩 복붙 + 노션 허위 완료 보고 + 경고문 2줄 중복.
   - **원인**: ① `_wallpaper_chat_sync()`가 C안 라우터를 거치지 않고 로컬 7B 직결 ② 라우터 키워드가 어미형(`검색해`)만 있어 `웹 검색`·`조사`가 `노션` 키워드에 밀려 `LOCAL` 오분류 ③ 7B가 이전 턴 경고문 복붙.
   - **조치**: 월페이퍼 채팅에도 라우터+AGY 지속 세션+로컬 폴백 연결, Tier 1 키워드 어간 보강(`웹 검색`·`조사`·`리서치`·`검색 후`·`출처` 등), 경고문 중복 정규식 제거, 오염 6턴(`#99~#104`) 비파괴 격리(`summarized=1`, 백업 `jabi.db.bak_20261223_2125`), 회귀 테스트 추가.

### ✅ Phase 6 — AI 드라마 제작 모듈 (`/drama` · Phase 1~3 완료) (2026-12-23)
- **신규 패키지 (`drama/`)**: `models.py` · `character_bible.py` · `script_engine.py` · `image_worker.py` · `tts_worker.py` · `assembler.py` · `pipeline.py`
- **시리즈 격리 구조**: `drama_projects/<시리즈>/` 독립 폴더 + `_shared/{sfx,fonts}` 공용 자산 + `cuts/cut_XX.mp4` B안 상용 영상 드롭인 슬롯
- **ComfyUI 온디맨드 (`image_worker.py`)**: 기동 전 Ollama `keep_alive=0` VRAM 반환, 블로그용과 분리된 인물 허용 드라마 전용 Negative, 종료 즉시 `:8188` 프로세스 트리 종료(`COMFYUI_STILL_ALIVE=False`), 주인공(30대 은테 안경 그레이 수트 `seed 3010`) vs 악역(50대 올백 버건디 타이 `seed 98421`) 강한 인상 분리
- **배역별 음성 (`tts_worker.py`)**: `edge-tts` 무료 한국어 4역할 기본 + `Qwen3-TTS` 지연 로딩 어댑터(미설치 시 자동 폴백)
- **텔레그램 연동 ([bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))**: `/drama status|new|run|regen|resume` + `[🎬 바로 렌더링 시작]` 인라인 버튼 + 완성 `.mp4` 자동 전송
- **검증**: `pytest tests/test_drama.py -q` **5 passed**, 실사 6컷 `office_revenge/ep_01/final/ep_01_FINAL.mp4` (`39.85s` · `4.4MB`) 실렌더 완료

### ✅ Phase 7 — AI 드라마 B안 3계층 고도화 & 실사 Pass 4 (`4x-UltraSharp` + `Practical-RIFE 48fps`) 실측 (2026-12-26)
- **3계층 역할 분담 아키텍처**: **Antigravity**(`episode_spec.json` 6-Slot·8대 시네마틱·Motion Arc·Lock/Exclude) → **Nova AI**(`/drama spec` Stage A 연락지 HITL 승인 → `/overnight` `drama_stage_b:` 야간 무인 GPU 큐) → **로컬 PC RTX 4060 8GB** (1-Pass 1-Model `/free` 시분할)
- **한국 상업 라이선스 & 가드레일 (`drama/license_guard.py`)**: `HunyuanVideo` · `FramePack` · `MiniMax H3` · `NoobAI` · `Qwen-Image-2.1` · `GIMM-VFI` · `ToonCrafter` 코드 레벨 차단 + Wan 2.2 `4n+1` · `<=95단어` · `오빗 45°` · `원거리 다인` 사전 경고
- **Pass 2~4 업그레이드 (`drama/image_worker.py`, `drama/pipeline.py`, `bot.py`, `assistant_tools.py`)**:
  - Pass 2 `hand_yolov8s.pt` HandDetailer + `insert` 인물 컷 자동 FaceDetailer, Pass 2.5 `InpaintCropImproved`/`InpaintStitchImproved`, Pass 3 `Wan 2.2` (`shift=8.0, cfg=3.5, steps=22`), Pass 4 `4x-UltraSharp.pth` (`1440×1080`) + `Practical-RIFE` (`rife49.pth` 24→48fps), `_evidence/` 한국 저작권 증빙 아카이빙(`episode_spec_snapshot.json`, `license_audit.json`, `render_provenance.json`)
- **B안 격리 최신 환경 준비 (`drama/setup_comfyui_b_isolated.ps1`)**: `ComfyUI v0.3.14` 무손상 유지, `C:\Users\USER\Desktop\ComfyUI_B_Latest` (`:8189`) + `extra_model_paths.yaml` (0 GB 중복 공유) 준비 완료
- **실사 3컷 Before vs After 실측 (`ref_01_remake` `cut_04`/`cut_08`/`cut_17`)**:
  - Before `640×480 @ 24fps` → After **`1440×1080`** (`cut_04` `814KB`, `cut_08` `1,919KB`, `cut_17` `4x-UltraSharp + RIFE 48fps 97f` `234.5s` 실측 OOM 0건, `COMFYUI_STILL_ALIVE=False`), `pytest tests/test_drama.py -q` **8/8 통과**

### ✅ Phase 7-b — 30컷 호흡형 스틸 FX · 감정별 TTS · 2D 웹툰(`Illustrious-XL v2.0`) 비교 실측 (2026-12-26)
- **30컷 분할 & `relaxed` 스틸 FX ([assembler.py](file:///G:/내%20드라이브/nova-assistant/drama/assembler.py), [script_engine.py](file:///G:/내%20드라이브/nova-assistant/drama/script_engine.py))**:
  - AI 영상 모션(Wan 2.2 / LivePortrait)은 보류(기존 파일 보존), `ref_01_remake` `ep_01`을 **`18컷 → 30컷`**으로 분할(`_bak_18cut/` 백업, 상한 `28→36`).
  - `prefer_still_only=True, pacing_mode="relaxed"` 추가: 패딩 `0.38s/0.60s`, 최소 `1.60s`, 줌 `1.00→1.06`·무플래시·무쉐이크, BGM `0.16` → `ep_01_FINAL.mp4` (`70.7초`, 평균 `2.36초/컷`).
- **음성 감정 개선 A+B ([tts_worker.py](file:///G:/내%20드라이브/nova-assistant/drama/tts_worker.py), [models.py](file:///G:/내%20드라이브/nova-assistant/drama/models.py))**:
  - A안: `EMOTION_TTS_PROFILES`로 `calm/shock/angry/smirk/sad`별 `rate/pitch/EQ` 동적 차등 적용 + `hero`를 `pitch` 지원 `ko-KR-InJoonNeural`로 전환 (`ref_01_remake/character_bible.json`).
  - B안: `Character.emotion_refs` 감정별 레퍼런스 슬롯 + `drama/setup_qwen3_tts.ps1` 격리 설치 스크립트 + `drama_projects/_shared/voice_refs/README_KO.md` 추가 (`pytest tests/test_drama.py -q` **8/8 통과**).
- **2D 웹툰 트랙 (`office_revenge_2d`, `Illustrious-XL-v2.0.safetensors` `6.46 GB`, OpenRAIL-M)**:
  - `drama/download_2d_model.ps1` & `drama/render_2d_characters.py` 추가, 단부루 태그 최적화로 **4인 캐릭터 시트(`2d_character_sheet.png`) 화풍 통일 완료**.
  - `ep_01` **12컷 파일럿(`42.85초`, `relaxed` 스틸 FX)** 실측 완료 (`cut_08` 은행원·`cut_10` 회의실 서류 더미 재생성 포함, 컷당 `~23초`).
  - 실사 vs 2D 6대 장면 1:1 비교 시트 검증 완료 (`real_vs_2d_compare.png`).

### ✅ Phase 8 — Hermes-style 자가 학습 폐루프 (`hermes_loop.py`) 이식 (2026-12-27)
- **bounded 마크다운 영구 메모리 (`MEMORY.md` · `USER.md`)**: `memory/` 폴더에 상한(`2,200 / 1,600자`, FIFO 트림)·중복 방지 저장, **0토큰 키워드 휴리스틱 자동 넛지**(취향·규칙·환경 신호 감지 시에만 백그라운드 LLM 추출).
- **동적 `SKILL.md` 자가 생성 & 지연 로딩 (`skills/<slug>/SKILL.md`)**: 프롬프트에는 1줄 요약 목차(`<=800자`)만 주입하고 `/skill <이름>` 실행 시 해당 본문만 로드 + `usage_count` 자동 누적.
- **텔레그램 명령 4종 추가 ([bot.py](file:///G:/내%20드라이브/nova-assistant/bot.py))**: `/memory [show|add|user|clear]` · `/skills [list|show|delete]` · `/save_skill <이름> [설명]` · `/skill <이름> [요청]`.
- **검증**: `pytest tests/test_hermes_loop.py -q` → **3 passed in 0.63s**.

---

## 4. 노바 보유 자율 도구 19종 매트릭스

| 구분 | 도구명 | 노출 조건 | 코드 레벨 안전 가드레일 |
| :--- | :--- | :---: | :--- |
| **읽기·조회 (10종)** | `read_file`, `compare_notes`, `list_inbox`, `web_search`, `fetch_url`, `list_todos`, `list_watchers`, `notion_search`, `mailbox_read`, `run_safe_job` | 상시 개방 | `.env`·키·`.git` 차단 · `run_safe_job` 4종 화이트리스트만 허용 |
| **쓰기·상태변경 (9종)** | `notion_add`, `notion_set_status`, `mailbox_send`, `write_note`, `add_todo`, `complete_todo`, `remember_fact`, `save_lesson`, `add_watcher` | **동적 개방** *(명시적 쓰기 의도 감지 시만)* | `notion_set_status` `'폐기'` 차단 · `write_note`는 `drafts/` 한정 · 우체통 1-Hop 제한 |

---

## 5. 객관적 검증 증적

### 5-0-a. Phase 6 AI 드라마 제작 모듈 (`/drama` v3) 실측 증적 (2026-12-24)

- **모듈 구성 (`drama/`)**: [models.py](file:///G:/내%20드라이브/nova-assistant/drama/models.py) · [character_bible.py](file:///G:/내%20드라이브/nova-assistant/drama/character_bible.py) · [script_engine.py](file:///G:/내%20드라이브/nova-assistant/drama/script_engine.py) · [image_worker.py](file:///G:/내%20드라이브/nova-assistant/drama/image_worker.py) · [tts_worker.py](file:///G:/내%20드라이브/nova-assistant/drama/tts_worker.py) · [assembler.py](file:///G:/내%20드라이브/nova-assistant/drama/assembler.py) · [pipeline.py](file:///G:/내%20드라이브/nova-assistant/drama/pipeline.py) · [download_wan22_models.ps1](file:///G:/내%20드라이브/nova-assistant/drama/download_wan22_models.ps1)
- **단위·E2E 테스트**: `python -m pytest tests/test_drama.py -q` **6/6 통과** (시리즈 격리·180° 시선·`looking at camera` 차단·`insert` FaceID OFF·`phone_ui` Pillow 렌더·`Wan 2.2 TI2V 5B` I2V 노드 배선·`LivePortraitKJ`·`Qwen3-TTS` 폴백·MP4 드롭인 조립).
- **실전 EP.01 v3 렌더 (`office_revenge/ep_01/final/ep_01_FINAL.mp4`)**:
  - `12컷`(가상 2분할 포함 `18 시각컷`, `50.91초`, `6.08 MB`), `COMFYUI_STILL_ALIVE=False` (VRAM 즉시 반환 확인).
  - `phone_ui`(`cut_01` 신한은행 입금 알림 / `cut_10` 긴급 수신 전화) 0초 한글 무오류 렌더, `insert`(`cut_02`/`cut_06`/`cut_09`) FaceID 비활성화 소품 컷, 밤 조명·수트 통일, D단조 서스펜스 BGM + `phone_buzz`/`paper_slam`/`impact_boom_v2` 합성.
  - 실측 회귀 수정 2건 반영: ① `SAMLoader` `AUTO → Prefer CPU` 전환으로 8GB VRAM OOM 방지, ② FFmpeg 세그먼트 `apad=whole_dur` 적용으로 패딩 구간 오디오-자막-영상 드리프트 완전 해소.
  - **`Wan 2.2 TI2V 5B Q4_K_M` 로컬 I2V 실전 가동 완료 (`ref_01_remake`, 4:3 18컷 · 60.36초)**:
    - 모델 3종(`10.78 GB`: `Wan2.2-TI2V-5B-Q4_K_M.gguf` `3.2 GB` · `Wan2_2_VAE_bf16.safetensors` `1.31 GB` · `umt5-xxl-enc-fp8_e4m3fn.safetensors` `6.27 GB`) 확보 완료.
    - ComfyUI `v0.3.14` 코어 무수정 상태로 `ComfyUI-WanVideoWrapper` 호환 패치(`apply_rope1` in `model.py`, `Wan21/Wan22` in `latent_preview.py`·`nodes_model_loading.py`) → 10개 노드 전부 정상 로드 확인.
    - **물리 액션 5컷(`cut_04` 노트 정리 `diff=56.97`, `cut_07` 유리문 퇴사 `diff=61.82`, `cut_08` 감사팀 3인 보행 `diff=72.43`, `cut_15` 엘리베이터 전진 `diff=58.79`, `cut_17` 재무 서류 펜 이동 `diff=28.27`)** RTX 4060 8GB 실전 생성(컷당 ~310~388초, `COMFYUI_STILL_ALIVE=False`).
    - 최종 산출물: `18컷 중 15컷 실제 모션 MP4`(Wan 2.2 5컷 + LivePortrait 10컷), `ep_01_FINAL.mp4` (`7.64 MB`), `ref_vs_ours_side_by_side.mp4` (`6.32 MB`).

### 5-0. Phase 5 C안 1차 MVP 실측 증적 (2026-12-23)

- **단위·회귀 테스트**: `python -m py_compile memory.py agy_bridge.py bot.py` 통과, `python -m pytest -q` **41 passed** *(기존 노션 이관 미반영 레거시 `add_todo` 1건 별도)* — 의도 라우터·수동 모드·75%/100% 상한 폴백·Sticky 3턴(생성/이어쓰기/자동복구)·`/reset` 동시초기화·grounding 리다이렉트 치환 전항목 통과.
- **라이브 2턴 지속 세션 스모크 (`gemini-4-hydrogen-medium`)**:
  - 1턴 (`"유튜브에서 영상 편집 기초 강의 링크 2개만 한국어로 찾아줘"`): `ok=True`, `28.5s`, 실제 한국어 강의 2건(비됴클래스 프리미어 프로 2026 · 다빈치 리졸브 1-20 합본) 반환.
  - 2턴 (`"방금 찾아준 2개 중에 완전 초보자가 제일 먼저 볼 1개만..."`): `resumed=True`, `turn_count=2`, 증분 ~10.3초 만에 1턴 문맥을 정확히 참조해 2번(무료 다빈치 리졸브) 선정.
  - Grounding 리다이렉트 병렬 치환 실측: `<0.5s` 만에 `youtube.com/watch?v=LTY80UnUUbY`, `youtube.com/watch?v=hx9Z3GC0Ii8` 실제 URL 복원 확인.

### 5-1. Phase 4 실측 성적표 (2026-12-23 · 로컬 `qwen2.5:7b` 전면 테스트)

| 실무 직무 (`domain`) | 기존 버전 (전체 / 검증셋) | 신규 2층 카드팩 (전체 / 검증셋) | 변화 | 검증 결과 |
| :--- | :---: | :---: | :---: | :--- |
| **🎓 국비지원·직종 탐색 (`career_edu`)** | `85.2점` / `87.0점` | **`92.4점` / `98.2점`** | **+7.2 / 검증 +11.2** | `v002` 승인 적용 (11/12 통과) |
| **📚 리서치 조사원 (`resources`)** | `69.9점` / `73.8점` | **`75.8점` / `92.8점`** | **+5.9 / 검증 +19.0** | 승인 대기 (공통5+분야팩12, 1회 ~980t) |
| **🎬 영상 편집 PD (`video`)** | `60.2점` / `63.5점` | **`92.0점` / `82.0점`** | **+31.8 / 검증 +18.5** | 승인 대기 (8문항, 7/8 통과) |
| **📝 블로그 작가 (`blog`)** | `91.4점` / `87.5점` | **`100.0점` / `100.0점`** | **+8.6 / 만점** | 승인 대기 (7문항, 7/7 통과) |
| **💰 경리·정산 (`finance`)** | `73.8점` / `75.0점` | **`77.5점` / `85.0점`** | **+3.7 / 검증 +10.0** | 승인 대기 (8문항) |
| **🛠️ 문의·에러 (`ops_support`)** | `80.0점` / `81.7점` | **`90.6점` / `91.7점`** | **+10.6 / 검증 +10.0** | 승인 대기 (9문항, 7/9 통과) |

- **네이버 `"로컬 AI"` 1~10위 실측**: 공식 Open API + `m.blog.naver.com` **10/10건 파싱 성공** (1~3위 평균 제목 `38.3자` · 키워드 앞배치 `67%` · 비교어 `67%` · 본문 중앙값 `4,858자` · 사진 중앙값 `7장`), 로컬 7B 한국어 조합 분석 검증(13초).
- **단위·API 테스트 & 라이브 UI**: `python -m pytest tests/test_dojo.py -q` **5/5 통과**, `http://127.0.0.1:8766/dojo` **HTTP 200**, `distill_logs.jsonl` **53 / 300건** 자동 적재 확인.

### 5-2. Phase 0~3 실측 증적 (2026-12-16)

| 검증 항목 | 실행 결과 | 비고 |
| :--- | :--- | :--- |
| **전체 단위·통합 테스트** (`python -m pytest -q`) | **31 passed in 16.05s** | 보안 차단·Hot-Reload·네이티브 툴·서킷 브레이커·Overnight·FFmpeg 실렌더 전부 통과 |
| **라이브 `qwen2.5:7b` 네이티브 툴 호출** | `tools_used=['run_safe_job']`, `cb=False` | `"노션 대기 건수 체크해줘"` 1턴 정확 적중, 쓰기 도구 오호출 `0건` |
| **라이브 RAG 색인 & 랭킹** | `indexed=92`, 1·2위 `92점`·`91점` 취업 S급 | 85 지식 + 7 MOC 통합, `🔥 즉시적용` 우선 노출 |
| **라이브 모닝 브리핑** | S급 Top 3 (`94·93·92점`) + 우체통 정상 집계 | `jabi.db` + 92건 RAG 실데이터 기준 |
| **실제 FFmpeg 쇼츠 렌더** | 1080×1920 + ASS 자막 + `-14 LUFS` MP4 생성 | 3초 합성 영상·오디오 실렌더 통과 |
| **라이브 봇 & 상태 API (`:8766`)** | `state: IDLE`, `model: qwen2.5:7b` | Windows Scheduled Task `NovaAssistantBot` 정상 상주 |

---

## 6. 적용된 지식 베이스 출처

- `01_ai_agents/33_1인_AI에이전트_MCP_사이드카_운영보안_비용표준.md` (`S 90`) — 3단 모델 라우팅, 코드 레벨 Deny Rules, 시크릿 격리
- `01_ai_agents/20_오버나잇_자율코딩_스킬_overnight.md` (`S 92`) — 가역성 경계, 독립 검수, 아침 5칸 브리핑
- `01_ai_agents/21_앤트로픽_단일루프_통합_서브에이전트_최적화.md` (`S 94`) — 단일 루프 통합, 지연 로딩(동적 도구 필터링)
- `02_monetization_youtube/19_보이스오버_유튜브쇼츠_리텐션_오디오후처리_표준.md` (`S 91`) — `-14 LUFS / -1.0 dBTP` FFmpeg 체인, 쇼츠 안전영역 자막
- `01_ai_agents/26_카파시_보리스체르니_실전AI세팅_10가지.md` (`S 92`) — `AutoResearch`(수정→정량 채점→상승 유지/하락 롤백) 수련 루프
- `01_ai_agents/53_앤트로픽_하네스경량화_Unhobbling_CLAUDEmd_prompt_audit.md` (`A+ 86`) — 토큰 상한(1,500t) 및 2층 동적 팩 로딩으로 규칙 비대화 방지
- `01_ai_agents/43_AI비서_자비JABI_100퍼센트_자체구현_설계서.md` (`A+ 86`) & `16_로컬AI_파인튜닝_AI직원_만들기.md` (`A+ 86`) — 스타일 부품 라이브러리·애매한 줄 질문·증류 로그 축적
- `02_monetization_youtube/18_네이버블로그_홈판_CRank_DIA_저품질방어_가이드.md` (`S 91`) & `00_기초_오디오_음향원리_dB_EQ_컴프_LUFS.md` (`A+ 84`) — 네이버 저품질 방어·오디오 음향 기초 카드

---

## 7. 향후 확장 백로그 (국비지원 취업 준비 병행 · 선택 검토)

- [x] **일반 텔레그램 채팅(`llm.py`) Dojo 바인더 자동 연동 & URL/가짜JSON 코드 가드레일 (2026-12-23 완료)**: `load_dojo_context_for_query()`로 6대 직무 2층 팩을 일반 채팅에 동적 주입하고, `web_search` 병렬 HTTP 생존 검수(`verify_search_results`)·중국어(`/cn/`) 및 미검증 URL 자동 제거·`hallucinated_promise` 맹목 검색 버그 수정·기억 회상 도구 필터 보정 완료
- [ ] **웹 관제실(`[모의고사 다시 돌리기]` 버튼) 추가**: CLI 없이 `:8766/dojo`에서 바로 로컬 7B 재평가 실행
- [ ] **음성 복제 연동 (`Qwen3-TTS`)**: 본인 10초 클린 샘플 확보 후 `/voice` 보이스오버 초안 트랙 생성 연동
- [ ] **국비지원 과정(KDT·내일배움카드) 다각도 탐색 워처**: `/watch 추가`로 관심 직종별 국비 과정 개강·후기 자동 모니터링
- [ ] **파인튜닝 (Colab 무료 QLoRA)**: `distill_logs.jsonl` **300건 이상** 누적 시 `qwen2.5:7b-nova` 커스텀 어댑터 1회 증류

---

## 📚 적용된 지식 (Applied Knowledge)
- [[NOVA_SYSTEM_GUIDE]]
- [[SYSTEM_OPERATION_GUIDE]]
- [[33_1인_AI에이전트_MCP_사이드카_운영보안_비용표준]]
- [[20_오버나잇_자율코딩_스킬_overnight]]
- [[21_앤트로픽_단일루프_통합_서브에이전트_최적화]]
- [[19_보이스오버_유튜브쇼츠_리텐션_오디오후처리_표준]]
- [[개념_로컬AI_비용최적화]]
- [[개념_하네스_에이전트루프]]
