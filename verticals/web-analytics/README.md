# Windsor.ai for Web Analytics

Ask about your website and organic search traffic from Claude through [Windsor.ai](https://windsor.ai). One question can show Google Search Console clicks next to GA4 sessions for each landing page. Use it for SEO reporting, content audits, traffic drop checks and monthly website reports.

For ads, social media, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also covers these sources, so install one or the other: with both, Claude sees two copies of the same tools.

## What This Plugin Does

- **Google Search Console:** clicks, impressions, CTR and average position by query, page, country, device and date, for web, image, video and news search
- **GA4:** sessions, users, engagement rate, key events and revenue by channel, source, landing page, country and device, including the visits ChatGPT, Copilot, Perplexity and Gemini referred
- **Google Business Profile:** impressions on Search and Maps, website clicks, calls, direction requests, search keywords and reviews by location
- **SEO tools:** keyword rankings, backlinks and competitors from Semrush, Ahrefs, SE Ranking and Serpstat, and Bing search performance from Bing Webmaster Tools
- **Page speed:** Core Web Vitals and performance scores from PageSpeed Insights
- **Product analytics:** visits, events and behaviour signals from Microsoft Clarity, Matomo, Plausible, Piwik PRO, Yandex Metrica, Adobe Analytics, Amplitude and Mixpanel
- **Make changes:** Google Business Profile posts, review replies, photos, hours, special hours, open status, address, categories, attributes, services and service area. All other sources are read-only.

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-web-analytics-plugin
/plugin install windsor-web-analytics@windsor-web-analytics
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-web-analytics-plugin
claude plugin install windsor-web-analytics@windsor-web-analytics
```

## Setup

After installing, run `/mcp`, select `windsor-web-analytics` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/traffic-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/traffic-report` | Sessions, users and key events by channel, last 30 days against the 30 before |
| `/seo-report` | Top Search Console queries and pages, movers, and pages with low CTR |
| `/find-traffic-drop` | The channel, source or page behind a drop in sessions or organic clicks |
| `/page-speed-check` | Core Web Vitals for the top landing pages |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/web-analytics-get-started` | Sign in, connect GA4, Search Console or another source, first report |
| `/web-analytics-insights` | Reports, rankings, comparisons and trends across sources |
| `/google-analytics-4`, `/google-search-console` | GA4 and Search Console fields and reports |
| `/google-business-profile` | Local listing insights, posts, review replies and listing edits |
| `/seo-tools` | Semrush, Ahrefs, SE Ranking, Serpstat, Bing Webmaster Tools and PageSpeed Insights |
| `/product-analytics` | Clarity, Matomo, Plausible, Piwik PRO, Yandex Metrica, Adobe Analytics, Amplitude and Mixpanel |

## Agent

- **Web Analytics Analyst** handles multi-step work: traffic drops, content audits, monthly website reports, or the same review for every site or client. Read-only: it cannot call write tools.

## Supported Sources

Google Analytics 4 · Google Search Console · Google Business Profile · Bing Webmaster Tools · PageSpeed Insights · Microsoft Clarity · Matomo · Plausible · Piwik PRO · Yandex Metrica · Adobe Analytics · Amplitude · Mixpanel · Semrush · Ahrefs · SE Ranking · Serpstat

## Examples

```
> Show my top 20 landing pages by sessions with engagement rate and key events

> Which queries lost the most clicks this month?

> Why did sessions drop last week?

> How many visits did ChatGPT and Perplexity send us last month, by landing page?

> Check Core Web Vitals for my top ten pages

> Reply to the new one-star reviews on my Google Business Profile
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-web-analytics`, re-authenticate and sign in again.
- **A source shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my GA4 property" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by source. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's web analytics MCP server at `mcp.windsor.ai/web_analytics/`, which reads data from, and makes approved Google Business Profile changes on, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Windsor.ai for Web Analytics connector in the Claude directory](https://claude.ai/directory/windsor-ai-for-web-analytics)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
