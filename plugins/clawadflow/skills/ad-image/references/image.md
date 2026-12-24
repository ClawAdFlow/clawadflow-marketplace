# image
One still image from a prompt, optionally shaped by a reference photo, with a clean type layer.

Tools: `get_model_params`, `estimate_generation`, `generate_image`, `check_job`, `load_image`, `crop_image`.

Steps
1. Pick the model. `local-zimage-turbo-v1` is the neural model: a photographic scene from the prompt, then headline and call to action are set as real type on top, so text is always spelled correctly. `local-card-v1` is a fast template card.
2. Write the prompt as a scene: subject, surface, light, mood, camera. Do not put the headline in the prompt; use `headline` and `cta`. Set `text_layer: false` for a picture with no type. In a Vietnamese headline join the syllables of a word (cà phê): a no-break space (U+00A0) keeps two words on one line, one line break sets where the second line starts, and without them a line ends after a comma where it can.
3. `ratio` is `1:1`, `9:16` or `16:9`. Use `crop_image` afterwards for `4:5`.
4. To stay close to a product photo, pass `reference` (an image asset id) and `reference_strength` 20 to 90. Higher keeps more of the original. The model redraws the scene, so fine label text does not survive: put exact text in the type layer or use `render_html_image` over the photo.
5. `logo` (an owned image asset) is placed on the type layer.
6. After the job succeeds, call `load_image` and check the picture before showing it to the user.

Checks
- Hands, faces and product shape look right.
- No invented brand names or prices in the scene.
- Claims in the headline come from the user. If the workspace has a brand kit (`list_brands`), they are among its approved claims.
