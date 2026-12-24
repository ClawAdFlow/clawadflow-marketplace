# motion-graphics
Pixel-exact images and short animations written as HTML and CSS: social cards, price tags, kinetic type, charts, end cards.

Tools: `draft_video`, `show_html_preview`, `render_html_image`, `render_html_video`, `create_template`, `render_template`, `merge_media`.

Quick start from a brief
- `draft_video` with a `brief` has a text model write a scene plan, lays it out as animated text and pictures, and saves a video project with one still per scene. It is not generated footage. A headline the user wants word for word goes in quotation marks; no-break spaces and one line break inside it are kept.
- Change it in words: call it again with `project_id` and `changes`. Preview with `show_html_preview` and the `project_id`, then `render_video_project`.
- Figures that are not in the brief are left out. Put prices and numbers in the brief yourself, and read every line before publishing.
- Editing the page by hand ends the draft: later changes are then made by hand too.

Writing the page
- Give the root element the exact `width` and `height` you request. The default page has zero margin.
- The page has no network and no file access. Fonts: use system fonts (Arial, Helvetica, Georgia, Menlo) or embed a font as a data: URI. Remote fonts, images and scripts will not load.
- Embed workspace images with `{{asset:ASSET_ID}}` as the `src`; up to 6 per page.
- Inline `<style>` and `<script>` are allowed.

Animation (render_html_video)
- Use CSS animations, transitions or the Web Animations API. Each frame is rendered by seeking every animation to the frame time, so playback is smooth and repeatable.
- For script-driven motion, define `window.renderFrame = function (seconds) { ... }` and draw the state for that time. Do not rely on timers or `Date.now()`.
- `duration` 1 to 15 seconds, `fps` 12, 24 or 30, frame up to 1920x1080 with even sides. The video has a silent audio track; add sound with `merge_media`.

Reuse
- `create_template` saves the HTML with named `{{placeholders}}`; `render_template` fills them. Values are escaped as text.
