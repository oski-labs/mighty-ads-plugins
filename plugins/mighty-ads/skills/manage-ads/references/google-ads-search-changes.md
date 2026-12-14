# Specialized Search changes

## Assets

Use `preview_google_search_asset_change` and `apply_google_search_asset_change`
to add or replace a sitelink, callout, snippet, promotion, price, image or basic
lead form. An image can be an existing advertiser asset or a public HTTPS
image. Confirm the approved square or landscape shape. Review a form's
privacy policy, contact fields and text. Replacement changes the selected
campaign attachment. To add multiple sitelinks, callouts, or snippets, send all
of them in one `assets` batch and approve the preview once.

## Targeting and bids

Use `preview_google_search_targeting_change` and `apply_google_search_targeting_change`
for radius targeting, device bids and existing audience lists. Show the radius
center and units, device opt-out or multiplier, or existing audience mode and
reach. Attaching a list preserves the current audience mode.

For schedule bids, get the slot from `get_google_campaign` with
`include_edit_context=true`. Use `action=schedule_bid` on Search Manual CPC
or Maximize Clicks. Show the account-local slot and bid change. A 0% adjustment
restores the normal bid. The serving hours stay the same.

Pass the unchanged preview and state after approval.

## Policy exemptions

Open this section when an eligible Search ad or keyword edit returns
`policy_exemption`. Show the rejected edit, target and policy topics. A keyword
replacement removes the old keyword even if the new keyword cannot serve.
Ask for separate approval. Call `request_google_search_policy_exemption`
with the original request and `policy_exemption.state` as
`approved_exemption_state`. Refresh approval if findings or settings change.
Google decides serving eligibility. General policy appeals go through Google Ads.
