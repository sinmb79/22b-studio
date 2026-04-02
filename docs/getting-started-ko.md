# 22B Studio 시작 가이드

## 개요

22B Studio MVP는 별도 앱이 아니라, n8n이 전체 흐름을 관리하고 ComfyUI와 MediaForge, blog-writer 자산을 호출하는 워크플로우 레포입니다.

## 준비물

- n8n 실행 환경 (`http://localhost:5678`)
- ComfyUI 실행 환경 (`http://localhost:8188`)
- SDXL 모델과 Ghibli LoRA
- FFmpeg
- Real-ESRGAN
- MediaForge 설치 및 동작 확인
- blog-writer 자산 접근 가능 환경

## 기본 순서

1. n8n과 ComfyUI를 실행합니다.
2. 이 레포의 `n8n-workflows/` JSON을 n8n에 import 합니다.
3. `comfyui-workflows/` JSON을 ComfyUI 워크플로우 초안으로 사용합니다.
4. `prompts/ghibli/` 템플릿을 프로젝트 환경에 맞게 보정합니다.
5. `quality/gold-standard/ghibli/`에 기준 이미지를 채웁니다.
6. n8n 워크플로우에서 ComfyUI API 주소와 MediaForge/blog-writer 호출 경로를 연결합니다.

## 검수 원칙

- 모든 주요 단계는 사람 검수를 거칩니다.
- 스케치에서 구도를 먼저 확정합니다.
- 풀 렌더와 영상은 개별 장면 단위로 재시도합니다.
- 퀄이 부족하면 외부 생성 도구용 프롬프트만 추출해 수동 보완합니다.

## 참고 문서

- [SOURCE-MAP.md](../SOURCE-MAP.md)
- [ghibli-pipeline.md](ghibli-pipeline.md)
- [n8n-setup.md](n8n-setup.md)
