# Google Ads experiments

Use `preview_google_search_experiment_change` and
`apply_google_search_experiment_change`. Show the advertiser, campaigns,
account-local dates, traffic split, and delivery or spend impact. Use the exact
preview state and pass `approved=true` only after explicit approval of creation.
Each later lifecycle action needs its own approval.

## System-managed tests

Create an unscheduled experiment, then configure one control and one treatment.
Supported types are `SEARCH_CUSTOM`, `DISPLAY_CUSTOM`, `HOTEL_CUSTOM`,
`YOUTUBE_CUSTOM` (two-arm asset test), and `PMAX_REPLACEMENT_SHOPPING`.
For Shopping replacement, use a Standard Shopping control and a generated PMax
draft or an existing paused base PMax campaign.

Inspect the exact treatment and its approved changes before scheduling. Use
Google Ads for draft edits Mighty cannot make. Separately approve scheduling.
A pending schedule needs a status check. Do not submit it again.

- **End** stops the treatment.
- **Promote** applies the treatment to the control and stops the treatment.
  Shopping replacement cannot be promoted. Check Google’s promotion status.
- **Graduate** makes the treatment independent. Select an existing unused,
  unshared daily budget in the advertiser and verify delivery status afterward.

## Tests created enabled

- `create_intra_campaign` for Search AI Max or Broad Match (50/50), or for PMax
  text customization and URL expansion with a custom split. Disclose that an AI
  Max test enables AI Max and opts treatment traffic into text and URL automation.
- `create_asset_experiment` compares a PMax asset group with approved text,
  images or YouTube video. Show the baseline, creative roles and image shapes.
  Google may restrict edits to the base group during the test.
- `create_campaign_mix` uses enabled campaigns, one control and up to four
  treatments. Show their campaigns, budgets and all splits. Hotel is ineligible.

Use `end_enabled` to end a test or `promote_enabled` for Search AI Max/Broad
Match. Use `graduate_enabled` for PMax text and URL expansion in place or for
a Campaign Mix winner that is alone in one treatment and absent elsewhere.
Confirm the budget and campaigns Google may pause. Graduate PMax asset tests
and shared or multi-campaign winners in Google Ads.
