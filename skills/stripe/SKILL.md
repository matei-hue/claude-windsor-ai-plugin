---
name: stripe
description: Analyze Stripe payments and subscriptions through Windsor.ai, and create customers and subscriptions. Use when the user asks about Stripe charges, revenue, refunds, fees, payouts, balance, invoices, products, subscriptions, MRR or churn, or wants to create a customer or start a recurring subscription for an existing customer. Do not use for PayPal, Braintree or Chargebee.
---

# Stripe via Windsor.ai

Stripe data and write actions are on the `stripe` connector.

## Reading
- Call `get_connectors` for the connected account, then `get_fields` for field ids. Never guess field ids.
- Fields come in tables: transaction (balance transactions; `reporting_category` tells charges, refunds, payouts and others apart, with amount, fee and net), balance, invoice, payout, refund, subscription, subscription_item and product. Keep one table per call. There is no customers or disputes table.
- Amounts may be in the minor unit (cents) depending on the field; check the field description in `get_fields` and convert before showing. Keep currencies separate.
- Say whether revenue is gross or net of fees and refunds.

## Write actions
Call `list_actions` for `stripe` and build params from the returned schema. Today it offers:
- `create_customer`: create a customer from at least an email or a name; returns the customer id
- `create_subscription`: start a recurring subscription for an existing customer, billing a fixed amount each interval. The amount is in the currency's minor unit (5000 means 50.00).

## Rules
- Read first: check whether the customer already exists before creating one. Look for the email or customer id in `transaction__email` and `customer_id` (transaction table), `invoice__customer` or `subscription__customer`; if none matches, say that the customer may still exist in Stripe without any of these records.
- A subscription bills the customer at once and then each interval. `collection_method` defaults to send_invoice, which emails the customer an invoice; `days_until_due` defaults to 0 (due on receipt). charge_automatically charges the customer's saved payment method instead. It only works for a customer who already has a saved payment method in Stripe; a customer created with `create_customer` has none, so use send_invoice for them.
- In the confirmation, name the customer, `collection_method`, `days_until_due`, the amount (the user's amount and the minor-unit value sent), currency and interval, say that the first bill goes out immediately, and wait for an explicit yes.
- There is no cancel or refund action here; say so and offer the Stripe dashboard.

## Hand-offs
- Reports across finance sources -> /finance-insights
- Other confirmed changes -> /finance-manage
- Connecting an account -> /windsor-connect
