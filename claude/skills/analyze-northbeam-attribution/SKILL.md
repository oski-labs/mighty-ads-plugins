---
name: analyze-northbeam-attribution
description: Answer Northbeam Sales Attribution questions, compare Northbeam with ad-platform reporting, inspect reporting freshness, or review submitted custom spend for a Mighty brand.
---

# Analyze Northbeam attribution

## Custom spend

A request such as “For Northbeam Test, show daily custom spend” identifies a
Mighty brand and leaves the upload account ID missing. For a custom-spend request
with no explicitly supplied or previously confirmed upload account ID, respond
first with “What platform account ID was used to upload this custom spend to
Northbeam?” Wait for the answer before making the custom-spend call.

Only pass the confirmed upload account ID as `platform_account_id`. Never infer
it from the brand name, Northbeam Data Client ID, or Mighty connection ID.
If the user is unsure, point them to the upload configuration. With a confirmed
ID, call `list_northbeam_custom_spend` using daily dates or hourly timestamps.
Follow `next_page` to inspect submitted spend, clicks and impressions.

## Sales Attribution

Use these steps for campaign reporting and spend across channels.

1. Resolve the brand with `list_organization_brands` if it is unknown. Use
   `check_northbeam_readiness` if the connection is unknown or the user asks
   about freshness. When several clients are available, ask the user to select
   one. Reuse the selected brand and connection. Send users to the brand's
   Northbeam integration when they need to connect or replace a key.
2. Match the dates, time zone, attribution model, attribution window, and
   accounting mode the user wants. For dashboard comparisons, use the dashboard
   settings. Ask about a missing setting if it could materially change the
   answer. Use `get_northbeam_report_options` for unconfirmed metric IDs or
   models. When the user names a specific channel, discover and use its
   `Platform (Northbeam)` breakdown value in the export request to reduce the
   rows to read.
3. Use `start_northbeam_attribution_report` for attributed revenue, purchases,
   customer acquisition or spend across channels. Select the least granular
   level and fewest metrics that answer the question. Start with platform or
   campaign, then use ad set or ad when the user needs a drill-down.
   For a range of complete calendar days, set `start_at` to 00:00:00 on the
   first requested day and `end_at` to 23:59:59 on the last requested day.
   Use the reporting time-zone offset for each boundary. For June 1–7 UTC,
   use June 1 at 00:00:00 UTC through June 7 at 23:59:59 UTC. Northbeam can
   include an extra day if the end timestamp is midnight on the following
   date. When the user specifies exact times, preserve those timestamps.
4. Pass the cursor to `get_northbeam_attribution_report`. While pending, wait
   before checking the same cursor again. If the interaction cannot wait,
   report that the export is still processing and resume with the same cursor.
   Preserve the next cursor for further pages. For rankings or totals, read
   every relevant page first or explicitly label the result as partial. If
   Northbeam flags a warning, say coverage may differ from the request.
5. Label results with Northbeam as the source and give the dates, attribution
   model, lookback and cash or accrual mode. Use a currency code or symbol only
   when the returned data explicitly identifies the currency or the user has
   confirmed it for this Northbeam report. Otherwise show bare numbers and
   say “Reporting currency unspecified.” Keep provider conversions separate and compare
   matching periods, entities and definitions. Treat blank values as missing
   and avoid averaging row-level CPA or ROAS.
