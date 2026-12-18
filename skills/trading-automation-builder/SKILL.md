---
name: "trading-automation-builder"
description: "Use when building trading automation for a client: TradingView alert webhooks, n8n or Python bots, MT4/MT5 Expert Advisors, broker or exchange API integrations, and signal or alert delivery."
---

# Trading automation builder (Bett Automation)

Bett builds the plumbing that carries out a client's own trading rules. Bett does not design strategies for profit, promise returns, or give investment advice. The client owns the strategy and the trading decisions.

## Step 1: Clarify the job

Get (or list as questions for the client):
- **What triggers a trade or alert?** TradingView alert, indicator in MT5, price level, schedule, news.
- **Where does it go?** Alert only (Telegram, WhatsApp, email, Discord) or live orders.
- **Platform:** MT4/MT5 (MQL4/MQL5), cTrader, a broker REST API (e.g. OANDA), crypto exchange API (e.g. Binance, Bybit), Interactive Brokers.
- **Order details:** instrument, direction, size rule, stop loss, take profit, trailing rules, max open trades.
- **Account:** demo or live. Always build and test on demo first.

## Step 2: Choose the build

- **Alert relay (most common gig):** TradingView alert → n8n Webhook → validate → format → Telegram/WhatsApp. Fast, low-risk, good first gig.
- **Webhook → broker orders:** TradingView or custom signal → n8n or a small Python service → broker/exchange API.
- **MT4/MT5 Expert Advisor:** strategy logic written in MQL4/MQL5, runs inside MetaTrader on the client's VPS.
- **Python bot:** for custom data, multiple instruments or exchanges, using the broker's official SDK or ccxt for crypto.

## Safety rules for any build that places orders

These are non-negotiable and go in every quote, spec and handover:

1. **Demo first.** Run on a demo or testnet account until the client signs off in writing.
2. **Secret check on webhooks.** The alert payload carries a shared secret; reject any request without it. TradingView webhook URLs are not private.
3. **Idempotency.** Each signal has a unique ID; never place the same order twice if a webhook repeats.
4. **Hard limits in code:** max position size, max open trades, max daily loss, allowed instruments, trading hours. Reject anything outside them.
5. **Kill switch.** One clear way for the client to stop all trading (a flag in a sheet/database, a Telegram command, or an n8n toggle).
6. **Always attach stop losses** if the client's rules use them; never send market orders without checking the response.
7. **Credentials:** API keys stored in the platform's credential store or environment variables, never in code, alerts or chat. Ask clients for trade-only API keys with withdrawals disabled.
8. **Logging:** every signal received, every order sent, every broker response and every rejection, with timestamps.
9. **Alerts on failure:** rejected orders, API errors, disconnections and kill-switch use go to the client immediately.
10. **Handle broker reality:** spreads, slippage, requotes, minimum lot sizes, market closed, rate limits.

## MQL4/MQL5 standards

- Inputs for every adjustable value (lot size, SL, TP, magic number, risk %, trading hours).
- Unique magic number per EA; only manage its own trades.
- Check `OrderSend` / `CTrade` results and log errors with codes.
- Handle new-bar logic properly to avoid multiple entries per bar.
- Comment the code; deliver the source `.mq4`/`.mq5`, not only the compiled file, unless the contract says otherwise.
- Test in the Strategy Tester with realistic spreads before demo.

## Red flags in trading gigs

Flag these when they show up in a job post or client message:
- "Guaranteed profit", "no-loss bot", "95% win rate" claims, or asking Bett to make such claims.
- Asking Bett to trade the client's account manually, hold client funds, or manage other people's money.
- Asking to copy or crack someone else's paid indicator or EA.
- Building signal-selling or investment schemes that take money from the public. Note that offering investment or forex services to the public may need a licence from the Capital Markets Authority in Kenya or the regulator where the client operates; tell the client to check, without giving legal advice.
- Payment only "from profits".

## Deliverables

- The workflow JSON, Python project or MQL source
- A config section listing every limit and its value
- A test record: demo trades with signal, order, response and result
- A client README: how to start, stop (kill switch), change limits, read logs
- A short risk note: automation carries out the client's rules; it doesn't make them profitable, and losses are possible

Apply n8n-zapier-build-standards and client-handover-pack skills if available.