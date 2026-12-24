# ad-video
A short vertical ad made in one job: storyboard, scene images, voice-over, captions, assembly.

Tools: `estimate_generation`, `generate_ad_video`, `check_job`, `extract_frames`, `load_image`, `add_subtitles`, `scale_video`.

Steps
1. `generate_ad_video` with `params`: `prompt` (product and offer), `scenes` 3 to 5, `ratio`, `language` (`vi` or `en`), `voice_engine` (`vieneu` for Vietnamese neural voice, `say` for a draft system voice, `none`), `visual` (`neural` or `template`), optional `headline` and `cta`.
2. Poll `check_job`. Progress shows the current scene. Expect about a minute for four neural scenes.
3. The result includes the storyboard, compliance flags and whether every stage is licensed for commercial use. Read `commercial_use` before telling the user the video can run as an ad.
4. Review it: `extract_frames` then `load_image` on a frame per scene.
5. Other formats: `scale_video` to 1:1 or 16:9 with `mode: "pad"` or `"crop"`.

What this is not
- It is a motion ad built from generated stills with camera moves, voice and captions. It is not generative video with moving people.
