---
updated: 2026-12-16
type: 실행자산
tags:
  - 노바
  - 로컬AI
  - 고도화
  - 진행현황
  - 자동화
---

# 🚀 노바(Nova) 로컬 AI 고도화 진행 현황 보고서

> **최종 업데이트**: `2026-12-16 17:17` | **진행 상태**: **B안 전 단계(Phase 0 ~ Phase 3) 100% 완료 & 실기동 검증**  
> **실행 환경**: `ASUS TUF Gaming F17` (`i9-13900H` · `32GB RAM` · `RTX 4060 8GB VRAM`) · Ollama `qwen2.5:7b` (`16K`) · 포트 `127.0.0.1:8766`  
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
| **자동화 테스트 (`pytest`)** | 25 passed | **31 passed** (`16.05s`, FFmpeg 실렌더·보안·네이티브 툴·Overnight 포함) | ✅ 완료 |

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

---

## 4. 노바 보유 자율 도구 19종 매트릭스

| 구분 | 도구명 | 노출 조건 | 코드 레벨 안전 가드레일 |
| :--- | :--- | :---: | :--- |
| **읽기·조회 (10종)** | `read_file`, `compare_notes`, `list_inbox`, `web_search`, `fetch_url`, `list_todos`, `list_watchers`, `notion_search`, `mailbox_read`, `run_safe_job` | 상시 개방 | `.env`·키·`.git` 차단 · `run_safe_job` 4종 화이트리스트만 허용 |
| **쓰기·상태변경 (9종)** | `notion_add`, `notion_set_status`, `mailbox_send`, `write_note`, `add_todo`, `complete_todo`, `remember_fact`, `save_lesson`, `add_watcher` | **동적 개방** *(명시적 쓰기 의도 감지 시만)* | `notion_set_status` `'폐기'` 차단 · `write_note`는 `drafts/` 한정 · 우체통 1-Hop 제한 |

---

## 5. 객관적 검증 증적 (2026-12-16 실측)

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

---

## 7. 향후 확장 백로그 (취업 최우선 이후 선택 검토)

- [ ] **음성 복제 연동 (`Qwen3-TTS`)**: 본인 10초 클린 샘플 확보 후 `/voice` 보이스오버 초안 트랙 생성 연동
- [ ] **로컬 코드 경로 이관 검토**: Google Drive 가상 마운트(`G:\`) 간헐 해제 대비, `nova-assistant` 실행 코드를 `C:\` 로컬 SSD로 두고 GitHub/드라이브로 백업하는 구조 전환
- [ ] **채용 워처 실전 등록**: `/watch 추가`로 원티드·점핏·로켓펀치 등 파이썬/AI 자동화 핵심 키워드 2~3개 등록 및 실전 가동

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
