# decode-ad
What an existing ad shows and says, as evidence with timestamps.

Tools: `get_upload_url` or `upload_asset`, `decode_ad`, `check_job`, `transcribe`, `extract_frames`, `create_test_brief`.

Steps
1. Bring the ad into the workspace. Use rights `reference_only` for someone else's ad: it can be studied but not reused in outputs.
2. `decode_ad` with `params: {"asset_id": "...", "goal": "..."}`. `local-evidence-asr-v2` adds a speech transcript; `local-evidence-v1` reads on-screen text only.
3. Show `decode.report` first, in the user's language (`en` or `vi`): what the ad says, which parts it has and lacks, what works, and two or three things to test with the reason. The advice covers only what is missing: do not add ideas for parts it already has. The evidence items (frame text, transcript segments with times) are there to check it; do not paste them as the answer. Text written by a language model is marked unverified.
4. Turn what you learned into an original test with `create_test_brief`: pass this job's id as `decode_job`. It needs no brand kit.

Limits
- The decoder cannot know how an ad performed. Never state or imply a competitor's results.
- Copying a competitor's wording, footage or likeness is not allowed; describe the structure and write new material.
