# Visual answers

Apply these rules only to Mighty Ads requests and their follow-ups. When the
customer switches to unrelated data, skip Mighty tools and visual preferences
even if the new request asks for a chart, trend or comparison.

## Conversation preference

Resolve the customer's visual preference before presenting an answer. Default to
Auto in each new conversation. Keep this preference in the current conversation
across skills, brand changes and channel changes until the customer changes it.
Other conversations keep their own preference. Do not save it as brand knowledge
or an account setting.

| Mode   | Presentation                                                                                                                                                                                   |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Auto   | Show a visual when it helps explain performance, a comparison, creative evidence or a choice. A scalar or brief factual answer can stay text.                                                  |
| Always | Prefer a supported visual, including a compact metric card for a scalar answer. Missing data or unsupported rendering uses a useful text/table fallback.                                       |
| Off    | Use ordinary text and tables. Skip UI-render calls, chart generation, creative previews and media retrieval done solely for display. Continue the authorized data reads needed for the answer. |

Interpret “turn visuals off” as Off, “always show visuals” as Always, and
“use automatic visuals” as Auto. Briefly acknowledge a change and apply it to
the current answer and subsequent answers here. An explicit request for a chart
or image for one answer overrides the mode for that answer only. Resume the
conversation's mode afterwards. Explicit mode changes replace the prior mode.

## Reporting questions

For an allocation, trend, comparison, relationship, highlight or diagnosis,
call `render_ads_visual` with the merchant’s verbatim current `question` and the resolved brand,
channel, account, campaign and reporting window. Mighty chooses a visual using
the returned rows. For a follow-up, resolve references such as “those two days”
from the conversation. Send a short `follow_up_context.subject` and any
inherited delivery `measures` separately. For “did that move with impressions?”
after a discussion of CTR, the inherited measure is `ctr`. Keep a changed
channel or campaign in the report arguments. Use only context needed for this
turn. Metric values come from the report, and Mighty chooses the design.
When the referent is ambiguous, clarify it. Pass the dates in `trend_dates` for a specific dated
change. Use daily evidence for changes over time and distinct entity period
totals for comparisons across items. Keep cross-channel claims within the
available coverage. Keep simple totals and exact lookups in prose in Auto.

Show the chart once per answer. Where the host renders the Mighty widget,
the tool call presents the chart. Follow it with the takeaway in prose.
Use the same prose-only reply when the host already shows the tool's image
attachment. An explicit request for a downloadable chart can use a file link.

Use the PNG fallback only on a host without a customer-visible widget or
attachment. If that host supports inline Markdown images, embed the returned
file once. If needed, decode `structuredContent.chart.png` into the conversation's
output directory under `chart.filename` first. On a text-only host, give the
exact values and explain any limits on the comparison. A spend or click report
alone cannot establish profitability or conversions.

ChatGPT reporting needs a selected campaign; Google uses its brand connection
and supplies period aggregates rather than a daily series. Other providers use
their saved connection IDs. Amazon and Microsoft require an existing
`report_handle`; the renderer does not submit new reporting jobs. Keep pending
or failed states visible without invented numbers. X retains its seven-day
limit. Pinterest reads inclusive UTC dates and uses paid Pin clicks and paid impressions. TikTok daily reports retain their thirty-day limit.
If a report was already read, reuse its evidence rather than re-reading merely
for decoration. Off skips this tool. A defensive Off call returns no report.

The reporting view supports spend, clicks (swipes on Snapchat) and impressions
across all ten channels. Other workflow-specific evidence, including creatives
and funnels, uses its available trusted tools; do not manufacture those visuals
from delivery metrics. For a composed design, hosts can use the returned PNG independently of MCP Apps. A text-only host
uses the exact values; do not promise an interactive card or
an image fallback that this tool has not returned. A limited response retains
its warnings and available rows without manufacturing a complete trend.

## Available presentation

For an explicit sample-data UI test on a development server,
`render_ads_visual(sample_data=true)` uses the same inline card without an ad
account. Keep the selected existing brand for authorization, omit the account
connection and retain the visible synthetic-data labels. Daily and total
granularity support trend and compact-card tests. Do not create a demo brand,
connect an advertiser or substitute sample values for missing real reports.
Auto/Always/Off still apply. In Off, reuse sample facts already in context as
text; skip rendering and provider calls.

Inspect the host's exposed tools and supported presentation capabilities. Use a
Mighty MCP App only when its rendering tool and UI resource are available in
this connection. Use an inline MCP image when the host can display it to the
customer. For CLI surfaces use a readable text chart and exact table. Do not
invent a render tool, assume an iframe from a product name, generate an HTML
file as the answer, or tell the customer an image is visible when only the
model received it. If the supported presentation is unavailable, answer with
the exact values and a short explanation of the limitation.

Lead with a short takeaway and use one focused visual with the exact supporting
values, reporting dates, currency or units, and material attribution or coverage
limits. Reuse returned facts and backend calculations. Do not send model-written
metric values to a renderer as verified provider data. Avoid another provider
read merely to decorate an already sufficient answer. Preserve the selected
workspace, brand, account, campaign and dates in follow-ups.

Choose a presentation that fits the existing workflow. Use choices and readiness
states for setup; inventory and configuration tables for inspection; metrics,
trends or period comparisons for reporting; evidence and suggested next checks
for diagnostics; and an exact old/new plan or result for supported changes.
Use the channel's existing tools and limits for all ten channels. Internal
bookkeeping and simple status messages can remain text.

## Evidence and actions

Missing values stay unknown. Keep currencies and conversion definitions
separate. Label partial pages, pending reports and incomplete periods. Render
a whole-scope comparison only from complete, comparable evidence. Retain the
provider's warnings and avoid presenting a partial ranking as the whole account.
Keep observations about a before/after change distinct from causal conclusions.

On a report scoped to one Meta ad, a compatible host offers **Show latest creative**. The customer can request the preview in the card. Avoid a second media lookup in chat if they use that control. For a text-only host or an explicit request in chat, use the exact ad's returned Mighty asset
ID and role or carousel position with `get_asset` when a preview helps and the
effective mode permits it. Reuse an authorized ad detail already in context;
otherwise obtain it with `get_meta_ad`. Fetch one relevant asset. Show
“Latest observed creative” and the returned content observation time with its
timezone separately from the performance dates. Label ad-level results as
results for the ad. A carousel card or dynamic variant does not inherit those
results as asset-level evidence. If media is unavailable or approval is declined,
continue with available copy and exact metrics without retrying through another
download route. Other channels use only their available trusted media paths.

The preference never authorizes an advertising change, paid preparation, broader
access or bypassing a host approval prompt. Displaying or selecting a card is not
approval to write. Preserve the existing channel's confirmation, fresh-state,
paused-creation, partial-success and uncertain-outcome rules. Show read-only
follow-ups when supported. Do not add action controls for unavailable operations.
