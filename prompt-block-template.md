# Prompt Block Template

The grammar for a motion prompt. Copy this, fill the sections, delete the hints.

---

```
[1] SUBJECT + WARDROBE
[2] ACTION MECHANICS — beat by beat
[3] CAMERA — angle, height, lens feel, movement
[4] LIGHT
[5] ENVIRONMENT
[6] DURATION + SPEED
[7] CONSTRAINTS — what must not happen
```

## 1. Subject + wardrobe

Name the body type, the kit, and anything the model must keep constant.

> `a lean athletic fighter in black 16oz boxing gloves, white hand wraps, black shorts`

Wardrobe is a continuity anchor: it is the thing the model most often mutates between frames, so state it once and explicitly.

## 2. Action mechanics

The chain, in order. One action. Name joints, not adjectives.

> `rear heel pivots out, rear hip rotates toward the target, rear shoulder follows the hip, elbow extends last, glove arrives at chin height`

Rules:

- **Cause before effect.** The pivot comes before the extension. If you write the effect first, the model animates the effect.
- **Three to five beats maximum.** More than that and the model compresses or drops them.
- **Never write the emotion instead of the motion.** "Explosive" is not a mechanic; "the rear foot leaves the floor and lands 40cm forward" is.

## 3. Camera

Always four fields, always in this order: angle → height → lens feel → movement.

> `3/4 front, chest height, 50mm, completely static on a tripod`

One movement only. If you want two, make two generations.

## 4. Light

Direction + quality + contrast, and which side of the subject is keyed.

> `soft key from camera left, cool rim light behind the subject, shallow contrast`

Light that hides the striking limb is a failed light, however pretty.

## 5. Environment

Place plus the one element that anchors the shot.

> `dark gym, mat line visible in the lower third`

Naming a fixed reference (mat line, ring rope, platform edge) stops the background from re-inventing itself between generations.

## 6. Duration + speed

> `5 seconds, 25% slow motion at the wind-up ramping to real time at impact`

State slow motion explicitly. A model asked for "cinematic" will choose its own speed curve, usually one that removes the impact.

## 7. Constraints

Short, imperative, negative.

> `no camera movement, no spinning, no extra limbs, gloves stay on both hands, one impact only`

Write down the failures you have actually seen. Constraints are notes to your future self.

---

## Assembled example

```
A lean athletic fighter in black 16oz boxing gloves, white hand wraps and black shorts
throws a rear roundhouse to the ribs.
Rear foot pivots 90 degrees, hips turn over completely, right leg extends through the target,
torso counter-rotates on the follow-through, foot lands back in stance.
Camera: pure profile, 10cm above the mat, 24mm wide lens, static.
Light: strong side light so the leg separates from the background.
Environment: empty gym with a concrete wall, mat line visible in the lower third.
Duration: 5 seconds, 25% slow motion at the wind-up ramping to real time at impact.
Constraints: no jump, no spin beyond the pivot, single continuous motion, no extra limbs.
```

## Checklist before generating

- [ ] Exactly one action
- [ ] Mechanics in cause → effect order
- [ ] Camera has one angle, one height, one lens feel, one movement
- [ ] Light makes the striking limb readable
- [ ] One environment anchor named
- [ ] Duration and speed stated
- [ ] At least three constraints
