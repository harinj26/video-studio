# video-studio

An AI-powered cinematic video generation project for Claude Code. Uses Google's **Veo 3.1** model via the Gemini API to generate high-quality realistic videos from structured scene descriptions — directly from your terminal, driven by Claude.

---

## Overview

`video-studio` is a Claude Code project that gives Claude the ability to think like a cinematographer. You describe a scene — the camera, characters, lighting, audio, effects — and Claude translates that into a structured prompt, submits it to Veo 3.1, and saves the rendered `.mp4` to your workspace.

This project is the home base for experimenting with AI video generation: testing prompts, iterating on cinematic styles, building a library of scene templates, and pushing the limits of what Veo 3.1 can produce.

---

## How It Works

```
You describe a scene
        ↓
Claude structures it as a JSON prompt
        ↓
generate.py submits to Veo 3.1 (Gemini API)
        ↓
Long-running operation is polled until complete
        ↓
.mp4 downloaded to ~/video-generation-workspace/
```

The entire pipeline is driven by a Claude Code **skill** (`video-generation`) installed globally at `~/.claude/skills/video-generation/`. Claude reads the skill definition and knows exactly how to construct prompts, call the script, and handle output — no manual steps required.

---

## Project Structure

```
video-studio/
├── CLAUDE.md           # Project instructions for Claude
└── README.md           # This file

~/.claude/skills/video-generation/
├── SKILL.md            # Skill definition, workflow, examples
└── scripts/
    └── generate.py     # Python script — Veo 3.1 via Gemini API

~/video-generation-workspace/
├── *.json              # Scene prompt files (auto-created by Claude)
└── *.mp4               # Generated video outputs
```

---

## Setup

### 1. Get a Gemini API Key

Go to [Google AI Studio](https://aistudio.google.com/app/apikey) and create a key with access to the Veo API (requires Gemini API access with video generation enabled).

### 2. Export the Key

Add to your `~/.zshrc`:

```zsh
export GEMINI_API_KEY="your-key-here"
```

Then reload:

```zsh
source ~/.zshrc
```

### 3. Install Python Dependency

```bash
pip3 install requests
```

---

## Usage

Open this project in Claude Code and simply describe what you want:

```
Generate a slow-motion macro shot of a rose blooming at sunrise,
with morning mist, golden hour light, and soft ambient birdsong.
```

Claude will:
1. Build a structured JSON scene file in `~/video-generation-workspace/`
2. Run the generation script with the right parameters
3. Poll until complete and report the output path

You can also specify technical details:

```
Generate a noir street scene, 1940s Chicago, rain, handheld camera,
low angle, neon reflections, jazz audio. Aspect ratio 16:9.
```

---

## The Skill: `video-generation`

The skill lives at `~/.claude/skills/video-generation/` and is available globally across all Claude Code projects.

### Skill Capabilities

| Feature | Detail |
|---|---|
| **Model** | Google Veo 3.1 (`veo-3.1-generate-preview`) |
| **Input** | Structured JSON with scene, camera, audio, dialogue |
| **Reference images** | Optional — used as a guided first/last frame |
| **Aspect ratios** | `16:9` (default), `9:16`, `1:1` |
| **Output** | `.mp4` video file |
| **Auth** | `GEMINI_API_KEY` env var |

### JSON Prompt Schema

Claude generates prompts in this structure:

```json
{
  "title": "Scene title",
  "background": {
    "description": "Full visual description of the environment",
    "era": "Time period or 'timeless'",
    "location": "Physical setting"
  },
  "characters": ["Character names"],
  "camera": {
    "type": "Shot type (Close-up / Wide / Medium / Macro / etc.)",
    "movement": "Static / Pan / Dolly / Orbit / Handheld",
    "angle": "Eye-level / Low / High / Bird's eye / Dutch",
    "focus": "Depth of field and focus notes"
  },
  "visual_effects": [
    "Volumetric lighting",
    "Chromatic aberration",
    "Particle systems",
    "etc."
  ],
  "dialogue": [
    { "character": "Name", "text": "Spoken line" }
  ],
  "audio": [
    { "type": "Sound description", "volume": 0.7 }
  ]
}
```

### Script Parameters

```bash
python3 ~/.claude/skills/video-generation/scripts/generate.py \
  --prompt-file  /absolute/path/to/prompt.json   # required
  --output-file  /absolute/path/to/output.mp4    # required
  --reference-images /path/to/img1.jpg           # optional, space-separated
  --aspect-ratio 16:9                            # optional, default: 16:9
```

---

## Example Prompts

### Cinematic Nature
```
Time-lapse of an ice crystal forming in extreme macro,
set against a cosmic nebula. 360-degree orbital camera.
Volumetric lighting, chromatic aberration, particle dust.
Deep resonant audio — crystalline tones and space drone.
```

### Dramatic Character Scene
```
A samurai standing at the edge of a cliff at dawn,
fog rolling through a Japanese mountain valley below.
Wind moves through his robes. Slow push in.
No dialogue. Shakuhachi flute, distant thunder.
```

### Abstract / Experimental
```
Liquid mercury morphing into geometric shapes —
sphere to cube to impossible non-Euclidean forms.
Shot in extreme close-up, black void background.
Industrial rhythm audio, metallic texture sounds.
```

### Dialogue Scene
```
Two astronauts on the lunar surface facing Earth.
One turns to the other: "Do you think anyone's looking back?"
Wide establishing shot, slow zoom out to show the full Earth rise.
Silence except for suit radio static and ambient cosmic hum.
```

---

## Advanced Tips

**Use reference images for consistency**
If you have a character or environment image, pass it as `--reference-images`. Veo uses it as a guided frame, dramatically improving consistency with your vision.

**Layer the audio carefully**
Veo 3.1 respects audio descriptions. Be specific — name the instrument, describe the acoustic environment, set relative volumes. A "sub-bass drone at 0.3 volume under crystalline chimes at 0.6" reads differently than just "ambient music."

**Camera movement is a first-class input**
Terms like "slow dolly in," "handheld with subtle shake," "360-degree orbital," and "rack focus from foreground to background" are understood and reflected in the output.

**Visual effects keywords that work well**
- `volumetric lighting` / `god rays`
- `chromatic aberration`
- `subsurface scattering`
- `particle system` / `floating dust`
- `lens flare`
- `bokeh` / `shallow depth of field`
- `slow motion` / `time-lapse`
- `macro` / `extreme macro`

---

## Comparison: Veo 3.1 vs Remotion

| | **Veo 3.1 (this project)** | **Remotion (motion-graphics)** |
|---|---|---|
| Type | AI video generation | Programmatic animation |
| Input | Natural language / JSON | React component code |
| Output | Photorealistic video | Code-driven motion graphics |
| Control | Low — model interprets | High — pixel-precise |
| Best for | Cinematic scenes, characters, nature | Data viz, branded animations, UI demos |
| Iteration | Regenerate with adjusted prompt | Edit code directly |

Use this project when you want **realism and cinematic quality**. Use `motion-graphics` when you want **precision and repeatability**.

---

## Workspace

All generated files land in `~/video-generation-workspace/`:

```
~/video-generation-workspace/
├── ice-crystal-nebula.json     # Prompt file
├── ice-crystal-nebula.mp4      # Generated video
├── noir-rain-nyc.json
├── noir-rain-nyc.mp4
└── ...
```

---

## Requirements

| Requirement | Detail |
|---|---|
| `GEMINI_API_KEY` | Google AI API key with Veo access |
| Python 3 | `python3` available in PATH |
| `requests` | `pip3 install requests` |
| Claude Code | With `video-generation` skill installed |
