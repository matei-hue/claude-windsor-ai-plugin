---
name: organic-traffic-insights
description: Report, rank, compare, and trend organic search and website traffic through Windsor.ai across Google Search Console, GA4, Google Business Profile, Bing Webmaster Tools, PageSpeed Insights, Semrush, Ahrefs, SE Ranking and Serpstat. Use for clicks, impressions, CTR and position by query or page; branded and non-branded queries; clicks from Google's generative AI features; organic and AI assistant sessions, engagement and key events by landing page; keyword rankings and backlinks; Core Web Vitals; local listing views and calls; traffic drops; indexing checks; and when the user asks what this plugin can do. Do not use to change anything; Google Business Profile changes go through google-business-profile.
---

# Organic traffic insights

Read organic search and website data through Windsor.ai and turn it into a clear report, ranking, comparison, or trend. This plugin connects Google Analytics 4 (`googleanalytics4`), Google Search Console (`searchconsole`), Google Business Profile (`google_my_business`), Bing Webmaster Tools (`bing_webmaster`), PageSpeed Insights (`google_pagespeed`), Semrush (`semrush`), Ahrefs (`ahrefs`), SE Ranking (`seranking`) and Serpstat (`serpstat`). Every data and action tool takes one of these connector slugs.

## Resolve scope and time
- Call `get_connectors` first. If the source the question needs is not connected, hand off to /organic-traffic-get-started. If several sites, properties or locations match, ask which one.
- Read field ids from `get_fields` for the chosen connector, and `get_options` for date-filter columns and connector options. Never guess ids or field names.
- Use the date range the user gave. If none, use the 28 days that end 3 days before today, so Search Console's incomplete newest days are left out, and state the dates. When one answer combines Search Console and GA4, or compares two sources, use the same explicit `date_from` and `date_to` for both.

## Choose the smallest useful read
- Top queries or pages -> Search Console `query` or `page` with `clicks`, `impressions`, `ctr` and `position`, ranked by clicks unless told otherwise.
- Branded vs non-branded -> `branded_classification` (Google's label) where the property has it, otherwise `branded_vs_nonbranded` (domain name in the query); say which.
- Google's AI features -> `gen_ai_clicks`, `gen_ai_impressions`, `gen_ai_ctr` in their own read (date, page, country, device or search_type only), from 18 May 2026. They count AI Overviews, AI Mode and Discover together; filter `search_type` to web for AI search only, and say which you report.
- Organic landing pages -> GA4 `landing_page` with `sessions`, `engagement_rate` and `conversions` (key events), filtered to `session_default_channel_group` = Organic Search; add Search Console clicks for the same pages when asked.
- AI assistant traffic -> GA4 sessions by `source` for chatgpt.com, perplexity, copilot and gemini; say these are referrals GA4 recorded, not every visit those assistants caused.
- Traffic drop -> /find-traffic-drop.
- Indexing -> Search Console `inspect_url` per URL (read-only, 2,000 a day per property) and `list_sitemaps`; see /index-check.
- Rankings and backlinks -> the seo-tools skill; name the tool, engine, location and device.
- Page speed -> PageSpeed Insights per URL and strategy (mobile or desktop); see /page-speed-check.
- Local -> Google Business Profile views, website clicks, calls and direction requests per location.
- Keep field sets small and request only the accounts you need. Check for truncated or paginated results before claiming complete coverage.

## Accuracy guardrails
- Search Console counts clicks, GA4 counts sessions, Bing Webmaster Tools counts Bing clicks; never add them together.
- Search Console data lags two to three days, and average position is an average of averages; say so when precision matters.
- Compute rates (CTR, engagement rate, conversion rate) from summed totals, never by averaging rates across rows.
- Authority scores (Ahrefs Domain Rating, Semrush Authority Score) belong to their tool and are not comparable.
- Only Google Business Profile has write actions here (see the google-business-profile skill). Search Console's actions only read. Never imply a search or analytics setting can be changed from here, or that indexing can be requested.
- If a field the user wants is not in `get_fields`, say so rather than substituting a different metric.

## Answering "what can you do"
Call `get_connectors` with include_not_yet_connected=True and answer from it: which of the nine sources are connected and which can be connected. For ads, social media, CRM and e-commerce, point the user to the main Windsor.ai plugin or connector.

## Answer with evidence
Lead with the requested result, then state the source and site, the time window, and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them.

## Hand-offs
- Connecting a source -> /organic-traffic-get-started
- Google Business Profile posts, reviews and listing edits -> /google-business-profile
- Multi-step analysis or a review across many sites -> organic-traffic-analyst agent
