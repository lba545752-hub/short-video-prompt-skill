# Camera Language

One named move per shot. Vague camera direction ("cinematic movement")
produces drift, jumps, and seasickness.

## Vocabulary

| Term | Meaning | Notes |
|---|---|---|
| `static` | Locked-off camera | Say "no drift, no zoom" — generators creep |
| `slow push-in` | Camera moves toward subject | Specify end framing ("ends on extreme close-up") |
| `slow pull-back` | Camera moves away | Specify what is revealed |
| `pan left / right` | Rotate horizontally | Name the end point of the pan |
| `tilt up / down` | Rotate vertically | Common for landscape reveals |
| `tracking shot` | Camera follows subject | Say from which side, at what distance |
| `orbit / arc` | Camera circles subject | High drift risk; keep the arc small |
| `handheld, subtle` | Slight natural shake | Only when the scene wants it |

Always add speed (`slow`, `very slow`) and the framing at both ends of the
move, in measurable terms when framing matters:

> Slow push-in from medium shot (subject ~60% of frame height) to extreme
> close-up (face fills frame), single continuous move.

## Continuity constraints

Write the prohibitions explicitly; generators break these by default:

- "Single continuous shot, no cut."
- "Camera stays on the same side of the subject; no jump to the opposite
  profile."
- "No zoom" when the move is a physical push-in (zoom and dolly look
  different, and models mix them).
- For multi-shot scripts: state each shot's camera separately, and restate
  subject position so cuts land where the script intends.

## Framing in numbers

Replace shot-size adjectives with measurements whenever the user cares:

- Head top at X% of frame height (headroom)
- Subject height ≈ Y% of frame height
- Eye line at Z% for close-ups

If a previous attempt framed too large, reverse-compensate: ask for more
headroom than the target. Observed drift is usually consistent enough that
compensation lands close to the written spec — then verify with extracted
frames (see `verification-checklist.md`).
