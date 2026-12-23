# Windsor.ai for Organic Traffic

Report on organic search and website traffic from Claude through [Windsor.ai](https://windsor.ai). One question can show Google Search Console clicks next to GA4 sessions and key events for each landing page, or check whether the pages that lost traffic are still indexed. Use it for SEO reports, traffic drop checks, indexing audits, local listings and monthly reports for every site or client.

For ads, social media, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also covers these sources, so install one or the other: with both, Claude sees two copies of the same tools.

## What This Plugin Does

- **Google Search Console:** clicks, impressions, CTR and average position by query, page, country, device, search type and date; Google's branded and non-branded split; clicks and impressions from Google's generative AI features (AI Overviews, AI Mode and Discover)
- **URL inspection and sitemaps:** how Google indexes a URL (verdict, coverage, last crawl, canonical, rich results) and the state of each sitemap. Requesting indexing and submitting sitemaps stay in Search Console.
- **GA4:** organic sessions, engagement rate and key events by landing page, and the visits ChatGPT, Perplexity, Copilot and Gemini referred
- **Google Business Profile:** views on Search and Maps, website clicks, calls, direction requests and reviews by location
- **SEO tools:** keyword rankings, backlinks and competitors from Semrush, Ahrefs, SE Ranking and Serpstat, and Bing search performance from Bing Webmaster Tools
- **Page speed:** Core Web Vitals and performance scores from PageSpeed Insights
- **Make changes:** Google Business Profile review replies, posts, photos, hours, special hours, open status, description, categories, attributes, services, service area and address. Claude shows each change and makes it only after you confirm. All other sources are read-only.

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-organic-traffic-plugin
/plugin install windsor-organic-traffic@windsor-organic-traffic
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-organic-traffic-plugin
claude plugin install windsor-organic-traffic@windsor-organic-traffic
```

## Setup

After installing, run `/mcp`, select `windsor-organic-traffic` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/seo-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/seo-report` | Top Search Console queries and pages, movers, branded share, and pages with low CTR |
| `/find-traffic-drop` | The pages, queries or channel behind a drop in organic clicks or sessions |
| `/index-check` | URL inspection for a list of pages, and the state of the sitemaps |
| `/page-speed-check` | Core Web Vitals for the top organic landing pages |
| `/review-replies` | Google Business Profile reviews without a reply, with drafts published after you approve |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/organic-traffic-get-started` | Sign in, connect Search Console, GA4 or another source, first report |
| `/organic-traffic-insights` | Reports, rankings, comparisons and trends across sources |
| `/google-search-console`, `/google-analytics-4` | Search Console and GA4 fields, reports and URL inspection |
| `/google-business-profile` | Local listing insights, posts, review replies and listing edits |
| `/seo-tools` | Semrush, Ahrefs, SE Ranking, Serpstat, Bing Webmaster Tools and PageSpeed Insights |

## Agent

- **Organic Traffic Analyst** handles multi-step work: organic traffic drops, content audits with a list of URLs to inspect, monthly SEO reports, or the same review for every site or client. Read-only: it cannot call write tools.

## Supported Sources

Google Search Console · Google Analytics 4 · Google Business Profile · Bing Webmaster Tools · PageSpeed Insights · Semrush · Ahrefs · SE Ranking · Serpstat

## Examples

```
> Which queries lost the most clicks this month, and on which pages?

> How many clicks did AI Overviews and AI Mode send us last month, by page?

> Why did organic traffic drop last week?

> Are my ten biggest losers still indexed with the right canonical?

> How many visits did ChatGPT and Perplexity send us last month, by landing page?

> Check Core Web Vitals for my top ten organic pages

> Reply to the new one-star reviews on my Google Business Profile
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-organic-traffic`, re-authenticate and sign in again.
- **A source shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my Search Console" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by source. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's organic traffic MCP server at `mcp.windsor.ai/seo/`, which reads data from, and makes approved Google Business Profile changes on, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
