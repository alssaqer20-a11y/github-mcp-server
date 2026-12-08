---
name: cartoon-remake
description: Remake the visual style of any cartoon / 3D animated video (Roblox-style Shorts, Zach D Films, Vox-style explainers, Netflix-style documentary animation) as code. Use when the user gives reference videos or links and asks to "remake", "replicate", "copy the style of" or "make a video like" a cartoon or animated channel. Two stages - first build a style-specific guide file from the references, then generate a new video from that guide.
---

# cartoon-remake

Method (from the "Viral 3D Shorts with Antigravity" tutorial): never prompt for a video directly.
First turn the references into a detailed **style guide (MD skill file)**, then use that guide + the references to generate the video as code.
One guide per style. A universal guide works worse.

## Stage 1: build the style guide
1. Collect 3+ reference videos of the target channel (local files, or YouTube links).
   For YouTube links, use the `youtube-watch` skill: `sh .claude/skills/youtube-watch/scripts/ytwatch.sh <URL> --max-frames 30 --width 768 --dedup`, then read `index.txt` and open only the key screenshots.
2. Study the references and write `styles/<style-name>/STYLE.md` covering:
   - Format: aspect ratio (9:16 / 16:9), length, pacing, cuts per second
   - Characters: proportions, materials, colours, face/eyes, idle + walk animation
   - World: environment, props, lighting, shadows, background colours
   - Camera: angles, movement, zoom/punch-ins, transitions
   - Text/captions: font, position, one-word vs sentence, animation
   - Sound: music mood, SFX, voice style
   - Script structure: hook (first 2 s) -> story beats -> payoff
   - Technical recipe: renderer (three.js / canvas / Remotion / HyperFrames), scene file layout, frame rate, export command
   - Do / Don't list from what you saw in the references
3. Keep STYLE.md concrete and step-by-step, so an agent can follow it without seeing the references.

## Stage 2: generate the video
1. Read `STYLE.md` first (most important), then the references.
2. Ask the user for the topic and length (default: 15 s).
3. Write the script, then scene-by-scene code following STYLE.md's technical recipe.
4. Render to MP4 (e.g. headless Chromium frames + ffmpeg), check 2-3 frames visually against the references, fix, re-render.
5. Report the output path and what differs from the reference.

## Tips
- Easier styles (e.g. Vox-like maps + flat animation) work even with weaker models.
- Complex realistic styles need a longer, more detailed STYLE.md.
- Only imitate style (look, pacing, structure). Don't copy a channel's actual footage, characters, voice or scripts.
