# static-ads
Static ad images in two layers: a picture with no text, and the copy drawn on top. One recipe gives every size, headline and language.

Tools: `generate_image`, `list_ad_placements`, `create_static_ad`, `get_static_ad`, `update_static_ad`, `create_static_ad_variants`, `render_static_ad`, `check_job`, `create_test_brief`. For a user who wants their own colours and logo: `get_theme`, `scan_brand_site`, `save_brand_kit`.

Steps
1. Picture layer. Use the user's product photo, or `generate_image` with a prompt that asks for no text, no logo and empty room where the copy will sit. Never put words in the picture.
2. `list_ad_placements` for sizes, layouts and the length of each line. `create_static_ad` with the picture, the copy and a layout. Pass product_id when there is one so numbers are checked against verified facts.
3. Read claim_flags and checks in the answer. A flagged number or strong claim goes back to the user; do not swap it for another unverified claim. Fix contrast, crop or font warnings with `update_static_ad`.
4. Testing: `create_static_ad_variants` with mode headline (new headlines) or language (you supply the translation of every line). One thing differs per set.
5. `render_static_ad` with the sizes wanted, include_variants for the whole set and max_credits as a ceiling. It needs confirm_claims: true only when the user has confirmed the flagged lines. One job per image; poll each with `check_job`.
6. Record the test with `create_test_brief` so results can be judged later.

Brand, only if the user wants it
- An ad needs no brand: without a theme it is drawn in neutral colours. Do not ask the user to set one up before making the ad.
- A saved theme (`get_theme`) is used by itself. When the user wants their own colours and has a website, `scan_brand_site`, show the proposal (colours picked by frequency are guesses), then `save_brand_kit` once the user agrees and confirms the brand is theirs. Ads made before take the theme at the next render.

Checks
- The picture has no baked-in text, so a new size or language never needs a new picture.
- Another format is another placement in `render_static_ad`, which lays the ad out anew. Do not resize, crop or pad a finished ad: that leaves bars or cuts the copy.
- One variable changes between variants.
- Headline under 8 words where possible; long ones are shrunk to fit.
- A headline of two lines breaks after a comma where it can. Without a comma it may split a Vietnamese word ("chậm / rãi"): join the syllables of each word with a no-break space (U+00A0), or put one line break where the second line should start, with about 20 characters a side at most.
- The supporting line (`sub`) follows the same rule, but takes no line break of its own: it wraps differently in every size. Join the syllables of a word that must not be split ("bán kính") with a no-break space.
- A font that is not installed on the server is replaced by a system font; the ad says so in checks.
