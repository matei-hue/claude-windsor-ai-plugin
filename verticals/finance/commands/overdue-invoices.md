---
name: overdue-invoices
description: Unpaid and overdue invoices from QuickBooks or Xero, by customer and age
---

# /overdue-invoices

1. Call `get_connectors` and pick QuickBooks or Xero. Ask if both are connected.
2. Read invoice fields with `get_fields`: QuickBooks `invoices__id`, `invoices__docnumber`, `invoices__customerref`, `invoices__txndate`, `invoices__duedate`, `invoices__totalamt`, `invoices__balance` and `invoices__currencyref`; Xero `invoices__invoicenumber`, `invoices__contact`, `invoices__date`, `invoices__duedate`, `invoices__total`, `invoices__amountdue`, `invoices__currencycode`, `invoices__status` and `invoices__type` (keep ACCREC, the sales invoices). Add `account_id` and `account_name` when several companies are connected.
3. Call `get_data` with a date range from the company's first invoice to today, for example `date_from` five years back or further. Without a date range `get_data` reads only the last 3 days, and older unpaid invoices would be missing. Keep the invoices with a balance or amount due above zero. If the oldest open invoice is at the start of the range, read again with an earlier `date_from`.
4. Group by company, currency and age past the due date: not yet due, 1-30, 31-60, 61-90, over 90 days. A 100 USD and a 50 EUR invoice in the same age group are two rows. Show the count and balance per row, and the ten largest overdue invoices with customer, number, due date, balance and currency. Never add across currencies.

This command is read-only. To void an invoice, hand off to the finance-manage skill.
