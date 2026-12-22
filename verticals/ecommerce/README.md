# Windsor.ai for E-commerce

Report on and update your shopping feeds, marketplaces and stores from Claude through [Windsor.ai](https://windsor.ai): Google Merchant Center, Amazon Seller Central, Shopify, WooCommerce, Klaviyo and BigCommerce. The plugin connects only these sources, so its skills, commands and agent stay on e-commerce work.

For ads, analytics, CRM, finance and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also covers these sources, so install one or the other: with both, Claude sees two copies of the same tools.

## What This Plugin Does

- **Report:** store sales and orders over time and how two periods compare, average order value, top products, products running low on stock, Amazon sales by ASIN and listings to improve, Google Merchant Center product issues and Shopping product performance, new and returning customers, Klaviyo revenue
- **Make changes:**
  - Shopify: update products and inventory, fulfill orders, create, end and delete discounts, create manual collections and add or remove their products, add or remove tags on orders, customers, products and draft orders
  - Amazon Seller Central: update an existing listing's title, description, bullet points, price, Amazon Business price, quantity discounts and images
  - WooCommerce: update products and order status, add order notes, create coupons
  - Klaviyo: create flows and change a flow's status
  - Google Merchant Center: add, update and delete products, create API data sources
  - BigCommerce is read-only

The current write actions per platform are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-ecommerce-plugin
/plugin install windsor-ecommerce@windsor-ecommerce
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-ecommerce-plugin
claude plugin install windsor-ecommerce@windsor-ecommerce
```

## Setup

After installing, run `/mcp`, select `windsor-ecommerce` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/store-sales`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/store-sales` | Orders, revenue and average order value over time, with the best-selling products |
| `/compare-store-periods` | This period against the previous one for every connected store |
| `/low-stock` | Products running low on stock, with days of stock left |
| `/merchant-center-issues` | Merchant Center products with errors or disapprovals, grouped by issue |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/ecommerce-get-started` | Sign in, connect or reconnect a store, first report |
| `/ecommerce-insights` | Reports, rankings, comparisons and trends across stores |
| `/ecommerce-manage` | Confirmed changes in stores, listings, flows and feeds |
| `/shopify`, `/amazon-seller-central`, `/woocommerce`, `/klaviyo`, `/google-merchant-center` | Platform-specific fields and write actions |

## Agent

- **E-commerce Analyst** handles multi-step work: why sales dropped, which products and channels drive revenue, stock and feed health, or the same review for every store or brand. It proposes changes; you confirm them in the main conversation. Read-only: it cannot call write tools.

## Supported Platforms

Google Merchant Center · Amazon Seller Central · Shopify · WooCommerce · Klaviyo · BigCommerce

## Examples

```
> How did my Shopify store do this month against last month?

> Which products will run out of stock in the next two weeks?

> Which Merchant Center products are disapproved, and why?

> Show Amazon sales by ASIN for the last 30 days

> Rewrite the bullet points of my best-selling Amazon listing

> Mark order 1042 as fulfilled with tracking number 1Z999 and don't email the customer
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-ecommerce`, re-authenticate and sign in again.
- **A store shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my Shopify store" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by platform. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's e-commerce MCP server at `mcp.windsor.ai/ecommerce/`, which reads data from, and makes approved changes in, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Windsor.ai for E-commerce connector in the Claude directory](https://claude.ai/directory/windsor-ai-for-e-commerce)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
