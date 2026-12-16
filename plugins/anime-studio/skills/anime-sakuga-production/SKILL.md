---
name: anime-sakuga-production
description: Produce a short Japanese-style anime film (30–120 s) on Higgsfield, from story to finished cut, without repeating known mistakes. Covers the whole studio pipeline (story, script, e-konte storyboard, character settei, keyframes, shots, sakuga moments, edit, score, SFX, review) plus the Higgsfield model and tool choices, credit budgeting, and a pitfalls log learned from earlier anime productions. Use this whenever the user works on an anime, sakuga, AI animation short, animated contest entry (e.g. Higgsfield Runtime Sakuga), anime character sheets, anime shot prompts, anime camera direction, or asks why an AI anime shot looks fake, off-model or pasted together — even if they only ask about one step such as "write the shot list" or "this clip looks wrong".
---

# Anime sakuga production

Turn a story into a finished anime short that holds up frame by frame: characters stay on-model, every shot is composed and camera-directed like good TV anime, one or two sakuga moments carry the film, and the sound sells every cut.

This skill is mostly **lessons**, not code. Its references distil what earlier productions learned the expensive way (makevoid/claude-make-an-anime, anidoodle, LottieFiles motion-design, anime-mj) and what we learn ourselves (`references/lessons-log.md`). Read the relevant reference *before* spending credits on a step: a failed generation costs time and money, reading costs neither.

Talk to the user in their language (often Turkish). Explain the why of each tool choice briefly: the user is learning the craft and the tools, and wants a teacher as well as a crew.

## The crew (roles you play)

| Japanese stage | Role | Output |
|---|---|---|
| 企画 kikaku | Producer + rules checker | schedule, credit budget, contest checklist |
| 脚本 kyakuhon | Writer / screenwriter | story, beat sheet, script |
| 絵コンテ e-konte | Storyboard artist | shot list with framing, camera, timing |
| 設定 settei | Art director / character designer | style bible, character & location sheets, palette |
| 演出 enshutsu | Director | keyframe and shot prompts, continuity |
| 作画監督 sakkan | Animation director (QA) | accept / retake each clip against the review record |
| 撮影 satsuei | Compositing | light, glow, grade consistency, titles/subtitles |
| 編集 henshū | Editor | cut, pacing, seams |
| 音響 onkyō | Composer + sound designer | score by beats, SFX, mix |
| — | Teacher | explains each choice to the user |

The user is the chief director: they approve story, style and every paid stage, and they do the posting/submission themselves.

## Workflow and gates

Stop for the user's approval at each ◆. No paid generation before the plan is approved.

1. **Rules first.** Read `references/contest-checklist.md` when the film is a contest entry. Confirm the mandatory element, length window and what counts as an allowed asset.
2. **Story → beats → shots.** Read `references/anime-craft.md`. Write the one-sentence premise, the beat sheet, then the e-konte shot list (shot size, camera move, seconds, what the audience must read, the sound). Mark the 1–2 sakuga moments. ◆
3. **Style bible + settei.** Read `references/prompting.md`. One style paragraph used in every image prompt; palette in hex; what to avoid. Character sheets via the Higgsfield `/character-sheet` workflow (Anime route), location sheets for recurring places. Save approved sheets as Elements. ◆
4. **Style lock test.** Before scaling up, make 2–3 test shots of the hardest kinds (one dialogue/close-up, one action/sakuga, one wide). Compare models on the *same* keyframe (`references/higgsfield-models.md`). Use drafts/480p first. ◆ Pick the model per shot type.
5. **Keyframes.** One composed first frame per shot, edited from the sheets; end frame only where the end state must be pinned. Review stills cheaply before animating.
6. **Shots in waves.** Opening and emotional peak first. Waves of 2 → 3–4 → rest. Each clip goes through the review record in `references/review-and-budget.md` before the next wave. Retakes inside the agreed allowance need no new approval; anything beyond does. ◆ per wave
7. **Sound.** Read `references/sound.md`. Voices and natural effects are generated WITH the picture in the same job (they keep the emotion alive; clip prompt tail "Sound: dialogue and natural sound effects only, no background music."). After the cut is locked, ONE continuous score for the whole film is composed from the beat/mood map and timecodes and ducked under speech. Add designed SFX only where the clip's own sound is missing or weak.
8. **Edit and finish.** Cut on motion or on a beat, check seams, titles/subtitles drawn as overlays (never generated), loudness, final length. Run the contest checklist again. ◆
9. **Log the lessons.** Append every mistake, surprise and working prompt to `references/lessons-log.md` (date, symptom, cause, fix, cost). This is how the skill gets smarter; do it during the work, not only at the end.

## Golden rules (the mistakes others already paid for)

1. **Plan on paper, pay in pixels last.** Every prompt, camera move and duration is written down and reviewed before a generation. Cheap previews (stills, drafts, 480p) before full renders; show options side by side and let the user pick.
2. **Consistency is the product.** One style bible, one character sheet per character, reused everywhere. A fix is a new version, never an overwrite. Never change palette lists inside a motion prompt: a list of several palettes can become an unwanted colour transition.
3. **Paint the character and the world together.** Action is never a keyed figure on green screen; it floats, shares no light, no ground contact. Name the light direction on the body and put something out of focus in front of the figure.
4. **One primary camera move per shot**, named precisely with from → to framing, speed, easing and timing. A partial arc reads as a camera operator; a full spin reads as a stunt.
5. **One runner per shot, with a camera that travels.** Two people running at each other in one wide shot becomes two treadmills. Let the cut bring them together.
6. **Effects don't sit on top of the painting.** Glows, rings, auras and speed lines read as pasted on. Sell a hit with the cut, a short jolt, a brief flash and the sound.
7. **No generated text.** Signs, screens, titles and subtitles are overlays added in the edit. Prompts say "no text, no letters, no logos"; screens show "a soft blank glow". Naming a word, a sound-making object or even an excluded object can make the model draw it.
8. **Short, single-action shots.** Give one visible action with timed beats ("0–1 s …; 1–2.5 s …"). Long takes drift off-model and do the business too early or cut mid-shot. Say "one continuous take, no cuts".
9. **Anime holds are a feature.** Anime holds drawings for 2–3 frames and holds poses for beats. Don't reject a clip for a held drawing; reject it for drift, broken anatomy, morphing backgrounds, invented props/text or a camera that ignored direction.
10. **No IP, no real people, no brands.** Never name a studio, artist or franchise in a prompt; translate the look into traits (line weight, shading, palette, lighting). See the trait table in `references/prompting.md`.
11. **Watch at normal speed with sound**, then check frames around every hit and cut. A frame board alone cannot judge pace, lip-sync or a one-frame glitch.
12. **Budget by difficulty, not by shot count.** Quiet shot ~1 take, dialogue 1–2, contact/travel/sakuga 2–3 plus start/end frames. Keep a retry pool for the pivotal shots.
13. **We design every set, prop and set-up first; the model never invents them** (Mira & Kubi ep01). List every place, recurring prop and special set-up from the script, make each a reference picture and an Element, and give every clip in that set the SAME set reference. A shot prompt that names a set or prop without its Element is not ready. (ep01: a gallery and a globe without fixed references changed in every clip; the prop with an Element stayed consistent.)
14. **Prompts follow our shot length, not the model's maximum.** A 6 s beat gets a 6 s prompt. A scene longer than the maximum is written as consecutive parts and shot by **Extend** (or previous last frame as the first frame).
15. **Same place, story continues ⇒ Extend from the previous clip.** Extended clips keep objects in place; fresh clips move them. A fresh clip only after a change of place or time, joined by a transition built from scene A's last frame and scene B's first frame.
16. **Size and wardrobe are pinned by pictures, not words.** A frame with the true sizes as the FIRST image reference fixed a character that words made huge. Wardrobe words are literal: "yellow tie" gave a necktie, "yellow hair band" worked.

Rules 13–16 come from our own Mira & Kubi series production. Higgsfield web-panel mechanics from that production (Unlimited generation, Extend, voice references) are in `references/higgsfield-models.md`.

## References (read when you reach that step)

- `references/anime-craft.md` — story → beats → shots, framing, 180° line, anime acting, sakuga moments, camera vocabulary, transitions
- `references/prompting.md` — style bible, character sheets, keyframe and video prompt structure, camera block, trait table instead of studio names, retake fixes
- `references/higgsfield-models.md` — which Higgsfield model/tool for which shot, drafts, Elements, Genjutsu motion transfer, cost discipline
- `references/sound.md` — score by beats, SFX layering, J/L cuts, levels, text timing
- `references/review-and-budget.md` — believable-motion checks, review record, budget table, production waves
- `references/contest-checklist.md` — Higgsfield Runtime Sakuga rules as a checklist
- `references/lessons-log.md` — our own mistakes and fixes; read it at the start of every session, append to it as you go
