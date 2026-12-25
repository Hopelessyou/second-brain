---
notion_id: "43f47586-31db-8065-a19e-c72beaa1864c"
title: "ComfyUI 고도화: 삼위일체 분리 제어 · 얼굴 교체 · 실사 영상 · RTX 4060 8GB 전략"
type: "코딩"
status: "보관"
areas:
  - "시스템/자동화"
  - "부업/비즈니스"
  - "커리어/직무"
tags:
  - "ComfyUI"
  - "로컬AI"
  - "이미지생성"
  - "AI영상"
  - "얼굴교체"
  - "Wan22"
  - "Flux"
url: "https://app.notion.com/p/comfy-ui-43f4758631db8065a19ec72beaa1864c"
importance: "A+ (80~89)"
quality_score: 89
quality_axes: "근거22/재현23/밀도22/지속22"
urgency: "🔥 즉시적용"
quality_reason: "내 PC(RTX 4060 8GB) 실설치 모델·노드 10종 감사, 기존 AI 드라마 리서치 통합, 2026 최신 영상·얼굴교체·컨텍스트 편집 노드 스택을 총망라한 실전 설계서"
synced_at: "2026-12-23"
---

# 🎨 ComfyUI 고도화: 삼위일체 분리 제어 · 얼굴 교체 · 실사 영상 · RTX 4060 8GB 전략

> ⭐ **정보 품질 평가**: 89점 · A+ (80~89) · 🔥 즉시적용 (근거22/재현23/밀도22/지속22) — 내 PC(RTX 4060 8GB) 실설치 모델·노드 10종 감사, 기존 AI 드라마 리서치 2건 통합, 2026 최신 영상·얼굴교체·컨텍스트 편집 노드 스택을 총망라한 실전 설계서  
> **노션 원본**: [comfy ui 고도화](https://app.notion.com/p/comfy-ui-43f4758631db8065a19ec72beaa1864c)

---

## 1. 핵심 요약

- **고수들의 ComfyUI 노드 세팅 핵심은 '모듈 완전 분리'다**: 하나의 프롬프트에 얼굴·포즈·배경·보정을 몰아넣지 않고, **`[1. 모델/LoRA] → [2. 구도·포즈(ControlNet)] → [3. 신원·얼굴(IP-Adapter/PuLID)] → [4. 생성(KSampler)] → [5. 보정(FaceDetailer/ReActor)] → [6. 업스케일]`**로 역할을 분리한다.
- **내 PC(`RTX 4060 Laptop 8GB VRAM / 32GB RAM`)의 현실적 최고 사양은 `GGUF Q4_K_M / FP8` 양자화다**: `ComfyUI-GGUF` + `Lightx2v` + `480p→업스케일` 2패스 조합으로 실사 인물·배경·캐릭터·얼굴 교체·사람 움직이는 영상까지 로컬 0원으로 제작 가능하다. *(1080p FP16 장편 실사 영상만 필요 시 RunPod/RunComfy 단기 임대 투트랙)*
- **실설치 자산 감사 (`C:\Users\USER\Desktop\ComfyUI_windows_portable`)**: `Juggernaut-XL v9`, `HyperFlux FP8`, `Impact-Pack`(`face_yolov8m`, `hand_yolov8s`, `sam_vit_b`), `LivePortraitKJ`, `ControlNet Union ProMax SDXL`, `IPAdapter_plus`(`FaceID Plus v2 SDXL` + `buffalo_l` + `CLIP-ViT-H`), `VideoHelperSuite`가 **이미 설치**되어 있으며, 추가 갭 4종(`ComfyUI-GGUF`, `ComfyUI-WanVideoWrapper`, `ReActor`, `PuLID-Flux`)만 보강하면 풀스택이 완성된다.

---

## 2. 실무자 표준 아키텍처 2종

### 2-1. 정통 '삼위일체(Triad) 분리 제어' 구조 (SDXL · Flux · Krea2 공통)

```mermaid
flowchart LR
    P["1. 분리 프롬프트 (고정 외모 + 씬 묘사)"] --> KS["4. KSampler (1차 생성)"]
    FACE["2. 얼굴 크롭 사진 (전신·의상 배제)"] --> ID["IP-Adapter FaceID / PuLID (Weight 0.6~0.8 · 초반 스텝 제한)"] --> KS
    POSE["3. 포즈/구도 레퍼런스"] --> CN["ControlNet (OpenPose/Depth · Strength 0.7~0.8)"] --> KS
    KS --> FD["5. FaceDetailer (Impact Pack · face_yolov8m · denoise 0.18~0.30)"]
    FD --> SWAP["6. 선택: ReActor 얼굴 교체 (후처리 맨 끝단)"]
    SWAP --> UP["7. 업스케일 (4x-ClearRealityV1)"]
```

- **핵심 룰 1 (Prompt Bleeding 차단)**: 얼굴 참조에는 **얼굴만 꽉 차게 자른 사진(Cropped Portrait)**만 넣는다. 전신 사진을 넣으면 원래 옷·배경이 새 장면에 흘러든다.
- **핵심 룰 2 (모듈 스위치)**: `ComfyUI-Easy-Use` / `rgthree-comfy`의 Group·Reroute·Fast Groups Bypasser로 1개 마스터 워크플로우에서 기능을 켜고 끈다.

### 2-2. 차세대 '컨텍스트 편집 & 스토리보드 그리드' 구조 (2025~2026 트렌드)
- **대표 모델**: `Qwen-Image Edit` · `Flux Kontext` · `Krea2 + Qwen3 VL 4B`
- **동작**: 캐릭터 기준 시트 1장 + 배경/소품을 넣고 6~9컷 스토리보드 그리드를 일괄 생성 → Crop 노드로 분할해 영상 단계로 전달.

---

## 3. ComfyUI 제작 범위 전수 지도 (8GB 기준)

| 제작 분야 | 제작 가능 수준 | 내 PC(8GB) 추천 최고 모델·노드 | 클라우드 대안 |
| :--- | :--- | :--- | :--- |
| **1. 배경·사물·에디토리얼** | ✅ 상용급 완결 | `Juggernaut-XL v9` *(보유)* · `HyperFlux FP8` *(보유)* · `ControlNet Depth/Canny` | `Flux Pro` / `Gemini Image` |
| **2. 실사 인물 (화보·드라마)** | ✅ 상용급 완결 | `Flux.1 Dev GGUF` / `HyperFlux FP8` · `PuLID` · `FaceDetailer` · `IC-Light` | `Flux.1 Pro` / `Seedream` |
| **3. 캐릭터·웹툰·2D/3D** | ✅ 상용급 완결 | `Krea2` · 캐릭터 `LoRA` · `ControlNet OpenPose` · `FaceDetailer(denoise 0.18)` | 로컬 LoRA 우위 |
| **4. 얼굴 교체 (Face Swap)** | ✅ 실전 즉시 가능 | `ReActor`(속도 최강) · `PuLID-Flux`(생성형 융합) · `IP-Adapter FaceID v2` *(보유)* | 동일 |
| **5. 실사 영상 (인간 동작)** | ⚠️ 480p~720p 단편(3~5초) | **`Wan 2.2` (5B / 14B Q4_K_M GGUF + Lightx2v)** · **`LTX 2.3 GGUF`** | `Wan 2.2 14B FP16` · `Kling` |
| **6. 말하기·립싱크** | ✅ 짧은 컷 실전 가능 | `LivePortraitKJ` *(보유)* · `FaceDetailer` · `InfiniteTalk(GGUF)` · `EchoMimic v3` | `InfiniteTalk FP16` · `HeyGen` |
| **7. 기타 확장** | ✅ 올인원 | 누끼/합성(`RMBG/SAM2` + `IC-Light`), 업스케일(`4x-UltraSharp`), 3D(`Hunyuan3D`), VTON(`CatVTON`), `Flux Fill` | API 연동 |

---

## 4. '얼굴만 갈아 끼우는' 노드 비교

> ⚠️ **안전·법적 원칙**: 반드시 본인 얼굴, 사전 동의된 인물, 또는 AI로 생성한 가상 캐릭터에만 사용한다.

| 방식 / 노드 | 작동 원리 | 속도 · 8GB VRAM | 자연스러움 · 실무 팁 |
| :--- | :--- | :--- | :--- |
| **`ReActor`** (`inswapper_128` + `CodeFormer`) | 완성 이미지/영상 맨 끝단 후처리 치환 | 매우 빠름(1~2초) · 매우 낮음 | 표정·포즈·배경 100% 보존. `CodeFormer(weight 0.5~0.7)` 필수 |
| **`PuLID-Flux`** | Flux 생성 단계 내부에 얼굴 ID 융합 | 보통(30~50초) · 8GB GGUF | **실사 자연스러움 최상급** (측면·역광·다양한 표정) |
| **`IP-Adapter FaceID Plus v2`** *(이미 보유)* | SDXL(`Juggernaut-XL`)에 얼굴 특징 주입 | 빠름(10~15초) · 낮음 | `Weight 0.6~0.8` + **초반 스텝 제한**으로 의상 번짐 차단 |
| **`InstantID`** | SDXL 얼굴 + 랜드마크 강제 고정 | 빠름 · 중 | 닮음 강하나 포즈 다소 경직 |
| **`ReActor` + `FaceDetailer` 2단 조합** | 교체 후 `FaceDetailer(denoise 0.2~0.3)` 재복원 | 빠름 · 낮음 | 스티커 경계 티를 없애는 실무 정석 콤보 |

- **8GB 필수 수칙**: `ReActor`는 `KSampler` 루프 안에 넣지 말고, **저장 직전 맨 끝단에서 순차 실행**해 VRAM 중첩을 피한다.

---

## 5. '진짜 사람이 움직이는 영상' 노드 & 검증 세팅

| 엔진 / 노드 | 유형 | 8GB VRAM 대응 | 자연스러움 | 적합 용도 |
| :--- | :--- | :--- | :---: | :--- |
| **`Wan 2.2`** (`WanVideoWrapper`) | I2V / T2V / Animate | `5B/14B Q4_K_M GGUF` + `umt5_xxl_fp8` + `Lightx2v` + `480p` + `Block Offload` | ★★★★★ | 걷기·고개돌림·표정·자연 동작 클립 |
| **`LTX 2.3`** (`ComfyUI-GGUF`) | 고속 I2V / T2V | `Q4_K_M / Q6_K GGUF` + 480p→720p 2패스 | ★★★★☆ | 빠른 시안·B-roll·다량 컷 |
| **`Wan Animate` / `HuMo`** | 영상 인물 교체·동작 복사 | `Q4_K_M GGUF` + 마스크 + 컨텍스트 청킹 | ★★★★★ | 실사 영상 동작 그대로 캐릭터 치환 |
| **`InfiniteTalk` / `MultiTalk`** | 오디오 직결 립싱크+몸짓 | `GGUF Q4_K_M` + `480p` + `Wav2Vec 2.0` | ★★★★★ | `.wav` 입력만으로 입·눈썹·상반신 발화 |
| **`LivePortraitKJ`** *(이미 보유)* | 드라이빙 영상 표정 복제 | FP16 가벼움 + **`FaceDetailer(denoise 0.18, cfg 2.5)`** 필수 | ★★★☆☆ | 눈깜빡임·미소·고개 미세 모션 |

- **`LivePortraitKJ` 치아 떨림 방지 검증 수치**: `FaceDetailer` 후단 연결 (`denoise: 0.18`, `bbox_crop_factor: 2.0`, `feather: 12~20`, `cfg: 2.0~3.5`, `steps: 15~20`) + 프롬프트에 `talking`/`smiling` 금지(`photorealistic, natural skin texture, detailed eyes`만 사용).

---

## 6. 8GB VRAM 실패 방어 수칙 & 도입 대안

- **3대 맹점 방어**:
  1. **OOM/스필 방지**: `Flux + PuLID + Wan 2.2 + ReActor` 동시 적재 금지 → **단계별 워크플로우 분리 순차 실행** + `--lowvram` + Ollama `keep_alive: 0` 선행 언로드.
  2. **디스크 폭증 방지**: 주력 체크포인트 2~3종만 유지하고 미사용 대형 파일 정리.
  3. **취업 집중 보호**: 실전 파이프라인 1개씩만 단계적 확장.
- **추천 도입(A안)**: 보유 자산(`Juggernaut-XL`, `HyperFlux FP8`, `IPAdapter FaceID v2`, `Impact-Pack`, `ControlNet Union ProMax`, `LivePortraitKJ`)을 먼저 파이프라인에 즉시 연결하고, 필수 4노드(`ComfyUI-GGUF`, `ReActor`, `PuLID-Flux`, `rgthree-comfy`)만 선별 추가.

---

## 7. 참고 출처
- ComfyUI 공식 문서: https://docs.comfy.org/
- city96 `ComfyUI-GGUF`: https://github.com/city96/ComfyUI-GGUF
- Kijai `ComfyUI-WanVideoWrapper`: https://github.com/kijai/ComfyUI-WanVideoWrapper
- Wan 2.2 GGUF 모델: https://huggingface.co/QuantStack · https://huggingface.co/bullerwins
- InfiniteTalk 가이드: https://infinitetalk.org/

---

## 🔗 연관 지식 & 허브 (Auto-Linked)
- **소속 허브**: [[MOC_02_수익화_유튜브_블로그]] · [[개념_로컬AI_비용최적화]] · [[개념_유튜브_쇼츠_영상자동화]]
- [[37_PixAI_아키텍처_ComfyUI_대체구축_한국TCO_라이선스_레퍼런스가이드|PixAI 아키텍처 해부 · ComfyUI 1:1 대체 구축 · 한국 TCO/라이선스 · 고품질 영상 레퍼런스 가이드]]
- [[33_ComfyUI_응용_2D캐릭터리디자인_3D입체캐릭터_자동리깅|ComfyUI 응용 가이드 — 2D 캐릭터 리디자인·3D 입체 캐릭터 제작·자동 리깅]]
- [[16_로컬AI_파인튜닝_AI직원_만들기|내 지식을 배우는 AI 직원 만들기 · 로컬 AI 파인튜닝 (시즌2 EP.3)]]
