---
name: quickbooks
description: Analyze and update QuickBooks Online through Windsor.ai. Use when the user asks about QuickBooks income, expenses, profit and loss, invoices, bills, payments, accounts or vendors, or wants to create a transaction or account, update one, deactivate an account, import several expenses, change an expense's category, void an invoice or payment, or delete a duplicate transaction. Do not use for Xero.
---

# QuickBooks Online via Windsor.ai

QuickBooks data and write actions are on the `quickbooks` connector.

## Reading
- Call `get_connectors` for the connected company, then `get_fields` for field ids. Never guess field ids, account ids or vendor ids; read them with `get_data`.
- Report in the company's home currency unless the user asks otherwise, and say whether figures are on an accrual or cash basis where the fields show it.

## Write actions
Call `list_actions` for `quickbooks` and build params from the returned schema. Today it offers:
- `create_object`: create one transaction (Purchase, Deposit, Transfer, Bill, SalesReceipt, JournalEntry, Invoice, Payment, BillPayment) or one account. It is recorded directly, without the bank feed's For Review list and bank rules.
- `import_transactions`: create up to 30 transactions in one request; some can fail while the others are created. Created ids are in `data.created`, errors in `data.failed`, and items QuickBooks gave no answer for in `data.unknown`.
- `update_object`: change fields of an existing transaction or account. A given `Line` replaces all lines, so send every line to keep. Accounts cannot be deleted; deactivate one with `{"Active": false}`.
- `recategorize_expense`: change the expense account of the category lines of a Purchase or Bill
- `void_transaction`: void an Invoice, Payment, SalesReceipt or BillPayment; it stays in the books with zero amounts and cannot be undone. Voiding a Payment or BillPayment reopens the invoices or bills it paid, and a deposited Payment or SalesReceipt can be voided only after the deposit is deleted. An expense or check (Purchase) cannot be voided here; QuickBooks reports success and leaves it unchanged, so use `delete_transaction` for those.
- `delete_transaction`: delete a transaction; QuickBooks cannot restore it. Deleting a Payment or BillPayment reopens the invoices or bills it paid. QuickBooks refuses to delete an Invoice or Bill with linked payments until the payments are deleted, and a Payment or SalesReceipt in a deposit until it is removed from the deposit.

## Rules
- Resolve each transaction with a `get_data` read over a date range that includes its date (without one, `get_data` reads only the last 3 days), and name it by type, number, date and amount in the confirmation.
- Show the old and new values, and wait for an explicit yes before `execute_action`. For an import, list every item and get one yes for the exact list.
- Say before a void or delete that QuickBooks cannot undo it, and name any invoices or bills it reopens.
- In a US company with online payments, QuickBooks can email a new Invoice to the customer at once (when it sends imported invoices automatically, the customer has an email address and the invoice allows card or ACH payment). Say so in the confirmation. For an invoice the customer should not get, such as a historical one, set `AllowOnlineCreditCardPayment` and `AllowOnlineACHPayment` to false, and say which you chose in the confirmation.
- Transactions created here skip the bank feed's For Review list and bank rules, so they can duplicate bank-feed entries. Check for an existing copy with `get_data` first.
- After an import, report which items were created and which failed. Resend only the fixed failed items. Ask the user to check any `data.unknown` items in QuickBooks before sending them again, because `get_data` can show a copy that is hours old.

## Hand-offs
- Reports across finance sources -> /finance-insights
- Other confirmed changes -> /finance-manage
- Connecting a company -> /windsor-connect
