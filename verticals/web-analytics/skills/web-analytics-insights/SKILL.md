---
name: web-analytics-insights
description: Report, rank, compare, and trend website and search performance through Windsor.ai across Google Analytics 4, Google Search Console, Google Business Profile, Bing Webmaster Tools, PageSpeed Insights, Microsoft Clarity, Matomo, Plausible, Piwik PRO, Yandex Metrica, Adobe Analytics, Amplitude, Mixpanel, Semrush, Ahrefs, SE Ranking and Serpstat. Use for sessions, users, engagement, key events and revenue by channel, source or landing page; organic clicks, impressions, CTR and position by query or page; AI assistant referral traffic; traffic drops; page speed; and when the user asks what this plugin can do. Do not use to change anything.
---

# Web analytics insights

Read website, search and product analytics data through Windsor.ai and turn it into a clear report, ranking, comparison, or trend. This plugin connects Google Analytics 4 (`googleanalytics4`), Google Search Console (`searchconsole`), Google Business Profile (`google_my_business`), Bing Webmaster Tools (`bing_webmaster`), PageSpeed Insights (`google_pagespeed`), Microsoft Clarity (`microsoft_clarity`), Matomo (`matomo`), Plausible (`plausible`), Piwik PRO (`piwik_pro`), Yandex Metrica (`yandex_metrica`), Adobe Analytics (`adobe2`), Amplitude (`amplitude`), Mixpanel (`mixpanel`), Semrush (`semrush`), Ahrefs (`ahrefs`), SE Ranking (`seranking`) and Serpstat (`serpstat`).

## Resolve scope and time
- Call `get_connectors` first. If the source the question needs is not connected, hand off to /web-analytics-get-started. If several properties or sites match, ask which one.
- Read field ids from `get_fields` for the chosen connector, and `get_options` for date-filter columns and connector options. Never guess ids or field names.
- Use the date range the user gave. If none, use a sensible preset (last_30d, this_month, last_7d) and state which one you used. Append T to a preset to include today.

## Choose the smallest useful read
- Traffic by channel -> GA4 date or channel group with sessions, users, engaged sessions and key events, for both periods; compare in the answer.
- Top queries -> Search Console query with clicks, impressions, CTR and position, ranked by clicks unless told otherwise.
- Landing pages -> GA4 landing page with sessions, engagement rate and key events; add Search Console clicks for the same pages when the user asks about organic traffic.
- Traffic drop -> the last 7 days against the 7 before, by channel, then source, then landing page; name the step that explains most of the drop.
- AI assistant traffic -> GA4 sessions by session source for chatgpt.com, copilot, perplexity and gemini; say these are referrals GA4 recorded, not all visits from those assistants.
- Page speed -> the seo-tools skill (PageSpeed Insights, `google_pagespeed`); Core Web Vitals per URL and strategy (mobile or desktop).
- Product events -> the product-analytics skill.
- Keep field sets small and request only the accounts you need. Check for truncated or paginated results before claiming complete coverage.

## Accuracy guardrails
- If "best", "top" or "worst" lacks a metric, ask which metric should define the ranking.
- GA4 counts sessions, Search Console counts clicks, Plausible and Matomo count visits; never add them together.
- Search Console data lags about two days, and average position is an average of averages; say so when precision matters.
- Compute rates (CTR, engagement rate, conversion rate) from summed totals, never by averaging rates across rows.
- Only Google Business Profile has write actions here (see the google-business-profile skill). Never imply an analytics or search setting can be changed from here.
- If a field the user wants is not in `get_fields`, say so rather than substituting a different metric.

## Answering "what can you do"
Call `get_connectors` with include_not_yet_connected=True and answer from it: which sources are connected and which can be connected. For ads, social media, CRM and e-commerce, point the user to the main Windsor.ai plugin or connector.

## Answer with evidence
Lead with the requested result, then state the source and property, the time window, and the numbers behind the conclusion. Keep internal ids and raw JSON out of the answer unless the user asks for them.

## Hand-offs
- Connecting a source -> /web-analytics-get-started
- Google Business Profile posts, reviews and listing edits -> /google-business-profile
- Recurring, scheduled or automated exports -> the main Windsor.ai plugin or connector
- Multi-step analysis or a review across many sites -> web-analytics-analyst agent
