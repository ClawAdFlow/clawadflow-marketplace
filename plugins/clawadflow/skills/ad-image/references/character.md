# character
A saved Character: a name, a written description, a reference image and a preferred voice, reused across images and voice-overs.

Tools: `create_character`, `update_character`, `list_characters`, `delete_character`, `generate_image`, `generate_voice`.

Steps
1. Make or upload the reference image and get the user's approval of it.
2. `create_character` with `name`, `description` (looks, clothes, age range, style), `image_asset_id` and optionally `voice` (`model_id`, `voice`, `language`).
3. Use it: `generate_image` with `character_id` adds the description to the prompt and uses the reference image to guide the picture. `generate_voice` with `character_id` uses the saved voice.

Limits
- Guidance from a reference image keeps overall look and colours, not an exact identity. Faces drift between images; show results to the user.
- Only use photos of real people who agreed. A character can use a copy of the user's own voice (`clone_voice`, confirmed by that person in the web app), never someone else's.
