# Review, budget and production waves

Sources: makevoid/claude-make-an-anime (believable-motion, staging-and-review, planning, production), anidoodle (craft-bar).

## Believable footage

"Realistic" means physically believable, not photoreal: light, contact, motion and camera agree across the whole frame. When they don't, it looks pasted together and AI-generated, however good each part is.

Reject a clip when:
- the face drifts off-model, hands/anatomy break, limbs don't connect to one torso, fingers are wrong;
- a runner stays in place while the world stands still (treadmill), or feet don't land where the body travels;
- the light on a person doesn't match the sky/ground behind them; there's an outline, halo or hard edge against the background;
- a glow, ring or line sits on top of the picture;
- the camera does something other than the directed move, or cuts mid-shot;
- the background morphs, or it invents text, people or props;
- a blow doesn't connect at contact on the frame of its sound;
- the action starts too late or too early for the beat.

Don't reject for: held drawings on twos/threes, an intentional freeze or manga panel that fits the direction (record why it's static).

## Review record (per clip)

Watch with sound at normal speed, then inspect first, middle, last and decisive frames, and consecutive frames around every hit, cut and flash (a bright flash can hide a broken frame).

| Check | Evidence |
|---|---|
| Model | face/hair/outfit vs character sheet |
| Scale & perspective | person vs known-size object; floor/wall lines agree |
| Anatomy & reach | continuous limbs; hands can reach targets |
| Contact | take-off/landing/contact frame; shadow on the ground |
| Light | shared light, no outlines, colour holds to the last frame |
| Action & pace | frame of the action, delay before it, playback judgment |
| Camera | directed move happened, no hidden cut |
| Continuity | last frame vs next shot's first: feet, hands, props, light |
| Text/props | nothing invented |

Write "unverified" when only stills were checked. When the user finds a fault, inspect other shots with the same setup.

## Budget by difficulty

| Class | Takes | Extra |
|---|---|---|
| Quiet (hold, insert, wide establishing) | 1 | — |
| Talking / close-up acting | 1–2 | — |
| Perspective / staging | 2 | start + end keyframe edits |
| Contact / travel / sakuga | 2–3 | start + end keyframes, motion reference, priority in retry pool |

Estimate calls by model and generated seconds (`estimate_*_cost`), add a bounded retry pool, show the user the total. Approval covers execution inside those creative and cost bounds; ask again for a changed plan, a model substitution or spending beyond the pool. Duration follows the intended pace, not importance.

## Production waves

- Wave 1: 2 shots — the opening hook and the sakuga peak (the hardest and most important).
- Review both fully before wave 2. Fix the prompt pattern, not just the shot.
- Wave 2: 3–4 shots, then the rest in larger waves.
- Never let parallel work change shared things (style bible, character sheets) mid-wave.
- Schedule for a deadline: keep the last ~15–20 % of the time for edit, sound, rules check and posting.

## Craft bar (would a proud animator ship this?)

- No dead air: something visibly changes every second.
- One arc: the look changes only when the story changes state.
- One side leads by a few frames; never everything moving at once.
- Every element has a one-line reason or it isn't in the frame.
- Preview open choices as a cheap still sheet side by side before rendering any of them fully.
