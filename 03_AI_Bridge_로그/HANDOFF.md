---
updated: 2026-12-26
source: "G:\내 드라이브\AI_Supercomputer\0_AI_Bridge\HANDOFF.md"
type: 실행자산
tags:
  - 인수인계
  - 로그
---

# 🔄 멀티 PC 작업 핸드오프 로그 (HANDOFF)

> 게이밍 PC(`DESKTOP-SS8RHFH`) ⮀ 갤럭시북(`HAGAL`) 간 작업 맥락을 이어받기 위한 최신 요약 로그입니다. (최신 항목이 위에 추가됩니다.)

---

## [2026-12-23 03:47] PC: DESKTOP-SS8RHFH
- **프로젝트**: `G:\내 드라이브\nova-assistant` (Phase 4: **Nova Dojo** 2층 부품 바인더 · 배치 수련장 · 네이버 1~10위 SERP 분석기 · Stitch 웹 UI)
- **완료**:
  - `dojo/` 패키지(`store.py`, `golden.py`, `engine.py`, `packs_catalog.py`, `naver_analyzer.py`, `dojo_ui.html`) 신설: Google Drive 안전한 불변 JSON 스냅샷·무손실 롤백, `공통+분야팩` 2층 동적 로딩(1회 1,500t 상한), 6대 실무 직무(`resources`, `career_edu`[국비지원·다직종], `video`, `blog`, `finance`, `ops_support`) 로컬 `qwen2.5:7b` 전면 실측 검증 완료 (`tests/test_dojo.py` 5/5 통과, `distill_logs.jsonl` `53/300건` 축적).
  - Stitch로 `:8766/dojo` 웹 관제실 전면 리디자인(좌측 사이드바·4 KPI·4탭·취소선 없는 2열 Diff·빠른 롤백 바), 텔레그램 `/dojo` 및 `/dojo naver <키워드>` 연동, `notion_pre_gate.py` 팩 자동 로드 연동, 옵시디언(`NOVA_SYSTEM_GUIDE.md` · `NOVA_UPGRADE_LOG.md`) 반영 완료.
- **주의/보류**: `career_edu`는 `v002` 적용 완료, 나머지 5개 직무의 신규 2층 카드팩은 `:8766/dojo` 승인 대기(`staging`) 상태. 일반 텔레그램 채팅(`llm.py`) 자동 바인더 주입은 차기 백로그.
- **다음 할 일**:
  1. `http://127.0.0.1:8766/dojo`에서 5개 직무 승인 대기 후보안 검토 후 승인(`v002`/`v003` 적용)
  2. 필요 시 일반 텔레그램 채팅(`llm.py`)에도 6대 직무 Dojo 바인더 자동 연동

---

## [2026-12-15 21:13] PC: HAGAL
- **프로젝트**: `03_Second_Brain/개인_프로필` (여유자금 500만 원 반영 및 12/15 기준 신규 취업·훈련 일정 수립)
- **완료**: [현재_상황_및_목표_분석.md](file:///G:/내%20드라이브/AI_Supercomputer/03_Second_Brain/개인_프로필/현재_상황_및_목표_분석.md), [국비지원_취업_분석_정리.md](file:///G:/내%20드라이브/AI_Supercomputer/03_Second_Brain/개인_프로필/국비지원_취업_분석_정리.md)에 서울 집 정산·대출 완납(4,763만 원) 후 **여유자금 500만 원** 확보 상태를 반영하고, `2026-12-15` 기준 5단계 신규 취업·훈련 일정(12/16~20 고용24 신청·학원 문의 → 대기기 소방 2급 5일 취득 → 1~2월 입과 → 2~6월 공조냉동 수료·전기 필기 → 7~9월 취업·전기 실기)으로 전면 재편
- **주의/보류**: 차량 관련 비용(할부/유지비) 상세 금액 및 옥상 방수 미수금(약 400만 원) 회수 여부는 추후 반영 필요
- **다음 할 일**:
  1. 내일(12/16) [고용24](https://www.work24.go.kr) 국민취업지원제도(1유형)·내일배움카드 신청 및 영진(`053-983-8877`)·영남기술(`053-427-3350`) 1~2월 개강 일정 유선 확인
  2. 국취제 승인 대기 중 한국소방안전원 **소방안전관리자 2급**(5일) 신청 및 옥상 방수 미수금 회수 마무리

---

## [2026-12-10 03:14] PC: HAGAL (갤럭시북 3)
- **프로젝트**: `G:\내 드라이브\jecheol-wiki` (관리자 보안 콘솔 `/admin` 구축 및 프로덕션 배포)
- **완료**:
  - Supabase 마이그레이션(`add_admin_moderation_tables`) 적용: `blocked_actors`(IP·쿠키 해시 차단), `admin_audit_logs`(감사 로그) 테이블 및 `jw_check_blocked`·`jw_admin_*` RPC 8종 구축, `jw_submit_rating` 차단 검사 통합
  - [server.mjs](file:///G:/내%20드라이브/jecheol-wiki/server.mjs)·[lib/supabase.mjs](file:///G:/내%20드라이브/jecheol-wiki/lib/supabase.mjs)·[vercel.json](file:///G:/내%20드라이브/jecheol-wiki/vercel.json)에 HMAC-SHA256 무상태 관리자 세션 인증(초기 계정 `admin / 1234`, `ADMIN_USERNAME`·`ADMIN_PASSWORD`·`ADMIN_SESSION_SECRET` 환경변수 오버라이드 지원), 악의적 리뷰·광고 조작 자동 탐지 엔진(링크·연락처·협찬 키워드·비방·저평점 테러·동일 IP/쿠키 집중·복사 도배·15분 버스트·위키 본문 훼손), 차단 목록 쓰기 방어, `/api/admin/*` API 구현
  - [admin.html](file:///G:/내%20드라이브/jecheol-wiki/public/admin.html)·[admin.css](file:///G:/내%20드라이브/jecheol-wiki/public/admin.css)·[admin.js](file:///G:/내%20드라이브/jecheol-wiki/public/admin.js) 5개 탭 콘솔(어뷰징 레이더, 리뷰·별점 감시, 위키 편집 감사·롤백, 맛집 콘텐츠 관리, 차단 관리·감사 로그) 구현 및 Vercel 프로덕션 배포(`dpl_4LQ3brPHbVjWTGFy8ZXdt1J8vKVt`, https://jecheol-wiki.vercel.app/admin) 완료
- **주의/보류**: 초기 비밀번호가 요청대로 `1234`로 설정되어 있으며 `jw_admin_*` RPC가 `anon` 키로 호출 가능 상태. 공개 운영 전 Vercel 환경 변수에 `ADMIN_PASSWORD`·`ADMIN_SESSION_SECRET`·`SUPABASE_SECRET_KEY`를 추가하고 Supabase `jw_admin_*` RPC의 `anon` 실행 권한 회수 권장
- **다음 할 일**:
  1. 공개 운영 시 Vercel 환경 변수에서 `ADMIN_PASSWORD`, `ADMIN_SESSION_SECRET` 변경
  2. Supabase `sb_secret_...` 키 발급 후 Vercel `SUPABASE_SECRET_KEY` 등록 및 `jw_admin_*` `anon` 권한 회수

---

## [2026-12-10 03:03] PC: HAGAL (갤럭시북 3)
- **프로젝트**: `G:\내 드라이브\jecheol-wiki` (제철위키 Supabase Postgres + Storage 전면 이관 및 Vercel 프로덕션 배포)
- **완료**:
  - 서울 리전(`ap-northeast-2`) 무료 Supabase 프로젝트 `jecheol-wiki` (`xwqrffwhdvxpmniperjt`, https://xwqrffwhdvxpmniperjt.supabase.co) 생성
  - Postgres 스키마 4개 테이블(`seasonal_ingredients`, `restaurants`, `restaurant_revisions`, `restaurant_ratings`), RLS 정책, 원자적 위키/별점 RPC 5종, 공개 읽기 전용 Storage 버킷 `jecheol-images` 구축 및 실사 이미지 **21종** + **72종 식재료 · 30곳 맛집 · 30건 리비전 · 39건 별점** 이관 완료
  - Zero-Dependency 어댑터([lib/supabase.mjs](file:///G:/내%20드라이브/jecheol-wiki/lib/supabase.mjs)) 구축 및 [server.mjs](file:///G:/내%20드라이브/jecheol-wiki/server.mjs)·[index.html](file:///G:/내%20드라이브/jecheol-wiki/public/index.html)·[app.js](file:///G:/내%20드라이브/jecheol-wiki/public/app.js) 연동, Vercel 환경변수(`SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`, `SUPABASE_STORAGE_BUCKET`) 등록 후 프로덕션 배포(`dpl_6HacGVRTrnALwGJoVFZrM6b7938q`, https://jecheol-wiki.vercel.app) 완료
  - 라이브 브라우저 E2E 검증 완료: `/api/bootstrap` `dataSource: "supabase"`, 72종 식재료·30곳 맛집·Storage 이미지 전부 HTTP 200, 콘솔/네트워크 에러 0건
- **주의/보류**: 나무위키식 익명 편집/별점 지원을 위해 `jw_*` RPC가 `anon` 실행 허용(`SECURITY DEFINER`) 상태. 추후 서버 전용 시크릿 키(`SUPABASE_SECRET_KEY`)를 Vercel에 추가하면 `anon` 실행 권한을 회수해 보안을 더 강화할 수 있음
- **다음 할 일**:
  1. 필요 시 Supabase 대시보드에서 `sb_secret_...` 키 발급 후 Vercel `SUPABASE_SECRET_KEY`로 등록하고 `jw_*` RPC의 `anon` 실행 권한 회수
  2. 봄·여름·가을 식재료 실사 사진 추가 시 `jecheol-images` 버킷 업로드 및 `seasonal_ingredients.image_url` 업데이트

---

## [2026-12-09 15:10] PC: HAGAL (갤럭시북 3)
- **프로젝트**: `0_AI_Bridge` (대화 로그 동기화) / `02_Active_Projects/ai_server` (원격 복구 스크립트)
- **완료**:
  - `admin_setup.ps1`에 `tailscale set --unattended` 자동 설정 추가 (재부팅 후 로그인 화면에서도 RDP/SSH 접속 유지)
  - PC별 대화 원문(`transcript.jsonl` + 아티팩트 `.md`) 15분 단방향 자동 백업 구축 (`sync_chat_logs.ps1`, `run_sync_chat_logs_silent.vbs`, `Register_ChatLog_Sync.bat`) 및 `HAGAL` 스케줄 등록·검증 완료
  - 루트 `AGENTS.md`에 핸드오프 및 `chat_logs` 자동 참조 규칙 등록
- **주의/보류**: 게이밍 PC(`100.73.170.12`)가 `12/09 06:30:23` 이후 오프라인(Windows 정기 업데이트 재부팅 추정)이라 게이밍 PC 측 적용은 귀가 후 필요
- **다음 할 일**:
  1. 게이밍 PC 로그인 후 관리자 PowerShell에서 `tailscale set --unattended` 실행 (또는 `원격_기능_원클릭_복구.bat` 실행)
  2. 게이밍 PC에서 `0_AI_Bridge\Register_ChatLog_Sync.bat` 더블클릭해 게이밍 PC 대화 로그 15분 백업 등록

---

## 📚 적용된 지식 (Applied Knowledge)
- [[SYSTEM_OPERATION_GUIDE]]
