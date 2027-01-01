# Release notes

## Beta 20270101-173306-9d37eb6d — published January 1, 2027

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The Trade Copier was tried with three Alpaca paper accounts, not with live accounts, not between Schwab or NinjaTrader accounts and not with options: try it on paper or with a small size first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The Alpaca repairs of December 30 (pairs that follow the position, Reverse, Stop BE) were tried on an Alpaca paper account, not on a live one, and Stop BE at NinjaTrader on a demo account. The Alpaca repairs of December 31 were checked with automated tests and on Alpaca paper accounts, where the refusals they answer did not come up again. The repairs of Flatten, Risk Sell against a long position and the exits of a turned position were checked with automated tests and on paper accounts after hours, not at Schwab and not with futures at NinjaTrader. The night hours at Alpaca were checked with automated tests only; no order has filled there at night yet. Options at Alpaca were tried on a paper account, not on a live one. The new Flatten message was checked with automated tests, not yet with a real order that fills in parts, and the chart spans with automated tests and with Yahoo data, not yet with NinjaTrader data. The added entry beside a target was checked with automated tests, not yet at Schwab, and ORB DESK with saved market days, not yet over a live opening. The order durations were checked with automated tests, at Schwab with a few real orders over one evening, and on an Alpaca paper account; a GTC sell limit at Alpaca over the end of the evening session has not been tried. V-Stop was tried in Simulation, in a replay and on an Alpaca paper account after hours, not yet with a real position. The Economic Calendar was checked with automated tests and with the real calendar of one week; it depends on a public page that can change, and the window then keeps the last calendar it read. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `180bd68dc5394cb7a74b6d2fb7eea20765796a845601ab7e7163815d8099eec1`

## Beta 20261231-190649-aa178885 — published December 31, 2026

New in this build:

- **Flatten pressed while another order fills.** When an order of the same symbol filled in the moment Flatten was working, for example the closing order of Reverse, the same shares could be sold twice, and the account ended on the other side. Flatten now reads the position again before it closes. Install this build, whichever broker you use.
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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The Trade Copier was tried with three Alpaca paper accounts, not with live accounts, not between Schwab or NinjaTrader accounts and not with options: try it on paper or with a small size first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The Alpaca repairs of December 30 (pairs that follow the position, Reverse, Stop BE) were tried on an Alpaca paper account, not on a live one, and Stop BE at NinjaTrader on a demo account. The Alpaca repairs of December 31 were checked with automated tests and on Alpaca paper accounts, where the refusals they answer did not come up again. The repairs of Flatten, Risk Sell against a long position and the exits of a turned position were checked with automated tests and on paper accounts after hours, not at Schwab and not with futures at NinjaTrader. The night hours at Alpaca were checked with automated tests only; no order has filled there at night yet. Options at Alpaca were tried on a paper account, not on a live one. The added entry beside a target was checked with automated tests, not yet at Schwab, and ORB DESK with saved market days, not yet over a live opening. The order durations were checked with automated tests, at Schwab with a few real orders over one evening, and on an Alpaca paper account; a GTC sell limit at Alpaca over the end of the evening session has not been tried. V-Stop was tried in Simulation, in a replay and on an Alpaca paper account after hours, not yet with a real position. The Economic Calendar was checked with automated tests and with the real calendar of one week; it depends on a public page that can change, and the window then keeps the last calendar it read. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `c2a6251b8f649415332ad406e08f906e0d22ac97fb8382c6bf07e992a77f1f85`

## Beta 20261231-114336-30c75a7c — published December 31, 2026

New in this build:

- **Alpaca: a closing order or stop refused right after a cancel is sent again.** Alpaca needs a moment to release the shares of a cancelled order. Flatten could be refused in that moment and leave the position open without its stop, and a stop and target that were being changed to a new size could be missing afterwards. FastDOM now sends the refused order again for up to a second, and it checks a second time when a cancel was not confirmed. If a stop is still missing, it says so. If you trade at Alpaca, install this build.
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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The Trade Copier was tried with three Alpaca paper accounts, not with live accounts, not between Schwab or NinjaTrader accounts and not with options: try it on paper or with a small size first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The Alpaca repairs of December 30 (pairs that follow the position, Reverse, Stop BE) were tried on an Alpaca paper account, not on a live one, and Stop BE at NinjaTrader on a demo account. The Alpaca repairs of December 31 were checked with automated tests and on Alpaca paper accounts, where the refusals they answer did not come up again. The added entry beside a target was checked with automated tests, not yet at Schwab, and ORB DESK with saved market days, not yet over a live opening. The order durations were checked with automated tests, at Schwab with a few real orders over one evening, and on an Alpaca paper account; a GTC sell limit at Alpaca over the end of the evening session has not been tried. V-Stop was tried in Simulation and in a replay, not yet with a real position. The Economic Calendar was checked with automated tests and with the real calendar of one week; it depends on a public page that can change, and the window then keeps the last calendar it read. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `f65a78dc53a6d1570228d086954beb7fe4cbce2417dcbb8a378a53268654c414`

## Beta 20261230-232600-75254ac1 — published December 30, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The Alpaca repairs of December 30 (pairs that follow the position, Reverse, Stop BE) were tried on an Alpaca paper account, not on a live one, and Stop BE at NinjaTrader on a demo account. The order durations were checked with automated tests, at Schwab with a few real orders over one evening, and on an Alpaca paper account; a GTC sell limit at Alpaca over the end of the evening session has not been tried. V-Stop was tried in Simulation and in a replay, not yet with a real position. The Economic Calendar was checked with automated tests and with the real calendar of one week; it depends on a public page that can change, and the window then keeps the last calendar it read. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `9f1def9fee71771c85d0cb56e693fdeb358d0bdb53aedd772340a0efc431a4c0`

## Beta 20261230-151437-7ab2ebe8 — published December 30, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The Alpaca repairs of December 30 (pairs that follow the position, Reverse, Stop BE) were tried on an Alpaca paper account, not on a live one, and Stop BE at NinjaTrader on a demo account. The Economic Calendar was checked with automated tests and with the real calendar of one week; it depends on a public page that can change, and the window then keeps the last calendar it read. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `18badde9d155a407a3d77a279ce7bd2b4551c8e89a1b796e6639e1b5d6eb7a1a`

## Beta 20261230-130150-75faccf1 — published December 30, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The Alpaca repairs of December 30 (pairs that follow the position, Reverse, Stop BE) were tried on an Alpaca paper account, not on a live one, and Stop BE at NinjaTrader on a demo account. The Economic Calendar was checked with automated tests and with the real calendar of one week; it depends on a public page that can change, and the window then keeps the last calendar it read. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `1dc03664cc0aa2f99cbf750aa8de4820bac8f35a5cb8c07c40aa80e63fbbdb2c`

## Beta 20261230-000157-acebc9a4 — published December 30, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The L2 Heat repairs were checked with automated tests, with recorded futures data and with a live stock book outside regular hours, not yet over a regular session. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `0edc5fa73d1a72416dab46b1a8dee4f9ea1d164d78c8c65e6d31d5a31073ee78`

## Beta 20261229-204026-e49bce70 — published December 29, 2026

New in this build:

- **The fee of each fill in the order history.** Every row of ORDER HISTORY on the main window has a FEE column with what the broker charged for that fill. The rows of today add up to FEES TODAY.
- **Fees for NinjaTrader trades.** NinjaTrader gets your fills without a fee, so the FastDOM bridge now measures what your account was charged for one contract and shows it on every NinjaTrader fill and in FEES TODAY, on live and demo accounts. The first trade of a product after NinjaTrader starts is measured about two seconds after its fill. This needs the new NinjaTrader bridge of this build: see below.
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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The NinjaTrader fee was measured for one product (the Micro E-mini S&P 500) on one live and one demo account and matched what the account was charged; other products and a session of many fast trades have not been tried, so compare it with your statement. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `58dce1261f4728661f96c5de97e21a6936ef452a0ab6fa1918989db187f7b605`

## Beta 20261229-141443-7044cd26 — published December 29, 2026

New in this build:

- **Learn tells a slow day from overtrading.** ANALYZE WITH AI now compares SPY, QQQ and the stocks you traded with the same hours of the days before: the gap, how far they moved, how many shares changed hands. It also counts how fast you opened your trades and how many were open at once. On a slow day with many trades it says so. The same figures stand under the grade of the day.
- **Commission and fees beside your results.** Performance, Learn, Account Details and the order history show what Schwab charged for your trades. The results themselves stay before fees. Alpaca and NinjaTrader give FastDOM no list of fills, so nothing is shown for them.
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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The slow-day check of Learn was tried with one real trading day in a practice account, not yet with the price history of every broker, and the fees not yet compared with a Schwab statement. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `b9a5de073e582c510d43d52149935d58945571ac0700b4d72afed185beee4699`

## Beta 20261229-011807-9c792c44 — published December 29, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `b391c92f21b05640f56ee5da91dd0c8d04922ba519f06b667f1afe51f37e0155`

## Beta 20261228-235115-47f5e19b — published December 28, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `adddeb1470384530583f7ab0b0ad02c3d193ac8c9e26f715d3c5fc3a0c1f35ad`

## Beta 20261228-214946-91c735ad — published December 28, 2026

New in this build:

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The new Trade Copier sizes were checked with automated tests and simulated accounts, and several Alpaca accounts at once with automated tests only: try both with paper accounts first. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `a0bf0240d0928902558b49a19a92342b3169b6c341826ab615af53c5480bfdf8`

## Beta 20261228-173913-88a8a43b — published December 28, 2026

New in this build:

- **Opening-range labels can be read.** With ORB 15/30/60 on, the labels in the chart were written on top of each other when the ranges had the same high. Now each label has its own row.
- **Squawk without the "AI" mark.** Squawk reads your chart out loud by fixed rules, with the voice of Windows. It never used an AI, so its button no longer says so.

From the second build of December 28:

- **An emptied box counts as empty.** When you cleared Amount, Risk, Size or Qty, a button could still use the number that had stood there. Now an empty Amount means the Size box is used, an empty Risk sends nothing, and an empty Size or Qty is no quantity. If you use an older build, type a new number instead of leaving a box empty.
- **Hot buttons show their own text color.** The letters on the panel were always light grey, whatever Text color was set. When the AI makes a button in a light color such as gold, its letters turn black.
- **A clearer button list.** The editor says in words what a percentage button does.

From the first build of December 28:

- **Movers keeps its list.** With Finviz Elite connected, the stocks could disappear and come back every few seconds.
- **Options Trader: every candidate stays readable** beside a long AI note.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `29249b5a8bf08ae6d31c101c66a9dc8c7b4e1eda906624a037f25f7dc9c24d42`

## Beta 20261228-125451-8c8bdcd7 — published December 28, 2026

New in this build:

- **An emptied box counts as empty.** When you cleared Amount, Risk, Size or Qty, a button could still use the number that had stood there. Now an empty Amount means the Size box is used, an empty Risk sends nothing, and an empty Size or Qty is no quantity. If you use an older build, type a new number instead of leaving a box empty.
- **Hot buttons show their own text color.** The letters on the panel were always light grey, whatever Text color was set. When the AI makes a button in a light color such as gold, its letters turn black.
- **A clearer button list.** The editor says in words what a percentage button does.

From the first build of December 28:

- **Movers keeps its list.** With Finviz Elite connected, the stocks could disappear and come back every few seconds.
- **Options Trader: every candidate stays readable** beside a long AI note.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `3b1e98e60d53b808fdcb4b487892ccdf5385b98c040944df782a500ffb0f1daa`

## Beta 20261228-100514-a3abe5a9 — published December 28, 2026

New in this build:

- **Movers keeps its list.** With Finviz Elite connected, the stocks in Movers could disappear and come back every few seconds. The list now stays on the screen. When a refresh fails, Movers keeps today's stocks and says from what time the list is.
- **Options Trader: every candidate stays readable.** A long AI note could fill the whole list and cut off the figures. The note now stands under its trade, in up to two lines; point at it to read all of it. Put and Sell are shown as chosen when a scan, Find trades or a strategy chose them.
- **Day P/L after the last sale.** The line of a symbol you have just closed shows the final result at once.
- The titles of the options chain stand over their numbers, and the options map no longer cuts off figures.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The repair of the Movers list was checked with automated tests, not yet over a session with live Finviz Elite data. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `862000954b14258bc6bf14fd29c6da0a694da4aadb252d80b3b4076cb2869a40`

## Beta 20261227-210351-af111f10 — published December 27, 2026

New in this build:

- **Movers and Market Desk no longer wait in Simulation.** With Yahoo's prices, the usual ones of the practice account, both could wait up to three minutes for a scan of all U.S. stocks that Yahoo cannot answer in time. They now use Yahoo's own ranked lists right away. The source line in Movers says that these lists cover less than the whole market.

The build before it, of the same day, brought: Manage moves a stop that stands alone and no longer needs an order book; Learn knows the stops and targets of a trade; Market Desk looks up every stock of a question; a readable Day view in Performance.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. The change to Movers and Market Desk was checked on a Sunday evening, not yet in market hours. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `1af2b030b700859e6314ef6a7628259db029a1dc68a9f83cc641776d5cb8ca80`

## Beta 20261227-180026-2e3c58ed — published December 27, 2026

New in this build:

- **Manage moves a stop that stands alone.** After Risk Buy STP, which places a stop and no target, the AI control Manage now tightens that stop. Before, the stop stayed where the button had put it.
- **Manage with stocks that show no order book.** Manage judges the data by the quote and the finished candles. Before, it could refuse to move a stop only because order-book depth was missing. After a refused answer it now waits the regular minute before it asks the AI again, instead of ten seconds.
- **Learn knows your stops and targets.** While FastDOM runs, it notes the stop and target orders of each trade and how they moved, and Learn reads them together with the fills. Before, Learn saw the fills only and could tell you to use a stop when you had one. Trades from before this build have no such record; for those, Learn says nothing about stops.
- **Market Desk looks up every stock of a question.** Up to ten symbols of one question are looked up. Before, the sixth and later ones were dropped without a word.
- **Movers shows the company's name.** With the public screener as the source, the name no longer begins with the symbol.
- **Performance, Day view.** The list has room between its numbers, a chosen line stays dark, and the status line is no longer written over. Before, a profit could run into the number beside it.
- **Starting with a stored price alert.** FastDOM starts even when the price of a stored alert was already passed. Before, that start could end with an error box.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. Manage moving a stop that has no target beside it, and Learn reading stops and targets, were checked with automated tests and in simulated sessions with a real AI, not with live orders at a broker. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `07756d94ae2b7649cee2f8f383d529b953625272f50eca0d7b20698531cca8ca`

## Beta 20261227-115432-e39ad945 — published December 27, 2026

New in this build:

- **Moving a partly filled order at Schwab.** When you move an order that has already filled in part, FastDOM now counts its shares right at once. Before, the check of your stop and target could miscount them for a moment, and a PROTECTION UNVERIFIED warning could appear although every share had its stop.
- **Buys and sells in Alpaca trades.** Big Trades, the colors in Time & Sales and the order flow the AI reads now work with Alpaca prices: FastDOM compares each trade with the bid and ask of that moment. Before, Big Trades stayed empty with Alpaca. Trades stored by an older build carry no such mark.
- **Right-click menus.** The menus of the chart, the price ladder and BookMap are dark throughout, also their side menus. Before, the side menus opened in white and the chosen row was hard to read.
- **ATR Trailing Stop.** The line now ends where the side flips. Before, a slanted line ran across the chart from one stop to the next.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The Alpaca reconnection was checked with automated tests, not yet in a real outage, and the buy and sell marks not yet with live Alpaca trades. A partly filled order moved at Schwab was checked with simulated Schwab sessions, not at Schwab itself. The AI control Manage does not yet move a stop that has no target beside it, as Risk Buy STP places it: the stop stays where it is; Convert to AI trailing stop, in the right-click menu of the stop, moves it. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `75086d50b921721baaf9e14d5d7c8bd268a1c3b68cc6c12bc7af0739281f1ad4`

## Beta 20261226-151030-9f5bdb02 — published December 26, 2026

New in this build:

- **Practice accounts count right.** In Simulation and in a replay, a stop and its target are now one order, as at Schwab. Before, the chart and the price ladder showed twice the shares, for example -800 for 400, and a PROTECTION UNVERIFIED warning could appear although every share had its stop.
- **Replay.** When you move a replay forward (+1m, +5m or the slider), open charts go on from the new time. Before, they stood still until you moved back, and their buttons used the old price. Before the open and after the close, a virtual stop set in a replay now closes the position of the replay account; before, it was never reached. For real accounts, virtual stops work as before. At those hours a limit order clicked on the ladder now fills in a replay too, and a second order can no longer close a position that a virtual stop is already closing.
- **NinjaTrader and replays.** When a stop or target has filled in part and you sell or add shares, the stop and target now cover everything you still hold.
- **Orders window.** At Schwab, in Simulation and in a replay a stop and target pair shows both prices in its one row, for example 101.60 / STOP @99.00. At NinjaTrader both orders of a pair stay in the list when one of them changes.
- **Alpaca connection.** After an internet outage, a router restart or the PC waking up, FastDOM connects to Alpaca again by itself. It also connects when the internet comes only after FastDOM has started, and a chart opened meanwhile loads when prices are back.
- **Finding stocks with the AI.** A request with alternatives, such as "technology or energy", now works, also with Finviz Elite: FastDOM runs one Finviz screen for each, lists every stock once and keeps the order you asked for, or says when it cannot. If the AI's first query cannot be used, it is asked once more with the exact reason. When Finviz does not answer in time, the windows say so instead of seeming to keep loading.
- **Market Desk.** The ready-made questions are always answered by the Desk itself; before, some came back as a bare list of symbols. When the data source has no figure for SPY, QQQ or IWM, the Desk says n/a and no longer 0.00%; without a figure for QQQ it leaves out the comparison with it. The day's orders now go to your AI without your account number; earlier builds included it. On the screen, the Desk shows only its last three characters.
- **Options Trader with Alpaca prices.** Spreads are now examined and scored with Alpaca's free option prices; before, none could be. These prices are marked INDICATIVE ONLY, and spreads can still be sent only on a Schwab account. Find trades says "No result" when nothing could be examined, and "No trade" only when the spreads were examined and none is worth taking.
- **Options Trader.** Find trades reads the stock price again before it searches, however long the window has been open.
- **Learn.** Selling shares that you held overnight is no longer shown as a new short sale. The heading counts whole trades, exits and fills separately.
- **Which build you have.** The title bar and More > About show the release ID, the same as on the download page.
- **Windows.** Buttons that are switched off or under the pointer are readable in Configuration, Learn and Performance. Delete in Configuration > Order Management is no longer cut off. Trading Partner names the AI model that gave the answer.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. At a broker, look at your stop again after you add a limit order by hand beside a stop for all your shares: when closing orders together are larger than the position, the broker may cancel the older one. The changes of December 25 to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the closing price outside regular hours has not. The new Alpaca reconnection was checked with automated tests, not yet in a real outage. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `3a43422d07f34fe4c9f35676f74a08abe0c1287f3abeb63da266083a658a1a2e`

## Beta 20261225-141834-a2ce35b9 — published December 25, 2026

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

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. The changes to Flatten, stops and targets were checked with automated tests and simulated trading sessions; only some of them have been seen with live orders, and the new closing price outside regular hours has not. Check your working orders at your broker, above all in your first sessions with this build. The first automatic Schwab sign-in on a PC can ask for Schwab's identity check. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM, and one broker's prices used for another broker's orders have been checked with automated tests only. PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `fba9ae17de4aa37cbe8c9e0616f134e4735825b74c669cc9bf2e4e9fdb70151f`

## Beta 20261218-070328-62f86c8e — published December 18, 2026

New in this build:

- **Simulation practice account.** Simulation is now a practice account that needs no broker: orders fill against market prices, the account and its fills are kept from one session to the next, and Configuration > Brokers > Reset Simulation account starts it over. A new installation starts in Simulation on free Yahoo Finance prices, which are not continuous (the main price ladder's price changes about every twelve seconds, other symbols less often); Schwab, Alpaca or NinjaTrader data can be chosen instead. Market orders sent after the close wait for the next session. Options and futures are not available in Simulation.
- **A data feed for each broker.** In Configuration > Brokers each broker has a data-feed box beside it, set to its own data unless you change it, so that, for example, orders can go to Alpaca while prices come from Schwab.
- **Power Earnings Gap list (More > Movers > PEG).** Stocks whose first session after an earnings report opened at least 5% and closed at least 8% above the prior close, in the upper part of the day's range, on at least twice their usual volume. The list is brought up to date after each close, fills a PEG watchlist and drops a stock when its gap fills, after 60 sessions or after a newer report. Four alerts, each of which can be switched off, watch it during the session: red to green the day after the gap, a pullback to the 20-day EMA, a move above the pullback day's high, and a trade below the gap. The Power Earnings Gap quick scan looks for today's candidates.
- **Stock futures through NinjaTrader.** Trade single-stock futures the way you trade /MNQ: the micro contract, X and the ticker (/XTSLA, 10 shares), the standard one, S and the ticker (/STSLA, 100 shares), and perpetual contracts such as TSLA-PERP. A plain /TSLA is refused, because it does not say which contract you mean. The dollar value and the months of every future come from NinjaTrader's contract details, so risk sizing, profit and loss and exposure use the right value per point.
- **Charts.** Minute and second charts no longer draw a candle for a period with quotes but no trade, and NinjaTrader charts no longer add volume from price updates. Background loading of chart history keeps going after a failed pass.
- **NinjaTrader bridge.** The bridge reads NinjaTrader's trade feed again, so each trade is counted once. Install it again from Configuration > Brokers > Install / repair NinjaTrader bridge, then compile it in NinjaTrader (NinjaScript Editor, F5) and restart NinjaTrader.
- **Shortcuts and buttons.** Ctrl+Shift+X, which cancels every working order on the account, needs two quick presses; an existing installation is switched once, and the hotkey settings can set it back to one press. A button that runs the REVERSE MKT script sends outside regular hours what the built-in Reverse button sends, a limit 10 cents through the bid or the ask; with no quote it cancels nothing. Removed because they had no effect: Confirm first live order, and Set Stop here and Set Target here in the price ladder's menu.
- **Help.** The help guide, which Ask FastDOM answers from, was checked against the application and corrected.
- **Portfolios.** UPDATE RETURN appears for a saved portfolio only, and a purchase outside the regular session says when its orders can fill.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. Simulation fills are simulated, not a broker's paper account, and on Yahoo prices they come later than in a live market. Orders in stock futures have not yet been sent through FastDOM (their prices, months and values were checked live with NinjaTrader), and one broker's prices used for another broker's orders have been checked with automated tests only. The PEG rules describe one trader's past selections, not a tested trading edge; PEG and Portfolios are research, not personal investment advice. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `9aa4469dae823bc5bbfb876d8af16ed54ac6451ecbf53e916efeb0bcaf01a3cb`

## Beta 20261213-190623-611aec85 — published December 13, 2026

New: More > Portfolios, for long-term investing.

- The Plans tab lists 94 ready-made plans of stocks and exchange-traded funds in seven categories: Equities, Thematic, Core, Popular, Industry, Bonds and Geography. A plan is a Finviz screen, not a fixed list, so its holdings are read on the day you open it.
- BUILD THIS PLAN copies a plan's holdings as shown, with no AI. RECOMMEND has the AI assistant choose among a screen's candidates and give a reason and a main risk for each; ASK AI does the same for an idea you describe in your own words.
- Save a portfolio under a name, search the saved ones, and follow each one since its saved date against SPY on the Track performance tab.
- BUY PORTFOLIO, on the Plans tab and on the Recommend and save tab, opens a review with each symbol's price, allocation, dollars and whole shares. Change amounts and allocations, add or remove symbols; nothing is sent until you press SEND. Orders are market Day buys that pass the same checks as the order ticket.
- Double-click a holding to open its Financials and move the DOM and chart to it.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. Portfolios is research, not personal investment advice: its history figures describe the past and do not predict returns or limit losses. It was checked with automated tests; a portfolio buy has not yet been sent to a broker on this build, so try it in Simulation first. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `6211589f6a698f19b145550ad6227d436781648a3b65840f71baf4949f96c694`

## Beta 20261211-111221-7209dfd1 — published December 11, 2026

Fixes for NinjaTrader futures trading and for a Windows reinstall.

- Take 1 on NinjaTrader takes the farthest target, and a target that fills in pieces is no longer reported as a failed change.
- Stop and target protection resizes correctly after adds, including the first trade of a session and a position on the other side of the previous one.
- An order NinjaTrader refuses to change (for example above the account's contract limit) no longer stays locked: FastDOM shows NinjaTrader's reason and the order can be moved again.
- Changing the futures contract month clears the other month's candles and reloads charts and Watch, so months are no longer mixed on one chart.
- The chart position box labels a futures amount NOTIONAL (the contract value held) instead of COST.
- After a Windows reinstall or a new Windows sign-in, saved keys that Windows can no longer read no longer lock the Schwab setup window or the Beta activation: FastDOM asks for them again. Finviz Elite says when its token has to be pasted again.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. These changes were checked with automated tests and on a NinjaTrader demo account; a contract-month change and a Windows reinstall have not yet been observed on this build. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `2ad7e6ff42525d71a61f436c2984c07fbe49324acbeb01486930627a8f783edc`

## Beta 20261209-101030-093d0580 — published December 9, 2026

Charts and Watch recover by themselves after a Schwab sign-in is renewed. If FastDOM started while Schwab was refusing the saved sign-in, Watch tiles and open charts showed "Schwab market-data authentication is unavailable" and stayed blank after you signed in again, until a restart or a manual Refresh. They now load again as soon as the sign-in is renewed. Charts and tiles that were already drawn are left as they are.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. This change was checked with automated tests; it has not yet been observed with a real expired Schwab sign-in on this build. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `e7e725ae320001ac87b598dd831c1266d2015c040a9e645e2a8ecaa7a8acc07f`

## Beta 20261207-163900-f683c9cc — published December 7, 2026

Finviz Elite stays connected. A temporary Finviz timeout, rate limit, server error or network interruption no longer switches Finviz Elite off until you validate the token again: that one reading uses the fallback source, labelled as such, and the next reading returns to Elite. Elite is switched off only when Finviz refuses the token (an expired subscription or a replaced token), and the log file now records the reason. If an earlier build switched Elite off, press Validate once under Configuration > Services > FINVIZ ELITE after updating.

Unsigned early-access Beta. Clean Windows-machine onboarding remains pending. This change was checked with automated tests and read-only requests to Finviz; behaviour during an actual Finviz outage has not been observed. Finviz Elite is optional and uses your own subscription. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `4c3459f864d0d9c53079a8bf870a451faf0e57ee586c45698705a7705be32ad4`

## Beta 20261205-092508-33c0b4be — published December 5, 2026

Improves market-data recovery when switching providers or reconnecting, prevents repeated trade volume from quote-only Schwab updates, preserves Alpaca trade identities, and keeps NinjaTrader historical downloads separate from live trade tracking. Footprint restores and saves its trade history more consistently, while charts retain live updates during historical refreshes and avoid mixing provider histories. Includes an updated SQLite library with security fixes.

Unsigned early-access Beta. Clean Windows-machine onboarding and live-market verification of these changes remain pending. Historical footprint buy/sell classification can be estimated; older cached minutes without sufficient trade identity evidence remain explicitly unresolved. Start in Simulation and check the displayed data source and freshness before use.

Installer SHA-256: `003ad3dbe24826a5265944982bc91063b32a97bdea70063eb7f0a24600fd7a3f`

## Beta 20261129-143449-ff08d5e6 — published November 29, 2026

Adds historical replay in More > Replay (simulated). Load available recent one-minute history or import a CSV for up to six stocks, then play, pause, step and reset the session. Practice manual trades or 1-minute and 5-minute candle-close ORB with optional AI management. Observe simulated protection, reduce or close positions, stop/resume ORB for a symbol, and export the session. Replay orders stay in a separate simulated account and cannot reach your live broker.

Replay uses minute bars and estimated fills; it does not reproduce tick ordering, exchange queues or historical Finviz shortlists. AI can know historical outcomes, and replay time waits for its reviews, so AI results are practice rather than unbiased performance evidence. Historical data availability depends on your provider. Unsigned Beta; clean-PC onboarding, live history-provider coverage and real AI roundtrips remain unverified. Optional AI and Finviz Elite require your own access.

Installer SHA-256: `0dca3e67a044fce284fde78f1685be58587a87b14593719805e5334c8705c60b`

## Beta 20261129-061756-b50447a1 — published November 29, 2026

Adds local alerts from More > Alerts, charts, Desk and Partner. Build price, session VWAP and 1-minute or 5-minute opening-range crossing rules, with optional VWAP-side and volume confirmation. Choose live ticks or completed 1-minute candle closes. AI can draft a rule for you to review and explicitly activate. Manage saved alerts with edit, pause/resume, deletion, trigger history, expiry and repeat limits. Existing chart alerts retain their notification settings. Alerts never place orders.

FastDOM must remain open and receive fresh data; no new server or phone app is required. Dynamic VWAP, opening-range and volume conditions currently support equities during 09:30–16:00 Eastern. Volume confirmation requires 20 prior completed session bars. New rules establish a fresh baseline after arming, restarting or reconnecting and do not replay missed crossings. Unsigned Beta; clean-PC onboarding, live alert data transport and real AI responses remain unverified. Optional Finviz Elite capabilities require your own subscription. Strategy Center and Avatar voice remain excluded from Beta.

Installer SHA-256: `3bb356b0777630f388904cabc10cef8faaad1f5e1ada27a1facd6ffca01ca0d9`

## Beta 20261128-135718-2bc4646f — published November 28, 2026

Adds the advisory ORB Desk in Scanners: opening-range candidates with data freshness, completed 1-minute and 5-minute ranges, VWAP, same-time relative volume and benchmark context. The desk explains wait, watch, avoid and no-chase assessments, and refreshes context every 15 seconds. Analyze shortlist requests an advisory catalyst and market-context brief from your configured AI provider. Missing or stale inputs cannot qualify a candidate. The desk does not submit orders.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Live opening-session ORB data, AI research and latency are not yet verified. Context uses polling, not tick streaming; AI research is manually refreshed. Sector and spread qualification are not fully measured. Finviz Elite features require your own subscription. Strategy Center and Avatar voice remain excluded from Beta.

Installer SHA-256: `e10114da6deb9218b67e7752d63828382a122a0709bc9aaf6a7ecabe06219164`

## Beta 20261127-055602-ae3d01f1 — November 27, 2026

- Schwab bracket-entry price changes now retain the entry identity and leave target/stop prices unchanged. Partly filled or uncertain entries are rejected before replacement.
- Momentum Swing rejects stale and replayed confirmations after reset and retains its reservation while a submission is pending.
- Open Orders keeps uncertain Ninja orders visible for review, with cancellation disabled until their state is actionable.
- Ctrl+1/2/3 fill the configured quantity presets; Ctrl+Up/Down adjust the draft price by one tick. These shortcuts do not submit orders.
- The Ninja bridge rejects browser-originated requests and requires the FastDOM desktop header for mutations.

Close FastDOM Beta and run the new installer; settings and activation are kept separately. NinjaTrader users: update FastDOM first, use Configuration > Brokers > Install / repair NinjaTrader bridge, then recompile and reload the AddOn. The new bridge requires the updated desktop client.

Unsigned free Beta. Clean-machine installation and customer broker onboarding remain under verification. Native Schwab replacement acceptance and the updated Ninja AddOn in a running terminal remain unverified. Test in Simulation before live use. Daily-loss enforcement was not added or enabled.

Installer SHA-256: `9f85097bdb21eb80b147ba3edab365e1976c8f004958ee327d2882f6709d719d`

## Beta 20261126-083246-dd091206 — published November 26, 2026

This build is a correction release: a full review of the program, and the faults it found. Orders: the Buy and Sell buttons size the order from the Amount box, and with no quote yet for the symbol (the moment after a symbol change) the order used to go out with the Size box quantity instead; now nothing is sent and the button says a price is needed. Reverse outside regular hours is sent as a limit at the quote instead of cancelling the exit orders and then being refused. A partial close that takes one target whole and part of the next trims the next one. Stop BE on a losing position with no stop working is refused instead of arming a virtual stop that would fire at once. Keyboard: a held shortcut key runs its button once, not repeatedly; the built-in Emergency binding (Ctrl+Shift+E twice) now flattens the symbol, it did nothing before; a built-in binding you delete stays deleted; combinations with Alt work. DOM: "Cancel Orders at this Price" on the best bid or ask cancels only the orders on that row, and "Cancel All Buy/Sell Orders" includes stops. Chart: a click on an order marker no longer moves the order, a drag starts after a few pixels, and where markers overlap the one on top is taken. On a PC set to Eastern time the opening range, the shading of extended hours and the pre-market high and low are at the right hours, and the chart accepts market orders and stops in the last hour of the session. Closing a chart cancels a resting Risk limit entry it was watching, because that chart attaches the stop when the entry fills. Schwab: a day order entered after the close stays visible through its own session; the quote stream keeps trying to reconnect; moving the target of a bracket with a stop-limit stop moves the target. Scans: a row click sends the row you pressed even when the list re-orders at that moment; the Screener keeps your sort and your selected stock from run to run, and a scan no longer interrupts "Choose filters"; when Finviz Elite is not answering, scans slow to once a minute. AI: the model chosen in Configuration is now saved; the account identifier is no longer included in Position Manager and Trade Review requests; an AI trailing stop checks its level against the price at the time of the answer. Alpaca: long intraday charts reach today, daily bars sit on their own date, option strikes read correctly on any regional format. NinjaTrader: pressing Connect again no longer doubles the polling; two contract months of one root are both shown. Hot-button scripts read numbers with a decimal point on any Windows regional format.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Finviz Elite features need your own Finviz Elite subscription. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `4fb16082bb36a0732cb6c8d2cdc86c913fd12961abb8cd041b39f530b65a8a76`

## Beta 20261124-121626-6be056c5 — published November 24, 2026

Hot buttons: the built-in percentage buttons are now two-way. Buy/Cover 10%, 25% and 50% buy that share of your open position (covering part of a short, adding to a long) and Sell/Short 10%, 25% and 50% sell it (selling part of a long, adding to a short); with no position they send nothing. When you update, FastDOM exchanges your untouched Cover and Sell percentage buttons for these, in the same places with the same colours and shortcuts; buttons you renamed or hid are left as they are. Please note the difference: the old buttons did nothing on the other side, the new ones add to the position there. One-way Cover % and Sell % buttons can still be added in Trading Controls. Schwab streaming: after a failed reconnect of the quote stream, FastDOM could show an "Unhandled error" dialog on the next symbol change and keep running on slower snapshot quotes until it was restarted; the stream now reconnects. DOM: when you change symbol, the POS P/L column no longer flashes numbers computed from the previous symbol position; it stays empty until the position of the new symbol has been read. Quick scans: click a column heading to order the rows (largest first, then reversed, then back to the scan order) and use the $ chip to keep only a price range. News window: the full headline timeline of the stock from Finviz under its price line; Finviz Elite is not needed, and other sources are used only for symbols Finviz does not list. Chart: the AI model box shows just the model in use, and a News button next to it opens the News window on the chart symbol.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Finviz Elite features need your own Finviz Elite subscription. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `8aa444d185d36e56aea6e5c9b56522fe17885b391bab74284a9f827b351bdb11`

## Beta 20261124-063257-0cc7505a — published November 24, 2026

New Quick scans (More > Quick scans): small scan windows made to sit side by side. Every time you choose it another window opens (up to eight). Pick a scan, pick an interval and start it. The list holds ready-made scans (Top Gainers, Top Losers, Low Float Top Gainers, Small Cap - 5 Pillars, high-of-day momentum, gap lists for liquid stocks) followed by everything in the Screener's SAVED list, including the screens you saved yourself. Each window shows at most six narrow columns with cells coloured by the size of the move; names that just joined are marked and can play a sound; a click on a row puts the symbol on the DOM. Running Up, Running Down, Halts and the other minute-by-minute scans need Finviz Elite. Stability: a rare failure while a text box was getting its cursor as another window took focus, which could close FastDOM at startup, is now prevented at its cause.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Finviz Elite features need your own Finviz Elite subscription. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `16c630a3ff6164e1fb4f131c5bff2a0380b76b4cb286fd1e1321c523cf6743bd`

## Beta 20261122-180023-0a4cfdb3 — published November 22, 2026

Fixes for new installations: the broker box now shows Simulation while Simulation is running (it showed Schwab Live, so choosing Schwab Live did nothing) and lets you return to Simulation; Configuration can be saved while running Simulation (Save answered that Simulation could not be disabled); the AI provider check names the right button. New Volume Profile on the chart: volume at each price with the point of control and the 70% value area, built from trades when they cover the range, otherwise estimated from candles. Chart drawing mode: click the drawing button to turn it on, hover it to pick a tool, and keep drawing the same tool until you click it again; new Arrow tools (up and down symbols, and an arrow you drag in any direction); right-click a drawing to change its colour. Screener: a News view that shows the selected stock's full headline timeline with dates, times and sources; Save asks for the screen's name; Reset starts a clean screen; Enter in TICKERS runs it. Configuration: one AI model per provider (Claude Code or Codex) that every AI window uses unless you choose another model there; the Finviz Elite box has a Validate button and shows the saved token masked to its last four characters. Movers and the Market Desk ask Finviz to run their scans instead of downloading the market.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Finviz Elite features need your own Finviz Elite subscription. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `e0f2c09b13654ea632d4341ea9f66aa7dec892c82d34cfad735e0b9f92193f39`

## Beta 20261122-161419-83d9e473 — published November 22, 2026

New Volume Profile on the chart: volume at each price with the point of control and the 70% value area, built from trades when they cover the range, otherwise estimated from candles. Chart drawing mode: click the drawing button to turn it on, hover it to pick a tool, and keep drawing the same tool until you click it again; new Arrow tools (up and down symbols, and an arrow you drag in any direction); right-click a drawing to change its colour. Screener: a News view that shows the selected stock's full headline timeline with dates, times and sources; Save asks for the screen's name; Reset starts a clean screen; Enter in TICKERS runs it. Configuration: one AI model per provider (Claude Code or Codex) that every AI window uses unless you choose another model there; the Finviz Elite box has a Validate button and shows the saved token masked to its last four characters. Movers and the Market Desk ask Finviz to run their scans instead of downloading the market.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Finviz Elite features need your own Finviz Elite subscription. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `6814384f35903991875d156629ce62a15d081dc81ec5dcb6232152073847bf75`

## Beta 20261121-231545-b2d1ee78 — published November 21, 2026

New Market window (More > Market): breadth, sector and industry rotation, the S&P 500, Nasdaq 100, Dow 30 and Russell 2000 stocks over seven periods, and where your positions sit among them. New Screener (More > Scan) over Finviz's filters for stocks and ETFs: describe what you want and the AI chooses the filters; Scan re-runs a screen on a timer and marks new tickers with a sound of their own; ready-made W: (Warrior Trading) and A: (Andrew Aziz) screens; several Screener windows can scan at once. Optional Finviz Elite: save your token under Configuration > Services and FastDOM uses real-time and pre-market Finviz data in the Screener (minute-by-minute gainers and losers, the Halted list, an Intraday view, scans every 10 seconds), in Movers and the Market Desk, where Finviz runs the Top Gainers, Top Losers, Most Active and momentum scans, and in AI screens. Without Elite everything uses the free version, and every result says which one it came from. Financials adds SEC filing activity, an AI brief, filing checks and open questions. Account positions show the average cost and percentage size presets.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Finviz Elite features need your own Finviz Elite subscription. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `a6804ae1e4a70ecfcde665fe2f7e07a1c6be9936f29e65fa066b5ba1d6bbf901`

## Beta 20261120-064540-a49117c0 — published November 20, 2026

Futures Flatten now preserves an explicitly selected expiry, including equivalent contract names. Margin what-if calculations keep different futures expiries separate. Option-position descriptions better explain payoff structure and unequal condor wings. Includes the restored full-position POS P/L labels on chart limit orders.

Unsigned free Beta. Clean Windows-machine acceptance and customer broker onboarding remain under verification. Futures execution changes have automated coverage; native paper-order/on-screen acceptance remains unverified. Install and recompile the supplied NinjaTrader bridge for its previously released rejection details. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `a467328303fc4c3368bab22220cb71d10353abe1ad5d353e0ac0d79da76d890a`

## Beta 20261119-162250-b2bec9eb — published November 19, 2026

Chart targets and stops again show full-position P/L, marked POS, so chart and DOM amounts agree at the same price. Order quantities are unchanged. Hover DOM orders for their exact prices and remaining quantity; zoomed ladder rows may be rounded. This release also includes clearer balance and Financials displays, improved option-position labels, and a history-request retry correction.

The installer is unsigned. Clean Windows-machine acceptance and customer broker onboarding remain under verification. The NinjaTrader order-confirmation changes shipped in the previous Beta have automated coverage but still await native paper-order acceptance; install and recompile the supplied bridge to receive its rejection details. Strategy Center and Avatar voice are excluded from Beta.

Installer SHA-256: `6c0c7650fc828bd2080bbc2c72fce63d1d9aafab63c2254e38f8369da2ec9cf7`

## Beta 20261118-214440-a3e6d51f — published November 18, 2026

This Beta adds a Financials view (More > Financials) with company fundamentals, share counts, short interest and the statements filed with the SEC. Options Trader gains a position review with a payoff chart and an opening review whose price can still be edited. Watch keeps charts in saved slots, with Arrange and Undo, and always fits the window. Hot-button actions have a built-in editor, and a stop can be converted to an AI trailing stop from the chart. NinjaTrader orders, changes and cancellations are now reported as done only after NinjaTrader itself confirms them; this is covered by automated tests and has not yet been confirmed with NinjaTrader paper orders, and the bridge must be installed again and recompiled to get the new rejection reasons. Strategy Center and the Avatar voice are not included in this Beta.

- Financials (More > Financials): valuation, profitability, growth, estimates, ownership and performance from Finviz; shares outstanding, shares issued, float and short interest with its settlement date and 24-report history; quarterly and annual income statement, balance sheet and cash flow from SEC filings; and the fundamentals reported by Schwab. It opens on the DOM symbol and then keeps its own symbol. Read-only. Exact short interest history and float need a free Massive API key in the FASTDOM_MASSIVE_API_KEY environment variable; without it the Finviz figures are shown.
- Options Trader, Review & Send: the opening review lists each leg, the net limit, total debit or credit, maximum profit and loss, breakevens and model probability, and the net price can be changed there before sending.
- Options Trader, Review position: shows option holdings as linked position cards and single contracts with average-cost P/L, current closing prices and a payoff chart, and can add to or close the selected position. It refreshes when opened and when you press Refresh; there is no periodic refresh. The closing ticket shows an Estimated P/L card.
- Watch: Lock layout keeps charts in fixed slots, removing a ticker leaves an empty slot, + Add here places a ticker in a chosen slot, Pin anchors a chart, Arrange closes the gaps and Undo arrangement restores them. All charts fit the window without scrolling.
- Buying power: after a broker buying-power rejection, Check what would work runs an optional Schwab preview of that order and of smaller quantities. Balance details the broker does not report are hidden.
- Risk sizing: risk-sized entries are no longer capped by the available-funds figure, which is not buying power; the configured risk checks and the broker decide.
- Trading Controls: built-in hot-button actions (Buy/Cover %, Sell/Short %, Cover %, Sell %, quantity rules) can be edited without writing a script, buttons have a colour picker, and disabled buttons stay editable.
- Percentage buttons: a partial close first reduces the working targets and stop by the same amount, and the buttons work outside regular hours with an extended-hours limit order.
- Stops: right-click a working stop or a virtual stop on the chart and choose Convert to AI trailing stop.
- Chart: an exit order's marker shows the P/L for that order's quantity; the timeframe editor and selection were repaired; line drawing was added.
- Performance calendar: P/L uses average cost, and disabled day cells keep their dark background.
- Watchlists have a Clear button. In Earnings a single click sends the symbol to the DOM, and a Searching indicator shows while results load.
- Configuration: a Background tab lists every timer and background job with its last run and result.
- NinjaTrader: a new order shows SENT until NinjaTrader reports it working, filled or rejected; a price or quantity change is reported as done only after NinjaTrader shows the new terms; cancellations are confirmed the same way. An unconfirmed result is never retried automatically, and further changes to that one order are held until NinjaTrader shows the intended terms or the order is finished. A buy that fits inside a short position is sent as Buy to Cover. These changes passed automated tests and are not yet confirmed with NinjaTrader paper orders.
- NinjaTrader bridge: this Beta ships an updated bridge that reports NinjaTrader's rejection reason. Install it from Configuration > Brokers > Install / repair NinjaTrader bridge, recompile in NinjaTrader (NinjaScript Editor, F5) and restart NinjaTrader.
- Reconciler: when a protective order cannot be resized or the resize is not confirmed, it stops, leaves existing protection in place and shows PROTECTION INCOMPLETE with how much of the position has a confirmed stop.
- Strategy Center and the Avatar voice stay in the Developer edition; they are absent from this Beta's menus, chart toolbar and help.

Free, unsigned Windows x64 Beta. Installer SHA-256 `487b72d544e48e6b5305a903cc3a0a2adaf591cfbf4c776ba10bdfc86395397f`.

## Beta 20261114-133306-e8c7de04 — published November 14, 2026

Working orders now show a price tag on the chart's price axis, and each Watch tile carries the company name as a watermark. A price prompt opened from a hot button takes the keyboard straight away, also when the button was pressed in another window, and the chart no longer takes the keyboard back from an open FastDOM dialog after an order action. In watchlists the list name and the column headers have their own colours, so they no longer blend with the symbol rows. Configuration has a Close button. Automatic Schwab sign-in starts its browser differently, a change intended to stop the access-denied refusals seen since late October; it has not yet been confirmed inside FastDOM, and browser sign-in remains available. Strategy Center is not included in this Beta.

- Chart: a working order shows its price as a tag on the price axis.
- Watch: each tile shows the company name as a watermark.
- Price prompt: the prompt opened by a hot button takes the keyboard when it opens, including when the button was pressed in a window on another thread.
- Chart: after an order action the chart no longer takes the keyboard away from an open FastDOM dialog.
- Watchlists: the list name is cyan and the column headers (SYM, NAME, LAST, CHG) are blue; symbol rows are unchanged.
- Configuration: a Close button beside Cancel and Save closes the window without saving. Actions already carried out there, such as a Schwab reconnect, are not undone.
- Automatic Schwab sign-in: the sign-in browser is started without the automation setting that Schwab appears to refuse (HTTP 403 "access denied" on login since late October). This is intended to stop those refusals and is not yet confirmed in FastDOM. Setting the environment variable FASTDOM_SCHWAB_SIGNIN_HIDE_AUTOMATION to 0 restores the previous start-up after restarting FastDOM. Browser sign-in and the manual trust set-up are unchanged.
- Strategy Center and the Avatar voice stay in the Developer edition; they are absent from this Beta's menus, chart toolbar and help.

Free, unsigned Windows x64 Beta. Installer SHA-256 `b91238c2825c54a83a283965602ab2243de003ad9371c781d14359d3d82420bd`.

## Beta 20261112-153528-af99fc93 — published November 12, 2026

Movers gains an ORB SCAN tab: a whole-market screen for opening-range candidates by gap, daily range and premarket dollar volume, with thresholds you can change and a line saying where the data comes from and how fresh it is. A stop on the chart can be converted to an AI trailing stop: the AI reviews price action about every 45 seconds, sets how tight to trail, and only ever moves the stop toward price. The main window can be zoomed from 70% to 130% with the Zoom buttons on the status line or Ctrl + and Ctrl −. Charts accept weekly timeframes. Configuration > General can reset selected parts of your setup to defaults, with a backup first. This build also fixes a moved stop leaving a second, dead marker at its old price, and Add Row in Chart Timeframes duplicating a row. The hot-button editor gains Configure with AI: describe a change in words, such as "add a button that takes 15% profit", review what it did, and Save. Help has a full hot button script syntax reference and a Contact support topic with the support address. Strategy Center is not included in this Beta.

- Movers, ORB SCAN: screens the whole market, not only your watchlist, for stocks with a gap of at least 0.3 ATR, a daily range of at least 3% of price and at least $500M traded before the open. Only stocks that meet all three are listed. The three values can be changed and are saved. The tab shows the data source and whether each row is delayed (market-wide data is about 15 minutes behind) or from your broker. It is a candidate list, not a signal.
- Chart, Convert to AI trailing stop: right-click a working stop. No distance to enter; the selected AI provider reviews recent bars, ATR, averages and VWAP about every 45 seconds and sets how tight to trail, and FastDOM applies it on every quote. The stop only ever tightens, the distance stays between a quarter of an ATR and four ATRs, and the AI cannot cancel, sell or change targets. The managed stop's marker reads AI STP. Trailing runs only while FastDOM is open; each review is one AI request.
- Main window zoom: the cyan Zoom buttons at the right end of the status line (−, the current percentage, +), or Ctrl −, Ctrl + and Ctrl 0, scale the whole window from 70% to 130% so it fits beside a chart on a smaller monitor. Clicking the percentage returns to 100%. Saved per PC.
- Chart Timeframes: weekly bars (up to 20 years). Add Row now inserts one new, uniquely named row in place of a duplicate.
- Configuration > General > Reset to defaults: return window layout and zoom, hot buttons, keyboard shortcuts, position templates, chart settings or ORB scan values to a new installation's values, each on its own. A backup of the current files is made first and FastDOM restarts by itself. Broker connections, risk limits, watchlists, drawings and trade history are never reset.
- Order Management: picking a different position template and pressing Save now asks whether to make it the active one.
- Fix: after a stop was moved at a broker that issues a new order number for the change, the chart could keep a second stop marker at the old price although only one order was working.
- Performance, Day view: double-click the symbol whose matched lots are open to close them.
- Help: a Contact support topic gives the support address (support@decoglobal.us), what to include and what never to send. The sections on the AI trailing stop, zoom, weekly timeframes, position templates and reset now sit under the topics they belong to.
- Trading Controls, Configure with AI: type a change in words and press Apply. The AI can add a percentage sell or cover button or any built-in template, and rename, recolour, move, turn on or off, or remove buttons. Changed rows are marked and nothing takes effect until Save. It cannot write its own scripts, press a button, or reach orders, brokers or risk limits. It uses your own Codex or Claude Code sign-in.
- Help: a hot button script syntax reference covers every command, size and price form, BRACKET targets, SECURE and DIALOG, with worked examples and the common error messages, so Ask FastDOM AI help can explain and draft scripts.
- Movers: Searching with three dots shows beside the window title on every tab while any list is being fetched.
- Keyboard-only Shortcuts: the On and 2x Press check boxes are centred in their rows.
- Strategy Center stays in the Developer edition; it is absent from this Beta's menu and help.

Free, unsigned Windows x64 Beta. Installer SHA-256 `5d8380be78e6ca8c362ab63b45df2a78b64c15008695379efc45986f0d20ccb5`.

## Beta 20261111-172712-8a418749 — published November 11, 2026

Options Trader gains Find trades: the AI states its own price view and plans a search, FastDOM scans the chain for defined-risk structures, and the AI scores the list. A pick is loaded into the ticket only when it earns an AI score of 70 or better and an expected gain of at least 10% of its maximum loss; otherwise FastDOM says there is no trade worth taking. Closing an existing option spread now shows the opening price and estimated P/L, uses a clearer confirmation, and lets you close several positions from the same window. Charts add Keltner Channels, the 3/10 oscillator and an ATR trailing stop line. Installations made before November 2 no longer show the retired Cancel All hot button after updating. This build also fixes two order defects: a chart could price an order from the previous symbol's quote right after a symbol change, and a script's market entry was not filled outside regular hours (it is now sent as a limit 10 cents through the bid or ask). The standard risk buttons read RISK:$RISK, the amount in the Risk box. Strategy Center is not included in this Beta.

- Options Trader, Find trades: one button runs three steps (AI plan, chain scan ranked by expected return under the AI's price view, AI scoring). A failed run stays visible in amber and says the ticket still holds the default spread, not a suggestion. A brief AI sign-in collision is retried once.
- Options Trader, setup assessment: the AI scores a setup from market evidence with a weighted rubric and states its own price view; the trader's thesis input is removed. Diagonals can choose the back-month strike on either side. FastDOM keeps a track record of AI picks.
- Close existing spread: shows the net opening price and estimated P/L, a structured confirmation, and holds only the contracts already sent, so other positions can be closed from the same window.
- Charts: Keltner Channels (20-period EMA with ATR bands), the 3/10 oscillator in the MACD pane with bars drawn as the fast line from zero, and an ATR trailing stop line (close minus or plus 3 average true ranges, 10 bars by default). All three are display only and place no orders.
- Background work is quieter: failed polls back off and scheduled work rests when markets are closed.
- Hot buttons: the Cancel All button that older installations kept from the original button set is removed on update when it is unchanged; a Cancel All you customised or added yourself stays, and Cancel Sym is unaffected.
- Order fix: after a chart's symbol change, an order placed before the new symbol's first quote arrived could be priced and sized from the previous symbol's quote. The chart now only uses a quote for the symbol it shows; without one, a risk order is not sent.
- Order fix: outside regular hours a script's market entry (MKT) on a stock was sent as a market order and did not fill. It is now sent as a limit 10 cents through the bid (sells) or ask (buys). Limit scripts, futures and regular hours are unchanged.
- Risk buttons: the standard Risk Buy/Sell scripts read RISK:$RISK, the amount in the Risk box, in place of a $300 figure that was never used. An untouched $300 is rewritten on update; with an empty Risk box nothing is sent.
- Alpaca: 1-hour and 4-hour chart history loads again. Drop-down boxes show the selected label when closed (Earnings market cap showed an internal name).
- Strategy Center stays in the Developer edition; it is absent from this Beta's menu and help.

Free, unsigned Windows x64 Beta. Installer SHA-256 `d4b251c976af65e1cbb541fd517e44f962bbe838de4d0b11248a25cc9b6a1f1d`.

## Beta 20261110-111434-93c11bce — published November 10, 2026

Adds the Earnings view (More > Earnings) that merges the Nasdaq, Finviz and Stock Analysis calendars with report timing, estimates, source agreement and a market-cap band filter. The Watchlists manager now shows symbol and company name without streaming quotes; pop-outs show last price and change. Watch charts gain a day-change dot beside the pin, the chart position line shows live P/L and entry pills again, Schwab streamer reconnect storms are prevented, identical history requests share one provider call, and the Watch layout saves reliably. Strategy Center is not included in this Beta.

- More > Earnings: one US trading day at a time merged from three public calendars; notes flag single-source listings and timing or date disagreements; filters for text, timing, market-cap band (Small, Mid, Large, Mega), watchlist symbols and two-or-more sources.
- More > Watchlists: lists capture symbols and company names and hold no quote subscriptions; Pop out streams last price and change while open. Company names are looked up once per list and saved with it.
- Watch: a green/red dot beside each chart's pin shows whether the last price is above or below the previous close; gray when the quote carries no previous close. Layout saving no longer fails on unusual window bounds.
- Charts: live P/L and entry pills are back on the position line. Identical in-flight history requests share one provider call.
- Schwab: streamer connects are cooled down when no streamer URL is available and connect storms no longer block broker switches.
- Strategy Center (ORB deployments with automatic execution) stays in the Developer edition for now; it is absent from this Beta's menu and help.

Free, unsigned Windows x64 Beta. Installer SHA-256 `27fa0c3d67066bc0b032c76ca73b580abc255be377c9a408d2c57a029d550c91`.

## Beta 20261106-165708-d51ce8bb — published November 7, 2026

Includes named watchlists, Watch crosshair support, chart-history range improvements, risk-click stop-limit behavior, and fixes for Take 1, protection resizing and optional Flatten correction. NinjaTrader users should update the bundled bridge through Install / repair, compile with F5 and restart NinjaTrader.

- Optional Flatten correction verifies that the original close has completed and obtains a fresh position before sizing a correction.
- Take 1 coordinates with concurrent Schwab order replacements. Protection resizing accounts for pending exits.
- Updated help covers named watchlists, Watch crosshair, risk-click controls and NinjaTrader history/bridge setup.

Free, unsigned Windows x64 Beta. Installer SHA-256 `46a63f354a1e25d33b4b49a11aa7a839dc046c3a301da83e65477882da2061a9`.

## Beta 20261103-185626-abd525ef — November 3, 2026

- NinjaTrader daily history uses daily-bar counts, and recent charts request the required number of bars directly.
- Subscription initialization runs outside the shared quote-reader lock. Startup avoids a duplicate account-triggered refresh.
- A verified filled or cancelled NinjaTrader order can retire its temporary-ID marker when the bridge returns its permanent ID.
- Includes the earlier Secure Buy/Sell target-spacing fixes and all previous Beta features.
- Update the bundled NinjaTrader bridge using Install / repair with NinjaTrader closed, then compile with F5 and restart NinjaTrader.

Free, unsigned Windows x64 Beta. Installer SHA-256 `04034408dce4c3e38cd6b04d9ae053be5a0a822de62e0ebf261f87f477eedadb`.
Clean-PC installation, native post-update latency and connected-screen marker removal remain pending acceptance.

## Beta 20261103-174246-9ba1a76f — November 3, 2026

- Secure Buy/Sell keeps target spacing based on average entry and the new stop. When targets have been overtaken by the market, the ladder shifts together instead of stacking at one price.
- Secure custom scripts carry the explicitly supplied stop through to the replacement bracket.
- Faster Flatten cancellation handling, post-close verification, and an optional opposite-residual correction setting (off by default).
- Includes all previous Beta features. Free, unsigned Windows x64 installer; close Beta before updating. Saved settings remain separate.

Installer SHA-256: `2cd11c5caf66002d349f270926533e6a341041c52764f8cad081a50bb3cb2ef3`.
Clean-PC and native broker acceptance of this build remain unverified.

## Beta 20261102-154235-a47a1bc2 — November 2, 2026

**Options Trader**
- Close existing spread: choose 2–4 option contracts you hold and close them together as one order at a single net price, instead of closing each leg separately (Schwab).
- Spread fills now show the true net price of the spread.
- The scanner shows expected value after costs (MKT EV), which is never positive at market prices. You can enter a thesis: your expected price at expiration and how unsure you are. The scanner then lists only spreads expected to profit after costs if the thesis is right, and otherwise says No trade. THESIS EV is only as good as your thesis.
- AI scores in the scan list and the ticket now agree for the same spread and quotes.

**Trading and protection**
- Closing FastDOM while virtual stops are active now asks for confirmation, because virtual stops are lost when the app closes.
- Schwab Take 1, order replacement and cancel results are reconciled against the exact original order.
- Chart stops are always red and targets always green, for long and short positions.
- Bracket orders play one placement sound instead of one per target, and regular DOM orders play their sound again.

**Layout**
- Hot buttons: Arrange mode lets you drag buttons into the slot you choose. Cancel All is no longer a default button on new installations.
- Charts fit smaller screens while keeping the original layout on wide windows.
- Long option names in Positions are no longer cut off.

The NinjaTrader bridge is unchanged since the previous Beta.

Free, unsigned Windows x64 Beta. Close Beta before installing; saved settings remain separate. Start new installations in Simulation.

- Installer: `FastDOM-Beta-20261102-154235-a47a1bc2-Setup-UNSIGNED.exe`
- SHA-256: `c707fa99c8ae1c0df8edbdebe7593e639755aa1f25a5b44d62333e999d6887a2`
- Size: 116,661,127 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/) · [Disclaimer](https://fastdom.decoglobal.us/disclaimer)

## Beta 20261101-165644-99f44760 — November 1, 2026

- Schwab sign-in now waits for an already-started redirect when it takes longer than the browser action timeout. It does not click again or resubmit credentials during that wait.
- Callback validation and cancellation remain enforced. This addresses a reproduced intermittent failure at confirmation; it does not bypass Schwab identity verification or guarantee that every sign-in will succeed.

24 focused browser regressions, 3,095 Beta tests and 3,115 Developer tests passed, including 700 trading-workflow and 41 safety cases. Independent review completed. The Developer build restarted connected to Schwab with account data populated. No test orders were submitted. Delayed redirects were tested with synthetic browser responses; clean-PC acceptance of this new installer remains for the owner to perform. Installer mechanics are unchanged; prior November 1 install/update/removal and guard evidence is reused.

Free, unsigned Windows x64 Beta. Close Beta before installing; saved settings remain separate. Start new installations in Simulation.

- Installer: `FastDOM-Beta-20261101-165644-99f44760-Setup-UNSIGNED.exe`
- SHA-256: `173ba9571ecc86d3677b0e1169ecd5d69c77c970c6102b499cc8cb83fbe779f7`
- Size: 116,603,946 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/) · [Disclaimer](https://fastdom.decoglobal.us/disclaimer)

## Beta 20261101-143121-4e7c1c09 — November 1, 2026

- Trading and Market Data each show their own authorization status, renewal date and expiry date. Status refreshes when application details are saved. Green describes the matching local authorization window, not a live connectivity check.
- Schwab recovery rechecks both applicable authorizations after each renewal, so a newly discovered Data-key failure joins the same flow. Completed steps are retained on retry. Main-window recovery reconnects on completion/close; Configuration recovery retains its existing reconnect behavior.
- Includes the earlier dedicated-profile trust repair and sign-in retention changes. Manual two-factor verification remains user-controlled.

Verification: 3,091 Beta and 3,111 Developer automated tests passed, including 700 trading-workflow and 41 safety cases. Live expired-key renewal and clean-PC acceptance of this update remain unverified. No broker orders were submitted. Unchanged installer mechanics reuse the November 1 install/update/removal and guard checks; this package and public download are verified separately.

Unsigned Windows x64 Beta. Close Beta and run the installer; settings and activation remain separate.

- Installer: `FastDOM-Beta-20261101-143121-4e7c1c09-Setup-UNSIGNED.exe`
- SHA-256: `8654c04dd1a27e09a7bd7599a251b120fdf969d7fb892e49bc1c01041fdc4e46`
- Size: 116,603,364 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/)

## Beta 20261101-093020-f08b0c8f — November 1, 2026

- **Trust / repair sign-in browser** now uses Schwab's normal client sign-in page instead of opening the internal SWS gateway route directly. This fixes the blank Schwab shell that could appear when the repair action was opened a second time.
- The same dedicated FastDOM browser profile is retained. Extensions and DevTools remain disabled for the repair window; manual login and two-factor verification remain user-controlled.

Verification: 3,082 Beta and 3,102 Developer tests passed, including 700 trading-workflow and 41 safety cases. Focused Schwab authentication tests passed 64/64, including two consecutive production-path repair launches. Installer install/update/uninstall and destination guards passed. No broker or order test was run.

Unsigned Windows x64 Beta. Close Beta and run the installer; saved settings and activation remain separate.

- Installer: `FastDOM-Beta-20261101-093020-f08b0c8f-Setup-UNSIGNED.exe`
- SHA-256: `52a2e27f5a77fc8c0b17d0856de786ff504621c6137269ed09985f60edb4841b`
- Size: 116,597,107 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [Complete manual](https://github.com/ipolyako/fastdom/blob/main/docs/manual.md)

## Beta 20261101-090512-8ee666bb — November 1, 2026

- On a new Windows installation, **Remember sign-in securely for this Windows user** now starts selected. The choice remains visible and can be cleared before sign-in. Credentials are protected by Windows for that user and machine; they are not transferred between PCs.
- **Trust / repair sign-in browser** now opens FastDOM's dedicated profile in a clean window with restored extensions and DevTools disabled. This avoids extension or restored DevTools state interfering with manual device-trust recovery while preserving the same FastDOM profile.
- The recovery sequence remains: complete manual Schwab login and two-factor verification, close the repair browser, then retry automatic authorization once. FastDOM does not automate 2FA or retry rejected credentials.

Verification: 3,081 Beta and 3,101 Developer tests passed, including 700 trading-workflow and 41 safety cases. Focused Schwab authentication tests passed 69/69. Installer install/update/uninstall and destination guards passed. Native device-trust recovery on the reporting clean PC remains the acceptance step; no orders were submitted.

Unsigned Windows x64 Beta. Close Beta and run the installer; saved settings and activation remain separate.

- Installer: `FastDOM-Beta-20261101-090512-8ee666bb-Setup-UNSIGNED.exe`
- SHA-256: `8ca5f1f5357a433bfbe158c9f56b029f9efc0f120ef66bccd4ab475ca9eb85dc`
- Size: 116,597,087 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [Complete manual](https://github.com/ipolyako/fastdom/blob/main/docs/manual.md)

## Beta 20261101-082038-0924b1ee — November 1, 2026

- Schwab automatic authorization now shows the same explanatory Trading Key and Data Key introduction screens as the manual flow.
- The informed-consent modal is accepted before the still-present terms controls, matching Schwab's current page order.
- A new **Trust / repair sign-in browser** action opens FastDOM's exact persistent sign-in profile as a normal browser. On a new PC, or after Schwab device trust is lost, complete manual login and two-factor verification, close that browser, and retry automatic authorization once.
- HTTP 403 and the visible “Login is temporarily unavailable” page stop automatic submission and enter the guided repair path. FastDOM does not automate two-factor verification or retry rejected credentials.

Verification: 3,081 Beta tests passed, including 700 trading-workflow and 41 safety cases. Focused Schwab authentication tests passed 65/65. Installer install/update/uninstall and destination guards passed. The owner is the independent release reviewer. Native clean-machine Schwab authorization remains pending on the owner's second PC; no orders were submitted.

Unsigned Windows x64 Beta. Close Beta and run the installer; saved settings and activation remain separate.

Installer: FastDOM-Beta-20261101-082038-0924b1ee-Setup-UNSIGNED.exe  
SHA-256: `0115f9d1bd2163a489688eaab58d02e999f0634ff62a0acd5f972b8104470d64`  
Size: 116,596,917 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [Complete manual](https://github.com/ipolyako/fastdom/blob/main/docs/manual.md)

## Beta 20261031-172834-20ac0e43 — October 31, 2026

- Updated offline Help, public documentation and hosted Ask FastDOM knowledge for Codex and Claude Code, current Momentum Scan controls and risk-script input requirements.
- Provider-specific setup and troubleshooting; Partner and Market Desk refresh their model/path controls on the next request after switching providers. Learn resolves a compatible model.
- AI requests retain their provider through readiness and response processing. Active Manage keeps its original provider/path/model until disengaged and restarted; order validation and protection rules are unchanged.
- Hosted Ask FastDOM remains a separate service. Local CLI means cloud inference through your own account, not offline models. Provider allowances, authentication and terms apply.

Verification: 3,069 Beta and 3,089 Developer tests passed, including 700 trading-workflow and 41 safety cases; 134 focused AI checks and 26 hosted-support tests. Independent source review completed. No live or paper orders were submitted. Native provider inference and clean-PC onboarding remain unverified. Unchanged installer mechanics reuse the earlier October 31 installation/update/removal and guard checks; this exact package and installer hashes were verified separately.

Unsigned Windows x64 Beta. Close Beta and run the installer; saved settings and activation remain separate. Synthetic stops require FastDOM running and fresh quotes.

Installer: FastDOM-Beta-20261031-172834-20ac0e43-Setup-UNSIGNED.exe
SHA-256: `0ad8d7613488ba452fdd54f04e9e9c7fb0c7afe5b2f6934fcffbbb478dcc9433`
Size: 116,590,967 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [AI setup guide](https://fastdom.decoglobal.us/ai-providers.html) · [Complete manual](https://github.com/ipolyako/fastdom/blob/main/docs/manual.md)



## Beta 20261031-170828-3f40354e — October 31, 2026

- Market Movers now tries the selected broker's native APIs first: Schwab movers and Alpaca gainers/losers/most-actives. Unsupported, empty, failed or timed-out native requests use the existing fallback, with the source and reason displayed. NINJA MD keeps discovery on the primary broker.
- Schwab discovery retains its established sequential-request workaround and equity-universe selector to avoid repeated cached responses.
- FAST < $30 becomes Momentum Scan with Min price, Max price and Apply. Defaults to $1–$30; positive sub-dollar ranges are supported. Other filters remain visible: +5%, 100K shares, $500K dollar volume, spread no more than 2% when available. The range survives Refresh and resets on reopening the window.
- Risk-sized script entries reject missing or invalid risk/stop inputs and unavailable executable-side quotes instead of falling back to the selected share quantity. A rejected zero-size risk entry stops subsequent script commands. Existing custom scripts need an explicit valid STOP; updates preserve saved customizations.

Verification: 3,085 Developer and 3,065 Beta automated tests passed, including 700 exact trading-workflow and 41 safety cases. Independent source/evidence reviews completed. Published controls were checked with synthetic data; no real or paper orders were placed. The package and downloadable bytes are verified separately.

Limits: native API authentication/entitlements and new native order/fill acceptance were not exercised by this release. Ranked discovery lists are not a whole-market scan or exact reproduction of broker rankings. Alpaca uses native SIP rankings with IEX enrichment; missing volume excludes momentum candidates. Clean-machine onboarding remains unverified. Synthetic stops require FastDOM running and fresh quotes.

Unsigned Windows x64 Beta. Close Beta and run the installer to update; saved settings and activation remain separate. Review custom risk scripts before using them. FastDOM does not guarantee fills or maximum loss.

Installer: FastDOM-Beta-20261031-170828-3f40354e-Setup-UNSIGNED.exe

SHA-256: `d1c193846b73576c1f7de5254eb80993ec97d23d53ed63a58a4f983220bd33bb`

Size: 116,589,448 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/) · [Momentum Scan guide](https://github.com/ipolyako/fastdom/blob/main/docs/market-movers.md)

## Beta 20261031-165748-0e29da47 — October 31, 2026 (superseded)

Superseded the same day by 20261031-170828-3f40354e, which restores Schwab’s original sequential movers requests and equity-universe selector.

- Market Movers now tries the selected broker's native APIs first: Schwab movers and Alpaca gainers/losers/most-actives. Unsupported, empty, failed or timed-out native requests use the existing fallback, with the source and reason displayed. NINJA MD keeps discovery on the primary broker.
- FAST < $30 becomes Momentum Scan with Min price, Max price and Apply. Defaults to $1–$30; positive sub-dollar ranges are supported. Other filters remain visible: +5%, 100K shares, $500K dollar volume, spread no more than 2% when available. The range survives Refresh and resets on reopening the window.
- Risk-sized script entries reject missing or invalid risk/stop inputs and unavailable executable-side quotes instead of falling back to the selected share quantity. A rejected zero-size risk entry stops subsequent script commands. Existing custom scripts need an explicit valid STOP; updates preserve saved customizations.

Verification: 3,084 Developer and 3,064 Beta automated tests passed, including 700 exact trading-workflow and 41 safety cases. Independent source/evidence reviews completed. Published controls were checked with synthetic data; no real or paper orders were placed. The package and downloadable bytes are verified separately.

Limits: native API authentication/entitlements and new native order/fill acceptance were not exercised by this release. Ranked discovery lists are not a whole-market scan or exact reproduction of broker rankings. Alpaca uses native SIP rankings with IEX enrichment; missing volume excludes momentum candidates. Clean-machine onboarding remains unverified. Synthetic stops require FastDOM running and fresh quotes.

Unsigned Windows x64 Beta. Close Beta and run the installer to update; saved settings and activation remain separate. Review custom risk scripts before using them. FastDOM does not guarantee fills or maximum loss.

Installer: FastDOM-Beta-20261031-165748-0e29da47-Setup-UNSIGNED.exe

SHA-256: `d572e1620b77a37de70afd759249a93a5e0c7b7e4055aa5fe0b486b12c2ee1bd`

Size: 116,589,542 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/) · [Momentum Scan guide](https://github.com/ipolyako/fastdom/blob/main/docs/market-movers.md)

## Beta 20261030-093817-685bdeac — October 30, 2026

Schwab stop-replacement and Stop BE fixes:

- Confirm a replacement's concrete native order ID, working status and requested terms before reporting success. An HTTP acknowledgement alone is insufficient.
- Report rejected, cancelled, mismatched, executed or unconfirmed replacements honestly. Do not automatically retry or recreate protection when the outcome is uncertain.
- Preserve terminal states and confirmed fills when late replacement responses, exceptions or stale snapshots arrive.
- Check fresh executable bid/ask quotes before regular-session Schwab Stop BE changes. Stop further tranche changes after a failure and warn that remaining protection needs checking.

Verification: 2,858 Beta and 2,878 Developer tests passed, including all 546 required trading-workflow and 41 safety cases. Regression includes a sanitized native Schwab rejection sequence. Independent source/evidence review completed. The Developer build was installed and its Schwab connection, positions, execution history and advancing quotes checked. No live orders were submitted by this repair's QA.

Limits: the repaired replacement path has not been accepted with a new live Schwab trade. Stop BE checks the supplied quote throughout the batch but does not fetch a new quote per tranche; market movement can still cause rejection. Unknown outcomes do not trigger automatic reconstruction of protection. Clean-machine onboarding remains unverified. Synthetic stops still require FastDOM running and fresh quotes.

Unsigned Windows x64 installer. Close Beta and run the installer to update; settings and activation remain separate. Installer mechanics are unchanged; isolated install/update/uninstall/hash and folder/process-guard evidence from October 29 is reused. Packaging and downloadable bytes are checked for this build.

Installer: FastDOM-Beta-20261030-093817-685bdeac-Setup-UNSIGNED.exe

SHA-256: `1970aa372e306937cae05d4a09df88c80de51be10bcd74c258fdbf45435d8980`

Size: 116,572,728 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/)

## Beta 20261029-172909-482196fa — October 29, 2026

Protection lifecycle fixes:

- Validate position side and account before cancelling competing protection; recheck exposure after cancellation.
- Side-specific cancellation disarms pending synthetic intent. Explicit re-arm can recover a verified cancelled or rejected exit with residual exposure; uncertain outcomes remain held.
- Serialize bracket placement and synthetic exits. Preserve a valid stop crossing during management work and stop remaining target submissions once a trigger is claimed.
- Reject delayed, stale, future-dated, crossed or missing executable quotes before effects.
- Use the shared holiday and early-close calendar for brackets and Stop BE. Revalidate manager quotes and position lifecycle after intervening waits.

Verification: fresh full gates passed 2,834 Beta and 2,854 Developer tests, including all 546 required trading-workflow and 41 safety cases. Independent source/evidence review approved the repairs. Eight bounded Alpaca paper long/short create, cancel, re-arm and manually triggered exit cases passed, with native broker/app order-state comparisons and flat cleanup. Tests used actual Schwab REST quotes and deterministic management proposals; they did not validate AI decision generation or physical chart markers. The initial stale-quote attempt remains recorded as incomplete with verified cleanup.

Limitations: Schwab protection lifecycle, native partial-fill races, on-screen session transitions and clean-machine onboarding remain unverified. The separate owner-operated Schwab one-share entry/exit is not protection acceptance. Synthetic stops require FastDOM running and fresh quotes, do not survive shutdown, and limit exits can remain unfilled. Independent bid/ask field timestamps are unavailable. Unexpected exchange closures require calendar updates.

The installer is unsigned. Close Beta and run the installer to update; settings and activation remain separate. Unchanged installer mechanics reuse same-day isolated install/update/uninstall/hash/guard checks; packaging and public bytes are verified for this build.

Installer: FastDOM-Beta-20261029-172909-482196fa-Setup-UNSIGNED.exe

SHA-256: `cf0d55d210fda20f4f802b6babeddbfbb3ad88f72de626f4f627ae48c10d28f4`

Size: 116,570,085 bytes.

[Official download](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/)

## Beta 20261029-160802-998b3762 — October 29, 2026

- Position Manager receives the trading session and existing synthetic stop. Existing protection is preserved or tightened; regular-session native stops are not counted as active after-hours protection.
- New supported extended-hours protection uses an app-managed synthetic stop and limit targets. Verified existing native stop levels transfer to local monitoring at close, including during AI waits and review pauses. Existing orders remain; existing targets are not automatically converted to extended-hours orders.
- Fresh position, quote and order checks guard partial fills, changed exposure, duplicate protection and uncertain acknowledgements. Explicit disarm cannot resurrect an older stop.
- Scheduled equity holidays and early closes are included.

Verification: 104 focused regression tests, 2,820 Beta tests and 2,840 Developer tests passed, including 546 required trading-workflow and 41 safety cases. Independent source/focused review approved the repair. Isolated installer install/update/uninstall verified all 635 installed file hashes; overwrite guards passed. No live orders were sent for this repair's QA.

Not yet verified: native Schwab after-hours execution, on-screen session-transition acceptance, and clean-machine onboarding. Synthetic stops need FastDOM running and fresh quotes and do not survive shutdown. Limit exits can remain unfilled. Exceptional exchange closures require calendar updates.

Correction to the earlier release's limitation: native Schwab spread replacement was verified on the earlier same-day Developer build (seven accepted replacements and broker working readbacks). That evidence does not validate this after-hours repair or replace tests of later guards.

Unsigned Windows x64 installer: 116,568,286 bytes.
SHA-256: `1c85515869e62c7dc1fc70acdbb8333b55c771e7128f59d8ef1d843285a2bc97`.

[Official download and checksum](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/).
Close Beta and run the installer to update. Settings remain separate.

## Beta 20261029-134259-b247e78c — October 29, 2026

- Options Trader: spread builder, payoff analysis, scanning and advisory AI review, with indicative after-hours research kept separate from fresh execution quotes.
- Spread price changes stay open and show results. Pending/partial/terminal orders and duplicate changes are guarded; ambiguous broker outcomes require reconciliation. Late responses preserve terminal states.
- Reverse calendars, diagonals and unsupported structures no longer receive a misleading premium-only risk estimate.
- Select Codex or Claude Code in Configuration using your own installed, signed-in CLI. Market Desk can create a separate saved daily watchlist.
- Includes Alpaca held-OCO visibility/status fixes, whole-cent OCO pricing, ORB display repairs, manual Watch membership, and keyboard/cancellation safeguards.

Verification: 2,796 Beta and 2,816 Developer tests passed, including 546 trading-workflow and 41 safety cases. Independent review covered the spread repairs. Isolated installer install/update/uninstall and overwrite guards passed. Native Schwab spread replacement and clean-machine onboarding remain unverified; automated tests are not native broker acceptance.

Unsigned Windows x64 installer: 116,555,185 bytes.
SHA-256: `cb3edf8a5055e1bf3781eca03182eb584b3c3e018236320b362c9fe5f880e1f1`.

[Official download and checksum](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/).
Close Beta and run the installer to update. Settings remain separate.

## Beta 20261028-095331-d39a0689 - October 28, 2026

- Preserve confirmed fills when stale working updates or snapshots arrive, across Schwab, Alpaca and NinjaTrader.
- Keep Watch membership manual; positions and orders no longer re-add explicitly removed symbols.
- Enforce 41 exact safety regression cases and all 546 trading-workflow cases on every canonical publish. Missing, skipped, duplicate or failed cases block the build's release gate.
- Cover typing isolation, cancellation races, failed synchronization/recovery and synthetic Alpaca payload replay.

Beta: 2,473 tests passed. Developer: 2,493 passed. Independent review completed. No live orders used for QA. Native paper acceptance and clean-machine onboarding remain unverified; automated tests do not guarantee broker cancellation. Installer mechanics are unchanged from the previously tested installer.

Unsigned Windows x64 installer: 116,407,582 bytes. SHA-256: `84b24a35b1193c01bc75088d9631f8ef1a52ee1eb8372334b0ff226960881969`.

[Official download and checksum](https://fastdom.decoglobal.us/download) | [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/)

Close Beta and run the new installer to update. Saved settings and activation remain separate; installed applications do not update automatically.

## Beta 20261028-090613-135c93ad — October 28, 2026

- **Trading hotkeys:** typing in text-entry controls, including Shift/Ctrl combinations, cannot dispatch trading shortcuts. Market Desk and Trading Partner no longer forward trading hotkeys.
- **Cancellation status:** request acknowledgements are not cancellation confirmation. Pending cancellations remain visible; orders can still fill. Broker-confirmed fills are reported as fills.
- **Pending order actions:** chart moves, trailing updates and replacement requests are blocked for pending-cancel orders. Shift-drag preserves the original pending selection instead of moving other stops.

Installer SHA-256: `23e66899aad1cd2da294b2c0831de8322f510a1ac0f7fa52fc19e226d3ff81ad`. Unsigned Windows x64 installer, 116,409,230 bytes.

[Official download and checksum](https://fastdom.decoglobal.us/download) · [SourceForge mirror](https://sourceforge.net/projects/fastdom/files/beta/). Beta: 2,439 tests passed; Developer: 2,459 passed, including all 546 required trading cases. Independent source/evidence review completed. No live orders were used for testing. Clean-machine onboarding and native broker acceptance remain unverified; automated checks do not guarantee broker cancellation. Installer mechanics are unchanged and their tests were not rerun for this application-only release. Close Beta and run the installer to update; saved settings remain separate.

## Beta 20261027-191122-9dcec7c0 — October 27, 2026

- **Workflow responsiveness:** background account refresh reduces submission waits. Stale or invalidated account data still requires refresh. The DOM can seed from available streamed prices; cached chart history can draw while fresh history loads. Watchlist history prefetch is paused in NinjaTrader mode.
- **Chart Risk Buy/Sell:** target markers appear together. Moving a tracked, unfilled Risk limit recalculates quantity against the staged stop, subject to risk checks and available funds. Partly filled entries retain their size; DOM moves and trade-copier follower sizing are unchanged. Chart status explains missing stops and funds caps.
- **Account Details:** More > Account Details shows the selected account summary and positions, plus additional fields supplied by Schwab. Other brokers show their available shared summary fields.
- **Workspace:** watchlist sort field and direction persist between launches; More-menu items are alphabetical.
- **Schwab stop fills:** OCO stop legs, including replacement children, are parsed for filled quantity and price. Stop fills trigger reconciliation when Enable Reconciler is on.

Installer SHA-256:

```text
28b03c9b1ea90cbe9d611fd9a8e567b5d4d4393125cb1e736505448c85ba3f8b
```

[Official download and checksum](https://fastdom.decoglobal.us/download). Unsigned Windows installer, 116,400,120 bytes. Existing saved settings are preserved. The candidate Beta regression gate passed 2,416 tests. Automated checks do not certify every native broker workflow; clean-machine onboarding remains under verification. Installer tests were not rerun for this application-only release.

## Beta 20261026-162226-ca8c2cea — October 26, 2026

- **Chart timeframes:** select a row in Chart Timeframes, use Move Up or Move Down, then Save. The chart dropdown keeps your chosen order.
- **Shutdown reliability:** closing FastDOM uses bounded cleanup, so stalled background services or child windows can no longer block shutdown indefinitely. Cleanup timeouts are logged.
- **Trading safety:** Secure, Bracket, Flatten and Reverse stop when earlier orders cannot be confirmed resolved. Missing order status counts as unresolved, and position direction and quantity are refreshed before replacement orders. Incomplete actions are reported.
- **NinjaTrader:** account discovery follows the connected-account list from the updated bridge, including connected unfunded accounts. Install or repair the bundled bridge, compile and reload it in NinjaTrader, then reconnect. Older bridges keep the previous account filter until upgraded. Trading permissions are unchanged.
- **Alpaca:** switching accounts reconnects streaming and restores quote subscriptions; connection and quote-age indicators refresh correctly.
- **Privacy mode:** shows only the last 3 characters of account numbers and Alpaca API keys. API secrets stay fully hidden.

Installer SHA-256:

```text
139fd7d0f529af571694689f331610a307582f8a221b7dd167af17f7fe65f053
```

Download and checksum are published on the [official download page](https://fastdom.decoglobal.us/download). The installer is unsigned. Existing saved settings are preserved.

## Beta 20261026-004726-eea7c609 — October 26, 2026

The current public installer includes the earlier installation and packaging fixes, a MACD/cumulative-delta chart crash repair, and options-view improvements: readable Levels selection, a responsive visible-strike count and correctly grouped call/put columns.

Installer SHA-256:

```text
a24944c390864f3a3fa78f817c37e42e9967098e0273518fb6026136a4f5c54d
```

Download and checksum are published on the [official download page](https://fastdom.decoglobal.us/download). The installer is unsigned. Newer training lessons can show display improvements not yet in this public installer; their build notes identify that distinction.

## Beta 20261025-150447-934ac48b — October 25, 2026

- Removed owner-specific NinjaTrader account defaults and expired contract mappings from fresh Beta installs.
- Disabled live-account discovery by default for fresh NinjaTrader configurations.
- Included the NinjaTrader bridge and installation instructions.
- Made Beta fallback settings use Simulation and SQLite.
- Improved optional legacy Derby support-code path isolation.
- Clarified local Codex, hosted Help, and browser requirements.
- Strengthened packaging checks for SQLite components, NinjaTrader defaults, and credentials.

Existing saved settings are preserved. Review account permissions and exact contract mappings before connecting.

Validation: 114 focused Beta tests, 88 Developer regression tests, and 13 packaging/isolation tests passed. Isolated installer install/update/uninstall and runtime preview checks passed. These checks do not replace clean-machine acceptance or customer broker onboarding.

Installer SHA-256:

```text
9fccbe0d36f9b4e0d66b13c70067462e6ee6f3d912975891039e61ba68f9335e
```

[Official download and checksum](https://fastdom.decoglobal.us/download)
