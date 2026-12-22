# Windsor.ai for CRM & Pipeline

Connect your CRM, your ad accounts and Google Analytics 4 (GA4) from Claude through [Windsor.ai](https://windsor.ai), and see which campaigns your deals came from and what an opportunity or a won deal cost per channel.

For e-commerce, finance, organic social, SEO and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also covers these sources, so install one or the other: with both, Claude sees two copies of the same tools.

## What This Plugin Does

- **Pipeline by source and campaign:** deal amount, stage and close date by the source, lead source, origin or UTM values each CRM stores
- **Cost per lead, opportunity and won deal:** ad spend next to the CRM counts, per campaign and channel
- **Revenue against spend:** closed-won revenue from the CRM against ad spend per channel
- **Full funnel:** ad impressions and clicks, GA4 sessions and key events, leads, deals and won deals, with the rate between each step
- **CRM reports:** deals by pipeline and stage, win rate by source, new leads
- **Make changes:**
  - HubSpot: create contacts, companies, deals and tasks; update contacts and deals; log notes; associate records; manage list membership
  - Salesforce: create, update and delete records of any object; update or upsert records in bulk; add campaign members; convert leads
  - Pipedrive: create people, deals and activities; update people; move deals between stages; add notes and labels
  - GoHighLevel: create and update contacts; add and remove tags; add contacts to workflows or remove them; add and delete contact notes; create draft invoices
  - Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Microsoft Ads: pause and enable campaigns, set budgets, and the other write actions each platform's skill lists
  - Zoho CRM, ActiveCampaign and GA4 are read-only

Claude matches deals to campaigns by the source, UTM or campaign values the CRM stores, and reports how many records matched. ActiveCampaign deals carry none of these values. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-pipeline-plugin
/plugin install windsor-pipeline@windsor-pipeline
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-pipeline-plugin
claude plugin install windsor-pipeline@windsor-pipeline
```

## Setup

After installing, run `/mcp`, select `windsor-pipeline` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/pipeline-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/ad-spend-to-revenue` | Ad spend per platform next to CRM leads, deals and won revenue, with cost per lead and ROAS |
| `/cost-per-lead` | Cost per lead, opportunity and won deal for each campaign, matched by UTM campaign |
| `/full-funnel` | Impressions, clicks, GA4 sessions, leads, deals and won deals, with the rate between each step |
| `/weekly-marketing-sales-summary` | The last 7 days against the 7 days before: spend, leads, deals and won revenue |
| `/pipeline-report` | Open deals by stage, value and owner, deals won and lost, and overdue deals |
| `/new-leads` | New leads of the last 7 days with source, owner and stage |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/pipeline-get-started` | Sign in, connect the CRM, ad accounts and GA4, first report |
| `/pipeline-insights` | Ad spend matched to leads, deals and won revenue |
| `/crm-insights` | CRM-only reports, rankings and trends |
| `/crm-manage` | Confirmed changes in HubSpot, Salesforce, Pipedrive and GoHighLevel |
| `/hubspot`, `/salesforce`, `/pipedrive`, `/gohighlevel` | CRM-specific fields and write actions |
| `/google-ads`, `/facebook-ads`, `/tiktok-ads`, `/linkedin-ads`, `/microsoft-ads` | Ad platform fields and write actions |
| `/google-analytics-4` | GA4 sessions, key events and landing pages |

## Agent

- **Blended Revenue Analyst** joins ad spend with GA4 and CRM data across sources, reports cost per lead, cost per won deal and ROAS by channel or campaign, and shows how much of the data matched. Read-only: it cannot call write tools.

## Supported Platforms

Meta Ads · Google Ads · TikTok Ads · LinkedIn Ads · Microsoft Ads (Bing) · Google Analytics 4 · GoHighLevel · HubSpot · Salesforce · Pipedrive · Zoho CRM · ActiveCampaign

## Examples

```
> For the last 90 days, show ad spend per platform next to the deals and won revenue in HubSpot

> What did a won deal cost per LinkedIn campaign last quarter?

> Show the funnel from impressions to won deals for the last 30 days

> Which lead sources have the best win rate in Salesforce?

> Compare last week with the week before: spend, leads, new deals and won revenue
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-pipeline`, re-authenticate and sign in again.
- **A source shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my HubSpot account" for a setup link.
- **Few deals match a campaign:** the CRM needs UTM or source values on its contacts or deals. Capture UTMs in hidden form fields, or pass gclid into the CRM.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's CRM and pipeline MCP server at `mcp.windsor.ai/pipeline/`, which reads data from, and makes approved changes on, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Windsor.ai for CRM & Pipeline connector in the Claude directory](https://claude.ai/directory/windsor-ai-for-crm-pipeline)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
