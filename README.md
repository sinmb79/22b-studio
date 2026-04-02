# 22B Studio

지브리 스타일 애니메이션을 시나리오 하나로 제작하는 n8n 기반 파이프라인.

## 이게 뭔가요?

시나리오를 넣으면, 지브리 스타일로:
1. 이미지 보드
2. 캐릭터 시트
3. 배경
4. 스케치
5. 풀 렌더
6. 영상
7. 업스케일
8. 완성

n8n이 전체 과정을 관리하고, ComfyUI가 그림을 그리고, 사람(당신)이 매 단계를 검수합니다.

## 필요한 것

- n8n (`localhost:5678`)
- ComfyUI (`localhost:8188`) + SDXL + 지브리 LoRA
- FFmpeg
- Real-ESRGAN
- GPU: VRAM 12GB+ 권장

## 시작하기

- [docs/getting-started-ko.md](docs/getting-started-ko.md)
- [SOURCE-MAP.md](SOURCE-MAP.md)
- [docs/getting-started-en.md](docs/getting-started-en.md)

## 이 레포에 들어있는 것

- `n8n-workflows/` — n8n 워크플로우 JSON
- `comfyui-workflows/` — ComfyUI 워크플로우 JSON
- `prompts/ghibli/` — 지브리 프롬프트 템플릿
- `quality/` — Gold Standard와 테스트 결과 기록용 디렉토리
- `docs/` — 설치 및 운영 문서

## 라이선스

MIT

## 22B Labs

[the4thpath.com](https://the4thpath.com) — "감독이 영화를 만든다, 카메라가 아니라."
