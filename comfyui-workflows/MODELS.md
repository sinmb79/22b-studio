# 필요한 모델 목록

## Base Model
- animagineXL v3.1 또는 SDXL 1.0
  → `ComfyUI/models/checkpoints/` 에 배치

## LoRA
- Studio Ghibli Style LoRA for SDXL
  → https://civitai.com/models/137562/studioghibliredmond-studio-ghibli-lora-for-sd-xl
  → `ComfyUI/models/loras/` 에 배치
  → 파일명: `ghibli-style.safetensors`

## IP-Adapter (캐릭터 일관성용)
- IP-Adapter SDXL
  → https://huggingface.co/h94/IP-Adapter
  → `ComfyUI/models/ipadapter/` 에 배치

## ControlNet (스케치→풀렌더 가이드용, 선택)
- ControlNet Canny SDXL
  → `ComfyUI/models/controlnet/` 에 배치

## Upscaler
- Real-ESRGAN x4plus-anime
  → `ComfyUI/models/upscale_models/` 에 배치

## Video (영상 변환용)
- AnimateDiff SDXL 또는 Wan 2.2
  → 별도 설치 필요, 추후 문서화
