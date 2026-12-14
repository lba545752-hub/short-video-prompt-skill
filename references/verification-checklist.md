# Verification Checklist

A generated clip is not done when it looks nice. It is done when it matches
the written spec — or when every deviation has been measured and reported.

## 1. File parameters (always, with tools)

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,nb_frames,duration \
  -of default=noprint_wrappers=1 output.mp4
```

Compare against the hard spec exactly:

- [ ] Duration matches (to the frame, if the spec is strict)
- [ ] Frame count matches
- [ ] FPS matches — and if it was converted from the generator's native
      rate, that conversion is disclosed
- [ ] Resolution / aspect ratio matches — note any crop or upscale

Generators silently flip aspect ratio to follow a reference image, return
10.00s when 9.00s was asked, and deliver 720p when 4K was written in the
prompt. The prompt saying "4K" means nothing; the file header is the truth.

## 2. Frame checks at staged timestamps

Extract a frame at the midpoint of each staged time window:

```bash
ffmpeg -ss 2.50 -i output.mp4 -frames:v 1 frame_2.50s.png
```

For each frame, check:

- [ ] The staged action for that window is the one happening
- [ ] Framing: head-top position and subject height as % of frame,
      vs. the percentages written in the prompt
- [ ] Identity: same face, same hairstyle as the reference / character sheet
- [ ] Outfit: every garment, color, and shoe matches the locked description
- [ ] Effects onset: wind / rain / snow present when the script says so
      (late onset by 1–2s is the most common drift)
- [ ] No readable text, signage, subtitles, or watermarks invented by the
      generator
- [ ] Hands and limbs: correct count, no deformation in the frames checked

## 3. Continuity across shots

- [ ] Same person in every shot (not just similar)
- [ ] Same outfit in every shot
- [ ] Camera moves as named; no teleport to the opposite side mid-shot
- [ ] Cut points land where the script put them

## 4. Reporting

Report deviations with measured numbers, not adjectives:

> Framing came out at ~69% of frame height vs. 61% written. Wind onset at
> ~3.0s vs. 1.5s written. Duration exact at 5.000s / 150 frames; 30 fps
> was converted from the generator's native 24 fps.

State what you did not check. Audio content and full-motion smoothness are
the user's final check unless you inspected them yourself.

## 5. Remedies when the spec is missed

Offer concrete options and let the user choose:

1. **Regenerate with compensation** — reverse the observed drift in the
   prompt (more headroom, effect already in progress at frame 0, wider
   still gap between actions).
2. **Segment and stitch** — split long or multi-shot scripts into
   generator-sized segments, chain them with resume snapshots / end frames
   for continuity, trim to exact cut points, stitch, re-verify totals.
3. **Post-process to spec** — speed change, fps conversion, crop, upscale.
   Always disclose as conversion.
4. **Accept or simplify** — sometimes the script asks more than the
   generator can stage; simplifying beats endless re-rolls.
