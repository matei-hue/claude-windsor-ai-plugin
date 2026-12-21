# Windsor.ai for Finance

Report on payments, subscriptions and accounting from Claude through [Windsor.ai](https://windsor.ai): Stripe, QuickBooks, PayPal, Xero, Chargebee and Braintree. The plugin connects only these sources, so its skills, commands and agent stay on finance work.

For ads, analytics, CRM, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also covers these sources, so install one or the other: with both, Claude sees two copies of the same tools.

## What This Plugin Does

- **Report:** gross and net revenue, refunds, fees and payouts; MRR with new, expansion, contraction and churned MRR; active subscriptions; unpaid and overdue invoices by age; income and expenses by category
- **Make changes:**
  - Stripe: create customers, and start recurring subscriptions for existing customers
  - QuickBooks Online: create transactions and accounts, import up to 30 transactions at once, update transactions, change an expense's category, void invoices, payments, sales receipts and bill payments, delete transactions
  - PayPal, Xero, Chargebee and Braintree are read-only

The current write actions per tool are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-finance-plugin
/plugin install windsor-finance@windsor-finance
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-finance-plugin
claude plugin install windsor-finance@windsor-finance
```

## Setup

After installing, run `/mcp`, select `windsor-finance` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/revenue-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/revenue-report` | Weekly gross revenue, refunds and net revenue against the previous period |
| `/mrr-report` | MRR by month with new, expansion, contraction and churned MRR |
| `/overdue-invoices` | Unpaid and overdue invoices by customer and age |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/finance-get-started` | Sign in, connect a payment or accounting tool, first report |
| `/finance-insights` | Reports, rankings, comparisons and trends across finance sources |
| `/finance-manage` | Confirmed changes in Stripe and QuickBooks |
| `/stripe`, `/quickbooks` | Tool-specific fields and write actions |

## Agent

- **Finance Analyst** handles multi-step work: reconciling payouts with accounting, explaining a change in revenue or MRR, reviewing refunds and fees, finding duplicate or miscategorized transactions, or the same review for every entity or client. Read-only: it cannot call write tools.

## Supported Tools

Stripe · QuickBooks Online · PayPal · Xero · Chargebee · Braintree

## Examples

```
> What was our net revenue by week this quarter, after refunds and fees?

> Show MRR, new MRR and churned MRR for the last six months

> Which invoices are more than 30 days overdue?

> Find duplicate expenses in QuickBooks this month

> Move these three expenses to the Software category

> Create a Stripe subscription of 500 per month for Acme
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-finance`, re-authenticate and sign in again.
- **A tool shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my Stripe account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by tool. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's finance MCP server at `mcp.windsor.ai/finance/`, which reads data from, and makes approved changes in, the accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Windsor.ai for Finance connector in the Claude directory](https://claude.ai/directory/windsor-ai-for-finance)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
