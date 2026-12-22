---
name: product-analytics
description: Read web and product analytics data through Windsor.ai from Microsoft Clarity, Matomo, Plausible, Piwik PRO, Yandex Metrica, Adobe Analytics, Amplitude and Mixpanel - visits, pageviews, sources, events, unique users, funnels, rage clicks and dead clicks. Use when the user asks about one of these tools, top events, event trends, or behaviour signals. Read-only. Do not use for GA4 (use google-analytics-4).
---

# Product and web analytics via Windsor.ai

These connectors are read-only: Microsoft Clarity (`microsoft_clarity`), Matomo (`matomo`), Plausible (`plausible`), Piwik PRO (`piwik_pro`), Yandex Metrica (`yandex_metrica`), Adobe Analytics (`adobe2`), Amplitude (`amplitude`) and Mixpanel (`mixpanel`).

## How to read
- Call `get_connectors` for the connected sites or projects, then `get_fields`. Each tool names its metrics differently (visits, sessions, pageviews, events, unique users); never guess a field id or map one tool's metric onto another's without saying so.
- Amplitude and Mixpanel are event-based: read event name with event count and unique users. For top events, rank by count and show the change against the previous period.
- Microsoft Clarity reports behaviour signals such as rage clicks, dead clicks, quick backs and scroll depth by page; report them per page with the session count.
- Matomo reports visits and visitors by source and page. Plausible returns only totals (`stats__visits`, `stats__visitors`, `stats__pageviews`, bounce rate, visit duration) and breakdowns by country, region and city, with no page or traffic-source breakdown: say so when asked. Neither counts GA4 sessions, so never add them to GA4 numbers.
- Adobe Analytics report suites can hold many metrics and dimensions; keep the read to the few the question needs.

## Answer
Lead with the answer, then the tool, site or project, the date range, and the numbers.

## Hand-offs
- GA4 -> /google-analytics-4
- Reports across sources -> /web-analytics-insights
- Connecting a tool -> /windsor-connect
