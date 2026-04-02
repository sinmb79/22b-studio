# 22B Studio

지브리 스타일 애니메이션을 시나리오 하나로 제작하는 n8n 기반 파이프라인입니다.  
22B Studio is an n8n-first pipeline for turning a single scenario into a Ghibli-style animation workflow.

## 이게 뭔가요? / What Is This?

이 레포는 새 프로그램을 만드는 프로젝트가 아닙니다.  
n8n이 전체 제작 흐름을 관리하고, ComfyUI가 이미지를 만들고, MediaForge와 FFmpeg 계열 도구가 후반 작업을 맡는 운영형 템플릿 레포입니다.  
This is not a standalone app.  
It is an operations-ready template repo where n8n orchestrates the pipeline, ComfyUI generates visuals, and MediaForge plus FFmpeg-style tools handle finishing work.

쉽게 말해, 시나리오를 넣으면 아래 흐름으로 작업을 진행합니다.  
In simple terms, you start with a scenario and move through this flow:

1. 이미지 보드 / Mood board
2. 캐릭터 시트 / Character sheet
3. 배경 컨셉 / Background concepts
4. 스케치 콘티 / Sketch storyboard
5. 풀 렌더 / Full render
6. 영상 클립 / Video clips
7. 업스케일 및 마감 / Upscale and finishing

n8n이 전체 과정을 연결하고, 사람은 매 단계에서 검수합니다.  
n8n connects the full process, while a human reviewer stays in the loop at every major checkpoint.

## 왜 이 시스템이 좋은가요? / Why This System Works

보통 이런 프로젝트는 새 앱부터 만들다가 시간이 많이 새어 나갑니다.  
22B Studio는 그 반대로, 이미 검증된 도구를 묶어서 바로 제작 흐름을 만들 수 있게 설계했습니다.  
Many teams lose time by building a brand-new app first.  
22B Studio takes the opposite approach: it reuses proven tools so you can stand up a production flow faster.

이 방식의 장점은 분명합니다.  
The advantages are straightforward:

- 새 프로그램을 유지보수할 필요가 없습니다.  
  No new application to maintain.
- 스케치 단계에서 먼저 싸게 실패하고, 풀 렌더는 필요한 장면만 집중해서 돌릴 수 있습니다.  
  You fail cheaply at the sketch stage and spend full-render cost only where it matters.
- 사람이 빠지지 않기 때문에 결과물을 통제하기 쉽습니다.  
  Human review stays in the loop, so quality stays controllable.
- n8n, ComfyUI, MediaForge, blog-writer 같은 기존 자산을 다시 활용할 수 있습니다.  
  Existing assets like n8n, ComfyUI, MediaForge, and blog-writer can be reused instead of rebuilt.

## 누구에게 맞나요? / Who Is It For?

이 레포는 다음과 같은 분들께 특히 잘 맞습니다.  
This repo is especially useful for:

- 지브리풍 영상 제작 파이프라인을 빠르게 실험하고 싶은 1인 크리에이터  
  solo creators who want to prototype a Ghibli-style production pipeline quickly
- AI 이미지 생성과 워크플로우 자동화를 같이 운영하려는 작은 팀  
  small teams combining image generation with workflow automation
- “좋은 툴은 많은데, 연결이 안 돼서 답답하다”는 운영형 사용자  
  operators who already have good tools, but need them to work together cleanly

## 필요한 것 / What You Need

- n8n (`localhost:5678`)
- ComfyUI (`localhost:8188`) + SDXL + 지브리 LoRA
- FFmpeg
- Real-ESRGAN
- GPU: VRAM 12GB+ 권장 / Recommended GPU memory: 12GB+ VRAM

## 시작하기 / Start Here

- 한국어 설치 가이드 / Korean guide: [docs/getting-started-ko.md](docs/getting-started-ko.md)
- 영문 설치 가이드 / English guide: [docs/getting-started-en.md](docs/getting-started-en.md)
- 자산 재사용 기준 / Source reuse map: [SOURCE-MAP.md](SOURCE-MAP.md)

## 이 레포에 들어있는 것 / What This Repo Includes

- `n8n-workflows/` — n8n 워크플로우 JSON / n8n workflow JSON files
- `comfyui-workflows/` — ComfyUI 워크플로우 JSON / ComfyUI workflow JSON files
- `prompts/ghibli/` — 지브리 프롬프트 템플릿 / Ghibli prompt templates
- `quality/` — Gold Standard와 테스트 결과 기록용 디렉토리 / quality references and test result placeholders
- `docs/` — 설치 및 운영 문서 / setup and operating documents

## 라이선스 / License

MIT

## 22B Labs

[the4thpath.com](https://the4thpath.com) — "감독이 영화를 만든다, 카메라가 아니라."  
[the4thpath.com](https://the4thpath.com) — "The director makes the film, not the camera."
