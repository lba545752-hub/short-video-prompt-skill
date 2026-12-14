---
name: short-video-prompt-skill
description: Write, structure, and verify prompts for AI short-video generation (people, landscape, and light animation). Use when a user wants a video prompt with exact duration/frame/resolution specs, second-by-second staging, character identity consistency from a reference photo, or a frame-by-frame check of a generated clip against the written spec.
---

# Short Video Prompt Skill

A field-tested workflow for getting AI video generators to produce what was
actually asked for — exact duration, exact framing, the same person in every
shot — instead of accepting whatever comes out.

The core idea: **a video prompt is a spec, not a wish.** Write it like one,
then verify the result against it frame by frame and report deviations
honestly.

## 1. Lock the hard spec first

Before any creative writing, fix the numbers and treat them as requirements:

- Duration (seconds, to two decimals if the user is strict: `9.00s`)
- Frame count and frame rate (`216 frames @ 24 fps`)
- Resolution and aspect ratio (`720×1280, 9:16`)
- Shot count and per-shot durations

Most generators default to ~10s / 24fps / 720p and drift on timing. If the
spec cannot be met natively in one pass, say so up front and offer the
standard remedies: segment-and-stitch, speed change, fps conversion, crop,
or upscale — and always disclose which parts were converted in
post-processing rather than generated natively.

## 2. Stage the prompt second by second

Write the action as a timed event script, not a paragraph of vibes:

```
0.00–1.50s  Wide shot. Subject stands at the shoreline, scarf still.
1.50–3.00s  Wind rises; scarf lifts. Camera begins a slow push-in.
3.00–5.00s  Subject gathers hair with one hand; hold on the gesture.
```

Rules that prevent the common failures:

- **One action per time window.** Two gestures in one window get merged or
  dropped by the generator.
- **Leave a still gap between actions** (0.2s is enough) so transitions read
  as separate events.
- **Start effects at frame 0 if they must be present early.** Wind, rain, or
  camera motion asked to "begin" mid-clip usually starts 1–2 seconds late;
  compensate by writing the effect as already in progress.
- **Over-specify framing with numbers.** "Medium shot" drifts. "Head top at
  36% of frame height, subject occupies ~61% of frame height" gives the
  model — and your later verification — something measurable. If a previous
  attempt framed too large, reverse-compensate in the next prompt (ask for
  more headroom than you actually want).

## 3. Assign every reference image exactly one role

Reference images fail when their role is ambiguous. Label each one:

- **Identity reference** — who the person is. Face, hair, build only. Its
  background, clothing, and framing must NOT leak into the scene.
- **Start frame** — the literal first frame of the video.
- **Style / composition reference** — look and layout, not identity.

If a user sends a photo without saying which it is, ask. Guessing wrong here
ruins the whole generation.

For person videos, do not feed the reference photo straight to the video
generator and hope. Two steps work far better:

1. **Character sheet**: generate a clean three-panel sheet (front /
   three-quarter / profile) plus a full-body shot, locking face, hairstyle,
   and one outfit across all panels.
2. **Keyframe first**: generate a still keyframe image for each shot from
   the character sheet, approve the face in the still, then animate the
   approved keyframe. Fixing identity in a still is cheap; fixing it in
   video is not.

Lock the outfit in writing across every shot (exact garments, colors,
shoes). Generators swap clothing between shots unless each shot restates it.

## 4. Camera language

Name one camera move per shot, with direction and speed:

- `static`, `slow push-in`, `slow pull-back`, `pan left/right`,
  `tilt up/down`, `tracking shot following subject`, `handheld, subtle`
- Say what the move must NOT do: "single continuous straight push-in, no
  cut, no jump to the other side of the face."

Continuity breaks (camera teleporting to the opposite side mid-shot) are
common; a single named move with an explicit no-cut constraint prevents
most of them.

## 5. Negative prompt: block the known failure modes

Always include, adapted to the scene:

- No text, subtitles, watermarks, logos (generators love inventing signage)
- No extra or deformed fingers/limbs
- No face change, no identity drift between shots
- No outfit change between shots
- No exaggerated expression / no speaking, if the scene is quiet
- No cartoon / 3D-render look, if photorealism is required
- No shaky camera, no overexposure

Negative prompts reduce failures; they do not guarantee compliance.
Verification (next section) is not optional.

## 6. Verify frame by frame, report deviations

After generation, check the clip against the spec with tools, not vibes:

- `ffprobe` the file: duration, frame count, fps, resolution. Compare with
  the hard spec exactly.
- Extract frames at each staged timestamp and compare: framing percentages,
  action timing, wind/effect onset, outfit, identity.
- Report every deviation plainly, with measured numbers ("framing came out
  at ~69% vs 61% written; wind ~1.5s late"), and disclose any
  post-processing conversions (fps conversion, upscale, speed change) as
  conversions, not native generation.
- Leave audio content and full-motion smoothness to the user's own final
  check unless you actually inspected them; never claim them verified.

Then offer concrete next steps when a spec was missed: regenerate with a
compensated prompt, segment-and-stitch, accept, or simplify the script.
Let the user choose when trade-offs exist.

## 7. Preserve source style literally

When animating an existing image, its visual texture is part of the spec.
A pixel-art or meme image must keep its hard pixels — generators "repair"
source style by default, cleaning pixel art into smooth illustration even
when told not to. If that happens, fix it in post: downscale to the source
grid and nearest-neighbor upscale so each pixel becomes a hard block.
Treat terse user corrections ("don't fix it", "keep the pixels") as literal
constraints and restate the exact property to preserve before re-running.

## Prompt skeleton

```
[Hard spec] 9.00s, 216 frames, 24 fps, 720×1280, 9:16, single shot.
[Subject] <identity from reference, outfit locked in writing>
[Scene] <location, light, weather, color grade>
[Staging]
0.00–X.XXs  <one action, framing in numbers, camera move>
...
[Camera] <one move, continuity constraints>
[Negative] <failure modes to block>
```

See `references/` for the verification checklist, character-consistency
method, camera vocabulary, and worked examples.
