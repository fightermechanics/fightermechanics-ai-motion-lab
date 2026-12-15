# Motion Prompt Library

Ten working prompt blocks. Each one follows the grammar in [`prompt-block-template.md`](prompt-block-template.md): **subject → mechanics → camera → light → environment → duration → constraints**.

Variables are in `{braces}`. Keep the mechanics sentence intact when you swap them — the chain of body parts is the part that makes the clip correct.

---

## 1. Jab–cross, 3/4 front

```
A {athlete build} fighter in {black 16oz boxing gloves, hand wraps, dark shorts} throws a jab then a cross.
Rear heel pivots out first, rear hip rotates toward the target, rear shoulder follows, elbow extends last,
glove arrives at chin height. Head stays still, eyes on the target.
Camera: 3/4 front, chest height, 50mm lens, completely static on a tripod.
Light: soft key from camera left, cool rim light behind the subject.
Environment: dark gym, mat line visible in the lower third.
Duration: 5 seconds, real time, 24fps feel.
Constraints: no camera movement, no spinning, no extra limbs, gloves stay on both hands.
```

## 2. Rear roundhouse to the body, floor level

```
A {athlete build} fighter in {black gloves and shorts} throws a rear roundhouse to the ribs.
Rear foot pivots 90 degrees, hips turn over completely, right leg extends through the target,
torso counter-rotates on the follow-through, foot lands back in stance.
Camera: pure profile, camera 10cm above the mat, 24mm wide lens, static.
Light: strong side light so the leg separates from the background.
Environment: {empty gym with concrete wall}.
Duration: 5 seconds, 25% slow motion at the wind-up ramping to real time at impact.
Constraints: no jump, no spin beyond the pivot, single continuous motion, floor stays level.
```

## 3. Teep (front kick), push-in

```
A {athlete build} fighter in {gloves and shorts} snaps a teep into a pad held by a coach.
Knee lifts to the chest, lower leg extends straight forward, hips push forward on contact, foot retracts to the floor.
Camera: profile, hip height, 35mm, slow dolly push-in during the extension.
Light: even soft light, minimal contrast.
Environment: {training room, pad holder visible on the right edge}.
Duration: 5 seconds.
Constraints: the leg extends in a straight line, no side angle drift, the coach's arm absorbs the impact.
```

## 4. Elbow in the clinch, tight 85mm

```
Two {athlete build} fighters in {gloves, no headgear} in a clinch exchange.
Lead hand controls the neck, the elbow turns over and travels upward across the target, the hip drives the shoulder,
sweat sprays on impact.
Camera: 3/4 front, chest height, 85mm telephoto, subtle handheld breathing.
Light: single hard key from camera right, deep shadow on the left side.
Environment: {dark studio, no background detail}.
Duration: 5 seconds.
Constraints: no camera reframing, hands stay in frame, one impact only.
```

## 5. Knee in the clinch, over the shoulder

```
Over-the-shoulder view from behind {fighter A} in a double-collar tie with {fighter B}.
A pulls B's posture down, A's hips drive forward and the knee travels upward into the body,
B's torso folds over the knee, then both reset to the tie.
Camera: over A's shoulder, chest height, 50mm, subtle handheld.
Light: warm practical light overhead, cool fill from camera left.
Environment: {gym with mirrors out of focus}.
Duration: 5 seconds.
Constraints: no spinning camera, both fighters stay in frame, knee travels vertically.
```

## 6. Double-leg entry, follow the level change

```
A {athlete build} wrestler in {rashguard and shorts} shoots a double-leg.
The level drops first, the lead knee touches the mat, the penetration step lands between the opponent's feet,
arms wrap behind the knees, the drive comes from the legs, not the back.
Camera: profile, hip height, 24mm wide, handheld following the level change.
Light: overhead arena light, high contrast.
Environment: {wrestling mat with painted circle}.
Duration: 5 seconds.
Constraints: no cut, no camera whip, the level change happens before the forward drive.
```

## 7. Pad-work flurry, static

```
A {athlete build} fighter in {gloves, wraps, hoodie} works a six-punch pad round.
Each punch: rear heel pivot, hip rotation, shoulder, elbow, contact, retract to guard. Feet stay light and moving.
Camera: 3/4 front, chest height, 35mm, static on a tripod.
Light: bright even studio light.
Environment: {plain wall, coach with pads at frame right}.
Duration: 5 seconds.
Constraints: hands never drop below the chin, six contacts maximum, no jump cuts.
```

## 8. Barbell squat lockout, profile

```
A {athlete build} lifter in {singlet, belt, knee sleeves} performs one back squat.
Unrack, brace, descend under control to parallel, drive the floor away, hips and shoulders rise together,
lockout with the ribs down.
Camera: profile, hip height, 50mm, completely static.
Light: hard side light emphasising the bar path.
Environment: {powerlifting platform, plates visible}.
Duration: 5 seconds, real time.
Constraints: the bar path stays vertical, heels stay down, no camera movement.
```

## 9. Kettlebell swing, hip hinge

```
A {athlete build} athlete in {shorts and t-shirt} performs three kettlebell swings.
The bell hikes back between the legs, the hips snap forward, the arms stay relaxed as ropes,
the bell floats to chest height and returns on the hinge.
Camera: profile, hip height, 35mm, static.
Light: warm morning light from a window at camera left.
Environment: {small gym, rack in the background}.
Duration: 5 seconds.
Constraints: the arms never lift the bell, the knees do not bend into a squat, exactly three reps.
```

## 10. Sprint start, low profile

```
A {athlete build} sprinter in {spikes and compression tights} explodes out of a block start.
Front leg drives, back leg extends fully, torso rises gradually, arms punch front and back,
first three steps only.
Camera: profile, 15cm above the track, 24mm wide, static.
Light: low sun behind the subject, long shadows.
Environment: {running track, lane lines visible}.
Duration: 5 seconds, 60% slow motion.
Constraints: no cut, torso does not pop upright, three ground contacts maximum.
```

---

## Notes on this library

- **One action per block.** If a shot needs a combination, split it into two blocks and cut them together.
- **The mechanics sentence is the asset.** Camera and light can be swapped freely; the chain of body parts is why the clip reads as real.
- **Add a block only after it has produced a published shot.** Untested prompts are guesses.
- **When a block fails, record the failure** at the bottom of the block rather than silently editing it — repeated failures are the most useful data in the file.
