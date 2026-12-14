# Roku Ads

Use Mighty login and the selected workspace; resolve the exact brand with
`list_organization_brands`. Run `check_roku_ads_readiness` to find its Roku Ads
connections. Show account names as numbered choices if more than one exists;
reuse the selected `connection_id` and `org_brand_id` for every subsequent
call. Never guess accounts or switch brands on a permission failure. Direct
missing or revoked access to the brand's Roku Ads integration; do not request
credentials.

Readiness reads the ad account and the roles the advertiser gave Mighty in
Roku Ads Manager, live. Reports need the Viewer role. `can_manage_campaigns`
needs the Campaign Manager role and covers campaigns, ad groups and ads;
`can_manage_creatives` needs the Creative Manager role and covers video uploads
and creatives. When a role is missing, relay `next_steps`: an admin of the Roku
organization edits Mighty's roles under Organization > Partners in Roku Ads
Manager, and the change applies without reconnecting. A connection saved
read-only needs a reconnect to manage, and Roku requires Mighty to be removed
on that page first; relay that step as given. A read-only connection cannot be
elevated by asking. Readiness does not test changes, measurement or launch
readiness.

Roku ads are video ads on TV screens in the United States. Reads change
nothing. Roku data is used only for the brand that owns the ad account: never
add Roku figures to another channel's totals or present a blended
cross-channel number, and never route Roku requests through another channel's
tools. Custom audiences, action overlays, forecasts, archiving, more than one
ad group per campaign and accounts that Roku manages for the advertiser are
not available here; send the customer to Roku Ads Manager for them.

## Inventory

A Roku campaign has a name, an objective (Awareness or Conversion) and an
on/off switch, and here exactly one ad group. The ad group holds the budget,
dates, bid, locations, placement and frequency cap. An ad joins one creative
to one ad group, and a creative is built from an uploaded video asset.

Use `list_roku_campaigns` and `get_roku_campaign`; the campaign read includes
its ad group, the ad group's ads and their creatives. Use `list_roku_ad_groups`
/ `get_roku_ad_group`, `list_roku_ads`, `list_roku_creatives` and
`list_roku_assets` for the rest. Lists hide archived campaigns and removed ads;
pass `archived` or `removed` true only when the customer asks about those.
Follow `next_offset` with unchanged arguments; a page is not the complete
inventory. Show names and states in short numbered lists and keep IDs internal
unless requested.

Budgets and bids are in the account's currency, not micro-units. Two switches
decide delivery: the campaign must be on (`is_enabled`) and its ad group must
be published (`is_published`), and the ad group needs an ad whose creative
Roku approved. `status` is Roku's own state; translate it into plain words.
Creative review states are draft, publishing, in_review, approved, rejected
and error. `has_audience_targeting` true means an audience was set in Roku Ads
Manager; say so, because it is not shown or changed here.

## Spend and results

Use `list_roku_performance` with `level` account, campaign, ad_group, ad or
creative, and `granularity` total or day. Days are the ad account's time zone.
The default range is the last seven days and the longest is 30 days; for more,
run consecutive ranges and say the figures were added from separate reads.
Pass up to 50 `entity_uids`, or none for the account's first 50 items.

Results are impressions, billed spend, CPM, video starts, quartiles and
completes, completion rate and cost per completed view. Roku reports no clicks
for TV ads: never show a click count, click-through rate or cost per click,
and say why when asked. Pass `actions` (for example `purchase` or `sign_up`)
for Roku-attributed counts where the advertiser measures them; they are
attributed to the day of the impression, are not store orders, and a note says
when ad groups use different event groups and so are not comparable. An empty
result means Roku reported no delivery for the range. Relay the result's
`notes`. Recent days can still change.

## Quick campaign

1. Readiness must show a manage connection with both `can_manage_campaigns`
   and `can_manage_creatives`.
2. Resolve one product with `list_brand_products`, then call
   `prepare_roku_campaign` with its URL and the campaign goal. It picks the
   brand's newest saved video of 6 to 92 seconds, or checks the one passed as
   `video_asset_id`, and writes campaign, ad group and creative names from
   saved brand knowledge. When no saved video fits it refuses before any
   charge and lists what it found: relay that, and offer `upload_roku_video`
   with a public MP4 the customer supplies. It never makes or edits video.
3. Show the video with `render_assets`. Collect what the proposal does not
   decide: the objective, the ad group's budget (at least 500 in the account's
   currency), start and end, bid (automatic or a highest CPM), locations and
   optionally placement, dayparts and a frequency cap.
4. Present one plan: campaign, ad group settings, the video, the creative name
   and landing page. Say: "The campaign will be left off and its ad group
   unpublished. Roku reviews the creative. Publishing needs separate
   approval." Get approval of that exact plan.
5. After approval run, in order: `create_roku_campaign`, `upload_roku_video`
   with the proposal's `video.asset_id`, `create_roku_creative` with the
   returned `asset_uid`, then `get_roku_ad_group` and `create_roku_ad`. One
   approval covers these four steps; publishing is never part of it.

## Create step by step

Pass `account_uid` and `account_state` from `check_roku_ads_readiness` to the
three tools that create items in the ad account.

- `create_roku_campaign` creates the campaign and gives its one ad group the
  approved settings. It leaves the campaign off and the ad group unpublished.
  A name already used in the ad account is refused. Campaigns cannot be
  archived or deleted here.
- `upload_roku_video` takes one public HTTPS MP4 (`video_url`) or a saved brand
  video (`asset_id`), 6 to 92 seconds, under a name no video asset in the ad
  account uses yet. Roku's check also needs 23.97 or 30
  fps, a video bitrate of at least 6 Mbps and an audio track of at least 96
  kbps. Confirm the video and the rights to it first. Roku checks the file
  after it arrives, which can take minutes: when the result is
  `confirmation_pending` with an `upload`, call again with that `upload` as
  `resume` and nothing else changed. After 10 minutes, or when Roku's check
  fails, no asset is registered and the result says so; relay Roku's reasons
  as given. Mighty does not re-encode video.
- `create_roku_creative` makes an English video creative from an asset with
  status done and sends it to Roku for review. If it reports the creative was
  made but not sent for review, call it again with the same name and asset.
- `create_roku_ad` adds a creative to an ad group. Pass
  `write_states.create_ad` from a fresh `get_roku_ad_group`. It works only on
  an unpublished ad group, because an ad added to a published one could
  deliver at once; add ads to live ad groups in Roku Ads Manager.

Each result lists `steps` in order with done, unchanged, refused, uncertain,
pending or not_run, and `next_steps` for anything left. Tell the customer what
exists now and what is left; finish with the named tool or leave the items
off. Never start the plan again from the top.

## Change, publish, pause

Every change needs a token from a fresh read: `get_roku_campaign` returns
`write_states.pause` and `write_states.enable`, `get_roku_ad_group` returns
`write_states.update`, `write_states.publish` and `write_states.create_ad`,
and each ad carries `remove_state`. A token works for one action and is refused,
with nothing sent, once what it covers differs. Read again, show the current
values and get approval again. Change one item per call.

- `update_roku_ad_group` changes name, budget, dates, bid, dayparts, locations,
  placement, frequency cap, optimization goal or event group. Pass only the
  settings to change. A budget below 500 is refused before anything is sent.
  Changes to a published ad group affect live delivery: say so in the plan.
  Reach is for Awareness campaigns only.
- `publish_roku_ad_group` is activation and may start real spend. First show
  the ad group's budget, dates, bid, locations and ads from a fresh
  `get_roku_ad_group` and get an explicit yes for this ad group. Pass
  `write_states.publish`, the approved amount as `approved_budget` and
  `brand_approved` true. It is refused when the budget differs, the dates are
  missing or past, or no ad has a creative that is approved or in review. The
  campaign's own switch still decides delivery; the result says when it is
  off. Unpublishing is not available here: pause the campaign instead.
- `set_roku_status` pauses a campaign or turns it on. A pause depends only on
  the campaign's own switch, so no other change ever blocks it; use it first
  when the customer wants delivery to stop. Turning on is activation, needs an
  explicit yes, and is refused until the ad group is published.
- `remove_roku_ad` takes one ad out of its ad group. It stops delivering and
  cannot be restored here; the creative is kept.

Results report `verified` (confirmed by reading Roku back), `unchanged`,
`rejected` (Roku refused and nothing changed), `confirmation_pending` (sent
but not yet confirmed, or a step is left) or `uncertain` (Roku may or may not
have applied it). After `uncertain`, read the item before anything else and
never retry automatically; after an uncertain creation, list the account's
campaigns or creatives and look for the name. When a change is refused for a
missing role, relay the hint about the Partners page. On a rate-limit message wait before
retrying and never loop. Never quote raw provider codes or invent totals.
