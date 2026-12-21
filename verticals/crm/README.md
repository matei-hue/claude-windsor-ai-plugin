# Windsor.ai for CRM

Report on and update your CRM from Claude through [Windsor.ai](https://windsor.ai): HubSpot, Salesforce, Pipedrive, GoHighLevel, Zoho CRM and ActiveCampaign. The plugin connects only your CRM accounts, so its skills, commands and agent stay on sales and pipeline work.

For ads, analytics, e-commerce and the other 350+ Windsor.ai sources, use the main [Windsor.ai plugin](https://github.com/windsor-ai/claude-windsor-ai-plugin). The main plugin also covers these CRMs, so install one or the other: with both, Claude sees two copies of the same tools.

## What This Plugin Does

- **Report:** new leads and leads by source, pipeline by stage with count and value, won and lost deals, a sales team leaderboard, leads without follow-up, recent appointments, duplicate contacts and a weekly CRM summary
- **Make changes:**
  - HubSpot: create contacts, companies, deals and tasks; update contacts and deals; create or update contacts in bulk by email; log notes; associate records; add contacts to lists or remove them
  - Salesforce: create, update and delete records of any object; update or upsert records in bulk; add campaign members; convert leads
  - Pipedrive: create people, deals and activities; update people; move deals between stages; add notes and labels
  - GoHighLevel: create and update contacts; add and remove tags; add contacts to workflows or remove them; add and delete contact notes; create draft invoices
  - Zoho CRM and ActiveCampaign are read-only

The current write actions per CRM are listed in the [Windsor.ai documentation](https://windsor.ai/documentation/mcp/write-actions/).

## Installation

In Claude Code:

```
/plugin marketplace add windsor-ai/claude-windsor-crm-plugin
/plugin install windsor-crm@windsor-crm
```

Or from the command line:

```bash
claude plugin marketplace add https://github.com/windsor-ai/claude-windsor-crm-plugin
claude plugin install windsor-crm@windsor-crm
```

## Setup

After installing, run `/mcp`, select `windsor-crm` and sign in with your Windsor.ai account. Sign-up happens in the same browser flow. Then ask Claude to "get started" or run `/pipeline-report`.

## Slash Commands

| Command | Description |
|---------|-------------|
| `/pipeline-report` | Open deals by stage, value and owner, deals won and lost, and overdue deals |
| `/new-leads` | New leads of the last 7 days with source, owner and stage, and the ones with no follow-up |
| `/weekly-crm-summary` | The last 7 days against the 7 days before: contacts, deals, won revenue, pipeline |
| `/duplicate-contacts` | Contacts sharing an email or phone number, and contacts with no email |

## Skills

Claude loads these automatically when a request matches, or you can call them by name.

| Skill | Use it for |
|-------|------------|
| `/crm-get-started` | Sign in, connect or reconnect a CRM, first report |
| `/crm-insights` | Reports, rankings, comparisons and trends across CRMs |
| `/crm-manage` | Confirmed changes in HubSpot, Salesforce, Pipedrive and GoHighLevel |
| `/hubspot`, `/salesforce`, `/pipedrive`, `/gohighlevel` | CRM-specific fields and write actions |

## Agent

- **CRM Analyst** handles multi-step work: why the pipeline shrank, which lead sources turn into won deals, sales team rankings, lost deal reviews, or the same review for every client or sub-account. It proposes record changes; you confirm them in the main conversation. Read-only: it cannot call write tools.

## Supported CRMs

HubSpot · Salesforce · Pipedrive · GoHighLevel · Zoho CRM · ActiveCampaign

## Examples

```
> Show my open deals by stage, and the ones that did not move in 30 days

> Which lead sources turned into the most won deals in the last 90 days?

> Rank my sales reps by deals won and revenue this month

> Find the leads of the last 14 days that nobody followed up on

> Move the Acme deal in Pipedrive to Negotiation

> Convert these three Salesforce leads and create an opportunity for each
```

## Troubleshooting

- **Sign-in fails or tools stop responding:** run `/mcp`, select `windsor-crm`, re-authenticate and sign in again.
- **A CRM shows no accounts:** connect it in Windsor.ai at [onboard.windsor.ai](https://onboard.windsor.ai), or ask Claude to "connect my HubSpot account" for a setup link.
- **A change is refused because write actions are off:** turn them on at [onboard.windsor.ai/app/settings/account](https://onboard.windsor.ai/app/settings/account).
- **A field is rejected:** field names differ by CRM. Ask Claude to check them with `get_fields`.
- **Anything else:** email [support@windsor.ai](mailto:support@windsor.ai).

## Privacy

The plugin contains no hooks and no local code. Claude sends requests to Windsor.ai's CRM MCP server at `mcp.windsor.ai/crm/`, which reads data from, and makes approved changes in, the CRM accounts you have connected in Windsor.ai. Windsor.ai processes these requests under its [Privacy Statement](https://windsor.ai/privacy-statement/).

Windsor.ai is an independent product and is not affiliated with or endorsed by the platforms it connects to.

## Links

- [Windsor.ai](https://windsor.ai)
- [Windsor.ai for CRM connector in the Claude directory](https://claude.ai/directory/windsor-ai-for-crm)
- [Write actions documentation](https://windsor.ai/documentation/mcp/write-actions/)
- [Terms of Service](https://windsor.ai/terms-of-service/)

## License

MIT
