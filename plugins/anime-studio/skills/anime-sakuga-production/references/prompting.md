# Prompting: style bible, sheets, keyframes, shots

Sources: makevoid/claude-make-an-anime (prompts.md, staging-and-review.md, example style bibles), anime-mj (genre/aesthetic vocabulary), Higgsfield `/character-sheet` workflow.

## Quality directive

Open briefs (and sub-agent briefs) with: *"This asset belongs to a high-quality anime production with television-broadcast polish: on-model characters, clean expressive acting, deliberate composition and purposeful camera work. Every frame should be worth pausing on."*

## Style bible (one paragraph, reused verbatim in every image prompt)

Define: medium (cel-shaded 2D TV anime, painted backgrounds) · line (thin clean lineart, weight on silhouettes) · shading (one or two cel tones + soft highlight, rim light) · eyes/faces (proportion, realism level) · palette anchors in hex per recurring light (streetlight, dusk, neon, the mandatory colour) · backgrounds (painted, detailed, atmospheric depth) · lighting (motivated sources) · what to avoid (3D render look, photoreal, chibi, text, logos, watermarks).

Example from a real production (martial-arts short): *"Modern theatrical sports-anime film look: realistic adult anatomy, confident hand-drawn ink lines with varied weight, crisp two-tone cel shading with hard warm rim light, rich painted backgrounds with atmospheric depth, warm golden-hour palette of amber, rose and dusty blue. Weighty, believable poses, no energy blasts, no glowing auras. Composed like a film still. Not moe, not chibi, not 3D, not photoreal, no text, no captions, no logos, no watermarks."*

In **motion** prompts use only a short style sentence plus *this shot's* light and place. Pasting the full multi-palette bible into a video prompt invites colour transitions mid-shot.

## Describe traits, never names

Studio/artist/franchise names risk IP violations (contest rules forbid them) and can summon an actual copyrighted character. Translate the look:

| Instead of… | Write traits like |
|---|---|
| a famous pastoral-fantasy studio | soft watercolour backgrounds, warm natural light, rounded gentle faces, lush hand-painted foliage, nostalgic calm |
| a modern action studio | sharp angular lineart, high-contrast shadows, dynamic foreshortening, heavy impact frames, desaturated palette with saturated accents |
| a sky-and-light romance director | hyper-detailed photographic-feel backgrounds, lens flare, glowing skies at dusk, light shafts, wistful mood |
| 80s/90s cel anime | cel-shaded, film grain, slightly soft focus, limited palette, painted cel look, VHS warmth |
| shounen | bold, dynamic poses, speed-line energy expressed by camera and cut, intense expressions |
| seinen | mature proportions, restrained acting, moody lighting, detailed linework, dramatic shadows |
| shoujo | soft lighting, elegant lines, pastel accents, expressive eyes |

Also never describe an object by a famous character's colour/shape: describe the generic object.

## Character sheets (settei)

Use Higgsfield's `/character-sheet` workflow (`get_preset_instructions` preset `/character-sheet`), Anime route (`anime/sheet.txt`, Seedream 5.5, 16:9, 2K). It casts the character first (age, build, hair, eyes, one distinctive feature), then draws a front/back/portrait sheet; looks (injured, running gear, rain-soaked) are variations attached to the approved sheet.

- One run per character per age; same session of prompts for the whole cast so they share a style; state what tells similar characters apart.
- Original characters only. Review the whole cast on one board: face first, then anatomy, outfit, style consistency.
- Approve → save as an **Element** (`elements_create`), then reference it in prompts as `<<<element_id>>>`.
- A fix is a new version; keep rejected ones for comparison.
- Recurring locations get a location sheet (no people) so every shot there reuses layout, props and light. Location sheets should say where doors lead and what is visible through them.

## Keyframes (composed first frames)

Structure:
1. Style paragraph.
2. Shot size and angle ("medium close-up, slightly low angle, 35mm feel"), subject placement in % of frame, facing direction, eyeline.
3. Pose at the **first frame** of the action, expression, hands.
4. Set, props, light sources with direction and colour, time of day. "One painted image with the character and the world drawn together"; which side of the body the light falls on; something out of focus in the foreground.
5. Space for overlays (subtitle band).
6. Exclusions: no text on screens or signs (screens show a soft blank glow), no extra people.

Reference images: say which is which ("the girl from image 1, the crossroads from image 2"). Put the most important reference first; models weigh the first images most.

End frames: only when the end state must survive (a landing spot, who holds the prop, a head turn that finishes to camera, distance travelled). Make the end frame as an edit of the start frame that changes only the action; otherwise the model reframes the camera. Pinning endpoints does not constrain the middle.

Difficult perspective / staging: write real dimensions and their consequence ("the rail is above her head; she stands upright"). Describe a reaching body as a connected chain (torso → shoulder → elbow → wrist → hand; hips → knees → feet). For a jump, leave headroom for the apex.

## Video shot prompts

Structure:
1. Identity + short style sentence ("hand-drawn 2D anime; the same character as in the image").
2. What happens as 2–3 **timed** beats ("0–1 s: she plants her foot; 1–2.5 s: she pushes off…").
3. Secondary/ambient motion (hair, scarf, rain, light flicker).
4. What must stay unchanged (face on-model, outfit, background layout, light).
5. Exclusions (no text, no extra people, no new props, no scene change) + "one continuous take, no cuts".
6. Camera block, separate:

```
Camera: very slow push-in, no rotation; from medium shot, girl at right third; to medium close-up on her face; hold 0.5 s, push 0.5–3 s ease-in-out, settle before the cut; eyes stay on the upper third, horizon level; shallow depth of field.
```

For a run: one runner in side view, the camera travels beside at her speed, "the whole world rushes past behind her the entire time: near objects whip through the foreground, mid-ground slides, far background drifts slowly — strong layered parallax". Name something large nearby (a fence, parked cars) so the eye sees it pass. The keyframe should already look like a moving camera (foreground smeared horizontally).

For a physical task write the object's full path, not just the result ("the can rolls left, off the kerb, under the car").

Sound-only events stay out of the visual prompt: naming a horn or a buzzer can make the model draw one.

## Retake fixes that worked

| Symptom | Fix |
|---|---|
| Face drifts off-model | shorter shot, less motion, add end frame, re-attach sheet as first reference |
| Invents text/letters | remove every quoted word from the visual prompt; "screens show a soft blank glow"; "no text anywhere" |
| Camera ignores the move | simplify to ONE named move and restate the end framing ("moves forward and slightly down, never up" + concrete end frame) |
| Hidden cut mid-shot | "ONE CONTINUOUS TAKE, no cuts, no change of shot"; shorten |
| Does the action too early | time it explicitly ("only in the last half second does she…") |
| Good until a defect at the end | trim the clip in the edit instead of regenerating |
| Pasted-on look | repaint as one image with world + character; name light on the body; add foreground overlap |
| Runner on a treadmill | camera must travel; single runner; stronger parallax words; end frame further along the same place |
| Colour shifts mid-shot | remove extra palette names from the motion prompt; name only this shot's light |
