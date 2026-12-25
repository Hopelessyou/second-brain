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

> **최종 업데이트**: `2026-12-25` | **설치 경로**: `C:\Users\USER\Desktop\ComfyUI_windows_portable`  
> **실행 환경**: `ComfyUI v0.3.14` · `RTX 4060 Laptop GPU (8GB VRAM)` · `32GB RAM` · 웹 UI `http://127.0.0.1:8188`  
> **관련 문서**: [[NOVA_UPGRADE_LOG]] · [[NOVA_SYSTEM_GUIDE]] · [[36_ComfyUI_고도화_삼위일체노드_얼굴교체_실사영상_8GB전략]] · [[37_PixAI_아키텍처_ComfyUI_대체구축_한국TCO_라이선스_레퍼런스가이드]] · [[14_힉스필드_숏드라마_ClaudeMCP_제작가이드]]

---

## 1. 설치된 커스텀 노드 12종

| 커스텀 노드 폴더 | 핵심 역할 | AI 드라마 모듈 사용 |
| :--- | :--- | :---: |
| **`ComfyUI_IPAdapter_plus`** | 얼굴·신원 고정 (`IPAdapterUnifiedLoaderFaceID`, `IPAdapterFaceID` — Plus v2) | ✅ Pass 1 |
| **`comfyui_controlnet_aux`** | 배경 구조·윤곽선·포즈 보조 전처리 (`ControlNet Union ProMax` 연동) | ✅ Pass 1 |
| **`ComfyUI-Impact-Pack`** | 얼굴/손 자동 검출 후 피부·눈동자 복원 (`FaceDetailer`, `SAMLoader`) | ✅ Pass 2 |
| **`ComfyUI-Impact-Subpack`** | `UltralyticsDetectorProvider` (`face_yolov8m.pt`, `hand_yolov8s.pt`) | ✅ Pass 2 |
| **`ComfyUI-LivePortraitKJ`** | 스틸 이미지 얼굴 표정·눈깜빡임·입모양 미세 모션 | ✅ Pass 3 (얼굴) |
| **`ComfyUI-WanVideoWrapper`** | **`Wan 2.2 TI2V 5B`** 로컬 실사 영상(I2V) 생성 (`BlockSwap` 등 10종) | ✅ Pass 3 (액션) |
| **`ComfyUI-GGUF`** | 양자화 GGUF 모델(`Q4_K_M` 등) 로더 — 8GB VRAM 절약 | ✅ Pass 3 (액션) |
| **`ComfyUI-VideoHelperSuite`** | 영상 입출력 (`VHS_LoadVideoPath`, `VHS_VideoCombine` MP4 저장) | ✅ Pass 3 공통 |
| **`ComfyUI-KJNodes`** | 이미지 리사이즈·마스크·파이프라인 보조 유틸 노드 | ⚪ 보조 설치됨 |
| **`ComfyUI-See-through`** | 투명 배경/레이어 분리 (캐릭터·배경 분리 합성용) | ⚪ 대기/선택 |
| **`ComfyUI-Manager`** | 웹 UI 안에서 노드 설치·업데이트·상태 관리 | 🛠️ 관리용 |
| **`sd-webui-prompt-postprocessor`** | 프롬프트 문법 호환/후처리 보조 | ⚪ 대기/선택 |

> [!NOTE]
> `CheckpointLoaderSimple`, `KSampler`, `VAEDecode`, `Canny`, `SetUnionControlNetType`, `ControlNetApplyAdvanced`, `SaveImage` 등은 **ComfyUI 기본(코어) 내장 노드**입니다.

### ComfyUI `v0.3.14` 호환 패치 기록 (`ComfyUI-WanVideoWrapper`)
코어 업그레이드 없이 기존 노드(`IPAdapter`, `Impact`, `LivePortrait`) 안정성을 유지하기 위해 아래 3개 파일에만 최소 폴백 패치를 적용함:
- `custom_nodes/ComfyUI-WanVideoWrapper/wanvideo/modules/model.py` (`apply_rope1` 폴백 구현)
- `custom_nodes/ComfyUI-WanVideoWrapper/latent_preview.py` (`Wan21/Wan22` 스텁 폴백)
- `custom_nodes/ComfyUI-WanVideoWrapper/nodes_model_loading.py` (`Wan21/Wan22` 스텁 폴백)

---

## 2. AI 드라마 파이프라인 노드 흐름 (`drama/image_worker.py`)

```mermaid
flowchart LR
    subgraph P1["Pass 1 · 스틸 생성 (Triad)"]
        A["CheckpointLoaderSimple\n(Juggernaut-XL v9)"] --> B["IPAdapterFaceID\n(Plus v2 · 거리별 강도 감쇠)"]
        B --> C["ControlNetApplyAdvanced\n(Union ProMax + Canny)"]
        C --> D["KSampler → VAEDecode"]
    end
    subgraph P2["Pass 2 · 얼굴 마감"]
        D --> E["FaceDetailer\n(face_yolov8m + SAM CPU)"]
    end
    subgraph P3["Pass 3 · 모션 (MP4)"]
        E --> F["LivePortraitKJ\n(대화·표정 모션)"]
        E --> G["Wan 2.2 TI2V 5B Q4_K_M\n(BlockSwap=14 · 액션 물리 I2V)"]
        F --> H["VHS_VideoCombine"]
        G --> H
    end
```

### 8GB VRAM 안전 가드레일 (실측 검증)
- `SAMLoader`: `device_mode="CPU"` 고정 (`AUTO` 시 FaceDetailer OOM 방지)
- `Wan 2.2 TI2V 5B Q4_K_M` (`3.20 GB`) + `Wan2_2_VAE_bf16` (`1.31 GB`) + `umt5-xxl-enc-fp8_e4m3fn` (`6.27 GB`):
  - `WanVideoBlockSwap(blocks_to_swap=14)` + `uMT5 device="cpu"` + `attention_mode="sdpa"`
  - 단계 전환 시 `/free` VRAM 비우기, 종료 시 프로세스 트리 종료로 VRAM 즉시 반환
- `IP-Adapter FaceID`: `wide(0.36 / end 0.42)` · `medium/over_shoulder(0.48 / end 0.54)` · `closeup(0.72 / end 0.75)` 자동 감쇠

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

### A. 노바 AI 드라마 파이프라인 (API 포맷 · 4종)
> *열기 팁*: `Settings → Enable Dev mode Options`를 켜면 정확한 파라미터 그대로 열립니다.

| 파일명 | 노드 수 | 설명 |
| :--- | :---: | :--- |
| `NovaDrama_01_Triad_Pass1_API.json` | `15` | Juggernaut-XL v9 + FaceID Plus v2 + ControlNet Union Canny |
| `NovaDrama_02_FaceDetailer_Pass2_API.json` | `8` | `face_yolov8m.pt` + `SAM (CPU)` + `FaceDetailer (denoise 0.22)` |
| `NovaDrama_03_LivePortrait_API.json` | `8` | `LivePortraitKJ` 발화·표정 모션 (`lip_zero=False`, `d5.mp4`) |
| `NovaDrama_04_Wan22_5B_I2V_API.json` | `12` | `Wan 2.2 TI2V 5B Q4_K_M` + `BlockSwap(14)` + `uMT5 CPU` |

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

## 6. 현재 상태 메모 (2026-12-25)
- `ref_01_remake` (`4:3` 18컷, `60.36초`, Wan 2.2 물리 모션 5컷 + LivePortrait 10컷)까지 실전 검증 완료
- **영상 퀄리티는 보류 상태** (추후 재개 시 `cut_08` 원거리 3인 얼굴 뭉개짐 개선·`cut_07` 상단 크롭 여유 확보 등 진행)
