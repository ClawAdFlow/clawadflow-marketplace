# voiceover
Narration from a script, in Vietnamese or English.

Tools: `search_voices`, `generate_voice`, `check_job`, `merge_media`.

Steps
1. `search_voices` lists the voices that can run now, by language and model.
2. `generate_voice` with `params`: `text`, `language`, `voice`, `speed` (0.85, 1 or 1.15). Vietnamese neural voice is `local-vieneu-v3`; the system voice `local-say-v1` is for drafts.
3. Keep one script under 1500 characters (800 for English). Split longer scripts into parts and generate each.
4. To lay narration over a video, call `merge_media` with `video_ids: [video]`, `audio_id` and `audio_mode: "replace"` or `"mix"`.

Checks
- Numbers, product names and foreign words are spelled the way they should be read.
- The user's own voice: `clone_voice` with recordings they made and uploaded themselves (10 seconds or more in total, rights owned). It only files the request; that person confirms in the web app under Team & voices. Then `list_cloned_voices` gives the `voice` to pass. Never copy anyone else's voice.
