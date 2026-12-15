# Motion Prompt Workflow

The pipeline I use for @fightermechanics clips, from filming a real movement to publishing a stylised 3D/CG version of it. Written so that another creator (or an automation) can run the same steps.

---

## Stage 0 — Reference (never skip)

Film the move yourself at 60fps, or choose a reference clip you can watch frame by frame.

What you are extracting is **timing**, not appearance:

- How many frames from the start of the motion to impact?
- Where does the weight shift first?
- What is the recovery, and does the body come back to stance?

A model cannot invent believable timing. You supply it.

## Stage 1 — Shot brief

Use [`shot-brief-template.md`](shot-brief-template.md). One brief = one shot.

The brief forces three decisions before you open a generator:

1. **The one action** — `rear roundhouse to the ribs`, not `a combination`.
2. **The camera idea** — chosen from [`camera-angle-guide.md`](camera-angle-guide.md) by what the action needs to prove.
3. **The impact frame** — the beat where the loop point and the sound hit.

## Stage 2 — Prompt block

Use [`prompt-block-template.md`](prompt-block-template.md). The grammar, in this order:

```
[subject + wardrobe] + [action mechanics, beat by beat] + [camera: angle, height, lens, move]
+ [light] + [environment] + [duration / speed] + [constraints: what must not happen]
```

Order matters: subject and mechanics come first because they are the content; camera comes third because it serves the mechanics; constraints come last as a negative fence.

### Writing the mechanics

Describe a chain of body parts, not a vibe:

> rear heel pivots out, right hip rotates toward the target, right shoulder follows the hip, elbow extends on the final beat, glove arrives at rib height

Compare with the prompt that fails:

> a fighter performs a powerful roundhouse kick, cinematic, epic

The second prompt gives the model nothing to be correct about, so it chooses its own choreography — usually a spinning, weightless, four-limbed shape.

## Stage 3 — Generate

- **5 seconds, one action.** Longer generations drift into a different move halfway through.
- **Generate 4–8 variations per brief**, not one. Selection is part of the craft.
- **Keep the seed** when a variation is close; change one variable at a time (angle, then lens, then light).
- **Do not stack moves.** If the brief needs jab → cross → kick, that is three generations and an edit.

## Stage 4 — Review (three checks, in this order)

| Check | Question | Fail signal |
| --- | --- | --- |
| **Anatomy** | Do joints bend only where joints bend? | A knee reversing, an elbow bending backwards, six fingers on a glove |
| **Continuity** | Wardrobe, limb count, background, light direction stable? | Glove colour shifts, background re-invents itself, a second shadow appears |
| **Impact timing** | Does the hit land where the camera expects it, with the body reacting after? | Contact and reaction at the same frame, or the reaction before the contact |

A clip that fails anatomy is not fixable by regenerating the second half. Re-brief with tighter constraints.

## Stage 5 — Publish

- **Loop at impact.** As the strike lands, the clip ends; the replay starts on the wind-up. That single edit is the difference between "nice render" and "watch again".
- **First frame is a promise.** It must show the camera idea within 0.5s — low angle, wide lens, floor line.
- **Caption carries the mechanic, not the mood.** "Rear hip does the damage, not the leg" outperforms "POWER 💥" because it gives the viewer something to notice on the second watch.
- **One idea per post.** A clip that shows two things is remembered for none.

## Stage 6 — Record what worked

Every finished shot gets one line in the prompt library: the block that worked, plus one sentence on what to change next time. Without this the library becomes a pile of prompts nobody trusts.

---

## Where automation belongs

The creative decisions (Stages 0–2) stay with the creator. The repeatable work is:

- expanding one brief into 8–10 prompt variants that respect the same mechanics
- writing hook and caption variants for one clip
- checking a batch of generations against the three review checks
- keeping the prompt library deduplicated and consistently formatted

See [`grok-automation-ideas.md`](grok-automation-ideas.md) for how I intend to build this with Grok.
