# Google Ads account changes

Show the exact advertiser, old and new settings, and effect on enabled
campaigns before approval. Apply the unchanged preview and pass its state as
`expected_state`. If Google accepts a change without confirming it, inspect
the saved settings before another attempt.

| Change | Preview → apply |
| --- | --- |
| Conversion action | `preview_google_conversion_action_change` → `apply_google_conversion_action_change` |
| Shared or account-wide negatives | `preview_google_negative_list_change` → `apply_google_negative_list_change` |
| Existing shared daily or total budget | `preview_google_budget_amount_change` → `apply_google_budget_amount_change` |
| Portfolio, seasonality, or data exclusion | `preview_google_bidding_control_change` → `apply_google_bidding_control_change` |

- **Conversion actions.** Read `list_google_conversion_settings` with
  `kind=actions`. Show the name, type/category, primary status, counting,
  currency, value and attribution being set or changed. Primary status can
  affect bidding and reporting. A saved action still needs a tag or event source.
  Handle manager-owned actions in the conversion owner's Google Ads account.
- **Negative lists.** New lists start detached. Name the list, exact keywords
  and match types, and the keyword count for attachment changes. Use
  `list_google_campaign_criteria` with `view=shared_set_criteria` for list contents.
  For account-wide delivery changes, page through `list_google_campaigns`.
  Show enabled and paused campaigns, and explain which exclusions the change
  adds or removes. Stop before approval if the inventory is unavailable.
- **Budgets.** Show the period, account currency and amount change, plus every
  campaign using the budget and its status. An enabled campaign may spend
  against the new amount.
- **Bidding controls.** Create a detached Target ROAS or Maximize Conversion
  Value portfolio, or assign an existing portfolio. For seasonality or data
  exclusions, name affected campaigns and exact account-local times. Seasonality
  covers a future conversion-rate change. A data exclusion covers a tracking
  issue that started in the past.
