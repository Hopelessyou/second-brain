---
notion_id: "43847586-31db-81f0-903b-cf338733b093"
title: "[기초원리] 파이썬 실무 · 비동기(asyncio) · 예외처리 · pytest 핵심 치트시트"
type: "학습자료"
status: "보관"
areas:
  - "시스템/자동화"
  - "커리어/직무"
tags:
  - "기초원리"
  - "파이썬자동화"
  - "비동기"
  - "pytest"
  - "취업준비"
  - "면접대비"
url: "null"
importance: "A+ (80~89)"
quality_score: 86
quality_axes: "근거22/재현22/밀도21/지속21"
urgency: "🔥 즉시적용"
quality_reason: "취업 기술면접과 실무 자동화 코드에서 가장 자주 쓰이는 파이썬 핵심 기본기 20% 압축"
synced_at: "2026-12-16"
---

# [기초원리] 파이썬 실무 · 비동기(`asyncio`) · 예외처리 · `pytest` 핵심 치트시트

> ⭐ **정보 품질 평가**: 86점 · A+ (80~89) · 🔥 즉시적용 (근거22/재현22/밀도21/지속21) — 취업 기술면접과 실무 자동화 코드에서 가장 자주 쓰이는 파이썬 핵심 기본기 20% 압축

## 1. 자료구조 선택 기준 (시간복잡도 & 실무 용도)
| 자료구조 | 탐색 속도 | 순서 유지 | 중복 허용 | 실무·면접 핵심 포인트 |
| :--- | :---: | :---: | :---: | :--- |
| `list` | $O(n)$ | O | O | 인덱스 접근 $O(1)$, 끝 추가(`append`) $O(1)$, 앞 삽입(`pop(0)`)은 $O(n)$ → 큐는 `collections.deque` |
| `dict` | $O(1)$ | O *(3.7+)* | 키 X | 해시 테이블 기반. 조회·중복 제거·매핑 테이블의 1순위 |
| `set` | $O(1)$ | X | X | `in` 존재 여부 검사가 `list` 대비 압도적으로 빠름 (`visited`, `exclude_ids`) |
| `tuple` | $O(n)$ | O | O | 불변(Immutable) → `dict` 키 또는 함수 다중 반환값으로 안전 |

## 2. 동시성 3대 모델 (`asyncio` vs `threading` vs `multiprocessing`)
- **GIL (Global Interpreter Lock)**: CPython은 한 번에 하나의 스레드만 파이썬 바이트코드를 실행하므로, CPU 연산 병렬화에는 `threading`이 효과 없음.
- **I/O 바운드 (API 호출·웹 크롤링·DB·파일)**: **`asyncio` (`httpx.AsyncClient`)** 또는 `ThreadPoolExecutor` 사용. 대기 시간 동안 다른 작업을 처리해 수십 배 빠름.
- **CPU 바운드 (영상 인코딩·대량 수치 계산)**: **`multiprocessing`** 또는 외부 C/바이너리 프로세스(`ffmpeg`, `numpy`) 호출.
- **주의**: `async def` 안에서 `time.sleep()`이나 동기 `requests.get()`을 호출하면 **이벤트 루프 전체가 멈춤** → 반드시 `await asyncio.sleep()` 또는 `await asyncio.to_thread()` 사용.

## 3. 실무 예외처리 & 파일 경로 안전 패턴
```python
from pathlib import Path
import logging

BASE_DIR = Path(__file__).resolve().parent  # 작업 디렉터리(CWD) 함정 방지

def safe_read_json(path: Path) -> dict:
    try:
        return json.loads(path.read_text(encoding="utf-8"))
    except FileNotFoundError:
        logging.warning("파일 없음: %s", path)
        return {}
    except json.JSONDecodeError as exc:
        logging.error("JSON 파싱 실패(%s): %s", path, exc)
        raise  # 복구 불가능한 손상은 조용히 삼키지 말고 상위로 전파
```
- **절대 금기 (`except Exception: pass`)**: 에러를 삼키면 조용한 실패(Silent Failure)로 디버깅이 불가능해짐.
- **경로 처리**: 문자열 `+ "\\"` 대신 `pathlib.Path` 사용 (`/` 연산자로 OS 독립적 결합).

## 4. `pytest` 핵심 3요소 (면접 단골)
1. **`tmp_path` 픽스처**: 테스트마다 임시 폴더를 자동 생성/정리해 실제 DB·파일 오염 차단.
2. **`monkeypatch`**: 외부 API(`httpx`, `web_search`)나 환경변수를 가짜(Mock)로 치환해 0원·0.1초 테스트 구현.
3. **경계값·예외 검증**: 정상 케이스뿐 아니라 빈 입력·중복·차단(`pytest.raises`)을 함께 검증.

## 5. 면접 30초 Q&A 핵심
- **Q. `list`와 `set`의 `in` 연산 차이는?** → `list`는 처음부터 순차 탐색($O(n)$), `set`은 해시 테이블 조회($O(1)$)라 데이터가 커질수록 `set`이 압도적으로 빠릅니다.
- **Q. 비동기(`asyncio`)와 멀티스레딩 중 언제 무엇을 쓰나요?** → API·크롤링처럼 대기가 긴 I/O 작업은 컨텍스트 스위칭 비용이 적은 `asyncio`, 동기 라이브러리 래핑은 `to_thread`, CPU 연산은 `multiprocessing`을 씁니다.

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_01_AI에이전트_자동화]] · [[개념_취업_커리어_전략]] · [[개념_핵심기본기_치트시트]]
- [[00_기초_Git_협업_디버깅_기술면접_10문답|(기초원리) Git 협업 · 디버깅 4단계 · 파이썬/AI 기술면접 10문답]]
- [[00_기초_HTTP_REST_API_OAuth_크롤링|(기초원리) HTTP · REST API · 인증(OAuth/JWT) · 웹 크롤링 핵심 치트시트]]
- [[00_기초_SQL_SQLite_데이터모델링_인덱스|(기초원리) SQL · SQLite · 데이터 모델링 · 인덱스 핵심 치트시트]]
