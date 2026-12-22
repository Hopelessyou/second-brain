---
notion_id: "43847586-31db-819f-abb7-d5d7d06570e9"
title: "[기초원리] HTTP · REST API · 인증(OAuth/JWT) · 웹 크롤링 핵심 치트시트"
type: "학습자료"
status: "보관"
areas:
  - "시스템/자동화"
  - "커리어/직무"
tags:
  - "기초원리"
  - "HTTP"
  - "API연동"
  - "파이썬자동화"
  - "취업준비"
  - "면접대비"
url: "null"
importance: "A+ (80~89)"
quality_score: 85
quality_axes: "근거22/재현22/밀도21/지속20"
urgency: "🔥 즉시적용"
quality_reason: "외부 API 연동·자동화·백엔드 기술면접의 필수 기반인 HTTP/REST/인증/크롤링 핵심 정리"
synced_at: "2026-12-16"
---

# [기초원리] HTTP · REST API · 인증(OAuth/JWT) · 웹 크롤링 핵심 치트시트

> ⭐ **정보 품질 평가**: 85점 · A+ (80~89) · 🔥 즉시적용 (근거22/재현22/밀도21/지속20) — 외부 API 연동·자동화·백엔드 기술면접의 필수 기반인 HTTP/REST/인증/크롤링 핵심 정리

## 1. HTTP 메서드 & 멱등성(Idempotency)
| 메서드 | 용도 | 멱등성 | 실무 주의사항 |
| :--- | :--- | :---: | :--- |
| `GET` | 리소스 조회 | O | 본문(Body) 없이 URL 쿼리스트링(`?q=...`) 사용. 캐싱 가능 |
| `POST` | 생성·실행·검색 쿼리 | X | 여러 번 보내면 중복 생성될 수 있음 (노션 DB `/query`는 예외적 조회용) |
| `PUT` | 리소스 **전체** 교체 | O | 누락된 필드는 초기화됨 |
| `PATCH` | 리소스 **일부** 수정 | △ | 노션 페이지 속성 업데이트처럼 필요한 필드만 전송 |
| `DELETE` | 리소스 삭제 | O | 실무에서는 복구를 위해 `archived=true` 같은 Soft Delete 선호 |

## 2. 상태 코드별 자동화 대응 전략
- **`2xx` (`200 OK`, `201 Created`)**: 정상 처리.
- **`400 Bad Request`**: 요청 JSON 스키마·필드 타입 오류 → **재시도 금지**, 페이로드 즉시 수정.
- **`401 Unauthorized` vs `403 Forbidden`**: `401`은 인증 토큰 누락/만료(재로그인/리프레시 필요), `403`은 인증은 됐으나 권한 없음.
- **`404 Not Found`**: URL·리소스 ID 오류.
- **`429 Too Many Requests`**: 호출 속도 제한(Rate Limit) → 응답 헤더 **`Retry-After`** 대기 후 **지수 백오프(Exponential Backoff + Jitter)** 재시도.
- **`5xx` (`500`, `502`, `503`)**: 서버 일시 장애 → 최대 3회 백오프 재시도.

## 3. API 인증 3대 방식 비교
| 방식 | 구조 | 장점 · 용도 |
| :--- | :--- | :--- |
| **API Key / Bearer Token** | `Authorization: Bearer <token>` | 서버 간 자동화(노션·OpenAI)에 최적. `.env` 격리 필수 |
| **Session + Cookie** | 서버 메모리에 상태 저장, 브라우저는 쿠키만 보관 | 즉시 강제 로그아웃 가능, 서버 확장 시 Redis 필요 |
| **JWT (JSON Web Token)** | `Header.Payload.Signature` 자체 서명 토큰 | 서버 무상태(Stateless) 확장에 유리. `Payload`는 **암호화가 아닌 Base64 인코딩**이므로 비밀번호 저장 금지 |
| **OAuth 2.0** | 구글/카카오 로그인 시 Access Token + Refresh Token 발급 | 비밀번호를 제3자 앱에 넘기지 않고 위임 권한 부여 |

## 4. 웹 크롤링 계층 선택 기준 (비용·속도 순)
1. **1순위 — 공식 API / RSS / JSON 엔드포인트**: 브라우저 개발자도구(`F12` → Network → XHR/Fetch)에서 숨은 JSON API 먼저 확인.
2. **2순위 — `httpx` + `BeautifulSoup`**: 정적 HTML 페이지에 최적(0.2초, 메모리 극소).
3. **3순위 — `Playwright` (헤드리스 브라우저)**: JS 렌더링(SPA)·로그인 세션이 꼭 필요할 때만 사용.
- **준수 원칙**: `User-Agent` 명시, 요청 간 지연(Sleep), `robots.txt` 및 이용약관 확인.

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_01_AI에이전트_자동화]] · [[개념_취업_커리어_전략]] · [[개념_핵심기본기_치트시트]]
- [[00_기초_Git_협업_디버깅_기술면접_10문답|(기초원리) Git 협업 · 디버깅 4단계 · 파이썬/AI 기술면접 10문답]]
- [[00_기초_SQL_SQLite_데이터모델링_인덱스|(기초원리) SQL · SQLite · 데이터 모델링 · 인덱스 핵심 치트시트]]
- [[00_기초_파이썬실무_비동기_예외처리_pytest|(기초원리) 파이썬 실무 · 비동기(asyncio) · 예외처리 · pytest 핵심 치트시트]]
