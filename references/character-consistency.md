# Character Consistency

The most common complaint about AI person videos: "the face is wrong" or
"she changes between shots." Both are usually process failures, not model
failures.

## Reference roles — decide before generating

Every reference image gets exactly one role, stated in the prompt:

| Role | What it controls | What must not leak |
|---|---|---|
| Identity reference | Face, hair, build | Background, clothing, framing of the photo |
| Start frame | The literal first frame | — |
| Style reference | Look, grade, composition | Identity |

An identity-only photo used as a start frame drags its background and outfit
into every shot. If the role is unclear, ask the user before generating.

## Step 1: Character sheet

From the identity reference, generate a clean character sheet:

- Three panels: front / three-quarter / profile, same face, same hairstyle
- One full-body panel locking the outfit head to toe
- Neutral background, even light

If the reference shows no clothing (a face close-up, a triptych), the outfit
must be decided explicitly — by the user, or proposed and confirmed — then
locked in writing. Never let each shot invent its own clothes.

Approve the sheet before moving on. If the face is wrong here, it will be
wrong everywhere.

## Step 2: Keyframe first, then animate

For each shot:

1. Generate a still keyframe from the character sheet, in the shot's
   framing, outfit, and scene.
2. Check the face in the still. Regenerate the still until identity holds —
   stills are cheap and fast to judge.
3. Animate the approved keyframe with the staged action script.

Feeding the raw reference photo directly to a video generator skips both
approval points and produces the familiar drift: pretty, but a different
person.

## Step 3: Lock identity in the prompt text too

Images alone are not enough. Restate in every shot's prompt:

- Hair: length, color, bangs or none, how it moves
- Distinguishing marks if any (a mole, freckles) — and only if the user
  wants them kept
- Outfit: each garment, color, and shoe, identical wording every shot
- A face-lock line, e.g.: "Same person as the character sheet in every
  shot; face, hairstyle, and outfit do not change."

## Honest limits

Identity lock without a clear face reference is medium at best. Say so
before generating, and judge likeness from extracted frames afterward —
not from the prompt's intentions. If likeness fails, the fix is a better
reference or a regenerated keyframe, not stronger adjectives.
