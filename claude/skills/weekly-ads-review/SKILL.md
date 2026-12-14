---
name: weekly-ads-review
description: Review recent advertising performance across connected channels when a merchant asks how ads performed, how ad results changed week over week, for a weekly ads summary, or which campaigns need attention. Skip general weekly reports and charts unrelated to ads.
---

# Weekly ads review

Read [the visual answer rules](../references/visual-answer-rules.md).

Read [the analysis principles](../references/ads-analysis-principles.md) and
[response pattern](../references/workflow-response-pattern.md). For each selected
channel, read only its existing reference: [Amazon Ads](../manage-ads/references/amazon-ads.md),
[AppLovin Ads](../manage-ads/references/applovin-ads.md),
[ChatGPT Ads](../manage-ads/references/chatgpt-ads.md),
[Google Ads](../manage-ads/references/google-ads.md),
[Meta Ads](../manage-ads/references/meta-ads.md),
[Pinterest Ads](../manage-ads/references/pinterest-ads.md),
[Reddit Ads](../manage-ads/references/reddit-ads.md),
[Roku Ads](../manage-ads/references/roku-ads.md),
[Snapchat Ads](../manage-ads/references/snapchat-ads.md) or
[TikTok Ads](../manage-ads/references/tiktok-ads.md).

Resolve the brand and requested channels through the existing setup and
`manage-ads` rules. If the user did not name a channel, check readiness and review
the connected advertising channels. Do not make an unavailable channel a blocker;
name it only when its absence changes the requested comparison.

Use the dates the user supplied. Otherwise compare the most recent seven complete
account-local days with the preceding seven complete days. Keep periods, filters,
attribution and conversion definitions aligned. Exclude today unless the user
explicitly asks for it, and label any period that remains partial. Pinterest Ads
reports UTC days: when the user supplied no dates, compare its most recent seven
complete UTC days with the preceding seven; label Pinterest dates as UTC either way.
AppLovin Ads also reports UTC days; treat it the same way and keep one
attribution mode (click or click and view) across both periods.
Roku Ads reports TV delivery without clicks: review it in its own section by
impressions, spend, CPM and completion rate, and never add its figures to another
channel's totals or to a combined total.

When the user requests Northbeam attribution alongside platform results,
follow the **Analyze Northbeam attribution** skill.
Request both periods in one daily report when they share settings. Show
Northbeam-attributed results separately and call out any difference in dates,
conversion definitions or data freshness that affects the comparison.

When the user requests Triple Whale attribution, follow `analyze-attribution`.
Label its metrics separately from channel-native reporting and shop-wide totals.

Start at campaign level using the channel's performance tool. Select the KPI from
each campaign objective, not one universal ROAS rule. Recompute rates from totals.
Only drill into ads, search terms, audiences or placements when a material change
needs an explanation; this is triage, not every deep audit at once.

For Amazon, performance comes from one asynchronous `get_amazon_report` job per
question under a shared report limit, so request both periods in one daily campaign
report and poll as its reference says. Amazon restates recent conversions; treat the
last few days as provisional.

For Google PMax, use `list_google_pmax_performance` campaign totals and channel reports,
then asset groups/assets when needed, following the Google reference. Compare the
same complete dates; paused historical spend is not ongoing spend.

Quietly determine coverage. A useful review can proceed with one connected channel
or without every metric. State a missing conversion event, incomplete page or
incomparable attribution only when it changes the verdict. Provider-reported
conversions remain separate across channels unless their definitions align.

Return:

- One sentence describing the most important change.
- A compact current-period versus previous-period comparison for the metrics that
  drive the decision.
- At most three drivers or exceptions, naming the campaign or channel and why it
  matters.
- At most three actions under **Do now**, **Test next** or **Watch**. Route deeper
  work to the relevant focused workflow when useful.

Do not manufacture an action in a stable week. Offer a shareable weekly summary
only when the user needs to send or preserve the review. Read-only analysis needs
no confirmation; any selected change follows `manage-ads` and the channel's write
rules.
