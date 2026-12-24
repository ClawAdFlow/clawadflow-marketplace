# dub-video
A draft dub of a spoken video between Vietnamese and English, for a human to review.

## Steps
1. `get_model_params` for local-dub-v1 to confirm it is available, and `estimate_generation` with operation media.dub.
2. `dub_video` with asset_id and language (vi or en). Useful options: keep_original (0 to 0.6, how much of the old sound stays underneath), keep_terms for brand and product names that must not be translated, voice from `search_voices`.
3. Poll `check_job`. The result lists every line: source text, translated text, how long it took to say and whether it was sped up or overruns its slot.
4. Show the user the translated lines before anything is published. Fix a bad line by editing the text and making that sentence again with `generate_voice`, then `add_audio_to_video`.
5. Add captions in the new language with `add_subtitles` if wanted.

## Limits
Machine translation, a synthetic voice, no voice matching and no lip sync. Files up to 3 minutes. Names, numbers and claims must be checked by a person who speaks the target language. Save fixed pronunciations with `add_speech_pronunciations`.
