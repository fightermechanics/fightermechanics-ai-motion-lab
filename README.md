# FIGHTER MECHANICS — AI Motion Lab

Prompt workflows, camera-angle guides, and automation notes for **3D/CG martial arts and functional-fitness short-form video**.

This is the working notebook behind [@fightermechanics](https://www.instagram.com/fightermechanics/): the shot briefs, prompt blocks and camera rules used to turn real fight and strength mechanics into stylised 3D/CG clips for Reels, TikToks and Shorts.

Everything here is written to be reused. Copy a template, fill the variables, generate, review.

---

## What is in this repo

| File | What it gives you |
| --- | --- |
| [`camera-angle-guide.md`](camera-angle-guide.md) | Angle, height, lens and camera-move choices for fight and fitness shots — and the prompt wording that produces each one |
| [`motion-prompt-workflow.md`](motion-prompt-workflow.md) | The end-to-end pipeline: reference → shot brief → prompt block → generate → review → publish |
| [`motion-prompt-library.md`](motion-prompt-library.md) | Ten working prompt blocks (striking, grappling, conditioning, lifting) with the mechanics spelled out |
| [`shot-brief-template.md`](shot-brief-template.md) | One-page brief you fill before touching a generator |
| [`prompt-block-template.md`](prompt-block-template.md) | The prompt grammar: subject, mechanics, camera, light, duration, constraints |
| [`grok-automation-ideas.md`](grok-automation-ideas.md) | Where an LLM (Grok) removes the repetitive work: brief generation, hook variants, clip QA, prompt-library maintenance |

## The idea in one paragraph

A punch is not a "fighting animation". It is a chain: rear heel pivots, hips rotate, shoulder follows, elbow extends, fist arrives on the fourth beat. Generic AI video prompts lose that chain, and the result reads as floaty no matter how good the render is. So every shot here is described the way a coach would describe it — joint by joint, beat by beat — and the camera is chosen to make that specific chain legible. The prompt does not ask for a "cool martial arts video". It asks for one action, from one angle, with the impact landing at a stated moment.

## How a shot gets made

1. **Reference** — film the move on a phone at 60fps, or pick a reference clip. You need the real timing before you stylise it.
2. **Shot brief** (`shot-brief-template.md`) — one action, one camera idea, one impact frame, one loop point.
3. **Prompt block** (`prompt-block-template.md`) — subject + mechanics + camera + light + duration + constraints.
4. **Generate** — 5s beats, one action each. Do not ask for a three-move combination in a single generation.
5. **Review** — three checks only: anatomy (joints bend where joints bend), continuity (wardrobe, limbs, background), impact timing (the hit lands where the camera expects it).
6. **Publish** — cut the loop at the moment of impact so the replay lands on the hit.

The reasoning behind each step is in [`motion-prompt-workflow.md`](motion-prompt-workflow.md).

## Where Grok fits

The creative part is the shot. The repetitive part is everything around it — writing twelve variants of the same brief, naming ten hooks for one clip, checking a batch of generations against the same three rules. [`grok-automation-ideas.md`](grok-automation-ideas.md) lists the concrete automation I want to build with **Grok** (Grok Imagine for image-to-video, the Grok API for the text side): brief expansion, hook/caption variants, clip QA against a rubric, and keeping this prompt library consistent as it grows.

## The account

| Platform | Handle | Audience (verified 2026-12-15) |
| --- | --- | --- |
| Instagram | [@fightermechanics](https://www.instagram.com/fightermechanics/) | 708K followers, 196 posts |
| TikTok | [@fightermechanics](https://www.tiktok.com/@fightermechanics) | 353.4K followers, 2.8M likes |
| Facebook | [FIGHTERMECHANICS](https://www.facebook.com/FIGHTERMECHANICS/) | 410K followers |
| Threads | [@fightermechanics](https://www.threads.com/@fightermechanics) | 9,506 followers |
| YouTube | [@fightermechanics](https://www.youtube.com/@fightermechanics) | 6.89K subscribers, 122 videos |

Combined audience across the five platforms is roughly **1.49M**. Recent 30-day Instagram views are **130M+** (account insights, 2026-12-15).

Site: [fightermechanics.com](https://fightermechanics.com) · Contact: arcbornstudio@gmail.com

## Roadmap

- [ ] Add annotated before/after pairs: the same shot brief with a weak prompt vs. the mechanics-first prompt
- [ ] Publish the review rubric as a checklist file (`clip-review-rubric.md`)
- [ ] Automate brief expansion and hook variants with the Grok API
- [ ] Add a Korean-language version of the templates (the account's audience is split KR/global)

## Use

Prompt text and templates in this repository are free to reuse, adapt and republish. The **@fightermechanics** name, logo and published videos are not — please do not present derivative work as this account's output.
