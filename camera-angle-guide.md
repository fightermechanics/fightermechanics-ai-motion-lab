# Camera Angle Guide — Fight & Fitness Shots

The camera decides what the viewer believes about the physics. A kick shot from the wrong height looks weightless; the same kick from floor level looks like it could take a door off. This guide pairs each angle with the action it serves and the prompt wording that actually produces it.

---

## 1. Height relative to the subject

| Height | Reads as | Best for | Prompt wording |
| --- | --- | --- | --- |
| **Floor level (0–20cm)** | Power, scale, threat | Kicks, sweeps, takedowns, landings | `camera at floor level, 10cm above the mat, looking slightly up` |
| **Hip level** | Athletic, grounded, honest | Footwork, stance, lifts, sled work | `camera at hip height, level with the pelvis` |
| **Chest level** | Neutral, documentary | Technique explanation, pad work | `camera at chest height, eye-line of the coach` |
| **Eye level** | Human, intimate | Faces, breathing, pre-fight stillness | `camera at eye level, subject looking into the lens` |
| **Above head (high)** | Vulnerability, isolation | Ground positions, exhaustion, defeat | `camera high above, looking down at the athlete on the mat` |

Rule of thumb: **the lower the camera, the more the shot is about force; the higher, the more it is about the person.**

## 2. Angle around the subject

| Angle | What it hides / reveals | Use when |
| --- | --- | --- |
| **3/4 front** | Reveals both the lead shoulder and the hip line | Default for punches — you can see the rotation |
| **Pure profile (side)** | Hides the far side, maximises limb extension | Kicks, footwork, squat depth, sprint starts |
| **Front-on** | Flattens depth, makes the move symmetric | Symmetry shots, guard stance, pose holds |
| **Over the shoulder (OTS)** | Puts the viewer inside the exchange | Clinch, guard passing, pad holding, grip fighting |
| **POV** | Forces identification with the subject | Walks to the ring, glove tapes, first-person impact |
| **Dutch tilt (5–15°)** | Instability, aggression | Entrances, chaos beats, KO replays |
| **Rear 3/4** | Shows back musculature and reach | Sprawl, turning kicks, throwing motions |

## 3. Lens feel

You are prompting a model, not swapping glass — so describe the *optical consequence*, not the model number.

| Focal feel | Consequence | Prompt phrasing |
| --- | --- | --- |
| **18–24mm wide** | Speed, distortion, the room bends | `wide 24mm lens, slight barrel distortion, subject close to camera` |
| **35mm** | Natural reportage, full body in frame | `35mm lens, full body visible, minimal distortion` |
| **50mm** | Closest to the eye, best technique read | `50mm lens, natural perspective, mid-shot` |
| **85–135mm tele** | Compressed background, isolated impact | `85mm telephoto, compressed background, subject isolated against a blurred wall` |
| **Macro** | Texture, sweat, wrap detail | `macro detail shot, glove seam and sweat droplets in sharp focus` |

Wide angles exaggerate the limb closest to the lens — put the *striking* limb on the camera side when you use one.

## 4. Camera movement

| Move | Feeling | Prompt phrasing |
| --- | --- | --- |
| **Lock-off / static** | Judged, clinical, "this is real" | `camera completely static on a tripod, no camera movement` |
| **Micro handheld** | Documentary energy | `subtle handheld shake, breathing camera, no reframing` |
| **Push-in (dolly)** | Rising intensity | `slow dolly push-in toward the subject, ending in a mid-shot` |
| **Pull-back** | Reveal, scale | `slow pull-back revealing the full gym, subject stays centred` |
| **Orbit / arc** | Heroism, showcase | `camera arcs 45 degrees around the subject at constant distance` |
| **Whip pan** | Impact transition, speed | `fast whip pan left at the moment of impact, motion blur on the background` |
| **Crane down** | Entrance, gravity | `camera descends from ceiling height to chest height` |
| **Speed ramp** | Beat control | `motion ramps from 25% speed at the wind-up to real time at impact` |

**The camera must move slower than the action.** When both move fast, the model smears the subject and the mechanics disappear.

## 5. Pairing — the working combinations

| Action | Angle | Height | Lens | Motion | Why |
| --- | --- | --- | --- | --- | --- |
| Jab / cross | 3/4 front | chest | 50mm | static | Shows hip rotation and shoulder line |
| Roundhouse kick to the body | profile | floor | 24mm | static or whip pan | Maximum leg extension, visible hip turnover |
| Teep / front kick | profile | hip | 35mm | push-in | Extension reads as a straight line |
| Elbow | 3/4 front, tight | chest | 85mm | micro handheld | Compression plus texture sells the cut |
| Knee in the clinch | OTS | chest | 50mm | micro handheld | Puts the viewer in the hold |
| Double-leg entry | profile | hip | 24mm | handheld following | Level change and penetration step both in frame |
| Guard pass | high, looking down | above | 35mm | slow orbit | Shows the whole positional puzzle |
| Pad-work flurry | 3/4 front | chest | 35mm | static | Keeps hands and feet inside frame |
| Barbell squat lockout | profile | hip | 50mm | static, then cut to 85mm | Depth and lockout are judged side-on |
| Kettlebell swing | profile | hip | 35mm | static | Hip hinge is only legible from the side |
| Sprint start | profile low | floor | 24mm | static | Drive angle and ground contact |
| Walk-in entrance | rear 3/4 → front | eye | 35mm | orbit to front | Builds anticipation before the reveal |

## 6. Common mistakes

1. **Camera too high for a kick.** The leg loses length and the shot reads as a stretch, not a strike.
2. **Wide lens on a close punch.** The fist balloons and the mechanics vanish into distortion.
3. **Two camera moves in one prompt.** `push-in while orbiting` produces a drift, not an intention.
4. **Static camera on a chaotic action.** Without a defined frame, the model re-invents the staging every frame.
5. **No floor reference.** In a fight shot the mat/floor line is the ruler the viewer uses for power. Name it: `mat visible in the lower third`.
6. **Lighting that hides limbs.** Backlit rim light is beautiful and useless for technique — keep a soft key on the striking side: `soft key light from camera left, rim light behind`.
