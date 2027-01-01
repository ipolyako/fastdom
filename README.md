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

**Beta 20270101-173306-9d37eb6d** — January 1, 2027.

New in this build:

- **Chart days are trading days.** 3D, 5D and every other chart span in days now counts days on which the market traded. Before, it counted calendar days, so a 3D chart on a Monday or after a holiday showed fewer days of trading than its name says.
- **Flatten says when its order is still filling.** A large closing order can fill in parts. FastDOM used to report FLATTEN INCOMPLETE in the middle of it. It now shows how many shares are left, and then that the order has filled. FLATTEN INCOMPLETE appears only when the position really stays open. How Flatten closes a position has not changed, and you can press it again at any time.
- **No Bracket in the order ticket.** The Type list is down to Market, Limit, StopMarket, StopLimit and MarketableLimit. For an entry with a stop and targets, use Risk Buy or Risk Sell; they work as before.

From the second build of December 31:

- **Flatten pressed while another order fills.** When an order of the same symbol filled in the moment Flatten was working, for example the closing order of Reverse, the same shares could be sold twice, and the account ended on the other side. Flatten now reads the position again before it closes. If your build is older than this, install the new one, whichever broker you use.
- **Risk Sell while you are long, Risk Buy while you are short.** Outside regular hours the new stop could be set on the old position and close it at once. FastDOM now waits until the new order has filled. And when one order turns a position around, which futures at NinjaTrader allow, the stop and targets of the old position are cancelled; before, they stayed and could add to the new one.
- **Alpaca: your orders go first.** Alpaca takes 200 requests a minute for each account. After many orders within a minute, the closing order of a virtual stop or the second half of Reverse could be refused. FastDOM now keeps room for orders and lets its own readings wait.
- **Alpaca: trade through the night.** Alpaca trades stocks from Sunday 20:00 to Friday 20:00 New York time. Flatten, Reverse, Take 1, the market and percentage buttons and V-Stop now work in all these hours on an Alpaca account. Schwab is unchanged.
- **Alpaca: options.** Single options and spreads can be sent, changed and closed on an Alpaca account when its data feed is Schwab, because an order needs live option prices. Spreads need options level 3 at Alpaca.
- **Performance and Learn with every broker.** They stayed empty for Alpaca and NinjaTrader accounts. FastDOM now keeps the fills of these accounts too, from this build on.
- **A smaller position gives up the farthest target first,** at every broker. Before, only Schwab accounts worked this way and elsewhere every target became smaller.
- **A stop placed by hand beside your targets** is linked with them at Alpaca and NinjaTrader too, as at Schwab, so the position is not closed twice.
- **Learn suggests a film.** When your trades of the day show a habit that one of our Trading Therapy cartoons is about, the AI review ends with that film and a Watch button.
- **A virtual stop that cannot act says so.** It needs a live price with a bid and an ask. When only delayed or incomplete prices arrive, you now see VIRTUAL STOP CANNOT ACT.

From the first build of December 31:

- **Alpaca: a closing order or stop refused right after a cancel is sent again.** Alpaca needs a moment to release the shares of a cancelled order. Flatten could be refused in that moment and leave the position open without its stop, and a stop and target that were being changed to a new size could be missing afterwards. FastDOM now sends the refused order again for up to a second, and it checks a second time when a cancel was not confirmed. If a stop is still missing, it says so.
- **Trade Copier follows your changes.** A stop or target you drag or cancel after Risk Buy, x Cancel and Cancel All in the Orders window, and V-Stop now reach every follower. When a follower has no matching exit, or Stop BE is refused, COPY FAIL says so. Positions an account already held when copying was turned on no longer raise the alarm.
- **A second Risk Buy or Risk Sell is no longer refused for its price.** Schwab does not take a buy at exactly the price of your own waiting sale. When the price of an added entry met one of your targets, the order was refused. It now goes one cent beside it. If a broker refuses an added entry, you see the reason at once, and your stop and targets stay as they were.
- **ORB DESK rates the opening again.** For stocks that trade overnight the opening volume was missing or wrong, and fresh stocks were refused as delayed. After the first 15 minutes the plan says that the entry window is over.
- **Smaller repairs.** Choosing an archive database checks the file before it is saved. The last message of one broker no longer stays on the screen after you change to another. A spread on prices that cannot be used for an order says why it is refused.

From the fourth build of December 30:

- **How long an order lasts: Day or GTC.** The TIF list of the order ticket has two entries now, and it also sets the limits you place with a click on the ladder or on a chart. **Day**, where the list stands whenever FastDOM starts, is good for all of the present day; **GTC** stays until it fills or you cancel it. With either, a limit on a stock also trades before the open and after the close; the Ext box is gone. Before, a limit clicked in regular hours was cancelled at the close.
- **Stops and targets stay overnight.** On a stock, a stop you click and the stop and targets of Risk Buy, Risk Sell and Secure are always GTC. Before, they ended with the regular session. A stop at the broker still triggers in regular hours only.
- **V-Stop on every chart, for the other hours.** Double-click the chart at a price and press V-Stop, right after Take 1: FastDOM watches that price before the open and after the close and closes the position when it is reached. Press it again to switch it off. In regular hours it leaves the work to stop orders at the broker that cover the position. It works only while FastDOM is running and does not survive a restart.
- **"Virtual stop" is the one name** for a stop that FastDOM watches itself; messages used to call it synthetic stop. When it is done, it says whether the position is closed or still open without protection.
- **Watch shows your position** and FastDOM's own stop on each tile.
- **Order ticket.** It never changes the side by itself, and it warns when a stop is on the wrong side of the market. After a replay, a change of broker or a new price source it no longer keeps the old price.
- **Chart VWAP starts over with the trading day:** at 20:00 New York time for a stock, 18:00 for a future.
- **Options Trader and the option chain** open on the first expiration that is still open, also in the evening of an expiration day.
- **Reset of the hot buttons keeps their keyboard shortcuts.** Resetting only the buttons took Ctrl+F from Flatten.
- **Smaller repairs.** The calendar mark beside News has a picture for each state. The book indicators of a chart measure around the middle of the order book, so they are right outside regular hours. Alert texts show cents in full. The pin in Watch shows its pin.

From the third build of December 30:

- **25% under Size.** The row of percent buttons under Size on the main window is now 10, 15, 25, 30, 50 and 100%. A button sets Size from that share of your position; it sends no order.
- **The working sign stands after the page name.** While a window is searching or waiting for the AI, the words with the three moving dots now stand right after the name of the page, in the same place in every window: Desk, Partner, Watchlists, Options Trader, Financials, News, Learn, Performance, SpotGamma, the option chain and the Economic Calendar.
- **Economic Calendar: Clear beside Ask.** Clear removes the questions and answers, so the next question starts a new conversation. The two ready-made question buttons are gone.

From the second build of December 30:

- **Economic Calendar.** More > Economic Calendar lists the US economic events of the week: jobs, inflation, Federal Reserve decisions and minutes, oil inventories, Treasury auctions, holidays, each with its time on your PC, its importance, the forecast and the result once it is published. Every chart has a small **!** beside News: grey when nothing important is left today, amber for an event of moderate importance, red for a very important one, blinking in its last half hour. With your own AI set up, ASK under the list answers questions such as which events matter and how to trade around their times. The calendar is read from Finviz's public page; no account is needed.
- **Alpaca: stops and targets follow a changed position.** After Risk Buy with target-and-stop pairs, a partial sale or an added entry could end in "PROTECTION INCOMPLETE" and the sale was refused, because Alpaca does not let a pair change its size. FastDOM now cancels the pair and places it again at the new size.
- **Alpaca: Reverse works.** Alpaca takes no order that goes through flat, so Reverse cancelled the exits and the order was refused. Now the position is closed first and the other side is sent when the close has filled.
- **Stop BE does nothing under water.** In Simulation, at Alpaca and at NinjaTrader, Stop BE on a position under water could move the stops to the wrong side of the market, where they filled at once. Now it changes nothing and says why, at every broker.
- **Order ticket.** Right after a start the ticket could send an order without a symbol; an order without a symbol is now refused everywhere. A Limit order sent after a stop order no longer carries the old stop price.
- **Simulation on Yahoo prices fills before the open and after the close.** Orders and virtual stops waited because Yahoo's price looked hours old outside the regular session.
- **BookMap zooms to cents for a stock.** The price range follows the price step: a stock opens at 60 cents and zooms in to 8; futures are unchanged. L2 Heat stands around the best bid and ask of the book, also outside regular hours. In Time & Sales, Min also filters the trades already listed, and the window comes back after a restart like the other order flow windows.
- **Clearer answers.** A stop dragged to a price where it would trigger at once says so. A chart in seconds on Yahoo says to choose 1 minute or longer or another data feed. Options Trader, the option chain and SpotGamma say when the data feed in use has no option chains. The Trade Copier says when a row is the master itself or when the broker refused a follower's keys. The dates under the small charts in Watch and the ORB column of the Desk can be read whole.

From the first build of December 30:

- **L2 Heat with several symbols.** A tab added with + Symbol could freeze the L2 Heat window, because it kept adding price rows without end. Now a tab adds ten rows when you scroll to its top or bottom edge, up to 400. A new tab opens with the market in the middle and uses the price step of its own symbol, also for futures.
- **Time & Sales: the newest trade on top.** Trades that arrived together were listed in the wrong order.
- **L2 Heat: price and distance on one line** in every row.

From the third build of December 29:

- **The fee of each fill in the order history.** Every row of ORDER HISTORY on the main window has a FEE column with what the broker charged for that fill. The rows of today add up to FEES TODAY.
- **Fees for NinjaTrader trades.** NinjaTrader gets your fills without a fee, so the FastDOM bridge now measures what your account was charged for one contract and shows it on every NinjaTrader fill and in FEES TODAY, on live and demo accounts. The first trade of a product after NinjaTrader starts is measured about two seconds after its fill. This needs the NinjaTrader bridge of that build: see below.
- **Room for long option names.** The order history shows the whole name of an option beside the new column.

From the second build of December 29:

- **Learn tells a slow day from overtrading.** ANALYZE WITH AI now compares SPY, QQQ and the stocks you traded with the same hours of the days before: the gap, how far they moved, how many shares changed hands. It also counts how fast you opened your trades and how many were open at once. On a slow day with many trades it says so. The same figures stand under the grade of the day.
- **Commission and fees beside your results.** Performance, Learn, Account Details and the order history show what Schwab charged for your trades. The results themselves stay before fees. Alpaca gives FastDOM no list of fills, so nothing is shown for it.
- **Stop BE and Secure wait for a live price.** While the only price is a delayed one they change nothing and say why, because a stop cannot be checked against a price that is minutes old.

From the first build of December 29:

- **The help chat shows bold words.** Words the answer marks as important stood between two stars. Now they are shown in bold, and Copy answer copies the text without the stars.
- **Manual: Flatten is copied.** The chapter about the Trade Copier now says plainly that Flatten, Take 1 and the percentage buttons are copied to every follower, without the multiplier.

From the fifth build of December 28:

- **Learn works in a replay.** Learn showed the result of a replayed day but none of its trades, so the AI had nothing to grade. Now it opens on the day of the replay, lists your trades and can grade them.
- **Ask for help in your own words.** "I want to copy my trades to my other accounts" now leads to the chapter about the Trade Copier. With your own AI, the help also reads the part of a long chapter that fits the question.
- **Percentage buttons after a change of the PC clock.** If the clock of your PC had been set back, a button such as Sell 50% could work with an old position. Now the age of the position no longer depends on the PC clock.

From the fourth build of December 28:

- **Trade Copier: the multiplier counts for every entry.** Buttons that take their size from Amount or Risk, such as Risk Buy and Buy MKT, sent the same dollars to every follower, whatever its multiplier was. Now a follower at x3 gets three times the shares of the master, and so about three times the risk. If you set a multiplier in an older build, look at it once before you trade.
- **Trade Copier says when a follower did not follow.** A refused entry, stop or target of a follower shows as COPY FAIL with the reason.
- **All your Alpaca accounts are connected at once.** Changing the account needs no new sign-in, and the Trade Copier works between Alpaca accounts. Paper and live accounts never copy each other.

From the third build of December 28:

- **Opening-range labels can be read.** With ORB 15/30/60 on, the labels in the chart were written on top of each other when the ranges had the same high. Now each label has its own row.
- **Squawk without the "AI" mark.** Squawk reads your chart out loud by fixed rules, with the voice of Windows. It never used an AI, so its button no longer says so.

From the second build of December 28:

- **An emptied box counts as empty.** When you cleared Amount, Risk, Size or Qty, a button could still use the number that had stood there. Now an empty Amount means the Size box is used, an empty Risk sends nothing, and an empty Size or Qty is no quantity. If you use an older build, type a new number instead of leaving a box empty.
- **Hot buttons show their own text color.** The letters on the panel were always light grey, whatever Text color was set. When the AI makes a button in a light color such as gold, its letters turn black.
- **A clearer button list.** The editor says in words what a percentage button does.

From the first build of December 28:

- **Movers keeps its list.** With Finviz Elite connected, the stocks could disappear and come back every few seconds.
- **Options Trader: every candidate stays readable** beside a long AI note.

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
