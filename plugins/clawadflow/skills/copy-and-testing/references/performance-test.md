# performance-test
Read authorised ad results and plan the next test.

Tools: `get_metrics_dictionary`, `get_ad_performance`, `list_learnings`, `create_test_brief`.

Steps
1. `get_metrics_dictionary` defines CTR, CPC, CPM, CVR, CPA and reported ROAS, and says when a value must be shown as empty.
2. `get_ad_performance` summarises the reports the owner imported, grouped by platform, account, currency and attribution setting. Never add up metrics across different currencies or attribution settings.
3. `list_learnings` returns conclusions saved from finished, pre-registered experiments.
4. `create_test_brief` writes the next test: one variable, a hypothesis and two variants next to the control. It needs no brand kit.

Limits
- Only data the owner imported is available. There is no competitor performance data.
- This server cannot change budgets, bids or campaigns.
