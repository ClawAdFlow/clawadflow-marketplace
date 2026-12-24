# brand-and-budget
Keep work on brand and inside a campaign budget: themes, budget projects, saved workflows, pronunciations.

## Brand theme (optional)
No tool needs a brand. Make what the user asked for first; set up a theme when they want their own colours, fonts or logo.
1. `get_theme` shows the saved one. If there is none and the user has a website, `scan_brand_site` proposes colours, fonts and logo candidates and `save_brand_kit` stores what the user approved. Or save what the user tells you with `update_theme` and data such as {colors:{primary:"#ea6000"}, fonts:{heading:"Montserrat"}, logo_asset_id:"..."}.
2. Use the colours and fonts in HTML renders, and the logo with `overlay_images` or the logo parameter of `generate_image`.
3. Claims and tone live in the brand kit (`list_brands`, `update_brand`), not in the theme.

## Budget project
1. `create_budget_project` with a name and, if the user gave a ceiling, credit_limit.
2. Pass its slug as budget_project on every generate and edit call. A call that would pass the limit is refused before it runs.
3. `list_budget_projects` shows spent, pending and remaining credits; with a slug it lists the jobs and their files.
4. `assign_to_budget_project` moves earlier jobs in or out.

## Reuse
- After a piece of work went well, offer to keep the recipe with `save_workflow`. `find_workflows` lists workspace workflows first.
- A word the voice says wrong: `add_speech_pronunciations`, then make the line again.
