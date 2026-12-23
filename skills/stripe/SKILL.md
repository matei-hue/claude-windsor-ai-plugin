---
name: stripe
description: Analyze Stripe payments and subscriptions through Windsor.ai, and create customers and subscriptions. Use when the user asks about Stripe charges, revenue, refunds, disputes, fees, payouts, balance, invoices, products, subscriptions, MRR or churn, or wants to create a customer or start a recurring subscription for an existing customer. Do not use for PayPal, Braintree or Chargebee.
---

# Stripe via Windsor.ai

Stripe data and write actions are on the `stripe` connector.

## Reading
- Call `get_connectors` for the connected account, then `get_fields` for field ids. Never guess field ids.
- Fields come in tables: transaction (balance transactions; `reporting_category` tells charges, refunds, payouts and others apart, with amount, fee and net), balance, invoice, payout, refund, subscription, subscription_item and product. Keep one table per call. There is no customers or disputes table: disputes and dispute reversals are transaction rows (`reporting_category` dispute and dispute_reversal, with amount, fee and net), without the dispute reason or status.
- Amounts may be in the minor unit (cents) depending on the field; check the field description in `get_fields` and convert before showing. Zero-decimal currencies such as JPY and KRW have no minor unit, so their amounts are whole units. UGX is the exception: Stripe sends and takes UGX with two decimal digits, so divide by 100 (500 is UGX 5). Keep currencies separate.
- Say whether revenue is gross or net of fees and refunds.

## Write actions
Call `list_actions` for `stripe` and build params from the returned schema. Today it offers:
- `create_customer`: create a customer from at least an email or a name; returns the customer id
- `create_subscription`: start a recurring subscription for an existing customer, billing a fixed amount every `interval_count` intervals (day, week, month or year). `product` bills against an existing product; otherwise `product_name` names a new one (default "Subscription"). The amount is in the currency's minor unit: 5000 means 50.00 USD or EUR. For zero-decimal currencies, such as JPY, KRW and VND, the amount is the whole amount: JPY 5,000 is 5000, not 500000. Check https://docs.stripe.com/currencies#zero-decimal for the currency.

## Rules
- Read first: check whether the customer already exists before creating one. Ask for the customer's email or Stripe customer id; there is no customer name field to match on. Read with a date range from the account's first activity to today (without one, `get_data` reads only the last 3 days), and look for the email in `transaction__email` and the customer id in `customer_id` (transaction table), `invoice__customer` or `subscription__customer`. If none matches, say that the customer may still exist in Stripe without any of these records, and offer the Stripe dashboard to check before creating one.
- Create a customer with an email when a subscription will use send_invoice, because Stripe emails the invoice to that address. Without an email the customer cannot receive it.
- A subscription bills the customer at once and then each interval. `collection_method` defaults to send_invoice, which emails the customer an invoice; `days_until_due` defaults to 0 (due on receipt). charge_automatically charges the customer's saved payment method instead. It only works for a customer who already has a saved payment method in Stripe; a customer created with `create_customer` has none, so use send_invoice for them.
- In the confirmation, name the customer and its email, the product (existing product id or the new product name), `collection_method`, `days_until_due`, the amount (the user's amount and the value sent), currency, `interval` and `interval_count` (for example every 3 months), and for charge_automatically that the customer needs a saved payment method. Say that the first bill goes out immediately, and wait for an explicit yes.
- There is no cancel or refund action here; say so and offer the Stripe dashboard.

## Hand-offs
- Reports across finance sources -> /finance-insights
- Other confirmed changes -> /finance-manage
- Connecting an account -> /windsor-connect
