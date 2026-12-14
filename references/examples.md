# Worked Examples

Three prompts written with this skill's method. Numbers are the point —
adapt them, don't copy them blindly.

## 1. Coastal portrait, single shot, strict spec

```
[Hard spec] 5.00s, 150 frames, 30 fps, 720×1280, 9:16, single shot.
[Subject] Young woman, long black hair, white scarf, light coat, canvas
shoes, small shoulder bag. Same person and outfit throughout.
[Scene] Rocky shoreline, overcast morning, muted blue-grey grade, sea
moving in the background.
[Staging]
0.00–1.50s  Medium shot, head top at 36% of frame height, subject ~61%
            of frame height. Wind already moving the scarf at frame 0.
1.50–1.90s  Still gap. She looks toward the sea.
1.90–3.20s  She gathers her hair with her right hand; scarf lifts.
3.20–5.00s  Hand rises to her temple, fingertips resting there; hold.
[Camera] Static. No drift, no zoom, no cut.
[Negative] No text or watermark, no outfit change, no extra fingers,
no exaggerated expression, no cartoon look, no shaky camera.
```

Why it's written this way: wind is "already moving at frame 0" because
effects asked to start mid-clip arrive late; the still gap keeps the two
hand actions from merging; framing is in percentages so verification can
measure it.

## 2. Ferry cabin push-in, restrained emotion

```
[Hard spec] 10.00s, 240 frames, 24 fps, 16:9, single shot.
[Subject] Young Asian woman, beige trench coat, thick oversized plaid
scarf, pattern stable throughout.
[Scene] Moving ferry cabin, window light, sea passing outside, moody
low-saturation grade, shallow depth of field, background passengers
blurred beyond recognition.
[Staging]
0.00–7.00s  Medium frame. She gazes out the window, expression restrained,
            no speaking, no tears.
7.00–10.00s She slowly turns her head to look over her shoulder directly
            at the camera. Emotion stays restrained; at most slight
            wetness in the eyes in the final two seconds.
[Camera] Single continuous straight slow push-in from medium frame to
extreme close-up. No cut, no jump to the other side of her face, no zoom.
[Negative] No over-beautification, no deformed features, no speaking, no
exaggerated expression, no scarf-pattern errors, no clear background
passengers, no still or plastic sea, no shaky camera, no overexposure,
no cartoon or 3D-render look, no subtitles or watermark, no extra or
deformed fingers or limbs.
```

Note the honesty check afterward: if the prompt says 4K but the file is
1248×704, report 1248×704. The spec is what the file is, not what the
prompt wished.

## 3. Multi-shot short: segment, stitch, verify

For a 25-second, 8-shot script, do not ask the generator for 25 seconds.
It will compress your script into ~10 seconds and drop shots.

1. Split into generator-sized segments (e.g. 9s + 9s + 7s), grouping shots
   so each segment ends on a clean cut point.
2. Chain segments for continuity: resume from the previous segment's
   snapshot / end frame, restate identity and outfit locks in each segment.
3. Trim each segment to its exact cut points, stitch, then verify the
   total: duration, frame count, fps, resolution — and extract frames at
   every shot boundary to confirm all 8 shots exist.
4. Watch for invented text in wide shots (signage, place names); the
   no-text negative reduces it, verification catches the rest.
