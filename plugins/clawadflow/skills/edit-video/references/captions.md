# captions
Captions on a video that can be corrected and restyled without transcribing again, or just the transcript.

Tools: `list_caption_presets`, `create_caption_project`, `get_caption_project`, `update_caption_project`, `render_caption_project`, `export_captions`, `transcribe`, `add_subtitles`, `check_job`, `extract_frames`, `load_image`.

Steps
1. Look at the video first: `extract_frames` at two or three moments, then `load_image`. If captions are already burned into the picture, say so and stop: a second layer on top is unreadable.
2. `list_caption_presets` shows the styles. Pick one with the user, or keep classic.
3. `create_caption_project` with the video. It transcribes with a time for each word (4 credits). If the user has a subtitle file, pass its text as srt and nothing is transcribed.
4. `get_caption_project` until status is ready. Read every line. Names, numbers and brand terms are where the speech model goes wrong.
5. Fix with `update_caption_project`: edits for single lines, replace for a term that is wrong everywhere, words_per_caption to regroup. All free.
6. `render_caption_project`. The first finished render of a project costs 4 credits; the next 20 are free.
7. Check the result: `extract_frames` on the new video at five or six moments with speech, then `load_image`. Look for a line over the speaker's face, a line cut by the frame edge, and a line that stays up across a scene change.
8. A wrong word found now is step 5 again, then a free render. `export_captions` gives the lines as srt or vtt for uploading next to the video.

Limits
- The transcript is machine output. Tell the user to check it before publishing.
- Videos up to 10 minutes. For a longer recording, cut a reel first (workflow reels).
- Word-by-word styles (karaoke, spotlight, brand) use the measured word times. A line that was typed, imported or edited has its word times spread evenly inside the line.
- Vietnamese and English are transcribed. Other scripts can be captioned from a supplied subtitle file if the font on this machine covers them.
- `add_subtitles` still exists for a one-step white caption with no editing (8 credits). `transcribe` alone returns the words.
