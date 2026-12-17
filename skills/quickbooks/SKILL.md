---
name: quickbooks
description: Analyze and update QuickBooks Online through Windsor.ai. Use when the user asks about QuickBooks income, expenses, profit and loss, invoices, bills, payments, accounts or vendors, or wants to create a transaction or account, update one, import several expenses, change an expense's category, void an invoice or payment, or delete a duplicate transaction. Do not use for Xero.
---

# QuickBooks Online via Windsor.ai

QuickBooks data and write actions are on the `quickbooks` connector.

## Reading
- Call `get_connectors` for the connected company, then `get_fields` for field ids. Never guess field ids, account ids or vendor ids; read them with `get_data`.
- Report in the company's home currency unless the user asks otherwise, and say whether figures are on an accrual or cash basis where the fields show it.

## Write actions
Call `list_actions` for `quickbooks` and build params from the returned schema. Today it offers:
- `create_object`: create one transaction (Purchase, Deposit, Transfer, Bill, SalesReceipt, JournalEntry, Invoice, Payment, BillPayment) or one account
- `import_transactions`: create up to 30 transactions in one request; some can fail while the others are created
- `update_object`: change fields of an existing transaction or account. A given `Line` replaces all lines, so send every line to keep.
- `recategorize_expense`: change the expense account of the category lines of a Purchase or Bill
- `void_transaction`: void an Invoice, Payment, SalesReceipt or BillPayment; it stays in the books with zero amounts and cannot be undone
- `delete_transaction`: delete a transaction; QuickBooks cannot restore it

## Rules
- Resolve each transaction with a `get_data` read and name it by type, number, date and amount in the confirmation.
- Show the old and new values, and wait for an explicit yes before `execute_action`. For an import, list every item and get one yes for the exact list.
- Say before a void or delete that QuickBooks cannot undo it.
- After an import, report which items were created and which failed.

## Hand-offs
- Reports across finance sources -> /finance-insights
- Other confirmed changes -> /finance-manage
- Connecting a company -> /windsor-connect
