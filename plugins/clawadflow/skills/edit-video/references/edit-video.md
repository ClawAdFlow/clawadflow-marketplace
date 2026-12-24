# edit-video
Change footage that already exists without regenerating it. The original asset is never modified.

Tools: `trim_video`, `scale_video`, `extract_frames`, `merge_media`, `add_subtitles`, `transcribe`, `check_job`.

- Cut a section: `trim_video` with start and end in seconds. Works on voice files too.
- Change the frame: `scale_video` with ratio (9:16, 1:1, 16:9, 4:5) and mode crop (fill the frame, lose the edges) or pad (keep everything, add bars in pad_color).
- Stills: `extract_frames` with count (evenly spaced) or timestamps. Up to 8 per call.
- Join clips: `merge_media` with 2 to 8 video_ids in order. Clips are fitted to one frame size; total length up to 180 seconds.
- Add narration or music you own: `merge_media` with audio_id and audio_mode replace or mix (original_volume 0 to 1).
- Captions: see the captions workflow.

Each call returns a job. Poll `check_job`; the new asset is in result.asset. Chain edits by passing the new asset id to the next tool.

## More edits
- `stitch_clips` and `cut_and_reframe_video`: cut time ranges and join them in one job, with a new frame shape.
- `overlay_images`: logo or watermark on a video or image.
- `add_audio_to_video`, `mix_audio`, `clean_audio`, `analyze_audio`: see the audio workflow.
- `increase_frame_rate`: smoother motion or 2x and 4x slow motion for clips up to 20 s.
- `remove_background` and `resize_image` for stills.
- `dub_video`: see the dub-video workflow.
