---
name: overdue-invoices
description: Unpaid and overdue invoices from QuickBooks or Xero, by customer and age
---

# /overdue-invoices

1. Call `get_connectors` and pick QuickBooks or Xero. Ask if both are connected.
2. Read invoice fields with `get_fields` (number, customer, date, due date, total, balance, status) and call `get_data` for invoices with an open balance.
3. Group by age past the due date: not yet due, 1-30, 31-60, 61-90, over 90 days. Show the count and balance per group, and the ten largest overdue invoices with customer, number, due date and balance.
4. State the currency per group and never add across currencies.

This command is read-only. To void an invoice, hand off to the finance-manage skill.
