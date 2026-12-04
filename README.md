# OmniFrame

[![CI](https://github.com/vertovhq/omniframe/actions/workflows/ci.yml/badge.svg)](https://github.com/vertovhq/omniframe/actions/workflows/ci.yml)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](pyproject.toml)
[![Kiroween 2026: Frankenstein](https://img.shields.io/badge/Kiroween%202026-Frankenstein-D9F21D?labelColor=0B0C10)](https://kiroween.devpost.com/rules)

An MCP video studio for vertical and widescreen video (TikTok, YouTube Shorts, YouTube). The AI model in your
client directs the edit. OmniFrame gives it eyes, ears and hands: it watches and listens to footage,
makes voiceovers, renders, checks technical quality and packages the upload.

Made by VertovHQ. Built with Kiro for **Kiroween 2026 (Frankenstein category)**. Repository: https://github.com/vertovhq/omniframe · Русская версия: [README.ru.md](README.ru.md).

![OmniFrame — the eyes, ears and hands of your AI video editor](docs/hero.jpg)

## Category: Frankenstein — six open parts stitched into one body

The Kiroween rules ask for a project that will *"stitch together a chimera of technologies into one
app"* (https://kiroween.devpost.com/rules). OmniFrame turns a text/vision chat model into a full video
production studio by fusing six disparate open technologies behind one local MCP server:

- **Brain (your IDE's model):** makes every creative decision through MCP (`Kiro`, `Cursor`, `VS Code`, `Antigravity`, `Claude Code`).
- **Eyes (`FFmpeg` + `Pillow`):** shot detection, contact sheets and exact frame crops returned directly as images to the model (`watch_video`, `get_frames`).
- **Ears (`faster-whisper` + `NumPy` DSP):** word-level transcripts, beat grids and onset sound events (`watch_video`, `calculate_beat_grid`).
- **Voice & Sound (`ElevenLabs`, `edge-tts`, `Gemini TTS`, `Freesound` + Python synthesis):** word-timed voiceovers mastered to -14 LUFS, synthesized SFX (`whoosh`, `pop`, `hit`) and CC0 music/SFX search.
- **Hands (`React` + `Remotion` + `Node.js` + `FFmpeg`):** frame-exact kinetic graphics, live-compiled custom TSX components, footage cutting, two-pass `loudnorm` + true-peak limiter, deterministic technical QA and upload packaging.

![OmniFrame Frankenstein architecture: six open parts stitched into one body](docs/frankenstein-architecture.jpg)

### Real output — one prompt in Kiro (and the demo itself was cut by OmniFrame)

In a single Kiro session, one prompt produced a finished 15-second 1080×1920 video with custom hand-drawn React/Remotion scenes, word-timed captions, voiceover, per-cut SFX, technical QA and export package. The Kiroween submission demo video itself was also directed and rendered with OmniFrame.

![One prompt in Kiro, finished 1080x1920 video out](docs/demo-result.jpg)

## How it was built with Kiro

OmniFrame v2 was built spec-first inside Kiro using its full customization stack:

- **Spec-driven development:** [`.kiro/specs/omniframe/`](.kiro/specs/omniframe/requirements.md) holds the full [`requirements.md`](.kiro/specs/omniframe/requirements.md), [`design.md`](.kiro/specs/omniframe/design.md) and [`tasks.md`](.kiro/specs/omniframe/tasks.md). Each task names the design sections, files to touch and verification steps.
- **Steering docs:** [`.kiro/steering/product.md`](.kiro/steering/product.md), [`tech.md`](.kiro/steering/tech.md) and [`engine.md`](.kiro/steering/engine.md) enforce product principles (no creative gates), MCP tool conventions (`tool_result` images, detached background jobs) and deterministic Remotion rendering.
- **Agent hooks:** [`.kiro/hooks/engine-typecheck-on-save.json`](.kiro/hooks/engine-typecheck-on-save.json) typechecks the Remotion TypeScript engine on every save; [`.kiro/hooks/tests-after-task.json`](.kiro/hooks/tests-after-task.json) runs the Python test suite whenever a spec task completes.
- **MCP & Kiro Power:** [`.kiro/settings/mcp.json`](.kiro/settings/mcp.json) wires OmniFrame directly into Kiro, and [`kiro-power/`](kiro-power/README.md) packages the MCP server plus working guide as an installable Kiro Power.
- **Factual build log:** [`docs/BUILD_LOG.md`](docs/BUILD_LOG.md) records every task, model used, bugs caught and verified test runs (500+ automated tests passing across Python 3.11–3.14, TypeScript typecheck and Linux E2E scenarios in CI).

## What OmniFrame does

The model makes every creative decision. OmniFrame never scores or grades a story, a style or
originality. It returns material the model can perceive (pictures, timecodes, transcripts, sound
events) and runs deterministic checks for technical faults only: size, frame rate, loudness,
peaks, black gaps and audio length.

OmniFrame covers three scenarios:

1. **Reference to new video.** Give it a reference clip. The model watches it and makes a
   continuation, an analog, or your own idea in the same style.
2. **Your footage to edited video.** Cut stumbles, repeats and long pauses from your recording.
   Add captions, zooms, graphics, sound effects and music.
3. **Idea to video from scratch.** Kinetic graphics from a JSON plan.

Every scenario ends with the same output: a 9:16 and/or 16:9 file ready to upload, a cover image,
and a `post.md` with title, description and hashtags. Publishing stays manual. OmniFrame calls no
platform APIs.

## What sets it apart

OmniFrame is an MCP server, so any MCP client can drive it, Kiro included. It starts from a reference
video and makes a continuation of it. It also edits your own recording, then checks the result (frame
size, loudness, true peak, black gaps, audio length) and exports the upload package. Its sound effects
are synthesized in code (whoosh, pop, hit) and can be mixed with CC0 sounds from Freesound. Measured in Kiro
(the chat footer "Est. Credits Used / Elapsed time"): the first 15-second 9:16 video of a series took
17 credits and 13 min on Sonnet; the next one in the series reused its own elements from the style
library and took 2.03 credits and 12 min on Haiku.

## Quickstart without keys

Without any API key you get kinetic graphics, the free edge-tts voices, video watching and framing,
QA and export.

1. Install (see [Install](#install)).
2. Run `omniframe-doctor`. It prints a table: ✓ ready, ✗ missing with the install command, ⚠ optional.
3. Connect your MCP client (see [Connect your client](#connect-your-client)) and reload its MCP servers.
4. Ask in the chat, in this order (files are in [`examples/media/`](examples/media/README.md)):
   - `Call studio_guide and follow its working order.`
   - `Read examples/media/sample-voiceover.txt and voice it with synthesize_voiceover, project demo.`
   - `Render stills of examples/plans/graphics_9x16.json in project demo at 1, 4 and 8 seconds (omit the music block, or place any mp3 at audio/music.mp3). Show me the frames.`

   Then ask for the preview, the final render, `qa_verify_video` and `export_package`. The plan
   reads `audio/voice.words.json` from the project folder, so the voice step must use the same project
   name as the render. Built-in sound effects (`whoosh.mp3`, `hit.wav`) are synthesized automatically;
   `audio/music.mp3` is optional (drop the `music` block or download a CC0 track with `search_sfx`).

   For production-quality voice, add your ElevenLabs API key to .env (ELEVENLABS_API_KEY). Without a key OmniFrame falls back to a free voice so the example still runs.

## Install

Requirements: Python 3.11+, ffmpeg on PATH, Node.js 18+ (for the Remotion engine). Windows, macOS
and Linux.

```bash
git clone https://github.com/vertovhq/omniframe.git
cd omniframe
bash install.sh     # Windows: powershell -ExecutionPolicy Bypass -File install.ps1
```

The install script creates `.venv`, installs the Python package, the edge-tts voice, the Node packages
of the engine and a `.env` copy of `.env.example`. At the end it runs `omniframe-install`, which adds OmniFrame
to every AI IDE it finds: Kiro, Cursor, Claude Code, VS Code (Copilot) and Antigravity. No JSON by hand.
It changes only the `omniframe` entry, keeps an existing one (`--update` replaces it) and writes
`<file>.omniframe-backup` before the first change. See first: `omniframe-install --dry-run`. One IDE only:
`omniframe-install --client cursor`. Step by step and other MCP clients: [INSTALL.md](INSTALL.md).

### Without cloning: uvx or Kiro Power

With [uv](https://docs.astral.sh/uv/) installed, the server runs straight from GitHub. Use this as the
MCP command:

```bash
uvx --from git+https://github.com/vertovhq/omniframe omniframe
```

On the first start the server installs the graphics engine into `~/.omniframe/engine` in the background. It
needs Node.js 18 or newer and ffmpeg on PATH. Check progress with the `doctor` tool, or with
`uvx --from git+https://github.com/vertovhq/omniframe omniframe-doctor`. Keys go in `~/.omniframe/.env`.

The [`kiro-power/`](kiro-power/README.md) folder is a Kiro power. It bundles the same server and the
working guide in one install.

## Connect your client

Kiro reads `.kiro/settings/mcp.json` in the workspace, or `~/.kiro/settings/mcp.json` for every
workspace:

```json
{
  "mcpServers": {
    "omniframe": {
      "command": ".venv/Scripts/python.exe",
      "args": ["-m", "omniframe"],
      "env": { "OMNIFRAME_OUTPUT_DIR": "./output" }
    }
  }
}
```

On macOS and Linux, use `.venv/bin/python`. In the user-level file, use the absolute path to the
venv's Python. Keep API keys in `.env`, not in this file. More variants:
[`examples/mcp-config.example.json`](examples/mcp-config.example.json).

Any other MCP client works the same way: start `python -m omniframe` from the venv, or the
`omniframe` command after install.

## Tools

| Tool | What it does | Keys |
|---|---|---|
| `studio_guide` | Working order, available tools and providers, and the user's saved preferences. Call it first in each session | none |
| `watch_video` | Shots, contact sheets, transcript words (faster-whisper, optional) and sound events of a video, as pictures and timecodes | none |
| `get_frames` | Exact frames of a video as pictures, optionally cropped | none |
| `voice_options` | Voices, models and providers available now | optional |
| `synthesize_voiceover` | Voice audio and word timings (`{w, s, e}`), mastered to -14 LUFS. Providers: edge (free), ElevenLabs, Gemini | none (edge); keys improve quality |
| `render_video` | Plan to stills, preview or final in 9:16 or 16:9: graphics, footage clips, captions, music, sound effects | none |
| `job_status` | State and result of a long job that returned a `job_id` | none |
| `qa_verify_video` | Technical checks (size, fps, loudness, true peak, black gaps, audio length) and frames to look at | none |
| `export_package` | Final folder with the videos, covers and `post.md`. Refuses when QA has a hard failure | none |
| `calculate_beat_grid` | Tempo and beat grid of a music track | none |
| `search_sfx` (with `download=[ids]`, `out_dir`) | Freesound sound effects (CC0 by default). They read public Freesound pages | none |
| `run_script` | Runs your own Python scripts from the scripts folder | none |
| `learn_and_record_memory` | Saves a lasting user preference; `studio_guide` returns it in later sessions | none |
| `doctor` | Environment check: Python, ffmpeg, Node, engine, numpy, Pillow, optional extras, keys, output folder | none |

## Plan example

A plan is a JSON description of the scenes. This one is checked by the plan model in `src/omniframe/plan.py`:

```json
{
  "version": 2,
  "format": "9:16",
  "style": "dark",
  "hud": {
    "at": 0.5, "until": 5.5,
    "rows": [
      {"label": "DUE IN", "value": "365 DAYS"},
      {"label": "WORKERS", "value": "0/100"}
    ],
    "pos": "top",
    "accent_changes": [{"at": 3.0, "row": 1, "value": "20/100"}]
  },
  "scenes": [
    {"at": 0.0, "kind": "words", "text": "stop scrolling this right now"},
    {"at": 2.5, "kind": "title", "kicker": "chapter 1", "text": "what is going on here"},
    {"at": 5.0, "kind": "counter", "value": 87, "suffix": "%", "sub": "never finish the video"},
    {"at": 6.5, "kind": "cta", "text": "grab it free", "handle": "@you"}
  ],
  "audio": {"voice": {"src": "audio/voice.mp3"}}
}
```

`hud` is a plan-level overlay, not a scene: a dark plate with monospace values that stays over all
scenes during its interval. `accent_changes` swaps a row's value and highlights it. More plans are in
[`examples/plans/`](examples/plans).

The working order for every plan: `synthesize_voiceover` when the video has a voiceover, then
`render_video` in `stills` mode (the model looks at each frame), then `preview`, then `final`, then
`qa_verify_video`, then `export_package`.

## Coming soon

Coming: cloud mode.

AI video clips through Google Flow (Veo) are coming in the next update.

## Honest notes

- **Captions come from the plan.** The engine draws them from the plan's `captions` block. OmniFrame
  writes no `.ass` files.
- **Free ElevenLabs plans** may not reach library voices through the API. `voice_options` says so
  when that happens.

## How the model works with OmniFrame

- The model calls `studio_guide` first. It returns the working order, the tools and providers
  available, and the user's saved preferences.
- Long work (renders, QA of long files) returns a `job_id`. The model polls `job_status`.
- The build used Claude Opus 5.5 for planning and audits, Claude Sonnet 5.5 for the core tasks, and
  Claude Haiku 5.5 for smaller tasks, all inside Kiro. The edit is only as good as the direction the
  model gives OmniFrame, so each step ends with pictures the user can check.

## Disclosure

OmniFrame grew from ATLAS, the author's personal script written before the hackathon (all pre-existing
ATLAS `skills/` were removed from this repository). The first MCP prototype (v1) was built in ZCode
during the submission period (first commit 2026-11-04). **OmniFrame v2** — the current architecture,
v2 Remotion engine, motion kit, 14 MCP tools, Kiro Power and test suite — was rebuilt from scratch
spec-first in Kiro during Kiroween 2026; the spec, steering, hooks and build log are in `.kiro/` and
[`docs/BUILD_LOG.md`](docs/BUILD_LOG.md).

## Third-party code and assets

Code, fonts and media that OmniFrame uses or adapts, with their licenses, are listed in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

Copyright (C) 2026 vertovhq

OmniFrame is free and open source under the [AGPL-3.0-or-later](LICENSE). Made by VertovHQ.
Commercial licensing: vertovhq@gmail.com.
