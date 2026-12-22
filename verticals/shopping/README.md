# Windsor.ai for Shopping Feeds

Find and fix product feed and Shopping ads problems from Claude through [Windsor.ai](https://windsor.ai). The plugin connects Google Merchant Center, Google Ads, Meta Ads, Microsoft Ads (Bing Ads), Google Analytics 4, Google Search Console, Shopify and WooCommerce on one server, and its skills, commands and agent cover feed work: disapprovals and product issues, spend and ROAS per product, and fixes to products and Shopping campaigns.

For other stores and marketplaces, use the [Windsor.ai for E-commerce plugin](https://github.com/windsor-ai/claude-windsor-ecommerce-plugin). For other ad platforms and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). Those plugins also serve some of the same connectors, so with more than one installed, Claude sees two sets of tools for the same accounts.

> This repository is generated from the main plugin repository by `scripts/build_vertical.py` there. Fix shared skills and commands in the main repository and rebuild; edit only the files under `verticals/shopping/` there for anything specific to this plugin.

## What This Plugin Does

- **Check feed health:** active, disapproved, pending and expiring products in Google Merchant Center by destination (Shopping ads, free listings) and country; each issue with its severity, the attribute it concerns, the products affected and Google's fix
- **Report per product:** spend, clicks, conversions, conversion value and ROAS per product in Google Ads Shopping and Performance Max campaigns, Microsoft Ads Shopping campaigns and Meta Ads catalog ads; free listing clicks and conversions from Merchant Center
- **Find wasted product spend:** products that spend without converting, or at more than twice their account's cost per conversion, checked against price benchmarks and stock in the feed
- **Follow the traffic:** sessions, purchases and revenue by landing page and channel from Google Analytics 4, and organic clicks by page and query from Google Search Console
- **Make changes:**
  - Google Merchant Center: update product attributes (title, description, link, images, price, sale price, availability, condition, brand, GTIN, MPN, Google product category, product type, custom labels), pause a product in ads or everywhere, add or delete products, create API data sources
  - Google Ads: include or exclude products and set bids in Standard Shopping product groups; add or remove negative keywords; set budgets and target ROAS; pause or enable campaigns, ad groups and Performance Max asset groups
  - Microsoft Ads: add or remove negative keywords; set campaign budgets; pause or enable campaigns and ad groups
  - Meta Ads: set campaign and ad set budgets; pause or enable campaigns, ad sets and ads
  - Shopify and WooCommerce: update products
  - The platform skills also cover the other write actions these platforms have on this server, such as creating Google Ads and Meta Ads campaigns, audiences, and Shopify orders, stock and discounts

Every change runs only after you approve it. Changes that can raise spend, such as budgets, bids, target ROAS, product group changes and enabling a campaign, can come back from Windsor.ai as a preview that you approve before anything runs. A Merchant Center change shows in Merchant Center after a few minutes. The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## What the Server's Tools Can Do

Most tools of the `windsor-shopping` server only read. These tools change, send or delete something in your name. The plugin's skills tell Claude to ask you before it runs one:

- `execute_action` **creates, changes and deletes** what `list_actions` offers on the platforms listed above: products, product groups, campaigns, ad groups, ad sets, ads, keywords, negative keywords, budgets, bids, audiences and customer lists, and Shopify and WooCommerce products, orders, stock, discounts and coupons. Some changes cannot be restored as they were, such as a deleted Merchant Center product, a removed product group, or a deleted Meta Ads campaign, ad set or ad.
- `upload_files` **sends** files you pick to a platform, for actions that need them, such as Google Ads image assets.
- `contact_windsor` **sends** a message from you to Windsor.ai support.
- `create_destination_task` creates a scheduled export that **writes** data to a destination you connected in Windsor.ai, such as a spreadsheet or a data warehouse, and can **overwrite** rows already there.
- `create_custom_field` creates a custom field in your Windsor.ai account.
- `deselect_accounts` **removes** accounts from the accounts Windsor.ai reads for you, which changes what this plugin can access until you choose them again.

No tool makes a payment to Windsor.ai or changes who can sign in to your accounts. Google Analytics 4 has no write actions here, and the Google Search Console actions (`inspect_url`, `list_sitemaps`) only read.

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-shopping-plugin
/plugin install windsor-shopping@windsor-shopping
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-shopping-plugin
claude plugin install windsor-shopping@windsor-shopping
```

## Setup

After installing, run `/mcp`, select `windsor-shopping` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/feed-issues`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/feed-issues` | Merchant Center products that are disapproved, demoted or pending, grouped by issue, with the fix for each |
| `/product-performance` | Spend, clicks, conversion value and ROAS per product for the last 30 days across Google Ads, Microsoft Ads and Meta Ads, with free listing clicks |
| `/wasted-product-spend` | Products that spend without converting, with fixes that run after you approve them |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/shopping-get-started` | Sign in, connect or reconnect accounts, first feed check |
| `/shopping-insights` | Feed health, product performance, landing pages and organic clicks |
| `/shopping-manage` | Confirmed changes to products, product groups and campaigns |
| `/google-merchant-center`, `/google-ads`, `/facebook-ads`, `/microsoft-ads`, `/google-analytics-4`, `/google-search-console`, `/shopify`, `/woocommerce` | Platform-specific fields, actions and units |

## Agent

- **Shopping Analyst** handles multi-step work: feed audits, why Shopping revenue dropped, which products waste spend, free listings against paid clicks, weekly product reviews. It proposes changes; you confirm them in the main conversation. It cannot call write tools.

## Supported Platforms

Google Merchant Center · Google Ads · Meta Ads (Facebook and Instagram) · Microsoft Ads (Bing Ads) · Google Analytics 4 (read-only) · Google Search Console (read-only) · Shopify · WooCommerce

## Examples

```
> Which Merchant Center products are disapproved, and why?

> Fix the missing GTINs on the products I approve, using the values from this list

> Which products spent the most in Shopping and Performance Max last month without a sale?

> Exclude these five products from the Standard Shopping ad group "All products"

> Compare free listing clicks with Shopping ad clicks per product for the last 30 days

> Which landing pages get Shopping traffic but no purchases?
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-shopping`, re-authenticate and sign in again.
- **A platform shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my Merchant Center account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A Merchant Center change does not show:** Merchant Center needs a few minutes. A product from a file feed or an app is changed through a supplemental API data source, which Claude offers to create.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's shopping MCP server at `mcp.windsor.ai/shopping/`, which reads data from, and makes approved changes on, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
