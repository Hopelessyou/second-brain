---
updated: 2026-12-22
source: "G:\내 드라이브\AI_Supercomputer\02_Active_Projects\personal_blog_publisher\IMAGE_PROMPT_GUIDE.md"
type: 실행자산
tags:
  - 블로그
  - ComfyUI
  - 프롬프트
---

# 🎨 네이버 블로그 로컬 SDXL(`Juggernaut-XL v9`) 이미지 프롬프트 고도화 마스터 가이드

> **대상 파이프라인**: `daily-blog-draft-generator` → `comfyui_image_gen.py` → 네이버 블로그 4개 카테고리(`주식` · `코인` · `AI 개발` · `자동화 시스템`)  
> **대상 모델**: `Juggernaut-XL_v9_RunDiffusionPhoto_v2.safetensors` (범용 실사·테크·건축·제품 SDXL 체크포인트, 1344×768 16:9, DPM++ 2M SDE Karras, steps 28, CFG 5.5)  
> **최종 목적**: **이미지만 1초 봐도 해당 글의 핵심 주제가 직관적으로 떠오르는 고품질 에디토리얼 실사 사진**을 일관되게 생성한다.

---

## 1. 🚨 왜 로컬 모델에서 주제와 무관한 이미지가 나왔는가? (필수 금지 사항)

클라우드 LLM 기반 이미지 모델(Imagen/Gemini)과 달리, **로컬 SDXL(`Juggernaut-XL v9`)은 CLIP 텍스트 인코더(77토큰 한계)와 실사 사진 데이터셋**으로 학습되었다. 아래 6가지 패턴을 쓰면 엉뚱한 이미지(파란 유리통, 무드등 큐브, 일출 바다, 촛불, 빈 복도)가 생성된다.

| ❌ 절대 금지 패턴 | 실제 실패 사례 | ✅ 올바른 대체 방식 |
| :--- | :--- | :--- |
| **1. 추상적 SF·3D 메타포 남발**<br/>`translucent glass shield`, `neural cube`, `crystalline prism`, `honeycomb spheres`, `cobalt light wave barrier`, `laser beam wall`, `gold sphere over ocean` | 파란 유리 수족관, 무드등 큐브, 수정 트로피, 해 뜨는 바다 풍경 | **현실 세계에 실존하는 물리적 피사체**<br/>서버랙, 실리콘 웨이퍼, GPU 회로기판, 물리적 금색 코인, 다중 트레이딩 모니터, 하드웨어 월렛, 광섬유 케이블 |
| **2. 맥락 삭제 표현 남발**<br/>`object only`, `scenery only`, `minimalist white studio`, `isolated on desk` | 회색/흰 배경에 정체불명 소품 1개만 덩그러니 생성 | **주제와 연결된 현장 배경 + 얕은 심도(bokeh)**<br/>반도체 클린룸, 월스트리트 금융가, 어두운 데이터센터 복도, 개발자 워크스테이션, 보안 관제실 |
| **3. Positive에 부정어 삽입**<br/>`no humans`, `no text`, `without letters`, `empty` | CLIP이 `no`를 무시해 인물/글자를 오히려 유도하거나 텅 빈 복도·빈 방만 생성 | **부정어는 전부 Negative 프롬프트에 위임**<br/>Positive에는 오직 **화면에 그려야 할 대상**만 긍정형으로 작성 |
| **4. 75토큰 초과 장문 프롬프트**<br/>긴 수식어를 앞에 잔뜩 붙이고 핵심 명사를 뒤에 배치 | 앞쪽 형용사(`translucent blue glass`)만 먹고 뒤쪽 핵심(`server racks`)이 증발 | **45~65단어 이내 간결 작성 + 핵심 피사체 최전방 배치**<br/>첫 10단어 안에 `(핵심 피사체:1.25)` 배치 |
| **5. 모델 오인 함정 어휘 사용**<br/>`candlestick`, `corridor`, `hallway`, `smartphone`, `silicon wafer`, `magazine cover`, `poster` | `candlestick`→진짜 촛불(양초) 생성<br/>`corridor`→패션 모델 워킹 복도<br/>`smartphone`→손에 든 폰 깨진 UI<br/>`wafer`→정체불명 검은 원반 | **실제 검증된 안전 어휘로 대체**<br/>`candlestick`→`financial trading screen` / `red and green stock line graph`<br/>`corridor`→`server room` / `operations center` / `cybersecurity control desk`<br/>`smartphone`→`computer processor chip on circuit board` / `dark workstation` |
| **6. 한 장에 피사체 2개 이상 혼합**<br/>`gold coin` + `dual monitors` + `desk` 동시 강제 | 카메라가 멀어져 주인공(코인)이 작아지고 배경 화면이 뭉개짐 | **1샷 = 1단일 주인공(Single Dominant Subject)**<br/>썸네일·매크로는 핵심 피사체 1개를 `(피사체:1.3)`으로 화면 중앙에 꽉 채우고 배경은 부드러운 보케 처리 |

---

## 2. 📐 SDXL 고품질 에디토리얼 프롬프트 4단 공식 (필수 준수)

모든 프롬프트는 반드시 아래 **4단 슬롯 구조(총 45~65단어)**로 조립한다.

```text
[1. 샷 타입 & 핵심 피사체(가중치)] + [2. 주제 연결 보조 소품/디테일] + [3. 현실 현장 배경 환경] + [4. 조명·색감·카메라 앵커]
```

### 각 슬롯 작성 규칙
1. **[샷 타입 & 핵심 피사체]** *(최전방 1~12단어)*:
   - 기사 핵심 키워드를 상징하는 **구체적 물리 명사**를 `(핵심 명사:1.2)` 형태로 최전방에 배치한다.
   - 예: `editorial macro photograph of (iridescent silicon semiconductor wafers:1.25)`
   - 예: `dramatic close-up photograph of (heavy metallic gold cryptocurrency coin with intricate circuit engraving:1.25)`
2. **[주제 연결 보조 소품/디테일]** *(10~15단어)*:
   - 피사체가 무엇과 관련된 뉴스인지 1초 만에 설명해 주는 보조 디테일을 배치한다.
   - 예(급락/청산): `resting on dark glass desk in front of blurred glowing red downward candlestick chart monitors`
   - 예(AI 보안/해킹): `glowing red warning status LEDs and dense blue ethernet patch cables locked behind mesh cage`
3. **[현실 현장 배경 환경]** *(10~15단어)*:
   - 추상 스튜디오 금지. 실제 산업 현장(클린룸, 금융가, 서버실, 개발자 데스크, 중앙은행, 연구실)을 배경으로 넣는다.
4. **[조명·색감·카메라 앵커]** *(10~15단어)*:
   - 실사 에디토리얼 톤 유지: `cinematic studio lighting, shallow depth of field, 35mm lens photography, natural film texture, ultra crisp focus`
   - ⚠️ **주의**: `3d render`, `abstract art`, `minimalist sculpture`는 SDXL에서 유리 큐브/장난감 질감을 유발하므로 **기본적으로 사용하지 않고 실사 사진(`editorial photography`, `macro photograph`, `architectural photography`)을 기본으로 삼는다.**

---

## 3. 🎯 기사 본문 → 이미지 4장 1:1 매핑 규칙 (Visual Grounding)

`drafts/<YYYY-MM-DD>_prompts.json`을 작성할 때, 각 항목에 반드시 **`category`**와 **`topic_anchor`(본문의 어떤 구체적 사건/키워드를 시각화하는지 한국어 1줄)**를 먼저 적고 그에 맞춰 영어 `prompt`를 작성한다.

### 4장의 역할 및 구도 다양화 (같은 글 안에서 구도·피사체 중복 금지)
| 순번 | 역할 | 구도(Shot Type) | 목적 |
| :---: | :--- | :--- | :--- |
| **1번** | **대표 썸네일** (`_1_thumb.jpg`) | 강렬한 히어로 샷 (고대비 조명, 중앙/삼분할 주 피사체) | 모바일 홈판 작은 썸네일에서도 **1초 만에 주제(주식/코인/AI/보안)가 직관적으로 인지**되어야 함 |
| **2번** | **본문 섹션 1** (핵심 사건·원인) | 매크로 / 클로즈업 샷 (장비·칩·코인·차트 디테일) | 첫 번째 핵심 이슈의 구체적 대상(반도체 칩, 선물 차트, 스마트폰 프로세서, 서버 네트워크 등) 강조 |
| **3번** | **본문 섹션 2** (파급·비교·현장) | 환경 와이드 / 미디엄 샷 (실제 공간·인프라·빌딩) | 산업 현장, 데이터센터, 금융가, 연구실, 관제 센터 등 스케일과 맥락 전달 |
| **4번** | **본문 섹션 3** (전망·대응·체크리스트) | 안정감 있는 데스크·인프라 / 하이앵글 샷 | 투자자/실무자의 대응·전략·미래 전망을 상징하는 차분하고 전문적인 마무리 컷 |

---

## 4. 📚 4개 카테고리별 SDXL 검증 시각 아키타입 라이브러리

기사 속 실제 이슈에 맞춰 아래 검증된 실사 피사체 조합을 선택·변주한다.

### 📈 카테고리 1: `주식` (증시 · 반도체 · 빅테크 · 거시경제 · 금리)
- **반도체 / 엔비디아 / 삼성전자 / GPU / AI 칩**:
  - `(close-up of dark green and black electronic circuit board with tiny gold metallic microchips and solder lines:1.3)` + `cinematic blue and warm amber studio rim light, shallow depth of field, 100mm macro photography` *(주의: 칩 표면에 가짜 글자가 각인되지 않도록 `blank matte black silicon chip`으로 묘사)*
  - `(wide architectural photograph of modern financial district glass skyscrapers at golden sunrise:1.25)` + `dramatic warm sunlight reflecting on tall glass office towers, deep blue morning sky`
- **증시 급등·급락 / 코스피·나스닥 / ETF / 수급**:
  - `(dark modern financial desk with multiple glowing trading screens showing blurred red and green financial line charts:1.25)` + `glass desk reflections, metropolitan city skyline at night outside window, 35mm editorial photography`
- **금리 / FOMC / 일본은행 / 환율 / 거시경제**:
  - `(neoclassical stone columns of a grand central bank building at blue hour twilight:1.25)` + `warm golden architectural uplighting, wet cobblestone reflection, dignified financial atmosphere`
  - `(stacked brushed gold bullion bars on dark slate desk in warm executive boardroom lighting:1.25)` + `shallow depth of field, dramatic key lighting, crisp metallic texture`
- **전력주 / 데이터센터 인프라 / 에너지**:
  - `(angled close-up of black metal computer server racks stacked with glowing blue and amber LED lights and dense network cables:1.3)` + `dark modern IT server room, dramatic lighting, 35mm editorial photography`

### 🪙 카테고리 2: `코인` (비트코인 · 이더리움 · 선물 청산 · ETF · 보안/규제)
- **비트코인·암호화폐 시세 / 대표 썸네일** *(Juggernaut-XL v9 실사 검증 완료 ✅)*:
  - `(a single large sleek modern brushed gold metallic digital token coin standing upright on black reflective marble surface:1.25)` + `clean minimalist concentric geometric hexagon circuit pattern on coin face, dramatic crimson red and warm amber studio backlight glow, dark moody bokeh background, 85mm macro photography`
- **선물 급락 / 강제 청산 / 변동성 경고**:
  - `(stack of matte black and gold metallic coins on dark reflective glass desk under dramatic crimson red warning glow:1.3)` + `deep shadow contrast, tense moody night lighting, 85mm macro photography`
- **ETF / 기관 자금 / 야간 거래 / 제도권 편입**:
  - `(modern metropolitan financial skyline at night seen through tall glass office window:1.25)` + `cool indigo night sky, warm golden skyscraper lights, sleek dark desk edge in foreground`
- **콜드월렛 / 보안 / 양자내성암호 / 거래소 보관**:
  - `(heavy brushed steel mechanical bank vault door locking mechanism in dramatic indigo and silver lighting:1.25)` + `dark stone floor reflections, high-security institutional mood, 50mm photography`

### 🤖 카테고리 3: `AI 개발` (AI 칩 · 온디바이스 · LLM 모델 · 코딩 에이전트 · 연구)
- **코딩 에이전트 / LLM 비교 / 개발자 생산성** *(2차 실사 검증 완료 ✅)*:
  - `(modern dark software engineering workstation with triple monitors displaying out-of-focus cyan terminal code lines and matte black mechanical keyboard:1.3)` + `warm glowing cables and studio desk lamp, moody modern tech office, 35mm editorial photography`
- **AI 칩 / 하드웨어 / 추론 최적화**:
  - `(macro photograph of blank matte black computer processor chip centered on dark navy electronic circuit board with glowing cyan light traces and copper micro-wires:1.3)` + `electronics engineering laboratory bench, shallow depth of field, 85mm macro photography`
- **네트워크 / 광통신 / 차세대 인프라**:
  - `(macro photograph of illuminated cyan glass optical fiber bundles plugged into brushed titanium network switch ports:1.3)` + `dark telecommunications laboratory bokeh, crisp metallic detail`

### ⚙️ 카테고리 4: `자동화 시스템` (AI 에이전트 · API 보안 · 해킹 대응 · 워크플로우 · 기업 도입)
- **AI 해킹 / FBI 경보 / API 보안 이슈 / 제로 트러스트** *(2차 실사 검증 완료 ✅)*:
  - `(dark cybersecurity operations control room with glowing crimson red alert lighting and multi-monitor console desk:1.3)` + `matte black keyboard, dramatic red and cool blue ambient glow, tense security atmosphere, 35mm wide angle photography`
  - `(close-up of heavy matte black industrial steel security padlock resting on active network switch with glowing amber and blue patch cables:1.3)` + `dark server room bokeh, crisp metallic texture`
- **자동화 파이프라인 / 워크플로우 / 정밀 제어**:
  - `(macro photograph of precision brushed steel mechanical watch gears beside glowing blue optical fiber cables on dark slate workbench:1.3)` + `warm amber and cool cyan dual lighting, industrial engineering photography`
- **금융/기업 AI 도입 / 자동화 오피스**:
  - `(sleek modern glass corporate IT control room with dark conference desk and glowing blue telemetry wall monitors:1.25)` + `evening city skyline outside tall windows, clean navy and warm gold architectural lighting`

---

## 5. ✅ JSON 저장 전 자가 검증 5항목 (Self-Check Gate)

`drafts/<YYYY-MM-DD>_prompts.json`을 저장하고 `comfyui_image_gen.py`를 호출하기 전, **모든 프롬프트에 대해 아래 5가지를 반드시 자가 점검**한다.

1. **구체성 테스트**: 프롬프트에서 형용사를 빼고 남는 핵심 명사가 **실제 카메라로 찍을 수 있는 물리적 피사체**인가? (`shield`, `cube`, `prism`, `sphere`, `wave barrier`, `honeycomb` 발견 시 즉시 재작성)
2. **주제 직결 테스트**: 블로그 제목을 가리고 이 프롬프트 결과물만 봤을 때 **어느 카테고리(`주식`/`코인`/`AI 개발`/`자동화 시스템`)와 어떤 기사 핵심**인지 바로 연상되는가?
3. **토큰 길이 테스트**: 각 `prompt`가 **45~65단어 이내**이며 핵심 피사체가 **맨 앞 12단어 이내**에 `(피사체:1.2~1.25)` 가중치로 배치되었는가?
4. **부정어 분리 테스트**: Positive `prompt`에 `no humans`, `no text`, `without ...`, `object only`, `scenery only`, `magazine cover`, `poster`가 단 하나도 들어있지 않은가?
5. **4장 다양성 테스트**: 같은 글의 4장 중 구도나 배경이 똑같이 겹치는 이미지가 없는가? (예: 썸네일=히어로 샷, 2번=매크로, 3번=현장 와이드, 4번=데스크/인프라)

---

## 6. 📦 `prompts.json` 표준 포맷 예시

```json
[
  {
    "filename": "coin_20261208_1_thumb.jpg",
    "category": "coin",
    "topic_anchor": "비트코인 선물 급락 및 4만 달러 지지선 테스트",
    "prompt": "dramatic macro product photograph of (a single large shiny brushed gold metallic coin standing upright on black reflective marble surface:1.3), intricate engraved circular geometric lines on coin face, dramatic crimson red and warm amber studio backlight glow, dark moody background bokeh, 85mm macro photography, ultra crisp focus",
    "seed": 2026120801
  }
]
```

---

## 📚 적용된 지식 (Applied Knowledge)
- [[06_피터레벨스_1인기업_AI서비스_해부]]
- [[개념_로컬AI_비용최적화]]
- [[개념_네이버블로그_SEO]]
