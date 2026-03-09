# video-studio

AI-powered cinematic video generation project using Google Veo 3.1 via the Gemini API.

## Skills

Uses the global `video-generation` skill at `~/.claude/skills/video-generation/`.

## Workflow

1. Describe a scene or cinematic concept
2. Claude generates a structured JSON prompt
3. Script calls Veo 3.1 and polls for completion
4. Output saved to `~/video-generation-workspace/`

## Requirements

- `GEMINI_API_KEY` env var set
- Python with `requests` installed (`pip install requests`)

## Output

Videos are saved to `~/video-generation-workspace/*.mp4`
