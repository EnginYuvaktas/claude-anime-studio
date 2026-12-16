# Anime craft: story to shots

Sources: makevoid/claude-make-an-anime (anime.md, prompts.md), anidoodle (motion-grammar, craft-bar), LottieFiles motion-design (Disney principles, emotion mapping).

## Contents
1. Story → scenes → beats → shots
2. Framing and continuity
3. Anime acting and timing
4. Sakuga moments
5. Camera vocabulary
6. Transitions and seams
7. Japanese production glossary

## 1. Story → scenes → beats → shots

- **One-sentence premise.** If the story can't be told in one sentence, a 45–90 s film can't carry it.
- **Scene** = one place, one continuous time, one dramatic question.
- **Beats**: what changes, who wants what, the line or image that lands it. A 20 s cold open has 5–7 beats; a 60 s act 12–20. A 60–90 s short is roughly 15–25 shots.
- **Every beat gets a shot** (or a held insert). Choose framing for what the audience must read: wide for place/time, medium for action, close-up for emotion/dialogue, insert for an object (a hand, a light, a ring).
- **Hook in the first 3 seconds**, emotional peak scheduled and produced early, a dry/quiet payoff after the peak.
- **Callbacks**: introduce a prop in the hook, use it in the middle, transform or pay it off at the end. In a contest with a mandatory element, make that element the callback.
- With dialogue: generate voices first, then fix shot lengths from the line durations; leave 6–12 frames of air before a line and after a punchline. Never cut a line short or retime a talking shot. Visual storytelling with little or no dialogue is cheaper and safer.

## 2. Framing and continuity

- Vary shot size between consecutive shots; cut on motion or on a line.
- Respect the 180° line across an exchange; keep screen direction consistent in a chase (runner always left → right until a deliberate reversal).
- Keep a continuity table per scene: time of day, light direction and colour, outfits, props in hand, screen direction.
- For the next shot of the same set-up, start from the previous keyframe and change one thing, so light and props carry over.
- Check last frame of shot N against first frame of shot N+1: feet, hands, props, possession, light.

## 3. Anime acting and timing

- Anime reads best with **clear holds and limited, purposeful motion**: a blink, a breath, a head tilt, a slow smile, hair and cloth secondary motion, light flicker. Holds let the sakuga moments explode by contrast.
- Animation "on twos/threes" (a drawing held 2–3 frames) is the anime look, not a bug.
- **Disney principles that matter most for AI shots**: anticipation before a big move (load before a jump), follow-through/overlap (hair, scarf, coat settle after the body stops), slow-in/slow-out, arcs (limbs and thrown objects travel on arcs), staging (one clear focal action), exaggeration at the peak only.
- Three motion layers: **primary** (the action we follow), **secondary** (hair, cloth, shadow), **ambient** (wind, rain, light). A flat clip is usually missing the last two.
- Emotion → motion: tension = stillness + micro-motion + slow push-in; joy = bouncy overshoot; urgency = fast linear movement, short shots, whip pans; awe = slow pull-out, held wide.
- Give one visible action per short take, with timing. Hands must be visible and able to reach what they touch.

## 4. Sakuga moments

Sakuga = the passages where the animation itself is the show: fluid, dense, exaggerated motion, often a key animator's showcase. In a short film:

- Plan **one or two**, at the peak. All-sakuga is a demo reel; contrast with calm, held shots is what makes them land.
- Typical sakuga material: a sprint with layered parallax, a fall or leap with real weight, a smear-frame swing, debris/cloth/hair reacting to force, an impact frame (a 1–3 frame high-contrast flash drawing) synced to sound, a camera that whips with the action.
- Build them deliberately: dedicated keyframes (start + end), a short duration, extra retry budget, motion reference (Genjutsu motion transfer from a filmed or 3D previz move) when prompts alone don't give the motion.
- An impact frame or smear is done in the cut and the sound as much as in the generation: a short jolt, a white/inverted frame, a hard SFX, then a hold.

## 5. Camera vocabulary

Write the camera as its own block: **move · from → to · speed/easing · timing · anchors · lens/focus**.

| Move | Use |
|---|---|
| Locked-off / static | dialogue, comedy timing, holds; acting carries it |
| Slow push-in (dolly in) | growing emotion, realisation, attention to a face or object |
| Pull-out (dolly out) | reveal context or isolation, end of scene |
| Pan left/right | follow a look or action, reveal a second subject |
| Tilt up/down | scale, a character standing, object to face |
| Lateral tracking with parallax | runs, walks, establishing; foreground passes faster |
| Crane / pedestal | open from above, arrive at a window |
| Slow orbit (partial arc) | a turning-point moment around one character |
| Rack focus | shift attention between planes without cutting |
| Handheld micro-sway | tension, intimacy; subtle |
| Whip pan / smash zoom | shounen energy, comedy snap, transition on a hit |

Rules: one primary move per shot; keep faces in frame through the move; no big move during lip-sync; alternate moving and static shots so moves register; match the direction of consecutive moves or cut on a hold; the last shot before a smash cut holds still. Moves that start after a short hold and settle before the cut feel deliberate.

## 6. Transitions and seams

A film of unrelated good shots reads as a slideshow. Make the next picture come out of the current one: something is carried across (a shape, a position, a direction of travel, a colour).

- Match cut on shape/position/motion (the round yellow light → the round eye).
- Persistent actor: one object keeps its identity through the film (a yellow light, a ball, a bird).
- Foreground wipe: something in the scene sweeps to cover the frame and reveals the next scene.
- Use one or two of these at the seams that matter; elsewhere a clean cut on motion or a beat. No preset wipes, no unmatched swooshes.

## 7. Japanese production glossary

企画 kikaku planning · 脚本 kyakuhon script · 絵コンテ e-konte storyboard · 設定 settei model sheets/design · レイアウト layout · 原画 genga key animation · 動画 dōga in-betweens · 作画監督 sakkan animation director (corrects drawings for model consistency) · 仕上げ shiage colour/ink · 美術 bijutsu background art · 撮影 satsuei compositing/photography (glow, light, camera) · 編集 henshū edit · 音響 onkyō sound · 止め絵 tome-e held still · 金田パース Kanada perspective/pose (exaggerated foreshortened action pose) · 板野サーカス Itano circus (missile/swarm choreography) · 作画崩壊 sakuga hōkai "animation collapse", off-model drawings — what our review prevents.
