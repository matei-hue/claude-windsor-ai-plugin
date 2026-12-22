# Windsor.ai for Retail Ads

Report on and manage retail media ads in Amazon Ads, Amazon DSP, Walmart Connect and Criteo from Claude through [Windsor.ai](https://windsor.ai), next to your Amazon Seller Central, Amazon Vendor Central and Walmart Marketplace sales. Its skills, commands and agent cover retail media work only: ACoS, ROAS and TACoS, search terms, placements, ASINs, retailer comparisons and Amazon campaign changes.

For Google Ads, Meta Ads, analytics, CRM and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also reads and changes these retail sources. Install one or the other: with both, Claude sees two copies of the same tools.

> This repository is generated from the main plugin repository by `scripts/build_vertical.py` there. Fix shared skills in the main repository and rebuild; edit only the files under `verticals/retail-ads/` there for anything specific to this plugin.

## What This Plugin Does

- **Report across retailers:** spend, impressions, clicks, ad sales, ACoS and ROAS by retailer, marketplace, campaign, ad group, keyword, search term, placement and ASIN
- **TACoS:** ad spend against total sales from Amazon Seller Central, Amazon Vendor Central or Walmart Marketplace, per marketplace, per week or per ASIN
- **Compare retailers:** Amazon, Walmart and Criteo side by side, with each retailer's sales window named and each currency shown separately (Criteo counts sales on your own website)
- **Find wasted spend:** Amazon search terms with spend and no sales, proposed as negative keywords
- **Make changes:**
  - Amazon Ads (Sponsored Products): pause or enable campaigns; set daily budgets, keyword and product target bids and placement bid adjustments (Top of Search, Product Pages, Rest of Search); add keywords; add or remove negative keywords; enable, pause or archive keywords and product targets
  - Amazon DSP: create a campaign (created inactive), rename it, switch it on or off
  - Amazon Seller Central: update an existing listing's title, description, bullet points, images, price, Amazon Business price and quantity discounts
  - Walmart Connect, Criteo, Amazon Vendor Central and Walmart Marketplace are read-only

Changes that start or raise spend, such as enabling a campaign, setting a budget or a bid, or adding keywords, can come back from Windsor.ai as a preview that you approve before anything runs. New Amazon keywords start enabled, and an archived Amazon keyword or target cannot be enabled again. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-retail-ads-plugin
/plugin install windsor-retail-ads@windsor-retail-ads
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-retail-ads-plugin
claude plugin install windsor-retail-ads@windsor-retail-ads
```

## Setup

After installing, run `/mcp`, select `windsor-retail-ads` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/retail-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/retail-report` | Spend, ad sales, ACoS and ROAS by retailer and campaign for the last 30 days |
| `/acos-tacos` | ACoS and TACoS per marketplace and week, from ad spend and marketplace sales |
| `/amazon-search-terms` | Amazon search terms that spend without sales, added as negative keywords after you approve |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/retail-ads-get-started` | Sign in, connect or reconnect a retail account, first report |
| `/retail-ads-insights` | Reports, ACoS, TACoS, rankings and retailer comparisons |
| `/retail-ads-manage` | Confirmed changes on Amazon Ads, Amazon DSP and Amazon listings |
| `/amazon-ads`, `/amazon-dsp`, `/walmart-ads`, `/criteo`, `/amazon-seller-central` | Platform-specific fields, write actions and units |

## Agent

- **Retail Ads Analyst** handles multi-step work for one brand or client: why ACoS or TACoS rose, which campaigns, ASINs and search terms drive sales, retailer comparisons and weekly reviews. It proposes changes; you confirm them in the main conversation. Read-only: it cannot call write tools.

## Supported Platforms

Amazon Ads (Sponsored Products, Sponsored Brands, Sponsored Display; changes on Sponsored Products only) · Amazon DSP · Walmart Connect · Criteo · Amazon Seller Central · Amazon Vendor Central · Walmart Marketplace

## Examples

```
> What was my TACoS on Amazon US by week over the last two months?

> Which Sponsored Products search terms spent money in the last 30 days without a sale? Add the ones I approve as negatives

> Compare ACoS on Amazon, Walmart Connect and Criteo for last month

> Which ASINs have the highest ad spend against their total sales?

> Raise Top of Search bid adjustments to 50% on my three best campaigns by ROAS

> Lower bids by 20% on keywords with an ACoS above 40% over the last 30 days
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-retail-ads`, re-authenticate and sign in again.
- **A retailer shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my Amazon Ads account" for a setup link.
- **TACoS is missing:** TACoS needs the sales account for the same marketplace (Amazon Seller Central, Amazon Vendor Central or Walmart Marketplace) connected next to the ad account.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by platform. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to the Windsor.ai MCP server named in this plugin's `.mcp.json`, which reads data from, and makes approved changes on, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
