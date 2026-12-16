# Lessons log

Read this at the start of every session. Append an entry the moment something surprises us: a failed generation, a model behaving differently than documented, a prompt pattern that worked, a rule we nearly missed. One entry per lesson. Promote a lesson that repeats into the main SKILL.md golden rules or the right reference.

Format:

```
## YYYY-MM-DD — short title
- Symptom: what we saw
- Cause: why (or best guess)
- Fix: what worked / what to do next time
- Cost: credits/time lost (rough)
- Promoted to: (file/section, if moved into the skill)
```

## 2026-12-16 — Skills were skipped by default
- Symptom: when asked whether to use a skill, the first answer was "not needed"; we then repeated mistakes others had already documented.
- Cause: treating skills as production tools only, not as accumulated lessons.
- Fix: check for skills and pitfall docs before a new domain; this skill was built from five repos and an article.
- Cost: time and credits on earlier projects.
- Promoted to: SKILL.md intro.

## Inherited lessons (from our Mira & Kubi ep01–ep02, 14–16.12.2026)
- Sets and props without one fixed Element changed every clip; the prop with an Element stayed consistent. ⇒ golden rule 13.
- Picture first, sound later killed the emotion and gave stop-start audio. ⇒ voices/effects in the same job; one score after the cut is locked.
- Per-scene music cues sounded like the same music repeating. ⇒ one continuous score, varied, bed ~−35 LUFS in quiet parts.
- Fresh clips in the same place moved objects; Extend kept them. ⇒ golden rule 15.
- Words made a character's size wrong; a frame with true sizes as first reference fixed it. ⇒ golden rule 16.
- ~99 % static shots felt dead; target ~30 % moving camera, ~70 % calm; people walk while they talk.
- Cutting on the last letter or mid-expression felt rushed: hold ~1 s after a joke or reaction ("End on a one-second hold of the reaction.").
- A transition stinger that sounded like a win ('ta-daa') was wrong for a scene change.
- Long rule lists pasted into short prompts made the result look cheap: keep prompts short, fill gaps only.

## Inherited lessons (from makevoid/claude-make-an-anime production trials, Dec 2026)
- A Kling 4.5 Preview draft expired one hour after completion although the schema allows 14 days: decide on drafts promptly.
- A preview model accepted queue requests but returned "API access unavailable": an accepted request is not proof of access; don't auto-resubmit.
- A two-person run in one wide shot scored as two treadmills; a single tracked runner worked.
- Asking for both likeness and strong stylisation in one prompt traded the face away; two passes (likeness, then style-only edit) kept it.
- Light drawn as a glow in the generation turned into a beam; it was drawn as an overlay instead.
- Naming a buzzer in a visual prompt made the model draw a new buzzer: keep sound-only events out of visual prompts.
- A palette list in a motion prompt caused an unwanted colour transition.
- Generated scores sometimes went near-silent for seconds or stopped early: check level over time.
