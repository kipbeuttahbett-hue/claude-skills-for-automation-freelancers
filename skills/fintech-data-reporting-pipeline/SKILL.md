---
name: "fintech-data-reporting-pipeline"
description: "Use when building fintech data automation for a client: market or FX rate feeds, trade journals, P&L and portfolio reports, M-Pesa or bank reconciliation, and transaction alerts."
---

# Fintech data + reporting pipelines (Bett Automation)

Build automations that collect financial data, keep it accurate and turn it into reports. Common gigs: daily FX or price feeds, automatic trade journals, P&L reports for traders, payment reconciliation for SMEs and SACCOs, and transaction alerts.

## Money-data rules (apply to every build)

1. **Never use floating point for money in code.** Use Decimal (Python) or integer cents; round only for display, with a stated rounding rule.
2. **Store currency with every amount** (KES, USD, EUR). Never mix currencies in one total without a dated conversion rate.
3. **Record the FX rate, its source and its timestamp** whenever converting.
4. **Timezones:** store timestamps in UTC; display in the client's timezone (EAT for Kenya). Note that forex days roll over at 17:00 New York time.
5. **Unique IDs:** dedupe on transaction ID, trade ticket or M-Pesa receipt number.
6. **Never overwrite history.** Corrections are new rows that reference the original.
7. **Reconcile, don't assume:** totals must match the source (bank statement, broker statement, M-Pesa statement). Flag differences; never force them to match.
8. **Access:** read-only API keys where possible; credentials only in the platform's credential store.
9. **Personal data:** treat phone numbers, names and account numbers as personal data under Kenya's Data Protection Act; collect only what's needed and restrict access.

## Patterns

**Market / FX data feed**
Schedule → fetch from the client's chosen API (broker API, exchange API, a rates provider, Central Bank of Kenya rates if published in a usable form) → validate (no zeros, no stale timestamps, within a sane % of the last value) → store → alert on failure or on stale data. Respect the provider's rate limits and licence terms.

**Automatic trade journal**
Broker or MT5 trade history (API, EA export or statement file) → normalise (ticket, instrument, side, size, open/close time and price, commission, swap, P&L) → dedupe → sheet or database → tags for strategy and notes.

**P&L and performance report**
From the journal: daily/weekly/monthly P&L, win rate, average win/loss, profit factor, max drawdown, P&L by instrument and by strategy, equity curve. Deliver as a Sheet, dashboard or scheduled PDF/email. Label it as a report of past performance.

**Payment reconciliation (M-Pesa, bank, card)**
Payments in (M-Pesa callbacks or statements, bank exports) + expected payments (invoices, member contributions, fees) → match by reference, amount and date → three lists: matched, unmatched payments, unpaid invoices → report and alerts. Common for SACCOs, schools and SMEs.

**Transaction alerts**
New transaction → rules (amount over X, unknown payer, duplicate payment, failed payment) → alert to the right person with the details and a link to the record.

## Testing

Test with: normal data, a duplicate transaction, a missing or zero amount, a different currency, a refund or reversal, a timestamp near midnight and month-end. Show that totals reconcile against the source.

## Deliverables

Workflow JSON or code, the data schema (fields, types, unique key), a reconciliation or test record, and a client guide on reading the reports and what to do with flagged items. Apply n8n-zapier-build-standards and client-handover-pack if available. Use the dataviz skill for charts.

## Boundaries

The reports describe what happened. Don't tell clients what to buy, sell or invest in, and don't present tax figures as tax advice; suggest a qualified accountant or adviser for those decisions.