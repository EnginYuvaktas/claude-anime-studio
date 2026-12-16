# Higgsfield: which tool for which job

Checked 2026-12-16 with `models_explore` and `get_preset_instructions`. Models and prices change: re-check with `models_explore action:get` before a production and record surprises in `lessons-log.md`. Never silently swap a model or quality setting; ask.

## Image

| Job | Tool / model | Notes |
|---|---|---|
| Character sheet (anime) | `/character-sheet` workflow → Anime route, `seedream_5_5`, 16:9, 2K | casting read → sheet → looks as variations |
| New illustrated character from text | `nano_banana_2_1` | Higgsfield's pick for cartoon/illustrated characters |
| Keyframe edited from sheets | `seedream_5_5` (keeps untargeted content unchanged), `nano_banana_pro` (14 refs), `gpt_image_2_6` (16 refs) | test which keeps the style best on our sheets |
| Cinematic still / concept | `cinematic_studio_2_5`, `soul_cinematic` | |
| Locations | `soul_location` or a keyframe model with no people | |

Elements: approved characters/locations become Elements; put `<<<element_id>>>` in `params.prompt` (never in medias). Supported by GPT Image 2.6, Nano Banana Pro/2, Seedream 4.5/5 lite, Cinema Studio image 2.5, Cinema Studio Video 2/3.0, Seedance 2.0, Kling 3.0 (Kling 3.0 needs an explicit start_image).

## Video

| Shot type | First choice | Why |
|---|---|---|
| Most shots from an approved keyframe | **Seedance 2.5** (`auto`), mode `omni_reference`, `start_image` (+ `end_image`), character sheet as `image_references` | start/end pinning, up to 30 refs, multi-shot continuity, 4–30 s, video_extension |
| Anime from text alone | **Kling 4.5 Preview** | Higgsfield routes text-only anime here; 3–45 s; not for reference images |
| Cinematic camera + genre | **Cinema Studio Video 3.0** (`genre: action`), 4–15 s | the tool the user wants to learn; compare in the style test |
| Sakuga motion you can perform or previz | **Genjutsu** (`hf_mult_motion_control`), Lite ≤15 s | a reference video's motion drives the character from our sheet/keyframe |
| Restyle filmed/3D footage to anime | Genjutsu Styles: **CG Anime**, Pixel Anime (`get_presets source:genjutsu category:genjutsu-styles`) | motion, camera and framing stay as filmed |
| Cheap native-audio drafts | MAGI-2 (1080p only, slower) | |

**Drafts first.** Seedance 2.5 `draft: true` / 480p, Kling 4.5 480p draft → review → finalize with `draft_job_id` (1080p/4K). A draft must be finalized within its expiry (Seedance 7 days; a Kling preview once expired after **one hour**): note the expiry and decide promptly. Production approval is not approval to finalize every draft; ask per shot or per wave.

Seedance durations are whole seconds ≥4: a 3 s shot is a 4 s generation trimmed in the edit. Plan durations around that.

Seedance reference mode cannot pin an end frame; use start/end mode when the ending matters.

## Audio and edit

- `/sfx` workflow: SFX placed on a finished video's frames, Epidemic Sound library or generated, mixed and mastered.
- `generate_audio`: music (instrumental score by beats), effects. Contest: all audio must be AI-generated (check rules).
- `/dubbing`, `sync_so` lip-sync, `voice_change` if dialogue is added.
- **Editing Room** (`prepare_editing_room`, `editing_room_*`): cut inside Higgsfield so edits count as Qualifying Higgsfield Edits; `/video-montage` or `/video-editing` workflows for assembly.
- `upscale_video` / `/higgsfield-enhance-video` for the final 1080p pass.

## Field facts from the Mira & Kubi production (our Mira & Kubi series, 15–16.12.2026)

- The Claude Code connector **refuses `use_unlim`** since 15.12. Free (Unlimited) generation runs in the Higgsfield web panel: Create `/ai/video?model=seedance_2_5`, Extend `?model=seedance_2_5_extend` (Direction: Sequel; output is only the new part), Edit `/ai/video/edit?model=seedance_2_5_edit`. Turn "Unlimited generation" ON before every Generate (it starts OFF on a fresh load and on the Extend tab) and check the button shows Unlimited, never credits. One Unlimited job at a time per account.
- Panel References mode has no start-frame slot: continuations go through the Extend tab.
- Prompts go into the panel field with JS `execCommand('insertText')`, never typed key by key (it freezes the tab). Clear old @element chips first.
- Unlimited 480p queue: ~20 min, at busy times 20–40 min per clip. Poll every 60 s; don't screenshot while waiting.
- Audio references: ≤ 30 s in total per job (three speakers ⇒ 9–10 s voice cuts).
- `video_edit` keeps the input video's sound: mute the video first if you only repair the picture.
- Pick the NEWEST element card when older duplicates with the same name exist.

## Cost discipline

- `estimate_video_cost` / `estimate_image_cost` before every wave; report the total and the retry pool to the user.
- One test of each model on the same keyframe beats ten blind generations.
- Batch independent jobs (`generate_image_batch`, `generate_video_batch`), wait with `jobs_wait`, show with `show_generation_by_ids`.
- Unlim/free generations only when the user asks (`use_unlim: true`).
- Keep every take in the Contest Project; rejected takes are evidence for the lessons log.
