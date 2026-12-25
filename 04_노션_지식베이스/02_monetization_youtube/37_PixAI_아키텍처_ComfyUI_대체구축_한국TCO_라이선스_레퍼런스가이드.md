---
notion_id: "44147586-31db-8147-bbd5-dc194de1a690"
title: "PixAI 아키텍처 해부 · ComfyUI 1:1 대체 구축 · 한국 TCO/라이선스 · 고품질 영상 레퍼런스 가이드"
type: "코딩"
status: "보관"
areas:
  - "시스템/자동화"
  - "부업/비즈니스"
  - "커리어/직무"
tags:
  - "ComfyUI"
  - "PixAI"
  - "로컬AI"
  - "AI영상"
  - "Wan22"
  - "LTX25"
  - "레퍼런스"
  - "비용최적화"
  - "라이선스"
url: "https://share.gemini.google/sxYrb6PmUHyb"
importance: "S (90+)"
quality_score: 90
quality_axes: "근거23/재현23/밀도23/지속21"
urgency: "📌 참고보관"
quality_reason: "PixAI Tsubaki.3/3.5 기술 공정의 1차 근거 해부, ComfyUI 1:1 모델·세팅 함정 매핑, 2026.12 한국 GPU/전기요금 TCO 및 대한민국 제외 라이선스 경고, 6-슬롯/8대 시네마틱 연출 공식·레퍼런스 DB까지 완결 수록"
synced_at: "2026-12-25"
---

# 🎨 PixAI 아키텍처 해부 · ComfyUI 1:1 대체 구축 · 한국 TCO/라이선스 · 고품질 영상 레퍼런스 가이드

> ⭐ **정보 품질 평가**: 90점 · S (90+) · 📌 참고보관 (근거23/재현23/밀도23/지속21) — PixAI Tsubaki.3/3.5 기술 공정의 1차 근거 해부, ComfyUI 1:1 모델·세팅 함정 매핑, 2026.12 한국 GPU/전기요금 TCO 및 대한민국 제외 라이선스 경고, 6-슬롯/8대 시네마틱 연출 공식·레퍼런스 DB까지 완결 수록  
> **원본 공유 링크**: https://share.gemini.google/sxYrb6PmUHyb  
> **노션 페이지**: [공개 링크: PixAI, ComfyUI, 영상 레퍼런스](https://app.notion.com/p/PixAI-ComfyUI-4414758631db8147bbd5dc194de1a690)  
> **연관 문서**: `02_monetization_youtube/36_ComfyUI_고도화_삼위일체노드_얼굴교체_실사영상_8GB전략.md` · `02_monetization_youtube/14_힉스필드_숏드라마_ClaudeMCP_제작가이드.md`

---

## 1. PixAI 개발 아키텍처 & Tsubaki.3 / 3.5 핵심 요약

- **전략 전환**: 2022년 SD/외부 API 래퍼로 출발 → 2024년 3차례 자체 학습 실패·런웨이 3개월 위기를 넘어 제로베이스 DiT 모델 **Tsubaki** 시리즈(2026.12 기준 **Tsubaki 3.5 / Flash**) 구축, 누적 가입자 1,600만+ 확보.
- **Tsubaki.3 5단계 데이터·학습 공정 (2026.09 기술 보고서)**:
  1. **도메인 정제 (`5억 → 5,000만 쌍`, 10%)**: SigLIP 2 SO400M을 애니 데이터로 파인튜닝한 **SigLip-Anime**으로 화풍·캐릭터 공간 분리 + 경량 분류 헤드 5종으로 워터마크/저미학/AI 생성물(Model Collapse) 제거 + SSCD/FAISS 중복 통합 + 희소 화풍 오버샘플링.
  2. **하이브리드 재캡셔닝**: `Qwen3.5-27B` + SAM 3 기반 자체 **PixAI Tagger 1.0** (`0.5B`, `30,877`종 태그, Hugging Face 공개)으로 태그 + 단/중/장문(30~750단어) 자연어·말풍선 전사를 병행 학습.
  3. **점진적 해상도 & 시퀀스 패킹**: `768 → 1024 → 1536px` 단계 학습 + 종횡비 버킷팅 + 가변 길이 Task-Routed Sequence Packing.
  4. **2트랙 분기 + 2단계 온라인 RL**: 단일 공유 백본에서 `텍스트 생성 트랙(SFT → 1단계 정확성 RL → 2단계 미학·화풍다양성 회복 RL → Flash 증류)`과 `인컨텍스트 편집 트랙` 분기. VLM 체크리스트 판정관(인간 일치율 85%) 자동 평가.
- **플랫폼 락인 구조**: 비동기 작업 큐 REST API(`/v2/image/create`, 동시 대기열 10건), Prompt Helper 자동 장문 리라이트, 상한 철폐형 LoRA Rebate(1~5% 주간 환급), Tsubaki 3.5 모델 포커스(기본/남성/여성) + 생성 후 7종 국소 수정 툴박스, `Egaki` 레이어 분리, `Yuzu Video`(최대 45초, 영상+오디오 동시).

---

## 2. ComfyUI 1:1 대체 매핑 & 실전 세팅 함정

### 2-1. 기능별 1:1 오픈소스 스택 (2026.12 기준)

| PixAI 기능 | ComfyUI 핵심 대체 모델 | 필수 노드 / 패키지 | 실무 주의·트레이드오프 |
| :--- | :--- | :--- | :--- |
| **SDXL · 태그 · LoRA** (`Haruka/Hoshino`) | `Illustrious XL v2.0 STABLE` (상업 안전) · `Animagine XL 4.0 Opt Clear` · `NoobAI-XL` (비상업) | `CheckpointLoaderSimple`, v-pred 시 `ModelSamplingDiscrete` | **NoobAI-XL은 상업 불가**. v-pred는 반드시 `sampling=v_prediction`, `zsnr=True` + `euler`/`ddim` (Karras 금지) |
| **차세대 DiT** (`Tsubaki 3/3.5`) | **`Anima`** (`2B`, 피크 VRAM 6.7~6.9 GiB, Turbo v1.2 8스텝) · **`Neta Lumina`** (Apache 2.0) · 텍스트/2K는 **`Qwen-Image-2512`** (Apache 2.0) / `Z-Image-Turbo` | 네이티브 `UNETLoader` + `CLIPLoader` + `VAELoader` | Anima는 **3분할 파일** 배치(`diffusion_models`/`text_encoders`/`vae`), SDXL LoRA 비호환, 작가 태그 `@artist name` 공백 사용. `Qwen-Image-2.1(7B)`은 연구용 라이선스 주의 |
| **국소 편집 · 참조** (`Edit/Reference Pro`) | **`Qwen-Image-Edit-2511`** (`20B`, Apache 2.0, GGUF Q8 16GB 가능) · `ByteDance USO` | `ComfyUI-Inpaint-CropAndStitch`, `Impact-Pack (FaceDetailer)` | 연속 편집 드리프트 완화. `ControlNet Union ProMax`는 ComfyUI v0.46 `repaint` 검은 원 버그 주의 → 인페인트는 전용 노드+`FaceDetailer` |
| **레이어 분리** (`Egaki`) | **`Qwen-Image-Layered`** (`20B`, Apache 2.0, ComfyUI 네이티브) | 공식 템플릿 / `Qwen_Layers_Diffuser` | 단일 이미지를 3~8개+ 독립 RGBA 투명 레이어로 재귀 분해 (양자화·오프로딩 필요) |
| **애니·실사 영상** (`Tsubaki/Yuzu Video`) | **`Wan 2.2`** (A14B MoE / TI2V-5B / Animate / Fun Camera / S2V / VACE, Apache 2.0) · **`Index-AniSora V3.2`** (2D 애니, Apache 2.0) · **`LTX-2.5`** (22B, 영상+오디오+멀티샷 동시) | 공식 네이티브 템플릿 + Kijai `ComfyUI-WanVideoWrapper`, `VideoHelperSuite` | 5~10초 컷 제어 최상급. 단 30~45초 원테이크 2D 애니 연기는 호스팅 모델 일부 우세 |
| **업스케일 · 보간** | 이미지: `4x-UltraSharp` / `RealESRGAN_anime_6B` · 영상: **`SeedVR2`** (3B/7B, Apache 2.0) · `FlashVSR` · 보간: **`Practical-RIFE`** (MIT) | 네이티브 SeedVR2 템플릿, `Frame-Interpolation` | `GIMM-VFI`(비상업)·`ToonCrafter`(연구용)는 상업 배제. 720p AI 영상은 SeedVR2 과샤프닝 주의 |
| **LoRA 학습** | 캡셔닝: `PixAI Tagger v1.0` + `JoyCaption` · 학습: `Kohya_ss`(SDXL) / **`musubi-tuner`**(DiT·영상·저VRAM) / `ai-toolkit` / `OneTrainer` | `LoRA-Dataset-Coach`, `ComfyUI Realtime LoRA Trainer` | 크레딧 과금 0원, Rank/Alpha/Block Weighting 완전 통제 |
| **UI 진입장벽 완화** | `ComfyUI Desktop` (Templates+Subgraphs) · `Stability Matrix` (공유 모델 폴더) · `SwarmUI` (폼 UI) · `Krita AI Diffusion` | 원클릭 통합 설치 | 모델 수백 GB 중복 방지 및 드로잉/폼 UI 병행 가능 |

### 2-2. Wan 2.2 · LTX-2.5 · VRAM 최적화 핵심 함정 체크리스트

1. **Wan 2.2 4대 필수 규칙**:
   - **VAE 구분**: `A14B`는 `wan_2.1_vae.safetensors`, `TI2V-5B`는 `wan2.2_vae.safetensors` *(혼용 시 붉은/노란 색번짐·블러 발생)*.
   - **Shift & Boundary**: 표준 20스텝(`CFG 3.5`)은 `shift=8`, 4~8스텝 증류(`LightX2V`)는 `shift=5` + `euler/lcm` + `simple`. I2V 고/저노이즈 전환 경계 `0.900` (T2V `0.875`).
   - **Half Acceleration 전략**: LightX2V LoRA를 고/저노이즈 양쪽에 다 걸면 카메라·옷자락 모션이 뻣뻣해짐 → **고노이즈 패스는 일반 스텝, 저노이즈 디테일 패스에만 LightX2V 적용**이 모션 생동감과 속도의 최적 균형.
   - **프레임 수**: 반드시 **`4n+1`** (`49`, `81`, `121`) 준수.
2. **LTX-2.5 VRAM 절약**: 기본 확산 디코더(`ltx-2.5-video-vae-bf16`)는 오프로딩 불가 → OOM 시 합성곱 디코더(`ltx-2.5-video-vae-conv-bf16`)로 교체.
3. **최신 ComfyUI 메모리 관리**: NVIDIA GPU는 **DynamicVRAM**이 기본 활성(구버전 `--lowvram` 무효) → 해상도 정규화 + 배치 1 + **Tiled VAE** + **GGUF/FP8 + BlockSwap**(시스템 RAM 32GB 최소, 영상 64GB 권장) + `--use-sage-attention`(40/50시리즈 15~30% 가속). TeaCache/FBCache는 LightX2V 4~8스텝에서는 OFF 권장.

---

## 3. 한국 기준 TCO 비용 비교 & 치명적 법적·라이선스 가드레일 (2026.12)

### 3-1. 월간 운영 비용 & 로컬 GPU 투자 회수 (환율 1,450원 · 한전 2단계 257.6원/kWh)

| 페르소나 (월 작업량) | PixAI 구독 | Comfy Cloud | RunPod Secure (4090) | Vast.ai (4090) | 로컬 전기료 | 권장 인프라 전략 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **라이트** (이미지 300 · 영상 5) | `1.85만 원` | `2.90만 원` | `1.56만 원` | `0.86만 원` | `0.01만 원` | PixAI 무료/Starter + 로컬 8~12GB 학습 병행 |
| **1인 창작자** (이미지 1,500 · 영상 30 · LoRA 2) | **`~10.1만 원`** | - | **`2.85만 원`** | **`1.51만 원`** | `0.06만 원` | **로컬 16GB(초안/이미지/편집) + 클라우드(고해상도 영상) 하이브리드** |
| **헤비 스튜디오** (이미지 5,000 · 영상 150 · LoRA 6) | **`47.33만 원`** | `14.50만 원` | `7.11만 원` | `3.66만 원` | `0.23만 원` | 사내 ComfyUI Subgraph 자산화 + 로컬+클라우드 병행 |

- **2026.12 한국 GPU 매입 손익분기점 (vs PixAI)**:
  - `RTX 5060 Ti 16GB` (~130만 원): 1인 창작자 `12.9개월` / 스튜디오 `2.8개월`
  - `중고 RTX 3090 24GB` (~150만 원): 1인 창작자 `14.9개월` / 스튜디오 `3.2개월`
  - `RTX 5070 Ti 16GB` (~215만 원): 스튜디오 `4.6개월`
  - **`RTX 5090 32GB` (~1,000만 원)**: 1인 창작자 **`99.3개월 (약 8.3년)`** · RunPod 대여 대비 `358.2개월` → **개인 매입 명백한 과투자**!
- **클라우드 선택 기준**: 프롬프트 수정·대기 비중이 높으면 활성 초 단위 과금 `Comfy Cloud`, 배치 렌더링·커스텀 노드 자유도·최저 단가는 `RunPod Secure`($0.89~$1.39/h) / `Vast.ai`($0.34~$0.60/h).

### 3-2. 한국 상업 라이선스 · AI 기본법 · 저작권 필수 체크리스트

> [!CAUTION]
> **대한민국 이용 명시적 제외 라이선스**: **`HunyuanVideo 1.5`**, **`HunyuanImage 3.0`**, **`FramePack`**, **`MiniMax H3`**는 라이선스 조항에서 EU·영국·**대한민국(South Korea)**을 명시적으로 제외함 → **국내 상업 파이프라인 투입 절대 금지!**

- **한국 상업 안전 스택**:
  - 완전 자유(Apache 2.0 / MIT / BSD-3): `Wan 2.2`, `Index-AniSora V3.2`, `Qwen-Image-2512`, `Qwen-Image-Edit-2511`, `Qwen-Image-Layered`, `Neta Lumina`, `Z-Image-Turbo`, `SeedVR2`, `Practical-RIFE`, `Real-ESRGAN`
  - 조건부 상업 허용: `Illustrious XL v2.0 STABLE`(OpenRAIL-M), `Anima`(출력물 판매·외주 허용, 모델 호스팅 금지), `LTX-2.5`(연매출 \$10M 미만 무료, 경쟁 서비스 금지)
  - 상업 배제: `NoobAI-XL`, `Qwen-Image-2.1(7B)`, `GIMM-VFI`, `ToonCrafter`, `Hunyuan*`, `FramePack`, `MiniMax H3`
- **한국 「AI 기본법」(2026.01.22 시행) & 공정위 지침(2026.06.01)**:
  - 투명성 의무는 사업자 중심; 애니·웹툰은 비가시적 워터마크 허용, 실사 딥페이크만 가시적 표시 강제.
  - 광고·협찬에 실사형 AI 가상인물 등장 시 영상 내내 인물 근처에 **`"가상인물"`** 문구 필수 표시.
- **저작권 등록 증빙 우위**: 단순 프롬프트 출력은 등록 불가. ComfyUI는 **원본 스케치·ControlNet·인페인팅·JSON 워크플로우·PNG 메타데이터**가 자동 보존되어 인간의 창작적 기여(통제가능성·예측가능성) 입증에 압도적으로 유리.

---

## 4. 고품질 제작 레퍼런스 DB · 프롬프트/카메라 연출 공식 · 학습 허브

### 4-1. 5대 시각·촬영·작화 레퍼런스 DB
- **ShotDeck** (`shotdeck.com`, 유료 150만+ 샷): 렌즈·조명 방향·색 팔레트·분위기 역검색
- **Film-Grab** (`film-grab.com`, 무료): 영화 프레임 색온도 대비·화면 분할·조명 참조
- **Sakugabooru** (`sakugabooru.com`, 무료): 일본 애니 작화·이펙트·머리카락/옷자락 2차 모션 타이밍 분석
- **StudioBinder** (`studiobinder.com/blog`, 무료): 샷 사이즈(EWS~ECU)·카메라 무브(Dolly vs Zoom, Truck vs Pan) 영어 표준 용어
- **Danbooru Tag Groups Wiki**: 애니 AI 학습 프레이밍(`cowboy shot`, `dutch angle`, `worm's eye view`, `foreshortening`)·조명 태그 원본 사전
- **핵심 습관**: 레퍼런스 저장 시 **"왜 좋은지" 1줄 메모**(빛 입사각·여백·렌즈·채도 절제) → 바로 프롬프트 핵심어로 전환.

### 4-2. 이미지 6-슬롯 & 영상 8대 요소 · 카메라 3원칙
- **이미지 6-슬롯 순서**: `1. Subject` → `2. Action(시선·손동작)` → `3. Environment(전/중/원경·시간대)` → `4. Style` → `5. Detail(앵글·조명방향·심도)` → `6. Quality`
  - SDXL: 15~30개 정확한 Danbooru 태그(50개 이상 충돌 금지) / DiT(`Anima`/`Qwen`/`Tsubaki`): 공간 위치·상호작용 자연어 서술.
- **영상 8대 시네마틱 요소**: 렌즈 · 심도 · 조명 방향 · 색 톤 · 질감 · 화면비 · 움직임 속도 · 구도 중 **컷당 2~3가지 고정 문구 지정** (`cinematic` 단어 남발 금지).
- **I2V 카메라 3원칙**:
  1. **움직임의 호(Motion Arc)**: `도입(Build) → 가속(Accelerate) → 유지(Hold) → 감속(Brake)` + 시작/끝 프레이밍 명시 (등속 이동은 AI 드리프트 유발).
  2. **잠금 목록(Lock) vs 제외 목록(Exclude)**: 정체성·의상·조명·구도 잠금, 깜빡임·프레임 스킵·왜곡 차단.
  3. **단일 클립 단일 카메라 무브**: `Dolly`(시차 이동) vs `Zoom`(초점거리), `Truck`(평행 이동) vs `Pan`(축 회전) 엄격 구분.
- **모델별 I2V 문법**:
  - **Wan 2.2**: 100단어 이내 압축 (`[주체 동작 1개] + [2차 환경 모션] + [단일 카메라 무브] + [속도]`, 정지 화면은 `fixed camera` 명시, 오빗 회전은 **45도 이내** 제한).
  - **LTX-2.5**: 4~8문장 현재시제 단락 (샷 스케일→조명·질감→능동 동사→신체 단서 감정→카메라 이동 후 프레이밍→큰따옴표 대사/오디오; 네이티브 2~4컷 멀티샷 지원).

### 4-3. 4단계 실전 청사진 & 핵심 워크플로우 허브
1. **레퍼런스 해부** (`ShotDeck`/`Film-Grab`/`Sakugabooru` 1줄 메모) → 2. **키프레임 생성·편집** (`Anima`/`Illustrious`/`Qwen-Edit-2511`/`FaceDetailer`로 오류 사전 완전 제거) → 3. **영상화·카메라 제어** (`Wan 2.2`/`AniSora`/`LTX-2.5`, 4단계 속도곡선·단일 무브) → 4. **업스케일·보간** (`SeedVR2`+`Practical-RIFE`).
- **1차 허브**: `comfy.org/hub/workflows` · `comfyui-wiki.com/ko/tutorial` · `github.com/kijai/ComfyUI-WanVideoWrapper` · `github.com/banodoco/hivemind` (100만+ 실전 노하우 검색) · `Pixaroma` / `Latent Vision`(YouTube) · `arca.live/b/aiart`.

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_02_수익화_유튜브_블로그]] · [[개념_로컬AI_비용최적화]] · [[개념_유튜브_쇼츠_영상자동화]]
- [[36_ComfyUI_고도화_삼위일체노드_얼굴교체_실사영상_8GB전략|ComfyUI 고도화: 삼위일체 분리 제어 · 얼굴 교체 · 실사 영상 · RTX 4060 8GB 전략]]
- [[21_맥미니_로컬AI_MLX전영역_24시간자동화_B2B수익화_ROI설계|맥 미니 로컬 AI 활용·자동화·수익화 심층 설계 — Apple MLX 8대 영역 · 5층 무인 스택 · B2B ROI 손익분기]]
- [[09_역사다큐_모션그래픽_유튜브자동화|대본만 넣으면 역사 다큐 모션그래픽 자동 완성! 클로드·코덱스 유료 구독 없이 만드는 법 · 무료 배포]]
