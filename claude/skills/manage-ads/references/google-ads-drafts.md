# Paused Google Ads campaign drafts

Use `preview_google_campaign_draft` to show the connected advertiser, budget,
targeting, dates, and the complete proposed build. Total budgets need a start
and end date in the account timezone.

- **Standard Shopping.** Check the linked Merchant Center and a feed label
  with an eligible product. Confirm all-products scope, Manual CPC and
  Shopping priority.
- **Demand Gen.** Use an existing audience, countries, languages and a
  square logo plus a square image or YouTube video asset from the advertiser.
  Confirm the assets, business name, text, URL and bidding strategy. Video
  also needs a long headline.

After approval, pass the unchanged preview and state to
`create_google_campaign_draft`. The campaign, group and ad start paused.
Use the receipt to inspect saved items before another attempt.
- **Search.** Submit groups with ads, positive keywords, and negatives. Include
  campaign negatives, sitelinks, callouts, snippets, the weekly schedule,
  device settings, and URL suffix when requested. Manual CPC needs a default
  bid per ad group and can include per-keyword overrides. Include requested
  RSA pins in the preview. Google uses ad and landing page language signals.

For a paused Search draft, use `preview_google_search_draft_finish` and
`apply_google_search_draft_finish` for explicitly requested campaign goal
overrides. Review the selected goals and saved config while the campaign is
paused. Use a fresh, separate launch preview and approval to enable the
campaign and every listed ad and ad group. For a subset, use the individual
status tools. Resolve any unconfirmed draft settings before asking to launch.
