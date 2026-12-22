---
notion_id: "42c47586-31db-817d-bee0-eceb0119e744"
title: "[시즌 4] 제미나이 NEON 2주 실사용 후기 + Antigravity CLI(agy) · huddle 멀티에이전트 가이드"
type: "영상"
status: "보관"
areas:
  - "시스템/자동화"
  - "커리어/직무"
tags:
  - "제미나이4"
  - "안티그래비티"
  - "클로드코드"
  - "AI모델비교"
  - "멀티에이전트"
  - "CLI"
  - "비용최적화"
url: "https://www.youtube.com/watch?v=wVhwS843KeI"
importance: "A (70~79)"
quality_score: 78
quality_axes: "근거19/재현20/밀도20/지속19"
urgency: "🔥 즉시적용"
quality_reason: "Gemini 4 NEON High 2주 헤비 실측(할당량 20% 소진)과 Claude Opus 5.5 미감 vs 구현력 대결, agy+claude를 huddle TUI 스플릿으로 조합하는 실전 CLI 가이드"
synced_at: "2026-12-22"
---

# [시즌 4] 제미나이 NEON 2주 실사용 후기 + Antigravity CLI(`agy`) · `huddle` 멀티에이전트 가이드

> ⭐ **정보 품질 평가**: 78점 · A (70~79) · 🔥 즉시적용 (근거19/재현20/밀도20/지속19) — Gemini 4 NEON High 2주 헤비 실측(할당량 20% 소진)과 Claude Opus 5.5 미감 vs 구현력 대결, `agy`+`claude`를 `huddle` TUI 스플릿으로 조합하는 실전 CLI 가이드

- **원본**: https://www.youtube.com/watch?v=wVhwS843KeI *(채널: 편집자P · 20.4분)*

---

## 1. 핵심 요약 (Executive Summary)

- **Gemini 4 NEON 2주 실사용 총평**: Ultra(\$100) 요금제 기준, **Claude Opus 5.5 Max급 꼼꼼함과 구현력**을 절반 이하 비용·훨씬 빠른 속도로 제공. NEON High로 2주 헤비 작업해도 **주간 한도의 20%만 소진(3일 16시간 잔여)**할 정도로 토큰 여유가 압도적 *(Pro 월 \$20에서도 Antigravity 내 Carbon·NEON·Hydrogen 사용 가능)*.
- **Antigravity 진영의 전략적 우위**: Google Workspace·Drive 네이티브 연동 + 구글의 자사 서비스 외부 MCP 호출 제한/과금 흐름 속에서 구글 생태계 내 에이전트 가치가 상승.
- **결정적 트레이드오프 ('미감' vs '공돌이 구현력')**:
  - **Claude Opus 5.5**: 컬러·타이포그래피·감성적 UX 미감이 독보적 *(단, 애니메이션 렌더링 렉·최적화 누락 경향)*.
  - **Gemini 4 NEON**: 기능 완성도·물리/로직 디테일·자체 Visual QA 스크립트 검증이 탁월하나 상대적으로 단조로운 '공돌이 스타일' 미감.
- **최적 조합**: 단일 모델 올인 대신 **`huddle` TUI 화면 분할**에서 좌 **`agy`(NEON High)** + 우 **`claude`(Opus High/Mid)**를 띄워 역할 분업 및 상호 크로스체크.

---

## 2. 실전 비교 & GUI vs CLI 가이드

### A. 동일 프롬프트 2종 직접 대결 (HyperFrames & 랜딩 페이지)
- **모션 타이포그래피(HyperFrames)**: Opus 5.5는 다크+브라운/화이트 배색과 리듬감이 우수, NEON은 기능 작동 위주·단조로운 레이아웃.
- **랜딩 페이지(`localhost:4101` vs `4102`)**: Opus 5.5는 감성적 비주얼 압도(약간 렉), NEON은 빛 굴절 등 정밀 로직+자체 비주얼 QA 스크립트 검증까지 완료(깔끔하지만 평범한 미감).

### B. Antigravity 2.0 (GUI) vs `agy` (CLI) 비교

| 구분 | Antigravity 2.0 (Desktop GUI) | `agy` (Antigravity CLI) | 비고 |
| :--- | :--- | :--- | :--- |
| **장점** | 시각적 편안함, 입문 쉬움 | IDE UI 락인 없음, 멀티에이전트 스플릿 최적 | 웹 Gemini 코딩/AI Studio는 비추천 |
| **핵심 세팅** | 프로젝트 폴더 먼저 열고 실행 | 설치 후 터미널 완전 재시작 → 프로젝트 폴더 이동 → `/model`로 NEON High 선택 | Windows 상태줄 한글/특수 구문 주의 |
| **고급 활용** | 단일 워크스페이스 작업 | **`huddle` TUI** `Split Right`로 좌 `agy` + 우 `claude` 병렬 구동 | 동일 스펙 병렬 구현 & 교차 코드 리뷰 |

---

## 3. 실전 적용 워크플로우 (Windows PowerShell 기준)

1. `agy` 설치 후 PowerShell 터미널 재시작(PATH 반영) → 반드시 대상 프로젝트 폴더 안에서 실행(루트 실행 금지).
2. `/model`로 `Gemini 4 NEON (High)` 선택 *(참고: `01_ai_agents/28_제미나이4_사고수준_모델비교_가이드.md` 기준 Xhigh는 2.3배 토큰 소모 대비 효율 체감이 크므로 High/Medium 주력)*.
3. `huddle` TUI 실행 후 화면 분할(`Split Right`)로 `agy`(백엔드·파싱·QA·크로스체크) + `claude`(UI 미감·카피·최종 디자인) 역할 분리.
4. **내 프로젝트 라우팅 원칙**:
   - 포트폴리오 랜딩·모션 첫인상: 미감 강점 모델 또는 명확한 시각 레퍼런스(`44_AI디자인_taste_skill_cook`) 선제공.
   - 데이터 파이프라인·자동화·QA 테스트: 토큰 여유가 큰 **Gemini 4 NEON High/Medium** 주력 투입.

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_01_AI에이전트_자동화]] · [[개념_로컬AI_비용최적화]] · [[개념_하네스_에이전트루프]]
- [[28_제미나이4_사고수준_모델비교_가이드|제미나이 4 사고 수준, Low부터 Xhigh까지 뭐가 다를까 — Argon·Hydrogen·Neon 비교]]
- [[01_클로드_코덱스_안티그래비티_팀_운영법|클로드·코덱스·안티그래비티를 한 팀으로 돌리는 법]]
- [[21_앤트로픽_단일루프_통합_서브에이전트_최적화|Anthropic이 말하는 에이전트가 더 이상 필요 없는 이유 (지금 바로 확인하세요)]]
