# Google Ads diagnostics

Use `list_google_performance` with the matching `breakdown`, without `level`.

| Request | Breakdown |
| --- | --- |
| Search, Shopping, or Display impression share | `search_visibility`, `shopping_visibility`, or `display_visibility` |
| Search keyword Quality Score | `search_keyword_quality` |
| Search performance by hour or weekday | `search_hour` or `search_day_of_week` |
| Demand Gen networks and surfaces | `demand_gen_network` |
| Video ad formats | `video_format` |

Explain Google's share bounds as below 10% (`0.0999`) or above 90% lost
(`0.9001`). Missing values are unknown. Quality Score is current. Hour and
weekday buckets use the account timezone. Account for repeated weekdays in
the period. Show video metrics only where Google returned them.

- **Change history.** Use `list_google_campaign_changes` for one campaign.
  Events show supported field changes over 30 days. Status shows the latest
  change per resource within 90 days. Use PMax history for PMax budget or
  asset associations. Google caps a query at 10,000 rows.
- **Shopping eligibility.** Use `list_google_shopping_products` for the selected
  Standard Shopping campaign and follow its cursor. A Merchant Center feed
  audit requires Merchant Center access.
- **Experiment results.** Use `list_google_experiments`. Use the effect estimate,
  margin of error and p-value if returned. Missing statistics cannot establish
  a winner. The exact experiment ID yields arm splits and campaign IDs. Use
  the treatment's in-design campaign ID when preparing a system-managed schedule.
