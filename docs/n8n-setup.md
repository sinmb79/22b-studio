# 22B Studio n8n Setup

## Ownership model

22B Studio owns the workflow JSON files in this repository.

- Workflow source: `n8n-workflows/`
- Local runtime scripts: `n8n/`
- Runtime data: `n8n/.n8n/` and `n8n/.cache/`

## Preferred runtime: Docker

Start Docker n8n:

```powershell
powershell -ExecutionPolicy Bypass -File .\n8n\start-docker-n8n.ps1
```

Stop Docker n8n:

```powershell
powershell -ExecutionPolicy Bypass -File .\n8n\stop-docker-n8n.ps1
```

Import workflows into Docker n8n:

```powershell
powershell -ExecutionPolicy Bypass -File .\n8n\import-docker-workflows.ps1
```

Local endpoint:

- n8n: `http://127.0.0.1:5678`

Container-to-host endpoints:

- OpenClaw health: `http://host.docker.internal:4318/health`
- ComfyUI: `http://host.docker.internal:8188`
- MediaForge dashboard: `http://host.docker.internal:3000`

## Legacy host-run option

If Docker is unavailable, you can still use the Windows-host setup:

```powershell
powershell -ExecutionPolicy Bypass -File .\n8n\setup-22b-studio.ps1
```

## OpenClaw connection

`n8n-workflows/openclaw-monitor.json` can poll OpenClaw from Docker by using `OPENCLAW_HEALTH_URL`.

However, Docker n8n cannot directly execute host PowerShell restart scripts from `Execute Command`.
For Docker mode, keep OpenClaw monitoring for health visibility first, and move restart behavior to an HTTP bridge later.

## Narrative payload handoff

`n8n-workflows/22b-studio-ghibli.json` now assumes an upstream `narrative_payload` from Shorts-engine.

Expected payload fields:

- `studio_id`
- `scene_archetype`
- `philosophy_note`
- `emotional_texture`
- `narrative_checks`
- `key_prop`
- `key_silence_sec`
- `beats`

For local manual testing, the workflow still provides a Ghibli default payload when no upstream input exists.

## Environment variables

Use `n8n/.env.example` as the host-run reference on this machine.

Important values:

- `COMFYUI_URL`
- `OPENCLAW_HEALTH_URL`
- `MEDIAFORGE_PATH`
- `MEDIAFORGE_DASHBOARD_URL`
- `OPENCLAW_START_COMMAND`
