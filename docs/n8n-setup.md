# n8n and ComfyUI Setup Notes

## Local Endpoints

- n8n: `http://localhost:5678`
- ComfyUI: `http://localhost:8188`

## Integration Model

n8n is the control plane.

- Use HTTP Request nodes for ComfyUI prompt submission.
- Use Function nodes for scenario parsing, prompt assembly, and retry logic.
- Use Execute Command nodes for FFmpeg, Real-ESRGAN, MediaForge CLI, and blog-writer CLI integration.
- Use Wait nodes for review checkpoints.

## Expected File Roles

- `n8n-workflows/22b-studio-ghibli.json`: main orchestration flow
- `n8n-workflows/blog-writer.json`: publish and alert reuse flow
- `n8n-workflows/trend-radar.json`: trend collection support flow
- `comfyui-workflows/*.json`: generation graph placeholders
- `prompts/ghibli/*.json`: prompt templates referenced by n8n Function nodes

## ComfyUI API Pattern

Typical n8n HTTP Request target:

```json
{
  "method": "POST",
  "url": "http://localhost:8188/prompt"
}
```

The request body should load a stored ComfyUI workflow template, replace prompt text and generation parameters, and submit the resulting graph.

## Review Gate Pattern

Each major stage should:

1. Generate output
2. Save result metadata
3. Pause on a Wait node
4. Continue on approval or branch into a retry loop
