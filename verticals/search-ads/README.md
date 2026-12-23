# Windsor.ai for Search Ads

Report on and manage search ads in Google Ads, Microsoft Ads (Bing Ads) and Yahoo! JAPAN Ads from Claude through [Windsor.ai](https://windsor.ai). The plugin connects only your search ads accounts, and its server gives Claude tools built for search ads: a report tool per platform, a search terms report, a wasted spend report, and create, update and delete tools per platform.

For Meta, TikTok, LinkedIn and Amazon Ads, analytics, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin) or the [Windsor.ai for Paid Media plugin](https://github.com/windsor-ai/claude-windsor-paid-media-plugin). Both also cover Google Ads and Microsoft Ads, so install one of them or this plugin: with both, Claude sees two sets of tools for the same accounts.

> This repository is generated from the main plugin repository by `scripts/build_vertical.py` there. Fix shared skills and commands in the main repository and rebuild; edit only the files under `verticals/search-ads/` there for anything specific to this plugin.

## What This Plugin Does

- **Report:** spend, clicks, impressions, CTR, CPC, conversions, cost per conversion and ROAS by account, campaign, ad group, ad, keyword and search term; Quality Score and impression share on Google Ads
- **Find waste:** search terms and ad groups that spend without converting, and ad groups whose cost per conversion is more than twice their account's average
- **Check pacing:** month-to-date spend against budget for every account, client or brand
- **Make changes** (Google Ads and Microsoft Ads; Yahoo! JAPAN Ads is read-only):
  - Google Ads: create Search, Display and Performance Max campaigns, ad groups, asset groups, responsive search ads and assets; add, update and remove keywords and negative keywords; set budgets, bidding strategies, portfolio strategies, max CPC, CPC ceilings, target CPA and ROAS; change networks, locations, languages, ad schedules, device bids, tracking templates and URL suffixes; manage conversion actions, Customer Match lists and product groups; upload image assets
  - Microsoft Ads: create Search campaigns (paused), ad groups and responsive search ads; change bid strategies; add, update and remove keywords and negative keywords; set budgets and max CPC; pause or enable campaigns, ad groups and ads; build customer list audiences and attach, exclude or detach them

Most new items are created paused; a new Google Ads asset group or ad asset can serve as soon as its campaign does. Changes that can affect spend, such as budget, bid and target changes (cuts included), enabling, and audience, schedule and network changes, can come back as a preview that you approve before they run.

## What the Server's Tools Can Do

Most tools of the `windsor-search-ads` server only read. These tools change, send or delete something in your name. The plugin's skills tell Claude to ask you before it runs one:

- `google_ads_create`, `google_ads_update`, `microsoft_ads_create`, `microsoft_ads_update` **create and change** campaigns (new Microsoft Ads campaigns are Search campaigns), ad groups, ads, keywords, budgets, bids, targeting and the other items listed above. `upload_customer_match_list`, `upload_customer_list` and `upload_offline_conversions` **send** customer emails, phone numbers or addresses and offline conversions to Google or Microsoft (the Google Ads actions hash them before sending).
- `google_ads_delete`, `microsoft_ads_delete` **remove** keywords, negative keywords, product groups, ad assets, Customer Match lists and audience targeting. Removed keywords, product groups and Customer Match lists cannot be undone; removed negative keywords, ad asset links and audience targeting can be added back.
- `google_ads_upload_image_asset` opens an upload link and **sends** the images you pick to your Google Ads asset library.
- `contact_windsor` **sends** a message from you to Windsor.ai support.
- `create_destination_task` creates a scheduled export that **writes** ads data to a destination you connected in Windsor.ai, such as a spreadsheet or a data warehouse, and can **overwrite** rows already there.
- `create_custom_field` creates a custom field in your Windsor.ai account.
- `deselect_accounts` **removes** accounts from the accounts Windsor.ai reads for you, which changes what this plugin can access until you choose them again.

No tool makes a payment to Windsor.ai or changes who can sign in to your ad accounts. Budget, bid, target and enable changes change ad spend, and each one needs your approval of a preview first. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-search-ads-plugin
/plugin install windsor-search-ads@windsor-search-ads
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-search-ads-plugin
claude plugin install windsor-search-ads@windsor-search-ads
```

## Setup

After installing, run `/mcp`, select `windsor-search-ads` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/campaign-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/campaign-report` | Campaign performance for the last 30 days across every connected account |
| `/search-terms` | Search terms that spend without converting, added as negative keywords after you approve |
| `/wasted-spend` | Ad groups that spend without converting, or at more than twice the account's cost per conversion |
| `/pacing` | Month-to-date spend against budget for every account, client or brand |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/search-ads-get-started` | Sign in, connect or reconnect accounts, first report |
| `/search-ads-insights` | Reports, search terms, wasted spend, Quality Score and impression share |
| `/search-ads-manage` | Confirmed changes on Google Ads and Microsoft Ads |
| `/google-ads`, `/microsoft-ads` | Platform-specific fields, actions and units |

## Agent

- **Search Ads Analyst** handles multi-step work: why conversions dropped or CPA rose, which search terms and keywords waste budget, Quality Score and impression share audits, weekly reviews. It proposes changes; you confirm them in the main conversation. It cannot call the create, update, delete or upload tools.

## Supported Platforms

Google Ads · Microsoft Ads (Bing Ads) · Yahoo! JAPAN Ads (read-only)

## Examples

```
> Which search terms spent money in the last 30 days without a conversion?

> Add the ones I approve as exact-match negatives in the Brand campaign

> Which Google Ads campaigns are losing impression share to budget?

> Show keywords with a Quality Score below 5 and their spend

> Will any of my accounts overspend this month?

> Lower max CPC by 15% on Microsoft Ads keywords with no conversions in 60 days
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-search-ads`, re-authenticate and sign in again.
- **A platform shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my Google Ads account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A report says "pending":** large reports run in the background; Claude asks again until the rows arrive.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's search ads MCP server at `mcp.windsor.ai/search_ads/`, which reads data from, and makes approved changes on, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by Google, Microsoft or LY Corporation.

## Links

- [Windsor.ai](https://windsor.ai)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
