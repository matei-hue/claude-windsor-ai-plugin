# Windsor.ai for Social Ads

Create, change and report on paid social campaigns in Meta Ads (Facebook and Instagram), TikTok Ads, LinkedIn Ads, Snapchat Ads and Pinterest Ads from Claude through [Windsor.ai](https://windsor.ai). The plugin connects only your paid social ad accounts. Its skills, commands and agents cover paid social work: reporting, pacing, wasted spend, creative fatigue, audiences and campaign changes.

For organic posts, comments and Page insights, use the [Windsor.ai for Social Media plugin](https://github.com/windsor-ai/claude-windsor-social-media-plugin). For Google Ads, Microsoft Ads, Amazon Ads and ChatGPT Ads, use the [Windsor.ai for Paid Media plugin](https://github.com/windsor-ai/claude-windsor-paid-media-plugin). For analytics, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The Paid Media and main plugins' servers also read and change Meta, TikTok and LinkedIn Ads: install only one of the plugins that cover a platform, or Claude sees two copies of the same tools.

> This repository is generated from the main plugin repository by `scripts/build_vertical.py` there. Fix shared skills and commands in the main repository and rebuild; edit only the files under `verticals/social-ads/` there for anything specific to this plugin.

## What This Plugin Does

- **Report across platforms:** spend, impressions, reach, frequency, clicks, CTR, CPM, conversions, CPA and ROAS by account, campaign, ad set or ad group, and ad
- **Compare platforms:** this period against the previous one, per platform and account, with each currency kept separate
- **Check pacing:** month-to-date spend against budget for every account, client or brand
- **Find wasted spend:** spend with no conversions, cost per conversion more than twice the account average, and Meta ads with rising frequency and falling CTR
- **Make changes:**
  - Meta Ads: create campaigns, ad sets, image and video ads and lead forms; create website, lookalike and customer list audiences and upload customer lists; send offline conversions through the Conversions API; duplicate ad sets; edit targeting, bids, ad copy and creative; set budgets and spend caps; boost posts; archive or delete
  - TikTok Ads: create campaigns, ad groups and ads from existing videos or TikTok posts; edit ad group targeting and bids and ad text, call to action, landing page and creative; set budgets
  - LinkedIn Ads: set campaign and campaign group budgets; set campaign schedules, targeting and audiences; upload company list audiences; create ads from existing posts
  - Snapchat Ads: pause or enable campaigns, ad squads and ads; set campaign and ad squad budgets
  - Pinterest Ads: pause or enable campaigns, ad groups and ads; set campaign and ad group budgets
  - Every platform: pause or enable campaigns, ad sets or ad groups, and ads

Changes to budgets and bids, Meta and TikTok targeting changes, and changes that turn on spend come back from Windsor.ai as a preview that you approve before anything runs. New campaigns, ad sets, ad groups and ads on Meta Ads and TikTok Ads are created paused, and new LinkedIn Ads campaign groups, campaigns and creatives as drafts. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-social-ads-plugin
/plugin install windsor-social-ads@windsor-social-ads
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-social-ads-plugin
claude plugin install windsor-social-ads@windsor-social-ads
```

## Setup

After installing, run `/mcp`, select `windsor-social-ads` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/campaign-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/campaign-report` | Campaign performance for the last 30 days across every connected ad account |
| `/compare-channels` | Spend, conversions, cost per conversion, CPM and ROAS by platform, this period against the previous one |
| `/pacing` | Month-to-date spend against budget for every account, client or brand |
| `/wasted-spend` | Non-converting spend across all connected platforms, fixed after you approve |
| `/optimization-review` | Review of every connected ad account ending in numbered proposals; it never applies changes and can run unattended |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/social-ads-get-started` | Sign in, connect or reconnect ad accounts, first report |
| `/social-ads-insights` | Reports, rankings, comparisons and trends across platforms |
| `/social-ads-optimize` | Find and fix wasted ad spend, with approval |
| `/social-ads-manage` | Confirmed changes on any connected ad account |
| `/facebook-ads`, `/tiktok-ads`, `/linkedin-ads`, `/pinterest-ads`, `/snapchat-ads` | Platform-specific fields, write actions and units |

## Agents

- **Social Ads Analyst** handles multi-step work for one business or client: diagnosing a drop in conversions or a rise in CPA, finding which campaigns, audiences and creatives drive results, and weekly reviews with recommended changes. It proposes changes; you confirm them in the main conversation.
- **Portfolio Analyst** runs the same review across many accounts at once (every client of an agency, or every brand or market of one business) and returns one row per entity with flags and proposed changes. Read-only: it cannot call write tools.

## Supported Platforms

Meta Ads (Facebook and Instagram) · TikTok Ads · LinkedIn Ads · Snapchat Ads · Pinterest Ads

## Examples

```
> Compare CPA and ROAS across Meta Ads, TikTok Ads and Pinterest Ads for last month

> Which Meta ad sets spent money in the last 14 days without a conversion? Pause them

> Which Meta ads have rising frequency and falling CTR this month?

> Which of my clients will overspend on paid social this month?

> Create a lookalike audience from my purchasers in the US and add it to a new paused ad set

> Move 20% of the budget from my worst LinkedIn campaign to my best one

> Raise the daily budget of my best Snapchat ad squad to 80
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-social-ads`, re-authenticate and sign in again.
- **A platform shows no accounts:** connect the account in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my TikTok Ads account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by platform. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's social ads MCP server at `mcp.windsor.ai/social_ads/`, which reads data from, and makes approved changes on, the ad accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
