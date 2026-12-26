---
notion_id: "43447586-31db-80de-b9ad-c330d542c72a"
title: "예제 수집"
type: "코딩"
status: "보관"
areas:
  - "시스템/자동화"
  - "부업/비즈니스"
  - "학습/자기계발"
tags:
  - "Remotion"
  - "바이브코딩"
  - "영상자동화"
  - "예제코드"
  - "모션그래픽"
  - "쇼츠제작"
url: "null"
importance: "A+ (80~89)"
quality_score: 85
quality_axes: "근거21/재현24/밀도20/지속20"
urgency: "🔥 즉시적용"
quality_reason: "Remotion 44개 공식 예제(8개 카테고리) 전량 수집·구조화, 경량 모델용 즉시 주입 코드 라이브러리"
synced_at: "2026-12-16"
---

# 예제 수집

> ⭐ **정보 품질 평가**: 85점 · A+ (80~89) · 🔥 즉시적용 (근거21/재현24/밀도20/지속20) — Remotion 44개 공식 예제(8개 카테고리) 전량 수집·구조화, 경량 모델용 즉시 주입 코드 라이브러리

조사 내용
1. 궁금한점
  1. [바이브코딩으로 영상 만들기, 예제 44개 코드까지 무료로 드립니다 | 클로드 vs GPT vs 제미나이](https://app.notion.com/p/4154758631db816cb147c0cdac4d5185)  에서 제공하는 예제 코드 수집
  
  1.
  2.
2. 집중적으로 조사를 할것
  1.
  2.
  3.
---
# 📦 Remotion 비주얼 바이브코딩 44개 무료 예제 코드 전량 수집 보고서
> 📚 기존 지식 연계: `09_역사다큐_모션그래픽_유튜브자동화.md` (코드·템플릿 기반 저비용 모션그래픽 제작), `08_AI_1인기업_자동화_비용최적화.md` (레퍼런스 코드 주입으로 경량 Flash 모델 활용 극대화)
## 1. 핵심 요약
- **수집 완료 현황**: `https://www.aicitybuilders.com/remotion` (AI CITY BUILDERS / CONNECT AI LAB)에서 공개 중인 **44개 전체 예제**(8개 카테고리, `Scene.tsx` 43종 + `31_media_parser.mjs` 1종)가 로그인·유료벽 없이 100% 공개되어 있음을 확인하고 **전체 소스코드·설명·메타데이터를 전량 로컬에 수집 완료**했습니다.
- **로컬 아카이브 저장 위치**: `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\remotion_44_examples\`
  - 카테고리별 8개 하위 폴더(`01_제품_광고` ~ `08_3D_분석`)에 즉시 복사·임포트 가능한 `.tsx`/`.mjs` 파일 44개 개별 저장
  - 전체 목록 인덱스(`README.md`) 및 메타데이터+설명+전체 코드 통합본(`all_44_examples.json`) 동시 구축
- **활용 가치**: 매번 AI에게 백지에서 모션그래픽을 요청하면 품질 편차와 토큰 소모가 크지만, 이 44개 검증 코드를 프로젝트에 두고 **"이 템플릿 파일 참조해서 텍스트·상품 이미지·자막만 교체해 줘"**라고 지시하면 **Gemini Flash 같은 가성비 모델로도 프레임 단위 정밀 제어(실패 비용 0원)**가 가능합니다.
---
## 2. 요청 항목별 상세 답변: 44개 예제 코드 수집 결과
### ① 로컬 저장 폴더 구조 & 원클릭 설치
```text
G:\내 드라이브\AI_Supercomputer\02_Active_Projects\remotion_44_examples\
├── README.md                    # 44개 전체 카탈로그 & 패키지 목록
├── all_44_examples.json         # 44개 메타데이터 + 설명 + 전체 소스코드 통합 JSON
├── 01_제품_광고\   (7개: ID 51 ~ 57)
├── 02_캐릭터\      (7개: ID 41 ~ 47)
├── 03_기본기\      (3개: ID 01a ~ 01c)
├── 04_전환_효과\   (6개: ID 02 ~ 06)
├── 05_움직임_도형\ (5개: ID 07 ~ 11)
├── 06_글자_자막\   (6개: ID 12 ~ 17)
├── 07_미디어_소리\ (8개: ID 18 ~ 27)
└── 08_3D_분석\     (2개: ID 25, 31)
```
- **전체 예제 구동용 npm 패키지 목록**:
```bash
npm install remotion @remotion/transitions @remotion/effects @remotion/light-leaks @remotion/starburst @remotion/motion-blur @remotion/noise @remotion/paths @remotion/shapes @remotion/svg-3d-engine @remotion/animation-utils @remotion/rough-notation @remotion/rounded-text-box @remotion/captions @remotion/layout-utils @remotion/fonts @remotion/animated-emoji @remotion/mac-cursors @remotion/gsap @remotion/lottie @remotion/gif @remotion/media-utils @remotion/sfx @remotion/media @remotion/media-parser @remotion/three @react-three/fiber
```
### ② 44개 전체 예제 마스터 카탈로그

| # | ID | 카테고리 | 제목 | 핵심 패키지 / API | 핵심 효과 요약 | 로컬 파일 경로 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `51` | 제품 광고 | 히어로 등장 | `remotion` (`spring`, `random`) | 캔 스프링 등장 + 회전 빛줄기 + 사선 글레어 + 물방울 반짝이 | `01_제품_광고/51_히어로_등장.tsx` |
| 2 | `52` | 제품 광고 | 제품 캐러셀 | `remotion` | 3종 제품 가로 슬라이드, 중앙 확대·선명화 + 배경색 전환 | `01_제품_광고/52_제품_캐러셀.tsx` |
| 3 | `53` | 제품 광고 | 특징 콜아웃 | `@remotion/paths` | 제품 포인트에서 지시선이 그려지며 특징 텍스트 + 펄스 링 표시 | `01_제품_광고/53_특징_콜아웃.tsx` |
| 4 | `54` | 제품 광고 | **세로 쇼츠 광고** (1080×1920) | `@remotion/sfx` | 박자마다 문구 타격 + 배경 번쩍임 + 제품 바운스 리듬 | `01_제품_광고/54_세로_쇼츠_광고.tsx` |
| 5 | `55` | 제품 광고 | 가격·할인 배지 | `@remotion/rough-notation` | 가격표 낙하 + 별 배지 `30% OFF` • 손그림 취소선 → 할인가 등장 | `01_제품_광고/55_가격_할인_배지.tsx` |
| 6 | `56` | 제품 광고 | 캐릭터가 소개하는 광고 | `remotion` | 캐릭터 등장 + 말풍선 + 제품 슬라이드 + 과즙 방울 파티클 | `01_제품_광고/56_캐릭터가_소개하는_광고.tsx` |
| 7 | `57` | 제품 광고 | 라인업 3D 쇼케이스 | `remotion` (`rotateY`) | 다크 스튜디오 받침대 위 제품 3D 회전 + 바닥 반사(`scaleY(-1)`) | `01_제품_광고/57_라인업_3D_쇼케이스.tsx` |
| 8 | `41` | 캐릭터 | 등장 + 말풍선 | `remotion` | 착지 스쿼시·스트레치 + 말풍선 1글자씩 타이핑 | `02_캐릭터/41_등장_말풍선.tsx` |
| 9 | `42` | 캐릭터 | 살아 있는 대기 동작 | `@remotion/noise`, `@remotion/shapes` | 숨쉬기·부유·흔들기 + 머리 위 감정 마크(`! → ? → ♥`) | `02_캐릭터/42_살아_있는_대기_동작.tsx` |
| 10 | `43` | 캐릭터 | 점프하며 이동 | `@remotion/paths` | 포물선 경로 따라 3단 점프 이동 | `02_캐릭터/43_점프하며_이동.tsx` |
| 11 | `44` | 캐릭터 | 패럴랙스 장면 | `remotion` | 하늘·산·도시·언덕·반딧불 다층 시차 스크롤 + 줌인 | `02_캐릭터/44_패럴랙스_장면.tsx` |
| 12 | `45` | 캐릭터 | **강의 프로필 카드** | `remotion` (`perspective`) | 3D 회전 등장 하단 자막바(Lower-Third) + 빛줄기 스윕 | `02_캐릭터/45_강의_프로필_카드.tsx` |
| 13 | `46` | 캐릭터 | 캐릭터 군단 연결 | `@remotion/paths` (`evolvePath`) | 8개 노드 순차 등장 + 빛나는 연결선 + 이동 광점 | `02_캐릭터/46_캐릭터_군단_연결.tsx` |
| 14 | `47` | 캐릭터 | 스티커 효과 | `@remotion/effects` | 투명 PNG에 흰 테두리 스티커·그림자·금빛 후광 3종 비교 | `02_캐릭터/47_스티커_효과.tsx` |
| 15 | `01a` | 기본기 | 애니메이션 기초 | `remotion` | `useCurrentFrame`, `interpolate`+`Easing` 5종, `spring` 감쇠 비교 | `03_기본기/01a_애니메이션_기초.tsx` |
| 16 | `01b` | 기본기 | 시간 배치 | `remotion` | `<Sequence>`, `<Series>`, `<Loop>`, `<Freeze>` 타임라인 제어 | `03_기본기/01b_시간_배치_Sequence_Series_Loop_Freeze.tsx` |
| 17 | `01c` | 기본기 | 미디어 넣기 | `remotion` | `<Img>`, `<OffthreadVideo>`, `<Audio>`, `random`, `interpolateColors` | `03_기본기/01c_미디어_넣기_Img_OffthreadVideo_Audio_random_interp.tsx` |
| 18 | `02` | 전환·효과 | 장면 전환 | `@remotion/transitions` | `<TransitionSeries>` 슬라이드·페이드 전환 | `04_전환_효과/02_장면_전환.tsx` |
| 19 | `03` | 전환·효과 | 빛 번짐 | `@remotion/light-leaks`, `@remotion/effects` | `<LightLeak>` vs `lightLeak()` GPU 이펙트 비교 | `04_전환_효과/03_빛_번짐.tsx` |
| 20 | `04` | 전환·효과 | 방사형 광선 배경 | `@remotion/starburst`, `@remotion/effects` | `<Starburst>` vs `starburst()` 이펙트 비교 | `04_전환_효과/04_방사형_광선_배경.tsx` |
| 21 | `05a` | 전환·효과 | 이펙트 기초 | `@remotion/effects` | WebGL GPU 필터 1줄 적용 기초 | `04_전환_효과/05a_이펙트_기초.tsx` |
| 22 | `05b` | 전환·효과 | 강의 영상 실전 레시피 | `@remotion/effects`, `@remotion/media` | 멀티 필터 스택 컬러·글로우 룩 레시피 | `04_전환_효과/05b_강의_영상_실전_레시피.tsx` |
| 23 | `06` | 전환·효과 | 모션 블러 | `@remotion/motion-blur` | 고속 이동 잔상 스무딩 | `04_전환_효과/06_모션_블러.tsx` |
| 24 | `07` | 움직임·도형 | 자연스러운 랜덤 움직임 | `@remotion/noise` | `noise2D` 핸드헬드 카메라, `noise3D` 블롭·플로우필드 | `05_움직임_도형/07_자연스러운_랜덤_움직임.tsx` |
| 25 | `08` | 움직임·도형 | SVG 경로 애니메이션 | `@remotion/paths` | SVG 선 그리기·길이 계산·경로 보간 | `05_움직임_도형/08_SVG_경로_애니메이션.tsx` |
| 26 | `09` | 움직임·도형 | 기본 도형 컴포넌트 | `@remotion/shapes` | 사각형·원·별·파이·하트·화살표·말풍선 SVG 컴포넌트 | `05_움직임_도형/09_기본_도형_컴포넌트.tsx` |
| 27 | `10` | 움직임·도형 | SVG를 3D로 돌리기 | `@remotion/svg-3d-engine` | 순수 SVG 입체 압출(`extrudeAndTransformElement`) 회전 | `05_움직임_도형/10_SVG를_3D로_돌리기.tsx` |
| 28 | `11` | 움직임·도형 | 스타일 통째로 보간 | `@remotion/animation-utils` | `interpolateStyles` • `makeTransform` 하단 바 모핑 | `05_움직임_도형/11_스타일_통째로_보간.tsx` |
| 29 | `12` | 글자·자막 | **손그림 강조 표시** | `@remotion/rough-notation` | 형광펜·밑줄·동그라미·박스·취소선·괄호 6종 판서 효과 | `06_글자_자막/12_손그림_강조_표시.tsx` |
| 30 | `13` | 글자·자막 | **틱톡 스타일 자막 박스** | `@remotion/rounded-text-box`, `layout-utils` | 줄별 텍스트 너비에 맞춰 이어지는 둥근 자막 배경 SVG | `06_글자_자막/13_틱톡_스타일_자막_박스.tsx` |
| 31 | `14` | 글자·자막 | **쇼츠식 자막** (1080×1920) | `@remotion/captions` | `createTikTokStyleCaptions` 단어 타임스탬프 연동 하이라이트 | `06_글자_자막/14_쇼츠식_자막.tsx` |
| 32 | `15` | 글자·자막 | 글자 크기 자동 맞추기 | `@remotion/layout-utils` | `measureText`, `fitText`, `fitTextOnNLines` 박스 자동 맞춤 | `06_글자_자막/15_글자_크기_재고_자동_맞추기.tsx` |
| 33 | `16` | 글자·자막 | 구글 폰트 한 줄 로드 | `@remotion/google-fonts` | 한글 서브셋(`NotoSansKR`, `BlackHanSans` 등) 자동 로드 | `06_글자_자막/16_구글_폰트_한_줄로_쓰기.tsx` |
| 34 | `17` | 글자·자막 | 내 폰트 파일 불러오기 | `@remotion/fonts` | Pretendard 등 외부 `.woff2` 굵기별 직접 등록 | `06_글자_자막/17_내_폰트_파일_불러오기.tsx` |
| 35 | `18` | 미디어·소리 | 움직이는 이모지 | `@remotion/animated-emoji` | Google Noto 애니메이션 이모지 8종 스프링 팝업 | `07_미디어_소리/18_움직이는_이모지.tsx` |
| 36 | `19` | 미디어·소리 | 맥 마우스 커서 | `@remotion/mac-cursors`, `@remotion/sfx` | 커서 이동·호버 전환·클릭 리플 + 클릭 효과음 싱크 | `07_미디어_소리/19_맥_마우스_커서.tsx` |
| 37 | `20` | 미디어·소리 | GSAP 타임라인 | `@remotion/gsap` | `useGsapTimeline` 글자·카드 stagger 프레임 동기화 | `07_미디어_소리/20_GSAP_타임라인.tsx` |
| 38 | `21` | 미디어·소리 | 로티 애니메이션 | `@remotion/lottie` | Lottie JSON 기본·반복·배속 재생 | `07_미디어_소리/21_로티_애니메이션.tsx` |
| 39 | `22` | 미디어·소리 | GIF 재생 | `@remotion/gif` | `<Gif>` `contain`/`cover`/`fill` 3종 비율 맞춤 | `07_미디어_소리/22_GIF_재생.tsx` |
| 40 | `23` | 미디어·소리 | 오디오 비주얼라이저 | `@remotion/media-utils` | `visualizeAudio` dB 스펙트럼 막대 그래프 + 오디오 | `07_미디어_소리/23_오디오_비주얼라이저.tsx` |
| 41 | `24` | 미디어·소리 | **효과음 모음** | `@remotion/sfx` | `whoosh`, `ding`, `mouseClick`, `pageTurn`, `vineBoom`, `uiSwitch` 6종 | `07_미디어_소리/24_효과음_모음.tsx` |
| 42 | `27` | 미디어·소리 | **영상·소리 편집** | `@remotion/media` | WebCodecs 기반 `<Video>` 컷/배속 + `<Audio>` 볼륨 페이드 | `07_미디어_소리/27_영상_소리_편집.tsx` |
| 43 | `25` | 3D·분석 | 3D 장면 | `@remotion/three`, `@react-three/fiber` | `<ThreeCanvas>` 공전 카메라 + 조명 + 회전 3D 메시 | `08_3D_분석/25_3D_장면.tsx` |
| 44 | `31` | 3D·분석 | **영상 정보 읽기** | `@remotion/media-parser` | `parseMedia()`로 영상 길이·해상도·fps·코덱 자동 추출 (Node 스크립트) | `08_3D_분석/31_영상_정보_읽기.mjs` |

---
## 3. 내 워크플로우(1인 쇼츠 · 크몽 외주 · 블로그 OSMU) 즉시 조합 레시피

| 목적 | 추천 예제 조합 (ID) | 실전 적용 방식 |
| :--- | :--- | :--- |
| **얼굴 없는 1인 유튜브 쇼츠 / AI PT 브이로그** | `#14` 쇼츠식 자막 + `#13` 틱톡 자막 박스 + `#24` 효과음 + `#27` 영상·소리 편집 + `#31` 길이 자동 추출 | `faster-whisper`로 추출한 단어별 JSON을 `#14`에 바로 연결하고 `#24` 효과음을 전환 프레임에 자동 삽입 |
| **크몽 쇼츠/릴스 제품 홍보 외주** | `#54` 세로 쇼츠 광고 + `#51` 히어로 등장 + `#53` 특징 콜아웃 + `#55` 할인 배지 | 고객 상품 PNG 1~2장만 `./assets/`에 교체해 20초 광고 영상을 5분 만에 렌더링 |
| **정보성/뉴스 블로그 → 숏폼 OSMU** | `#12` 손그림 강조 + `#15` 글자 크기 자동 맞춤 + `#19` 맥 마우스 커서 + `#02` 장면 전환 | 블로그 핵심 문장과 수치를 판서 강조(`#12`) + 커서 클릭(`#19`) 스타일 30초 쇼츠로 변환 |

---
## 4. 바로 실행해볼 수 있는 다음 액션 체크리스트
- [ ] `G:\내 드라이브\AI_Supercomputer\02_Active_Projects\remotion_44_examples\README.md` 열어서 관심 폴더 2~3개 확인
- [ ] `npx create-video@latest`로 테스트용 Remotion 베이스 프로젝트 1개 생성 (`remotion_studio_mvp`)
- [ ] 가장 활용도 높은 **Top 3 (**`#14 쇼츠식 자막`**, **`#54 세로 쇼츠 광고`**, **`#24 효과음`**)**를 베이스 프로젝트에 복사해 `npm run dev`로 실시간 프리뷰 확인
- [ ] 에이전트에게 영상 제작 요청 시 *"백지에서 짜지 말고 **`remotion_44_examples/06_글자_자막/14_쇼츠식_자막.tsx`** 구조를 기반으로 만들어 줘"* 형태로 레퍼런스 경로 지정 습관화
---
## 5. 참고 출처
- AI CITY BUILDERS 리모션 44개 실습 갤러리: [https://www.aicitybuilders.com/remotion](https://www.aicitybuilders.com/remotion)
- Remotion 공식 GitHub 저장소: [https://github.com/remotion-dev/remotion](https://github.com/remotion-dev/remotion)
- 원본 유튜브 영상: [https://youtube.com/watch?v=7NBu5IW_2Xw](https://youtube.com/watch?v=7NBu5IW_2Xw)

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_02_수익화_유튜브_블로그]] · [[개념_유튜브_쇼츠_영상자동화]] · [[개념_콘텐츠_OSMU_파이프라인]]
- [[21_Remotion_영상바이브코딩_3대모델비교_가이드|바이브코딩으로 영상 만들기, 예제 44개 코드까지 무료로 드립니다 · 클로드 vs GPT vs 제미나이]]
- [[35_클로드코드_html_plan_화면미리보기_플러그인|글자로 된 계획은 이제 그만! Claude Code 화면 미리보기 플러그인]]
- [[44_AI디자인_taste_skill_cook_자율시각채점루프_11원칙|AI 디자인 11원칙 & cook/taste-skill — 시각 레퍼런스·정량 기준·제로 컨텍스트 채점 루프]]
