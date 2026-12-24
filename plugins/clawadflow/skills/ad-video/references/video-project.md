# video-project
A saved HTML motion composition that can be previewed, changed and rendered again.

## Steps
1. Read motion-graphics for the page rules (no network, {{asset:ID}} for workspace images, animations are seeked frame by frame).
2. `create_video_project` with name, html, width, height, duration and fps. Saving is free.
3. `preview_video_project` with a few moments in at. When the job is done, look at every still with `load_image` (the first is result.asset, the rest are in result.more_assets).
4. Fix the page with `update_video_project`. Pass expected_version so two editors cannot overwrite each other.
5. `render_video_project` for the MP4. The project keeps its latest render.
6. Add sound with `add_audio_to_video`, captions with `add_subtitles`.

## When to use a template instead
A template (`create_template`) is for one layout filled with different text many times. A video project is for one piece that goes through rounds of changes.
