---
name: start-with-mighty-ads
description: Show a connection-aware Mighty Ads starting menu when a merchant asks what they can do, where to begin, for help getting started, or which advertising workflows are available.
---

# Start with Mighty Ads

Read [the visual answer rules](../references/visual-answer-rules.md).

Read [the response pattern](../references/workflow-response-pattern.md). This is a
short router, not an account audit.

Load `setup-mighty-ads` by name from the host's available skills or workflow
prompts, not a filesystem path to another skill. Resolve the requested or selected
brand with `list_organization_brands`, following that skill's brand and workspace
boundaries. After resolving one brand, run lightweight `check_google_ads_readiness`,
`check_meta_ads_readiness`, `check_chatgpt_ads_readiness`,
`check_reddit_ads_readiness`, `check_tiktok_ads_readiness`,
`check_snapchat_ads_readiness`, `check_pinterest_ads_readiness`,
`check_roku_ads_readiness`, `check_x_ads_readiness`, `check_amazon_ads_readiness`
and `check_applovin_ads_readiness` checks. These reads
need no confirmation and may run in parallel. A failed check means availability
is unknown unless its message explicitly says that channel must be connected;
that is a confirmed unavailable channel. For ChatGPT Ads, working advertiser
reads can support read workflows even when launch measurement is incomplete;
mention that limitation only when it affects the selected work. Do not inspect
campaigns or performance merely to build the menu.

Show two compact numbered sections using only choices relevant to this brand:

**Available now**

- Any connected channel: review performance or find wasted spend.
- Meta: check creative health, find funnel drop-offs, or improve audiences and
  placements; these analyses change nothing. Offer paused photo creation and
  supported campaign, ad set and ad changes only when the selected Meta
  connection reports `management_permission_granted=true`. If false or unknown,
  keep analysis available and direct merchants who need changes to management
  authorization in Integrations. Each change still needs its own approval.
- Google: optimize search queries and keywords, or create and manage supported
  Search campaigns.
- ChatGPT Ads: create or manage campaigns, ads, bids and delivery settings.
- Amazon: review Sponsored Products campaigns, ad groups, product ads, targets
  and reported performance; with a manage connection, prepare a Quick Campaign,
  create paused campaigns, ad groups and product ads, add keywords, change daily
  budgets, or pause and activate.
- Reddit: review campaigns, ad groups, ads and performance by day or by
  community, placement or geography; with a manage connection, create paused
  campaigns and ad groups, change budgets, or pause and activate.
- Snapchat: review campaigns, ad groups, ads and performance by day; with a
  manage connection, prepare a Quick Campaign, create paused campaigns, ad
  groups and image ads, change names, budgets, bids and schedules, or pause and
  activate.
- TikTok: review campaigns, ad groups, ads and performance by day or by
  country; with a manage connection, prepare a Quick Campaign, create paused
  campaigns, ad groups and Spark Ads (including product-image carousels),
  change budgets, or pause and activate.
- Pinterest: review campaigns, ad groups, ads and performance by UTC day;
  with a manage connection, create paused campaigns and ad groups, create
  paused image ads when readiness reports ad creation granted (otherwise
  reconnect with Manage access first), change names, budgets, bids and
  schedules, or pause and activate.
- AppLovin: when `reporting_access` is verified, review performance by
  campaign, creative set, country or UTC day and which videos carry the spend;
  only when `management_access` is also verified, prepare a Quick Campaign,
  create paused campaigns and creative sets, change budgets and goals, or pause
  and activate.
- Roku: review campaigns, ad groups, ads, creatives and TV delivery by day
  (Roku reports no clicks); with a manage connection and the roles readiness
  reports, prepare a Quick Campaign from an existing brand video, create a
  campaign that stays off, upload a video, create creatives and ads, change
  ad-group settings, publish after separate approval, or pause.
- X: review campaigns, ad groups, ads, funding and up to seven days of
  performance per read; these reads change nothing. Offer paused campaign
  and ad-group creation, budget, bid, schedule and status changes only when the
  selected X connection reports `management_permission_granted=true`.

Combine overlapping choices instead of listing the same workflow per channel.
Keep the initial menu to at most seven choices. Name connected channels beside a
cross-channel choice when that prevents ambiguity.

**Connect more channels**

List supported but unavailable channels and what each unlocks in one short line.
Offer the brand's Integrations flow in
[Mighty Console](https://console.mightyai.app); never request credentials in chat.
Do not call a channel disconnected when its readiness check failed temporarily.

If no brand is available or the requested brand is missing, follow the setup
skill instead of showing a misleading capability menu. If several brands match,
ask for a numbered choice before checking channels.

Keep numbering stable for the displayed menu. Accept a number, several numbers or
the workflow name. Begin the selected workflow immediately; do not repeat or
explain the menu again. For a connection choice, guide setup and then offer the
newly available next actions.
