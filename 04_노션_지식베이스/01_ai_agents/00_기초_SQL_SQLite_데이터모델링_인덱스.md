---
notion_id: "43847586-31db-8135-bc00-edaa6a996802"
title: "[기초원리] SQL · SQLite · 데이터 모델링 · 인덱스 핵심 치트시트"
type: "학습자료"
status: "보관"
areas:
  - "시스템/자동화"
  - "커리어/직무"
tags:
  - "기초원리"
  - "SQL"
  - "데이터베이스"
  - "파이썬자동화"
  - "취업준비"
  - "면접대비"
url: "null"
importance: "A+ (80~89)"
quality_score: 85
quality_axes: "근거22/재현22/밀도20/지속21"
urgency: "🔥 즉시적용"
quality_reason: "마케팅 데이터 집계·로컬 SQLite 운영·기술면접 쿼리 질문에 바로 쓰는 DB 핵심 원리"
synced_at: "2026-12-16"
---

# [기초원리] SQL · SQLite · 데이터 모델링 · 인덱스 핵심 치트시트

> ⭐ **정보 품질 평가**: 85점 · A+ (80~89) · 🔥 즉시적용 (근거22/재현22/밀도20/지속21) — 마케팅 데이터 집계·로컬 SQLite 운영·기술면접 쿼리 질문에 바로 쓰는 DB 핵심 원리

## 1. SQL 실행 순서 (작성 순서와 다름!)
> **작성 순서**: `SELECT` → `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `ORDER BY` → `LIMIT`  
> **실제 실행 순서**: **`FROM/JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`**
- **면접 핵심**: `WHERE`는 그룹화 **전** 개별 행 필터링, `HAVING`은 `GROUP BY` **후** 집계 결과(`COUNT(*) >= 3`) 필터링.

## 2. `JOIN` 2대 핵심 & N+1 문제
- **`INNER JOIN`**: 양쪽 테이블에 모두 일치하는 키가 있는 행만 반환.
- **`LEFT JOIN`**: 왼쪽 테이블은 모두 유지하고, 오른쪽에 매칭이 없으면 `NULL`로 채움 *(예: "한 번도 구매하지 않은 회원 찾기" → `WHERE b.id IS NULL`)*.
- **N+1 문제**: 목록 100건을 조회(1번)한 뒤 루프를 돌며 각 건의 상세를 또 조회(100번)해 DB가 느려지는 현상 → **`JOIN`** 또는 **`WHERE id IN (...)`** 1회 쿼리로 해결.

## 3. 인덱스(Index) & 성능 원리
- **B-Tree 인덱스**: 책 맨 뒤 색인처럼 정렬된 포인터를 유지해 조회($O(\log n)$)를 극대화.
- **트레이드오프**: `SELECT`는 빨라지지만, `INSERT/UPDATE/DELETE` 시 인덱스도 같이 갱신해야 하므로 **쓰기 성능 저하**.
- **인덱스가 무력화되는 대표 실수**:
  1. 인덱스 컬럼을 가공할 때 (`WHERE strftime('%Y', created_at) = '2026'` ❌ → 범위 조건 `created_at >= '2026-01-01'` ⭕)
  2. 앞쪽 와일드카드 검색 (`LIKE '%키워드'` ❌ → `'키워드%'` ⭕)

## 4. 트랜잭션(ACID) & SQLite 실전 안전 패턴
- **트랜잭션 4원칙(ACID)**: **Atomicity**(전부 성공 또는 전부 롤백), **Consistency**(무결성 유지), **Isolation**(동시 작업 격리), **Durability**(영구 반영).
- **SQL Injection 방어 (절대 원칙)**: 문자열 f-string 조합(`f"... WHERE id = {uid}"`) 금지 → 반드시 **파라미터 바인딩(`execute("... WHERE id = ?", (uid,))`)** 사용.
- **SQLite 동시성 팁**: 백그라운드 봇/웹서버가 동시에 읽고 쓸 때는 `PRAGMA journal_mode=WAL;` 활성화 + `with sqlite3.connect(...)` 컨텍스트로 커밋/롤백 보장.

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_01_AI에이전트_자동화]] · [[개념_취업_커리어_전략]] · [[개념_핵심기본기_치트시트]]
- [[00_기초_Git_협업_디버깅_기술면접_10문답|(기초원리) Git 협업 · 디버깅 4단계 · 파이썬/AI 기술면접 10문답]]
- [[00_기초_HTTP_REST_API_OAuth_크롤링|(기초원리) HTTP · REST API · 인증(OAuth/JWT) · 웹 크롤링 핵심 치트시트]]
- [[00_기초_파이썬실무_비동기_예외처리_pytest|(기초원리) 파이썬 실무 · 비동기(asyncio) · 예외처리 · pytest 핵심 치트시트]]
