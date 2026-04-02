# 22B Studio Getting Started

## Overview

22B Studio MVP is not a standalone application. This repository contains n8n workflow JSON, ComfyUI workflow JSON, prompt templates, reference asset placeholders, and setup docs for the Ghibli-only pipeline.

## Requirements

- n8n running at `http://localhost:5678`
- ComfyUI running at `http://localhost:8188`
- SDXL model plus a Ghibli LoRA
- FFmpeg
- Real-ESRGAN
- A working local MediaForge installation
- Access to existing blog-writer assets for publish and alert flows

## Basic Setup

1. Start n8n and ComfyUI.
2. Import the JSON files from `n8n-workflows/` into n8n.
3. Use the files in `comfyui-workflows/` as starter workflow placeholders in ComfyUI.
4. Tune the templates in `prompts/ghibli/` for your local model stack.
5. Populate `quality/gold-standard/ghibli/` with reference assets.
6. Wire the n8n workflows to local ComfyUI, MediaForge, and blog-writer endpoints or CLI entry points.

## Review Rules

- Every major stage requires human review.
- Lock composition during the sketch stage before full render.
- Retry full render and video generation per scene, not for the whole run.
- If local quality is insufficient, export prompts for external manual fallback.

## References

- [SOURCE-MAP.md](../SOURCE-MAP.md)
- [ghibli-pipeline.md](ghibli-pipeline.md)
- [n8n-setup.md](n8n-setup.md)
