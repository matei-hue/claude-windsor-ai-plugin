---
name: finance-manage
description: Make confirmed changes in Stripe and QuickBooks Online through Windsor.ai - create Stripe customers and subscriptions; create, import, update, recategorize, void and delete QuickBooks transactions, and create, update and deactivate QuickBooks accounts. PayPal, Xero, Chargebee and Braintree are read-only. Use when the user wants to create, record, import, recategorize, void, deactivate or delete something in a finance tool. Always read first, confirm the exact change, then execute. Do not use for reporting only.
---

# Manage finance records

Make confirmed changes through Windsor.ai. Write actions exist on Stripe (`stripe`) and QuickBooks Online (`quickbooks`). PayPal (`paypal_transaction`), Xero (`xero`), Chargebee (`chargebee`) and Braintree (`braintree`) are read-only. The exact set is whatever `list_actions` returns; never assume an action exists. The stripe and quickbooks skills list each tool's actions.

## Non-negotiable contract
- Every write follows read, propose, confirm, execute. Never call `execute_action` without an explicit yes to the specific change.
- Do not improvise a write with a different tool. If `list_actions` has no matching action, say so and offer the dashboard link from `get_windsor_login_url`.
- One change per confirmation. For a batch, list every item and get one explicit approval for the exact list.

## Workflow
1. Call `get_connectors` to find the account; ask if several match.
2. Resolve the target with a `get_data` read so the change points at an id, not a name. Use a date range that reaches the record's date; without one `get_data` reads only the last 3 days. If several records match, list them and ask which one.
3. Call `list_actions` for the connector and build the params from the returned JSON schema.
4. Show the record, its id, the amounts with currency, and the old and new values, and ask for confirmation.
5. After an explicit yes, call `execute_action` once and report the result.

## Rules that prevent wrong writes
- Show money in the user's terms and in the unit sent: Stripe takes the minor unit (5000 = 50.00 USD), except for zero-decimal currencies such as JPY, where 5000 = JPY 5,000. UGX is the exception: Stripe takes UGX with two decimal digits, so UGX 5 is sent as 500.
- A Stripe subscription bills the customer at once and then every interval. By default (`collection_method` send_invoice) Stripe emails an invoice due on receipt (`days_until_due` 0); charge_automatically charges the saved payment method, so it only works for a customer who already has one (a customer created here has none). send_invoice needs a customer with an email address. Name the customer and email, the product, `collection_method`, `days_until_due`, amount, `interval` and `interval_count` in the confirmation and say the first bill goes out immediately.
- A QuickBooks void or delete cannot be undone. Say so in the confirmation. Voiding or deleting a Payment or BillPayment reopens the invoices or bills it paid. QuickBooks refuses to delete an Invoice or Bill with linked payments, or a deposited Payment or SalesReceipt, until those links are removed. QuickBooks accounts are not deleted: deactivate one with `update_object` and `{"Active": false}`.
- In a US QuickBooks company with online payments, a new Invoice from `create_object` or `import_transactions` can be emailed to the customer at once. For an invoice the customer should not get, such as a historical one, set `AllowOnlineCreditCardPayment` and `AllowOnlineACHPayment` to false, and say which applies in the confirmation.
- QuickBooks transactions created here are recorded directly, without the bank feed's For Review list and bank rules, so check for an existing copy first to avoid a duplicate.
- Never create a transaction or subscription with placeholder amounts, accounts or customers.
- If `execute_action` reports that write actions are not enabled for the account, send the user to https://onboard.windsor.ai/app/settings/account to turn them on, then retry after they confirm.
- If it reports a missing permission, hand off to /windsor-connect to reconnect the account.

## Hand-offs
- Reporting, rankings, comparisons, trends -> /finance-insights
- Connecting or reconnecting an account -> /windsor-connect

## Answer with evidence
State what changed, in which tool and record, and the values before and after. Never claim a change succeeded without the `execute_action` result.
