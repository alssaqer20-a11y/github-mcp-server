---
name: montage-captions
description: Montage (editing), captions and reference-analysis rules for short vertical cartoon / Roblox-style videos made as code (Remotion + Three.js). Use when remaking a reference short, when captions look plain, when cuts/pacing feel off, or before comparing a render against the reference. Combines ideas from OpenMontage (video-reference-analyst, subtitle-sync, video-editing, edit-director) with the measured gates of video-sharingan. Works together with cartoon-remake and video-sharingan.
---

# montage-captions

Adapted from the open-source OpenMontage project (OpenMontageInc/OpenMontage, see its LICENSE) and from lessons measured while remaking a 45 s NASCAR short. Three parts: analyse, edit, caption.

## 1. Analyse the reference (before building)

1. Run `video-sharingan analyze ref.mp4` (cuts, camera px/s, push-in %/s, roll, look, audio). Read its contact sheet yourself.
2. For every shot write the **5 aspects** (mark N/A explicitly, never skip silently):
   - **Subject**: who/what, count, transitions between shots.
   - **Subject motion**: actions in order (locomotion vs gesture vs face).
   - **Scene**: overlays (text, scoreboard, signs) as their own layer; POV (aerial, top-down, OTS, low); setting; time of day.
   - **Spatial framing**: shot size (CU/MS/WS), subject position, depth, how it changes.
   - **Camera**: height, angle, movement (push/pull/pan/tilt/truck/orbit/whip), steadiness, roll.
3. Classify motion: moving 3D camera vs still images with pan-zoom. Never guess; measure.
4. Build a **shot table** (start, duration, framing, camera move, speed) before writing code. Match its cut count and shot durations.

## 2. Edit (montage) rules for 20-60 s shorts

- Cut roughly every 2 s (the NASCAR ref: 21 shots, 0.5-3.7 s, mean 2.1 s). Never one shot over ~3.7 s; split long beats with a second angle.
- Use **hard cuts**. Cross-dissolves show up as 0.1 s "ghost shots" in analysis and read as flashes; only use them if the reference does.
- Vary camera grammar: mostly slow push-in (keep <= ~20 %/s), 15-20 % of shots pull-out, a slow roll in most shots, 1-2 whips (fast truck), 1-2 aerial/top-down shots.
- Cut while moving; keep one clear subject per shot; hold key reveals long enough to read.
- Review stills of every shot (start, middle, end) before a full render: no camera inside geometry, no cropped subject, no empty ground, no overlapping characters.
- Close the loop: re-analyse the render and `compare` against the reference; fix one axis at a time.
- Make a sample of 1-2 shots first when a style is unproven.

## 3. Captions (what makes a short look professional)

- 3-4 words per caption chunk, <= ~20 characters per line on vertical; every spoken word appears.
- Cue starts on the word onset, ends ~0.2 s after the last word; 0.5-5 s per cue.
- Animated, not static: the chunk pops in with a spring; the **spoken word highlights** (e.g. yellow) and swells slightly; others stay white.
- Heavy outline + soft shadow so it reads on any background; Title Case for Latin, keep real acronyms (NASCAR) upper-case.
- Position: where the reference puts it (it may jump to the upper third on track/chase shots); keep clear of faces.
- Arabic/RTL: set `direction: rtl`, an Arabic font, and strip tashkeel/punctuation on screen.
- Remotion building blocks: `spring()`, `Sequence`, `@remotion/captions` `createTikTokStyleCaptions` (pages), per-word `inline-block` spans.

## Checklist
- [ ] shot table from analysis exists; cut count/durations within the reference range
- [ ] hard cuts, no ghost shots; pull-outs, roll, whip, aerial present
- [ ] push-in rate inside the reference window
- [ ] captions animated, readable, in sync with the voice
- [ ] every shot's stills reviewed; compare gates pass
