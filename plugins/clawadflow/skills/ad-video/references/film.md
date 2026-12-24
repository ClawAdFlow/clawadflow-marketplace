# film
A multi-shot piece planned first, produced shot by shot, then assembled.

Tools: `create_film_project`, `update_film_project`, `get_film_project`, `list_film_projects`, `generate_ad_video`, `generate_video`, `render_html_video`, `generate_voice`, `render_film_shots`, `show_film`, `assemble_film`.

Steps
1. Plan: `create_film_project` with `name`, `brief`, `ratio` and `shots` (each with `title`, `prompt`, optional `narration`). Show the plan to the user. Planning costs nothing.
2. After approval set `status: "approved"` with `update_film_project`.
3. Storyboard: `render_film_shots` with `what: "storyboard"` draws one still per shot. Show them with `show_film` and agree on the look while changes are cheap. Redraw one with `shot_numbers`. Changing a shot's prompt drops its old still.
4. Clips: `render_film_shots` with `what: "shots"` starts each clip from its still; a shot whose still is being drawn waits for it. Or make a clip with any video tool (a still's asset id works as image input of `generate_cloud_video`) and attach it: `update_film_project` with `shots` carrying `asset_id` per shot.
5. Optional narration: one voice file for the whole film in `narration_asset_id`.
6. `assemble_film` joins the shots in order at the project ratio and mixes the narration. Poll `check_job`; `get_film_project` shows the final asset.

Limits
- Up to 12 shots and 180 seconds in total.
- Shots are joined with straight cuts.
