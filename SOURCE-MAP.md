# 22B Studio MVP Source Map

> Fixed principle: **22B Studio MVP = n8n-first, Ghibli-only, execution via MediaForge/ComfyUI, planning informed by Shorts-engine, publish/alert assets reused from blog-writer, and `22b-core` is out of scope for MVP.**

## Boundary

- Do not build a standalone program.
- Do not create a CLI.
- Do not create a `src/` directory.
- 22B Studio MVP ships as `n8n workflow JSON + ComfyUI workflow JSON + prompt templates + quality references + documentation`.

## External Asset Roles

| Source Repo | Role | Reuse Method | Copy Prohibited |
|-----------|------|------------|-----------|
| `sinmb79/Shorts-engine` | Planning reference (platform specs, motion planning, cost routing logic) | Reference only. Do not copy code. Re-express only the required logic inside n8n Function nodes as JavaScript. | Do not copy the full `src/` tree. |
| `sinmb79/mediaforge` | Execution backend for local generation, editing, audio, and pipeline operations | Call from n8n via HTTP or CLI. Do not modify its code for MVP. | Do not copy `.env` or any auth-related files. |
| `sinmb79/blog-writer` | Publish and alert assets such as Telegram bot flows, Blogger API integration, and scheduling patterns | Reuse through existing bots invoked from n8n via CLI. Do not modify its code for MVP. | Do not copy `.env`, `token.json`, or any secrets. |
| `ComfyUI (localhost:8188)` | Image and image-to-video generation engine | Call directly from n8n using HTTP Request nodes against the local API. | Not applicable. |

## MVP Scope

### IN

- n8n workflows
- ComfyUI workflows
- Ghibli prompt templates
- Gold Standard reference images
- Documentation for setup and operation

### OUT

- `22b-core` shared package
- Taste or onboarding systems
- Interstellar style
- Standalone CLI
- Web dashboard

## Reuse Rules

- Prefer orchestration over code migration.
- If behavior already exists in `mediaforge` or `blog-writer`, call it instead of porting it.
- If planning logic exists in `Shorts-engine`, translate only the minimum required rule into an n8n Function node.
- Keep sensitive material outside this repository. Read from secure locations when needed.

## Security Notes

- Never commit `.env`, OAuth tokens, API keys, or private notes.
- Treat `blog-writer-blog/.env` and `blog-writer-blog/token.json` style files as non-portable local state.
- Keep this repository publishable as an open workflow/template repository.
