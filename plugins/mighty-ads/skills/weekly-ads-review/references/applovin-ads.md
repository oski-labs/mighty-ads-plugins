# AppLovin Ads

AppLovin Ads runs website campaigns as full-screen ads in mobile games: a
portrait video followed by an interactive page (a portrait image or HTML) with
the brand's name, description and button. A campaign holds creative sets; each
creative set holds the videos, images and HTML pages AppLovin combines into
ads. There is no ad group level: say "creative set", not "ad group".

Use Mighty login and the selected workspace; resolve the exact brand with
`list_organization_brands`. Run `check_applovin_ads_readiness` and reuse its
`connection_id` and `org_brand_id` for every later call. Never guess accounts
or switch brands on a permission failure. Direct missing or refused keys to the
brand's AppLovin Ads integration in Console (Revalidate or Replace keys); never
ask for API keys in the conversation.

Readiness checks each key with a live request. `reporting_access` covers the
Report Key; `management_access` covers the Campaign Management API key.
AppLovin enables campaign management per advertiser account through the
advertiser's AppLovin account team; when `management_access` is
`not_configured`, only performance reads are available, and the customer adds
the key in Console once AppLovin turns it on. `writes_checked` is always false.

Reads change nothing. Creation and changes use the workflows below, only after
the customer approves the exact plan. Never route AppLovin requests through
another channel's tools. App campaigns, MAX publisher revenue, the AppLovin
pixel and Conversion API, catalogs and dynamic ads setup, per-country budgets
and goals, state or metro targeting, HTML pages and deletion are not available
here: point to AppLovin Ads Manager. AppLovin has no delete; test items stay
until removed there.

AppLovin blocks an account's API access for 24 hours after many failed
requests in a short time, and for ten minutes after too many requests. Never
retry a failed call in a loop. If a result says the account is blocked, stop
and tell the customer when to try again.

## Inventory

Use `list_applovin_campaigns` and `get_applovin_campaign` (which includes the
campaign's creative sets), `list_applovin_creative_sets` and
`list_applovin_assets`. Show names and statuses in short numbered lists, not
tables, keeping the mapping stable across follow-ups; IDs stay internal unless
requested. A page
holds up to 100 rows: follow `next_page` before calling it the whole account. A
positive `skipped_items` means some rows could not be read: say the list is
incomplete.

Budgets and cost goals are in the account currency. A ROAS goal
(`CHK_ROAS`) is a multiplier: show `goal_value_for_all_countries` 1.5 as 150%
ROAS. `roas_day_target` DAY0 optimises for same-day purchases, DAY7 for seven
days. `audience_strategy` UNIVERSAL counts all buyers, PROSPECTING new
customers and DISCOVERY people new to the site. `status` (LIVE or PAUSED) is
what the account set; it does not prove ads are running. A creative set serves
only while its campaign is LIVE: show the campaign's status beside each set, and
don't suggest pausing a set to stop spend when its campaign is already paused. Assets show AppLovin's
review state (IN_REVIEW, REJECTED with `violation_reasons`, ACTIVE, PAUSED);
only ACTIVE assets serve or go into creative sets.

## Spend and results

Use `get_applovin_performance` with UTC `start_date` and `end_date` (inclusive)
within the last 90 days, a `breakdown` (campaign, creative_set, country or
platform) and `granularity` total or daily. It needs only the Report Key.

- `attribution_mode` click counts click-through conversions; click_and_view adds
  view-through. Say which one a figure uses.
- `basis` realtime puts events on the day they happened; cohort puts them on the
  impression day, so recent cohort days keep growing.
- Revenue, ROAS and cost per purchase come in a same-day window (`_0d`, the 24
  hours after the impression) and a seven-day window (`_7d`). They are
  AppLovin-attributed pixel events, not store orders.
- Checkout revenue is in US dollars. AppLovin does not document the currency
  of `cost`; say so before comparing revenue with spend in another currency.
- `missing_metrics` lists metrics AppLovin did not return; they are unknown,
  not zero. When `complete` is false, say so and narrow the dates or campaigns.
- Filter with `campaign_ids` using `campaign_id_external` from a report or a
  campaign's `hashed_id`.

Use `get_applovin_asset_performance` (last 45 days) to see which videos and
images carry the spend; yesterday is stable after 06:00 UTC. Use it to compare
assets, not for totals: AppLovin's asset rows overlap, and on a live account
their spend added up to about twice the campaign report for the same days. Take
spend and impression totals from `get_applovin_performance`.

## Quick Campaign

1. Resolve one product with `list_brand_products`. Explain that
   `prepare_applovin_campaign` names the campaign, creative set and image from
   saved brand knowledge and checks the product image and the account's
   approved videos. It needs the Campaign Management API key.
2. Every AppLovin ad starts with a portrait video, and Mighty does not make
   videos. The proposal lists the account's approved videos, most spent first;
   ask which to use. If there is none, say the customer must upload a 9:16 video
   of up to 60 seconds in AppLovin Ads Manager and wait for approval.
3. Collect the commercial settings: one daily budget (at least 10 in the
   account currency; AppLovin suggests enough for several conversions a day),
   the goal type and value (ROAS as a percentage the customer understands, sent
   as a multiplier; or cost per purchase), DAY0 or DAY7, the countries
   (website ads don't serve in Western Europe, so Mighty refuses those
   countries), an optional audience strategy and a start date of today or
   later.
4. Present one plan: campaign name, landing page, budget, goal, countries and
   start date; then the creative set with the chosen video and the product
   image as the page after it, scaled and padded to a 1080x1920 portrait. Say
   that the brand name, description and button come from the account's brand
   settings, that billing is per impression once ads serve, and: "All new items
   will be paused. Activation requires separate approval." Obtain approval of
   that exact plan.
5. After approval call `create_applovin_campaign`; it creates the campaign
   without a creative set and pauses it straight away, because AppLovin ignores
   status on creation. Then `upload_applovin_image` with the product image.
   AppLovin reviews new images: check `get_applovin_upload_status` or
   `list_applovin_assets` until the image is ACTIVE. Then call
   `create_applovin_creative_set` with the campaign `item` from the result (or
   `get_applovin_campaign`), the approved video and image asset IDs. If the
   image is still in review, say the campaign is created and paused and that
   the creative set will be added once AppLovin approves the image; do not
   promise background work.

## Create paused campaigns and creative sets

Outside Quick Campaign, collect the same campaign settings and present one
plan. For CPE goals collect `event_target` (for example GENERATE_LEAD); CPE
takes no day target or audience strategy. `create_applovin_creative_set` needs
a paused campaign and at least one ACTIVE portrait video plus one ACTIVE
portrait image or HTML page, up to 10 of each; optional countries and a landing
page that overrides the campaign's.

Campaign and creative set names use only letters, numbers and underscores
(for example `Brand_Product_Dec26`); AppLovin refused a name with spaces,
parentheses and a comma, so suggest a name in that form before the plan.

## Change settings and status

1. Read the campaign with `list_applovin_campaigns` or `get_applovin_campaign`
   and pass the row unchanged; do not edit or rebuild it. A change is refused
   when the settings it touches changed since the read; unrelated edits do not
   block it.
2. Present a before/after plan with readable amounts and the delivery impact.
   Budget and goal changes can make AppLovin re-learn for a while.
3. `update_applovin_campaign` changes the name, the single daily budget, the
   single goal value, the end date (or `run_continuously`) or the country list.
   Goal type, start date and bidding cannot change; a new end date must be
   after today and the start date.
4. `set_applovin_status` pauses or activates one campaign or creative set.
   Pausing is never blocked by other changes. Activation needs its own approval,
   can start per-impression spend, and changes only that item; relay the
   warnings naming what still blocks delivery.

Results report `verified`, `unchanged`, `rejected` (AppLovin refused; nothing
was applied), `confirmation_pending` (accepted but not yet confirmed) or
`uncertain` (it may or may not have applied). After an uncertain result, read
the current items and look for the name before anything else; AppLovin has no
idempotency guarantee, so never create or change again automatically.
