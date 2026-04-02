# 22B Studio Ghibli Pipeline

## Fixed MVP Shape

- n8n-first orchestration
- Ghibli-only style
- Human review at every major checkpoint
- MediaForge and ComfyUI as execution backends
- Shorts-engine owns the narrative payload and 22b-studio consumes it

## Narrative Payload Contract

The Ghibli workflow accepts a `narrative_payload` object with these fields:

- `studio_id`
- `scene_archetype`
- `philosophy_note`
- `emotional_texture`
- `narrative_checks`
- `key_prop`
- `key_silence_sec`
- `beats`

22b-studio does not decide the story philosophy on its own. It translates this payload into stage-specific prompt hints, review context, and final handoff metadata.

## Ten Steps

1. Scenario input
   The upstream source of truth is the Shorts-engine narrative payload.
2. Mood board generation and review
3. Character sheet generation and review
4. Background concept generation and review
5. Sketch storyboard generation and review
6. Full render generation and review
7. Image-to-video conversion and review
8. Audio direction and optional narration
9. Upscale and final assembly
10. Final review

## Review Gate Intent

- Mood board validates atmosphere.
- Mood board also validates whether the scene archetype and philosophy note feel right visually.
- Character sheet validates identity consistency.
- Background validates environment and color direction.
- Sketch validates layout, shot design, and emotional readability.
- Full render validates final still quality.
- Video validates motion naturalness and continuity.

## Fallback Strategy

- Retry individual scenes instead of full reruns.
- Adjust prompt parameters before changing the workflow.
- Export prompts for external manual generation if local quality is not enough.
