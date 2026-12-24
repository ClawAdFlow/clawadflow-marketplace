# reels
Short vertical clips cut from a long recording (a talk, a livestream, a podcast), each starting and ending on a sentence.

Tools: `get_upload_url`, `confirm_upload`, `find_highlights`, `check_job`, `make_reel`, `create_caption_project`, `get_caption_project`, `update_caption_project`, `render_caption_project`, `extract_frames`, `load_image`.

Steps
1. Get the recording into the library: `get_upload_url` then `confirm_upload`. MP4 up to 100 MB and 20 minutes.
2. `find_highlights` reads it once (4 credits) and returns a job. Follow it with `check_job`. Its result lists suggestions: start, end, the pause at both cuts, the opening and closing sentence, the text and the reasons for the rank.
3. Show the suggestions to the user with their opening sentences and let them choose. If they only asked what is worth cutting, stop here: nothing has been cut.
4. For each chosen passage, `make_reel` with its start and end (2 credits). With snap on, each cut moves into the nearest pause; the result says by how many milliseconds.
5. Check the crop: `extract_frames` on the reel, then `load_image`. There is no face tracking. If the speaker is out of frame, run `make_reel` again with fit pad.
6. Caption the reel: `create_caption_project`, read it with `get_caption_project`, correct with `update_caption_project`, then `render_caption_project`. The first line and the last line of the transcript show whether a word was clipped at either cut.
7. Tell the user what you could not check, for example whether the passage needs context from earlier in the recording.

Limits
- Ranking uses fixed rules: how the passage opens, whether both cuts fall in a pause, pace and length. It does not predict views and says so in the result.
- A cut marked mid-speech has no pause to hide in. Prefer another passage, or widen the range by a sentence.
- A reel is at most 180 seconds. A long recording can be transcribed, searched and cut; every other edit tool works on clips up to 3 minutes.
- Passages are chosen from the transcript, which is machine output. Read each one before cutting.
