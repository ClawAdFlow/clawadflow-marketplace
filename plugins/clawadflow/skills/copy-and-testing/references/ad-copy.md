# ad-copy
Ad text variants with a hypothesis each, with the risky claims marked.

Tools: `generate_copy`, `get_job`, and `list_brands` when the workspace has a brand kit.

Steps
1. `generate_copy` with `params`: `brief` (product, offer, proof), `audience`, `platform` (`facebook`, `instagram`, `tiktok`, `youtube`, `google`, `zalo`), `language`, `variants` 2 to 6. A brand kit is optional: when there is one that fits, `brand_version_id` adds its tone and approved claims.
2. The result has `variants` with hook, headline, primary text, CTA and hypothesis, and `compliance_flags` for risky wording (guarantees, cures, income promises, time-bound results) and for promises the brief does not make (free, discount, gift, deadline, speed, delivery, proof, popularity, sustainability, health effect). Each flag has `why` in English and Vietnamese.
3. The card shows every version by itself. Read the words with `get_job`, which opens no second card, and do not write the versions out again or reword them where the person sees the card.
4. `get_job`, `show_job` and `check_job` repeat the flags in their text as warnings, numbered by version. Show flagged lines to the user with the reason. Do not silently rewrite a claim into another unverified claim.

Checks
- Prices, discounts and numbers come from the brief, never from the model.
- Each variant tests a different angle, not a reworded copy of the same one.
