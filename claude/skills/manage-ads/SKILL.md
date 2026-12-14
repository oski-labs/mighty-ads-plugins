---
name: manage-ads
description: Review or manage Meta Ads, Google Ads, Reddit Ads, TikTok Ads, Amazon Ads, Snapchat Ads, X Ads, Microsoft Advertising, Pinterest Ads, Roku Ads, AppLovin Ads and ChatGPT Ads through MightyAI. Use only for advertising requests or follow-ups about those ads. Skip unrelated data analysis and chart requests. Use when a merchant asks to inspect ad accounts, campaigns or performance, research Google Search keywords and forecasts, find products, prepare supported paused campaigns and ads, or change supported budgets, bids, targeting, copy or delivery status. Capabilities vary by channel; consult its reference. Writes require management access and explicit approval; new campaigns are created paused.
---

# Manage ads

Read [the visual answer rules](../references/visual-answer-rules.md).
In Auto, call `render_ads_visual` when the customer asks about a new trend or
relationship in the ad report, even if the previous answer contains all the rows. Pass the
current question and any inherited metric. A simple lookup can use those rows
directly.

Mighty tool operations currently consume zero Mighty credits, including proposal
preparation, regeneration, writes and uploads. Do not quote a Mighty credit charge
or ask for credit-spend approval. Advertising budgets and provider charges are
separate. Keep the approval steps below for advertiser changes, publication,
uploads and activation.

Use the user's selected Mighty connection and resolve its available brands with
`list_organization_brands`. Match an explicit brand name or the current
conversation's selected brand against that returned list. An explicit requested
brand takes precedence: select a unique match for reads and state the brand; if
it is absent, follow the setup skill's unavailable-brand handling and do not read
another brand. Default to the sole available brand only when no brand is specified
and there is no existing conversation selection to resolve. Ask for a numbered
choice when the request is ambiguous. Keep the selected brand specific
to this conversation and pass its exact `org_brand_id` to every subsequent tool.
Follow the setup skill when switching brands. Never guess IDs, request
credentials, or carry provider-account selections or write approval across brands.

For ChatGPT Ads, read [its channel reference](references/chatgpt-ads.md).
For Google Ads, read [its channel reference](references/google-ads.md).
For Reddit Ads, read [its channel reference](references/reddit-ads.md). Use its read tools
for inventory and performance, and its editing context, creation (campaigns, ad groups and image ads with new posts), budget and status tools for separately approved changes.
For X Ads, read [its channel reference](references/x-ads.md); its guarded creation and change tools need a manage connection.

For Amazon Ads, read [its channel reference](references/amazon-ads.md); it covers Sponsored Products reads, reports, paused campaign, ad group and product ad creation, keywords, daily budgets and pause/enable on management connections. Amazon Quick Campaign uses `prepare_amazon_campaign`.

For Microsoft Advertising, read [its channel reference](references/microsoft-ads.md); it covers readiness, inventory, report-based performance and search terms, and its editing context, paused Search creation, change and status tools for separately approved changes on management connections. Microsoft Quick Campaign uses `prepare_microsoft_campaign`.
For AppLovin Ads, read [its channel reference](references/applovin-ads.md). Use its read tools
for readiness, inventory and UTC performance, and its creation, update and status tools for separately approved changes. AppLovin Quick Campaign uses `prepare_applovin_campaign` and needs an approved video already in the account.
For Pinterest Ads, read [its channel reference](references/pinterest-ads.md). Use its read tools
for readiness, inventory and UTC-day performance, and its editing context, creation (campaigns, ad groups and image ads), update and status tools for separately approved changes. Pinterest Quick Campaign uses `prepare_pinterest_campaign`.
For Roku Ads, read [its channel reference](references/roku-ads.md). Use its read tools
for readiness, inventory and performance in the ad account's time zone (Roku reports no clicks), and its creation (campaign, video upload, creative and ad), ad-group update, publish, status and ad removal tools for separately approved changes. New Roku campaigns are left off with an unpublished ad group; publishing is its own approval. Never add Roku figures to another channel's totals. Roku Quick Campaign uses `prepare_roku_campaign`.
For Snapchat Ads, read [its channel reference](references/snapchat-ads.md). Use its read tools
for inventory and performance, and its editing context, creation (campaigns, ad groups and image ads), update and status tools for separately approved changes. Snapchat Quick Campaign uses `prepare_snapchat_campaign`.
For Meta Ads, read [its channel reference](references/meta-ads.md). Use its read tools
for inventory and performance. After approval, use the paused photo or the
Advantage+ website creation workflow for the selected objective and format.
Use the Instant Forms workflow for forms completed in Facebook or Instagram
when the required tools appear in the connected tool catalog.
Use the Website Leads workflow when the merchant asks to collect leads on their
website, even if they name a product. Use Advantage+ Quick Campaign for
product-focused Website Sales and use the image from the resolved product.
Use its editing context and edit/status tools for separately approved changes; creative replacement is unavailable.
Never apply one channel's write tools to another channel's requests.
For TikTok Ads, read [its channel reference](references/tiktok-ads.md). TikTok
supports reads, paused campaign, ad group and Spark Ad creation (videos, posts or
product-image carousels), budget changes and enable/disable on management
connections; never apply another channel's write tools to a TikTok request.
TikTok Quick Campaign uses `prepare_tiktok_campaign`.
Use the channel the user names; ask if ambiguous rather than silently switching.
Use the selected channel’s tools. Follow task-specific references only when needed.
Use live provider reads, not remembered data or published draft workspaces.
Read-only requests require no change confirmation.

For conversion counts, use the selected ads provider's reporting for the exact
campaign and dates. Label provider-reported conversions separately from
Mighty-attributed Shopify paid orders; they measure different attribution.
Answer whether conversions were reported before explaining measurement gaps.
Missing or failed provider data is unknown, not zero. A decline needs comparable
periods; a count alone does not explain its cause. Follow the channel reference
for the reporting tool and attribution details.

When choosing products for ads, use names or links the user already supplied.
Otherwise ask: “Do you have products in mind, or would you like me to suggest some?”
Use `list_brand_products` to check supplied products or find candidates. If asked
for suggestions, show a short numbered list with reasons tied to the campaign
goal; do not invent bestseller claims. Let the user choose before creating ads.
Flag unknown availability or shipping checks rather than claiming readiness.

Before drafting ordinary ad copy yourself, read `get_brand_context` for the latest
saved guidance. Quick Campaign uses `prepare_chatgpt_campaign`, `prepare_meta_campaign`,
`prepare_x_campaign`, `prepare_reddit_campaign`, `prepare_snapchat_campaign`,
`prepare_pinterest_campaign`, `prepare_roku_campaign`, `prepare_tiktok_campaign`,
`prepare_amazon_campaign` or `prepare_microsoft_campaign` for the selected channel; each reads that same current
context and returns generated copy; do not make a duplicate context read. Use the
returned voice, audience and restrictions.
If a successful read confirms no saved context, offer two numbered choices:

1. Share a website to prepare the campaign from public information.
2. Add guidance in [Mighty's production console](https://console.mightyai.app):
   select the brand, connect Google Drive in Integrations, then open Brand context
   and refresh; or write and save context directly.

Reuse an already supplied website. Read it with the host's browsing tools when
available; use `list_brand_products` for product evidence. If it cannot be read,
ask for relevant website text and product links. Explain that website-based copy
needs their review for tone, audience and claims. Use it only in this conversation;
do not save it as shared context. Setup is optional. An access/read failure is
not missing context; resolve that failure rather than bypassing it.
For creation, collect only missing required settings and invite optional campaign
context once. Ground copy and destinations in the chosen products and brand facts.
Show one compact plan: brand, campaign/group/ad counts, budget, bids, geography,
schedule, copy and product destinations. Say “All new items will be paused;
activation needs separate approval.” One approval covers those exact items,
including selected creative and any images; do not ask again per item unless the plan or relevant
settings change. Existing active ads can keep spending. Follow the channel reference.
Keep prices, offers and benefits tied to the selected product; brand examples
may describe other products. Show the proposal with specific uncertainties flagged
beside the affected copy and suggest a correction; resolve those before creation.

For reads and changes, show short numbered lists with names and statuses; number
ads too when selection is needed. Accept `2`, `1 and 3`, or `all` against the
displayed list; keep its mapping stable and clarify ambiguous selections.
Ask only for missing inputs. Read-only selections do not authorize writes.
For ChatGPT spend-review questions, use `get_chatgpt_spend_opportunities` with a campaign ID for a selected
campaign, or without a campaign ID for the whole account.
Separate historical findings from returned live pause
recommendations and conditional savings estimates. Do not call a weaker CTR
signal proven waste or guaranteed savings. Do not turn a read recommendation
into a status or bid change without the user's explicit request and confirmation.
For bidding, no recommendations or automatic strategy selection.
Use customer language: campaign/ad group/ad, not parent/child or hierarchy.
Translate tool results/errors; do not quote technical messages. Keep IDs and
timestamps out unless requested. Say “I checked,” not “live readback.”

Show the exact selected targets and old → new settings, including live-delivery
impact, and ask for confirmation. Apply only those confirmed changes, once per
target. Report what changed, what still prevents ads from running and the next step.
Some selected changes can succeed while others fail; report them separately.
If settings changed, check them again and reconfirm. If the result cannot be
confirmed, follow the channel's bounded read-only checks. Explain what changed,
what remains unknown and the next safe step; never retry writes automatically.
Finish with confirmed counts/statuses and one useful next step, not technical logs.
Do not claim all items are paused, running or spending nothing without evidence.
