# Writing for AI-generated animation

Our own lessons (our Mira & Kubi kids series and anime shorts — see the `anime-sakuga-production` skill). A script for AI video is also a production plan: what isn't written down gets invented by the model, inconsistently.

## Write in clip-sized beats

- One beat = one shot = one visible action, usually 3–10 s. Long scenes are written as consecutive parts that continue each other (shot by Extend in Higgsfield).
- Give each beat its length in seconds; prompts follow our length, not the model's maximum.
- Mark which beats continue the previous one (same place, same moment ⇒ Extend) and which start fresh (new place or time ⇒ a transition joins them).
- Something moves in the first second. Characters or animals told to "wait" or "stand" look like a photograph: give them a small action (shift weight, turn the head, scrape the ground).
- Say who stays in the frame for the whole clip, or the main figure may run out of it.
- One runner per shot; two characters meeting is a cut, not a single wide shot.
- Write one or two showpiece moments (sakuga) at the peak; the rest is calm and readable. Target ~30 % moving-camera shots, ~70 % calm.

## List what must be designed

From the finished script, extract and hand over:
- **Characters** (with age, size relative to others, wardrobe in literal words: "yellow hair band", not "yellow tie").
- **Sets** (every place), **props** that appear more than once or matter, and **special set-ups** (portal, laser corridor). Each becomes a reference picture/Element before the first clip. A beat that names an undesigned set or prop is not ready.
- **Size anchors** where scale matters.

## Sound in the script

- Voices and natural effects are generated with the picture; write the lines and the sounds per beat.
- Write the music as a **mood map** with timecodes (calm → tension → peak → warm), not per-clip cues: one continuous score is made after the cut is locked.
- Sound-only events (a horn, a buzzer) stay in the audio column; naming them in the picture column makes the model draw them.
- Write names phonetically for voice models when they are mispronounced (e.g. "Koo-bee", "PEE-koh") and note the wrong forms to avoid.
- End jokes and reactions on a ~1 s hold; never cut on the last letter.

## Picture column rules

- Only what can be seen: action, framing, light, camera move. No feelings the picture can't show.
- No written text in the picture (signs, screens, titles are overlays in the edit).
- Keep screen direction and the 180° line consistent; props keep their state across shots.
- No real people, brands, flags or recognisable franchise characters; for contests check the rules checklist.

## Recreated scenes between real footage

- Describe the camera that filmed the real part (tripod, long lens, from a car, flat midday light), and use a real frame as the reference picture. Avoid beauty words.
- Match colour, sharpness, grain and frame rate in the edit, then look at every cut between real and generated pictures.
- Dust, smoke and water: say where it starts, how high it goes and which way it drifts, or it rises like an explosion and hides everything.
- Label the scene on screen as an illustration for its whole length.

## Kids' series

- One clear idea per episode, said in action, repeated in a callback, shown in the hero's choice.
- Short lines (≤ ~12 words), concrete words, questions to the viewer, safe resolutions, kind humour (nobody is the butt for being different).
- Recurring structure (cold open, mission, problem, discovery, home) helps children follow; vary inside it.

## Handoff

Deliver with the script: the shot-beat sheet (`templates.md`), the design list above, the mood map, the line list with speakers and durations. Then switch to `anime-sakuga-production` for production.
