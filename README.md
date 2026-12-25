# FastDOM

FastDOM is a free Windows trading application I’m building for **Schwab, NinjaTrader, and Alpaca**. It combines chart and Depth of Market (DOM) order entry, risk-based sizing, and optional Codex or Claude tools. It’s currently in beta, and I’m looking for feedback on usability and reliability.

The AI tools can help review a trade idea or available market data. **Manage** is different: when explicitly enabled for an existing position, it can propose protection changes through the app’s validation and execution controls.

[Beta download](https://fastdom.decoglobal.us/download) · [Getting started](docs/getting-started.md) · [User manual](docs/manual.md) · [Known limitations](docs/known-limitations.md) · [Training videos](https://fastdom.decoglobal.us/training)

## Features

| Capability | Description |
| --- | --- |
| **Discuss trade ideas with AI** | Use Trading Partner to question a long/short thesis, consider invalidation, compare alternatives, and discuss managing an existing position. Use Market Desk for broader research and watch planning. |
| **Active AI trade management** | Explicitly enable Manage on an open position to review current evidence and propose supported protection adjustments. Accepted actions pass through order validation, risk checks, and broker verification. |
| **Chart and DOM order entry** | Enter and manage orders from the chart or DOM, with configurable hot buttons and keyboard shortcuts for frequent actions. |
| **Trade by dollar risk** | Set a risk budget and stop reference; Risk Buy/Sell calculates quantity from the entry-to-stop distance and relevant instrument value. |
| **Trade a specific amount** | Configure dollar-amount hot buttons to calculate an order size from your intended trade value, or use fixed quantities and size presets. |
| **Automatic session handling** | Risk/Secure equity workflows adapt supported regular/extended-hours handling; virtual stops provide app-managed OCO-style protection when needed. |
| **Protection that follows position changes** | With reconciliation enabled, existing stops and targets resize from broker-confirmed additions and reductions. |
| **Order-flow context** | Explore footprint and liquidity heatmap views when your feed supplies compatible depth and execution data. |
| **Workspace configuration** | Configure buttons, shortcuts, indicators, and layouts; review orders and positions alongside the chart. |

**Dollar risk and trade amount are different:** a $100 risk budget describes intended loss to the stop; a $5,000 trade amount describes intended position value. Actual fills, rounding, instrument multipliers, fees, gaps, and slippage affect the result. Neither is a guaranteed maximum loss or exact fill value.

AI discussions in Partner and Desk are advisory. **Manage is execution-capable**, requires an existing position and explicit activation, and disengages when flat. Execution speed depends on the broker, network, and market; no latency or fill-quality guarantee is claimed.

[AI, sizing, and execution documentation](docs/ai-and-execution.md)

## Other tools

- **Watch:** compare up to 24 symbols in a tiled chart wall.
- **Market Pulse:** align volatility, resting-book imbalance, and executed-trade delta across time.
- **Trade Copier:** deliberately enable supported action replication to follower accounts, with per-account sizing multipliers and execution status. Followers can receive real orders and can fill differently.
- **Options Hedging Map:** inspect estimated option-chain positioning and related chart levels, with coverage and model assumptions visible.
- **Margin monitor:** explore maintenance headroom and adverse-move sizing scenarios as planning estimates.
- **Performance and Learn:** review execution-based results, then discuss available trade evidence with AI.

## Workflow comparison

The [workflow comparison with thinkorswim and DAS](docs/platform-comparison.md) describes differences and links to sources. It does not claim measured speed or fill-quality advantages.

## Screenshots

### Footprint

![FastDOM footprint chart showing bid and ask volume at price](assets/footprint.png)

### Liquidity heatmap

![FastDOM liquidity heatmap and market-depth display for a futures instrument](assets/bookmap.png)

Screenshots illustrate the interface and historical market data. They are not performance claims; appearance and available features can vary by build and feed.

## Connections and requirements

| Connection | What you supply |
| --- | --- |
| Simulation | No broker account needed to explore the simulated workflow |
| Schwab | Your approved trading and market-data developer applications and browser authorization |
| NinjaTrader | NinjaTrader 8, the supplied FastDOM bridge, an active account/feed, and appropriate data entitlements |
| Alpaca | Your own account API credentials and the appropriate paper/live configuration; [setup guide](docs/alpaca.md) |

The installer is for **Windows x64** and includes the .NET runtime. Default SQLite storage does not require Python, Java, or a Derby server. Market-depth and executed-flow tools depend on the upstream data available to your account. Broker/data charges may apply; no broker endorsement is implied.

Chart AI features use your selected provider: your own installed, signed-in Codex CLI or Claude Code CLI. Hosted Ask FastDOM support chat does not require either local CLI. Offline Help requires neither AI access nor an internet connection.

## Installation

1. Download the installer from the [official download page](https://fastdom.decoglobal.us/download).
2. Compare its SHA-256 with the checksum on that page.
3. Install, then launch **FastDOM Beta** from the Start menu.
4. Start in **Simulation**. Fresh installs have live trading disabled.
5. Open **More > Help** before configuring your own broker connection.

This early Beta is **unsigned**. Windows may display an unknown-publisher warning or prevent installation under your security policy. Review the [known limitations](docs/known-limitations.md) before using it.

## Current release

**Beta 20261225-141834-a2ce35b9** — December 25, 2026.

New in this build:

- **Flatten comes first.** A hot button that is still at work when you press Flatten sends nothing more, and one pressed before Flatten's closing order has gone out is not sent; both say so. This covers Risk Buy/Sell, Reverse, Take 1, Secure and the percentage buttons. Clicks on the price ladder and the order ticket are not held back. A trade you open after that keeps its stop and targets; before, the clean-up after a Flatten could cancel them.
- **Closing outside regular hours.** For a stock, Flatten, Reverse and a virtual stop now close with a limit that goes past the quote by its spread plus the Flatten limit offset, instead of a fixed number of cents. Reverse and virtual stops go at least 10 cents past it. The quote is the newest one when the order goes out, after the working orders are cancelled. The offset is now 5 cents; an installation that still had 2 is changed once, and you can set your own in Configuration > General.
- **Risk Buy and Risk Sell that fill late.** If the entry of a new position has not filled within a few seconds, FastDOM now places its stop and targets when it does fill. Before, the position was left without them. FastDOM has to stay open for this.
- **Stops and targets that follow the position.** After adds, partial closes and partial fills, the exits are resized correctly in more of the situations that occur in fast trading. A limit order you placed by hand keeps its size. At Schwab each exit is cancelled and placed again at the new size; that now takes two to three seconds instead of about five, and until the new one is accepted those shares have no exit. A broker read that fails is repeated before a button gives up, and if shares are left without a stop, the message says how many. Several protection warnings that appeared with nothing wrong no longer do.
- **Moving orders.** If you drag a stop or target, or press Stop BE or Take 1, while that order is still being sent or resized, FastDOM waits up to five seconds for the broker and then makes the change. Before, the change was skipped or refused. A target that fills while you move it is reported as filled. If the broker cancels a stop because the market crossed its new price during the move, FastDOM places the previous stop again.
- **Virtual stops.** Once a virtual stop is reached, FastDOM holds back other orders for that symbol while the stop closes the position; only Flatten and Reverse go ahead of it. If the stop's closing limit has not filled after four seconds, FastDOM warns you that nothing else protects the position.
- **Manage.** The optional AI position management could not adjust stop and target pairs at Schwab and miscounted them in Simulation; both are fixed. One review changes the stops and then the targets, and it never moves a stop farther from the market. Shares you add while Manage is on get the position's stop and targets within a few seconds.
- **Schwab sign-in.** With Remember sign-in ticked, Login now saves your username and password as well, so the next sign-in can be automatic. Until now only Try automatic sign-in saved them, so if you have always used Login, enter them once more. A button that fails because the sign-in has expired now says so.
- **Charts.** A chart keeps your zoom when you change its symbol or timeframe. Configuration > General > Chart zoom on symbol switch can return it to the latest 120 candles each time instead. Today's candle on a daily chart no longer shrinks to a single trade after a symbol change, and More > Watch can be closed and opened again in the same session.
- **Margin.** MRGN, beside Broker BP in the top bar, shows what the account borrows now. It was shown for Schwab only; it now appears for every broker that reports a cash balance or margin loan, and in Simulation.
- **Smaller changes.** A quote marked DELAYED no longer sets the price or size of a hot-button order at a broker. Futures months that have stopped trading are no longer offered. In a replay, Risk Buy and Risk Sell wait for the entry to fill before they place the exits. Rows in the watchlist and in ACCOUNT POSITIONS are highlighted under the pointer, and the activity log writes each change of an order once.

See the [changelog](CHANGELOG.md), [official download](https://fastdom.decoglobal.us/download), [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/), and [disclaimer](https://fastdom.decoglobal.us/disclaimer).

## Feedback and support

Use **Issues** for reproducible bugs and feature requests, and **Discussions**, when enabled, for setup questions and general feedback. Include your Beta build ID, Windows version, steps to reproduce, and the visible error.

**Never post account numbers, balances, positions, credentials, tokens, databases, activation files, or unredacted screenshots.** For private support, contact [support@decoglobal.us](mailto:support@decoglobal.us). See [SUPPORT.md](SUPPORT.md).

## AI access

FastDOM’s Codex-powered trading tools can use your existing eligible ChatGPT plan through Codex CLI. Sign in with your own account—no separate OpenAI API key is required when using subscription access. This uses your included Codex allowance instead of separate usage-based API billing.

You control when to request analysis, which supported model to select, and whether to enable active position management. Trading tools remain available without AI. Requests consume your plan allowance; model access and usage limits apply. API-key authentication, if chosen, is billed separately. Hosted Ask FastDOM support chat is a separate service. Local CLI execution still sends AI requests to the provider.

See [official Codex authentication documentation](https://learn.chatgpt.com/docs/auth). Claude Code is also selectable in Configuration; it requires your own working, signed-in Claude Code CLI.


### Set up Codex or Claude Code

Choose **Configuration > General > AI PROVIDER**, install the selected CLI, and sign in under the same Windows user. Codex uses `codex login`; Claude Code uses `claude auth login`. Existing CLI sign-in is reused. Validate installation, then explicitly retry the AI action. FastDOM does not install the CLI or sign you in automatically.

[Download Codex desktop](https://chatgpt.com/download/) · [Codex CLI instructions](https://developers.openai.com/codex/cli/) · [Claude Code instructions](https://code.claude.com/docs/en/setup) · [Full provider guide](docs/ai-providers.md)

## Availability and licensing

FastDOM is free. There is currently no paid version or FastDOM subscription. This repository contains documentation and release information; the application source is not published under an open-source license. Beta access may be restricted or discontinued. FastDOM does not promise trading returns.

Copyright 2026 DECO GLOBAL SERVICES, INC. All rights reserved.
