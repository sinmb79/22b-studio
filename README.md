# 22B Studio

Ghibli-style animation pipeline managed by n8n from a single scenario.

## What Is This?

When you provide a scenario, the pipeline produces Ghibli-style outputs in this order:
1. Mood board
2. Character sheet
3. Background concepts
4. Sketch storyboard
5. Full renders
6. Video clips
7. Upscale and final assembly

n8n manages the full flow, ComfyUI generates the visuals, and a human reviewer approves each stage before moving on.

## Principles

- `22B Studio MVP = n8n-first, Ghibli-only`
- No standalone program
- No CLI
- No `src/` directory
- Deliverables are workflow JSON, prompt templates, reference assets, and docs

## Required Components

- n8n (`http://localhost:5678`)
- ComfyUI (`http://localhost:8188`) with SDXL and a Ghibli LoRA
- FFmpeg
- Real-ESRGAN
- GPU with 12GB+ VRAM recommended

## Getting Started

- Korean guide: [docs/getting-started-ko.md](docs/getting-started-ko.md)
- English guide: [docs/getting-started-en.md](docs/getting-started-en.md)
- Reuse map: [SOURCE-MAP.md](SOURCE-MAP.md)

## Repository Layout

- `n8n-workflows/` for orchestration workflows
- `comfyui-workflows/` for image and video generation graphs
- `prompts/ghibli/` for prompt templates
- `quality/` for gold-standard references and prompt test results
- `docs/` for setup and pipeline documentation

## License

MIT

## 22B Labs

[the4thpath.com](https://the4thpath.com) — "감독이 영화를 만든다, 카메라가 아니라."
