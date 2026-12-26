---
updated: 2026-12-25
type: 실행자산
tags:
  - ComfyUI
  - AI드라마
  - 로컬AI
  - 워크플로우
  - 노바
  - Wan22
---

# 🎨 ComfyUI 세팅 노드 · 워크플로우 · 서버 운영 가이드

> **최종 업데이트**: `2026-12-26` | **설치 경로**: `C:\Users\USER\Desktop\ComfyUI_windows_portable` (기존 v0.3.14 · `:8188`) + `C:\Users\USER\Desktop\ComfyUI_B_Latest` (B안 격리 준비 · `:8189` · 0 GB 모델 공유)  
> **실행 환경**: `ComfyUI v0.3.14` · `RTX 4060 Laptop GPU (8GB VRAM)` · `32GB RAM` · 웹 UI `http://127.0.0.1:8188`  
> **관련 문서**: [[NOVA_UPGRADE_LOG]] · [[NOVA_SYSTEM_GUIDE]] · [[36_ComfyUI_고도화_삼위일체노드_얼굴교체_실사영상_8GB전략]] · [[37_PixAI_아키텍처_ComfyUI_대체구축_한국TCO_라이선스_레퍼런스가이드]] · [[14_힉스필드_숏드라마_ClaudeMCP_제작가이드]]

---

## 1. 설치된 커스텀 노드 14종

| 커스텀 노드 폴더 | 핵심 역할 | AI 드라마 모듈 사용 |
| :--- | :--- | :---: |
| **`ComfyUI_IPAdapter_plus`** | 얼굴·신원 고정 (`IPAdapterUnifiedLoaderFaceID`, `IPAdapterFaceID` — Plus v2) | ✅ Pass 1 |
| **`comfyui_controlnet_aux`** | 배경 구조·윤곽선·포즈 보조 전처리 (`ControlNet Union ProMax` 연동) | ✅ Pass 1 |
| **`ComfyUI-Impact-Pack`** | 얼굴·손 자동 검출 후 피부·눈동자·손가락 복원 (`FaceDetailer`, `SAMLoader`) | ✅ Pass 2 |
| **`ComfyUI-Impact-Subpack`** | `UltralyticsDetectorProvider` (`face_yolov8m.pt`, `hand_yolov8s.pt`) | ✅ Pass 2 (얼굴+손) |
| **`ComfyUI-Inpaint-CropAndStitch`** | 배경 픽셀 손상 없는 국소 정밀 수정 (`InpaintCropImproved`, `InpaintStitchImproved`) | ✅ Pass 2.5 |
| **`ComfyUI-LivePortraitKJ`** | 스틸 이미지 얼굴 표정·눈깜빡임·입모양 미세 모션 | ✅ Pass 3 (얼굴) |
| **`ComfyUI-WanVideoWrapper`** | **`Wan 2.2 TI2V 5B`** 로컬 실사 영상(I2V) 생성 (`shift=8.0, cfg=3.5, steps=22`) | ✅ Pass 3 (액션) |
| **`ComfyUI-GGUF`** | 양자화 GGUF 모델(`Q4_K_M` 등) 로더 — 8GB VRAM 절약 | ✅ Pass 3 (액션) |
| **`ComfyUI-VideoHelperSuite`** | 영상 입출력 (`VHS_LoadVideoPath`, `VHS_VideoCombine` MP4 저장) | ✅ Pass 3·4 공통 |
| **`ComfyUI-Frame-Interpolation`** | **`Practical-RIFE` (MIT, `RIFE VFI` / `rife49.pth`)** 24→48fps 프레임 보간 | ✅ Pass 4 |
| **`ComfyUI-KJNodes`** | 이미지 리사이즈·마스크·파이프라인 보조 유틸 노드 | ⚪ 보조 설치됨 |
| **`ComfyUI-See-through`** | 투명 배경/레이어 분리 (캐릭터·배경 분리 합성용) | ⚪ 대기/선택 |
| **`ComfyUI-Manager`** | 웹 UI 안에서 노드 설치·업데이트·상태 관리 | 🛠️ 관리용 |
| **`sd-webui-prompt-postprocessor`** | 프롬프트 문법 호환/후처리 보조 | ⚪ 대기/선택 |

> [!NOTE]
> `CheckpointLoaderSimple`, `KSampler`, `VAEDecode`, `Canny`, `SetUnionControlNetType`, `ControlNetApplyAdvanced`, `UpscaleModelLoader`, `ImageUpscaleWithModel`, `SaveImage` 등은 **ComfyUI 기본(코어) 내장 노드**입니다.
> **Pass 4 업스케일 모델 (`models/upscale_models/`)**: `4x-UltraSharp.pth` (`63.9 MB`, 실사용) · `RealESRGAN_x4plus_anime_6B.pth` (`17.1 MB`, 2D 확장용) 설치 완료.

### ComfyUI `v0.3.14` 호환 패치 기록 (`ComfyUI-WanVideoWrapper`)
코어 업그레이드 없이 기존 노드(`IPAdapter`, `Impact`, `LivePortrait`) 안정성을 유지하기 위해 아래 3개 파일에만 최소 폴백 패치를 적용함:
- `custom_nodes/ComfyUI-WanVideoWrapper/wanvideo/modules/model.py` (`apply_rope1` 폴백 구현)
- `custom_nodes/ComfyUI-WanVideoWrapper/latent_preview.py` (`Wan21/Wan22` 스텁 폴백)
- `custom_nodes/ComfyUI-WanVideoWrapper/nodes_model_loading.py` (`Wan21/Wan22` 스텁 폴백)

---

## 2. AI 드라마 3계층 파이프라인 (Antigravity → Nova AI HITL → 로컬 GPU 4-Pass)

```mermaid
flowchart LR
    AGY["Antigravity\nepisode_spec.json\n(6-Slot·Motion Arc·Lock/Exclude)"] --> GUARD["drama/license_guard.py\n한국 상업 라이선스 감사"]
    subgraph SA["Stage A · 주간 HITL 키프레임"]
        GUARD --> P1["Pass 1 Triad\nJuggernaut-XL + FaceID + CN"]
        P1 --> P2["Pass 2 Face + Hand\nface_yolov8m + hand_yolov8s"]
        P2 --> P25["Pass 2.5 국소 수정\nInpaintCropAndStitch"]
        P25 --> SHEET["연락지 PNG + 텔레그램 승인\n(/drama spec)"]
    end
    subgraph SB["Stage B · /overnight 야간 무인 GPU"]
        SHEET --> P3["Pass 3 모션\nWan 2.2 (shift=8.0, cfg=3.5)\n/ LivePortraitKJ"]
        P3 --> P4["Pass 4 상업 마감\n4x-UltraSharp (1440x1080)\n+ Practical-RIFE (48fps)"]
        P4 --> EV["FFmpeg 마스터링\n+ _evidence/ 저작권 증빙"]
    end
```

### 8GB VRAM · 한국 상업 라이선스 안전 가드레일 (실측 검증)
- **한국 상업 제외/비상업 자동 차단 (`drama/license_guard.py`)**: `HunyuanVideo` · `FramePack` · `MiniMax H3` · `NoobAI` · `Qwen-Image-2.1` · `GIMM-VFI` · `ToonCrafter` 투입 시 `LicenseViolationError` 즉시 차단.
- `SAMLoader`: `device_mode="CPU"` 고정 (`AUTO` 시 FaceDetailer OOM 방지), `insert` 인물 컷에도 얼굴 검출 시 자동 FaceDetailer 적용 + `enable_hand_detailer=True` 컷에 `hand_yolov8s.pt` 자동 실행.
- `Wan 2.2 TI2V 5B Q4_K_M` (`shift=8.0, cfg=3.5, steps=22, 4n+1 프레임, <=95단어 프롬프트 압축`): `WanVideoBlockSwap(14)` + `uMT5 CPU` + `sdpa`.
- **Pass 4 (`4x-UltraSharp` → `1440×1080` → `RIFE VFI` `rife49.pth` `bfloat16` `scale_factor=0.5` `batch_size=1`)**: `49f` 업스케일 후 보간 순서로 RAM/VRAM 절감 (`1440×1080 @ 48fps`, `97f` 실측 OOM 0건).
- **B안 격리 최신 ComfyUI 준비 (`drama/setup_comfyui_b_isolated.ps1`)**: `C:\Users\USER\Desktop\ComfyUI_B_Latest` (`:8189`)에 `extra_model_paths.yaml` (기존 모델 **0 GB 중복 공유**) 구성 완료. 필요 시 `-InstallLatestCore -Download2D -DownloadSeedVR2` 스위치로 `Anima 2B` / `Illustrious XL v2.0` / `SeedVR2 3B FP8` 즉시 확장 가능.

---

## 3. 서버 실행 및 종료 방법

### ▶ 실행 (GPU 모드)
1. 폴더 이동: `C:\Users\USER\Desktop\ComfyUI_windows_portable`
2. `run_nvidia_gpu.bat` 더블클릭 *(※ `run_cpu.bat` 사용 금지)*
3. 콘솔에 `To see the GUI go to: http://127.0.0.1:8188` 표시 후 브라우저에서 **`http://127.0.0.1:8188`** 접속

> [!WARNING]
> 기존 `run_nvidia_gpu.bat` 내 한글 출력 경로(`--output-directory "G:\내 드라이브\..."`)의 인코딩이 깨져 오류가 날 경우, 아래 PowerShell 명령어로 직접 기동하면 됩니다.
```powershell
cd "C:\Users\USER\Desktop\ComfyUI_windows_portable"
.\python_embeded\python.exe -s ComfyUI\main.py --windows-standalone-build
```

### ■ 종료
- 열린 콘솔 창에서 **`Ctrl + C`** 후 창 닫기 (VRAM 즉시 반환)

---

## 4. 웹 UI에서 노드·워크플로우 직접 확인하는 방법

1. **노드 검색**: `http://127.0.0.1:8188` 빈 화면 **더블클릭** → `IPAdapter`, `FaceDetailer`, `LivePortrait`, `WanVideo` 입력 (또는 우클릭 → `Add Node`)
2. **설치 상태 점검**: `Manager` → `Custom Nodes Manager` → 필터 `Installed` (`IMPORT FAILED` 여부 확인)
3. **워크플로우 열기**: 좌측 **`Workflows` 탭** 선택 또는 `.json` 파일을 브라우저 빈 화면에 **드래그 앤 드롭**

---

## 5. 저장된 워크플로우 JSON 목록

기본 경로: `C:\Users\USER\Desktop\ComfyUI_windows_portable\ComfyUI\user\default\workflows\`

### A. 노바 AI 드라마 파이프라인 (API 포맷 · 6종)
> *열기 팁*: `Settings → Enable Dev mode Options`를 켜면 정확한 파라미터 그대로 열립니다.

| 파일명 | 노드 수 | 설명 |
| :--- | :---: | :--- |
| `NovaDrama_01_Triad_Pass1_API.json` | `15` | Juggernaut-XL v9 + FaceID Plus v2 + ControlNet Union Canny |
| `NovaDrama_02_FaceDetailer_Pass2_API.json` | `8` | `face_yolov8m.pt` / `hand_yolov8s.pt` + `SAM (CPU)` + `FaceDetailer` |
| `NovaDrama_03_LivePortrait_API.json` | `8` | `LivePortraitKJ` 발화·표정 모션 (`lip_zero=False`, `d5.mp4`) |
| `NovaDrama_04_Wan22_5B_I2V_API.json` | `12` | `Wan 2.2 TI2V 5B Q4_K_M` (`shift=8.0, cfg=3.5, steps=22, BlockSwap=14`) |
| `NovaDrama_05_InpaintCropStitch_API.json` | `11` | `InpaintCropImproved` + `KSampler` + `InpaintStitchImproved` 국소 수정 |
| `NovaDrama_06_Pass4_Upscale_RIFE_API.json` | `6` | `4x-UltraSharp` (`1440×1080`) + `Practical-RIFE` (`rife49.pth` 48fps) |

### B. 기존 세레나 세팅 워크플로우 (그래프 포맷 · 8종)
- `Serena_Character_Consistency_FaceID_v3.json` (`40.2 KB`) — FaceID 기반 캐릭터 일관성 v3
- `Serena_Character_Consistency_Outfit_Pose_v2.json` (`43.6 KB`) — 의상·포즈 일관성 v2
- `Serena_Image_V3_Pro.json` (`39.2 KB`) — 이미지 생성 Pro v3
- `Serena_LivePortrait_Animation.json` (`26.8 KB`) — LivePortrait 표정·모션 애니메이션
- `Serena_Face_Consistency_Real.json` (`10.4 KB`) / `Serena_Face_Consistency.json` (`10.4 KB`)
- `test.json` (`6.7 KB`) / `tutorial.json` (`2.9 KB`)

### C. 공식 예제 워크플로우 (그래프 포맷)
- Wan 2.2 5B I2V: `custom_nodes\ComfyUI-WanVideoWrapper\example_workflows\wanvideo_2_2_5B_I2V_example_WIP.json`
- LivePortrait: `custom_nodes\ComfyUI-LivePortraitKJ\examples\`
- IPAdapter FaceID: `custom_nodes\ComfyUI_IPAdapter_plus\examples\`

---

## 6. 현재 상태 메모 (2026-12-26 최종)
- **실사 트랙 (`ref_01_remake`, `Juggernaut-XL v9`)**:
  - Phase 7 `Wan 2.2` (`shift=8.0, cfg=3.5`) + Pass 4 (`4x-UltraSharp` `1440×1080` + `Practical-RIFE` `48fps` `97f`) 실측 검증 완료 (`COMFYUI_STILL_ALIVE=False`).
  - **영상 모션은 현재 보류**하고, **18컷 → 30컷 분할 + `relaxed` 호흡형 스틸 FX** (`prefer_still_only=True, pacing_mode="relaxed"`, 컷 패딩 `0.38s/0.60s`, 최소 `1.6s`, 줌 `1.00→1.06`·무플래시·무쉐이크, BGM `0.16`, `70.7초`) 적용 완료.
  - **음성 개선**: `edge-tts` **`cut.emotion` 동적 속도·피치·EQ 차등 적용** (`calm/shock/angry/smirk/sad`, 주인공 `ko-KR-InJoonNeural` 전환) + **`Qwen3-TTS` 감정별 레퍼런스 슬롯(`emotion_refs`)** 및 격리 설치 스크립트(`drama/setup_qwen3_tts.ps1`) 준비 완료.
- **2D 웹툰 트랙 (`office_revenge_2d`, `Illustrious-XL-v2.0.safetensors` `6.46 GB`, OpenRAIL-M 상업 허용)**:
  - 단부루 태그 최적화(`CHARACTER_TAGS`)로 **4인 캐릭터 시트 통일(`hero`, `finance_staff`, `junior`, `chairman`)** + **12컷 파일럿(`ep_01_FINAL.mp4`, `42.85초`, `relaxed` 스틸 FX)** 실측 완료 (`cut_08` 은행원·`cut_10` 서류 더미 재생성 포함).
- **실사 vs 2D 실측 비교 요약**:

| 항목 | 실사 (`Juggernaut-XL v9`) | 2D 웹툰 (`Illustrious-XL v2.0`) |
| :--- | :---: | :---: |
| **스틸 생성 속도** | `~45~60초` (Pass 1+2) | **`~23초` (2배↑ 빠름)** |
| **얼굴 일관성** | **상** (`FaceID Plus v2`) | 중 (2D 전용 얼굴 고정 미적용) |
| **감정·표정 전달력** | 중 (절제된 드라마 톤) | **상** (`junior`·`chairman` 만화적 임팩트) |
| **AI 위화감·왜곡** | 영상화 시 큼 (스틸 FX 양호) | **하** (스틸 FX 기준 어색함 최소) |
| **상업 라이선스** | OpenRAIL++-M (허용) | OpenRAIL-M (허용) |

- **신규 스크립트·가이드**: `drama/download_2d_model.ps1` · `drama/render_2d_characters.py` · `drama/setup_qwen3_tts.ps1` · `drama_projects/_shared/voice_refs/README_KO.md`
- **다음 재개 시 선택 포인트**: 실사(`30컷 relaxed 스틸 FX`) vs 2D(`Illustrious-XL v2.0`) 중 주력 트랙 확정 후 기본 파이프라인 고정, 필요 시 `Qwen3-TTS` 본인 3~10초 샘플 연동 또는 `setup_comfyui_b_isolated.ps1` `:8189` 확장.
