# Start here | Welcome and first-session checklist

FastDOM combines order entry, charting, market depth, tape, options context, archives, and optional AI tools in a Windows desktop application. This guide describes the current shared Developer/Beta code. Availability depends on your build, broker, permissions, data subscriptions, and configured services. A visible control does not prove its data source is connected.



## Learn the terminal in this order

1. Read Trading account versus market data before changing connections.

2. Configure your broker. For Schwab, complete both application authorizations; accounts appearing is only the trading half of setup.

3. Confirm the selected account, symbol, position quantity, buying power, and quote timestamp. Compare positions and working orders with the broker's own interface.

4. Open a chart and verify history loads. Enable only a few indicators initially. Open Time & Sales and depth views if your feed supplies those data types.

5. Review order size, hot-button scripts, keyboard bindings, flatten offset, and protection templates before using any live order control. Button labels can be customized and are not a complete order specification.

6. Use Simulation or a broker paper account to learn the controls. Simulation is a practice account kept on this computer: it needs no broker and no login (see "Simulation: a practice account without a broker"). It is not proof of a live broker's fill behavior, market-data entitlements, or supported order combinations.

7. Add optional AI (Codex or Claude Code), audio, SMTP alerts, and archives after the basic connection is working.



## Using this help

Open More > Help. Search matches all words anywhere in a topic, not just its title. For example, search "Schwab chart", "risk stop", or "Camarilla". Home restores all topics. A− and A+ change reading size. Copy topic copies the current article. Ctrl+F focuses search; Escape closes Help. Help is offline and does not connect to a broker, send orders, or invoke AI.



## Three kinds of feature

**Display and analysis:** charts, indicators, Watch, depth, tape, options analytics, Check Trend, Partner, Desk, and Learn primarily present information.



**Manual execution:** DOM clicks, order tickets, hot buttons, keyboard shortcuts, Flatten, Take 1, stop/target changes, and chart order commands can affect real orders immediately.



**Active management:** Manage, explicitly enabled Momentum Swing Auto-Trade, protection reconciliation, and Trade Copier can produce additional order actions. Read their individual topics before enabling them. Squawk is audio narration and uses no AI.



# Setup | Trading account versus market data

The selected broker mode and account own your orders, positions, buying power, and account history. The market-data provider supplies quotes, trades, depth, and other observations. These are separate responsibilities.



## Choosing the data feed for each broker

Each broker uses its own market data unless you choose another feed for it. In Configuration > Brokers > ENABLED BROKERS the box beside each broker's tick box, under "Market data from", holds the choice:

- **Simulation**: Yahoo Finance (the default; no account needed), Schwab, Alpaca, NinjaTrader, or made-up prices.

- **Schwab**: Schwab's own data (the default), Alpaca, or NinjaTrader.

- **Alpaca**: Alpaca's own data (the default), Schwab, or NinjaTrader.

- **NinjaTrader** always uses its own data.

The feed supplies quotes, the order book, time and sales and chart history. Orders, positions and balances always stay with the broker selected in the main window: choosing Alpaca data for Schwab does not send an order to Alpaca. What the chosen feed does not have (market movers, news, company details) still comes from the broker's own data connection where it has them. The feed's provider must be set up: Schwab data needs your Schwab login, Alpaca data the keys of your first Alpaca account, NinjaTrader data the NinjaTrader bridge.

A change to the running broker's feed applies when you press Save, without a restart: the feed in use stays until the new one has connected, and if the new one cannot connect the choice goes back to what it was and the activity log says why. A change for another broker applies the next time you switch to it. The label beside the quote age in the main window names the feed in use: PRIMARY MD (the broker's own), SCHWAB MD, ALPACA MD, NINJA MD, YAHOO MD or MADE-UP PRICES.

Yahoo Finance and made-up prices are offered for Simulation only. Neither has a real bid and ask, and an order that costs real money is never priced from them.

Other data vendors, such as dxFeed, are not available as a feed.

## What NINJA MD changes

NINJA MD is the NinjaTrader feed chosen for another broker (the box beside that broker in Configuration > Brokers > ENABLED BROKERS; it used to be a tick box). It supplies live quotes, native trades, depth, Footprint, and Bookmap from NinjaTrader. It does not move your trading account to NinjaTrader. A Schwab account can remain the order destination while the display consumes Ninja data. Conversely, selecting a different broker changes the trading connection; it is not merely a display preference.



Before every order, read the selected account and symbol. Do not infer the destination from the color of a chart, the open window, or the source of its candles. Futures aliases and contract mappings must refer to the intended contract month.



## Different data can succeed independently

Account access does not prove market-data authorization. Historical candles do not prove a live stream is running. A best bid/ask quote does not prove full Level 2 depth is available. A loaded options chain does not prove native trade classification is available. An archived chart can remain visible after a disconnection.



Use provider labels, timestamps, quote age, and activity messages together. If a panel is blank, identify which data class it needs before repeatedly reconnecting everything. Market closure, a quiet symbol, an entitlement issue, and failed authentication are different conditions.



## Switching brokers

Select the desired enabled broker, allow account discovery to finish, then select the correct account. Confirm positions and buying power again. If switching away and back leaves the account selector empty, stop using execution controls, inspect the activity message, and use that broker's reconnect/setup flow. Existing orders remain a broker concern; a disconnected view is not a cancellation.



# Setup | Simulation: a practice account without a broker

Simulation is a practice account that FastDOM keeps on this computer. It needs no broker account, no keys and no login. No order placed in Simulation leaves FastDOM, and no money is involved.

A new Beta installation starts in Simulation, and the Beta always lists it in the broker box at the top-left of the main window. In other editions tick "Simulation" in Configuration > Brokers > ENABLED BROKERS to list it. The top bar reads SIMULATION while it runs, and the account is named "Simulation practice account — not a brokerage account", number SIM001.

## Where its prices come from

Simulation fills orders from the data feed chosen in the box beside Simulation in Configuration > Brokers > ENABLED BROKERS.

- **Yahoo Finance** (the default) needs no account. Its prices are not continuous. FastDOM sends Yahoo one request every three seconds, and Yahoo itself renews the price of a symbol asked for alone about every ten seconds, and the prices of symbols asked for together only about every five minutes. So the symbol in the main price ladder, the symbols on charts, and every symbol the Simulation account holds or has an order in that can fill now, are asked for alone. The main ladder's symbol does not wait for the others: it is asked for every six to nine seconds, and its price on screen changes about every twelve seconds. The charts and the account's symbols take turns in a third of the requests, nine seconds apart, so the more there are, the less often each is renewed (ten of them: each about every minute and a half; twenty: about every three minutes), and their orders, stops and targets included, fill that much later. The watch list's symbols take turns in the last third: ten of them are each renewed about every minute and a half, thirty about every four and a half minutes; with more they are asked for twenty at a time and show Yahoo's five-minute prices. Right after you put another symbol on the ladder, an order button that needs a price can say LIVE QUOTE UNAVAILABLE for a few seconds: press it again when the price shows. With many charts or positions, use Schwab, Alpaca or NinjaTrader data for Simulation. A symbol Yahoo does not know is asked for again after fifteen minutes. Yahoo has no candles shorter than 1 minute: a chart on a timeframe in seconds stays empty and says so under the picture. Yahoo gives the last price, the day's range and volume and chart history. It gives no bid and ask, no order book, no time and sales, no option chains and no futures. Asked for options on such a feed, More > Options Trader and the option chain say that the data feed in use has no option chains and name the feeds that have them. Its prices may be delayed. Charts reach back 7 days in 1-minute candles, about 59 days in 2- to 30-minute candles, about two years in hourly candles, and many years daily. Yahoo publishes no official service for programs and can change or refuse it at any time: when it does not answer, FastDOM asks less often (after 30 seconds, then one, two, four, eight and fifteen minutes) and the feed light turns red after three failures in a row. FastDOM is not affiliated with Yahoo.

- **Schwab** uses your Schwab login: real-time quotes, the order book, time and sales, charts and option chains from Schwab, with orders filled in the Simulation account. Schwab itself offers no paper account through its trading interface, so this is the way to practise on Schwab's data without sending an order to Schwab.

- **Alpaca** uses the keys of your first Alpaca account for the data.

- **NinjaTrader** uses the NinjaTrader bridge.

- **Made-up prices** move at random around fixed starting values. They are not market prices. Use them to learn the controls when no feed is available; orders then fill at any hour. They have no price history: a chart says so instead of showing past bars.

## How orders fill

- Market, limit, stop, stop-limit and bracket orders (an entry with a stop and a target) on stocks and ETFs, DAY or GTC.

- An order fills in full at the quoted ask (buy) or bid (sell) when its price is reached. On the Yahoo feed, which has no bid and ask, the fill is one cent above (buy) or below (sell) the last price; under one dollar, one hundredth of a cent.

- An order fills only from a price less than two minutes old. With an older price, for example on a closed market or when the feed has stopped, the order waits; the position is still valued at the last price known. Before the open and after the close Yahoo gives its moving price without a time; FastDOM takes it as a price of now, so an extended-hours order fills from it between 04:00 and 20:00 New York time.

- An order fills only during the session it is for: 09:30 to 16:00 New York time, Monday to Friday, or 04:00 to 20:00 for an extended-hours order. Outside it the order waits. These fill hours do not skip market holidays; on a holiday there is no recent price, so nothing fills. On made-up prices orders fill at any hour.

- A DAY order still working at 20:00 New York time is cancelled at the end of the day it is for. A regular-session order placed after 16:00, on a weekend or on a market holiday is for the next trading day: it waits overnight and can fill from 09:30. A DAY limit from the order ticket also works before the open and after the close; placed before 20:00 it is for the same day. A GTC order stays until it fills or you cancel it.

- An order that waits is a working order, not a position: it is listed under Orders in the main window, not in ORDER HISTORY, which shows fills.

- An order that would take the open positions beyond the buying power is rejected when it would fill.

## What Simulation does not show

Simulation results do not show what real orders would have done. There is no queue: a limit order fills as soon as the quote reaches its price, whatever size is quoted. There are no partial fills, no slippage beyond the quoted spread, no commissions or fees, no short-sale borrowing limits, no dividends and no stock splits (a position is not adjusted when a stock splits). Options, option spreads and futures are refused with a message; nothing is placed. It is not a broker's paper account: a broker's own rules, rejections and order types are not reproduced.

## The account

The account starts with 100,000 in cash and buying power of four times its equity (a US day-trading margin account). Set both in Configuration > Brokers > SIMULATION ACCOUNT: the starting balance (1,000 to 100,000,000) applies when the account is reset; buying power (1 to 10 times equity; 1 is a cash account) applies the next time Simulation starts.

Positions, working orders and fills are kept in the file simulation-account.json in FastDOM's data folder and are there again the next time FastDOM starts. Stops and targets work only while FastDOM is running: nothing fills while it is closed. Finished orders are kept for a week and the most recent 20,000 fills. Today's realized profit starts again each New York trading day.

"Reset Simulation account…" removes the positions and orders and starts the account again with the starting balance. It asks first and cannot be undone. Trades already recorded in Performance (broker "Simulation", account SIM001) stay there. Close your positions before a reset: one that is still open stays open in that record, and later trades in the same symbol are then counted together with it. No broker account is affected.

# Onboarding | Schwab: register, create two keys, and connect

Use this walkthrough for a first-time FastDOM installation with your own Schwab brokerage account. You need a developer portal account, two approved applications, and two browser authorizations. Accounts/positions and market data are separate connections: completing only trading will not make charts work.



## 1. Register your developer account

Open https://developer.schwab.com/ and choose account registration. Complete the requested details, then follow the time-sensitive email verification link. Finish registration and sign in to the Developer Portal. If you already have a portal account, use it.



Choose **Individual Developer** on the welcome page and Continue. If you skipped that choice, open Profile, locate Individual Developer, and choose Add Individual Developer Role. Schwab requires a brokerage account for Trader APIs. The developer profile manages API applications; it does not create a brokerage account.



## 2. Request access to the Trader API products

Open API Products and find **Trader API - Individual**. Review Schwab's terms and request access as prompted. Wait until your profile is approved to create apps for the relevant products. An unapproved request is not an error FastDOM can fix. Check the portal for status; approval time is controlled by Schwab.



You need both **Accounts and Trading Production** and **Market Data Production**. The first supplies account access and trading; the second supplies market data. Follow the portal's access prompts for both products.



## 3. Create the trading application

Open Dashboard > Apps > Create App.



![Open the Apps dashboard and click Create App. Existing registrations are hidden in this example.](SchwabPortalCreate.png)



Enter a recognizable application name, for example **TraderApp**. This name is your choice; it is not a credential.



Select **Accounts and Trading Production**. For Callback URL, paste this exact value:



**https://auth.decoglobal.us/fastdom/v1/callback**



Leave **Order Limit** at **120** as shown. Description is optional.



![Trading application: production product, order limit, example name, callback, and Create button.](SchwabPortalTrading.png)



Submit the application. Select the production product, and follow any approval steps shown by Schwab. Do not substitute a sandbox app for a production connection.



## 4. Create the market-data application

Return to Dashboard > Apps > Create App. Use a different descriptive name, for example **MarketDataApp**. Select **Market Data Production** and enter the same callback URL:



**https://auth.decoglobal.us/fastdom/v1/callback**



Leave **Order Limit** at **120** as shown and leave Description blank if you wish.



![Market-data application: create a separate app with the same callback.](SchwabPortalData.png)



Submit. You should now have two separate apps, each with its own Client ID (App Key) and Client Secret. Do not use the trading app's key in the market-data column.



## 5. Check approval and collect the two credential pairs

On Apps, find both applications. In the example dashboard, the usable status is **Ready For Use** and Environment is **Production**. Pending apps may appear under Apps Pending Approval. Wait for approval before attempting the FastDOM connection.



![Both apps must show Ready For Use. Open View Details separately for each credential pair.](SchwabPortalApproved.png)



The approved dashboard uses different example names from the creation forms; match the product, not the example name.



Open **View Details** for each app. Confirm its product and registered callback, then copy its Client ID/App Key and Client Secret into the matching FastDOM fields. Keep the pairs separate. Never send your secret, passwords, access tokens, refresh tokens, or a completed callback URL containing a code to support or include them in screenshots.



## 6. Enter the applications in FastDOM

Open FastDOM application configuration (the gear button), select the Brokers tab, and choose **Set up Schwab applications...**. Use the Accounts and trading column for the trading app and Market data for the data app. Enter each application's name, Client ID, Client secret, and Registered callback URL. Click **Save application setup**.



The two registered callback fields must each equal the URL above, including HTTPS and the full path. Do not add a trailing slash, your Client ID, a query string, or a login authorization code. The same callback handles both apps. This is a FastDOM authorization relay, not a webpage you need to host yourself. A browser visit to the callback alone does not authorize an account.



![FastDOM application setup: example names and the shared callback; credential fields deliberately empty.](SchwabSetupWindow.png)



This is an actual FastDOM screen captured with an empty local profile. Use your own keys in the blank fields. Show values reveals protected fields for review; hide them again before sharing a screen. Browser setup uses local SQLite storage. If Connect is unavailable and the window says Derby, follow your installation's storage setup before proceeding; changing storage does not migrate existing archives.



Each application card reports its own authorization status. Green **Current** means the saved authorization matches that card's keys and remains inside Schwab's seven-day refresh window. Red identifies a missing, expired, unreadable, or key-mismatched authorization. **Renewed** and **Expires** are shown in your local time; reconnect that application before its displayed expiration. The two dates are independent because trading and market data use separate Schwab applications.



## 7. Authorize trading, then market data

From the setup window, click **Connect trading**. Complete Schwab sign-in, identity checks, and account consent in your browser. Wait for FastDOM to confirm the result. Next click **Connect market data** and complete that authorization too.



Alternatively, **Reconnect to Schwab... > Login** guides you through the required connections. Login uses the browser flow; Try automatic sign-in is a separate option that uses saved brokerage sign-in details. The username/password boxes are not where developer keys belong.



![FastDOM reconnect screen: Login opens browser authorization; Open connection setup returns to the two application profiles.](SchwabRecoveryWindow.png)



The introductory page identifies the **Trading Key** or **Market Data Key** about to be authorized. Use Continue if you do not want to wait for its countdown. Seeing a second sign-in is expected: you are authorizing the other application. Finish both flows. A browser callback confirms receipt of an authorization response; the app must still complete the exchange and report the outcome.



Keep FastDOM open while authorizing. If you close the browser before finishing, the default browser cannot reliably tell FastDOM that you closed a tab. Cancel the pending connection in FastDOM or wait for its timeout, then retry the incomplete key. Do not create new keys simply because you closed a tab.



## 8. Verify both halves without placing an order



### Schwab renewal update — November 1, 2026



Availability: included in the November 1 Schwab renewal-status Beta update and the Developer build. See the public download page for the current build identifier.



Each Trading and Market Data application has its own red/green authorization status, Renewed date, and Expires date in local time. Green means the saved authorization matches the saved application details and is inside the locally calculated seven-day refresh window. It does not verify live connectivity or detect revocation at Schwab. These dates describe authorization tokens, not the developer Client ID or secret. Red means reconnect is required or the stored status cannot be verified.



Automatic recovery rechecks Trading and the applicable Schwab Data authorization before sign-in and after each successful renewal. A newly discovered Data-key failure joins the same recovery flow; completed keys are not repeated on retry. When NinjaTrader supplies market data, this check respects that preference. Keep the recovery window open for all required key approvals, then close it after completion so FastDOM reconnects. A healthy Data authorization does not require another browser approval.



If an older Beta renews Trading but does not offer Data, update or use Connect market data in application setup. Verify the correct account, positions, chart history and advancing quotes afterward; account access alone does not establish market-data connectivity. No test order is needed.



Automated regression covers second-key discovery, retry progress and status changes after saving application details. Live expired-key renewal and clean-PC acceptance of this update remain unverified; see the release notes for build-specific test evidence.



Select Schwab Live in the broker box at the top-left of the main window and confirm that an account is selected and positions and buying power load where provided by Schwab. Compare the selected account with the one you approved. This checks the trading connection. The broker box always names what FastDOM is running: a new Beta installation starts on **Simulation** (a practice account; its prices come from Yahoo Finance unless you choose another feed), and connecting your Schwab applications does not switch it; you choose Schwab Live there yourself, and you can choose Simulation again to practise.



Open a chart for a supported stock symbol and press Refresh. History should load without a market-data authentication error. Verify a fresh quote timestamp during the relevant market session. This checks data; an account list alone does not. Market closures and data entitlements can affect what updates. No test order is required for onboarding.



## Troubleshooting

**Accounts load but charts say authentication is unavailable:** check the Market Data Production app and its saved key/secret, then authorize market data. Refreshing a chart cannot supply a missing authorization.



**Callback or redirect error:** compare the portal and FastDOM callback fields character for character. After editing an app, check its status again. Avoid legacy callbacks from another installation.



**Credentials rejected:** verify the product, approval status, and the correct Client ID/secret pairing. If you regenerated a secret, update FastDOM before reconnecting. A rejected or expired authorization needs a new sign-in.



**Another PC stopped connecting:** authorizing the same applications on another installation can affect saved grants. Reconnect the affected installation; do not assume one pair of saved refresh tokens remains valid on every PC. Use separate application pairs for independent installations where Schwab permits them.



**Need help:** contact support@decoglobal.us with the FastDOM version, which key failed, the stage, and a redacted error. Keep credential values and callback codes private.



## Reference and screenshot notes

Portal steps checked October 24, 2026. Schwab can change labels and approval rules. Official references:

https://developer.schwab.com/user-guides

https://developer.schwab.com/user-guides/individual-developer/become-individual-developer

https://developer.schwab.com/products/trader-api--individual

https://developer.schwab.com/user-guides/apis-and-apps/create-an-app



Open **More > Schwab setup guide** for the short, one-step-at-a-time walkthrough. Annotated portal examples show Create App, both application forms, and the approved dashboard with View Details highlighted. The private credential-details screen is intentionally omitted. Click any screenshot to enlarge it. Example app names may differ between screenshots; use your own applications and credentials.



# Setup | Schwab: two applications and first connection

FastDOM uses separate Schwab developer applications for **Accounts and Trading Production** and **Market Data Production**. You supply your own application credentials. Your brokerage username/password and your developer client ID/secret serve different purposes and are not interchangeable.



## Before entering details

Have both applications approved and usable in your Schwab Developer Portal. For each, identify its application name, client ID, client secret, and registered callback URL. The callback must match the relay callback expected by the FastDOM connection flow and registered with Schwab. Use the deployment's supplied callback; do not invent a different URL or copy credentials from another user. Provider approval and access are prerequisites outside FastDOM.



## Set up the application profiles

1. Open the main configuration gear, then Brokers > Set up Schwab applications.

2. Fill the Accounts and trading column using the trading application's details.

3. Fill the Market data column using the data application's details. Keep the two profiles separate.

4. Select Save application setup. Show values can reveal saved fields for checking; keep that view private.

5. Use Connect trading and complete Schwab sign-in, any verification, account selection, and approval in the browser.

6. Use Connect market data and complete its separate approval. The general Login recovery flow can guide you through both sequentially.

7. Return to FastDOM and wait for the application to validate/apply the authorization. A browser callback message alone is not proof that account discovery or market-data requests succeeded.



## Acceptance checks

Select Schwab Live and your intended account. Confirm positions and buying power. Open Chart, select a supported symbol, and press Refresh. Confirm history and current quotes both work. A successful account list with "market-data authentication is unavailable" means the data side still needs attention.



The SQLite setup stores protected application profiles and tokens for the current Windows user. Copying protected token files to another Windows user or computer is not a supported substitute for signing in there. After Windows is reinstalled, or the FastDOM folder is moved to another PC or Windows account, the saved keys, authorizations, and remembered sign-in can no longer be read. The setup window then says the keys were protected by a different Windows sign-in, shows empty fields, and marks each authorization red: enter both applications again from the Schwab Developer Portal, select Save application setup, and connect each one. In Schwab Live mode FastDOM treats such an unreadable authorization as a missing sign-in and shows the sign-in prompt at start, the same as on a new installation; an authorization that was waiting to be applied is discarded instead of stopping the start. Never share client secrets, token stores, or screenshots with revealed fields.



# Setup | Schwab: Login, reconnect, and browser cancellation

Open Configuration > Brokers > Reconnect to Schwab when authorization needs attention. **Login** uses the browser flow. **Try automatic sign-in** uses saved sign-in details when available. **Open connection setup** edits the developer application profiles. **Close** dismisses the recovery window; use **Cancel sign-in** for an in-progress attempt when offered.

Schwab ends a sign-in after seven days. If that happens while FastDOM is running, a message says **Your Schwab sign-in has expired** at that moment (in the activity log, and as a notice repeated every two minutes until you sign in again); at the next start the "Schwab connection needs attention" window opens as before. The message is deliberately not a dialog, so it cannot take keys or clicks from the main window while you may still be managing a position. While the sign-in is refused, FastDOM asks Schwab again at most once a minute instead of on every request; signing in ends that at once. A button that fails in that time because Schwab's account or order list could not be read says why, for example **BUY/COVER 50% FAILED for SOXL: Schwab account snapshot is unavailable. Your Schwab sign-in has expired. Sign in again: Configuration > Brokers > Reconnect to Schwab.** The log records the refusal once, with the HTTP status and Schwab's error code and nothing else of its answer.



## Why two logins appear

Trading and market data have independent OAuth approvals. The introduction page identifies the Trading Key first. After its approval, the next introduction identifies the Market Data Key. Continue manually or let the introduction's countdown advance. This is a second permission grant, not necessarily a failure of the first login. Finish both.



## Automatic sign-in

The remember option stores brokerage sign-in details securely for this Windows user and is selected by default when no saved sign-in exists. With it selected, the username and password in the boxes are saved when you press **Login** or **Try automatic sign-in**, so after signing in once the boxes are filled in and the next sign-in can be automatic. Clear it before signing in if you do not want the credentials retained; a sign-in saved earlier is then forgotten. A new Windows PC, or Windows installed again on the same PC, cannot read credentials protected before, so enter them once on each installation. Automatic sign-in attempts recognized forms and approval steps. Identity verification, account selection, a changed Schwab page, or a rejected password can still need your intervention. Do not confuse these brokerage fields with developer API credentials. Saving a password does not permanently authorize either API application.



On a new PC, Schwab may require the browser profile to establish device trust. Complete identity verification in the visible automatic browser when Schwab offers it. If Schwab instead reports **Login is temporarily unavailable** or blocks the request, FastDOM stops without submitting the credentials again and opens the same dedicated profile without automation. The repair launch uses Schwab's normal client sign-in page and disables extensions and developer tools so browser add-ons, a restored diagnostic panel, or a reused internal gateway page cannot leave the sign-in surface blank. Sign in manually there, complete any 2FA, reach your Schwab account, and close that browser. Then select **Try automatic sign-in** again. You can start the same recovery at any time with **Trust / repair sign-in browser**. This profile is stored outside the application folder and is preserved across FastDOM updates; FastDOM never copies your normal Chrome profile or the Token Renewal profile.



## If you close the browser

A system browser may reuse an existing process or tab; FastDOM cannot always reliably detect that you closed only the authorization tab. An application status saying "opening" or "complete approval there" may therefore outlast the tab. Cancel the pending attempt in FastDOM and start a new one rather than assuming the account is connected. If the UI remains stuck, record the step and status for support.



## Invalid or expired saved tokens

When Schwab rejects a refresh token, a new interactive authorization is needed. Repeated Refresh clicks cannot repair a revoked grant. Signing in on another installation with the same developer applications can coincide with invalidating older saved grants; do not assume authorizations on two computers are independent. Verify each installation after a new approval and avoid repeated alternating logins while diagnosing.



If the browser says the authorization response was received but the recovery window has closed, inspect FastDOM's account selector, chart, and activity log. The callback acknowledges delivery, not the final result of every service.



# Setup | Alpaca accounts and paper/live selection

Open Configuration > Brokers and enable Alpaca. Each account row has its own API key, secret, name, and Paper setting. Paper determines which Alpaca trading endpoint that row uses. The account dropdown determines which configured account you trade.

FastDOM connects all configured Alpaca accounts at the same time, each with its own keys, so an order, a change or a cancel always goes to the account it belongs to and the Trade Copier can work between them. Choosing another account in the dropdown needs no new sign-in; Alpaca's prices and option chains then use the keys of that account. Connected and Disconnected are about the selected account. A row that you add or edit while Alpaca is running is used after you switch to another broker and back, or after the next start of FastDOM.



## Setup procedure

1. Obtain the credentials for the intended paper or live account from Alpaca. Keep paper and live keys distinct.

2. Add an account row with a recognizable name, matching credentials, and the correct Paper checkbox.

3. Save configuration and select Alpaca in the broker switcher.

4. Choose the account and verify its balance, positions, and buying power before trading.

5. Load a chart and inspect quote age. Data coverage is independent of whether account access succeeds.



Do not interpret the word Alpaca alone as paper mode. Inspect the account row and selected account. Removing a configuration row removes that local connection choice; it does not close broker positions or cancel orders.



## Extended hours and data

Limit orders on stocks from the ladder and the order ticket work before the open and after the close as well as in regular hours. A market order or a stop does not: the broker takes those for regular hours only. The installed adapter and your account/data permissions determine symbol and data coverage; do not assume all-exchange depth from a top-of-book quote.



When the internet goes away, prices stand still, the quote age keeps counting and the broker box at the top turns red; pointing at it shows DISCONNECTED. FastDOM connects to Alpaca again by itself, usually within a minute after the internet is back, and open charts fill in the bars they missed. Only when Alpaca refuses the keys or the data plan does it stop trying: correct them and restart FastDOM.

Alpaca allows 200 requests a minute for each account, readings and orders together. Normal trading stays well below that. When they are nearly used up, after many orders within a minute, FastDOM sends your orders and cancels first and lets its own readings wait, so the position and the order list can be a few seconds late. Nothing needs to be done.

If a connection fails, check the selected account's paper/live flag and credentials first. If trading works but charts do not, inspect the market-data path separately. When using NINJA MD, verify the Ninja bridge and instrument mapping in addition to Alpaca account health.






# Setup | NinjaTrader bridge, feeds, and futures mappings

FastDOM connects to NinjaTrader through its bridge. NinjaTrader must be running with the required bridge installed and an appropriate data/account connection active. Enabling NinjaTrader in FastDOM alone does not start an external data subscription.



## Connection procedure

1. Install and open NinjaTrader 8 once, then close it. In FastDOM Configuration > Brokers, choose **Install / repair NinjaTrader bridge…**. Select the NinjaTrader user-data folder containing `bin\Custom` and install. Redirected Documents folders are supported. An existing bridge source is backed up under `FastDOM-Bridge-Backups` before replacement. If NinjaTrader is not installed yet, return to this option later. The FastDOM installer's optional final-page checkbox opens the same setup window. In NinjaTrader, open New > NinjaScript Editor, press F5 to compile, resolve any errors, then restart NinjaTrader. The setup window also opens the bundled source and guide for manual use.

2. Start NinjaTrader and connect the desired live, simulation, or playback account/data feed.

3. In FastDOM Configuration > Brokers, enable NinjaTrader and check the bridge URL and default account. Reconnect after changing the bridge URL.

4. Review allowed accounts. "Allow ALL live accounts" broadens access; when it is off, the allowed list matters. A familiar default name is not proof that the selected account is simulated.

5. Check symbol-to-instrument mappings in the NinjaTrader configuration. A root such as /MNQ must resolve to the contract you intend to trade. Review these mappings when contracts roll.

   In NinjaTrader mode the DOM header shows the contract month the selected futures symbol routes to, for example NQ 12-26, and lists the coming months. Picking another month sends that symbol's orders and data to it from then on; the Activity log records the change. A month that is earlier than NinjaTrader's own front month is moved forward automatically when FastDOM connects; a month you picked yourself in this session is left alone. A month that has stopped trading is not offered, also when NinjaTrader is not running and FastDOM lists the months from its own calendar. The month in effect is always shown, even after it has stopped trading, so the header never hides where orders go.

   The list holds the months NinjaTrader itself has for that symbol. If the installed add-on cannot list them, FastDOM shows its own calendar.

   **Futures on single stocks** trade the same way as /MNQ. There are up to three contracts on one stock, and they differ only in size:

   - **Micro**, X and the ticker, for example /XTSLA: 10 shares. A $1 move is $10.
   - **Standard**, S and the ticker, for example /STSLA: 100 shares. A $1 move is $100.
   - **Perpetual**, the ticker and -PERP without a slash, for example TSLA-PERP: one hundredth of a share. A $1 move is 1 cent, so 100 contracts are one share. It has no expiry, so no month is shown.

   These are NinjaTrader's own names with a slash in front of the two that expire. Only these names work: /TSLA does not say which size is meant, so it shows no prices, sends no order, and FastDOM names the contracts to use instead. TSLA without the slash is the stock. The exchange fills short tickers with zeros, and the zeros are part of the name (/XMU00, /SAMD0). A five-letter ticker is cut to its first four letters: Alphabet (GOOGL) is /SGOOG and /XGOOG, Comcast (CMCSA) is /SCMCS. The perpetual keeps the whole ticker (GOOGL-PERP). When one of these opens, the Activity log says how many shares one contract is and names the other sizes. Risk Buy, Risk Sell, dollar amounts, profit and loss and exposure all count the contract at that size.

   The micro and standard contracts expire every quarter and are settled in cash; no shares are delivered. Not every account may trade every contract: NinjaTrader or the prop firm sets a position limit for each, which can be zero, and a contract without prices on your connection shows no quotes. Many of these contracts trade only a few times a day, so look at the bid and ask before using a market order.

   **Dollar value of a contract.** FastDOM knows the value of one point for the common futures and asks NinjaTrader for any other when you open or hold it. If nobody can supply it, Risk Buy, Risk Sell and dollar amounts send nothing and say so; an order for a number of contracts still works.

   A change of month is a change of instrument, although the symbol keeps its name. When the month changes, by your pick or by the automatic roll, FastDOM discards every candle it holds, takes no price into a chart until that chart has loaded again, and reloads the open charts and Watch tiles from the new month. A quote, print, book or history answer that NinjaTrader was still preparing for the previous month is not shown under the symbol. Chart drawings, support and resistance zones and trendline checks are rebuilt as after a change of data source.

   Two months of one root trade at different prices; in December 2026, March NQ traded about 300 points above December. Before NinjaTrader's roll date it can return the earlier month's bars as the history of the later month, so a chart of the later month may show the earlier month's history followed by a step to the later month's live prices. That history is NinjaTrader's; FastDOM draws what it returns.

6. Select the account, or for market data only choose the NinjaTrader feed (NINJA MD) in the box beside the broker you trade in Configuration > Brokers > ENABLED BROKERS. Verify quote timestamps, depth levels, and actual prints.



## Order confirmations with NinjaTrader

NinjaTrader acknowledges that it received an order before it accepts it, so FastDOM waits for NinjaTrader's own order state before reporting a result.

- **New orders** show SENT until NinjaTrader reports them working, filled or rejected. If the answer is lost or times out, the order shows UNKNOWN. FastDOM does not send it again; check the order in NinjaTrader.
- **Changes to a working order** (price or quantity, including Reconciler resizes and dragging a stop) are reported as done only after NinjaTrader shows the new terms, within about four seconds. Otherwise the message says the replacement is not confirmed and no retry is sent.
- **After an unconfirmed change**, FastDOM holds further changes to that one order, even after a restart, until NinjaTrader shows the intended terms, shows that it refused the change, or the order is finished. This prevents a duplicate change if the first one was only delayed. Other orders and new entries are not affected. To get past it, look at the order and any rejection in NinjaTrader and manage that order there.
- **A change NinjaTrader refuses** (for example a quantity past the account's maximum order quantity) is reported at once: "NinjaTrader refused the change; the order is unchanged at quantity N", followed by NinjaTrader's reason. The order is not held: it can be moved, resized or cancelled again straight away.
- **Cancellations** are confirmed against NinjaTrader's order state as well, including when NinjaTrader gives the order a new native ID.
- **Buying while short**: a buy that fits inside the current short position in the same contract is sent as Buy to Cover. This is a classification of the order, not a guarantee that it only reduces the position, and it does not exempt the order from the account's limits.
- **Rejection reasons**: with the current bridge, FastDOM shows the reason NinjaTrader gives for a rejected order. With an older bridge it says the native reason is unavailable; install the bridge again from Configuration > Brokers, recompile in NinjaTrader (NinjaScript Editor, F5) and restart NinjaTrader.

An account's maximum order or position quantity is enforced by the broker. A rejected resize or buy near that limit is the limit working, not a FastDOM fault; see PROTECTION INCOMPLETE under the Reconciler.



## Depth versus tape

Bookmap and L2 tools need market depth. Footprint needs native executions with bid/ask classification. A connection that supplies one may not supply the other. The bridge's feed must be active, the instrument subscribed, and the upstream entitlement available.



If NinjaTrader's trade feed stops delivering prints while prices keep moving (this can happen after NinjaTrader restarts while its price feed is still connecting), the bridge detects it. It records trades from price updates in the meantime and restarts the trade feed automatically, at most every 30 seconds. If restarts keep happening, check NinjaTrader's data connection. The account list shows only accounts NinjaTrader currently reports as connected, including connected accounts with no balance. After installing a new bridge version, recompile it in NinjaTrader (NinjaScript Editor, F5) and restart NinjaTrader before expecting the new behavior.



Never fix an empty display by guessing a different contract while a position is open. Identify the broker's exact instrument name and compare it with the configured alias. Different contract months are different instruments, even when their root names match.



# Setup | Optional AI: choose Codex or Claude Code, installation and models

FastDOM's AI features use a command-line tool installed on the same Windows environment, signed in with your own account. You choose which one in **Configuration > General > AI PROVIDER**: **Codex (OpenAI)** or **Claude Code (Anthropic)**. FastDOM does not bundle a model locally or provide a shared account. A model name in a selector is a requested model identifier, not proof that the software is installed or authenticated.



## Choose the provider

1. Open Configuration > General and find AI PROVIDER.

2. Select Codex or Claude Code.

**Model.** Under the provider choice, **Model** sets the model every AI feature of that provider uses; Claude Code and Codex each keep their own choice. Local Ask FastDOM help is the exception: it always uses the CLI's own default. "The CLI's own default" uses whatever the CLI itself is set to. A window with its own model box (chart, Market Desk, Trading Partner, Trade Review) can choose another model for itself. The chart's box shows the model in use and nothing else: the model chosen here, until you pick another one in the chart. Pick the Configuration model again in the chart and the chart follows Configuration again. A chart remembers its own choice; the other windows start each time on the global model. Use this to move off a model whose usage limit you have reached.

3. Use **Validate installation** to check that the selected tool is installed and signed in. It shows Ready or Not ready, the reason, and the tool's location. It sends no AI request.

4. Select Save. From then on every AI feature uses that provider: Check Trend, Manage, Trading Partner, Market Desk, Learn, the Options Trader AI score and recommendations, and local Ask FastDOM help. There is no per-feature mix.



Switching provider does not change what the features are allowed to do. Both run read-only, and Manage still sends every protection change through the normal order checks. Most features give the model no tools. A few let it search the web and read public pages: Create with AI in Watchlists when the request is not a Finviz screen, Ask in Financials, Analyze shortlist in Movers, and the Options Trader while "Web research (Fed policy, current developments)" is ticked (it is ticked by default). A model saved for one provider is not sent to the other: after switching, reopen AI windows or start the next Partner/Desk request to refresh their model controls. An in-flight request retains its original provider. Active Manage keeps its original provider, CLI path and model until you disengage and start it again.



## Set up Codex

1. Use **Download Codex desktop** in the AI setup window to open https://chatgpt.com/download/ (Codex is now part of the ChatGPT desktop app). Alternatively, **CLI install instructions** opens https://developers.openai.com/codex/cli/.

2. Follow the current installation instructions there for your environment. Install the CLI in an environment FastDOM can launch; a CLI available only inside a separate WSL shell is not automatically a native Windows executable.

3. Open a terminal under the same Windows user and run codex login, then complete the supported sign-in flow.

4. Return to FastDOM and choose Check again (or Validate installation). If the CLI was just installed and is still missing, restart FastDOM so it receives the updated PATH.



## Set up Claude Code

1. With Claude Code selected, the AI setup window's **Claude Code install instructions** opens https://code.claude.com/docs/en/setup. Follow the Windows instructions there.

2. Open a terminal under the same Windows user and run claude auth login, then complete the sign-in flow with your own Claude account or subscription.

3. Return to FastDOM and choose Check again (or Validate installation). FastDOM finds claude.exe on PATH, next to an npm installation, or in the native installer's location. If it was just installed and is still missing, restart FastDOM.

4. Claude model choices are sonnet, opus, haiku, and fable (each uses the current model of that tier), plus the model set in your Claude settings if you have one.



FastDOM runs Claude Code without your personal Claude settings, hooks, plugins, MCP servers, or tools, so your own Claude Code customizations do not apply inside FastDOM.



## Readiness states

Missing means the CLI was not found. Sign-in required means an account login is needed. Unavailable means it could not start or complete the readiness check. Ready means the preflight succeeded; a later request can still fail because of account limits, connectivity, or unavailable model access.



Check Trend, starting Manage Position, Trading Partner, Market Desk, and Learn open the same setup dialog when the selected provider is not ready. Your question stays in Market Desk so you can retry after setup. Finishing setup does not automatically start an analysis or a position-management lifecycle; retry the AI action yourself. Ask FastDOM's Automatic/hosted support routing is separate and remains available without a local provider.



The chart MODEL selection applies to chart AI functions such as Check Trend and Manage. Do not assume it controls every separate AI service. Squawk uses local rules and Windows speech, no AI.



## Data and access

AI analysis can send the supplied market/account context and your question through the selected provider. Do not enter passwords or developer secrets into prompts. Account availability, usage limits, and external service terms are controlled by the provider. Optional AI is not required for ordinary charting and manual trading.



FastDOM reuses the selected CLI's existing sign-in, which is why you may not see another login prompt. A supported account-plan login can use that plan's allowance without entering a separate API key in FastDOM. This is not unlimited or guaranteed free usage: API-key or other metered authentication can incur separate charges. Check authentication, allowances and permitted usage with your provider. FastDOM does not display your complete provider billing balance. Official authentication guidance: https://learn.chatgpt.com/docs/auth and https://code.claude.com/docs/en/authentication.



# Setup | Installation, editions, updates, and local data

Developer and Free Beta are built from shared source with separate edition behavior. Developer is unrestricted by the Beta activation service. Beta uses its activation/access status. A shared source fix affects an edition only after that edition is rebuilt and distributed.



## Installing or updating

Use the intended release installer from the official FastDOM distribution page. Check the publisher/release information and follow the supplied unsigned-build instructions if the package is explicitly labeled unsigned. Do not assume a Beta installer is an update to a separate Developer deployment. Close the intended application before updating and verify which shortcut you launch afterward.



A new upload does not itself prove that an already installed copy has updated. Compare the release information and actual installation you launched. If a fix appears absent, report the installed edition/build and the shortcut used.



## Activation versus broker login

Beta activation controls access to FastDOM features; it does not log you into Schwab, Alpaca, NinjaTrader, Codex, or Claude Code. The activation record is protected for the Windows sign-in that created it. If Windows can no longer read it (a migrated or reset Windows profile), FastDOM treats it as a new installation: it registers again and the activation service decides its access, exactly as after a fresh install. The Ask FastDOM help identity behaves the same way. An Active Beta can still have expired broker authorization. A successful broker login does not override an application access restriction. Follow the status shown by your build rather than assuming a fixed trial duration.



## Local files

Runtime settings, workspace layouts, archives, logs, and protected authentication are separate data categories. Their resolved locations depend on the installation and configuration. Do not assume every edition uses one universal AppData directory. Storage settings show the selected archive provider and SQLite path; a relative path is resolved against that installation's configuration folder.



Never copy example configuration files over working personal settings. Never distribute your live configuration, authentication store, or archive as part of an installer. For a new computer, configure and authorize it as a new installation.



# Setup | Storage: SQLite, Derby, and the preview window

Open Configuration > Storage > Choose database to inspect the archive provider. Beta uses SQLite only, with native Schwab authentication; no Derby server, Java, Python, or external token process is required. The Developer edition's window still lists "Derby · existing server": an older arrangement that FastDOM no longer uses, which needs a separately run Derby server. Keep **SQLite · local file** selected. Storage is not a broker account selector. Changing the database does not migrate existing records. **Check SQLite file** opens the chosen file, or creates it when there is none, and **Save for restart** does the same first: a file that cannot be FastDOM's archive (a text file, another program's database, a folder that cannot be made) is refused with the reason, and the previous choice stays.



## Switching providers

Choose the intended provider, review the file path or server configuration, and save for restart. The change takes effect after restart. Switching providers does not import, synchronize, or merge the history in the previous database. Existing records remain where they were collected. If a panel has no historical data afterward, first confirm which archive it is reading.



For SQLite, Check SQLite file validates the configured file path. It is not a complete test of broker authentication, quote streaming, or archive coverage. Protected Schwab credentials use an associated authentication store and are scoped to the Windows user.



## Preview window

A window titled "FastDOM SQLite experiment - isolated storage preview" is launched by the development publisher's storage-preview mode. It is a configuration preview, not the main trading terminal and not a required recurring sign-in step. Close it without saving if you did not intend to change storage, then launch the normal application shortcut.



## Dependencies and limitations

Other archive-dependent views require actual collected records for the requested symbol/time range. Selecting SQLite does not manufacture historic native prints or Level 2 snapshots.



Close the application before deliberate maintenance of its database files. Do not delete an authentication store to troubleshoot an empty chart; first inspect the provider and reconnect status. Include file paths only when needed for support, and never send token contents.



# Workspace | Main window and daily orientation

The top bar selects the trading broker, symbol, and account, and names the market-data feed in use beside the quote age (PRIMARY MD, NINJA MD, SCHWAB MD, ALPACA MD, YAHOO MD or MADE-UP PRICES; chosen beside each broker in Configuration > Brokers). It also shows account buying power and opens Configuration, Chart, Orders, OPT, and More. The account positions area, DOM, order ticket, hot buttons, watchlist, and activity log serve different jobs.



## Read the screen in this order

**Broker/account:** establishes the order destination. **Symbol:** establishes the instrument. **Position:** establishes whether an action would open, add, reduce, or reverse exposure. **Quote/age:** establishes whether displayed prices are current. **Size and risk:** establish the inputs used by the selected execution control.

**Changing the symbol:** click the symbol box and type. Every click on the box selects the whole symbol, so the first key replaces it; there is no need to double-click or delete the old one. Press Enter to load. To change one character instead of retyping, move the caret with the arrow keys, Home or End. The symbol boxes in the Chart, FootPrint, options chain, Options Trader, Partner, Pulse, Financials, SpotGamma, L2 Heat and BookMap windows behave the same way.



The position list shows account holdings; the DOM's position summary concerns the current symbol. Day P/L, realized P/L, and open/unrealized P/L are different measures. Once the position in the current symbol is closed, its Day P/L is what that symbol made or lost today, the last sale included. They can also differ from a broker's reporting convention or update cadence. A blank value is not necessarily zero. FEES TODAY, at the right of the ORDER HISTORY title, is what the broker charged for today's fills in the selected account; it is not taken out of any P/L figure and is missing when the broker reported no fees. The FEE column of ORDER HISTORY shows the charge of each row's fill; a dash there means the broker has reported none for that fill.

**AVG COST** in the position list is the broker's average price for the whole open position, blended across every add (per share; per share of premium for an option). Open P/L is measured from this price. Hover the value for the unrounded average and the total cost basis; for a futures position the hover gives the notional value at that price instead. A dash means the broker did not report an average. It is the broker's trade average, not a tax-lot basis: wash-sale and other tax adjustments are not included.

AVG COST shows two decimal places for stocks and options (four under a dollar). A futures contract quoted more finely is shown to the places of its tick (a Treasury note at 1/64, copper at 0.0005), and a futures product FastDOM has no tick on file for, such as a currency future, is shown with up to six places.



## Navigation

Chart opens a separate chart. Orders displays working orders. OPT opens the options chain. More contains Account Details, Alerts, Watch, Watchlists, L2 Heat, BookMap, FootPrint, Time & Sales, News, Movers, Market, Scan, Quick scans, Quick scans group, Options Trader, Partner, Desk, Earnings, Economic Calendar, Financials, Portfolios, Performance, Margin, Pulse, Trade Copier, SpotGamma and Learn; below a line it holds Schwab setup guide, Report a problem, Help, and About. Account Details shows the selected account's balances, buying power and margin, today's P/L and its positions in one window, followed by every further field Schwab reports; Refresh reads them again. Under Realized P/L it lists Commissions & Fees: what the broker charged for today's fills, not taken out of the result, and a dash when the broker reported none.




The main configuration gear controls application settings. The hot-buttons gear controls actions and their keyboard assignments. Indicator gears inside a chart control the indicator's parameters, not broker configuration.



## Status and activity

The status line gives a concise current message; the timestamped activity log provides context such as subscription, authentication, order result, or analysis failure. A request being sent is not the same as a confirmed fill. Use Orders and the broker's own order state to resolve uncertainty.

## Zooming the main window



The three cyan Zoom buttons at the right end of the status line, just above the activity log, make the whole main window smaller (−) or larger (+), from 70% to 130% in 5% steps. The middle button shows the current zoom; click it to return to 100%. Ctrl − and Ctrl + do the same, and Ctrl 0 returns to 100%. Everything scales together, so controls keep their positions relative to each other, and the window can become narrower than its normal minimum, which leaves room for a chart on a smaller monitor. The window's height follows the zoom so the same content stays visible. The setting is saved with the window layout on each PC. Only the main window zooms; charts and other windows resize freely as before. Tooltips, and some menus and dropdowns that open as separate pop-ups, may appear at normal size.



# Workspace | Linking, Watch, watchlists, and saved layouts

The small watchlist in the main window is a symbol list with price/change information. Use its add/remove controls and sortable headings. A chart's star adds its symbol to this watchlist. Removing a symbol from a watchlist does not cancel its orders or close its position.



## Named watchlists

While a window searches, loads or waits for the AI, a word such as **Loading**, **Searching** or **AI working** and three pulsing dots stand right after the page name at the top. The place is the same in every window: Watchlists, Desk, Partner, Options Trader, the options chain, Financials, News, Learn, Performance, SpotGamma, Economic Calendar, Movers, Screener, Earnings, Market, Portfolios, Trading Controls and the FastDOM Assistant. Refreshes that run by themselves in the background do not show it. The indicator disappears when the request completes, fails, or is cancelled. It indicates activity, not a percentage-complete estimate.



Open **More > Watchlists**, enter a name, and choose **Add**. Each saved list appears in its own column showing the symbol and company name with the usual add/remove controls; the manager holds no quote subscriptions, so lists can be large without using streaming capacity. **Pop out** opens a linked copy in a separate window with last price and change; quotes stream only while a pop-out is open, and edits to its symbols also update the list in the manager. Company names are looked up once per list from a quote snapshot (Schwab provides them) and saved with the list. **Delete**, beside **Pop out**, removes the saved list and closes its linked windows. Closing the manager leaves open pop-outs running; closing the last pop-out stops that list's quote subscriptions. Names and symbols are saved, but named pop-out windows are not automatically restored at startup.



Named watchlists display quotes without collecting footprint history. Only the current DOM symbol and the main DOM watchlist are eligible for footprint accumulation. Selecting a named-list symbol into the DOM makes it eligible while it is the DOM symbol.



**Create with AI:** describe your criteria in the Watchlists window and choose **Create with AI**. Screening requests use the same deterministic Finviz workflow in Watchlists and Market Desk. The AI translates your request into a query; FastDOM validates the selected filters against Finviz's current catalog, constructs the URL, checks that the site applied the filters and sorting, and retrieves the result pages directly. Alternatives in a request ("technology or energy") are run as one screen each, about five seconds for each, and joined: every stock once, in the order you asked for. If Finviz gives no order for the joined list, the saved research says that the order holds within each kind only. If the AI's query cannot be used, it is asked once more with the exact reason. Stock and ETF universes are separate. Default retrieval is up to 1,000 results; ask for fewer to limit the list. The saved research shows Finviz's total, retrieved count, pagination, query URL and interpretation. A limit is explicitly reported, never treated as complete coverage. Research may take several minutes; **Cancel research** or closing the window cancels the request without creating a list. No results or a failed request creates no list. Duplicate generated names receive a numbered suffix.



The AI starts with a curated research directory: **Finviz, Stock Analysis, Yahoo Finance, Nasdaq and TradingView** for screening/data, and **SEC EDGAR and official company investor-relations pages** for reported results and company evidence. It queries relevant sites directly or through domain-scoped search, then reads the source pages. Broader web search supplements specific gaps; the AI must identify those gaps and supplemental sources. Conflicting periods or definitions must be resolved before a stock qualifies.



Finviz's public filter choices, grouped options, signals, sorting and results views are cataloged with free/Elite distinctions. Unsupported or paid choices are rejected rather than silently ignored. A failed deterministic screen does not fall back to random web-search matches. General research with no applicable Finviz screen retains the curated web-research path and its 25-stock limit. Parsed Finviz rows, not AI-written ticker suggestions, determine a screen's membership. The same request/model reuses its interpreted plan for ten minutes across Desk and Watchlists; each execution retrieves fresh results, so moving markets can change membership.



**Supplemental numeric checks:** When a stock/ADR request includes criteria the free Finviz filters cannot establish, the model can select one additional public source: **Stock Analysis** for fundamental fields such as Piotroski F-Score or free cash flow after stock-based compensation, or **TradingView** for explicit indicator timeframes such as one-hour SMA/RSI. The application retrieves the values and applies validated numeric comparisons itself. It preserves Finviz order, checks up to 1,000 Finviz candidates, then applies your requested final list size. Ask for a count and ranking, for example "up to 20, highest relative volume first." A cap of 1,000 candidates can leave wider coverage incomplete.

Supplementation narrows Finviz candidates; it does not silently replace the universe with another site's stock suggestions. The saved research reports the source, numeric comparisons, matching count, missing symbols/values, and delayed-data indicators when available. Missing data is unverified and excluded, never treated as zero. Source coverage, dates and definitions can differ. Paid Stock Analysis fields, unsupported comparisons and mixed-timeframe field comparisons are rejected. This first integration supports one supplemental source per request and US stocks/ADRs only; ETFs, historical crossover events, confirmed wedge breakouts, news/theme judgments and cross-source OR queries may remain unverified. The supplemental catalog records more website capabilities than this numeric execution path supports. A failed selected supplemental request fails the whole research request without saving a partial list.

**Last research / sources** reopens the latest completed report in this window, including an empty result. When no stocks remain, the status identifies Finviz and supplemental counts and missing data. Broad phrases such as "ready to revert" remain unverified rather than requiring an unrequested candlestick pattern. Review all interpreted criteria; candidates are not confirmed reversal signals.

Each generated column has **AI research / sources**, containing the original request, interpreted criteria, model, retrieval/research time, source rows and URLs, and limitations. Finviz data and pattern classifications are not independently audited; retrieval time is not a quote timestamp. Criteria that the chosen filters cannot establish are listed as pending and the list is explicitly named **(candidates)**. For example, **Wedge Down + positive weekly performance** finds falling-wedge/strength candidates but does not itself prove a completed upside breakout. By default, unspecified recent strength means positive one-week performance; small cap means $300 million–$2 billion; positive earnings uses positive trailing P/E. Review the interpretation. Quotes update while the list is open, but the saved screening membership is a snapshot. Research does not access orders or accounts or collect footprint data.



Desk's **Create Screen List** saves the latest Finviz screen into **More > Watchlists**, including its name, symbols, research, and sources. **Create Watchlist** after a general Desk answer saves the current opportunity board into that collection. Repeated names receive a numeric suffix. Use **Pop out** there to open an individual linked watchlist, **Clear** to remove every symbol while keeping the list, or **Delete** to remove the list.



## Watch multi-chart window

More > Watch opens a grid of small charts. Enter a symbol and Add, choose the timeframe/history range, and use Refresh to reload. Each tile has a symbol header and close control. The counter indicates current tiles and the supported capacity (24 symbols). Watch is a scanning layout, not proof that every symbol has authorized historical data. It is read-only: arranging charts never places orders and does not reload history.

A tile shows what you hold in its symbol the way the full chart does: a line at your average entry with the open profit or loss and a badge with the side, shares and entry (for example **LONG +203 @ 134.10**). When the entry lies outside the prices in view, the same information stands in a box at the left edge with an arrow. The working orders are shown as pills, green for a target and red for a stop, and a virtual stop that FastDOM watches as the dashed **S** pill. It is the account selected on the DOM. Nothing in a tile can be dragged or cancelled; click the symbol in the tile's header to open the full chart for that.

All charts and empty slots always fit the window, with no scrolling. Resizing the window scales the tiles; more charts mean smaller tiles. Click a ticker to open its full chart for a larger view.

Arranging the board:

- **Lock layout** keeps the arrangement that is on screen. After that, removing a ticker leaves an empty slot where it was, and the other charts do not shift.
- **Add** fills the selected empty slot, or the first free one. To choose the place, click **+ Add here** on an empty slot and then enter the ticker above. When a locked board is full, Add makes a new row and resizes the whole board to fit. Symbols beyond the 24-chart limit stay in the input box with a message.
- Drag a chart's header onto another chart to swap the two, or onto an empty slot to move it there.
- **Pin** anchors a ticker to its slot and turns Lock on. A pinned chart is not moved by ordinary dragging.
- **Unlock layout** returns to automatic placement in ticker order. When any chart is pinned the button reads **Unlock & unpin all** and also clears every pin.
- **Arrange** removes the empty slots and refits the charts left to right, top to bottom, keeping Lock on. Pinned charts can move and stay pinned in their new slots.
- **Undo arrangement** restores the slots, gaps and lock state from before Arrange. It works only until you next add, remove, pin or move a chart, and it is not kept after the window closes.

The arrangement is saved with the Watch layout and with workspace snapshots. Layouts saved by an older version keep their symbol order and pins.



Move the pointer over a tile's plot to see horizontal and vertical crosshair lines, with the hovered price on the right axis and time along the bottom. These labels describe the pointer location, not the current executable quote.

The ⚒ button in a tile's header, or a right-click on its chart, opens the drawing tools: lines, shapes, arrows, a percentage measure, Fibonacci retracement and text notes (type the note, press **Place note**, then click the chart). **Undo last drawing** and **Clear drawings** end the same list; Escape cancels a tool and Ctrl+Shift+Z undoes the last drawing. A right-click on a tile never opens order actions. Drawings belong to the symbol, so one made on a tile also shows on that symbol's full chart, and the other way round. The dot beside the price is green above the previous close, red below it, and grey when unchanged or when the previous close is not known.



If all tiles show authentication unavailable, troubleshoot the shared history/data connection first. If only one tile fails, check that symbol's format, provider coverage, and timeframe. Changing tile order does not change the main trading account.



## Symbol linking

The chain-link control on a chart follows the main DOM symbol when enabled. Footprint and Pulse also support linking; typing a symbol into those windows unlinks their symbol selection. Read the symbol in each window before interpreting a signal. An unlinked chart can show a different instrument from the main DOM.



## Layout persistence

FastDOM saves supported workspace positions and view state. Restored charts keep their saved indicator choices; changing default indicators affects newly opened charts rather than necessarily changing every restored chart. The application saves workspace state during normal shutdown, so allow it to finish closing.



If a window restores in the wrong position, note whether monitors, scaling, or maximized state changed. Report the affected window and whether it was closed individually or as part of full shutdown. Do not replace a workspace file with an example file as a first troubleshooting step.



# Workspace | Replay: a past session in the DOM and charts

Click **R** in the DOM header, just before **More**. Choose a day in the previous month, the start and end time in New York time, the symbols, the chart timeframe, the starting balance, the buying power, the speed and the data source, then click **Download and start playback**. The data is downloaded and kept; no file has to be imported.

Replay is a state of FastDOM itself. No second window opens: the main DOM and every open chart switch to the downloaded session where they are.

## How to tell that a replay is running

- **R** is amber.
- The main window's title starts with **REPLAY - SIMULATED**, and each chart has a gold border and the same words in its title.
- The trading mode reads **REPLAY — SIMULATED** and the account box reads **REPLAY — virtual account**; its account number starts with **PLAYBACK-**.
- A small bar titled **REPLAY** is open over the DOM. It shows the replay's date and time and holds the play controls.

## The replay control

The **REPLAY** bar opens over the DOM when a replay starts and closes when it ends. Drag it by its title or any empty part to move it; FastDOM remembers the place for the next replay. Clicking it does not take the keyboard away from the DOM, so hotkeys keep working.

- **Play / Pause** is the button with the triangle: it starts the replay clock. While the replay plays it shows two bars and pauses it.
- **− 10× +** is the speed, from 0.25× to 100× real time. It starts at the speed entered in the setup window and can be changed while the replay plays.
- **+1m** and **+5m** move forward. Everything in between is applied at once: the charts get the candles, and orders that would have filled on the way are filled. Stops that FastDOM itself watches (virtual stops, trailing stops) see only the price at the new time, not the prices in between. Before 26 December 2026 open charts stood still after a move forward, and their buttons used the price of the time before it, until the replay was moved back.
- **−1m**, **−5m** and **Start** move back. **Moving back starts the virtual account again**: flat, the starting balance, no orders and no fills. Trailing and virtual stops armed in the replay are switched off. The charts show the session up to the new time.
- **The slider** is the whole session from start to end. Drag the handle, or click on the line, to move there. Forward and back behave as above.
- Under the slider: the replay's date and time in this PC's time zone and, on the right, **Playing**, **Paused**, **Moving…** or **Ended**.

A move keeps the replay paused or playing as it was. At the end of the session **Play** and the forward buttons are off: move back to trade the session again, or click **R** to leave.

In a tick session a long move takes time, because every tick on the way is applied: about 3 seconds for each million ticks. A move back is worked out from the start of the session, so late in a busy day it can take 10 seconds or more. The bar shows **Moving…** until the clock is there. Minute sessions move at once.

## Trading in a replay

- Use the DOM and the chart order controls as usual. Orders, positions, cash, buying power and P&L are simulated on the virtual account. No replay order is sent to a broker.
- The virtual account trades on intraday margin. Its open positions may total its equity (the starting balance plus or minus profit and loss, that of open positions included) times **Buying power** in the setup window. The default is 4, as in a US day-trading margin account: with a 100,000 balance, positions up to 400,000. Enter 1 for a cash account. It is one number and not a broker's margin rules: every symbol counts the same and there is no overnight requirement.
- An order that would take the positions over that amount is rejected when it would fill. The buying-power notice states what the order needed and what was left.
- The costs entered in the setup window (spread, slippage, fee) are included in the account's net P&L.
- With minute data an order entered inside a minute waits for the next complete candle, and a stop and a target touched in the same candle count as the stop. With Alpaca tick data fills need a recent quote and are limited by the traded size. Neither is a promise of what a real fill would have been.
- So a replay order fills only when the replay reaches the candle or trade that fills it: with minute data up to two minutes of replay time later, which is 12 seconds at 10×. **Risk Buy** and **Risk Sell** wait that long for the entry before they place the stop and targets, and **Flatten** waits for its close before it reports a position that remains. A paused replay keeps that wait going for 10 minutes at most; the end of the session or leaving the replay ends it. If the entry of a new position has not filled by then, FastDOM says so and places the stop and targets when it fills, as with a broker.
- **Before the open and after the close** a replay trades as FastDOM does live at those hours: Risk Buy and Risk Sell go out as limits and their stop is a virtual stop, watched by FastDOM. A virtual stop set in the replay follows the replay's prices, also while the replay is paused or has just been moved forward, and closes the position of the virtual account with a limit. Before 26 December 2026 it was never reached: the button said AFTER-HOURS PROTECTED and the position stayed open below the stop.
- At the chosen end time the replay stops; positions stay on screen and no new order is accepted. Moving the replay back with the REPLAY control starts the session, and the virtual account, again from that time.
- Click the amber **R** to end the replay. The results are saved beside the downloaded data, and FastDOM returns to the trading mode, account and symbol it had before.

## What happens to live trading during a replay

FastDOM has one broker connection. During a replay it points at the downloaded session, so **FastDOM is disconnected from the live broker until you press R again**. A replay starts without asking, whether or not you hold live positions.

- Orders already resting at the broker (stops, targets, brackets) stay there and the broker keeps working them. FastDOM does not show their fills until the replay ends; it then reads orders and positions again.
- **Virtual stops of your real account do not protect during a replay.** They stay armed, receive no live prices while the replay runs, are never triggered by a replay price, and work again when the replay ends. A virtual stop set in the replay itself is another matter: it belongs to the virtual account and follows the replay (see Trading in a replay).
- **Trailing stops are switched off when a replay starts.** Each one says "replay started". The stop order stays at the broker at its last price. Arm the trail again after the replay.
- AI position management (Manage), the AI trailing stop, Check Trend, News, Momentum Swing Auto-Trade and the Trade Copier do not act during a replay. Momentum Swing is switched off on each chart and stays off until you switch it on again. The Trade Copier's copy switch is turned off and put back as it was.
- Price alerts do not fire on replay prices and no alert email is sent. Squawk is silent and carries on afterwards.
- **More**, **Configuration**, the trading-mode selector and **OPT** are disabled until the replay ends.

## What a replay does not change

- The saved trading mode, default account and default symbol. Closing FastDOM during a replay saves the results, and the next start is live as always.
- The saved workspace. Window places, chart symbols and timeframes are not saved while a replay runs, so FastDOM closed during a replay starts with the windows as they were before it. A window moved or opened during the replay is saved once the replay has ended.
- The FootPrint history, saved chart candles and the trade history behind the Performance calendar: replay prices and replay fills are not written into them. Performance opened on the virtual account shows that replay's fills only, and Learn opens on the day of the replay and grades its trades while the replay runs.

## Limits

- US stocks and ETFs only; market, limit, stop, stop-limit, bracket and OCO orders, DAY or GTC. No futures or options.
- Charts offer minute and daily timeframes of the downloaded symbols. A symbol that was not downloaded shows nothing, and its watchlist row stops updating until the replay ends.
- No historical Level 2, options, news or AI.
- With one-minute candles an order fills from the first whole candle that begins after it was sent, never from the candle already under way: a market order fills at that candle's opening price, moved against you by half the bar spread and the slippage. The replay shows a candle when it is complete, so the fill appears one to two replay minutes after the click (6 to 12 seconds at 10x, up to two minutes at 1x). **+1m**, pressed once or twice, gets there without waiting. Trades + quotes playback fills a market order at the quote as soon as it is sent.
- Schwab supplies one-minute candles. Alpaca SIP supplies trades and quotes or minutes, if the configured Alpaca account is entitled to them; Alpaca IEX is the IEX exchange only. FastDOM never switches from one source to another by itself.



# Trading | DOM ladder and one-click controls

The DOM is the price ladder for the selected instrument. BID and ASK display quoted liquidity; BUY and SELL areas show execution controls and working-order information. Last price, best bid/ask, and position-related highlighting convey different facts. A large displayed size is resting liquidity, not a completed trade.



## Cancelling from the ladder

Right-click a ladder row for order and cancel commands. **Buy Limit @** and **Sell Limit @** send what a left click on that row sends, so a row at least one tick through the market sends a stop, not a limit; **Buy Stop @**, **Sell Stop @**, **Buy Stop-Limit @** and **Sell Stop-Limit @** send what Shift+click and Ctrl+click send. **Cancel Orders at this Price** cancels the orders shown on that row and no others, also on the best bid or ask row. **Cancel All Buy Orders** and **Cancel All Sell Orders** cancel that side's working orders for the symbol, stops included. During a broker switch the symbol box can already name the new symbol while the ladder still shows the previous one; a click on the ladder is refused with a message until the ladder has changed.

## Navigation controls

The − and + controls change the number of displayed levels. Z− increases the price step so more range fits; Z+ reduces the step for finer detail. The reset control returns to the original tick step and recenters. Center returns the ladder to current price. Lock/follow changes how the viewport follows price; inspect its state before interpreting movement on screen.



## Clicking the ladder

Order-side clicks can submit immediately using the current account, symbol, size, and configured behavior. A working-order cancel control requests cancellation at that level. Read the order ticket and hot-button topics before trying these actions live. Hovering or seeing a level does not reserve a price.

A left click in the BUY or SELL column sends an order at once, for the quantity in the Size box, at that row's price. In the BUY column it is a buy limit, or a buy stop (stop market) when the row is at least one tick above the ask; in the SELL column it is a sell limit, or a sell stop when the row is at least one tick below the bid. Shift+click sends a stop market and Ctrl+click a stop limit with trigger and limit both at the row's price. A limit lasts as the TIF list of the order ticket says, for buys and sells alike: **Day**, where the list stands whenever FastDOM starts, is good for all of the present day; **GTC** stays until it fills or you cancel it. On a stock a limit also works before the open and after the close. A stop on a stock is always a GTC order, whatever the list says, and works in regular hours only. On futures a stop is a Day order. A GTC limit you no longer want has to be cancelled: it does not end with the day, and it can fill while FastDOM is closed. A click on a row where your order already sits in that column grabs the order for a drag and sends nothing. The right-click menu offers Buy and Sell Limit, Stop and Stop-Limit at the row's price; its Buy Limit and Sell Limit follow the left-click rule, so Buy Limit above the ask sends a buy stop. While **Lock** is ticked the ladder follows the last price and left clicks on it do nothing; the right-click menu still works.



A buy limit at or above the ask can execute immediately; a sell limit at or below the bid can also execute immediately. The limit is a worst acceptable price, not a guarantee that the execution occurs exactly there. A limit away from the market may remain working indefinitely or only partially fill.



## Reading depth honestly

Dragging a working-order marker moves the orders at the grabbed row. Pressing a marker without dragging it changes nothing: the drag begins once the pointer has moved about four pixels, and only the leg you grabbed follows it (a bracket's target and stop are two markers of one order). Where markers overlap, a click takes the one drawn on top. Hold Shift through release when dragging a stop to include the other stops for the same account, symbol and side. A DOM drag is admitted as a group: while its broker replacements are pending, another DOM drag on that account/symbol is blocked in full. Wait for the completion message before dragging again. A stop dragged to a price where it would trigger at once (a sell stop at or above the bid, a buy stop at or below the ask) is not moved; the message says "A stop at that price would trigger at once; nothing moved." Broker replacements are separate operations; an incomplete result lists how many orders were confirmed and requires checking the remaining orders. The app does not automatically retry or roll back a partial move.

An order FastDOM has sent but the broker has not yet accepted, such as an exit of a bracket placed a moment ago, has no broker order number yet and cannot be changed. A drag on the DOM or the chart, Stop BE, Take 1, cancelling that order, or a new spread price in the Orders window waits up to 5 seconds for the broker to accept it and then goes ahead; on the chart the status line says Moving to (price) as soon as the broker accepts the order. If the broker has not accepted it by then, nothing is changed and a message says so. Before 21 December 2026 a chart drag skipped such an order without a word, and the order stayed at its old price. Flatten never waits. A target dragged to a price where it fills while the broker confirms the change is reported as **Filled while being moved**, with the side, quantity, symbol and fill price, instead of as an incomplete move (before 21 December 2026 it said Move incomplete). The price shows where it filled: at the new price as a rule, or at the stop of the same pair when that was hit a moment before the change arrived; a target that fills only in part meanwhile is still reported as not confirmed, so check the rest of it. A stop dragged to a price the market reaches while Schwab confirms the change fills there under its new number; the move is reported as not confirmed, and the fill is counted at once (before 23 December 2026 that fill was not counted). Schwab gives a changed stop or limit order a new number. A second change made while the first is still being confirmed (Take 1 during a drag, a second drag, Stop BE) waits for the first and is then sent to the new number; before 21 December 2026 it was sent to the old one and failed with Order not found or stop reduce failed. The Reconciler's own resize of such an order goes to the new number as well (it used to stop with **PROTECTION INCOMPLETE ... Order not found** while every share had its stop). A cancel that reaches Schwab while a change is being confirmed is refused, because the old number is already replaced; the order then goes on under its new number, at its new price, and can be cancelled like any other. Before 21 December 2026 FastDOM dropped the new number in that case ("Replacement not confirmed as working; order is Replaced"): the stop kept working at Schwab but was not shown, its fill was not heard, and Reverse and the percentage buttons were refused for the symbol until the next Flatten. The cancels a button sends before it places anything (Secure, a Risk Buy/Sell that replaces the exits, Reverse, Cancel Sym, a virtual stop that fires) follow the order: a cancel refused because the order was being changed is sent again under the new number as soon as the change is answered. Before 22 December 2026 the button stopped there and placed nothing, for example with **SECURE INCOMPLETE ... Cancellation rejected** when Secure was pressed while Take 1 was reducing the stop.

A stop you place by hand for the whole position while plain limit targets rest is linked to them, for a stock at Schwab and Alpaca and for a future at NinjaTrader. Schwab and Alpaca would otherwise refuse it because the targets hold the shares; NinjaTrader would leave the stop and the targets all working at full size, and a target that fills followed by the stop would close the position twice. FastDOM cancels the targets, places each again together with the stop as a target-and-stop pair, adds a stop for the shares or contracts no target covers, and reports "Native protection linked to targets". On the chart it asks first. A pair has one duration: with a Day target its stop ends with the day too, while the stop for the other shares stays GTC.

After you add to a position at Schwab, each stop and target pair is cancelled and placed again at the new size, one pair at a time, two to three seconds for each; the same happens when shares are sold and the pairs are made smaller. Alpaca does not change the size of a pair either (**qty cannot be changed for advanced orders**), so there too each pair is cancelled and placed again at the new size, in under a second for each. A stop or target dragged in that time, on the DOM or the chart, is moved on the pair placed in its stead as soon as the broker has accepted it; on the chart the status line says Moving to (price) as soon as the resized order is placed. Before 23 December 2026 such a drag was refused (**Move blocked: order is pending cancellation or no longer actionable** on the chart, **nothing moved** on the DOM) and had to be made again. If no resized pair is accepted within 5 seconds, the drag is refused as before.

An exit order's marker on the chart shows its remaining order quantity followed by **POS**, the estimated profit or loss for the entire current position at that exact price, before fees. The DOM's **POS P/L** column uses the same full-position calculation at each ladder row price. Zoomed DOM rows can round an order to a nearby price; hover its marker to see the exact limit/stop price and remaining quantity. The POS amount is hypothetical position P/L, not a claim that a partial target or undersized stop closes or protects the whole position.



Some feeds provide only best bid/ask while others provide many levels. An L2/depth indicator describes available data, not a promise that all exchanges or orders are represented. When zoomed, multiple prices may aggregate into one displayed row. Use the selected price step when comparing sizes.



After any execution action, verify the order ID/status and resulting position. A marker is a visualization of state, not independent evidence of an accepted broker order.



# Trading | Order ticket, quantity, TIF, and extended hours

The ticket constructs a specific order for the selected account and symbol. **Side** chooses buy or sell. **Qty** is the number of instrument units, such as shares or contracts. **Type**, **Limit**, **Stop**, and **TIF** define how the order may execute. The ticket never changes **Side** by itself. When you choose a stop type with the Stop box empty, it fills in a stop about 1% from the price: above the market for Buy, below it for Sell. A Buy stop has to be above the market and a Sell stop below it; the other way round the line under the ticket shows a WARNING in amber, and SUBMIT does not send the order. Correct the price or the side. Until December 30, 2026 the ticket changed the side to match the stop price. Available combinations depend on the broker and instrument.



## Order types

**Market:** requests execution against available liquidity without a specified limit price. **Limit:** caps a buy price or floors a sell price; execution is not guaranteed. **Stop market:** a trigger activates a market exit/entry and does not guarantee the stop price. **Stop limit:** a trigger activates a limit order and can fail to fill after a gap. **Marketable limit:** a limit priced to cross the current market; it still has a price boundary.



The Limit field is not a stop trigger. For a stop-limit order, the trigger and execution limit are distinct. Check which fields the selected type uses before pressing SUBMIT. A broker rejection should be read rather than worked around with a different order type without understanding the consequence.



## Size controls

The main Size field and preset buttons provide convenient quantities. The 1–10 presets are labeled for option contracts. Quantity is not dollar risk: ten shares, ten options contracts, and ten futures contracts have different economic exposure. Risk-based buttons use a different sizing path; read their topic.

The row of rounded **10% / 15% / 25% / 30% / 50% / 100%** buttons under the numeric presets fills Size from the position you already hold in the DOM symbol on the selected account. Size is set in the click itself, to that percentage of the position FastDOM last read from the broker (a reading no more than 10 seconds old, the same age order actions rely on), rounded up to a whole share or contract (15% of 229 shares gives 35; 10% of 2 contracts gives 1). So an order sent straight after the click already carries the new Size. FastDOM then asks the broker to confirm: if the position has changed, Size is corrected and the activity line says "corrected from"; if the position is gone, Size is put back to what it was; if the broker does not answer, the early figure stays and the line says the broker did not confirm it. When FastDOM has no recent reading, the click waits for the broker before changing Size, as it did before 2026-11-21. A short position uses its size without the sign. These buttons never send, change or cancel an order: they only save typing, and the next action you press decides what happens with that quantity. When there is no position in that symbol, or there is no recent reading and the broker does not answer within 10 seconds, Size is left as it was and the activity line says so. A held option does not count as a position in its underlying stock, and a futures position in another expiry is not used. Changing the account, symbol or Size, or pressing a numeric preset, while the broker is still answering discards the pending result.



## TIF: Day and GTC

**Day** is good for all of the present day. **GTC** (good till cancelled) stays for more than a day, until it fills or you cancel it; brokers end one that is several months old (Schwab after six months, Alpaca after 90 days). With either, a limit on a stock trades before the open, in regular hours and after the close, as far as the broker's sessions reach; there is nothing to tick for it. At Schwab that is 7:00 to 20:00 New York time, the same as GTC EXT and EXT in its phone app. The overnight session that US exchanges opened in December 2026 (21:00 to 4:00) is open at Schwab only to orders placed in thinkorswim, so FastDOM's orders wait there until the morning; at Alpaca they can trade overnight as well. Market and stop orders on stocks work in regular hours only, whichever you choose.

The ticket's TIF list applies to SUBMIT and to every limit you place by hand: a click on the ladder and a limit placed on a chart. It stands on Day whenever FastDOM starts, and shows in amber while it is on GTC. A stop clicked on the ladder or a chart on a stock is GTC whatever the list says, and so are the stop and the targets of Risk Buy, Risk Sell and Secure. The other hot buttons and the Buy/Sell buttons under the ticket choose by the clock. Until the evening of December 30, 2026 the list was for SUBMIT only: a limit clicked on a stock in regular hours was cancelled at the close, and a clicked stop was a Day order too. A Day market order outside regular hours, and a Day stop after the close, are not sent, because they could not trade today; the ticket says so ("NOT SENT"). Choose Limit to trade now, or GTC to send it for the next regular session. An order sent after 20:00 New York time or at a weekend with Day is for the next trading day. If AllowExtendedHours is off in the risk settings, limits are sent for regular hours only. Until December 30, 2026 the list also had IOC, and a box named Ext asked for the hours outside the regular session.



Clear clears ticket inputs; it is not Cancel. SUBMIT and the adjacent Buy/Sell buttons are execution actions. Cancel Sym and Flatten have separate meanings described in their own topic.



# Trading | Flatten, Cancel, Reverse, and Take 1

These controls have different scopes and consequences. Read the configured hot-button script as well as the label, because a customized button can behave differently from a built-in chart command.



## Cancel

Cancel Sym requests cancellation of working orders for the current symbol and also switches off its virtual stop, if one is armed. Cancel All cancels the working orders of every symbol on the account and switches off all of the account's virtual stops. Cancel All is not part of the standard hot-button set: installations made before November 2, 2026 had it, and an untouched one is removed when a newer build loads the profile. A Cancel All button you relabelled, scripted or bound to a key is kept, and you can add one yourself from the hot-button templates. Cancellation does not close an existing position, and removing a protective stop can leave a position unprotected. A cancel request may race with a fill. Verify the final broker state. When a broker refuses a cancel because the order has just filled, or was already cancelled (the other half of a one-cancels-other pair, for example), FastDOM reads that order at the broker and does not judge by the wording of the refusal: a filled order is shown filled with its fill, a cancelled one as cancelled, and one the broker still shows working stays working with the refusal shown. A script or Reconciler step that cancels several exits and waits for them goes on when every refused cancel was an order that had already ended. Before 21 December 2026 a filled order was recognised by one exact Schwab wording only; with any other the order was marked rejected and the step stopped with "Cancellation rejected". NinjaTrader's own codes are read as before.



## Flatten

Flatten cancels relevant working orders and attempts to close the current symbol position. Do not assume it always sends a pure market order. The General configuration includes **Flatten limit offset (cents)**, and configured actions can use bid/ask-relative limits. Inspect the current policy and actual submitted order.

The close is a market order in regular hours, and always for futures. For a stock outside regular hours it is a limit that goes past the bid (to sell) or the ask (to buy) by the spread of the quote plus **Flatten limit offset (cents)**, 5 cents unless you change it (0 to 100). With the bid at 339.80 and the ask at 339.90 a sell goes out at 339.65; with 50.00 and 50.01, at 49.94. The limit is the worst price you accept, not the price you pay: a sell limit below the bid still fills at the bid while the bid is there. Before 22 December 2026 the limit went 2 cents past the quote whatever the spread, and a fast price left it behind; an installation that still had 2 was changed to 5 once. The spread counts up to 1% of the price, and with no bid or ask the last price is used with the offset alone. The bid or ask is the newest one FastDOM has at the moment the close is sent, which is after the working orders have been cancelled; before 22 December 2026 it was the one from the moment of the press, and when the cancels took a few seconds while the price moved, the limit went out behind the market and rested (FLATTEN INCOMPLETE, position still open). Reverse and the market and percentage buttons take their price at the same moment. Once sent, the limit is not moved: if the price runs away from it, press Flatten again. From 7:00 to 9:30 and from 16:00 to 20:00 New York time on a trading day (to 17:00 after an early close) it is a Day extended-hours order. Overnight, at weekends and on holidays it is a GTC limit queued for the next regular session at the price computed when you pressed Flatten. **Alpaca** trades stocks through the night, so there the close is a Day extended-hours order at any time from Sunday 20:00 to Friday 20:00 New York time outside regular hours, except the night before a market holiday and the hours after an early close from 17:00 to 20:00; a stock Alpaca does not trade overnight is refused, and the position then stays open. If the price FastDOM has at Alpaca is marked DELAYED, the limit goes up to 1% past it instead, because the market may have moved since; at a live price nothing changes. Percentage buttons and virtual stops keep the hours above at every broker. With no price at all, the working orders are already cancelled and the message says "Orders cancelled; no usable quote for limit flatten".



For example, a sell limit below the current bid allows execution at that limit or a better price; it does not require the broker to fill at the lower limit. A fast market, spread, depth, route, and timing can still affect execution. A successful click or submission message is not proof the position is flat. Confirm quantity reaches zero and no unwanted working exits remain.



## Reverse

A reverse action can close one side and establish the opposite side. It is not merely a protective exit. The needed order quantity can exceed the existing position because it must both close and reopen. Review the configured script, confirmation settings, account permissions, and resulting position.

The built-in Reverse button cancels the symbol's working orders and then sends one order for twice the position. At Alpaca, which refuses an order that goes through flat (**insufficient qty available for order**), Reverse sends two orders: one that closes the position and, when that has filled, one of the same size for the other side. If the close has not filled within 10 seconds, the second order is not sent and a message says so. In regular hours, and for futures, that is a market order. For a stock outside regular hours it is a limit past the bid (to sell) or the ask (to buy) by the spread of the quote plus the Flatten limit offset, as Flatten sends it, and by 10 cents at least (before 22 December 2026 always 10 cents). At Alpaca it works through the night as Flatten does, with the same room at a delayed price. Whether the order can be sent is checked first: with no quote outside regular hours the button says REVERSE NOT SENT and cancels nothing. A button made from the Reverse template, which runs the script `REVERSE MKT`, sends the same orders. On a busy stock that order can fill in parts, and the position can be flat for a moment between them; the rest of the order is the new position, so the Protection Reconciler leaves it working (until 19 December 2026 it cancelled it, and the account ended flat instead of reversed). Reverse gives way to Flatten. Pressed while a Flatten is closing the position (from the Flatten press until a second and a half after its cancels end), or with Flatten pressed while Reverse is still cancelling the orders, it sends nothing and says **REVERSE ... not sent: Flatten is closing the position** or **... not sent: Flatten was pressed**. The same holds for a script's `REVERSE MKT` and for a script order sized from the position (`PCT`, `HALF`, `POS`). Before 21 December 2026 a Reverse pressed half a second after Flatten sent its order for twice the old position after the close, and the account ended on the other side at up to twice the size, with no stop. A virtual stop of the symbol sends nothing while Reverse works and stays armed afterwards (see When the price reaches a virtual stop); outside regular hours Reverse's limit is priced from the newest bid or ask at the moment it is sent, after the cancels (before 22 December 2026 from the quote of the press, seconds earlier); if the price still runs away from it, it rests unfilled and the position is then still the old one. A button that is still placing a stop and targets when Reverse is pressed (Secure, or the exits that follow a Risk entry) stops and says **... stopped: Reverse was pressed**: what it has not sent yet is for the side Reverse leaves. Before 22 December 2026 such a button went on, and its exits could stay working on the wrong side of the new position.

## Stop BE

Stop BE (Move Stop to Breakeven) moves the working stop orders of the symbol to your average cost. With no stop order working it adds a stop there: on Schwab and Alpaca in regular hours, and on NinjaTrader, a GTC stop order for the whole position; after hours on a stock, and in Simulation, a virtual stop that FastDOM watches. On NinjaTrader, targets working on their own are first turned into target-and-stop pairs with the stop at break-even. When the position is at a loss, break-even lies on the wrong side of the market and a stop there would trigger at once. On Schwab in regular hours (where the quote must also be no more than five seconds old) and before arming a virtual stop, the button then says STOP BE blocked and changes nothing. For a virtual stop the side is judged by the newest live price FastDOM has at the moment the stop is armed, not by the price at the press: the button can wait a few seconds first, for example for a bracket's targets that are still being sent. Before 22 December 2026 the price of the press was used, and a virtual stop could be armed on the wrong side of a price that had moved meanwhile; it then fired on the next quote and closed the position. A stop order placed or moved on Alpaca, NinjaTrader or Simulation, or a Schwab stop moved outside regular hours, is not checked this way, so look at the price before pressing Stop BE on a losing position.



## Take 1

Take 1 (the chart button, or Ctrl+T) exits through the protection already working. When a target rests, it moves the farthest target to a limit five ticks through the bid (to sell) or the ask (to buy), so that target's whole quantity exits, not one share or contract. With no target resting, it sends one share or contract to close (a market order in regular hours and for futures, a limit 2 cents through the bid or ask for a stock outside regular hours; when FastDOM has no price for the stock then, nothing is sent and a message says so) and then reduces the farthest stop by one. Read the result if refused; do not assume a target disappeared or a fill occurred merely because the button was pressed. Take 1 gives way to Flatten: pressed while a Flatten is closing the position, or with Flatten pressed while Take 1 is still waiting for an order, it sends nothing and says **Take 1 not sent: Flatten is closing the position**. Before 21 December 2026 its one share could go out just after the Flatten's close and leave the account one share on the other side.

When several targets rest, Take 1 takes the target farthest from the current price. Stops do not affect the choice; they are considered only when no target rests. On NinjaTrader and Schwab, a target that fills while its price change is being confirmed is checked again and reported as filled once the broker shows it filled in full; a target that stays partly filled is reported as not confirmed.



If any of these actions is uncertain, inspect Orders and your broker's interface before submitting another order. Repeated clicks can create additional requests while earlier ones are still resolving.



# Trading | Flatten, exits and DOM guards



## Flatten execution and verification



Flatten is built for speed. It sends cancels for the symbol's working orders and reads

the live position at the same time, then closes the position at market (a marketable

limit outside regular hours). Schwab waits up to five seconds for broker-confirmed

cancellations because a cancellation acknowledgement can leave shares reserved by

the old exits. It then refreshes the position before sizing the close when exits were

present. Other brokers retain the acknowledgement-based fast path. A cancel the

broker rejects outright or cannot confirm is shown as a FLATTEN WARNING. A stop or target that filled as Flatten cancelled it is not: nothing of it is left working, and the position is read again before the close is sized

before the close; the close is still sent. A few seconds after the close FastDOM

sweeps the symbol's orders again and warns about anything still working ("after the

close"). Check that warning at the broker; a surviving exit that fills later would

open an opposite position.



A submitted or accepted close is not a confirmed fill. A same-direction position

still present at the post-close check is reported as FLATTEN INCOMPLETE; inspect the

close order and position. FastDOM does not blindly submit a duplicate close.



A large close can fill in parts. While it does, the message is **FLATTEN (symbol): closing order still filling, 21 left.**, and then **FLATTEN (symbol): the closing order has filled.** FastDOM watches it for about ten seconds; when shares are still held after that, or the rest of the order is cancelled, FLATTEN INCOMPLETE follows. A closing order of which nothing has filled gets FLATTEN INCOMPLETE at once. Flatten can be pressed again at any time during this.



Nothing is read from the broker ahead of a Flatten: the button, its shortcut and the chart's Flatten go straight to it. Flatten itself begins with one read of the account, to see which position is meant. A broker now and then answers a read with an error (Schwab about one in a thousand). When that first read fails, Flatten asks once more at once and goes on. Only when the second read fails too does it stop with **FLATTEN FAILED**, and the working exits are then left in place.

While Flatten is closing a position, the orders it is about to cancel cannot be changed. A stop or target dragged on the DOM or the chart, or resized by a button that was still at work (Take 1, for one), stays as it was, and the change answers **Not changed: Flatten is closing the position.** Flatten cancels the order a moment later. This holds from the Flatten press until its closing order has gone out. The reason is the broker's numbering: Schwab gives a changed order a new number, and a cancel sent under the old number is then refused, so a stop moved at that moment would go on working and could fill beside Flatten's closing order. An order you place after pressing Flatten is a new trade and can be moved as always. A change that was already on its way to the broker when you pressed Flatten cannot be held back: Flatten's cancel of that order is then refused, and FastDOM sends the cancel again under the order's new number the moment it knows it. Flatten does not wait for that; if the order is still working when the closing order goes out, **FLATTEN WARNING** names it.

A position you open yourself after pressing Flatten is not counted against it. When the position found at the post-close check comes entirely from orders you sent after the close (for example Sell pressed two seconds after Flatten), FastDOM reports neither FLATTEN INCOMPLETE nor FLATTEN OVER-CLOSED. Orders FastDOM placed on its own, such as an exit of the protection, are not yours in this sense and are still reported. Nor is an order of a button you pressed before the Flatten, however late it went out. A fill of such an order of yours that FastDOM has not heard of yet (Schwab reports a fill only when the order is read) is looked up at the broker before the check decides; before 22 December 2026 an entry that filled in the instant before the check was reported as FLATTEN OVER-CLOSED or FLATTEN INCOMPLETE.

The sweep after the close leaves the orders of anything you pressed after Flatten. Risk Buy or Risk Sell pressed a few seconds after Flatten keeps its entry, its stop and its targets; so does a DOM click, a shortcut or an order ticket sent after the press. What was pressed before Flatten is still cancelled, including exits that reach the broker only after the press. An order that is on its way to the broker when Flatten is pressed has no number to cancel by yet: FastDOM cancels it the moment the broker answers with one, and the Flatten does not wait for it. Before 21 December 2026 its cancel went out only with the sweep that follows the close, a few seconds later, and a stop that was hit in between left a position on the other side (FLATTEN OVER-CLOSED). A button that is still at work when Flatten is pressed stops there: Secure, and the stop and targets of a Risk entry, go to the broker one order at a time, and after the Flatten press no further one is sent (**... stopped: Flatten was pressed**); what was already placed is cancelled by the Flatten. A button that has not sent its own order yet does not send it any more (**RISK BUY ... not sent: Flatten was pressed**). Buttons of one symbol run one after another, so a second Risk Buy waits until the first has placed its exits, and a market or limit button can still be reading the account. Before the evening of 22 December 2026 such an order went out after the Flatten press; when it filled around the Flatten's close its shares stayed open without a stop, and FastDOM did not report them. Flatten counts from the moment it is pressed, also when it has to read the account before it can cancel anything. Secure pressed while Flatten is cancelling the orders, or while its close is on its way, is not sent (**SECURE ... not sent: Flatten is closing the position**). Before 21 December 2026 such a button went on sending its exits, and one that filled after the Flatten's close left a position on the other side (FLATTEN OVER-CLOSED). Before 21 December 2026 the sweep cancelled every working order of the symbol, so a new trade whose stop and targets were placed within about three seconds of the close lost them, and nothing said so. Schwab lists a stop and target pair as one order of its own, which does not say which button placed it; FastDOM keeps that itself for every order it sends, so the new trade's exits are left working also after Schwab has listed them, and in the moment in which Schwab already lists a new pair and its number has not reached FastDOM yet (until the evening of 21 December 2026 a sweep that read the list in that moment cancelled the pair or told you to cancel it at the broker).

Flatten closes what the account holds at the moment its close goes out. On Schwab that is two to three seconds after the press, because the working exits are cancelled first. A Risk Buy or Risk Sell, or any other button that opens a position, pressed in those seconds is not sent and answers **(button) (symbol) not sent: Flatten is closing the position.** Press it again once the closing order has gone out. Before 23 December 2026 it was sent; when its entry filled between Flatten's reading of the position and the closing order, those shares were closed a second time or left open with no stop (**FLATTEN OVER-CLOSED**). A click on the DOM or an order ticket is not held back. A button that finds the account emptied by a Flatten when it comes to place a stop and targets says **... Flatten has closed the position; no stop or targets were placed**. A Secure waiting behind that button says **... Flatten has closed the position; SECURE placed nothing**. Exits the button had already placed are orders without a position; the message says how many, and FastDOM cancels them within a few seconds (**RECONCILER: ... position 0; cancelled ...**). Before 22 December 2026 these buttons ended with PROTECTION INCOMPLETE, BRACKET INCOMPLETE or SECURE INCOMPLETE on an account that held nothing. When the entry fills after the close has gone out, it stays as a new trade with its stop and targets, and Flatten's check, which finds those shares two and a half seconds after its close, reports them as FLATTEN INCOMPLETE. To open a new trade right after a Flatten, press once the **FLATTEN ...: closing** message has appeared. A closing order of another button (a percentage button that sells everything) that empties the account while a stop and targets are being placed is told the same way: **... another order closed the position while the stop and targets were being placed; nothing is held, and no stop is needed**.

If another order of the symbol fills while Flatten is cancelling and reading, Flatten reads the position once more before it sends its close, so shares that have just been sold are not sold twice.



Because the close is sized from a position read taken while the cancels are in flight,

an exit that fills in that instant can make the close over-sell and leave a small

position on the opposite side. The post-close check always reports this ("FLATTEN

OVER-CLOSED … you are now Short 3"). With **Configuration > General > Flatten:

auto-close any opposite position it leaves behind** turned on, FastDOM also sends one

market order (marketable limit outside regular hours) to close that residual and says

so ("FLATTEN AUTO-CORRECT"). Correction requires broker confirmation that the original

close is terminal and the other orders are cleared, followed by a fresh position read.

If the close is still working, partially filled, replaced, or cannot be verified,

FastDOM withholds correction and tells you to check the position and orders at the broker.

It never sends more than one correction per Flatten; if

no usable quote is available for an after-hours correction it tells you to close the

residual manually. Reverse, Secure and Bracket keep their stricter rule and do not send new

orders while a cancellation is unconfirmed.



## Exits that would exceed the position



On Schwab, a DOM or chart sell limit (buy limit on a short) that, together with the

bracket exits already working, would exceed the position is not sent. The message

starts with "Not sent" and explains why: Schwab cancels the resting bracket exits when

exits exceed the position. Move an existing target instead, or reduce or cancel an

exit first. Plain resting limits, market orders, hot buttons and Take 1 are not

affected.

On Schwab, a stop market order for the whole stock position, placed from the ladder, a chart, the order ticket or a hot button while plain limit targets rest, is linked to those targets: FastDOM cancels the targets and places each again together with the stop as a target-and-stop pair, plus a stop for the shares no target covers, and reports "Native protection linked to targets". Other orders for the symbol are refused until it finishes. If a step fails, the message starts with STOP NOT PLACED and says what was already done; cancelled targets are not put back automatically, so check the orders at Schwab. Any other stop that, with the exits already working, would cover more than the position is refused ("Schwab protection would over-cover").



## Clicks right after a drag



A left click on the DOM within half a second of releasing a drag never places an

order; a toast says the click was ignored. Click again to place. This stops a double

click or a bouncing mouse button from creating an order at the drop price.



## V-Stop, the Virtual Stop button on a chart

**V-Stop** (virtual stop), right after Take 1 on a chart, sets a virtual stop for the whole position when you ask for it, beside whatever stop and targets are working at the broker. Double-click the chart at the stop price, so the staged line is there, then press the button: FastDOM says **VIRTUAL STOP @ ...** and the chart shows the dashed S pill at that price. With a stop already on, a newly staged price moves it. Pressed again with no price staged it turns the stop off (**VIRTUAL STOP OFF**) and leaves your orders as they are. A price at or through the market is refused, because it would close the position at once. Nothing is sent to the broker, and nothing is cancelled there, until the price reaches the stop. A virtual stop acts only on a live price with a bid and an ask. When FastDOM gets only delayed prices for the stock, or prices without a bid or an ask (Alpaca's free IEX prices are often like that after the close), it says **VIRTUAL STOP CANNOT ACT**, when you set the stop and also later, at most every 15 minutes. Watch the position yourself then, or choose a feed with full live prices for that account (Configuration > Brokers).

It is for the hours in which a stop order at the broker cannot act. A broker's stop on a stock works in regular hours only, and the stop and targets of Risk Buy and Secure stay at the broker overnight, asleep between the close and the next open. A virtual stop set beside them is watched before the open and after the close, 7:00 to 20:00 New York time, and at Alpaca, which trades stocks overnight, through the night as well. When the price reaches it FastDOM cancels the symbol's orders, the sleeping stop and targets among them, and closes the position with a limit (see "When the price reaches a virtual stop").

In regular hours stop orders at the broker that cover the whole position are in charge. A virtual stop that is reached then says **VIRTUAL STOP ... stands back: the stop at the broker is live in regular hours**, sends nothing and stays on for the hours after the close. Otherwise both would act on the same tick and the shares could be sold twice. With no stop order at the broker, or stop orders for part of the position only, the virtual stop acts in regular hours too.

A virtual stop is lost when FastDOM closes or restarts, Cancel Sym switches it off, and it is cleared when the position is closed. Risk Buy, Risk Sell or Secure pressed in regular hours replace it with their own stop orders.

## Closing with virtual protection

Virtual stops are monitored by FastDOM and are not broker-held stop orders. They do not survive a restart or crash. When virtual protection is active, an exit is pending, or a protection change is in progress, an update cannot automatically close FastDOM. Closing the main window warns you and defaults to keeping the app running. Check your positions and broker orders before explicitly choosing to close and lose virtual protection. Older running builds must be closed manually before updating; the publisher never force-kills them.

## When the price reaches a virtual stop

When the bid (for a long) or the ask (for a short) reaches the stop, FastDOM says **VIRTUAL STOP TRIGGERED**, cancels the symbol's working orders, waits for the broker to confirm that, reads the position and sends one closing limit past the quote by the spread plus the Flatten limit offset, and by 10 cents at least (**Virtual stop exit submitted**; before 22 December 2026 always 10 cents). On Schwab this usually takes 2 to 4 seconds, most of it the cancels.

- **Flatten and Reverse close the position themselves.** While a Flatten or a Reverse of the symbol is at work, a virtual stop that is reached sends no order and stays armed. A stop that had already begun stops before its closing order goes out and says **Virtual stop ...: Flatten is closing the position; the stop sent no order of its own and stays armed** (or Reverse). If the position is still open once the Flatten or Reverse is done (outside regular hours their orders are limits and may not fill), the stop acts on the next price at or through it. Before 22 December 2026 both orders went out: Flatten pressed as the price reached the stop closed the position twice and left the account on the other side by the whole size with no stop, and a Reverse left it at twice the size asked for.
- **No other order while the stop closes.** From those cancels until FastDOM shows the position as closed, or the stop's closing order has filled, been cancelled or refused, or has worked 4 seconds without filling, FastDOM sends no other order for that symbol. A button, the ladder, the order ticket or a script gets **REJECTED: the virtual stop of ... was reached and is closing the position; this order was not sent. Flatten is not held back.** The stop closes the whole position: a partial close sent beside it could be left resting with no position or close too much, and a new entry would be bought or sold straight back by the stop's close (both seen in testing; before 22 December 2026 such orders went out). Flatten and Reverse are let through, and the stop stands down for them as described above. Once the position reads closed, the next order is taken as usual; a press in the moment before that (the broker has filled the close and FastDOM has not read it yet, about a second at Schwab) is refused with the same message and has to be pressed again. While the stop closes the position the protection check changes no exit and shows no **PROTECTION INCOMPLETE** for an exit the stop cancelled (before 22 December 2026 it could, a moment before the stop's close filled); it checks again when the stop is done.
- **Reached while the market is closed** (after 20:00 and before 4:00 New York at a broker that does not trade stocks overnight, and on weekends): nothing can be sold or bought then. FastDOM says **VIRTUAL STOP HELD** once; the stop stays armed and acts when trading opens, at the price of that moment.
- **If the closing limit does not fill.** The limit is priced once. When the price has run on past it, the order rests and the position stays open with nothing else protecting it. After 4 seconds FastDOM says **VIRTUAL STOP EXIT NOT FILLED: ... is still Long/Short N. The closing limit @ P is working behind the market and nothing else protects the position. Flatten to close it now.** FastDOM does not re-price that order by itself.
- **After the stop has closed the position** a new position can be given its stop at once. While the stop's closing order is still working, the protection of a Risk Buy/Sell, Secure and Manage answer **HOLD: virtual stop exit pending reconciliation**; that ends when the closing order has filled or been cancelled. Before 22 December 2026 it lasted for as long as the account showed any position in the symbol, so a position opened right after a stop-out could not be given a stop.



# Trading | Risk Buy/Sell, staged stops, and Secure

Risk Buy, Risk Buy STP, Risk Sell, Risk Sell STP, Secure Buy, and Secure Sell are entry/protection workflows backed by configured actions. They are not chart annotations. Their effective risk, offsets, stop types, and target template come from your configuration.

Buttons of one symbol run one after another. A button pressed while another is still at work, such as Secure pressed while a Risk Buy waits for its entry to fill, waits for its turn and runs when that one has finished; after a second and a half of waiting it says **(symbol): waiting for the button pressed before it to finish**. A Flatten pressed meanwhile makes the button at work stop at its next step.

On a chart these buttons run the standard hot buttons: **Risk Buy** and **Risk Sell** run the Risk Buy and Risk Sell hot buttons, which add the target ladder of the active Order Management template; **Risk Buy STP** and **Risk Sell STP** run **Risk Buy Simple** and **Risk Sell Simple**, which as installed place the risk-sized entry with its stop and no targets; **Secure Buy** and **Secure Sell** run the Secure Buy and Secure Sell hot buttons. Editing one of those hot buttons changes the chart button too.



## Risk-sized entry

Risk-sized scripts require a valid positive risk budget, a valid stop and an executable-side quote. Missing or invalid inputs reject the action; they do not fall back to the selected share size. A quote marked DELAYED is not executable: at a broker it neither prices nor sizes a hot-button order (a Risk Buy/Sell, a bid, ask or marketable-limit button, a dollar amount, or a stock's market order outside regular hours, which goes out as a limit at the quote). The order is refused and the message says the price is delayed; a market order of a set size still goes. Stop BE and Secure are refused as well while the only price is a delayed one (**STOP BE blocked: the ... price is delayed**, **SECURE NOT DONE: the ... price is delayed**): a stop cannot be checked against a market that is minutes old, and a stop that is already through the market triggers at once. Nothing is placed, moved or cancelled. In Simulation and in a replay a delayed quote is used as before, and Flatten and Reverse still close from it. A zero-sized risk entry stops subsequent commands. Saved custom scripts are preserved on update: inspect the configured script and supply an explicit STOP when required.

The stop and targets are sent only once the broker shows the entry filled. FastDOM waits up to 5 seconds for a new position in regular hours, 6 seconds for an add to a position and 2 seconds for a new stock position outside regular hours. A new position whose entry has not filled by then still gets its stop and targets, when it fills: the message says "the entry has not filled yet; its exits will be placed when it fills", and when the fill comes FastDOM places the button's stop and targets for the quantity held, from the fill price and the market at that moment ("filled after the wait; placing its exits"). Other buttons keep working while it waits. Nothing is placed, and a message says why, if Flatten is pressed first, if the entry is cancelled, refused or expires ("the entry ended without a fill"), if no position on the entry's side is open when it fills, or if stops for the whole position are already working. Only a Flatten pressed after the entry's own button stops its exits: a Risk entry made a few seconds after a Flatten keeps them. Before 21 December 2026 the tidy-up that follows that Flatten's close could be taken for a new press, and the entry was told "Flatten was pressed; no exits placed for the late entry". Schwab shows a close a second or two late. A Risk entry pressed in that moment is still sized as if the closed position were held, and when it does not fill at once it is treated as what it is, an entry from flat: its exits are placed when it fills, and the check that tidies up after the closed position leaves the entry alone. Before 21 December 2026 such an entry on the side of the closed position ended with "Add-on accepted but full fill is not broker-confirmed ... existing protection was left unchanged" and had no exits when it filled, and one on the other side was cancelled as a leftover target ("RECONCILER: ... position 0; cancelled 1"). The wait also ends when a replay ends or moves back, and after 8 hours. If FastDOM closes before the fill and the entry fills meanwhile, the start-up check reports the position. A script with no BRACKET after its entry, or one stopped by an error before its BRACKET, still says "NO protective exits were placed": the entry limit may still be working and can fill later without protection, so check it and protect the position yourself. A read of the position, the working orders or the account that the broker answers with an error is asked again, up to four times over about four seconds, before a Risk or Secure button gives up, so one failed read no longer ends it. The reads made before an entry is sent are asked again twice only, within a second, so the entry is not held up. On Schwab the position and the working orders are read once more just before a stop is sent; a read that fails there is asked again three times over about two seconds. A stop that still cannot be sent is refused with **STOP NOT PLACED** and its reason, and a Risk button that has no targets then ends with **PROTECTION INCOMPLETE: stop @ ... was not placed; the position has no stop**. Before 21 December 2026 one failed read there cost the stop, and the button still ended with "Bracket set: stop @ ...". When a stop or a target is refused as too large because another order was closing shares while it was on its way (a Sell 25% pressed in the same second: "would over-cover"), the button waits up to 4 seconds for that other order to end and reads the position. If nothing was placed, it places the stop and targets once more for what is held; if some targets were placed, they stay, and the refused ones are sent again at their own prices for the shares that have no exit. The message is "another order was closing shares while the stop and targets were being placed; placing them for the ... held". A stop is also no longer refused for an order that has ended by the time the refusal is decided. Until the night of 21 December 2026 the button stopped at PROTECTION INCOMPLETE there and those shares stayed without a stop. If the reads keep failing, the message says where that leaves the position: "the old exits were cancelled and the new stop and targets were NOT all placed ... Check the position and place a stop now" when Secure or a bracket had already cancelled the old exits, "NO protective exits were placed ... place a stop now" when an entry was sent and its bracket was not, and "SECURE ... not done ...; nothing was changed" when nothing had been cancelled yet. Before 21 December 2026 one failed read ended the button with "Script failed: Schwab working-order snapshot is unavailable", which did not say that the stop was gone. An add that has not fully filled in its 6 seconds says so ("Add-on accepted but full fill is not broker-confirmed ... existing protection was left unchanged"), and the Reconciler sizes the working exits to the position as the rest fills. That holds while a stop or target of the position is still working and the add is not known to be completely filled. Whether an exit is still working is asked at the broker at that moment: on Schwab FastDOM learns of a fill only when it reads the order, and what it last heard can be seconds old. Before 22 December 2026 it went by what it had last heard, and an add whose old stop and targets had all filled just before the press ended with "existing protection was left unchanged" although no protection was left: the added shares had no stop. When the add has filled, or nothing is working on the exit side, and the position is still not the old shares plus the add, another order filled at the same moment (the stops were hit just before the press, or a partial close was on its way). The message is then "position is 97, not the expected 291 (another order filled at the same time); placing the stop and targets for 97", and the button's stop and targets are placed for the shares the account shows. When the add has filled and no exit is working, FastDOM does not wait out the 6 seconds: two position reads in a row are enough. Before 21 December 2026 every add whose position was not exactly the old shares plus the add ended with "existing protection was left unchanged", also when no protection was left, and those shares had no stop. When only part of a new entry has filled after 5 seconds, the stop and targets cover the part that filled. A Risk entry placed from the chart's right-click menu is also watched by the chart, as described below.

**Risk Sell while you are long, or Risk Buy while you are short.** FastDOM waits for that order to fill and only then sets the stop and targets, for the position it leaves on the new side. If the order is smaller than the old position it only makes that position smaller: no new stop is set, and a message says so. Before 31 December 2026, outside regular hours, an entry that had not filled within 2 seconds had its stop set on the old position, where it closed that position at once. To change sides, Reverse is the shorter way.

**The old exits when one order turns a position around.** The stop and targets of the old position are cancelled as soon as the account shows the new side; otherwise they would add to the new position. This is for futures at NinjaTrader and for Simulation above all: Alpaca refuses an order through flat while the stop or targets hold the shares, and the old position then stays as it was, with its exits.

You can press Risk Buy again to add to the position: the staged stop line stays on the chart for that, and the stop and targets are placed again for the whole position once the add has filled. Schwab refuses a stock's limit buy at exactly the price of a limit sell of the same stock in the same account ("Limit buys and limit sells of the same equity at the same price are not allowed"), and an add sent 10 cents past the ask can land on one of your own targets when the targets are only cents apart. FastDOM then sends the add one cent beside that price, still past the ask, and works out the size from the price it sends. The same holds for Risk Sell and for every button whose limit is worked out from the ask or the bid; a price you typed or clicked is sent as it is. When the broker refuses an add for any reason, for example too little buying power, the message says so at once with the broker's reason: "RISK BUY (symbol): nothing was added (...)". The shares you hold keep their stop and targets, and the chart says "Risk Buy refused".

The standard Risk Buy, Risk Sell, Risk Buy Simple and Risk Sell Simple scripts read `RISK:$RISK`. `$RISK` is the amount in the Risk box, in the same way `$STOP` is the stop you supply. Sizing is risk divided by the distance between entry and stop: with $1,000 in the Risk box, an entry at 62.60 and a stop at 62.35, the requested size is 4,000 shares, subject to configured order-risk limits and broker acceptance. Available funds alone do not cap Risk Buy/Sell sizing; broker buying power and instrument-specific requirements remain authoritative. If the Risk box is empty, a `RISK:$RISK` script sends nothing and asks for an amount. Custom buttons may use `RISK:$RISK` too; a literal amount such as `RISK:$300` in a custom button is used exactly as written, except on a button labelled Risk Buy, Risk Sell, Risk Buy Simple or Risk Sell Simple (a Clone keeps the label until you change it): there the Risk box amount replaces it whenever the box holds one. Installations made before this change showed `RISK:$300` in the standard buttons although the Risk box decided the amount; an untouched `$300` is rewritten to `$RISK` on update.

Outside regular trading hours a script's market entry (`MKT`) on a stock is sent as a limit through the bid for sells or the ask for buys, because extended sessions accept limit orders only. It goes 10 cents through, or about 0.03% of the price when that is more: 11 cents at $350, 15 cents at $500. Without a bid/ask quote nothing is sent. Futures and regular hours are unchanged.

The built-in market buttons follow the same rule: Buy Mkt, Sell Mkt and the percentage buttons (Buy/Cover %, Sell/Short %, Cover %, Sell %) send that 10-cent limit on a stock outside regular hours. In the pre-market and after-hours sessions it is a Day extended-hours limit; overnight and at weekends it is queued as a GTC limit for the next regular session at the price computed when you clicked. At Alpaca, which trades stocks from Sunday 20:00 to Friday 20:00 New York time, it is sent for the night session instead and can fill at once. When the only price there is a delayed one, a button that closes part of the position gets up to 1% of room, as Flatten does; one that opens or adds does not.

When a percentage button closes part of a stock position that already has targets or a stop working (Sell/Short % or Sell % on a long, Buy/Cover % or Cover % on a short), FastDOM first reduces those exit orders by the same number of shares, taking them from the farthest target, and then sends the closing order. Without this the broker sees every share already committed to an exit order and cancels them all to fill the new one. The reduction takes about a second per order changed. If it cannot be done the closing order is still sent and a message tells you to check your targets and stop. When an exit order was changed or refused on the way, the position is read again before the closing order is sized, because a stop or target can fill while it is being reduced: the closing order is never larger than what is still held, and if the position closed meanwhile nothing is sent and a message says so (before 19 December 2026 the order went out at its first size and could leave the account short). A close that takes one target whole and part of the next cancels the first and reduces the second. If the position moves while the exit orders are being read, for example a target filling at that moment, they are read again before any is reduced, so the exits left for the remaining shares are not cut (before 21 December 2026 they could be); when the position did not move this costs no extra read. The exit orders are left alone when the closing order itself cannot be sent (outside regular hours with no quote). It follows the Protection Reconciler setting and does not apply to futures. A percentage button gives way to Flatten. If Flatten is pressed for the symbol while the button is still reducing the exits, or the button is pressed while a Flatten is closing the position (from the Flatten press until a second and a half after its cancels end), the percentage order is not sent and the message says "not sent: Flatten was pressed" or "not sent: Flatten is closing the position". Before 21 December 2026 the order went out at the size worked out before the Flatten and could open a position on the other side or leave shares with no stop. When the reduction took longer than half a second the position is read again before the order is sized, also when no exit was changed.



The basic sizing relationship is risk budget divided by loss per unit between entry and stop, including the instrument's point/tick value where appropriate. A smaller stop distance can produce a much larger size. Price movement, gaps, fees, and slippage mean actual loss can exceed the nominal budget.



1. Confirm the account, symbol, intended direction, and risk budget.

2. Stage the stop on the chart (the chart workflow uses a double-click), or enter the stop in the action's dialog when requested.

3. Check that a long stop is on the intended side below entry, or a short stop above it. Inspect the displayed risk and quantity before execution.

4. Choose the appropriate Risk action. The STP variants and stacked-target variants are separate configured buttons; inspect their scripts rather than inferring all differences from the abbreviation.

5. After a fill, verify the actual position, stop coverage, and target quantities against broker state.



A chart context command places a Risk Buy/Sell entry at the selected chart price. A buy above the current ask or a sell below the current bid uses a stop-limit entry, with trigger and limit at the selected price; the other side uses a limit entry. The menu identifies the intended entry type, and submission rechecks the current executable quote. A stop-limit may trigger without filling if the market moves past its limit. A staged protective stop is an input to the workflow; it is not by itself a live protective order.

A Risk limit entry that is resting is watched by the chart that placed it: that chart attaches the stop and the targets when the entry fills. Changing that chart to another symbol, clearing the staged line, or closing the chart (closing FastDOM closes it too) requests the cancel of the entry, and the activity log says so. Loading the same symbol again leaves the entry and the staged line as they are.



## Secure

Targets use the distance between the position's average entry and your new stop. If the market has already passed the nearest target, Secure shifts the whole ladder beyond the market while preserving that spacing. It does not stack all overtaken targets at the same price. Tick rounding can still merge targets whose spacing is smaller than one instrument tick.

Secure actions apply the configured protection/target workflow to a position. They are not an assurance that the position becomes risk-free. Confirm the direction, stop reference, active target template, and actual accepted exits. Do not treat a displayed stop line as proof of broker protection.



Read Order-management templates and reconciliation for how remaining percentages and resizing work. If an action is rejected because the stop, position, or account state is invalid, resolve that state rather than repeatedly pressing the button.



# Trading | Order-management templates and reconciliation

Configuration > Order Management defines reusable take-profit templates for stacked Risk and Secure workflows. Exactly one template is active. New, Duplicate, Delete, and the active-template control manage the list. Targets are ordered nearest entry first. To add a target, type in the empty bottom row of the TARGETS table; to remove one, select its row and press the Delete key on the keyboard; then press Save. So a plan with three targets instead of five is the same template with two rows removed and the last row at 100%.



## R multiples and remaining percentages

R is the absolute distance between entry and stop. A long 2R target is two such distances above entry; a short 2R target is below entry. The target percentage applies to the **remaining unsold quantity**, not always the original position.



Example: starting with 100 units, a 50% remaining target allocates roughly 50. Another 50% remaining target allocates roughly 25 of the remaining 50. A final 100% remaining target takes the tail. Integer rounding and minimum unit sizes affect small positions; review the actual generated quantities.



The last target should normally consume 100% of the remainder if the intention is to exit all units. The template is a plan, not proof of fills. Partial fills, rejected children, and broker-specific OCO handling can change the live state.



## Reconciler

General > Enable Reconciler allows existing protective quantities to be resized after confirmed fills to match broker position. It may increase, decrease, or cancel existing protection. It does not create missing protection or change prices. Enabling it is therefore a real order-management choice, not simply a display preference.

A resize counts only when the broker confirms it. If one resize fails or cannot be confirmed, the Reconciler stops that pass, leaves the existing protective orders in place, and shows **PROTECTION INCOMPLETE** with how much of the position has a confirmed stop (for example "Reported stops 220/327; 107 without confirmed stop coverage"), or says the coverage could not be read. Treat that message as a position that is partly unprotected: check the orders at the broker and add or fix the stop yourself. A broker can also accept an order and refuse it a moment later (Schwab can answer that way). FastDOM then checks the position's stops a second later, and if fewer shares have a stop than the position holds, **PROTECTION INCOMPLETE** says how many and names the refused order. That covers a refused bracket or resized exit, and a refused Reverse or percentage sale whose exits had already been cancelled or reduced. Nothing is placed in its stead. A common cause is the account's maximum order or position quantity; FastDOM does not split orders or work around a broker limit.

**RECONCILER: ... the broker refused the changed stop and cancelled the exit; the previous stop @ ... is back** follows a stop moved to a price the market crossed while the change was on its way (a stop dragged to just under the bid of a falling stock). The broker can take such a change and refuse the changed order a moment later, and then the stop, and the target paired with it, are gone. FastDOM reads what is left and places the stop you had, with its target, again for the shares that have no exit, unless a Flatten is closing the position. A stop of a trade you opened after a Flatten is put back as soon as that Flatten has finished its last check, a few seconds after its close; until the late evening of 21 December 2026 a refusal that fell inside those seconds was dropped, and those shares stayed without a stop. It first asks the broker what became of the order: a stop that filled, one that is still working, and one that you or a button cancelled while the change was on its way are not put back. If that order is refused too, **PROTECTION INCOMPLETE** says how many shares have a stop: place one yourself. Before 21 December 2026 the only word was **Move incomplete ... Protection may be missing**, and the shares stayed without a stop. When Schwab refuses the changed order and leaves the old one working, the message ends **Not changed: the order is still working as it was**. An order that had filled in full before its change arrived is reported as **Filled while being moved**, not as a move that failed. A Secure, a Risk button or a resize that comes to cancel the old stop while such a change is being confirmed is told by Schwab that the old order number can no longer be cancelled. FastDOM then asks Schwab what became of the changed stop under its new number: rejected or cancelled there without a fill, the old stop counts as gone and the button goes on to place its own stop and targets. Until the evening of 21 December 2026 such a Secure ended **SECURE INCOMPLETE ... Cancellation rejected** and placed nothing, and every later bracket on the symbol ended **BRACKET INCOMPLETE ... A replacement successor remains unresolved** until the next Flatten.

**RECONCILER ERROR: could not verify ... protection** means a check could not read the broker's orders or position, twice, and nothing newer is going to check again, for example when Schwab has refused the sign-in: check the orders at the broker. A check that fails is made once more a second and a half later, from fresh reads, and the notice appears only if that one fails too. Schwab answers about one read in a thousand with an error; before 21 December 2026 one such answer ended the check with the notice and the exits stayed at their old size. A check that a newer fill replaces part-way (you added again, or an exit filled) ends quietly, because the newer check reads everything again and reports its own result. An order you are still sending when a check reads (it has no broker id yet) is waited for, up to two seconds, instead of stopping the check. The same goes for a stop or target whose price is being changed: Schwab gives a changed order a new number, and for a second or two the old one reads as replaced while the new one is not in the list yet. The check reads again, for up to six seconds, until the new order shows (before 21 December 2026 a check at that moment showed RECONCILER ERROR with nothing wrong). A read of the old number that is answered after the new number is known is not taken for a missing order either: the order is read again under its new number.

An order you change in another program on the same Schwab account (its price or its size) gets a new number at Schwab, and FastDOM is not told it. About six seconds after it sees that, FastDOM reads Schwab's full order list and follows the changed order under its new number; the old number is dropped. A check or a percentage button used in those first seconds can still stop with a notice (a percentage button says that the exit orders could not be reduced first), because FastDOM concludes nothing from the old number alone. Before 23 December 2026 the old number stayed "working" in FastDOM for up to five minutes, and every check of that symbol in those minutes ended with **RECONCILER ERROR: could not verify ... protection**.

After an add, the exits are enlarged one at a time. A plain limit you placed by hand (a click on the DOM or the chart, or the order ticket) is the exception: it keeps the size you gave it. It is still made smaller or cancelled when the closing orders would exceed the position, and it is never enlarged. This holds after a restart of FastDOM as well, for limits placed since the version of December 30, 2026. Schwab refuses a quantity change on an OCO, so on Schwab each one is cancelled and placed again at the new size straight away; while one is swapped its shares have no exit until Schwab accepts the new one, about two seconds, most of it waiting for Schwab's answers, and until the last one is done the added shares have no stop or target. The position is read after the other exits, so shares sold meanwhile by an order that is not an exit (another program on the account, say) are not given a new exit. If Schwab refuses the new order after the old one was cancelled, FastDOM reads the orders and the position again and places it once more for the shares still without an exit; if it is refused again, **PROTECTION INCOMPLETE** shows how many shares have a stop. A read of the orders or the position that Schwab fails between the cancel and the new order is asked again, up to four times over about four seconds; before 21 December 2026 one failed read there ended the resize with **RECONCILER: ... cancellation completed but replacement could not be verified** and the cancelled exit was not placed again. That notice now means the reads kept failing: check the orders at the broker and place the stop yourself. If Schwab gives no answer (a timeout), the order is not sent a second time, because it may be working: the message says its outcome is unknown, and you check the orders at Schwab. Flatten stops the resize: from the moment Flatten starts on a symbol until a few seconds after its cancels finish, the Reconciler cancels and places no exits for that symbol, so a new exit never holds the shares the Flatten's close needs. A check stopped this way is made again when the Flatten is over, so a trade opened right after a Flatten and added to seconds later gets its stop enlarged; before 21 December 2026 that check was dropped, and the added shares stayed without a stop until the next fill. A new fill stops the resize where it is. If that fill was an exit (a target, a stop, Take 1), the Reconciler finishes the increase on its next pass and shows **RECONCILER: ... finishing the exit resize a fill interrupted**. It does this only when the broker's position is no larger than the position it was sizing for, less the fills FastDOM has seen since. If the broker reports more than that, nothing is enlarged and **PROTECTION INCOMPLETE** shows how many shares have a stop. A resize that was stopped part way, by a fill, by a read Schwab failed or by a Flatten, goes on with the sizes it had worked out as long as they add up to the position, so an exit that already has its new size is not swapped again. Before 22 December 2026 the position was divided anew from what the exits held by then, and every exit could be swapped a second time for a share or two while other shares were still waiting for their stop. Enlarging the exits after an add takes a few seconds for each exit. If the stop is hit in that time, it fills for the shares it covered and the added shares are left with no order: **PROTECTION INCOMPLETE: ... An exit filled before the added shares had their stop** says how many. FastDOM sends no order for them, because the stop price is behind the market by then: close them or place a stop yourself. Before 21 December 2026 nothing was said. The same notice ending **The exits filled for more than the position, which is now long ...** (or **short ...**) follows stops that are hit while the exits are still larger than the position, for example when part of it was closed a moment before and the exits had not been cut down yet: the extra shares are a new position on the other side, with no stop. Close them or place a stop yourself. Before it finishes the increase it waits for the broker's orders to stop changing. Unsettled reads and broker read timeouts are retried up to three attempts, independently of the passes needed to cancel and resize orders. If reads keep failing, **PROTECTION INCOMPLETE** reports the stop count when available, or explicitly says coverage is unavailable. A newer fill cancels the old pass and starts reconciliation for the new position. While a Risk or Secure button is still cancelling or placing exits, the Reconciler leaves the exits to it and makes its check when the button has finished (it waits up to 30 seconds). So a bracket that ends short of the position, for example **PROTECTION INCOMPLETE: accepted 2/5 OCO targets** because another button's order crossed it, is brought up to the position by the Reconciler afterwards. A Risk entry or Secure first cancels the exits that are working, and an order of the symbol that is still on its way to the broker (a Take 1 pressed a moment earlier) has no number to cancel by yet. The button waits for the broker's answer, up to three seconds, and goes on; the same for Cancel, Reverse and Stop BE. Before 21 December 2026 it gave up at once with **BRACKET INCOMPLETE ...: Unresolved order submission has no broker ID. No new orders sent** (or **SECURE INCOMPLETE ...**) and the position had no stop. Before 21 December 2026 a check that fell due while a button was at work was dropped, and the shares stayed without a stop until the next fill. Apart from this interrupted-increase case, a pass that follows an exit fill only reduces or cancels exits, never enlarges them.



## Verification workflow

After entry and after every partial exit, compare position quantity with accepted protective orders. Ensure no exit quantity could unintentionally reverse the position and that remaining exposure is protected as intended. Review the activity message if reconciliation cannot establish broker truth. OCO/bracket behavior is not interchangeable across brokers, and app-managed protection may depend on FastDOM remaining connected.

## Position templates: which one is active



In Configuration > Order Management, choosing a template in the dropdown opens it for viewing and editing; it does not make it the one your Risk Buy, Risk Sell and Secure buttons use. Press Set this template active for that. If you pick a different template and press Save without setting it active, FastDOM asks whether to make it active: Yes switches, No saves your edits and keeps the current one, Cancel returns to the screen.



## Protection after fills, at startup and after a reduction

After an entry fill, account snapshots can lag. FastDOM rechecks them and shows **PROTECTION UNVERIFIED** if it cannot establish that the add is reflected. A later changed account snapshot resumes reconciliation; quantities always come from broker-reported positions. The account can show a fill before FastDOM receives the fill itself: on Schwab, positions are read every few hundred milliseconds and an order's fill only when the order is read. Such a reading is believed and the fill is not counted a second time (before 21 December 2026 it was, and PROTECTION UNVERIFIED appeared with every share covered or the position already closed). The same holds when one reading shows several fills before any of them has arrived, for example Take 1 and a percentage button pressed together: each is counted once. An order that fills in part is counted for that part when it fills. Schwab has no "partially filled" state and goes on showing such an order as working with a filled quantity, or as cancelled with it once the rest is cancelled; before 22 December 2026 the part was not counted until the whole order had filled, so a target that filled in part and then rested could bring PROTECTION UNVERIFIED with every share covered, and shares added by a limit order that filled in part got their stop only when the rest filled. This applies to orders FastDOM sent since it was started. It also holds for an order of yours that Schwab lists, already filled in part, before Schwab has answered FastDOM that it took the order (a market order in a fast market); before 23 December 2026 that first part was not counted, and PROTECTION UNVERIFIED came up some twenty seconds later with every share covered. Each fill is counted once whichever way FastDOM hears of it. Until the afternoon of 22 December 2026 the same fill could be counted twice when an order filled in part and was then cancelled or filled for the rest, or when a stop filled just as a button asked for its cancel; PROTECTION UNVERIFIED with a reported position of 0 then came up a few seconds after the position had been closed, with nothing wrong. The notice still appears when the account does not show a fill FastDOM has received; review native position and stop coverage then. Outside regular hours the stop of a stock is one FastDOM holds, not an order at the broker; **PROTECTION INCOMPLETE** counts it as the stop of the whole position. Before the evening of 22 December 2026 it did not, and a target that could not be changed brought "Reported stops 0/81" with the stop in place. An exit that fills while its size is being changed brings no notice: its fill starts a new check. A symbol the account holds no position in counts as a position of zero, so the first entry of a session is checked like any other. An unverified check does not last: it ends when the next entry fills, or 30 seconds after the notice was first shown. From then on the reported position is used as it is, exits are sized for it, and leftover exits of a closed position are cancelled. When a position grows while its exits rest, the new size is divided among them in proportion to their current sizes, which is the shape the take-profit template gave them, in whole shares or contracts; each stop follows its target. When a position gets smaller, the farthest targets are reduced first, at every broker, and the nearer ones keep their size (see below). A broker can refuse an exit order for its own reasons. NinjaTrader accounts have a quantity limit per instrument ("Your maximum order quantity has been met ... Limit: 100"); a bracket leg that takes the total past it is rejected by NinjaTrader, FastDOM shows the rejection, and the position is left with exits for less than its size until the limit is raised in the NinjaTrader account or the position is smaller. When NinjaTrader refuses a change to a working order (for example a larger quantity past that limit), FastDOM shows NinjaTrader's reason and leaves the order as it is; the order can still be moved, resized or cancelled afterwards. On startup, enabled protection reconciliation checks native stop coverage and reports **PROTECTION INCOMPLETE** with the covered/required count. It reports a position with no stops only if that position has had stops: FastDOM remembers, across restarts, each position it has seen with a stop order, with a stop held by FastDOM, or with a Risk entry whose exits were still to come, until the position is flat and no order is working on it. A position that never had a stop, such as a long-term holding, is not reported; one whose stops are gone, for example stock stops that expired at the previous close, is. Stops that cover only part of a position are always reported. The record is the file positions-with-stops.json in the FastDOM data folder; it lists symbols, and identifies each account by a one-way code, not by its number. This startup check does not automatically replay an interrupted order submission.

If the working exits exceed the position after part of it was closed, FastDOM takes the difference from the farthest target and its stop first, then from the next one, and leaves the nearer ones as they are; a stop with no target goes before any pair. It checks again before it resizes a remaining pair. This keeps the exits within the position at every step. It works this way at every broker, for stocks and futures, and in Simulation and Replay; before 31 December 2026 only Schwab accounts did this, and at the other brokers every target was reduced in proportion. On every broker, an exit is cancelled or made smaller because the exits look larger than the position only after the orders, read again after the position, show the same: an exit that fills between the read of the orders and the read of the position would otherwise look like excess, and an exit still needed would go (21 December 2026, GOOG: a nearer target filled at that moment, the farthest was cancelled, and 5 shares had no exit for 6.5 seconds). Schwab rejects a quantity replacement on an OCO, so FastDOM resizes one by cancelling and rebuilding it without asking first. The rebuild still has a temporary protection gap; the app verifies cancellation and fresh residual exposure before replacement.



# Trading | Hot buttons, scripts, and keyboard shortcuts



**Arrange hot buttons:** Select **Arrange** in the HOT BUTTONS header, then drag a button onto the position you want. The highlighted button swaps places with it; other buttons stay put. Dropping in the margin of a button selects that same slot, and dropping outside the slots makes no change. The banner names the destination. When either button is full-width, entire rows swap; an incomplete half-width row must be completed before swapping it with a full-width row. Drag near the top or bottom to scroll longer lists. Each successful move is saved automatically; select **Done** to resume clicking buttons. Panel clicks are disabled while arranging, but keyboard shortcuts remain active. Flatten and Cancel Symbol remain full-width wherever you place them. Existing layouts keep their order until you arrange them. No JSON editing is needed.



Open the hot-buttons gear to edit visible actions. Each button has a label, appearance, and execution definition. Templates cover market and limit orders, dollar sizing, scale-outs, cancellation, risk entries, brackets, dialogs, and position management. Add/Delete and Up/Down change the layout; **Insert** replaces the script with the template chosen under **Insert template**. Save commits changes; Cancel discards the dialog edits.



## Configure buttons manually

The built-in set has six percentage buttons: **Buy/Cover 10%**, **25%** and **50%**, and **Sell/Short 10%**, **25%** and **50%**. Each sizes its order from the position you hold in the symbol at that moment, not from the Size box. Buy/Cover buys that share of the position: it covers part of a short and adds to a long. Sell/Short sells that share: it sells part of a long and adds to a short. With no position neither sends anything.

Until 24 November 2026 the built-in percentage buttons were one-way: **Cover %** acted only on a short and **Sell %** only on a long. A copy of FastDOM installed before then exchanges its untouched Cover and Sell buttons for the two-way ones the first time it starts, in the same places and with the same colours and shortcuts. A button you renamed or hid is left as it was, and so is one beside which you had already made the two-way button yourself. If you prefer a one-way button, add it as described below.

Uncheck **On** and press **Save** to hide a button from the trading panel. Its definition remains in Trading Controls so you can enable it again. Remaining buttons close the gaps; Arrange uses only visible buttons.

**Clone**, in the bottom row between **+ Add** and **Delete**, adds a copy of the selected button directly below it and selects the copy. Clone, Delete, Up and Down are greyed out until you click a row in the list. The copy has the same label, colours, behaviour, quantity and order settings, and no shortcut, because a key can belong to one button only. Change what you need, for example the label and the percentage, and press **Save**; until then nothing is kept. One difference to know: the two original **Risk Buy** and **Risk Sell** buttons take their targets from the Order Management template, while a copy of either uses the BRACKET line written in its script. The copy's explanation says so.

In Trading Controls, select a button to see its saved **Behavior**: **Built-in action** or **Script**. Built-in buttons show an explanation instead of an empty script box. The **Action** list contains the implemented actions; quantity controls appear for actions that use them. Price and order type follow the chosen built-in action, rather than a separate template picker. Click the background or text-color swatch to choose a palette color, adjust the color channels, or enter an exact hex value. Apply accepts the color; Cancel leaves it unchanged.

To create a short-only cover button, click **+ Add**, choose **Cover % — short only**, enter the percentage in **Value**, and set its label and shortcut. To buy the same percentage when long or short, choose **Buy / Cover % — add long or cover short**. For the opposite direction, choose **Sell / Short % — sell long or add short**. These combined actions use a fresh position and do nothing when flat. The separate Sell % action reduces longs only. Percentages must be greater than zero and at most 100, with at most two decimal places; whole-share quantities round up and are capped at the current position size. Labels are independent of the percentage, so update the label when changing the value.

Choose **Script** to edit code or insert a script template. **Insert template** replaces the code; it does not report the selected button's current behavior. Clearing code leaves Script mode selected and requires new code or an explicit switch to Built-in action before saving. Standard Risk Buy/Sell scripts still obtain their bracket ladder from the active Order Management template, as the editor explains.

Changing a default button's behavior or quantity creates an editable identity so Save cannot restore its old action. Changing only its label, colors or shortcut retains its identity. Flatten remains protected against conversion into an entry action. **Save** applies the edited list; **Cancel** discards it. Editing the settings does not execute a trading button.

## Configure with AI

In the hot-button editor (Trading Controls), Configure with AI… opens a box where you describe a change in words, for example "add a button that takes 15% profit", "make Flatten red", or "move Sell 25% above Sell 10%". Press Apply or Enter. The selected AI provider proposes the changes, FastDOM checks each one and applies it to the list in the window, and the rows it added or changed are marked with a dot in the AI column. Below the box you see what was done and anything that was refused, with the reason.

Nothing takes effect until you press Save; Cancel discards all of it, the same as for edits made by hand. The AI can add two kinds of button: a percentage button that trades part of the open position at market, and any built-in template, unchanged. A percentage button can be one-way (Sell % acts only on a long position, Cover % only on a short) or two-way (Buy/Cover % adds to a long or covers a short, Sell/Short % sells a long or adds to a short), and the AI can turn an existing percentage button into a two-way one. It can also rename, recolour, move, turn on or off, or remove buttons. When it gives a button a light colour such as gold, white letters turn black, so the label stays readable. It cannot write its own scripts, so a request that needs a new script is answered with an explanation instead of a button; use a template or type the script yourself. A request to take a percentage of profit adds both a Sell and a Cover button unless you name one side.

The AI sets a shortcut only when you ask for one, and a shortcut already used by another button or a keyboard-only action is refused. It edits this list only: it cannot press a button, place an order, or change brokers, accounts or risk limits. It uses your own Codex or Claude Code sign-in (Configuration > General > AI PROVIDER); each request is one AI request. Read every marked row before saving, and try a new button in Simulation first.

## Reading a script

BUY SIZE LMT ASK means a buy using the configured size at an ask-referenced limit. SELL PCT:25 MKT requests a partial-position market sell. A bid/ask offset changes the acceptable limit. CANCEL and BRACKET lines introduce additional operations; a multi-line button is not necessarily one atomic broker action.



These examples explain the notation, not recommended live orders. Use the template description and actual script as the source of truth. The words on the button can be changed independently of its logic. A "Sell" percentage action is not automatically appropriate for a short position; inspect whether it sells or covers.



## Keyboard-only actions

Use Keyboard-only shortcuts from the hot-button editor or the hotkey settings dialog. Add a binding, choose the action, capture a key gesture with the capture button, set its enabled and double-press options, then Save. Escape cancels key capture. Reset Defaults replaces your custom bindings; review before saving. In the hot-button editor, **Undo changes** puts the list back as it was last saved; the buttons of a new installation come back with Configuration > General > Reset selected.

The built-in binding **Emergency: Flatten+Cancel** (Ctrl+Shift+E, pressed twice within half a second) does for the keyboard what Flatten does: it cancels the working orders of the symbol in the DOM (from a chart: of that chart's symbol), then closes the position. A built-in binding you delete stays deleted. Combinations with Alt can be assigned. Holding a shortcut key down runs its button or action once, not again and again. **Share Size Preset 1** to **3** (Ctrl+1, Ctrl+2, Ctrl+3) set Size to 100, 200 or 500; in a chart they set that chart's quantity. **Increase Order Price** and **Decrease Order Price** (Ctrl+Up, Ctrl+Down) move the order ticket's limit price one tick, or its stop price when Type is stop market; with no price in the ticket the status line asks for one. In a chart they move the staged price, but not while a resting Risk entry uses it. These keys change only a quantity or a price and never send an order.



FastDOM has focus and typing protections, but do not rely on remembered factory shortcuts after customizing them. Read the actual assigned gesture. Only a keyboard-only shortcut can require a double press; a hot-button shortcut acts on one press, and no shortcut asks for confirmation. A keyboard binding can target a chart-context action; focus the intended chart and verify its symbol/account before pressing it.

A new installation gives these hot buttons a shortcut: Shift+B **Buy MKT**, Ctrl+S **Sell MKT**, Ctrl+F **Flatten**, Ctrl+R **Reverse**, Ctrl+X **Sell/Short 10%** and Shift+R **Risk Buy**. Its keyboard-only shortcuts are Ctrl+Shift+X twice (cancel every working order on the account, stops included), Ctrl+Shift+E twice (**Emergency: Flatten+Cancel**), Ctrl+T (**Take 1**), Ctrl+1 to Ctrl+3, and Ctrl+Up and Ctrl+Down. Ctrl+Shift+X acted on one press until 17 December 2026: an installation from before then is switched to two presses once, and clearing its double-press option in the hotkey settings dialog goes back to one press.



Practice configuration in simulation, including a focused text field, a different chart, and an open auxiliary window. Confirm exactly which window/context receives the action before relying on it live. Opening Help does not intentionally execute any trading command.



# Trading | Hot button script syntax reference

## How a script is read

A hot button's script is plain text typed in the Script box of the hot-button editor (Trading Controls). Each line is one command; a semicolon also separates commands, so `CANCEL ALL; BUY SIZE LMT ASK` is two commands on one line. Lines run from top to bottom, and if one fails the rest are skipped and a message appears on the status line. A line starting with `#` is a comment. Upper and lower case are the same. Words are separated by spaces, and an offset is written without spaces: `ASK+0.05`, not `ASK + 0.05`.

A script always acts on the symbol and account selected in the window where the button is pressed. If the Script box is empty, the button runs its built-in action instead, shown in the list in square brackets, for example `[SellPercent]`.

The commands are BUY, SELL, CANCEL, FLAT, REVERSE, BRACKET, SECURE and DIALOG. Anything else stops the script with "Unknown command".

## BUY and SELL

Form: `BUY size type price STOP price` and the same for SELL. Only the word BUY or SELL is required.

Size, one of:

- `SIZE`: the number in the Size box. This is also what is used when no size is written.
- A number, such as `100`: that many shares or contracts.
- `$500`: as many shares as $500 buys at the order's price.
- `$AMOUNT`: the dollar amount in the Amount box. With an empty Amount box the Size box is used; clearing the box is enough. A dollar size needs a price: with no quote for the symbol yet, nothing is sent and the button says so.
- `HALF`: half of the open position.
- `POS`: the whole open position.
- `PCT:25`: 25% of the open position, rounded up to a whole share.
- `RISK:$100`: as many shares as lose $100 if the stop on the same line is hit. Shares = risk dollars divided by the distance between entry and stop.
- `RISK:$RISK`: the same, using the amount in the Risk box. With an empty Risk box nothing is sent. An empty Size or Qty box likewise means no quantity: an order that needs it is refused.

Numbers in a script are written with a decimal point (`ASK+0.10`, `101.25`) and are read that way on any Windows regional format.

HALF, POS and PCT are sized from the open position. With no open position they fall back to the Size box, so `SELL PCT:25 MKT` pressed while flat sells the Size box quantity and opens a short. Keep those buttons for managing a position.

Type, one of:

- `MKT`: market order. This is also used when no type is written. Outside regular hours a market order on a stock is sent as a limit through the bid or ask, because extended sessions do not fill market orders: 10 cents through, or about 0.03% of the price when that is more.
- `LMT` followed by a price: limit order.

Price, one of: `ASK`, `BID`, `LAST`, `MID`, each optionally with an offset such as `ASK+0.05` or `BID-0.10`; a plain number such as `550.25`; or a value asked for with DIALOG, written `$STOP`.

On a stock, a limit priced through the market (above the ask for a buy, below the bid for a sell) is sent at least about 0.03% of the price through it: `ASK+0.05` on a $400 stock goes out at the ask plus 12 cents, and the standard Risk Buy's `ASK+0.10` at the ask plus 15 cents on a $500 stock. A limit at the bid or ask, or away from the market, is sent as written, and futures prices are never changed.

`STOP` followed by a price, at the end of the line, is the protective stop price for this entry. It is required with RISK sizing, where it sets the share count. It must be below the entry for a BUY and above it for a SELL, otherwise nothing is sent. STOP on a BUY or SELL line does not by itself place a stop order; the BRACKET line does that.

Examples:

- `BUY SIZE LMT ASK`: buy the Size box quantity with a limit at the ask.
- `SELL 100 MKT`: sell 100 shares at market.
- `BUY $1000 LMT ASK+0.05`: buy $1,000 worth with a limit 5 cents above the ask.
- `SELL HALF LMT BID`: sell half the position with a limit at the bid.
- `SELL PCT:25 MKT`: sell a quarter of a long position at market.
- `BUY PCT:25 MKT`: buy back a quarter of a short position at market.
- `BUY RISK:$100 LMT ASK STOP ASK-1.00`: buy at the ask, sized so a stop $1 below loses $100.

## CANCEL, FLAT and REVERSE

- `CANCEL ALL`: cancel every working order for this symbol on this account, and switch off a virtual stop armed for it.
- `CANCEL BUY`: cancel only the buy orders for this symbol, and a virtual stop that would buy (protecting a short).
- `CANCEL SELL`: cancel only the sell orders for this symbol, and a virtual stop that would sell (protecting a long).
- `FLAT MKT` (or `FLATTEN`): cancel the symbol's working orders and close the position.
- `REVERSE MKT`: cancel the symbol's working orders, then send a market order for twice the position so it ends the same size on the other side (at Alpaca two orders, the close first, as the Reverse button). With no position nothing is sent. On a stock outside regular hours it sends what the built-in Reverse button sends: a limit past the bid (to sell) or the ask (to buy) by the spread plus the Flatten limit offset, 10 cents at least. That is checked before anything is cancelled: with no quote it says REVERSE NOT SENT and cancels nothing. A button made from the Reverse template runs this script.

## BRACKET: a stop and targets

Form: `BRACKET STOP price T1 price size T2 price size` with as many targets as you want (T1, T2, T3 and so on). STOP is required; targets are optional.

BRACKET protects the entry on the line above it, or the open position when there is no entry line. It places the stop and the profit targets on the opposite side of the entry, and it first removes the exit orders that were already working for that symbol, so pressing an entry button again resizes the protection to the whole position. With no entry and no position nothing is placed.

In regular hours, and always for futures, each target is sent together with a stop for the same quantity as one target-and-stop pair; shares or contracts that no target takes get no stop, so let the last target take the rest (`REM:100`). With no targets, one stop order covers the whole position. These orders are GTC: they stay at the broker until they fill, you cancel them or the position is closed, so shares held overnight still have their stop and their targets the next morning, with FastDOM running or not. On a stock they work in regular hours only: between the close and the next open the stop cannot trigger and the targets cannot fill. Until December 30, 2026 a stock's were Day orders that ended with the regular session, and shares held overnight had neither the next day. On a stock outside regular hours the stop is a virtual stop that works only while FastDOM is running, and the targets are plain GTC limit orders, which also work before the open and after the close; the message says AFTER-HOURS PROTECTED. The entry of a Risk Buy or Risk Sell stays a Day order. When you close a position somewhere else while FastDOM is not running, cancel its stop and targets there as well: they no longer end with the day. A target already at or through the market is placed one tick beyond it. A stock's target price is rounded to the cent before it is sent, so FastDOM's record of the order holds the price the broker holds (before 22 December 2026 the record could keep a fraction of a cent that the broker never had). SECURE places its stop and targets the same way. If some pairs are refused, the message says PROTECTION INCOMPLETE with how many were accepted.

Prices in a BRACKET line can also use:

- `ENTRY`: the entry price, with an offset such as `ENTRY-1.00`.
- R-multiples: `ENTRY+2R` means the entry plus twice the risk, where 1R is the distance between the entry and the stop. For a short, targets are below: `ENTRY-2R`.

Target sizes, written after the target's price:

- `PCT:33`: 33% of the whole position.
- `REM:50`: 50% of what is left after the earlier targets. `REM:100` on the last target takes everything that remains.
- No size: the position is split equally between the targets, and the last one takes the remainder.

Examples:

- `BRACKET STOP ENTRY-1.00 T1 ENTRY+2R`: stop $1 below the entry, one target at twice that distance.
- `BRACKET STOP $STOP T1 ENTRY+1R PCT:33 T2 ENTRY+2R PCT:33 T3 ENTRY+3R PCT:34`: three targets of a third each.
- `BRACKET STOP ENTRY+1.00 T1 ENTRY-1R T2 ENTRY-2R`: for a short, stop above and two cover targets below.

On the standard Risk Buy and Risk Sell buttons the BRACKET line is written by FastDOM from the active position template in Configuration > Order Management, so change the template there, not the line.

## SECURE and DIALOG

- `DIALOG STOP`: ask for a price before the rest of the script runs, and make it available as `$STOP`. Any name works: `DIALOG TARGET` gives `$TARGET`. Cancelling the box cancels the script. When the stop was already chosen on the chart, the box is skipped.
- `SECURE STOP price`: for an open position, cancel its working orders and place a new stop with the full target ladder of the active position template, measured from the position's average price. The stop must be below the market for a long and above it for a short. The position is the one on screen; when the stop is on the wrong side for it, FastDOM reads the position at the broker once before refusing, because the screen can be a second behind a position that was just reversed (before 22 December 2026 Secure pressed half a second after a Reverse was refused with "SECURE: long stop ... must be below current market" and the new short had no stop). Usually written as `DIALOG STOP` then `SECURE STOP $STOP`.

## Complete examples

Risk-sized long with a stop you type and two targets:

- Line 1: `DIALOG STOP`
- Line 2: `BUY RISK:$RISK LMT ASK+0.10 STOP $STOP`
- Line 3: `BRACKET STOP $STOP T1 ENTRY+1R PCT:50 T2 ENTRY+2R REM:100`

Risk-sized short, same idea:

- Line 1: `DIALOG STOP`
- Line 2: `SELL RISK:$RISK LMT BID-0.10 STOP $STOP`
- Line 3: `BRACKET STOP $STOP T1 ENTRY-1R PCT:50 T2 ENTRY-2R REM:100`

Cancel the resting buys and re-enter at the bid:

- Line 1: `CANCEL BUY`
- Line 2: `BUY SIZE LMT BID`

Take 15% off a long position at the bid: `SELL PCT:15 LMT BID`. Take 15% off a short at the ask: `BUY PCT:15 LMT ASK`.

## Messages and limits

FastDOM does not check a script when you save it; mistakes show up when the button is pressed, as a message on the status line and no order. Common ones: "Unknown command", "Unknown price reference" (a misspelled ASK, BID, LAST, MID or ENTRY), "Expected price expression" (LMT or STOP with nothing after it), "RISK ORDER NOT PLACED" (no stop on the line, an empty Risk box, or a stop too close or too far for the amount), "BUY stop must be below entry", and "BRACKET: STOP price required". A risk-sized entry is not reduced to fit available funds; the broker checks buying power and can refuse it.

A script with several lines is several separate orders, not one all-or-nothing order. Every order still passes the normal risk checks. Try any new or changed script in Simulation, with and without an open position, before using it live.

# Trading | Orders, positions, risk gates, and failure handling

Orders lists working orders and supports individual cancellation plus Cancel All. Read account, symbol, side, quantity, type, price, and status together. An order can be pending, working, partially filled, filled, cancelled, or rejected; these are not interchangeable. A locally drawn line may lag the broker during reconciliation. A stop and target pair (one cancels the other) is one order and one row at Schwab, in Simulation and in a replay: its price shows both, for example 101.60 / STOP @99.00. At Alpaca and NinjaTrader it is two orders and two rows, the target and the stop; when one of them fills or is cancelled, the other is cancelled too.



## Risk controls

Execution goes through shared validation/risk paths. Depending on configuration, gates cover account permission, symbol restrictions, quantity/notional limits, quote freshness, spread, short selling, extended hours, rate limits, and confirmation thresholds. A confirmation threshold set in the risk profile file does not ask you anything: an order it applies to is refused with a message that it requires confirmation. Orders FastDOM places for you, such as protection and the trade copier's copies, are not held by it. There is no working daily loss limit: FastDOM does not stop orders after a losing day. A permitted order is not a guarantee of a safe position or an acceptable fill.



Do not disable a risk gate merely to make a rejection disappear. Identify its reason, intended account/symbol, input size, and current market data. Data staleness and missing prices can invalidate a risk calculation. Closing/reducing actions may have different eligibility from opening actions.



## Disconnection during an order

An HTTP timeout or missing acknowledgment does not establish that the broker rejected the order. The request may have reached it. Check the broker's open orders and position before resubmitting. Likewise, closing FastDOM does not by itself cancel broker-held orders or close positions.



## Daily verification

Before trading, reconcile open positions and working protection. After a partial fill or manual broker-side action, refresh and verify FastDOM catches up. At session end, confirm the intended remaining positions, GTC orders, and protection directly with the broker. App-managed features require a running connection; broker-held orders have their own lifetime.



When reporting a failure, provide the time, edition/build, broker mode, action label, instrument, and redacted status. Never include access tokens, API secrets, or full account credentials. Do not place a real test order solely to demonstrate a UI bug.



# Trading | Replacement and execution messages



## Verify executions separately from working protection



Take 1 with a resting target moves the farthest target tranche to a marketable

limit; it does not necessarily exit one share. If that target fills during the

change, FastDOM verifies the broker's execution and reports the actual filled

quantity and average price. A partial fill or uncertain replacement requires

checking the remaining orders at the broker. A confirmed target fill does not

certify protection for the rest of the position.



A cancellation rejected because the old order was replaced is not a rejection

of the trade. FastDOM must verify the replacement before declaring cancellation

complete. If the replacement identity is unavailable, the cancellation/flatten

workflow stays unresolved rather than sending another close. This reconciliation

hold is local to the running session; restarting is not proof that the broker

orders have been resolved. Verify orders and positions directly with the broker.



Long option descriptions in Account Positions wrap within the symbol column.

Hovering the description shows the complete broker symbol.



# Trading | Bracket placement sound



## One cue per placement



Regular accepted buys and sells play their placement cue from every entry surface, including DOM and chart clicks, when Order sounds is enabled. The cue confirms acceptance, not a fill.



Placing a bracket or Secure ladder plays the placement cue once, on its first

accepted order, regardless of the number of profit targets. A combined entry and

bracket action shares that cue. Separate placement actions still sound separately.

Every execution plays its own chime once per order: a rising triple for a buy fill

(including covers and buy stops) and a falling triple for a sell fill (including

sell stops). Rejection sounds are unchanged. The placement cue

does not mean that every protection leg was accepted; check the status and Orders

for incomplete protection.



# Charts | Chart toolbar, history, timeframes, and navigation

Open Chart from the main window. The chart has its own symbol, link state, timeframe/history selection, drawing state, indicator selections, and execution controls. Confirm its account context before using the order row.



Resize the chart by dragging any window edge or corner. The minimum is 640 × 520 Windows layout units; display scaling increases the physical pixel size. Toolbars wrap onto extra rows instead of shrinking their buttons, and the risk/secure buttons have a separate row. Your saved chart width is preserved when reopening. If multiple indicator panes need more room, use the chart area's vertical scrollbar; the trading controls and history slider remain visible. The mouse wheel over the chart continues to zoom candles. Enlarging the window gives more space to the chart and its panes without replacing your saved splitter settings.



## Top toolbar

The position box at the top right, just left of the clock, shows direction, quantity, average entry price, and an amount: **COST** for a stock or option, **NOTIONAL** for a futures contract. Either way the amount is absolute quantity × average entry price × contract multiplier. For a stock or option that is the entry cost, not margin or current market value. For futures it is the value of the contracts held at the entry price (32 /NQ at 26,232.55 × $20 a point = $16,788,832), not money paid and not the margin the broker holds, which is far smaller. The box disappears when flat. The average-entry line remains on the plot and carries two pills: the live unrealized P/L, recomputed from the current price on every repaint, and the side, share count and average entry (for example `LONG +25 @ 477.53`).



The symbol box changes the instrument. Star adds it to the main watchlist. Chain-link follows the DOM symbol. The timeframe/range selector controls candle aggregation and requested history. Refresh reloads data. Z− shows more candles; Z+ shows fewer, larger candles; reset returns to the default latest view. A new symbol or timeframe, Refresh and the extended-hours toggle go back to the latest 120 candles, unless Configuration > General > **Chart zoom on symbol switch** is set to **Keep current zoom**: then the chart keeps showing as many candles as you zoomed to with Z−, Z+ or the mouse wheel, refits the price axis to the new prices and returns to the latest candle. A symbol with fewer candles shows them all, and the next longer one gets your zoom back. The reset button always returns to the default.

A candle needs a trade. A minute in which nobody traded has no candle, so a contract or stock that hardly trades shows only a few, far apart, and its last price can be hours old while the bid and ask have moved on. Read the bid and ask in the DOM before you order such a contract. Volume on the newest candle counts each trade once.



For minute/hour charts, the selected history span bounds the displayed candles, including cached history and live updates. A span in days counts trading days: **5m · 3D** holds five-minute candles of the last three trading days, today included; some data sources also give the last hours of the day before them. Weekends and market holidays are passed over, so on a Monday a 5D chart still shows five days of trading. The few hours futures trade on some holidays are shown and do not count as a day. Yahoo keeps one-minute candles for seven days only, so a 1m · 5D chart on Yahoo can be shorter after a holiday. Until January 1, 2027 a span counted calendar days. The levels that FastDOM works out from a span in days (support and resistance, trendlines, ATR of higher timeframes) use the same trading days. The NinjaTrader bridge is asked for the calendar days that hold the span; update the bridge, compile it in NinjaTrader and restart NinjaTrader to activate this behavior. Provider delays and missing history can still affect loading.



Configs contains display/session settings such as Extended, extended-hours background, and Show Trades. Extended affects included history; Ext BG shades the extended-session background. Show Trades marks supported closed/standalone trades for the symbol with realized P/L. Do not confuse this with a live order acknowledgment.



Indicators opens the indicator list. A gear beside an indicator edits its supported parameters, color, width, or line style. Chart defaults in Application Configuration apply to new charts; restored workspaces keep their saved selections. Custom timeframe definitions are managed by the timeframe configuration dialog, which supports adding/deleting rows and saving the list.



Chart resizing preserves the familiar wide layout: risk buttons sit beside the OHLC/volume text, and Manage/Squawk/drawing controls stay on the right. In narrower windows, controls wrap and the risk buttons move to a separate row to avoid overlap.



## Reading the plot

The top quote/candle header describes the selected or current candle. The legend identifies enabled overlays. Candles show open, high, low, and close; volume occupies its own area. Auxiliary indicators can add panels beneath price. A timeframe such as **1m · 5D** loads five trading days of one-minute candles, but opens on the latest 120 candles so the bars remain readable (or on your own zoom when **Chart zoom on symbol switch** keeps it). The status line shows how many candles are visible and how many are loaded. Use Z-/Z+ to change candle density and the Older history/Latest slider to move through the loaded range. A chart scrolled into history can show old bars while the live quote continues elsewhere.



The chart's time axis, provider timestamps, and session-specific calculations are not all interchangeable clocks. Opening-range/session features follow their documented exchange-session conventions. Check the timeframe before interpreting a completed-bar signal: one bar on a 1-minute chart is not one bar on a 1-hour chart.

## Configure chart timeframes

Choose **Manage** at the bottom of the chart's timeframe list to open Chart Timeframes. For each row set **Each candle represents** and **Load history for**. History controls how much data is available through the chart's Older history/Latest slider; it does not change the initial 120-candle view. The preview becomes the chart dropdown label; select a row to enter an optional custom name. **+ Add** inserts a row below the selected one, starting from that row's settings; a row left without a name is named from its settings when you save, such as **1W · 20Y**. **Remove**, **↑ Move Up** and **↓ Move Down** edit the list before **Save**. FastDOM chooses source candles and aggregation automatically.



Candle units include Seconds, Minutes, Hours, Days and Weeks. Daily and weekly candles use an interval of one. Intraday history accepts Days or Weeks (seven requested days per week); daily and weekly history accepts 1, 2, 3 or 6 months, or 1, 2, 3, 5, 10, 15 or 20 years. Available history depends on the provider. Seconds require NinjaTrader history and its bridge limits requests to the latest three hours; Schwab and Alpaca do not supply second-candle history. The editor shows this limit and any unsupported combinations before saving. Existing presets retain their source request settings unless their interval or history is changed.



## Weekly candles

Each week is labelled by its Monday; 20 years of history gives the longest weekly chart. During the day the current week's bar updates its close from live prices, but that day's high and low from before the chart was opened are filled in only when the chart next reloads.



# Charts | Drawing tools, context menu, and price alerts

The drawing-tools button opens chart annotation tools. Drawing and order placement share the same plot, so read the active tool and context menu carefully. A visual line is not a broker order unless it belongs to an actual accepted order.



## Annotations

Use the available drawing tools for price levels, trend/structure annotations, and measurements. Select the intended timeframe context where offered. Saved chart drawings are visual context; changing a drawing does not inherently replace a broker order. A measurement is a distance calculation, not a prediction.



## Tool-by-tool reference

**Trend Line** joins two anchors over a finite span. **Ray** continues beyond an anchor in one direction. **Extended Line** projects the same relationship beyond both anchors. These extrapolations do not confirm future support/resistance.



**Horizontal Line** marks one price. **Vertical Line** marks a time/candle reference. Each is a single-point placement. **Text** prompts for a note and places that annotation on the chart.



**Rectangle** marks a zone across time and price. **Ellipse** highlights a region. **Arrow** draws a solid arrow pointing wherever you drag: press where the tail starts and release where the tip should be, at any angle. It is green when it points up the price scale, red when it points down and amber when it is nearly level. **Freehand** follows your drawing gesture. These shapes do not create orders or change indicator calculations.

**Arrow Up** and **Arrow Down** (Symbols) place a solid arrow with one click: green pointing up or red pointing down, its tip at the bar and price you click. Use them to mark entries, exits or turns.

**Drawing mode.** The ⚒ button beside the chart controls is a switch, like the link button. Click it: drawing mode turns on, the button stays pressed, the tool you used last is armed and the list of tools opens under the button. Pick a tool there, or just start drawing. The tool stays armed after each drawing, so you can place the same arrow, line or note again and again. While drawing mode is on, hovering over the button shows the tools again to pick another; while it is off, hovering shows nothing. Click the button again, or press **Esc**, to turn drawing mode off. While drawing mode is on, the chart shows "DRAWING: <tool> · click ⚒ or press Esc to stop".

**Colours.** Drawings are yellow until you choose otherwise. Right-click a drawing and choose **Drawings > Change color**, then pick a colour from the palette (yellow, white, cyan, blue, green, red, orange, purple, pink, gray). The colour is saved with the drawing, so it keeps it on every chart of that symbol and after a restart. Arrow Up/Down and the drag Arrow are coloured by direction until you give them a colour; choosing **Yellow (default)** puts a drawing back to its normal colours.



**Fibonacci Retracement** calculates reference fractions between chosen anchors. Reversing the anchors changes the direction of the measurement. **Percentage Measure** reports a price-range change over the chosen span; the result is a measurement, not realized account P/L. The move is read in time order, from the earlier bar to the later bar, whichever corner you drag from: a decline always shows as a negative percentage of the earlier (higher) price, in red. A fall from 241.72 to 134.76 reads -44.25% (106.96 / 241.72); the price that remains is 55.75% of the high, and regaining the high from the low would take +79.37%.



Select a tool, then place its required anchor(s) on the plot. Undo last drawing (shown as Ctrl+Shift+Z in the tool menu) removes the last annotation. Clear all drawings removes the drawing set, not broker orders. Do not use drawing deletion to try to cancel an order.



## Chart price actions

Right-click at the desired price to inspect the actual menu. Depending on position/context, actions include risk-sized limit entries, partial position limit exits (Sell position limit at 15%, 25%, 50% or 100% of a long position), a full-position stop loss, and Set price alert. The menu also offers a plain entry at the clicked price for the chart's Qty: Buy limit when the price is below the market, Buy stop limit when it is above (refused if the market is already through it). These orders follow the rule of a click on the ladder. A limit (the buy limit, the partial limits, a limit placed at a staged price) lasts as the TIF list of the order ticket says, Day or GTC, and on a stock also works before the open and after the close. A stop on a stock (the buy stop limit, the stop loss) is GTC and works in regular hours only. On futures the buy stop limit is a Day order and the stop loss GTC. The risk-sized entries follow the Risk buttons. On a working order it adds Cancel, and on a stop Convert to trailing stop. Menu labels include the selected price and sometimes quantity. Recheck these before choosing: the clicked chart coordinate can be far from the live market when zoomed or scrolled.



Double-click is used by the staged-stop workflow. Staging a stop feeds Risk/Secure actions; it does not mean an order is already working. Dragging an actual order marker can invoke order modification. Verify the broker's accepted replacement and quantity afterward; an optimistic marker movement is not final confirmation.

A working order for an option also shows on the chart of its stock: a dashed gray line with a label such as −8 OPT 140C 01/15 SL @2.48 (quantity, contract, which leg, the option's price). The line stands at the stock price at which the option would be worth about that much, worked out from the option's price and delta at this moment. It is an estimate and moves as they change; the order itself waits for the option's price, not the stock's. The × at the end of the label cancels the order. It is left out while the option's price or delta is missing, or when the estimate is far away from the stock's price.



## Price alerts

Choose Set price alert at the selected price. Select Above or Below and choose app sound, email, or both as supported. Create Alert records the trigger. App sound needs FastDOM running and audio available; email needs verified, enabled email preferences in Beta or configured SMTP settings in Developer. An alert is a notification and does not enter or exit a trade.

An armed alert shows on charts of that symbol as a dashed yellow line labelled ALERT with its price and ▲ or ▼; click the ✕ at the end of the label to cancel it. The alert fires once, when price crosses the level in the chosen direction, and is then removed. Alerts that have not fired are kept when FastDOM restarts.



In Beta, open Configuration > General > Email communications, enter your receiving address, and send a verification code. Enter that code, verify the address, then save Receive price alerts. Product updates are a separate optional choice and default to off. Email changes take effect immediately; Remove email clears the address and both subscriptions. FastDOM must be running for chart price alerts to fire.



Developer retains personal SMTP setup and Send test email. Those sending credentials are not used or included in Beta.

## Trailing a stop from the chart



Right-click a working stop order on the chart. Convert to trailing stop asks for a distance in points and then walks the stop behind the best price on every quote. Convert to AI trailing stop asks for nothing: it starts trailing at the gap the stop has at that moment, and the selected AI provider reviews recent 1-minute and 5-minute bars, ATR, the fast and slow averages, VWAP, the day's range, your entry and the current stop, and sets how tight to trail. Each answer also sets when the AI looks again, between 20 and 120 seconds; a review comes sooner, but not within 15 seconds of the last one, when price runs half an ATR past where the last review saw it. It can also name a structure level, such as the last swing low, for the stop to sit beyond. The level is checked against the price at the moment the AI answers, which can be a minute after it was asked: a level the market has reached in the meantime is ignored. FastDOM applies that setting on every quote, so the stop reacts between reviews. While the AI is managing a stop, its marker on the chart reads AI STP (or AI SL) instead of STP, and returns to the plain label when AI trailing ends. The reason for each setting appears on the chart's status line. Stop AI trailing in the same menu ends it and leaves the stop where it is.

The AI is told which session it is (regular, pre-market or after-hours) and the current spread. Outside regular hours it is asked to give more room, and FastDOM enforces a wider minimum: the distance is never less than two spreads or half a 5-minute ATR, against one spread or a quarter of an ATR in the regular session.

A virtual stop (the dashed S pill marked V-Stop, used for stocks when the broker will not hold a stop order, such as before the open and after the close) has the same choice: right-click the pill and choose Convert to AI trailing stop. The AI decides the distance and structure level in the same way, and FastDOM moves the virtual stop's price on live quotes. It only moves toward price, never away, and it is kept at least one full spread from the bid (for a long) or the ask (for a short) so a wide quote does not trigger it. The pill reads AI V-Stop while the AI is trailing it. Like a broker stop or limit pill, the virtual stop pill also shows the profit or loss the position would close with at that price. When the stop is hit, the virtual stop exits exactly as it would without AI trailing; outside regular hours that exit is a limit order and can miss in a fast move. While no session is open (overnight and weekends) the virtual stop holds, the AI is not asked, and trailing resumes with the next session. Stop AI trailing leaves the virtual stop armed at its last price. Dragging the pill yourself still works and the AI continues from where you put it. All of this needs FastDOM to stay running: a virtual stop does not exist at the broker.



Both kinds only ever move the stop toward price; a wider setting never loosens a resting stop. For the AI version the distance is limited to between a quarter of an ATR and four ATRs, the stop is kept at least two ticks from the market, and the AI cannot cancel, sell or change targets. If the AI is slow, unreadable or unavailable, trailing continues at the last distance and the status line says so. Trailing works only while FastDOM is running and receiving quotes; if it closes, the stop stays resting at the broker at its last price. Each review is one AI request, so a managed position uses one request every 20 seconds to 2 minutes, as the AI chooses, and more often while price runs fast. The AI's choices are judgement, not a tested edge.



# Indicators | EMA, VWAP, Bollinger Bands, and ATR

These are descriptive calculations on available data. Enable them from Indicators. The gear controls supported parameters and styling. The names in the Indicators list show the settings in use, for example Bollinger Bands (20,2) or MACD (12,26,9), and the legend names each moving average by type and period, such as EMA 20.



## Moving averages (EMA and SMA)

The moving averages are listed at the top of Indicators. A new chart starts with EMA 9 (yellow) and EMA 20 (blue) unless you have saved other defaults. **+ Add EMA / SMA** adds a line, up to 32; the gear beside a line sets its type (EMA or SMA), period, colour, width and line style, and × removes it. Every line is calculated on the close. **Use as defaults** saves this chart's list for charts opened later; charts already open keep their own. Configuration > Indicators edits the same default list.

An exponential moving average weights recent closes more heavily; a simple moving average weights its last closes equally and starts once that many bars are loaded. A shorter period reacts faster but changes direction more often; a longer period is smoother and lags more. Price crossing an average or a fast/slow crossing can describe a change in recent trend, but is not an automatic entry signal. Changing timeframe changes what a period represents. Moving averages are display-only.



## VWAP

Volume-weighted average price summarizes traded price weighted by volume within the calculation's session/data scope. It is useful as a location reference, but the result depends on available bars, volume, and included session. Missing or different feed coverage can produce a different VWAP from another platform. On a FastDOM chart a stock's VWAP starts over at 20:00 New York time, so the hours after the close count with the day they follow; a future's starts over at the 18:00 New York reopen. Candles without volume add nothing, and while the day has no volume at all, as before the open on Yahoo data, no VWAP line is drawn. VWAP is neither a guaranteed support level nor a broker execution benchmark supplied by FastDOM.



## Bollinger Bands

The center is a moving average and the envelope reflects dispersion over the configured period and multiplier. Wider bands indicate greater recent variation; narrower bands indicate less. Touching an outer band alone does not establish reversal. The default label is 20,2, but settings can change it.



## ATR Trailing Stop

A volatility trailing stop drawn on the price chart. While the side is long the line sits under price at the close minus 3 average true ranges (10-bar simple average) and only ever rises; when a bar closes below it the side flips, and the line moves above price at the close plus 3 average true ranges and only ever falls until a close above it flips back. Each side has a line of its own: it ends at the bar where the side flips. The legend shows the settings, the current side and the stop price, for example STOP 10,3 LONG 7652.18. The gear changes period, multiplier, color and line. Turn it on under Indicators. The defaults are the values that best reproduced the trailing stop on one Linda Raschke 2-minute S&P chart (within about 0.7 points on average, read from a screenshot); she does not publish her formula, so treat it as a close copy. It is a display line only: FastDOM places, moves and cancels no orders from it, and it is not connected to virtual stops or protection.



## Keltner Channels

The center is an exponential moving average of the close and the bands sit a multiple of the average true range away, so their width follows how far bars travel (gaps included), not how scattered the closes are as Bollinger Bands do. The default is 20 bars and 2.5 ranges, the setting Linda Raschke uses on her charts; the gear changes period, multiplier, color and line. Turn it on under Indicators. A close outside a band shows an unusually stretched move; it does not say whether the move continues or reverses.



## ATR gadget

ATR measures typical true range, including gaps: here a 14-bar Wilder average over the completed bars of the timeframe you pick. Enabling ATR shows a movable picker with 5m, 15m, 30m, 1H, 4H and Daily. The chart draws ATR H and ATR L that distance above and below an anchor: yesterday's close for Daily, and for the other timeframes the close of that timeframe's last completed bar, so those lines move as its bars complete (the chart re-reads them every 30 seconds). These are volatility-based distances, not guaranteed daily boundaries. A daily ATR and a five-minute ATR measure different horizons. Read the selected timeframe and source before comparing levels.



# Indicators | Prior OHLC, premarket, opening range, and Location

These features organize price by session and nearby reference levels. They do not independently submit orders.



## Prev OHLC and Pre Mkt H/L

Prior-session open, high, low, and close provide historical reference prices. Premarket high/low describe the configured premarket session's extremes. The calculation needs the appropriate historical session, not just today's visible candles. If source data is absent, do not substitute an arbitrary visible bar for yesterday's session.



## ORB 15/30/60

Opening-range boxes begin at the regular-session open, 9:30 New York time (08:30 Central), and cover 15, 30, or 60 minutes. The hours follow New York time whatever time zone the PC is set to; so do the shading of extended hours (everything outside 9:30 to 16:00 New York time) and the premarket high and low (4:00 to 9:30 New York time). Until a range completes, its developing high/low can change. A later break of the range is a price event, not proof of a profitable breakout. Futures overnight ranges and equity regular-session ranges are different concepts.



## Location chip

Location compares price with enabled anchors such as previous-session levels, premarket levels, and VWAP. It indicates whether price is at a reference and estimates room in ticks to the next level above/below. It respects each contributing level's display toggle, so switching an anchor off can change the result.



NO LOCATION means the feature has no qualifying nearby anchor; it is not missing account authentication. Green/red room coloring compares space with the approximate round-turn cost wall. It is a contextual estimate, not a promise that a trade clears costs or reaches the next level. Move the chip if it obscures the plot.



Practical workflow: load enough history, enable only the references you use, verify their session labels, and compare current location with both next levels. Do not confuse a chart's historical crosshair value with the current market price.



# Indicators | Camarilla levels and Camarilla Plays

Camarilla projects intraday reference levels from the prior regular-session high, low, and close. FastDOM prefers its dedicated prior-RTH calculation and can fall back to available prior-daily data. The legend identifies RTH or prior-daily so you can see the source.



## Reading the levels

R levels are upper references; S levels are lower references. The chart emphasizes R3/R4/R6, S3/S4/S6, and CP. CP is the central pivot. BC and TC define the central pivot range (CPR), shown as a band where visible. Price tags identify a level and its value. Levels outside the visible price range may not be drawn.



The context label classifies CPR width relative to the prior range as "trend day (narrow CPR)" or "range day (wide CPR)." These labels describe a heuristic expectation, not a known outcome for the current day. A narrow range does not guarantee trending price.



## Camarilla Plays study

Enable Camarilla first, then Camarilla Plays. The study looks for documented fades: price tags an R3/R4 or S3/S4 reference and closes back across it, with B/S order-flow tilt supporting the direction. The visual shows the entry-to-target area toward CP and marks target/stop outcomes.



The Alerts option adds a sound/activity message when a qualifying setup first appears live, with deduplication per session/level. It does not submit an order. This is a visual study; its edge did not pass the project's validation. Historical shaded successes must not be treated as a validated trading strategy.



## Setup and troubleshooting

Use a symbol with prior-session history, Refresh, and inspect the source label. If values differ from another platform, compare session boundaries, close definition, daily/RTH source, and included history before assuming arithmetic is wrong. The caption shares the indicator legend so it does not overwrite EMA text.



# Indicators | Higher-timeframe support/resistance and trendlines

Show 1H Levels, Show 4H Levels, and Show Daily Levels use independently fetched higher-timeframe bars, even when the visible chart is on a shorter timeframe. They derive structure from swing fractals and prior-period references. Changing the visible chart timeframe does not simply relabel its candles as higher-timeframe data.



## Support/resistance zones

Zones are bands rather than exact guaranteed turning prices. Their displayed role can change as price crosses/retests them. Multiple nearby zones may overlap; highlighted or selected subsets emphasize relevant structure. A chart zoom can reveal or hide zones because rendering considers the visible price range.



Confirmed swings require subsequent bars. A level that becomes known later must not be interpreted as if it had been available at its original turning candle. Missing higher-timeframe history can leave these overlays empty while the main chart still works.



## Trendlines 5m + 1H

This feature projects support/resistance from confirmed swing anchors in five-minute and one-hour series. Lines are visual context and can become stale or invalidated. A projected line is not a scheduled order price. The legend counts the relevant displayed families.



Check Trend optionally asks the selected AI model to review completed-candle anchors. It is display-only and does not execute a trend-following trade. If the AI provider is unavailable or the review fails, inspect the activity result; retained existing lines are not evidence of a newly successful AI review.



Recommended setup: enable one higher-timeframe family first, identify its source, then add another only if it helps distinguish immediate and broader structure. Too many enabled overlays can obscure candles even when every calculation is correct.



# Indicators | MACD, RSI, Vortex, and Chop Detector

These indicators summarize momentum or market condition. Their panels and traffic lights are observations, not broker instructions.



## MACD

MACD compares fast and slow exponential averages. Its signal line smooths that difference; the histogram shows their separation. Standard defaults are 12/26/9 and the gear changes supported periods/style. A positive MACD is not the same statement as a rising histogram. Crossovers in a sideways market can repeatedly reverse.



## 3/10 Oscillator (LBR)

Linda Raschke's 3/10 oscillator, drawn in the MACD pane in place of MACD (turning one on turns the other off). The fast line is the 3-bar simple average of the close minus the 10-bar simple average; the slow line is the 16-bar simple average of the fast line; the bars show the fast line's own height from zero, as on her charts. The periods are fixed. In a steady trend the bars stay on one side of zero while the fast line keeps dipping to the slow line; that combination, with price giving little back, is what she calls a creeper trend. Read it for shape: the slow line's direction describes the trend, and a fast line that pulls back toward a rising slow line and turns up again is the pattern she calls an Anti. FastDOM draws the lines only; it marks no setups and gives no buy or sell signal from them. The pane label says which side of zero the fast line is on and whether it is above or below the slow line.



## RSI

The RSI panel uses Wilder RSI, conventionally a 14-period measure, with configurable overbought/oversold thresholds commonly shown as 70/30. An extreme reading describes recent directional imbalance, not a guarantee of immediate reversal. Strong trends can remain extreme. The RSI panel is separate from RSI × Book, which additionally requires resting-book data.



## Vortex

VI+ and VI− compare directional movement over the configured period, with a 1.0 reference. Crossovers can suggest a change in trend structure, but frequent crossings can also indicate chop. The chart uses cyan/red lines. This overlay is display-only and does not create orders or standalone alerts.



## Chop Detector

The traffic light represents the current chop/whipsaw danger estimate: green means lower indicated danger, yellow caution, and red higher danger. Green does not mean a trade is safe or has positive expectancy. Read it together with volatility, spread, trend structure, and the timeframe used.



If an oscillator differs from another platform, compare warm-up history, input prices, period, smoothing method, and session inclusion. A short history can produce a different initial value even when later values converge.



# Indicators | Coverage and B/S Detector

These features transform candle/volume observations into visual context. They are different from native bid/ask trade classification and should not be treated as interchangeable evidence.



## Coverage projection

Coverage estimates a probable next-candle retracement using completed-candle history. The plot/legend can show a retracement ratio, historical hit rate, and sample count. These describe the calculation's sample, not a calibrated promise that the next candle follows the projection. A small sample, changed volatility, or missing history can make the context weak. The projected area is not a working order.



## B/S Detector

The buy/sell detector is an EMA-25 signed-volume oscillator on an approximately ±100 scale. The zero line separates its estimated buying/selling tilt; ±10 bands identify stronger sustained phases. The selector switches Tick rule and Movement classification modes. A mode change changes how volume is assigned or weighted and can change the line without any new trades.



Unlike a footprint built from native bid/ask executions, candle/tick-rule estimates cannot recover every actual aggressor. Use the source appropriate to the question. Camarilla Plays can use the B/S tilt as confirmation, but that does not transform the study into an automated or validated strategy.



# Indicators | Cumulative Delta and Delta Scalper

Executed delta compares volume traded at the ask with volume traded at the bid. Cumulative Delta aggregates that difference through the session and can display bar values and price/delta divergence markers. It needs usable classified trade data; ordinary OHLC candles alone do not provide true execution-side detail.



## Interpreting divergence

Price making a new low without a matching delta low can indicate a difference between price movement and aggressive selling. It does not prove absorption or guarantee reversal. Session reset, missing prints, provider coverage, and a change in contract can also change cumulative totals. Compare the same instrument and session when comparing platforms.



## Delta Scalper Signals

This is a deterministic completed-bar setup detector combining location such as VWAP/recent structure, normalized delta, divergence or reversal evidence, and price confirmation. It plots LONG/SHORT context. It does not send a broker order, and its eligibility rules are not replaced by an LLM.



## Practical setup

Confirm native trade collection and a populated footprint/delta series. Enable Cumulative Delta, then Delta Scalper if desired. Wait for completed bars rather than treating a still-forming bar as confirmed. Read signal time and direction alongside the price chart and source freshness.



An absent signal can be a valid result when the conditions are not satisfied. Do not infer a broken indicator solely because candles are moving. Conversely, a blank delta series should prompt a data-source check rather than a parameter change. A marker is a historical or current analytical event, not a position or fill.



# Indicators | Liquidity, Volume Levels, and L2 Imbalance

These tools examine different kinds of activity. **Liquidity** uses resting orders. **Volume Levels** uses executed volume. **L2 Imbalance** compares resting bid-side and ask-side quantities. A resting order can be cancelled without trading; executed volume has already occurred.



## Liquidity bands

The chart highlights concentrated resting depth as possible support/resistance context. Distance filters and displayed depth determine which concentrations qualify. A wall can move or disappear, so its presence does not guarantee support. If the provider offers only top-of-book, do not expect a complete deep-book structure.



## Volume Levels

Volume Levels estimates high-volume price areas from the loaded candles by spreading each candle's volume evenly across its low-to-high price buckets. It is not an exact execution-by-price profile or native bid/ask classification. Distance filtering keeps nearby noise from dominating, and the visible price scale determines which nodes can appear. The bands are not pending orders. An old node may matter as context, but the chart does not know whether participants still hold those positions.



## Volume Profile

Chart > Indicators > **Volume Profile** draws the volume traded at each price as a histogram on the right of the price pane. Beside it, choose what it counts: **Bars on screen** (it follows scrolling and zoom) or **Today** (all of today's bars, wherever you have scrolled).

- **POC** (yellow line): the point of control, the price row with the most volume. Price often returns to it, and it is where buyers and sellers agreed most.
- **VAH / VAL** (dashed cyan lines): the top and bottom of the value area, the rows around the POC that hold 70% of the volume. It is built outward from the POC, adding the two rows above or the two rows below, whichever traded more. The rows inside it are drawn brighter.
- **From trades**: when FastDOM has recorded the trades at each price for these bars (the same data as Footprint), the profile is exact and each row is split into buyer-initiated volume (green) and seller-initiated volume (red). This needs the symbol's trades to be streaming, so it covers the current session for symbols you have open.
- **Estimated from candles**: otherwise each bar's volume is spread evenly over its high-to-low range, as Volume Levels does. The shape is close on one-minute bars and coarser on longer bars, and there is no buyer/seller split. The label at the bottom of the profile says which one you are looking at, and says when trade data covered only part of the bars.

Row height is a whole number of ticks, about one row every five pixels of the price pane. It is a display: it places no orders and changes no levels elsewhere.



## L2 Imbalance panel

The symmetric imbalance compares bid and ask resting size around a zero center. Positive/green is bid-heavy; negative/red is ask-heavy. Live sub-bar sampling can show changes within a candle. FastDOM records the imbalance about once a second for every symbol whose live book it is receiving. With the panel on, the chart loads up to the last 24 hours of those readings for its symbol, so the line has data only for times when that book was arriving.



## Absorption Alerts

This separate toggle combines a completed-bar price/delta divergence at an extreme with a persistent opposing book lean. It can show a chip and play a sound. It is independent of whether the imbalance line is displayed, so turn off Absorption Alerts itself to silence it. It never submits an order.



If a large wall appears without corresponding tape, it is still resting liquidity. If price moves despite the wall, avoid concluding that the display predicted a guaranteed reversal.



# Indicators | Near/Deep Book and RSI × Book

These features relate resting-book structure to other observations. They need real multi-level depth and enough live samples; a price chart alone is insufficient.



## Near/Deep Book

Near depth covers a narrow neighborhood around price (approximately ±0.1%); deep depth uses a broader region (approximately ±0.7%). The deep series is an area, the near series a line, and orange columns mark stronger opposition. ALIGN and N/D state tags summarize their relationship. Both are measured around the middle of the order book itself, as in L2 Heat, so they stay right outside regular hours when the last quote stands still. Without an order book (in a replay, or with a source that has none) the pane waits for samples.



The header estimates rolling lead/lag relationships of near/deep imbalance and spread with forward one- and three-minute returns over roughly 90 minutes. DEPENDENCY turns amber only when the configured test identifies a relationship; gray means no qualifying relationship is established now. A sample correlation is not a permanent market law.



When qualifying dependence and a stable lean are present, one-shot direction markers/sounds can occur. Direction incorporates the sign of correlation, so a mean-reverting relationship can invert the raw lean. Cooldowns, drift gates, and minimum stability suppress repeated/conflicting calls. This remains display-only, not auto-entry.



## RSI × Book states

- **CUSHIONED DIP:** oversold with bids stacked; mean-reversion confluence.

- **NO FLOOR:** oversold without a qualifying cushion; warning against assuming support.

- **CAPPED:** overbought with supply overhead; potential fade context.

- **SQUEEZE FUEL:** overbought with bids stacking; warning against mechanically fading strength.



The Alerts option adds chart state-change markers and requires RSI × Book enabled. A state label explains a combination of inputs, not a guaranteed next move. Missing depth or insufficient persistence can mean no state is available even with a valid RSI value.



# Indicators | Big Trades and Momentum Swing

## Big Trades

Big Trades groups same-side native prints within a short interval (500 ms) into larger trade clusters and draws bubbles. Green denotes classified buying and red classified selling; bubble numbers represent instrument units/contracts according to the feed. Top 10, Top 25 (the default) or Top 50 sets how many of the session's largest bursts are drawn. The box beside it sets a minimum burst size in shares or contracts; 0, the default, sets no minimum. Fewer bubbles appear when bursts are below that size or outside the visible chart. Checking Signals also turns Big Trades on. NinjaTrader says itself whether a trade was a buy or a sell. Schwab and Alpaca do not: FastDOM compares the price of each trade with the bid and ask of that moment. At the ask or above it counts as a buy, at the bid or below as a sell; a trade in between belongs to neither and is left out. Alpaca trades that an older version stored carry no such mark, so their bubbles are missing.



The grouping is an estimate of related prints, not proof that one institution submitted a single order. A large sell cluster with little downward progress can suggest absorption; a large buyer followed by sustained progress can suggest initiative. The Signals option adds battle-outcome markers based on subsequent price behavior, including an absorption marker. It is display-only.



## Momentum Swing

Momentum Swing is a one-minute momentum/breakout composite. It has **Alerts Only** and **Auto-Trade** modes. Alerts Only is the default; explicitly choosing Auto-Trade authorizes bracket-entry behavior through the shared order service and risk checks. This is an important exception to the display-only nature of most indicators.



Historical validation in the project was instrument/data-specific. It is not a promise of future performance or permission to transfer the same assumptions to another symbol, feed, or timeframe. Confirm input coverage, eligibility, account, size, and protection before enabling active execution.



When active, inspect the strategy's lifecycle and actual broker position/orders. A visual signal does not prove an entry was accepted; risk gates or lifecycle conditions can prevent submission. Switch back to Alerts Only to stop requesting new automated entries, and independently verify the treatment of any already open position/protection. Do not assume closing a chart cancels every broker-held order.



# Options | OPT chain and contract selection

OPT opens the options chain for an underlying. Enter/check the underlying, use Load Expiries, choose an expiration, and Load Chain. Read calls and puts, strikes, bid/ask, and the fields provided by your data source. The selected contract is a distinct instrument from the underlying stock. With option prices from Alpaca (an Alpaca account, or Simulation with the Alpaca feed) the line at the bottom of the window says "Indicative prices, not the live option market". Use such prices to study contracts; the price you can trade at may differ.



## Workflow

1. Verify the underlying and current underlying price.

2. Load available expirations and choose the intended date. Similar-looking contracts with different dates are not interchangeable.

3. Inspect call/put, strike, spread, quote age, and liquidity for the specific row.

4. Use Add to Watchlist for a contract you want to track. Adding a contract does not submit an order or grant options trading permission. A contract added from Alpaca's indicative prices shows a dash under LAST, because FastDOM receives no live price for it.

5. Before any later order, confirm the complete contract symbol and quantity in the execution context.



Contract quantity is not share quantity. Premium, contract multiplier, exercise/assignment conditions, and broker permissions affect exposure. FastDOM's displayed analytics do not replace the broker's option approval or order validation.



## If the chain is empty

Check market-data authorization separately from account login, the underlying format, expiration selection, and whether the provider returns that chain. Use the displayed error or activity message. A stock chart loading successfully does not prove options-chain entitlement.



Chain snapshots are point-in-time observations. They are not an event-level record of all option trades. Open interest and volume have different meanings and update schedules; do not treat a volume change as verified new open interest or confirmed buying pressure.



# Options | Options Trader: spreads at one net price

More > Options Trader builds a multi-leg option spread and sends it as one order at one net price. The supported strategies are vertical (call or put), iron condor, iron butterfly, butterfly (1-2-1), condor, straddle, strangle, calendar, and diagonal. Spreads and single options can be sent on a Schwab or an Alpaca account. On any other broker, the order is refused before anything is sent. An order is sent on live option prices only. An Alpaca account gets them when its data feed in Configuration > Brokers is Schwab, which needs a Schwab sign-in. With option prices from Alpaca (an Alpaca account on Alpaca's own feed, or Simulation with the Alpaca feed) you can build, scan and score spreads, but not send them. At Alpaca the account needs options level 3 for spreads, every sold contract has to be covered by a bought one in the same order (so no short straddle or strangle), and an order for the opposite side of a contract that already has one working is refused. Review position, closing a spread and IV rank also need Schwab's option prices. Alpaca's are free indicative prices, not the live option market, so the window marks them INDICATIVE ONLY.



## Build a spread

1. Enter the SYMBOL and press Load. Choose the EXPIRATION, and for a calendar or diagonal also a BACK MONTH.

2. Choose the STRATEGY, then Call or Put where it applies, and Buy or Sell. Buying usually means paying a net debit; selling usually means receiving a net credit.

3. Set the center STRIKE, the WIDTH and, for condors and strangles, the GAP with the − and + buttons. For a diagonal, choose the BACK STRIKE directly: it may sit on either side of the front strike. Below the front strike (calls) or above it (puts) is the conventional in-the-money diagonal; the other side is the out-of-the-money orientation, and the strategy name says which you have built.

4. Check the legs table: action, expiration, strike, type, bid, ask, mid, and delta for each leg.

5. Set QTY (number of spreads) and TIF (Day or GTC). Each leg trades its ratio multiplied by the quantity.



## Net price and risk

NET PRICE is always entered as a positive number per spread. Mid prices every leg at the middle of its bid/ask. Natural buys legs at the ask and sells legs at the bid. Natural is an indicative crossing price, not a guaranteed fill. The ±.01 and ±.05 buttons adjust the price.



AT EXPIRATION shows max profit, max loss, breakevens, a payoff chart, and a model profit estimate for the entered price and quantity. A max loss of UNLIMITED means the spread has undefined risk (for example, a short straddle or strangle). Calendars and diagonals depend on the back month's remaining value, so on the ticket only their maximum loss is stated: the price paid, plus the gap between the strikes when the bought back-month strike is further out of the money than the strike sold (a call bought above, or a put bought below, it). In a Find trades list, a calendar's or diagonal's MAX P, PROB and AI EV are model estimates at the front expiration that assume the back-month option keeps its current implied volatility, so they carry more model risk than the figures for single-expiration spreads. The profit estimate is a lognormal model based on the legs' implied volatility, without drift. It is a model estimate, not a forecast or a success rate. It is shown as n/a when two expirations are involved or no implied volatility is available.



## Review & Send

Review & Send opens a review of the opening order: the masked account, each BUY TO OPEN / SELL TO OPEN leg with its contract quantity, the net limit, the total debit or credit, refreshed mid and natural quotes, maximum profit and loss for the full quantity, the expiry breakevens and the model probability of profit. All dollar figures are before fees, and maximum profit is not expected earnings. Results that are undefined or span two expirations are labelled as such. Cancel is the default.

You can still change the price in the review: edit **Net price**, switch **Pay debit / Receive credit**, step by one cent, or pick **Mid** or **Natural**. The cash, maximum payoff and probability update at once, and an invalid price disables Send. Cancel leaves the ticket's original price unchanged. Sending uses the edited price with the account, legs, quantity and time in force captured when the review opened, and checks quote freshness again. Quotes here are snapshots, not streaming prices.

Nothing is sent until you approve it. The order then passes FastDOM's normal risk checks:

- Symbol restrictions apply to the underlying.

- Max order risk is compared with the larger of the premium and the spread's max loss.

- When a max order risk is configured, an undefined-risk spread is refused.



Sending needs a fresh quote snapshot (under 60 seconds old). A leg whose own quote is 1-5 minutes old can still be sent, and the warning is shown in the quote status and in the confirmation. A leg quote older than 5 minutes blocks sending; use Refresh quotes. Adjusted or non-standard contracts (for example, ones that deliver cash or a basket instead of 100 shares) are not supported and cannot be sent.



## Review position: manage what you hold

**Review position**, next to Close existing spread, opens the selected account's option holdings. It loads when opened and when you select a card; after that use **Refresh**. There is no automatic refresh.

Linked position cards come first, then the individual contracts. Select a card, a single option, or one to four contracts on the same underlying with a quantity per set. For your own combination, open **Custom selection / ratios** below the payoff chart, tick the contracts, enter each one's **Per spread** quantity and choose **Refresh**. **Order quantity** counts contracts for a single option and sets for a combination.

Each card names the structure and describes its expiration payoff. This does not establish the original entry cash flow or whether the position is profitable:

- **Bull put vertical**: long the lower put, short the higher put. Expiration payoff is highest above the higher strike and lowest below the lower strike.
- **Bear put vertical**: short the lower put, long the higher put. Expiration payoff is highest below the lower strike and lowest above the higher strike.
- **Bull call vertical**: long the lower call, short the higher call. Expiration payoff is highest above the higher strike and lowest below the lower strike.
- **Bear call vertical**: short the lower call, long the higher call. Expiration payoff is highest below the lower strike and lowest above the higher strike.

Iron condors read Neutral; reverse iron condors read as expecting a large move. Their descriptions show signed expiration values per share for each outer wing and the middle range; unequal wings have different values. Profit depends on cost basis. Legs may have been opened separately, so their directions and strikes do not prove a debit or credit. Entry prices and estimated P/L appear in the panel on the right. Single-option descriptions allow for share assignment or cash settlement, depending on the contract.

- A card labelled **Suggested from holdings** is a vertical or iron condor inferred from contracts you hold with matching expiry, direction and strikes. The same contract can appear in more than one suggestion, so do not add card quantities together.
- A card matched to a filled opening order shows that those legs were traded together. It does not prove today's lots still belong to that trade.

For the selection the view shows the number of complete spreads, the broker's average opening debit or credit, current mid and natural closing prices, and estimated P/L for the complete spreads. Contracts that do not complete a set are left out and listed as unmatched. P/L is before fees, uses the broker's average costs rather than individual trade lots, and is not realized P/L. A missing cost or quote shows Unavailable, never zero.

The payoff chart uses your average entry costs. The line is profit or loss at expiration, the dashed marker is the current underlying price, the blue dot is P/L at the current mid, and the amber ring is expiration P/L at that same price. Positions with missing costs or more than one expiration have no fixed payoff curve. Probability of maximum profit is an estimate at expiration from current implied volatility; it is not a forecast and not the chance of touching a price.

Single long or short calls and puts are supported the same way. For a single option the quantity is contracts and the order is an ordinary limit order on that contract.

Set **Order quantity** and choose:

- **Add to position…**: opens the editable opening review for the same legs, directions and ratios. It first refreshes holdings and quotes and checks for overlapping or unresolved orders, then sends one opening order through the normal risk checks. Opening short options still needs the account's permission and passes the maximum-risk limit.
- **Close position…**: opens the closing ticket with those legs and quantity, after fresh holdings confirm them. The closing ticket keeps its own confirmation and checks.

After an add, further actions on those contracts wait until the broker reports the order finished and fresh holdings match. If the outcome of an order is unknown the contracts stay blocked and nothing is retried; check Orders and the broker. An accepted opening order is not proof of a fill.



## Closing an existing spread

Tick Closing to close legs you already hold. Before sending, FastDOM reads your current positions and working orders from the broker, and it refuses the close if:

- a leg would open or reverse a position;

- a leg asks for more than you hold;

- another working order already covers the same contracts;

- the positions or orders cannot be confirmed.



If the broker's answer to a close is unclear (for example, a timeout), the order is marked Unknown. Check your broker's order list before trying again, because the first order may have been accepted. Max profit, loss, and breakevens show n/a for closes, because the original entry cost is not known here.



## Scan & score and AI

SCAN & SCORE checks every strike, width, and gap combination of the selected strategy within RANGE ± strikes of the price, up to MAX WIDTH. Each combination is priced a third of the way from mid toward natural, which is closer to a realistic fill than mid. Combinations with wide leg markets, no possible profit at the natural price, undefined risk, or two expirations are skipped. Each remaining combination gets a 0-100 SCORE from probability, reward/risk, and the cost of crossing the market. Results at or above MIN SCORE and MIN PROB % are listed, and SORT changes the order. Use loads a row into the ticket at its listed entry price; it does not send anything.



The SCORE describes the shape of the payoff, not an advantage. At market prices a spread is worth about its mid, so its expected profit is minus its costs. MKT EV shows that figure: the part of the bid/ask you pay by entering past mid, plus FEE/CONTRACT charged to open and again to close (default 0.65; set your broker's rate). It is never positive.



The scan does not ask for a price target. IF FLAT is each spread's result if the price never moves, and MKT EV is its value under the market's own implied distribution after fees. Direction is judged by the AI assessment from market evidence, not from a number you enter. Negative fees are rejected.



**AI track record…** lists every price view and pick the Options Trader AI has stated, from Find trades and from Refresh assessment, and scores each one after its expiration has passed: whether the underlying closed inside the AI's range, whether its direction was right, and what the pick would have made for one spread at the price shown, held to expiration, before fees. It records what the AI said, not what you traded, so every figure is hypothetical; pressing a button twice on the same view counts once. Calendars and diagonals are scored on the price view only, because the back-month option's value at the front expiration is not known afterwards. The header gives the totals. A handful of results proves nothing either way; the record becomes meaningful over dozens of resolved views. The record is a file in your FastDOM user-data folder and is never sent anywhere.

**IV rank.** Once each trading day, between 10:00 and 16:00 New York time, while option prices from Schwab are in use, whichever broker you trade at, FastDOM stores one implied-volatility reading for every symbol in your named watchlists: the at-the-money implied volatility of the expiration closest to 30 days. A symbol you assess or search with Find trades gets a reading that day too. When a symbol has at least 20 daily readings, the assessment evidence includes its IV rank (where today's reading sits between the lowest and highest stored) and IV percentile (the share of stored readings at or below today's), over up to one year of readings. Before that, Gaps and limits says how many readings exist. The history starts the day a symbol is first read; there is no way to backfill it.

**Find trades** needs only the SYMBOL. "No trade" means the spreads were examined and none is worth taking, for example because the bid/ask is too wide; "No result" means none could be examined, for example because the quotes are incomplete, and says nothing about the stock. It gathers the market evidence described below, and the AI states its own price view and which structures and which expirations within 45 days are worth searching (up to six structure-and-expiration pairs). It can name any defined-risk structure FastDOM builds: call or put debit spreads, call or put credit spreads, iron condors and iron butterflies sold for a credit or bought for a debit, long butterflies and condors, long straddles and strangles, and long calendars and diagonals with a front and a back expiration. Naked short options, including short straddles and strangles, are never offered. It chooses expirations deliberately against earnings and scheduled events. The AI never picks strikes: FastDOM scans every strike combination for those structures and expirations, keeps only spreads expected to profit after costs under the AI's price view, and lists the best few of each (ids F1, F2, …) with the SETUP column showing structure and expiration and AI EV showing the expected profit per spread under that view. The AI then scores the list with the same rubric, and the candidate it shortlists is loaded into the ticket for you to review only if it clears the pick bar: an AI score of 70 or better and, under the AI's price view, an expected profit of at least 10% of the maximum loss. A score in the 60s means the setup is not obviously bad, which is not a reason to trade it; such candidates stay in the list but the status says "No trade worth taking" and names the best one. A cleared candidate is loaded; press Refresh assessment for its full breakdown. If the evidence supports nothing, the status says No trade and why, and nothing is loaded. The existing strategy, strike, Scan and AI score list controls are unchanged and still work by hand. Find trades takes a few minutes, never sends an order, and its picks are only as good as the AI's price view: AI EV is an estimate under that view, not an edge. If the search fails, the status line under the list turns amber and says "Find trades failed; no recommendation" with the reason; the spread still shown in the ticket is then the default for the symbol (nearest strike, first expiration), not a suggestion. A result always appears as rows in the SCAN & SCORE list with the pick marked. When several Claude Code processes share one sign-in they can collide while renewing it; FastDOM repeats the AI call once after a few seconds before reporting that as a failure.

AI score list and Refresh assessment (AI SETUP ASSESSMENT) ask the optional AI to assess the listed combinations or the current spread under current market conditions. Before asking, FastDOM gathers a market evidence pack and hands it to the AI with the spread's own data, never your account: price action (5/20/60-day change, position against the 20- and 50-day averages, 60-day range, average true range), volatility (20- and 60-day realized volatility, the legs' implied volatility against it, and the implied one-standard-deviation move to expiry with each breakeven's distance in standard deviations), market regime (SPY trend and the VIX level and its six-month percentile), the next expected earnings date and whether it falls inside the trade, scheduled major US releases inside the trade (Fed rate decision and minutes, CPI, PCE, payrolls, PPI, GDP, retail sales, ISM, jobless claims and similar) and recent headlines. Sources are your broker's daily history (Yahoo's public chart if unavailable), Yahoo for SPY and VIX, and Nasdaq's public earnings-date and economic calendars. Anything that could not be read is listed under Gaps and limits; it is never guessed. The AI scores five components from that evidence and FastDOM computes the weighted result: Direction & price action 30%, Volatility fit 20%, Event risk 15%, Pricing & liquidity 20%, Time & theta 15%. The AI also states its own price view from the evidence: bullish, bearish or neutral, the range it considers most likely at the last expiration, and its confidence, and it scores Direction by how well your spread fits that view. You do not enter a target. Each component shows its score, a bar and a short reason; below them are the summary, strengths and risks, a suggestion, what would change the assessment, the evidence items the AI cited, and gaps. With Web research checked (the default), the selected AI CLI may also search the web for central-bank policy and current developments inside the trade's life and must list the pages it used; this takes longer. Unchecked, it uses only the gathered evidence. Changing the Web research box marks the assessment out of date. The economic calendar is usually complete for about two weeks ahead; earnings dates are estimates until the company confirms them. Its score is advisory only: it never sends, blocks, or sizes an order and is not a prediction. It is marked out of date when the legs, price, or quantity change. MIN AI SCORE hides rows below it and rows the AI did not score. These buttons are hidden in builds without the AI assistant. A high score is not a calibrated success rate.



Clear resets the window to how it opened, keeping only the symbol. It never cancels or changes orders.



## After sending

Open Orders shows each spread as one row, with a summary line (strategy, quantity, net debit or credit) and one line per leg below it: green for buy legs, red for sell legs. Confirm the legs in your broker's order list as well.



## Change the price of a working spread

To improve your chance of a fill, use **Change price…** under the spread in Open Orders. Set the new net debit or credit with the price box or the −.05/−.01/+.01/+.05 buttons. The MARKET box shows the spread's live **natural** (indicative crossing price: buy legs at the ask, sell legs at the bid; not a guaranteed fill), **mid**, and **last**, plus each leg's bid, ask and last, refreshed every 5 seconds with the oldest quote time. A spread has no single last fill: last combines each leg's own last trade, which may be from different times, so treat it as indicative. Use mid, Use natural and Use last copy that price into the box (mid is rounded to the cent that is more likely to fill). The dialog shows what you will pay or receive and the maximum loss at the new price before you confirm. The dialog stays open after each change and shows whether the broker accepted it, so you can adjust again; it closes only when you choose Close. If the spread fills or is cancelled meanwhile, the dialog says so and no longer sends changes. Paying a higher debit, or accepting a lower credit, makes a fill more likely but raises the maximum loss and never guarantees a fill.



Only the price changes: the legs and quantity stay the same. A spread cannot switch between debit and credit this way, and a partly filled spread cannot be repriced; cancel it and enter a new one instead. The new price passes the same risk checks as a new order, including the kill switch and max order risk. The order can still fill at the old price while the change is in flight, so confirm the result in your broker's order list. Rolling a spread is not available yet. Chain quotes are snapshots. Use Refresh quotes before pricing, because they do not update on their own.



# Options | Close an existing spread



## One net closing order



In Options Trader, select **Close existing spread…**. The window loads the selected account's option holdings; **Reload positions** reads them again. Tick a single option, or two to four contracts on the same underlying to close together. For a vertical, tick its long and short contracts and leave Contracts per set at 1. Set **Spreads** (**Contracts** for a single option), then choose **Refresh quotes**: it fills **Net limit** with the mid price and sets **Pay debit (off = receive credit)** to match. **Mid** and **Natural** put those prices back in **Net limit**; **GTC (off = Day)** sets how long the order works. **Review closing order…** shows the complete ticket. Two or more contracts are sent as one multi-leg closing order, with no individual-leg fallback; a single option is sent as an ordinary limit order. The displayed total excludes fees.

**Refresh quotes** also fills the **Estimated P/L** card beside the price controls, for the selected closing quantity before fees. It follows your edits to the net limit and to debit or credit, and shows Unavailable when a quote or the broker's cost is missing. Changing the quantity requires refreshing quotes again.

The ticket and the confirmation state what the close locks in: the net price the spread was opened at (from the broker's average fill prices) and the estimated P/L at the entered limit, before fees. If the broker reports no average cost for a leg, the line says the estimate is unavailable; it never blocks the close.

After a close is sent, the window holds the contracts in that order: it will not quote or review them again, and says so, because a second close for the same contracts could double the order. Other positions in the list can still be closed from the same window. Selecting different contracts clears the limit price, so refresh quotes to price the new spread and check whether it is a debit or a credit. To close the same contracts again (for example after cancelling the first order at the broker), check Orders, then close and reopen the window.



The app refreshes quotes and verifies holdings and outstanding orders before sending.

If the account changes, quotes are stale, a leg is no longer held or an order already

uses those contracts, submission is blocked. Check Orders for fills or Change price….

Accepted does not mean filled. After an uncertain outcome, check your broker before

retrying. Other brokers are not supported by this spread-close screen.



# Options | Shared AI assessment



## Ranking and setup quality



AI score list and the selected ticket share an assessment for the same spread, entry price, underlying price and quote snapshot. The AI's note stands under its trade, in up to two lines; point at it with the mouse to read all of it. Scores use one rubric: Strong 80-100, Reasonable 60-79, Marginal 40-59, Poor 0-39. Highest ranked in a scan does not mean a profitable trade. The AI can decline to shortlist any candidate; the screen then says No attractive setup identified.



Use loads the scored candidate and its assessment. Refresh assessment reuses unchanged inputs; Refresh quotes loads a new snapshot and clears the old scan. Changed inputs or AI provider/model require a new assessment. The ticket shows the previous score when reassessed. Assessment is per spread; position quantity still scales the displayed payoff and risk.



Break-even movement and payoff are calculated. AI commentary is advisory. The AI judges the spread from the gathered market evidence (price action, volatility, market regime, earnings, scheduled releases and recent headlines) and states its own price view, as described in Options Trader; model probability is not a calibrated forecast. Neither the score nor ranking establishes expected return. Invalid AI responses do not create recommendations. AI never submits or blocks an order.



# Options | SpotGamma menu and options hedging map

More > SpotGamma opens FastDOM's options hedging map. The menu name does not mean FastDOM has received SpotGamma's proprietary dealer positions or proprietary Hedge Wall. The view computes estimates from available option-chain snapshots and the configured sign model.



## Reading the window

Gamma by strike shows concentrated sensitivity around strikes. Estimated levels summarize reference points. Exposure by expiration separates maturities. Context and Change explain the comparison with an earlier compatible snapshot. Refresh requests a new map; check source time, coverage, partial-chain status, and warnings before interpreting it. Alpaca sends no option volume: with its option prices the Volume column shows a dash, and the comparison leaves volume out.



## Sign assumptions

Option-chain data does not reveal who owns each contract or actual dealer inventory. Call/put sign settings impose assumptions on the calculation. Signed totals can change materially when those assumptions change. Absolute exposure answers a different question: concentration without netting direction.



Gamma transition is a modeled balance point, not a certain price barrier. The estimated Hedge Wall is a transparent FastDOM calculation under quality/threshold rules. A pin candidate identifies concentration and does not assert price attraction. Amplification/dampening labels are conditional on the model.



## Snapshot comparisons

Compare only the same symbol and sign methodology. Changes can reflect price, greeks, expiration coverage, or open-interest inputs, not necessarily new trading. The system does not label chain volume as verified aggressor flow or opening/closing intent. Missing event-level option trades and quote ordering limit what can be inferred.






# Options | Options Levels, Gamma Strikes, Gamma Flow, and Pressure

These chart overlays use shared options snapshots but answer different questions. Select the expiration scope deliberately: 0DTE, 0–7 DTE, or Aggregate. A change of scope changes the population of contracts, so levels can move even with unchanged underlying price.



## Options Levels

Displays estimated call/put concentrations, gamma transition, Hedge Wall, expected-move context, and quality/regime information. These are modeled references. Inspect data freshness and coverage, particularly around expiration changes or incomplete chains. The box at the top right of the chart shows LIVE and the time while the option data is current. For indicative or delayed data it shows DELAYED, for data older than three minutes STALE, and the time then follows the word READ.



## Gamma Strikes

Shows per-strike exposure independently of other options overlays. Choose Top 3, Top 5, or All, and Call/Put, Signed, or Absolute exposure. Bars adds proportional right-edge bars. Signed exposure nets according to the sign model; absolute exposure highlights total concentration. A longer bar is a modeled magnitude, not the number of pending market orders.



## Gamma Flow Buy/Sell

Combines actual multi-level depth/native trades with direct or explicitly mapped options-gamma context. It can use NinjaTrader or Schwab input where supported. Futures require the configured proxy/mapping rather than an invented direct equity chain. The signals are display-only and do not send orders.



## Options Pressure

Estimates directional pressure from one-minute changes in Schwab option-chain snapshots. Choose 1 minute, 5 minutes, 15 minutes, or Session. It can use a configured options proxy for Ninja futures. It is not exact aggressor flow and cannot establish the intent of individual trades. It needs the volume of each option, which Alpaca does not send; with Alpaca's option prices the pane says that it is not available.



If stock candles work but these overlays do not, check options collection, chain permissions, scope, proxy mappings, and quality warnings. Reconnecting the trading account alone may not repair a missing options data dependency.



If the chart is too small to fit Gamma status beside or below its session labels, the status box is hidden until space becomes available; manually dragged placement remains user-controlled.



# Order flow | L2 Heat and current depth

More > L2 Heat opens the depth-oriented view. It represents currently available resting liquidity and price aggregation. It should be distinguished from the time-history BookMap window and from executed Footprint volume.



## Controls

Add Symbol opens or pins another instrument view where offered. A tab added with **+ Symbol** opens with the market in the middle and uses its own symbol's price step (a cent for a stock, the contract's tick for a future). It is not locked: scroll it with the wheel, and at the top or bottom edge each further notch adds ten price rows, up to 400. The rows stand around the book, the middle between its best bid and its best ask, also outside regular hours when the quote or the last trade lies elsewhere. Finer/compressed price bins control how prices aggregate; compression makes more range visible but merges detail. The other zoom/reset controls change presentation. Center returns the view to current price. Lock/follow governs viewport tracking. MAP switches between supported ladder and current-snapshot presentations.



## Reading the picture

Intensity or bar length represents resting quantity under the selected normalization. Compare the legend and bin size before comparing two displays. A large bright region means liquidity is displayed there now; it does not prove it will remain when price approaches. Orders can cancel, move, or replenish.



## Setup

Use a data provider that supplies real multi-level depth for the selected instrument. Check its subscription and bridge health. A quote with only one bid and ask is not full depth. Changing the trading account does not automatically change data entitlements, and NINJA MD changes the feed without changing the order destination.



If the display is blank, inspect provider/source status and depth counts before changing colors. If depth is present but too faint or compressed, adjust the presentation and price bins. Do not interpret an empty historical region as proof the book had no orders; this view cannot infer uncollected data.



An authoritative empty Schwab depth book clears displayed liquidity.



# Order flow | BookMap heatmap

More > BookMap opens the time-based liquidity heatmap. It visualizes how resting depth evolves, with price and other supported trade overlays. Unlike a static ladder, the horizontal dimension shows history over the selected window.



## Controls

WINDOW selects the visible history horizon, from seconds through longer minute/hour ranges. HEAT adjusts intensity normalization. LIQ RANGE limits the visible price neighborhood. **+ Symbol** creates a pinned tab; use the tab close control to remove it. These choices affect presentation and subscriptions, not your broker account.

Right-click the heatmap to choose how it follows price: **Recenter: auto/BBO**, **Recenter: auto/trades**, **Recenter: none** or **Recenter: last price**, or **Recenter now** once. Its **Settings** submenu turns layers on and off: Heatmap, Candlesticks, Best bid/ask lines, Trade bubbles, Volume bars, Price path, Large order highlights, Working orders, Book totals and Last price line. The mouse wheel widens or narrows the price range around the pointer; the limits follow the symbol's price step: a stock opens at 60 cents up and down and zooms in to 8 cents, a quarter-point future opens at 15 points and zooms in to 2. Ctrl+wheel stretches or squeezes time, and Shift+wheel scrolls through time. Drag the heatmap to pan, or drag up or down on the price column to show more or fewer levels. The arrow keys scroll (hold Shift for bigger steps); Home goes to the oldest history and End to the latest.



## What the heat means

Persistent bright bands indicate repeatedly observed resting liquidity. A band disappearing can mean cancellation, price movement outside the view, a subscription gap, or a change in normalization. A heatmap alone does not distinguish all those causes. Compare current depth and tape before assigning intent.



Real prints and trade bubbles, where provided, represent executions; heat represents resting orders. An execution at a level can consume liquidity, but replenishment and hidden quantity complicate the picture. Neither display identifies a trader by name.



## Empty or stale BookMap

Confirm the selected symbol, correct futures month, active provider, depth entitlement, and whether the bridge is delivering updates. A "waiting for ... depth" message should be resolved at the source. History starts with available collected/restored samples; changing WINDOW to an hour does not create an hour of missing data.



Use a modest visible history and sensible range while learning. Very dense displays can hide the distinction between near-market changes and distant resting liquidity. A large wall is context, not an instruction to buy or sell.



# Order flow | FootPrint and delta clusters

More > FootPrint opens executed bid/ask volume by price within each candle. It answers where trading occurred, unlike L2 which describes orders resting in the book. Native trade data and classification are prerequisites.

**Stocks on Schwab data: delta is an estimate.** Schwab does not report which side was the aggressor, and it does not send every trade: about once a second it reports the last price and the volume traded since the previous update. FootPrint places all of that volume at that one price and gives it one side: at or above the ask is buying, at or below the bid is selling, inside the spread it is the side of the midpoint the price is on, and exactly at the midpoint it follows the direction from the previous print. Read the delta of a stock bar as a lean, not a count. Futures from NinjaTrader carry the exchange's own side on every trade and are exact. Bars recorded before noon CT on 4 December 2026 counted every midpoint print as buying. They are rebuilt from the stored prints the first time a symbol's FootPrint history is loaded after the update; the log line is "Footprint sides rebuilt from the print archive". The stored prints have the price and Schwab's side but not the quote, so in a rebuilt bar a print inside the spread is placed by its price alone: nearer the upper cent is buying, nearer the lower cent is selling, exactly halfway or on a cent follows the previous print. On a one-cent-spread symbol this gives the same numbers as live; on a wide-spread stock a rebuilt minute can differ from what live recording would have shown.



## Controls and navigation

The symbol box selects the instrument. Chain-link follows the DOM; typing a separate symbol unlinks it. BM opens the Bookmap depth view. Timeframe offers one-, five-, and fifteen-minute aggregation. Zoom controls change density. The style button switches Δ Cluster and Bid × Ask pairs. Mouse wheel changes candle density; left-drag moves/squishes the view; right-drag shifts price vertically.



## Reading the cells

Bid volume is executed selling into bids under the feed's classification; ask volume is executed buying at asks. Net delta is ask minus bid. A positive net number does not mean price must rise: passive sellers can absorb aggressive buying. The green volume-POC bar marks the highest-volume price area within the footprint's presentation, not a future target.



Header information distinguishes stored and live data and shows update times/counts. Missing classified prints can produce empty cells even when an OHLC candle exists. Do not use candle volume as a substitute for a complete bid/ask breakdown without an explicit estimation label.



## Comparing with the chart

Match instrument, timeframe, and session before comparing delta with price. A five-minute footprint sums several minutes of executions; a one-minute Squawk read is a different cadence. Provider gaps or contract mappings can make totals differ from another platform.



If you see price bars but no footprint values, verify native trade collection and archive coverage. If older candles exist but the newest stalls, inspect the live feed and timestamp rather than repeatedly zooming.



## Stored history and the data provider

Footprint history now follows the selected market-data provider. Switching providers also refreshes Footprint, Market Pulse tape, Big Trades and Time & Sales. SQLite retains older aggregates whose provider was not recorded, but does not display those as another provider's data. Available provider-labelled native trades reconstruct missing closed minutes. Live classification uses the contemporaneous quote when available; reconstructed historical sides without recorded quotes are estimates, using provider aggressor and chronological price direction. Rebuilt candles include the accepted archive's price range and first/last trade times.



# Order flow | Time & Sales tape

More > Time & Sales shows individual or feed-provided execution prints over time. Read time, price, size, and side classification together. Tape describes completed executions, while BID/ASK depth describes resting orders.

The tape follows the DOM's symbol and switches when the DOM does; it has no symbol box of its own. A tape left open when FastDOM closes comes back at the next start in the same place, with the same size and Min value. It opens with the last 10 minutes of prints FastDOM has stored for the symbol, newest at the top, with times in this PC's time zone. Buys are green, sells red and unclassified prints gray; prints of at least 1,000 shares, or 20 contracts for futures, are bold in a lighter shade. **Min** shows only prints of that size or larger, also among those already listed; lower it and the smaller ones come back (the tape keeps the last 5,000 prints behind the list). 0 shows all.



## Pause and Clear

Pause freezes the displayed tape while prints keep collecting; on resume the newest 400 prints that arrived meanwhile appear and any older ones are skipped. The tape keeps at most 400 rows. It does not pause the broker, market, order routing, or archive collection. Clear clears the visible tape view according to the control; it is not a cancel-orders command.



## Interpretation

A large print may be important but does not reveal whether it opened or closed a position. Same-side sequences can be grouped by analytical features such as Big Trades; grouping is a heuristic. Trade classification depends on feed information and ordering, so unknown or ambiguous prints should not be silently treated as certain buyers/sellers.



## Setup and diagnosis

Use a symbol actively trading on the selected feed. Check time progression and provider status. A quiet or closed market can legitimately produce no new prints. If quotes move but tape stays empty, investigate the native-trade subscription; OHLC history and top-of-book quotes are separate data classes.



When comparing with Footprint, align the aggregation interval and session. The tape can help explain the newest footprint changes, but a screenful of prints is not the entire history of a bar. Do not infer fills of your own orders from tape prints at the same price; use your broker's execution records.






# Analysis | Market scanners

## Earnings

Open **More > Earnings**. The window shows one US trading day at a time, merged from three public calendars so you can see where they agree:

- **Nasdaq** calendar: consensus EPS forecast, number of estimates, last year's EPS and report date, fiscal quarter and market cap for any date.
- **Finviz** free screener: the report timestamp (before open / after close) for every company reporting this week and next week.
- **Stock Analysis**: detail rows for the current day (EPS and revenue estimates, index membership) and per-day company counts for the week strip.

Each row lists which sources include the company (for example `2/3 N F ·`). Notes flag when only one source lists that date, when sources disagree on before/after market, or when another source has the company on a different date. Use the day strip or **Week** buttons to move; **Today** returns to the current Eastern date. Filters: text, timing, market-cap band (Any; Small below $2B including micro caps; Mid $2B–$10B; Large $10B–$200B; Mega $200B and above — a band hides companies with no reported cap), watchlist symbols only, and two-or-more sources. Click a row or press Enter to make that symbol active in the DOM and charts.

**CREATE WATCHLIST** makes a watchlist from the companies shown, as filtered and in the order on screen (sort a column first to choose the order). It works like the Market Desk's button: the Watchlists window opens with the new list in it, and **Pop out** there opens it with prices. The list is named after the day and the Time filter, for example "Earnings Thu Dec 3 after close"; a name already in use gets a number, and an existing list is never changed. A list holds the first 200 companies shown. A row whose ticker is not a plain stock symbol is left out, and the status line says how many.

Data is read-only public information fetched on demand and cached (Nasdaq and Stock Analysis 15 minutes, Finviz 60 minutes). The Finviz week load is paged slowly (about a minute) and is unavailable for dates outside this and next week, where Nasdaq alone is shown. Estimates are vendor consensus, not issuer confirmation; confirm the date with the company's investor-relations release before trading around it. No AI, broker, order or account data is involved.

## Movers

More > Movers presents the available mover/universe data and offers Refresh. While any list is being fetched, Searching with three pulsing dots shows beside the window title on every tab; an empty list is final only once it has gone. A refresh that fails takes nothing away: today's last list stays on the screen, the lines above it say when it was read and what went wrong, and the next refresh tries again by itself. A list from an earlier day is not kept. Treat the displayed ranking as a screen of the supplied universe, not a complete scan of every tradable security. Confirm symbol, quote freshness, volume/liquidity, and the reason a candidate is listed before opening a chart.

Trading shortcuts keep working while Movers has focus (not while you type in one of its boxes): a hot button's shortcut or a keyboard-only action acts on the main window's symbol and account, exactly as if pressed there. Clicking a row makes that row's stock the main window's symbol, so a shortcut pressed next trades it. The shortcuts of the standard Risk Buy and Risk Sell buttons work only in the main window and in charts.



**With Finviz Elite** (a token saved and tested under Configuration > Services > FINVIZ ELITE), Finviz comes first everywhere FastDOM looks across the market, and Finviz does the scanning: FastDOM asks for Finviz's own **Top Gainers**, **Top Losers** and **Most Active** lists, the momentum rule ($1 and up, up 5% or more, over 100,000 shares) and the busiest ETFs, and only the matching rows come back (a few hundred, not the whole market). Top Gainers, Top Losers, Most Active, Momentum Scan and the Market Desk's market picture all use these answers, shared until the next refresh. How often that is comes from Configuration > Services > SCANNER > **Refresh seconds** (at least 10 seconds with Elite, at most 5 minutes; a changed value applies the next time Movers is opened). Before a scan is sent, FastDOM checks every filter against Finviz's live list of choices, and an answer far longer than the scan should give is refused, because Finviz ignores a choice it does not know and returns everything. The Market Desk's advancing and declining percentages are Finviz's own count of stocks trading over 100,000 shares today that are up or down, read once a minute. Momentum Scan covers stocks priced $1 and up with Elite. Each ranked tab lists its top 200. Relative volume is against Finviz's three-month average volume. If Finviz does not answer, refuses the token or returns too little, the sources below are used, the status line says "Finviz Elite not used:" with the reason, and Finviz is asked again after a minute. Without Elite, nothing below changes. The opening-range (ORB) scan still measures its gap and premarket volume from your broker's bars; only the list of names it checks comes from this snapshot.

**Elite source priority:** A validated, enabled Elite connection is preferred for supported data in Movers, Momentum, ORB, Market Desk, Screener, Quick scans, research, headlines, Market stock lists and sector/industry performance, earnings and Financials. Existing readers supply missing fields or take over when Elite fails or is disabled. Source labels identify fallback data. Market-wide breadth counts still use Finviz's public aggregate page; filed SEC statements and dated short-interest history keep their original sources. Broker streaming quotes, depth and order execution remain broker services. Cached free Market/Financials/earnings results are discarded when Elite availability changes.

Without Finviz Elite: Top Gainers, Top Losers and Most Active try the selected broker's native ranked lists first, with configured discovery as fallback. Momentum Scan independently uses broad discovery: a configured Massive snapshot, the U.S. listed-symbol directory with bulk quotes, then configured FMP or Yahoo screens if needed. With Yahoo as the data feed (the Simulation account's usual feed) the directory is not read, because Yahoo answers too few symbols at a time: the Yahoo screens are used at once. A nonempty native ranked list never bypasses Momentum Scan's broad discovery. The status identifies both sources and their symbol counts; directory scans may use a five-minute cache and partial coverage is disclosed. NINJA MD changes quote delivery, not the trading account or primary broker discovery source. Yahoo ranked screens have limited coverage. Optional external providers require their own configuration; FastDOM does not create subscriptions for you.



Without a working Finviz Elite connection, Momentum Scan supplements broad discovery with free public Stock Analysis, TradingView and Finviz gainers snapshots, without API keys. Stock Analysis and TradingView supply premarket pages; TradingView supplies an after-hours page when rows are available. Finviz contributes regular-session snapshots. Public pages have limited coverage and unknown delay, use a five-minute cache, and can be unavailable or change format. Source counts and failures appear in status; the Source column tooltip includes the session and fetch time. Results appear as sources finish; a slow broad scan or ranked list does not hide completed public results. Each broad/ranked source wait is bounded to three minutes; successful rows remain available if another source times out. Duplicate symbols retain the primary discovery row intact, replacing a public duplicate when the primary result arrives. Public data is for discovery, not execution quotes. Missing extended-hours volume is not replaced with regular-session volume.



Momentum Scan replaces FAST < $30. Enter Min price and Max price, then Apply; defaults are $1–$30. Bounds are inclusive and positive sub-dollar values are allowed. Additional filters are at least +5% change, 100K shares, $500K dollar volume, and no more than 2% quoted spread when available. Missing spread is not a pass on liquidity; unknown spreads remain included. Missing volume excludes a candidate. Apply filters the available discovery rows, not the entire market. Refresh retains the range while the window stays open; reopening restores the defaults. Invalid input leaves the last valid results in place. Selecting a row loads a symbol and never places an order.



ORB Scan is a separate tab for opening-range stock selection. With validated Finviz Elite enabled, Elite supplies the stock/ETF universe, company, ATR and, from 8:30 Central, regular-session price, prior close and open. TradingView supplies the separate premarket fields that the Elite export does not expose; those fields keep their actual freshness label, and the existing broker-bar refresh can supplement them. The same routing applies to the morning ORB watchlist fill. Elite does not turn delayed premarket totals into real-time data. With Elite disabled or unavailable, the existing scan is answered by one request to TradingView's public U.S. stock screener, which returns the prior close, premarket price and volume, today's open and the 14-day ATR for every listed stock and ETF at $5 or more that traded premarket and clears the range rule. FastDOM then applies four rules to each returned row. Screener data needs no key and is about 15 minutes delayed. To close that gap, while the screener still shows the delayed premarket picture (until 8:47 Central) FastDOM reads the 30 most active candidates again from your connected market-data broker, one request of today's one-minute extended-hours bars each, and ranks the list again. For a refreshed row the price and the gap are the broker's latest (the regular-session open once there is one), and the premarket dollars are the screener's total plus the broker's volume in the minutes since that total was taken; its Source reads Screener + broker bars and its Data reads Real-time. A stock that was just short of a rule a quarter of an hour ago can therefore make the list, and one that has faded can drop out. The line under the values says how many candidates were refreshed. Limits: only the 30 most active candidates are refreshed, so a name that came from nowhere in the last few minutes can still be missed; Schwab's stock bars start at 6:00 Central, so before about 6:15 there is nothing newer to add and the delayed figures stand; a candidate the broker cannot answer for keeps its delayed figures and says Delayed 15 min in its Data column; and the added volume assumes the screener's total ends exactly its stated delay ago, which can be off by a minute or so. With the default values these are: the gap from the prior close is at least 0.3 of the 14-day average true range (ATR), the ATR is at least 2% of the price, at least $100M traded premarket between 3:00 and 8:30 Central, and the price is at least $20. These defaults come from a review of real trading results in November 2026: stocks meeting the price, premarket and gap rules made money and the rest lost it, and a 3% range minimum would have excluded many of the good days. They describe past results, not a guarantee. A gap down counts the same as a gap up. Only symbols that meet all four rules are listed, ordered by premarket dollar volume, and only the top 10 by default (Show top); a symbol that fails any rule is not shown. A replay of these rules over about 2,900 stocks found that the day's top 10 by premarket dollar volume held most of the opening-range trades that worked; setting Min gap and Min ATR % to 0 turns the scan into exactly that list, with gap and ATR still shown on every row. Before 8:47 Central the gap is measured from the latest premarket price and marked pre; after that, once the delayed feed has caught up with the bell, it is measured from the regular-session open. Premarket dollar volume is a running total until the open, so a symbol can appear later in the morning once it has traded enough.



While Movers is open the scan refreshes about every two minutes from 3:00 to 8:40 Central, while the premarket figures and the gap are still changing, and about every ten minutes at other times; Refresh runs it at once. Below the values, a source line states where the data came from (the TradingView screener, or broker price history when the fallback ran), how fresh it is as the source itself reports it (Real-time, Delayed 15 min, End of day), what the gap is measured from, and how many stocks were examined. Each row repeats this in its Source and Data columns, so a mixed result is visible row by row. From shows Watchlist for symbols that are also on your watchlist. If the screener cannot be reached, the scan falls back to daily and five-minute price history from your connected market-data broker for up to 80 symbols taken from the broad discovery snapshot and your watchlist, and the status line says so; that path is slower and can miss thinly traded gappers. The values are shown at the top of the tab as Min gap (ATR), Min ATR %, Min premarket $M, Min price $ and Show top. **Fill ORB UP / ORB DOWN each morning** (off by default; press Apply to save) makes FastDOM run the same scan once a minute from 8:20 to 8:29 Central on trading days, even with Movers closed, and replace the named watchlists ORB UP (top rows gapping up or flat) and ORB DOWN (top rows gapping down) with the result; the saved lists take their new symbols in a single step (an armed run never follows a half-replaced list), an open list window then catches up in place, and the activity log records each fill (a pass that takes longer than 45 seconds, or ends in the last 15 seconds before 8:30, leaves the lists as they were and the activity log says so; when the broker is slow to answer, the lists are still filled, from the screener's figures). It places no orders.


Change any of them and press Apply to save and rescan; Defaults restores 0.3, 2, 100, 20 and the top 10. The line below the boxes states the values in use. Input that is not a plain number, or is outside 0–20 ATR, 0–100% or $0–1,000,000M, is refused and nothing changes. After 8:40 Central the timer refresh slows to about every ten minutes, because the gap and premarket total no longer change. The scan is a screen for choosing what to watch, not an order signal. Because only the most active qualifying names are measured, a thinly traded gapper can be missed.

### PEG: the Power Earnings Gap list

The **PEG** tab of More > Movers (after ORB SCAN) keeps a list of stocks that made a Power Earnings Gap: a gap up on an earnings report that held and closed near the high on heavy volume. It is the setup Trader Stewie (Art of Trading) tracks on his public watchlist; the figures below were measured from the candles he labels there in December 2026, and eleven of his eighteen labelled candles meet all of them. The rest of his are smaller moves in very large companies, which this list does not catch.

A stock is listed when, on its **first regular session after the earnings report**, all of these hold:

- it opens 5% or more above the prior close;
- it closes 8% or more above the prior close, above its open, and in the top 40% of the day's range;
- it never trades down to the prior close during the day;
- volume is 2 times the average of the 50 sessions before, or more;
- $90 million or more is traded on the day (volume times the close);
- the stock is $10 or more and trades 200,000 shares a day on average (Finviz's figures).

A report after the close is judged on the next trading day; a report before the open on the same day. When Finviz gives no time, or a midday time, both days are measured once both are complete and the one with the larger gap counts.

A stock **leaves the list** when it closes below the prior close of its gap day (the gap is filled), after 60 sessions, when a later earnings report gives it a new Power Earnings Gap (the new gap replaces the old one), or when its prices stop for 5 sessions. A later report that is not a Power Earnings Gap changes nothing: the old gap stays until one of the other rules removes it. A gap that was filled is not listed again.

**How it is kept.** Every 5 minutes FastDOM checks whether the last completed session has been worked; a session is complete 20 minutes after its close. If not, it reads from Finviz's free pages the stocks that reported earnings in the last 5 days (on the first run, and after a pause of more than four sessions, also the previous week and this month), then reads six months of daily bars for each new reporter and each listed stock: from your connected market-data broker, or from Yahoo's public daily chart when the broker has none. At most 40 stocks are read per pass, three at a time, so a busy earnings day is finished over several passes; the status line says how many are still to check. Each report is judged once and the reason is remembered. The bars are asked for up to the moment of the request, because Schwab's daily history otherwise ends at the business day before and the session that has just closed would be missing all evening. A stock whose daily bars still stop before the session (the source is behind, or the stock did not trade) is asked for again an hour later, not every 5 minutes, and the status line says how many are waiting; one whose bars could not be read at all is asked again after 15 minutes. **Scan now** and **Check symbols** ask at once. A reporter is given up only after five tries and once its session is five sessions old, so a report of the last days is never lost to late bars or an evening without a connection. When no bars at all could be read, the next automatic pass waits 15 minutes. Nothing runs during a replay.

**On the tab:**

- **Keep the PEG watchlist filled** (on by default): the automatic upkeep runs, and after each pass the named watchlist **PEG** is made to hold exactly the listed symbols, the most recent gap first. Symbols you add to that watchlist by hand are removed at the next pass, and a deleted PEG watchlist comes back while there is a listed stock. Untick the box to stop the rewriting; the watchlist then stays as it is. The automatic upkeep of the list itself stops only when this box and all four alert boxes are off, because the alerts need the list's levels of the last session. The watchlist is not created while the list is empty.
- **Scan now** runs a pass at once, whatever the tick box says, and reads the reporters again.
- **Check symbols**: type one or more symbols (up to 40) and press **Check**. FastDOM looks up each stock's last earnings report, judges it again and answers per symbol: listed with the gap's date, or the first rule it failed with the figure (for example "not a PEG on Dec 9: closed +6.2% on the day (8% or more needed)"). This is how an older gap, from before Finviz's windows, gets onto the list.
- The table shows, per stock: the PEG day, when it reported (BMO before the open, AMC after the close), gap %, day %, volume against the 50-day average, the prior close (**Prior**, the level that takes it off the list), the PEG day's low and high, the last close checked (**Last**), the change from the PEG close to it (**Since**), the 20-day EMA at that last close (**EMA20**), how far the last close is above it (**vs EMA**), the 14-day ADX (**ADX**), and the sessions from the PEG day to that last close (**Age**). Click a row to load the symbol; click a heading to sort.
- The lines above the table give the last run and its result, today's alerts, and what the last alert check found; the activity log records each addition and removal.

**Alerts on the list.** Four tick boxes after "Alert when a listed stock", all on by default; each saves when clicked:

- **goes red to green**: only in the session after the PEG day. The stock opens below the PEG day's close and then trades back above it. This is Trader Stewie's entry for the setup. Example: "PEG red to green: AVAV 140.20 is back above the gap day's close 140.05 after opening at 138.20 (-1.3%). Gap day low 121.05."
- **pulls back to its 20 EMA**: today's low reaches the 20-day exponential average of the closes (the EMA20 column, fixed at the last close), after a last close above it. The alert gives the ADX and says whether it is 30 or more, which is what Linda Raschke's "Holy Grail" setup asks for; under 30 the pullback is still reported, as not a Holy Grail setup. Not raised when the average is at or under the gap's floor, where reaching it would fill the gap.
- **trades above the pullback day's high**: the session after a pullback day, the price trades above that day's high. A pullback day is a finished day that met the pullback test above: from a close above the 20-day EMA it traded down to it. A stock that has been closing below its average does not qualify, however low it trades. This is the Holy Grail entry; the alert again gives the ADX.
- **trades below its gap floor**: the price is below the close before the PEG day (Prior). A close there takes the stock off the list that evening.

How the alerts work: every 30 seconds in the regular session (9:30 Eastern to the close, trading days) FastDOM reads one quote snapshot of the listed stocks from your market-data broker, 50 symbols a request, with no streaming subscriptions. Each alert is raised at most once per stock and day, also across a restart (the record is peg-alerts.json in the user-data folder). An alert plays the alert sound, shows as a toast, is written to the activity log and is kept in the history of **More > Alerts**; it does not count as one of the 50 saved alert rules. Several alerts found by the same check sound once, and each has its own line in the activity log and the history. No email is sent. On a day when FastDOM is started after the open, the first check can report several pullbacks and gap-floor breaks at once, because those describe the day so far.

The two crossing alerts (red to green, above the pullback day's high) are raised only when FastDOM saw the price on the other side no more than two minutes earlier, or when the crossing is already done in the first two minutes after the open. A crossing made while FastDOM was closed, or while quotes were missing for longer, is not announced afterwards. The pullback and gap-floor alerts describe the day's state, so they are raised the first time FastDOM sees them, also after a late start.

A stock is watched only when the list is checked through the session before today; until the upkeep has caught up the line says how many are waiting. Delayed quotes, a quote last updated before today's open, and a quote still showing yesterday's high and low are not used. With every box off, nothing is requested. The background job is **PEG alerts** under Configuration > Background.

Limits of the alerts: FastDOM must be open; a move and reversal inside 30 seconds can be missed by the crossing alerts; the 20-day EMA is the one at the last close, not recalculated with today's price; the levels come from six months of daily bars; ADX 30 and the 20-day length are the published setups' figures, not results measured on this list. An alert is a notification. It never places, changes or prepares an order.

The list is saved in peg-list.json in the user-data folder. If that file cannot be read, it is left as it is and the tab says so. The background job is listed under Configuration > Background as **PEG list upkeep**, with its last result.

Limits to keep in mind: the earnings date and time are Finviz's and can be wrong or missing; only stocks at $10 and 200,000 shares a day are read; a stock with fewer than 50 sessions of history before its report cannot be judged; the list is built from completed daily bars, so a gap made today appears after today's close (use the **Power Earnings Gap** quick scan for today); the thresholds describe a trader's past selections, not a tested edge. The list is a screen for choosing what to watch. It places no orders.



A fast percentage change can result from a small base price, sparse trading, or a session change. A ranked name is not a recommendation and does not establish that your account can trade it. If the list is empty, check the configured universe/source and connection before assuming there are no movers in the market.



# Analysis | ORB Desk

## Use the Desk

Market Movers > ORB DESK adds a read-only assessment to the existing ORB SCAN.
It works by itself once the scan has run. Vs market compares with SPY; type another symbol
in Market benchmark to compare with that instead.
The saved ORB SCAN criteria remain authoritative. The strategy watchlists are unchanged.
The Desk retains up to 60 scan candidates and polls minute history for up to 20, every
15 seconds while the window remains open. This is not tick streaming. Network timeouts
can lengthen the interval. Recent bars do not prove exchange-feed completeness.

The table reports pass/fail/unknown eligibility, 1m/5m watch plans, opening-range levels,
VWAP, same-clock-window volume relative to at least five available prior sessions,
and strength versus the chosen benchmark measured from the regular-session open.
A missing minute invalidates the opening range; stale/delayed measurements cannot
produce a qualified watch. Click a row
for the latest timestamped headline, explanation, source and missing inputs.

## What the columns mean

- **Rules**: Pass or Fail against your saved ORB SCAN criteria. Fail always gives the plan **Avoid**.
- **Opening RVol**: volume of the first 1 or 5 minutes against the same minutes of the last sessions (at least five). 2.00x is twice the usual volume. Before the open it compares premarket volume so far.
- **Vs market**: how much more (+) or less (-) the stock has moved since the open than the benchmark, in percentage points.
- **Levels**: high and low of the opening range, and VWAP.
- **Data**: whether the last one-minute bar is under 90 seconds old, and its time (UTC).

**Plan** follows the clock:

- Before 8:30 Central: **Premarket watch** for a stock that passes the rules.
- 8:31 to 8:45: **1m** or **5m long watch** / **short watch** when the opening close, the volume and the comparison with the market agree. Otherwise **Wait for 5m**, **Avoid**, **Do not chase** (price is already more than half a range past the break) or **Wait for confirmation** (volume or comparison not available).
- From 8:45: **Entry window over**. No entry plan is given any more; the levels stay for reference.
- **Needs data**: bars are missing or old, so nothing is said. The Desk reads up to 20 stocks; the rows below them keep "Awaiting minute bars".

## Discretionary research

Analyze shortlist requests public catalyst and sector research from the configured AI
provider using the captured evidence cutoff. The opinion is timestamped, expires from
shared context after five minutes and never overrides mechanical eligibility. It is a
manual refresh, not an automatic streaming AI feed. A new scan invalidates old research.
Sector comparisons, spread, catalyst interpretation and ATR-history length remain
explicit missing inputs in the deterministic table; the watch labels are not entry signals.


Calls and phase changes are
journaled locally, including unsuccessful/data-missing states. Closing the window stops
polling and old assessments expire; no orders are placed, changed or armed.



# Analysis | Screener: find stocks by filter, with AI

Open **More > Scan**. The Screener searches every US-listed stock or ETF with the free Finviz filters: about 78 filters for stocks and 37 for ETFs, grouped as on finviz.com. Set them by hand, or describe what you are looking for and let the AI choose them. A result is a list to look at. It is not a signal and nothing here places an order. (This window replaced the earlier Derby-only scanner under the same menu entry.)

## Setting a screen by hand

1. Choose **Stocks** or **ETFs**.
2. Pick a filter group: **Descriptive** (exchange, index, sector, industry, country, market cap, price, volume, float, short interest, earnings date, theme), **Fundamental** (valuation, growth, margins, returns, debt, ownership), **Technical** (performance, moving averages, highs and lows, RSI, gap, volatility, chart patterns, candlesticks, beta, ATR), **News**, and for ETFs **ETF** (category, asset type, leverage, sponsor and so on). **All** shows every filter; **Set only** shows the ones you have given a value.
3. Choose a value in each filter you care about. A filter with a value turns cyan and is listed after the group buttons. Different filters must all hold at once. Hover over a filter's name for what it means.
4. Optional: **ORDER** (Finviz's own ordering, with **Desc** for largest first), **SIGNAL** (a Finviz list such as Top Gainers, Unusual Volume, Oversold or a chart pattern; stocks only, applied together with the filters) and **TICKERS** (limit the screen to tickers you type, separated by commas or spaces).
5. Press **Run**. **Reset** clears everything.

Only what Finviz offers free is listed. Elite-only filters and values (intraday performance, after-hours figures, custom ranges) are left out rather than shown and refused.

## Asking the AI

Type what you want under **ASK AI**, in your own words: "liquid stocks gapping up on heavy volume before earnings", "oversold large caps still above their 200-day average", "small caps with high short interest breaking out", "profitable semiconductor companies down more than 20% this month".

- **Choose filters** sets the filters, order and signal that fit your description and explains them. Nothing runs until you press Run, so you can review and change them first.
- **Choose and run** (or Enter) does the same and runs the screen.

Under the box the AI's explanation shows the name it gave the screen, the assumptions it made (for example what it took "small cap" or "recent strength" to mean), the filters it set, and in yellow anything you asked for that no filter can express. When that yellow line appears the list is candidates only: the screen cannot check that part and you must.

The AI chooses filter values from the Finviz catalog and nothing else. It does not pick stocks, search the web or see your account; Finviz decides which symbols match. If a description is not about finding stocks or ETFs, it says so and changes nothing. It usually answers in under a minute.

## Reading the results

- The line below the table says how many symbols Finviz reports and how many are shown. A screen shows at most 1,000 rows, in the chosen ORDER; when there are more, add filters or change the order to see the rest.
- **Views** change the columns without running the screen again: Overview, Trading (gap, change from open, relative volume, float, short float, ATR, earnings date), Performance, Technical, Valuation, Financial, Ownership and News (the latest headline and Finviz's one-line digest of why the stock is moving).
- Click a column header to sort: numbers largest first on the first click, text A to Z. Rows without a value stay at the bottom either way. An empty cell means Finviz supplied no value; it is never a zero. Percent columns are in percent; market cap, float and shares are abbreviated (M, B, T).
- Click a row, or press Enter, to make that symbol the DOM symbol. The click means the row you pressed, also when a run re-orders the list at that moment. The order you choose by clicking a column heading, and the selected stock, stay from run to run. A share class is sent in your trading broker's form: Finviz lists BRK-B, Schwab calls it BRK/B and Alpaca BRK.B. The same is done for a row clicked in the Market window.
- **Save as new watchlist** creates a named watchlist from the rows shown, in the order shown (the first 200). It never replaces a list: if the name is already in use the Screener says so and saves nothing, so a list that an armed strategy follows (ORB UP, ORB DOWN) cannot be overwritten from here. Open the new list from More > Watchlists.
- If you change a filter, the order, the signal or the tickers after a run, or a run fails, the count line turns yellow and says **FROM AN EARLIER SCREEN: press Run**. The rows on screen then answer the previous screen, and Save as new watchlist stays off until you run again.

## Scan: run a screen on a timer and see what is new

Finviz answers a search as of the moment you ask. **Scan** asks again on a timer and marks the names that were not in the list before, which is how a screen becomes a scanner.

- Set or pick a screen, then press **Scan** (next to Run). Choose **every minute**, **every 2 minutes** or **every 5 minutes**.
- **Several scans at once:** press **New window** (beside Sound) to open another Screener. Each window runs its own screen, its own Scan and interval, and keeps its own list, NEW marks and Sound chip; its title shows the screen's name and "SCANNING" while Scan is on, so you can tell which one found new names. Up to 6 can be open. More > Scan brings the most recent one forward. Each Scan run is one Finviz request, so six windows every 10 seconds stay far inside Finviz's limit.
- The first run is the starting list: nothing in it is marked. From the second run on, a name that joins the list gets **NEW** and the time in the **New** column, moves to the top, and a short high double "ping-ping" plays, a sound FastDOM uses for nothing else: not the Windows notification sound and not any order, price-alert or signal sound (switch it off with **Sound**; it plays even when order sounds are muted). The status line names the new symbols.
- NEW stays for 15 minutes, then only the time remains. A name that drops out and comes back within 15 minutes is not announced again, so a stock sitting on a threshold does not ring on every run.
- Changing a filter or picking another screen while Scan is on starts over with a new starting list. Press Scan again to stop; closing the window stops it too.
- Click a row to send it to the DOM, as always.

What a scan is and is not: it is a search repeated on a timer. On Finviz's free pages that is every minute or more, with quotes delayed 1 minute and no premarket; it finds names that newly meet your filters within a minute or two, and cannot see halts. With Finviz Elite it is every 10 seconds on real-time data, with lists of the biggest movers of the last minutes and of halted stocks (see below). Neither is a feed of trades: the single trade that makes a new high is seen at the next run, not as it happens.

## News view

Choose **News** among the views above the results (Overview, Trading, ..., News): the table shows each stock's latest headline. Click a stock and all its headlines open in a panel under the table, as Finviz's own news view lists them: newest first, each with its date and time (in your computer's local time zone; the date is written on the first headline of each day), the headline as a link and the source. Click a headline to open it in your browser; click another stock to see its news; drag the bar above the panel to make it taller or shorter. With nothing selected the view is the table alone. Clicking a stock still sends it to the DOM, as in every view. With Finviz Elite the headlines come from Finviz Elite's news list (up to 100 a stock, the newest 50 shown, **More** shows the rest); without it, from Finviz's free quote page. Headlines are kept for five minutes per stock.

## With Finviz Elite

If you subscribe to Finviz Elite and have saved your token (Configuration > Services > FINVIZ ELITE, **Validate**), the Screener reads Finviz's Elite export instead of the free pages. The window title then says "Finviz Elite: real-time". What changes:

- **Real-time figures**, including pre-market (4:00 to 9:30 Eastern) and after-hours (4:00 to 8:00 PM), instead of quotes delayed by a minute.
- **SIGNAL** gains the Elite lists: **Top Gainers** and **Top Losers** over the last 1, 2, 3, 5, 10, 15 and 30 minutes and 1, 2 and 4 hours, the after-hours lists, and **Halted**. These are Finviz's own lists, worked out on its side.
- **ORDER** gains the same windows, so any screen can be ranked by how much each stock moved in the last minute or five.
- An **Intraday** view shows the move over 1, 2, 5, 15 and 30 minutes and 1 hour, relative volume, volume, number of trades, and the after-hours price, change and volume.
- **Scan** can run **every 10 seconds** or **every 30 seconds** (Finviz's own Elite auto-refresh is 10 seconds; its stated limit is 10 requests every 5 seconds). A run is a single request. The interval you pick beside Scan is remembered for the next time the Screener is opened (10 and 30 seconds are offered only with Elite; without it the Screener starts at 2 minutes). While Finviz Elite is not answering, a window's runs go to the free pages and wait a minute between runs until Elite answers again. A scan does not start a run while **Choose filters** or a change of the list is still working.
- **The AI uses it too.** ASK AI here, **Create with AI** in Watchlists and screening questions in the Market Desk go through the same Finviz planner. With Elite the AI is told about the real-time lists and may use them, so "which stocks are halted right now?", "what moved most in the last 5 minutes?" or "after-hours gainers over $10" become Finviz Elite screens, run on the real-time export (unless the AI gives a filter two values, which then runs on the free pages). The answer says "from Finviz Elite (real-time)" when it came from there. The Market Desk's market picture also comes from Finviz Elite (see Movers), and its answers name that source. Ask FastDOM (help) knows all of this from this manual.

- **MOVE** (next to Scan) lists only the stocks that moved at least a chosen amount over a chosen time: up or down 0.5, 1, 2, 3, 5 or 10 percent, in the last 1, 2, 5, 15 or 30 minutes or the last hour. Finviz has no filter for this, so FastDOM applies it to the rows it has read; changing it needs no new request. "any move" switches it off.
- **Ready-made Elite screens** come first among the ready-made screens in the SAVED list: sudden up-moves and down-moves (2% in 5 minutes among stocks at $20 or more with $100M traded today), 1-minute bursts (1% up), halted stocks, and Finviz's own top gainers of the last 5 minutes.

A sudden-move scan is therefore one pick: **Elite: sudden up-moves**, then Scan every 10 seconds. Every run reads your liquid universe ranked by its 5-minute move; a stock that crosses 2% joins the list, is marked NEW, moves to the top and rings. Change the two MOVE boxes to make it stricter or looser, and add filters (relative volume, float, news) to narrow it. Finviz's own Top Gainers 5M list is the top twenty of the whole market, mostly small stocks; within a $20 and $100M universe it is usually one or two names, which is why the ready-made screens use the MOVE rule instead.

A halt watch is **Elite: halted stocks** with Scan on: a stock that is halted joins the list and is marked NEW. A resumption is seen only as the stock leaving the list.

Things to know:

- Finviz's export ignores a filter value it does not recognise and returns the whole market without saying so. FastDOM therefore checks every screen before sending it, confirms its filters once on Finviz's own page, and refuses the answer when a list that should be short comes back with most of the market.
- The export takes one value per filter. A screen with two values in one filter (an AI-chosen screen can have them) is run on the free pages instead, and the status line says so.
- It is still a search repeated every ten seconds or more, not a feed of trades. It will show a stock within seconds of it entering a list, not at the trade that put it there.
- Your token is sent to Finviz only, over an encrypted connection, as part of each request. It is not in any address FastDOM shows, saves or logs.
- If Finviz does not answer one request (no answer in time, too many requests, a server error, no network), nothing is switched off: that one reading comes from the free version of Finviz or the other free sources and says so, and the next reading goes to Finviz Elite again. You do not have to press anything.
- If Finviz refuses the token (an expired subscription, or a new token generated on the site), nothing breaks: a refused token is treated exactly like a missing one. From that moment the Screener, Movers, the Market Desk and the AI screens all use the free version of Finviz and the other free sources, and say why. Finviz Elite stays OFF, also after FastDOM restarts, until you press **Validate** under Configuration > Services > FINVIZ ELITE; a refused token is not tried again by itself. The log file records the switch-off and its reason. Validate stores the token you pasted (or, with the box empty, keeps the one already saved) and checks it with Finviz: if Finviz accepts it, Elite is ON again for Movers, the Market Desk and the AI from their next search and for the Screener from the next time it is opened; if not, FastDOM stays on the free version. A Screener window that was opened with Elite keeps its Elite controls; ordinary screens in it run on the free pages, and a screen that needs Elite (Halted, the last minutes' movers, the move rule) is not run and says so. Configuration > Services shows whether Finviz Elite is ON or OFF and why.
- **Every result says which Finviz it came from.** The Screener shows "Finviz Elite (real-time)" or "Finviz free (delayed)" beside the count; Movers has a Source column on every tab ("Finviz Elite (real-time)", "Finviz free (delayed)", your broker, TradingView, Stock Analysis); AI screens start with "Source: ..." and label each row.
- **Without Finviz Elite** everything works as before on the free pages: the Screener (delayed 1 minute, no Elite lists, the Elite ready-made screens are not offered), Movers and the Market Desk on the broker's lists and the other discovery sources, and AI screens on the free filters.

## Ready-made screens

The **SAVED** list starts with the screens you saved yourself, followed by screens built from the rule sets you work from. Picking one loads its filters and runs it; you can change any filter afterwards and save your version under another name. A ready-made screen cannot be deleted.

- **W: momentum** (W for Warrior Trading) is Ross Cameron's selection in his own words: price $1 to $20, already up 10%, relative volume over 5, float under 20 million, biggest gainers first. **Warrior: momentum with news today** adds a headline today. He checks the catalyst by eye; so should you.
- **A: gappers and movers** (A for Andrew Aziz; up 2% and down 2%) is the Gappers watch list from Andrew Aziz's scanner settings: $5 and up, 50k shares, ATR 0.5, 2% from the close. On the free pages it works from the open, not premarket.
- **A: high volume trending** (up and down), **breaking out with volume** and **breaking down with volume** use his price, volume, relative volume, ATR and float filters with a 1% move from the open (Finviz has no 0.5% step, and its nearest float step to his 30 million is 20 million).
- Every either-way rule is two screens, one up and one down: Finviz does not accept "up or down" as one choice for change, change from open or gap. If a filter has two or more values (the AI sets them for "technology or energy"), FastDOM runs one screen for each and joins the rows: every stock once, in the chosen order, at most 12 screens for one run. This always reads the free pages and takes about five seconds for each screen. Finviz shows no figure for a few orders, such as the size of a fund ("the 10 largest Vanguard or iShares ETFs"). FastDOM then asks Finviz to put the joined rows in order, which is one more screen. If Finviz does not do that, or if the joined list has more than 1,000 rows, the rows are taken in turn: the first of each kind, then the second of each, and so on. The order then holds within each kind only, and the status line says so (in Quick scans, point at the scan box to read it).

Not in these screens, because Finviz has no filter for them: a new intraday high or low as an event, volume in the last minute against normal, VWAP crosses, short-timeframe RSI and Bollinger bands, opening range breaks, and halts.

The **Your test** column on every result shows your own test for that row: **liquid** means $20 or more and $100M traded today, **liquid + gap** adds a gap of 1% or more. Today's dollars are volume times price as Finviz reports them. Your test was measured on premarket volume, so after the open this is the easier of the two; treat it as a first cut, not as "in play".

## Saved screens

Press **Save** to keep the filters, order, signal, tickers, MOVE rule and view now set: a small window asks for the name (the screen picked in **SAVED** is suggested, so saving it again keeps its name). Picking a saved screen in **SAVED** loads and runs it. **Delete** removes the screen picked there. Saved screens are kept in screener-presets.json in user-data on this PC.

## Limits

- Data comes from public Finviz pages with no key or account. Finviz states that quotes on its free pages are delayed 1 minute, and its classifications and figures are not audited by FastDOM.
- Each run is two page requests, paced with FastDOM's other Finviz reads, so it takes a few seconds. A run that joins several screens (a filter with two or more values) is two requests for each of them, and sometimes two more for the order: about ten seconds for two screens, about a minute for twelve. If Finviz cannot be reached or does not answer in time, the status line says so and the previous results stay.
- Chart patterns and signals are Finviz's own classifications. "Wedge down" is a pattern label, not a completed breakout.
- If the live filter list cannot be read when the window opens, the list shipped with FastDOM is shown so you can still set a screen; running it needs the live list.



# Analysis | Economic Calendar: US events and the mark beside News

Open **More > Economic Calendar**, or press the small **!** beside **News** in a chart. The window lists the US economic events of a week: jobs, inflation, Federal Reserve decisions and minutes, oil inventories, Treasury auctions, holidays. Each day stands under its own heading, and all times are your computer's time.

- **Time** and **Due**: when the event is released and, for today's events, how long until then or how long ago.
- **Importance**: VERY IMPORTANT (red), Moderate (amber) or Low (grey), as the source rates the event. A holiday is marked Holiday.
- **For**: the period the figure is about, for example Nov or 12/26.
- **Actual**, **Forecast**, **Previous**: the result once it is published, what was expected, and the figure before. Actual is green when the source rates it better than the forecast and red when worse. A statement, a speech or minutes has no figures.
- A line stands above the next event of today and the list opens there. Events that have passed are dimmed.
- **◀ Week**, **Today** and **Week ▶** change the week. **Show** hides the events below an importance; holidays stay.
- **Refresh** reads the week again. While the window is open the week is read again every 15 minutes, and every minute while a result of today is due.

## The mark beside News

Every chart has a small mark beside News. It is about today, the New York trading day:

- **Grey calendar**: nothing important today, or nothing important left today.
- **Amber calendar with one day marked**: an event of moderate importance is still to come.
- **Red calendar with an exclamation mark**: a very important event is still to come, or came out within the last half hour.
- **Red alarm clock, blinking**: a very important event is due within half an hour.
- **Dashed calendar with a question mark**: FastDOM could not read the calendar and does not know what is due.

An event keeps the mark at its colour for half an hour after its time, because the market's reaction follows the release. Hover over the mark for today's events with their times and results; click it to open the Economic Calendar. The mark is hidden during a replay: it is about the real today, not the replayed day.

## Ask: which events matter and how to trade around them

ASK needs the optional AI. Under the list you can talk with your AI provider about the events on screen: which of them is important, what a release measures, why it moves prices, how to trade around its time. Type your question and press Enter; the conversation stays in the window, the newest answer on top, until you press **Clear** or close the window. After Clear the next question starts a new conversation: the earlier questions and answers are no longer sent with it.

- The AI is sent the events of the week on screen, today's events, the time and your conversation. It can search the web and gives its own view.
- It is sent nothing about your account, positions or orders, and it places no orders.
- An answer can take a few minutes. It is not advice; what usually happens around a release is not a promise.

## Where the calendar comes from, and its limits

- The calendar is read from Finviz's public economic calendar. No Finviz account is needed. It is not a service Finviz offers to programs, so it can stop working: the status line then says that the last update failed, and the window and the mark keep the last calendar that was read, with its time.
- US events only. Times are converted from New York time to your computer's time.
- The importance, and whether a result is better or worse than the forecast, are the source's ratings, not FastDOM's.
- A result appears when Finviz has it, usually within a few minutes of the release. FastDOM asks for a week at most once in half a minute.
- The mark asks for the calendar once an hour. A copy is kept in the user data folder, so the mark knows today's events right after a start.



# Analysis | News: a symbol's headlines

Open **More > News** for the symbol on the DOM, press **News** in a chart (after the model box) for the chart's symbol, or choose **News** from a position's right-click menu, a watchlist or Movers. The window lists the stock's headlines as Finviz does, newest first: the date on the first headline of each day, the time on every line, the headline, then the source in brackets. Above the list is the stock's own line: symbol, company, price and change today.

- Click a headline to open the article in your browser.
- News times and dates use your computer's local time zone, including daylight saving time.
- The first 50 headlines are drawn; **More** at the bottom shows the older ones.
- Opened from More, the window follows the symbol you select in the main window. Opened from a chart, a position, a watchlist or Movers, it stays on that symbol. The line at the top left says which.
- Headlines are kept for 5 minutes per symbol. **Refresh** reads them again now.
- **Search Google News** opens a wider search in your browser.
- Esc closes the window.

## Where the headlines come from

- With Finviz Elite (Configuration > Services > FINVIZ ELITE): Finviz Elite's news list for the stock, up to 100 headlines reaching back weeks. The price and change on the stock's line are real-time.
- Without Finviz Elite: the news list of Finviz's free stock page. The price and change are marked **delayed**.
- Finviz lists stocks and funds only. For a future, an option or an index, or when Finviz cannot be read or has no headline for the symbol, the window shows headlines from your broker's feed, Yahoo and Google News, and the line above the list says so in amber. Those sources match on the symbol's letters, so some headlines may be about something else.
- This is the same list as the Screener's **News** view shows for a selected stock.

A headline is not a verified catalyst. Read the article before you trade on it.

# Analysis | Quick scans: small scan windows

Open **More > Quick scans**. A small window opens, about 290 by 240 pixels, with one narrow row of controls and a table: the scan, how often it runs, a price filter chip (**$**), a sound chip (**♪**) and a start chip (**▶**). Choose More > Quick scans again and another window opens, so many scans sit side by side in the space one Screener takes. Drag a window's edge to make it smaller or larger; the columns share whatever width it has. Up to 8 can be open, and each new window starts on the next scan of the list. The scans are already set up; the one thing you can set here is a price range. Click a column heading to order the rows. Nothing in these windows places an order. Clicking a row sends its symbol to the DOM.

## Start a scan

1. Pick the scan in the list on the left. The list shows short names; point at the box to read the scan's full name and what it looks for.
2. Pick how often it runs, in the box beside it (**10s** is ten seconds, **1m** one minute).
3. Press **▶**. The scan runs at once and then again at that interval. The chip now shows **■** and the window title shows the scan and the time its rows were read, which moves on with every run.

- Press **■** to stop; the rows stay as last read and the title says "stopped". Closing the window stops the scan too.
- Picking another scan while one is running starts over on the new scan.
- Click a row to send it to the DOM. The click means the row you pressed, also when a run re-orders the list at that moment.
- With Finviz Elite a window can run every 10 or 30 seconds. While Elite is not answering, its runs go to the free pages and wait a minute between runs until Elite answers again.
- The interval you pick is remembered for the next window (it is the same setting as the Screener's Scan interval).
- There is no status line, to keep the window small. Point at the scan box to read the number of rows, the run number, the time the rows were read, which Finviz they came from and the names the last run found new. Only when a run fails does a red line appear under the table saying why; the rows stay as last read and the next run tries again.
- **♪** (on when highlighted) plays the Screener's "ping-ping" when a run finds names that were not in the list before. The first run never rings.
- Figures are shortened so the columns can be narrow: 51.5M for 51,540,000, +118 for +117.86%, 222.1 for a price of 222.12. The Screener shows the full figures.

## Order the rows

- Click a column heading. The first click puts the largest figure on top (the latest time in **Time**; A to Z in **Symbol**). The second click turns the order round. The third click returns to the scan's own order.
- A small cyan arrow above the heading shows the column and the direction: down for largest first.
- The order stays while the scan runs, and when you pick another scan that has the same column.
- Ordering only rearranges the rows shown. It does not change which stocks the scan finds.

## Filter by price

- Click **$**. A small box opens with two fields: the lowest and the highest price. Fill one or both, then press Enter or click outside the box. Both prices are included: 2 to 20 shows a $2.00 stock and a $20.00 stock.
- Leave the first field empty for "up to a price", or the second for "from a price". **✕** removes the filter. Esc closes the box without changing it.
- While a filter is set the **$** chip is lit and the window title shows it: **$2-20**, **$20+** or **≤$5**.
- Each window has its own filter. It applies to whichever scan you pick in that window, and to logs as well: a log then writes only the names inside the range.
- A running scan starts over when the filter changes, so the list is the first 50 matches inside the price range, not the stocks of the old list that happen to fit. A log starts a new log.
- A stock whose price Finviz does not give is left out while a filter is set.
- The filter is not saved. A new window opens without one.

## The two kinds of scan

- A **list** shows the stocks that match now, in the scan's order, up to 50 rows. A name that joins after the first run has its symbol in amber for 2 minutes.
- A **log** has a **Time** column. Each name is written with the time when it joins, newest on top, and the line stays with the figures of that moment after the stock leaves. The names found by the first run are listed under the start time and do not ring. A name that leaves and comes back within 5 minutes is not logged again. The last 200 lines are kept.

## The ready-made scans

- **Top Gainers** and **Top Losers**: Finviz's own lists, biggest move from yesterday's close first. Lists.
- **Low Float Top Gainers**: $1 and over, float under 10 million shares, up today. List.
- **Small Cap - 5 Pillars**: Ross Cameron's selection: $1 to $20, up 10% or more, 5 times normal volume, float under 20 million. The news is not checked here. List.
- **Small Cap - HOD** (high of day momentum): the 5 Pillars stocks that are within 1% of the day's high. Log. Finviz has no "new high of the day" event, so a stock is logged when a run finds it there; a high made and lost between two runs is not seen.
- **Liquid - Gap Up** and **Liquid - Gap Down**: $20 and over with $100 million traded today, gapping 1% or more. Lists. **$ Vol** is volume times price.
- **Power Earnings Gap**: stocks whose first session after an earnings report is today and that are, so far, gapping the way the PEG list asks: $10 and over, 200,000 shares a day, opened 5% or more above the prior close, up 8% or more, above the open, 2 times relative volume, never below the prior close today, and in the top 40% of today's range. List, shown from 9:47 Eastern (before that Finviz's free figures are still the session before). It is today's picture and can change before the close; the stock joins the PEG list (More > Movers > PEG) only if the finished day passes. The $90 million traded rule of the list is not applied here.
- No scan shows more than six columns.
- With Finviz Elite only: **Running Up** and **Running Down** (Finviz's top gainers and losers of the last 5 minutes across the whole market that moved 2% or more in those minutes), **Liquid - Running Up** and **Liquid - Running Down** ($20 and over, $100 million traded, 2% or more in the last 5 minutes) and **Halts** (stocks Finviz lists as halted; a resumption is not reported). All logs.
- **Everything in the Screener's SAVED list** follows: first the screens you saved yourself (More > Scan, **Save**), then the Screener's ready-made ones (the **W:** and **A:** screens, and with Finviz Elite the **Elite:** ones). Their names are shortened here ("W: momentum", "A: gappers up"); a name of yours loses anything in brackets and is cut at 21 characters, which is what the box shows at the window's opening width. A screen with a MOVE rule is a log of the stocks that cross it; any other screen is a list. To make a quick scan of your own, set it up once in the Screener and save it; it is in the list of the next Quick scan window you open.

## Colours

- **Chg %**, **Gap %** and the minute columns: green for up, red for down, in three strengths. Day moves: under 2%, 2% to 10%, 10% and over. Moves of the last minutes: under 1%, 1% to 3%, 3% and over.
- **RVol** (volume against normal): teal from 2 times, stronger at 5 and 10 times.
- **Float**: blue under 20 million shares, stronger under 5 million.

## What a quick scan is and is not

- It is a search repeated on a timer, as the Screener's Scan is. It is not a stream of trades.
- Without Finviz Elite the intervals are 1, 2 and 5 minutes, quotes are delayed 1 minute, there is no premarket data and the Elite scans are not offered. With Finviz Elite (Configuration > Services > FINVIZ ELITE) the intervals also include 10 and 30 seconds, the data is real-time, and a run is one small request for only the columns shown.
- If Finviz stops accepting the Elite token, a scan that needs Elite stops and says so; the other scans carry on with the free pages.
- The windows that are open when FastDOM closes come back when it is opened again: each in its place and size, with its scan, interval, price filter and sound setting. A scan that was running starts again by itself; one that was stopped stays stopped. A window you closed yourself does not come back. The column order chosen by a heading click is not kept.

# Analysis | Quick scans group: several scans in one window

Open **More > Quick scans group**. One window opens that holds several quick scans and places them itself. Make the window wider or taller and the scans are placed again so that together they always fill it: side by side in a wide window, stacked in a tall one, in rows in between. Nothing in this window places an order. Clicking a row sends its symbol to the DOM.

The group is separate from the Quick scan windows (More > Quick scans). Those still open one window per scan and are not changed by the group.

## What a scan in the group looks like

- A thin top line that says **stopped**, or the time the rows were read and how many there are. The time moves on with every run. **✕** at its right end removes the scan from the group.
- Under it the same controls as a Quick scan window: the scan, how often it runs, the price filter (**$**), the sound (**♪**) and start (**▶**).
- The table works as in a Quick scan window: the same ready-made and saved scans, the same colours, a heading click orders the rows, and a red line under the table appears only when a run fails. See "Quick scans: small scan windows" for the scans and the columns.

## Arrange the group

- The first time, the group opens with the first four scans of the list. Pick another scan in any of them.
- **+ Scan** adds a scan: the next one of the list that the group does not show yet. The group holds up to 8.
- **✕** on a scan's top line removes it. The others are placed again to fill the window.
- To move a scan, drag its top line onto another scan and release. The two change places; the scan you would drop on has a gold border while you drag.
- Drag the window's edge or corner to resize it, or maximize it. The scans are placed left to right, then top to bottom. When the number does not fill every row, the upper rows hold one scan more and the scans of the lower row are wider.

## Start and stop

- **▶** on a scan starts that scan; **■** stops it.
- **▶ All** in the bar at the top starts every scan of the group. **■ All** stops them all; the rows stay as last read.
- The window title and the bar say how many scans are running.
- With many scans on a short interval, runs are sent to Finviz one after another, so each scan may be read a little later than its interval says.

## What is remembered

- The window's place and size, whether it was maximized, and for each scan: which scan it is, its interval, its price filter, its sound setting and whether it was running. They are kept in the user-data folder.
- A group that is open when FastDOM closes opens again by itself at the next start. A group you closed yourself stays closed until you choose More > Quick scans group; it then comes back as it was.
- A scan that was running starts again by itself when the group comes back. A scan that was stopped stays stopped.
- The column order chosen by a heading click is not remembered.
- Only one group can be open. Choosing More > Quick scans group again brings it to the front.
- A saved scan that is no longer offered (for example an Elite scan when Finviz Elite is off) becomes the first scan of the list.

# Analysis | Market: breadth, rotation and trend

Open **More > Market**. The window answers four questions about the whole market: is the move broad or narrow, which sectors and industries money is going to and leaving, which stocks lead and lag, and where your own positions sit among them. It describes what happened. It is not a signal and it places no orders.

## Reading the window

- **Breadth cards (top).** Cards starting with US are counts of all stocks listed on NYSE, Nasdaq and AMEX as Finviz publishes them: advancing against declining, new highs against new lows, and stocks above against below their 50-day and 200-day averages. The remaining cards are counted here from the stock table of the list you chose and start with its tag (S&P, NDX, DOW or R2K): members up against down in the latest session, above against at or below their 20-, 50- and 200-day averages, and members within 5% of their 52-week high against those within 5% of their low. A member with no figure (a recent listing has no 200-day average yet) is counted on neither side, and the card's tip says how many were left out. Green is the first number, red the second; the bar shows the proportion. An index that rises while most stocks sit below their 50-day average is being carried by few names.
- **PERIOD.** 1D, 1W, 1M, 3M, 6M, YTD and 1Y choose the period that ranks everything below. 1M, 3M, 6M and 1Y are 4, 13, 26 and 52 weeks.
- **Sectors / Industries (left).** Performance of the 11 sectors or about 145 industries over all seven periods, best first for the chosen period, with relative volume (today's volume against the group's average). These rows cover all US-listed stocks in the group, not only S&P 500 members. Click a row to filter the stock table to that group; the Sector or Industry button above the stock table removes the filter.
- **BEST 25 and WORST 25 (right).** How many of the 25 best and 25 worst stocks of the chosen list and period fall in each sector, and the range of the list. Nine staples among the best and nineteen technology stocks among the worst is a rotation; a spread across sectors is not.
- **YOUR POSITIONS (right).** One row per symbol you hold in the selected account. An option is listed under its underlying. Each row shows what the symbol is (sector and industry, or the fund's name), its 1D, 1W, 1M and 3M performance, its distance from the 50- and 200-day averages, its rank among the members of the chosen list for the chosen period (1 is the best) and how its sector did over that period. Funds and stocks outside the chosen list show their own figures and no rank; a stock can be ranked in one list and an outsider in another. Futures are not listed. Only the position's name is shown; no quantity, price or account value.
- **STOCKS (bottom).** Four lists: **S&P 500**, **Nasdaq 100**, **Dow 30** and **Russell 2000** (the small-cap list, about 1,950 stocks). Choosing a list changes the table, the best and worst lists, the list's breadth cards and the rank of your positions; the US cards and the sector and industry tables are market-wide and do not change. A list is read the first time you choose it and then kept for five minutes like the rest. The table shows every member with sector, industry, market cap, price, the seven periods, distance from the 20-, 50- and 200-day averages, distance below the 52-week high, 14-day RSI and relative volume. All, Best 25 and Worst 25 choose the list; Best and Worst are taken within the sector or industry filter when one is set. Find filters by symbol or company. Held only keeps the members you hold. HELD marks a stock you hold; OPT marks one where you hold only options. Click a column header to sort. Click a row, or press Enter, to make that stock the DOM symbol.

## Where the figures come from

Without Finviz Elite, everything is read from public Finviz pages without a key or an account: the home page (market-wide counts), the sector and industry performance pages, and the screener's list for the chosen index (one request; two for the Russell 2000). Finviz states that stock quotes on its free pages are delayed 1 minute. With a validated Finviz Elite token enabled (Configuration > Services > FINVIZ ELITE), the stock list, the sector and industry tables and the symbols you hold outside the list are read from Finviz Elite first, and from the free pages when Elite does not answer; the status line names the source of each part. The US breadth cards always come from the public home page. Figures are kept for five minutes; **Refresh** reads the pages again. The status line names each part, how much it returned and when it was read. If one page cannot be read, the others still show and the failed part says UNAVAILABLE; if a refresh fails, the earlier figures stay on screen and are marked as the earlier copy. A stock with no figure for a period (a recent listing has no 52-week figure) shows an empty cell and is left out of that period's ranking, never counted as zero. Sector names are Finviz's: Consumer Defensive is what index providers call Consumer Staples, and funds have no sector.

Finviz's weekly figure can differ by a point or two from a table built on exact Friday-to-Friday closing prices.

What leaves this PC: requests to finviz.com for the pages above. To describe a symbol you hold that is not a member of the chosen list (a fund, or a stock outside the index), FastDOM asks Finviz for that ticker by name, up to 60 of them. Only the ticker is sent, never a quantity, price, account or position size, but Finviz can see that those tickers were asked about from your internet address. Members of the chosen list are read with the whole list and are not singled out.

## History

Finviz publishes only the current figures, so FastDOM keeps its own record: one file per trading session and stock list in the **market-snapshots** folder inside user-data (the S&P 500 file also holds breadth, sectors and industries). Nothing in that folder is ever deleted for age; files of sessions more than two weeks old are kept compressed (the same name ending in .gz, about a quarter of the size) and are read exactly as before. A background job saves each session's close for all four lists about 30 minutes after the bell whether or not the window is open (Configuration > Background, **Market snapshot**), and opening or refreshing the window during the session saves an intraday copy of the list on screen that the close later replaces. Before the open, at weekends and on market holidays the figures are still the previous session's close and are filed under that session. The status line says what was saved and how many sessions are kept. History starts on the day this feature was installed; earlier days cannot be recovered from Finviz. The files stay on this PC.

## Limits

- The stock table shows one of the four lists at a time. A stock that is in none of them appears under Your positions when you hold it, and nowhere else. Membership is Finviz's and can lag an index change by a few days.
- Breadth, sectors and industries are end-of-page snapshots, not a time series; the window does not yet chart the saved history.
- Your positions shows where a symbol stands; it does not measure exposure. A 3x fund moves about three times its sector, and the window does not adjust for that.
- Public pages can change format or become unavailable. A page FastDOM cannot read is reported, not guessed at.



# Analysis | Pulse archive time slices

More > Pulse summarizes archived market observations into time slices: range/ATR context, book delta, and tape delta. It is an archive-analysis view, not a continuous guarantee of live data coverage.



## Workflow

1. Select or type the symbol. Chain-link follows the DOM; typing an independent symbol unlinks it.

2. Choose LOOKBACK, such as one hour through 48 hours, then AGGREGATION, such as one minute through one hour.

3. Press Refresh and inspect the source/coverage status. While the window is open it also refreshes by itself, faster for finer slices: every 2 seconds at 1-minute aggregation, every 10 seconds at 5 minutes, every 30 seconds at 15 minutes and every minute at 30 minutes or 1 hour, and at once when you bring the window to the front.

4. Compare slices within the same symbol and consistent data coverage. Distinguish quiet trading from missing rows.



## Understanding the columns

Range measures actual observed price span; ATR is a range-derived volatility context. Book delta describes resting-side imbalance under the archive's sampling, while tape delta describes classified executed activity. They can legitimately disagree. A bid-heavy book with negative tape delta can mean aggressive selling into resting bids, not an arithmetic contradiction.



Longer aggregation reduces detail and can conceal short-lived changes. Short aggregation can look noisy with sparse prints or depth samples. Archives may retain only a limited recent window; selecting a longer lookback cannot restore already absent data.



If "No data loaded" persists after Refresh, confirm the selected storage backend, collection history, symbol/contract mapping, and requested range. A working chart history endpoint does not populate native-trade or L2 archives retroactively.



# Analysis | Margin and overnight exposure

More > Margin estimates distance to a margin call, conditional call prices, and position size that survives a specified adverse move. It uses account data and configured assumptions. It is a planning calculator, not a broker promise to maintain margin requirements.

Beside Broker BP in the top bar, **MRGN** shows what the account borrows from the broker now: the margin loan the broker reports, or the cash balance when it is negative. It is green when everything held is paid for with cash and the margin check finds nothing, amber while the account borrows, and red when the check needs review. Its tooltip gives the cash-versus-margin line, the broker's available funds, the maintenance cushion FastDOM calculates and any call the broker reports, each under the broker's name. A red line under the top bar (ACCOUNT MARGIN SNAPSHOT) appears when available funds are negative, the calculation shows a maintenance shortfall or the broker reports a call; the same line is at the top of More > Margin. The readout is shown for every broker and practice account whose account data carries a cash balance, a margin loan, available funds or a call. An account that reports none of them, such as a futures-only connection, shows no readout. It is a snapshot of account data: it does not say whether an order will be accepted, and it prescribes no sale and no deadline.

Option positions are named as in the positions list, for example NVDA P162 Dec18 (underlying, put or call with strike, expiry month and day); hover the name on a Margin card for the full contract code. Wherever FastDOM shows this short name, an expiry outside the current calendar year also carries its year, as in NVDA C170 Dec17 '27, so a contract a year out is not mistaken for next month's.



## Setup and use

Confirm the selected account and current positions. For contract-based instruments, inspect the margin-per-contract assumption and use Save margin only when the value is appropriate for that symbol. A blank value clears the saved override. Select Buy or Sell, enter the scenario inputs, and use Check size.



## Read the assumptions

A call-price estimate assumes a relationship between account equity, position movement, and margin requirements. Multiple positions, correlated moves, intraday versus overnight schedules, broker house requirements, and changing maintenance rules can invalidate a simple estimate. A maximum modeled size is not a recommended trade size.



The main window's BP value is broker-reported buying power. Its tooltip separately lists day-trading buying power, intraday buying power, available funds, net liquidation and cash. Missing buying power is shown as unknown, without substituting another balance. The margin banner distinguishes negative available funds, calculated maintenance shortfall and broker-reported call fields. It does not prescribe liquidation quantities or predict a call deadline. Negative available funds alone do not prove a Reg T call or block a Risk Buy/Sell order.

The balance panel separately shows API-reported intraday buying power, available funds, maintenance requirement and call fields. **Retrieved** means FastDOM received a response; it is not the broker's margin-calculation time. Failed refreshes retain the previous figures with a visible warning, and responses older than two minutes are marked stale. Refresh balances requests another response without placing an order.

These account snapshots do not determine whether a specific order will be accepted. Negative balances do not prove every new order is prohibited, and positive balances do not guarantee approval. A snapshot retrieved after a fill cannot establish what Schwab used before that fill. An accepted order does not clear an account margin warning. Confirm the specific order decision and any required margin action with Schwab; FastDOM does not infer an explanation such as hedging or a concentration exemption from the fill alone.

A broker buying-power rejection remains visible for that account during the session, with its order and exact reason, even if later reported balances are positive or another order fills. Dismiss hides that historical notice; it does not establish that a restriction has cleared. Repeated updates for the same rejected order do not restore a dismissed notice. Existing risk checks and broker validation continue to apply; the notice neither retries orders nor disables closing or protective controls.

After a buying-power rejection, **Check what would work** runs an optional broker preview of that rejected order and a bounded set of smaller quantities. It does not run before submission or automatically after rejection. Supported orders are unfilled, single market or limit orders with a broker order ID (at Schwab: stocks and ETFs). The check preserves the original account, symbol, buy/sell/short instruction, limit price, session and duration. It shows the largest passing quantity tested below the rejected size, rechecked once, with its order value and projected balances. This is a current preview, not a guaranteed maximum or proof of what would have filled earlier. If conditions change, the service is unavailable or no passing size is verified, the result says so. Nothing is submitted, retried or changed in your ticket. Switching account or dismissing the notice cancels its diagnostic display.

Schwab concentration requirements can rise when a position's Point of No Return (PNR) falls within its Expected Price Range (EPR). Displayed balances can lag the requirements enforced during order validation. FastDOM does not currently receive verified PNR/EPR thresholds and does not infer a concentration breach from a generic buying-power rejection. In thinkorswim, inspect Monitor > Activity & Positions > the position's BP Effect or Margin Req. A successful refresh does not prove that displayed buying power is usable for a particular order.



If values are blank, stale, or inconsistent, refresh account data and compare with the broker's own margin display. Do not invent a margin value to make the calculator accept a desired quantity. Record the assumptions used when comparing two scenarios.



This view does not place a trade merely by running Check size. Any resulting order still needs an execution action through the usual paths. Broker requirements and account restrictions remain authoritative.



# Analysis | Performance calendar and Learn trade review

Performance and Learn work with the fills of every broker. FastDOM reads the fills of the selected account about every 30 seconds and keeps them on this computer, whether Performance or Learn is open or not. Alpaca also gives older fills when they are asked for. NinjaTrader lists the current day only, so a day on which FastDOM did not run, or on which the account was not selected, has no fills for it. Alpaca charges its regulatory fees by the day and not by the fill, so its fills show no fee. Until December 31, 2026 the fills of Alpaca and NinjaTrader accounts were not kept, and both windows stayed empty for them.

## Performance

More > Performance opens calendar-style results. Use previous/next, Today, and Month/Week/Day to select the reporting period; Refresh reloads supported account/execution history. Read whether a value represents realized trade P/L, day/account P/L, or an aggregate before comparing it with another panel. Realized P/L is measured against the average price paid for the open position, the same average the position line and chart show: selling part of a position above its average books a profit and below it a loss, whichever purchase came first. Once a position is fully closed the total is the same as a broker's first-in-first-out statement; only the split between partial closes can differ, so a broker or tax report may show a different figure for a day on which part of a position stayed open. In Day view, click a symbol to see each closing fill with the average price it was measured against and when that position was opened; double-click that symbol to close the list again.



**Commission and fees.** FastDOM shows what the broker charged for your fills beside the results, wherever trades are listed. Performance: FEES in the summary for the period on screen, fees on the day's line, and a FEES column for every symbol and every closing fill; a closing fill's figure is its own charge plus its part of what the opening fills cost. Learn: on the day's heading, on every trade and on every fill; the AI gets the same figures. Main window: FEES TODAY at the right of the ORDER HISTORY title, and the FEE column of that list with the charge of each row's fill. A fill that closed shares and opened others stands on two rows and its charge is split between them by quantity, so today's rows add up to FEES TODAY. Market Desk is given the fee of each line of the day's history. Account Details: Commissions & Fees under Realized P/L. No result is reduced by them: realized P/L stays price against price, and what you kept is the result minus the fees. A dash means the broker has not reported fees for those fills; it does not mean they were free. Schwab reports fees in its transaction records, sometimes after the fill; fills stored without fees are asked for again once after each start, as far back as Schwab goes (about two months), so older days stay without. Simulation and a replay charge nothing and show $0.00. NinjaTrader: the fills reach NinjaTrader without a fee, so the FastDOM add-on measures what the broker took. When a fill opens or adds to a position, the account's realized result drops by exactly the fee of that fill. The add-on reads that drop about two seconds after the fill and keeps it as the charge of one contract of that product, for example 0.94 for one Micro E-mini S&P 500 contract. Every fill of that product then shows its contracts times that charge on its ORDER HISTORY row and in FEES TODAY, on a live account and on a NinjaTrader demo account, which is charged the same simulated fee. The first trade of a product after NinjaTrader starts shows a dash until it is measured, for at most half a minute. A position opened and closed within two seconds measures nothing; the next one held longer does. Where nothing was measured, FastDOM shows NinjaTrader's own commission figure if you chose a commission plan for the account in NinjaTrader (Control Center, Accounts tab, right-click the account, Edit Account, Commission). An account that charges nothing, such as Sim101, shows 0.00. It needs the add-on of 2026-12-29 or later (Configuration, Install / repair NinjaTrader bridge, then compile in NinjaTrader); with an older add-on the rows keep the dash. Alpaca gives FastDOM no list of fills, so nothing is shown for it.


Trade pairing, partial exits, fees, timestamps, broker corrections, and session boundaries can affect totals. A missing day can mean missing import/coverage rather than zero trading. An open position's unrealized movement is not necessarily part of a closed-trade result.



## Learn

More > Learn opens trade review for a selected date. Previous/next and Today move through sessions. ANALYZE WITH AI sends the available review evidence for a read-only analysis. It does not change historical fills or place corrective trades. It gives the day and each trade a grade from A to F and a rating from 1 to 10, with what was good and what to do better. It sees the fills (price, shares, time) and the stop and target orders that rested for the trade: where the stop was at the entry, every time it was moved, and the targets. So it can tell whether the risk was set from the start, and whether an exit was the stop, a target or your own decision. It does not know your reason for the trade.

**Slow day, too many trades.** Learn also measures whether there was something to trade. ANALYZE WITH AI compares SPY, QQQ and each stock you traded with the same hours of up to ten trading days before: the gap at the open, how far it moved, and how many shares changed hands. 100% is a usual day. It also counts how many trades you opened, how many of them in the first 15 minutes, and how many were open at the same time. The AI gets these figures and says when you traded too much for a slow day; many trades on an active day are not a fault. The blue lines in DAY REVIEW show the same figures, so you can check what it says. For a day that is more than about two weeks back, whole days are compared. Options and futures are not measured. When no price history is available, the lines are missing and the AI says nothing about the market.

**A film about this.** When the day's trades clearly show one of the habits our Trading Therapy cartoons are about, the review ends with that film: its title, the trades that show the problem, and **Watch**, which opens it on YouTube in your browser. The habits are: a stop moved further away or no stop at all, too many trades on a slow day, selling a winner too early, and holding or adding to a loser in the hope that it turns. It is one film at most. After a good day, or when none of these plainly happened, there is none. The AI chooses from FastDOM's own list and cannot add a link of its own. The list is read from the FastDOM website when you press ANALYZE WITH AI, so new films appear without an update; nothing about you or your trades is sent there. Without a connection to the website FastDOM uses the films it already knows. The AI can choose wrongly; the trades it names let you check.

FastDOM writes the stops and targets down while it runs, from this version on. For a trade from before, a trade made in another program, or orders changed while FastDOM was closed, it has no such record; the AI is then told so and judges that trade by its fills alone, without calling it a trade without a stop.

The heading shows the day's realized profit, the same as in the Performance calendar, then the number of trades, exits and fills. A trade runs from the first share until you are flat: a trade closed in three pieces is one trade with three exits. The Performance calendar counts every exit as a closed trade. When the broker reported what it charged, the heading ends with the day's fees, each trade shows its fees after its result and each fill its own; the results stay before fees (Commission and fees, under Performance).

A trade held overnight is listed on every day on which you bought or sold some of it. Bought on Monday and sold on Tuesday, it is an open trade on Monday and a closed trade on Tuesday, with the date beside its entry time. The result beside a trade is what it made on that day, so the trades add up to the day's profit. A trade that was still open when the day ended shows OPEN, with the profit or loss already taken on that day after the word realized. In the list of its fills, the line HELD shows the shares you began the day with and their average price. The AI gets the same figures.

When FastDOM has no record of the purchase, it cannot tell a sale from a short sale and lists it as an open short, unless the broker reported it as a closing sale; then it counts only among the fills.

The other way round, when FastDOM has no record of the sale, it goes on counting the shares as held, and later trades in that symbol are listed together as one open trade. This happens when you reset the Simulation account while you hold shares, when shares are transferred or called away, or when you opened neither Performance nor Learn for about two months.



## Review workflow

1. Select the correct account and date.

2. Verify executions/trades are present and quantities/prices agree with broker records.

3. Identify a specific question: entry timing, exit management, oversized risk, or deviation from a plan.

4. Run the optional AI review if your AI provider is ready.

5. Separate observed facts from model interpretation. A model cannot recover missing execution context or know your unrecorded intention.



For discrepancies, report the date, symbol, reporting scope, and redacted trade details. Do not "fix" a result by deleting live archive records. Historical price touching an exit level is not evidence your actual order filled there.



# Analysis | Financials: company fundamentals, shares and short interest

## Opening it

More > Financials opens a company's fundamentals. It opens on the symbol that is on the DOM. After that the window keeps its own symbol: type another ticker in the Symbol box and press Enter (or Load) to read a different company without changing the DOM. Use DOM symbol loads whatever the DOM shows now. Choosing More > Financials while the window is already open only brings it forward. The view is read-only: it never changes the DOM symbol, accounts or orders. It covers stocks and ETFs, not futures or option contracts.

## What it shows

The top cards group the figures by subject, and each card names its source in the corner. Hover a figure for its definition or exact value. The cards are packed into equal columns that fill the window, so widening the window shows more columns and shortens the page. A card appears only when its source has figures for the symbol.

- **Shares and short interest**: shares outstanding, shares issued and treasury shares, the float, short interest in shares with its settlement date, short interest as a percentage of the float, days to cover, and the change since the previous report.
- **Valuation, Profitability, Growth, Estimates and earnings, Financial strength, Dividend, Ownership, Price and trading, Performance, Company**: the Finviz snapshot, including forward P/E, analyst target price, the earnings date, and insider and institutional ownership.
- **Fund profile** (ETFs and other funds): category, sponsor, expense ratio, asset type, tags, total holdings, assets under management, and Finviz's return and flow figures. For a fund the company cards that do not apply (valuation, profitability, growth, ownership) are simply absent.
- **Broker fundamentals**: the fundamentals your market-data broker reports (Schwab), with plain labels: market cap, shares outstanding, 52-week range, beta, average volumes, valuation ratios, margins, returns, debt ratios and the dividend amounts and dates. Figures the broker leaves empty are not shown, and for a fund the company-only ratios (margins, P/E, returns) are left out.

Below the cards, **Statements as filed with the SEC** shows the income statement, balance sheet and cash flow for the last eight quarters or five fiscal years (switch with Quarterly / Annual), newest first, with margins, revenue growth and free cash flow worked out from them. **Short interest history** lists the last 24 settlement dates with shares short, the change from the previous report, average daily volume and days to cover. Its % of float column appears only when a float is published for the symbol; many ETFs have none.

## Key signals

Above the cards, **Key signals** lists what FastDOM works out from the SEC statements and the short-interest reports already loaded in the window. It is plain arithmetic on those figures; nothing extra is fetched and no AI is involved. Each row shows the result and, beside it, the figures it was worked out from, so you can check it against the tables below. A row marked **WATCH** or **ALERT** is one to look at first; the mark is a fixed threshold, not a trading signal.

- **Revenue**: the latest quarter and its growth against the same quarter a year earlier, with the previous quarter's growth for comparison. WATCH when revenue is falling, ALERT when it fell more than 20%.
- **Margins**: gross and operating margin, and the change in points against the same quarter a year earlier. WATCH when either fell five points or more.
- **Net income**: the latest quarter's profit or loss and how many of the last eight quarters were profitable. WATCH on a loss, and also when a profit sits on top of an operating loss, because that profit came from items outside day-to-day operations.
- **Cash runway**: cash and short-term investments divided by the free cash flow spent over the last four quarters. It assumes the same rate of spending and no new funding, so read it as "how soon the company needs money", not as a forecast. WATCH under 24 months, ALERT under 12. A company with positive free cash flow shows Self-funding. No runway is shown unless all four quarters of cash flow are filed.
- **Share count**: the change in shares outstanding (or average diluted shares when that is what the filings state) over a year. WATCH from +5%, ALERT from +20%. A rise of 90% or more, or a fall of 45% or more, is reported as a possible stock split or reverse split, because filed share counts are not split-adjusted.
- **Current ratio**: current assets divided by current liabilities. WATCH below 1.
- **Debt**: long-term debt against stockholders' equity. WATCH above two times equity or when equity is negative.
- **Stock compensation**: stock-based compensation as a share of revenue over the last four quarters. WATCH from 15%.
- **Short interest**: the latest report as a percentage of today's float (or in shares when no float is published), the change from the previous report and over six reports, and days to cover. WATCH from 10% of float or a jump of 25% in one report, ALERT from 20% of float.

A company that files only annual statements gets the same signals worked out from fiscal years. A fund has no statements, so it shows at most the short-interest row.

## AI brief

**AI brief**, at the right of the Key signals panel, asks your AI provider (Configuration > General > AI PROVIDER) for a short plain-English reading of the company: one headline, what the company or fund is, three to six points by topic (growth, profitability, cash, dilution, debt, short interest, valuation, fund), and a list of things to check elsewhere. It usually takes under a minute.

- It runs only when you press the button. Loading a symbol never calls the AI.
- The AI is given only the public figures loaded in this window and the key signals. Nothing about your accounts, positions or orders is sent, and the AI has no web access or tools for this request.
- It explains the figures; it is told not to calculate its own, and FastDOM checks its answer. Any number in the brief that is not in the loaded figures is listed in yellow under the brief as "Not found in the loaded figures". Treat a sentence that uses such a number as unverified. The check catches invented numbers; it cannot tell that a real figure was attached to the wrong claim, so read the brief against the signals and tables.
- It has not read the filing text, the news or the chart. It cannot know about an open share offering, guidance, lawsuits or events unless a figure shows it. It gives no price target and no buy or sell opinion, and it is not advice.
- The last brief for each symbol is kept and shown again the next time you load that symbol, with the AI model and the time it was written. When a newer quarter or short-interest report has been loaded since, a yellow line says so; press **Update AI brief** to rewrite it.

If the button reports that AI setup is required, finish the provider setup in Configuration > General.

## SEC filings

Below Key signals, **SEC filings** shows what the company's filing list at the SEC says by itself, from the type of each filing and the item numbers on its 8-K reports. No filing text is read for these rows and no AI is involved. Each row has an **Open** link to the filing at sec.gov. The panel appears a moment after the figures, and only for companies that file with the SEC under the symbol; most funds and some foreign companies show none.

- **Latest report**: the most recent quarterly or annual report (10-Q, 10-K, 20-F or 40-F).
- **Listing notice** (ALERT): an 8-K item 3.01 in the last 12 months, which reports a delisting notice, a failure to meet a listing rule, or a transfer of listing. Open it to see which.
- **Restatement** (ALERT): an 8-K item 4.02, where the company says earlier financial statements should no longer be relied on.
- **Late report** (ALERT): a notice (form NT) that a report could not be filed on time.
- **Bankruptcy** and **Debt trigger** (ALERT): 8-K items 1.03 and 2.04.
- **Auditor change** (WATCH): 8-K item 4.01.
- **Prospectuses**: how many prospectus filings (forms 424B) were made in 12 months and the latest one. A prospectus is filed when securities are offered: new shares, notes, or shares resold by holders. WATCH when the latest is under 90 days old. More than twenty in a year is treated as routine note issuance, as banks do, and is not marked.
- **Registration**: the latest registration statement (S-1, S-3, F-1, F-3) in three years. A shelf registration shows that the company can sell securities at short notice; it is capacity, not a sale. WATCH when filed in the last 12 months.
- **Private share sales** (WATCH): 8-K item 3.02, a sale of shares or convertible securities outside a registered offering.
- **Material agreements**: 8-K item 1.01 in the last six months. Financing agreements are reported under this item, along with ordinary business deals.
- **Insider sale notices**: Forms 144 in the last 90 days. A Form 144 is notice of an intended sale of restricted shares; it does not show that the sale happened.

When none of the marked rows applies, a line under the list says so. That is a statement about the filing list only: an at-the-market program, warrants or a going-concern warning live in the text of the report, which the list cannot show. Use the filing check for those.

## AI filing check

**AI filing check**, at the right of the SEC filings panel, reads the filings themselves for dilution and solvency. It usually takes under a minute.

What happens when you press it:

1. FastDOM chooses the filings: the latest quarterly or annual report, up to two offering documents (prospectus or registration) from the last 12 months, and up to three 8-K reports from the last six months that carry a financing, listing or reporting item (1.01, 1.03, 2.04, 3.01, 3.02, 3.03, 4.01, 4.02, 5.03). Earnings-only 8-Ks are not read.
2. It downloads them from sec.gov and cuts each one to the passages that contain fixed wording: going concern and substantial doubt, at-the-market programs and equity lines, offerings, listing deficiencies and reverse splits, defaults and waivers, material weaknesses and restatements, liquidity statements, convertibles, warrants, shelf registrations and authorized shares. For an offering document it keeps the cover, use of proceeds and dilution; for an 8-K, the text from its first item.
3. Your AI provider is given those passages, the SEC filings rows and the key signals, with no web access or tools, and reports what the passages state. Every finding must carry a word-for-word quote.
4. FastDOM looks up each quote in the text it downloaded. A finding whose quote is there is shown with the filing it came from as a link. A finding whose quote is not there is moved to the end and marked **unverified**.

Reading the result:

- Findings are marked ALERT (the company itself puts its survival, listing or reporting in question, or a share sale is under way), WATCH (standing capacity to add shares or pressure: an open share-sale program, warrants, convertibles, a shelf, a waiver) or left unmarked for context.
- **Searched by FastDOM, not found anywhere in the latest report** lists wording that appears nowhere in the whole report, such as going-concern wording or an at-the-market program. FastDOM searches the full text for this itself, so it does not depend on the AI. It covers the latest report only, not older filings.
- **Filings read** lists exactly which filings were used, as links.
- Numbers in the findings that are not in the passages are listed in yellow, as in the AI brief.

Limits to keep in mind:

- The AI sees selected passages, not whole filings, and never the exhibits. Something worded differently from the fixed list can be missed. A clean result is not proof that nothing is there.
- The quote check proves the words are in the filing. It does not prove the AI's sentence about them is right: read the quote, and open the filing before acting on a finding.
- Filings state capacity and terms as of their date. They rarely say how much of a share-sale program has been used since, and they say nothing about what the company did after the filing date.
- Proxy statements, insider forms and foreign companies' 6-K reports are not read.
- It gives no opinion on the share price, and it is not advice.

**Hide** beside the AI brief and AI filing check titles folds the text away to one line (the brief's headline, or the number of findings) so the figure cards move back up; **Show** unfolds it. A newly written text is always shown.

The last check for each symbol is kept and shown again when you load the symbol, with the model and time. When the company has filed since, a yellow line says so; press **Update AI filing check**. Nothing about your accounts, positions or orders is sent to the SEC or to the AI provider.

## Ask a question

The **Ask** box, below SEC filings, is an open conversation with your AI provider about the company on screen. Type anything and press Enter or Ask: "What is the news behind this drop?", "What did they guide on the last earnings call?", "Why did the gross margin change?", "How much of the at-the-market program has been used?", "Is this a good buy here, and what would change your mind?". A question up to 2,000 characters is accepted.

What the AI is given, and what it may do:

1. **The window as context.** The figures loaded in the window, the key signals, the SEC filings rows with links to the filings, and the paragraphs of the latest quarterly or annual report that share the words of your question (FastDOM downloads the report from sec.gov once and reuses it; "fall" also finds "decreased", "lawsuit" finds "litigation"). For anything these cover, the window's figures are the reference.
2. **The web.** It can search and read web pages for what the window cannot show: news, the reason for a move, earnings results and guidance, analyst actions, anything after the latest filing. The pages it used are listed as links under the answer; hover over a link to see the full address before opening it.
3. **Its own knowledge and its own view.** It is asked to give an assessment when you want one, with its reasoning, how confident it is and what would change its mind.
4. **The conversation.** Every earlier question and answer about this company in the window is sent along, so a follow-up such as "and compared with AMD?" is understood. Very long conversations drop their oldest exchanges.

An answer that searches the web can take a few minutes; the status line says so while it works. A plain question about the figures is usually much faster.

Reading the answer:

- Words in quotation marks are the report's own. FastDOM looks up each quote in the paragraphs it sent; a quote that is not there is marked **unverified**.
- **Web pages used** lists the pages the AI says it relied on. FastDOM does not check that a page says what the answer claims: open it when the point matters.
- A small yellow line names the numbers in the answer that are not in this window's figures or the report paragraphs. They came from the web or from the AI itself. This is a label, not an error: it tells you which numbers to check against the pages listed.
- The line under each answer says which report paragraphs were supplied and how many web pages the AI listed. FastDOM knows only what the AI lists: an answer with no pages listed may still have drawn on a search.
- A web page is offered as a link only when its address is https on an ordinary named site. Anything else the AI returns (plain http, a numeric address, an address on your own network) is left out.
- Loading another company while a question is being answered stops that question; ask again when you come back to the company.
- An AI's opinion is an opinion. It can be wrong about news, can misread a page, and does not know your account, your position or your risk. It is not advice.
- The last 30 answers for the company stay in the window, newest first, until you load another symbol or close the window; they are not saved.

Your question, the conversation and the public figures are sent to your AI provider, and its web searches run at that provider. When the provider is Claude Code, the pages it then reads are fetched by the Claude Code program on this PC, so those sites see your internet address just as they would if you opened the page yourself. Nothing about your accounts, positions or orders is sent to the SEC, to the AI provider or to any web page. The AI has no access to your files and cannot place, change or cancel an order.

## Where the figures come from

- **Finviz** quote page: the snapshot cards. No account or key needed.
- **SEC EDGAR**: the statements and the filed share counts, taken from the company's own 10-Q and 10-K reports, and the filing list and filing documents used by SEC filings and the AI filing check. No account or key needed.
- **Massive** (optional): exact short interest per settlement date with history, the float, and share counts by class. This needs a Massive API key in the FASTDOM_MASSIVE_API_KEY environment variable; the free Massive plan is enough. Without a key the short interest and float shown are the Finviz figures, with no settlement date or history.
- **Your market-data broker**: the Broker fundamentals card.

A source that fails is named in the yellow line at the bottom and the rest of the view still loads.

## Reading it correctly

- Short interest is reported by the exchanges twice a month and published about a week after each settlement date. It is never a live figure. Always read it with its settlement date.
- Shares outstanding is the count on the cover of the latest SEC filing when that agrees with the other sources. For a company with several share classes the filed count can belong to another class, so the listed class's count is shown instead and the all-classes figure appears beneath it.
- Statements are in US dollars as the company filed them. Filings do not state every quarter directly: the fourth quarter, and cash flow in every quarter, are derived by subtracting the earlier year-to-date figure from the later one. A dash means the company did not file that line under a tag FastDOM recognises; it does not mean zero.
- Per-share figures and share counts in the statements are as originally filed and are not adjusted for later stock splits, so an older column can look out of scale after a split.
- ETFs and most foreign companies file no US-GAAP statements with the SEC, so their statement tables are empty; the snapshot cards still load.
- Days to cover in the history is the exchange-reported figure. It does not go below 1.00, so a heavily traded symbol can show 1.00 on every row.
- A fund's name and description come from Finviz as written and can disagree with each other after the fund changes its objective. Check the sponsor's page for the current terms.
- Finviz figures can lag a new filing by a day or more. Confirm anything you will trade on against the company's own report.

## Limits

Answers are reused for 15 minutes per symbol, and Massive short interest for six hours; Refresh fetches Finviz, the SEC and the broker again at once. The free Massive plan allows five requests a minute and each new symbol uses up to three, so loading several symbols quickly can leave some Massive figures to be filled from Finviz until you press Refresh a minute later. Nothing is fetched unless the window asks: there is no background refresh. The filing list is fetched once when a symbol loads and reused for 15 minutes. The AI brief, the AI filing check and answers to questions are written only when you press their buttons, and filing documents are downloaded only for a filing check (up to six per check) or a question (the latest report, once).



# Analysis | Portfolios: long-term plans of stocks and funds, saved and tracked

## What it does

More > Portfolios builds a list of stocks or exchange-traded funds for a long-term goal, lets you save it under a name with its date, finds saved portfolios by search, tracks how every saved portfolio has done since its date against SPY, and can buy the list after a review in which you can change amounts and symbols. The window has three tabs: **Plans** (ready-made plans by category, with what each holds today), **Recommend and save**, and **Track performance**. It opens on Plans. It is for holding periods of months, not for intraday trading.

**Who chooses the holdings.** BUILD THIS PLAN on the Plans tab takes a plan's holdings as they are, with no AI. RECOMMEND and ASK AI are the AI's choice: a Finviz screen supplies the candidates: for a stock plan up to 100 stocks with their figures (fund plans and Core mixes are described under Ready-made plans below). The AI then chooses which of them go into the portfolio, and how many, and gives a reason and a main risk for each one, and a reason for candidates it left out. You do not enter a number of stocks. The AI can only choose from the candidates: a symbol it names that the screen did not return is dropped and counted in a note. Because the AI uses judgement, two runs of the same portfolio can differ.

## Plans: ready-made plans by category

**The Plans tab** lists 94 ready-made plans in the categories of an investing app's plan hub: **Equities**, **Thematic**, **Core**, **Popular**, **Industry**, **Bonds** and **Geography**. A chip for each category, with its count, shows only that category's plans; **All** shows every plan under its heading (Thematic is split into Technology, Energy and resources, Health, Money, Consumer and media, and Industry and property). Type in **Find** to narrow the list as you type: every word must be in the plan's name, description, category or kind ("bond", "dividend", "etfs", "semiconductors").

**A plan is a screen, not a fixed list.** Each plan is a Finviz screen, so its holdings are whatever the screen returns on the day: nothing is kept up to date by hand. Click a plan and the right side shows its description, its category and kind, and **what it holds today**: the screen's first 12 holdings with a price, in the screen's order, with sector (or part), price and Finviz figures, the number of matches, and the exact screen at the bottom. The holdings are read from Finviz's free pages; the AI is not asked. They are kept for 10 minutes; **Refresh holdings** reads them again.

**BUILD THIS PLAN** copies the selected plan's holdings, exactly as the Plans tab shows them, to the Recommend and save tab as a portfolio of your own, and opens that tab. No AI is asked and nothing is chosen among them: a stock or fund plan gives the holdings shown in equal parts, a Core mix gives the largest fund of each part at the plan's shares. Their price history is read for the past figures (the Months and Max fall % boxes on the Recommend tab apply, so a Max fall % can add a cash share), which takes a few seconds; meanwhile the list is marked **BEING BUILT**. The portfolio is then marked NOT SAVED: save it, or buy it and take out or add symbols in the order review. A note on it says it was copied with no AI choice. If the plan's holdings could not be read on the Plans tab they are read when you press the button. A plan with fewer than three holdings today is not built.

**To have the AI choose**, press **RECOMMEND** on the Recommend and save tab; BUILD THIS PLAN leaves the plan selected in the Ready-made box for that. The AI's portfolio is a new result: it may keep fewer holdings than the plan shows, or take candidates further down the screen. If the copied portfolio was not saved, the AI's result replaces it and the status line says so; save the copy first to keep both.

**BUY PORTFOLIO on the Plans tab.** Type **Amount per holding $** beside the buttons and press **BUY PORTFOLIO**. The plan is copied as BUILD THIS PLAN copies it, with no AI, and the order review opens on it (see Buying the portfolio below). Nothing is sent before SEND in the review. When you press SEND the portfolio is saved under the plan's name and the orders go out; if you cancel, the copy stays on the Recommend and save tab, not saved.

**Seeing that the window is working.** While the window is reading anything, the words beside the PORTFOLIOS title say what, followed by three moving dots, on every tab: "Searching" while a plan's holdings are read from Finviz, the step in progress while a portfolio is built ("Running the Finviz screen", "AI is choosing among 40 candidates"), "Reading prices" for returns, the Track tab and the buy list, and "Sending orders". When the dots are gone, nothing is in progress. The BUY PORTFOLIO review shows the same beside its title while it reads a price.

**Double-click a holding** in any of the three holdings tables (a plan's holdings, a portfolio's stocks, the stocks beside the Track chart), or select it and press Enter, to open **Financials** on that symbol and put it on the DOM, which also moves the chart linked to the DOM. If Financials is already open it switches to that symbol. The trading broker and account do not change. A fund shows what Financials has for it, which is less than for a company.

**The categories.**

- **Equities**: dividend income (the first plan, the one the window starts on), dividend growth (five or more years of raises), large-cap (S&P 500 members), mega caps, tech giants, technology leaders, mid-cap, small-cap, large-cap quality, growth at a reasonable price, large-cap value, defensive, momentum and small-cap growth.
- **Thematic**: 47 themes from Finviz's theme tags, among them artificial intelligence, semiconductors, cloud, software, cybersecurity, data centers, robotics, self-driving, electric vehicles, space, quantum computing, clean power, nuclear, gold miners, water, genomics, obesity drugs, medical devices, fintech, payments, crypto stocks, U.S. regional banks, eCommerce, gaming, travel, home buying, defense, industrial automation, reindustrializing America (US industrials), telecom, REITs and agriculture. The largest companies come first; a theme is one theme, so it is not diversified, and Finviz tags themes broadly, so the AI keeps the stocks whose own business is the theme.
- **Core**: five mixes of broad stock and bond funds at fixed shares, from Aggressive (100% stocks) through Moderately aggressive (80/20), Moderate (60/40) and Moderately conservative (40/60) to Conservative (20/80). The stock part is 60% US, 30% developed markets and 10% emerging markets; the bond part is 85% US and 15% international. One fund is held for each part.
- **Popular**: the most traded large companies, and the largest ETFs by money held.
- **Industry**: one plan per sector (technology, healthcare, financial services, energy, media and communications, consumer discretionary, consumer staples, industrials, utilities, basic materials, real estate): its companies worth $10 billion or more, largest first.
- **Bonds**: bond funds: broad investment-grade, high-yield corporate, corporate, Treasury and government, inflation-protected, mortgage-backed, municipal and international.
- **Geography**: funds of emerging markets, developed markets outside the US, Europe and single countries, and plans of large European, Asia Pacific and Latin American companies whose shares trade in the US.

## Ready-made plans and the boxes

**Ready-made plans on the Recommend and save tab.** The Ready-made box lists the same plans under the same headings. Choose one and press RECOMMEND. The line under the boxes states what the plan screens and how its holdings are chosen.

**Stock plans.** The stocks the screen returns are the candidates, and the AI chooses among them as described below.

**Fund plans** (Bonds, the fund plans of Geography, Largest ETFs). The candidates are the 40 largest funds of the screen by money held. The AI knows a fund by its name and price figures only (Finviz gives a fund no earnings or sector), and is told to choose 3 to 8 large, plain funds that hold what the plan names, to leave out leveraged, inverse, single-stock, option-income, buffered and currency-hedged funds unless the plan asks for them, and not to take two funds that hold the same market. The funds are held in equal parts. Without the AI, the five largest are taken. Fund screens are always read from Finviz's free pages.

**Core mixes.** Each part has its own fund screen; the AI chooses one fund for each part among the eight largest of its kind, and each fund is held at its part's share (for Moderate: US stocks 36%, developed markets 18%, emerging markets 6%, US bonds 34%, international bonds 6%). A fund is held for one part only. If the AI names no usable fund for a part, that part takes its largest fund and a note says so; if the AI cannot be used at all, or in an edition without it, every part takes its largest fund.

**The boxes.** Months (how long you mean to hold) and Max fall % (the largest fall from a high you accept). Both are optional. They apply to a ready-made portfolio and to a described idea; a filled box takes precedence over a figure in the description. There is no box for a number of stocks or for a return: the AI decides the number, and a return cannot be targeted.

## Describe an idea

**Describe an idea (AI assistant).** Type what you want, for example "3 months outlook portfolio that can return 5-10% with 10% drawdown", and press ASK AI or Enter. The AI reads the horizon and the fall limit from the text and words a Finviz screen for the kind of company that suits it; FastDOM validates that screen against Finviz's filter list and runs it, and the AI then chooses among the candidates as for a ready-made portfolio. If the text names a number of stocks, the AI is told and aims near it. If the text names a return, it is not used to choose the stocks, and a note under the result says so: a return cannot be targeted or promised. Anything in the idea that a Finviz filter cannot check is listed under the result as "Not checked by the screen". If the idea is not a stock screen the window says so and nothing is saved. This part is hidden in an edition without the AI assistant.

## How the stocks are chosen

**Candidates.** The first 100 stocks of the screen, in the screen's order (all of them when the screen finds fewer). A screen that finds more than 100 is cut there, so the order the screen ranks by decides which stocks the AI sees; the result line shows how many the screen found and how many the AI chose from. A stock with no price is skipped, and so is a second share class of a company already taken.

**The AI's choice.** The AI is given the goal, the horizon, the fall limit if there is one, and every candidate's figures from Finviz (valuation, growth, margins, returns on capital, debt, dividend, beta, volatility, price performance). With a fall limit it is also given each candidate's own largest fall in the price history read. It is told to judge them the way a careful analyst would: to leave out a stock whose figures contradict the goal or look like data errors or one-off effects, to prefer stocks that fit on several figures over ones that top a single ranking, to spread across sectors and industries unless the goal is one sector, and to prefer steadier stocks when there is a fall limit. It normally chooses 8 to 20 stocks, never fewer than 3 or more than 30. All chosen stocks get the same weight. The stock table shows why the AI chose each stock with its main weakness under it (click a stock to open its Finviz figures under the row), and the result shows a "Left out by the AI" list with reasons, and the model that made the choice.

**What the AI has not seen.** Only the screen's figures and, with a fall limit, the past falls. It has not read news, filings, earnings calls or charts for this, and it does not know your finances or other holdings.

**When the AI's choice cannot be used.** If the AI does not answer, answers with something unreadable, or names fewer than three candidates, FastDOM takes the screen's first 15 stocks, at most three a sector, and a note under the result says so and why. Press RECOMMEND again for an AI selection. The AI step usually takes about a minute. An edition without the AI assistant always uses the fixed rule and says so.

## Past behaviour and Max fall %

**Past behaviour.** FastDOM reads daily price history for the chosen stocks or funds (two years from the connected broker; Yahoo's six months when the broker has none) and reports, for the basket bought and held (in equal parts, or at the plan's shares for a Core mix): the largest fall from a high, and the lowest, highest and median return over every past period of your horizon's length.

**Max fall %.** If the basket fell more than your limit in that history, part of the portfolio is held as cash so that the same fall, scaled down, would have stayed inside the limit (cash = 1 - limit / past fall). The holdings keep their relative weights in the rest. This is arithmetic on the past: a future fall can be larger. If more than half ends up in cash, the window says the stocks do not suit the limit.

**No return target.** Neither a screen nor the AI can make a return happen, so the window does not ask for one, does not choose stocks to reach one and never says one will be reached.

**The past flatters the list.** The stocks are chosen on today's figures, and several screens ask for past price gains, so the same stocks naturally show good past returns. A portfolio chosen a year ago by the same screen would have held other stocks. Read the past figures as a description of these stocks, mainly of how far they fell, and not as what the screen earns.

**What the figures do not include.** Dividends, fees and taxes. The periods overlap and cover one stretch of market, so they are not independent samples and not a forecast. When history is shorter than the horizon, no full-horizon return is shown. When history could not be read for a stock, it is named and left out of the figures.

## Save, search and theoretical return

**A result is not saved until you press SAVE.** After RECOMMEND or ASK AI the portfolio is shown and listed first on the left as "NOT SAVED". Type a name in the Name box above it, or keep the suggested one, and press SAVE (right of the Name box) or Enter. The word next to the button says NOT SAVED or SAVED; on a portfolio that is already saved the button reads RENAME. It is then kept with the date and time it was made, exactly as shown: stocks, prices then, weights, screen, the AI's reasons, the left-out list, notes and summary. Only one unsaved result is held: making another replaces it, and the status line says so. An unsaved result is lost when the window or FastDOM closes. You can look at saved portfolios and come back to the unsaved one meanwhile.

**The saved list.** Saved portfolios are on the left, newest first, each with its date, time and name, and "(bought)" when a buy was sent from it. Click one to see it again. To change a name, select the portfolio, edit the Name box and press RENAME; nothing else about it changes. Delete removes the selected saved portfolio after a question, or discards the unsaved one. Portfolios are kept in `portfolio-recommendations.json` in the FastDOM user-data folder (the newest 500).

**Search.** Type in the Search box above the list and it narrows as you type. Words are looked for in the name, the ready-made portfolio's name, the idea you described, the date (2026-12-11, 2026-12, December or Dec), the symbols, company names and sectors of the stocks in it, and the word "bought". Every word typed must match, in any letter case: "dividend 2026-11" finds dividend portfolios saved in November 2026, "nvda" finds every saved portfolio that holds NVDA. The heading shows how many match. Clear shows all again. The unsaved result stays listed whatever is typed.

**Theoretical return.** Selecting a saved portfolio reads the daily closes of each stock and of SPY and shows the Now and Return columns and one line: what the portfolio would have returned if bought on its date at the saved prices and weights, cash earning nothing, next to SPY over the same time. Only closes of the saved day or later count; before the first one the line says there is no close since it was saved. It is price change only and is not a record of fills: orders you sent may have filled at other prices or not at all. A stock with no close since is left out and the count of priced stocks is shown. UPDATE RETURN, at the bottom, reads the closes again while the same saved portfolio stays selected. The button is shown only for a saved portfolio: one that is NOT SAVED or still being built was priced a moment ago, so there is nothing to compare yet.

## Track performance

**The Track performance tab** follows every saved portfolio from the day it was saved. Nothing is stored for this: the figures are worked out from daily prices each time the tab is opened or REFRESH is pressed, so they are as current as the latest daily close the connected broker (or Yahoo) gives.

**The table** has one line per saved portfolio: the date saved, its name, Holdings (the number of stocks or funds, shown as priced/total when some have no price), days since saved, Return, SPY over the same days, vs SPY (the difference), Largest fall (the biggest drop of the portfolio's value from a high since it was saved), the best and worst stock, and Bought. Gains are green and losses red, always with a sign. Click a heading to sort, for example by vs SPY. The line above the table counts how many portfolios are up or down and how many are ahead of or behind SPY.

**The chart.** Click a portfolio and the chart below draws its return since the saved date as a blue line and SPY's as an orange line, both starting at 0 on the saved date, one point per trading day. Move the mouse over it to read a day's figures. Beside it, the portfolio's stocks are listed with the price then, the latest close and each return, best first. Double-click a portfolio in the table to open it on the Recommend and save tab.

**How the figures are made.** As if the whole portfolio had been bought on the saved date at the saved prices and weights and never changed; the cash share earns nothing. Only closes of the saved day or later are used. A stock with no close yet counts as unchanged until its first one; a day a stock has no bar carries its last close forward; a stock whose history cannot be read is left out and the rest are scaled as in the theoretical return. A portfolio saved today shows a dash until there is a close. Price change only: no dividends, fees or taxes. SPY's starting price is its last daily close when the portfolio was made, so on the first day the comparison can be off by SPY's move earlier that day.

**Bought.** When orders were sent from this window, Bought shows their estimated cost and what those shares are worth at the latest closes. The cost uses the prices estimated when the orders were sent, not your fills, and later sales are not known here: Positions and Performance show what you actually hold and made.

## Buying the portfolio

**Buying the portfolio.** Enter Amount per stock in dollars and press BUY PORTFOLIO. For a Core mix, whose holdings have different shares, the amount is the average per holding: each fund gets its share of the amount times the number of holdings (for $1,000 and Moderate: $1,800, $900, $300, $1,700 and $300). FastDOM reads the current ask of each holding (the last price when there is no ask; when no quote can be read in time, the price saved with the portfolio) and opens the **BUY PORTFOLIO** review. Nothing is sent before you press SEND there.

**The review.** One line per symbol: its price, its allocation (its part of the total, in percent), its dollars, the whole shares those dollars buy (the dollars divided by the price, rounded down) and what the shares cost. A symbol whose single share costs more than its dollars shows 0 shares and "Not ordered"; it stays in the list and is not sent. Above the list are the account and trading mode the orders will use and the Total, the dollars shared out over all symbols. Below it, one line says how many orders would be sent as the list stands, for how many shares, the estimated total, what stays unspent, and which symbols are not ordered. While the review is open the Portfolios window waits behind it; the main window does not, so the DOM, the charts and Flatten work as usual.

Change the list before sending:

- **Amount $** of a symbol: type the dollars and press Enter or Tab. Its shares follow; the other symbols keep their dollars, so the Total changes.
- **Allocation %** of a symbol: type its part and press Enter or Tab. The Total stays; the other symbols give up, or take, the difference in proportion to what they have. Allocations always add up to 100.
- **Total $**: type another total and press Enter. Every symbol keeps its allocation.
- **EQUAL PARTS** gives every symbol the same part of the Total.
- **Remove** takes a symbol out of this purchase. The others keep their dollars.
- **Add symbol**: type a stock or fund symbol in your broker's form and press ADD or Enter. Its price is read and it joins the list with the amount per holding you entered; change its dollars or allocation like any other. A symbol whose price cannot be read is not added. Options and futures are not taken: a purchase sends stock and fund orders only. At most 60 symbols.
- **REFRESH PRICES** reads every price again and works out the shares again. A price that cannot be read keeps the earlier one, and the message names it.

What you change applies to this purchase only: the saved portfolio keeps its own holdings and weights, and its theoretical return is still worked out from those. An entry that is not a number, or an allocation outside 0 to 100, changes nothing and says so.

**SEND** shows how many orders it sends. If you typed in a box and pressed SEND without leaving the box, that press applies the entry and the shares change: nothing is sent, the message asks you to check the list, and the next SEND sends. If the account or trading mode changed while the review was open, the new one is shown and SEND asks once more. Cancel or Esc closes the review and sends nothing.

**What is sent.** Each order is a market Day buy on the account named in the review, sent one after another through the same checks as the order ticket: risk limits, the trading mode, the audit log. A rejected order is reported and the next symbol is tried; after three rejections in a row the rest are not sent. An order whose outcome could not be confirmed stops the list, and the message says to check Orders and Positions before sending that symbol again. Nothing is retried. A portfolio that is not saved yet is saved, under the name in the Name box, when you press SEND and before the first order; if it cannot be saved, no order is sent. If a portfolio that was not saved is replaced by a newer result while its review is open, SEND sends nothing. The result of the buy, with every accepted order and its shares, is kept with the saved portfolio, which is then marked "(bought)". On the Track tab, Bought values those shares, a symbol you added in the review included.

- No stops or targets are placed, and FastDOM does not sell or rebalance the portfolio later. Manage the positions as any others.
- The cash share is a recommendation: the amount per stock is what you type. To keep the suggested cash share, size the amount accordingly.
- If the market is closed, the orders wait for the next open, when prices can differ from the estimate. The review and the result both say so, with the time of that open. Until then the orders are listed under Orders in the main window and no position is shown.
- In Simulation and in replay the orders go to the Simulation account or the replay's virtual account, like every other order.

## Sources and limits

**Sources and limits.** A stock screen comes from Finviz Elite when a validated token is enabled, otherwise from Finviz's free, delayed pages; fund screens and the Plans tab's holdings always come from the free pages. SPY is the comparison for every plan, bond plans included; the source is shown with each recommendation. Finviz's figures are not audited by FastDOM. The AI's choice and reasons rest on those figures only. The AI provider and model are the ones set for the AI assistant; if that provider fails, the fixed rule is used and the note gives the provider's message. This window is research. It is not personal investment advice and it does not know your finances, taxes or other holdings.

# Analysis | Local alerts and AI-drafted rules

## Local alert rules and AI drafting

Open **More > Alerts**, the chart's **Alerts** button, or **Create Alert** in Desk or Partner. Desk/Partner copy the text you entered into the alert editor. Describe the condition and select **Draft with AI**, or build it manually and press **Review rule** (Draft with AI does that step for you). Review the exact symbol, crossing, confirmations, evaluation timing and expiry, then press **Activate reviewed rule**. It stays greyed out until the rule has been reviewed, and any change in the editor greys it out again until you press Review rule once more. AI only drafts; no alert is armed by analysis, and no alert places orders.

Supported rules cross above/below a literal price, session VWAP, or the high/low of the first 1 or 5 minutes after 09:30 Eastern. Choose live ticks or completed 1-minute closes. Optional AND conditions require price on the same directional side of VWAP and/or bar volume at least a chosen multiple of the prior 20 completed 1-minute bars. Volume confirmation requires candle-close evaluation and at least 21 session bars. VWAP is a volume-weighted typical price of completed 1-minute bars. Dynamic rules currently support equities during 09:30–16:00 Eastern, not futures sessions or options. Unsupported AI requests are rejected rather than translated into arbitrary indicators or trading instructions.

## When a rule fires, limits and data

Rules notify by app sound, toast/activity and saved history. Manage up to 50 saved rules; edit, pause/resume or delete them. New rules expire within 31 days, fire at most once per Eastern session date and stop at their configured total trigger count. Editing and activating a replacement resets that rule's count. The manager also lists existing chart price alerts. Editing a chart alert changes its price/direction in place, preserving its chart line, active/paused state, sound/email settings and original first-quote behavior. Use New to create a richer rule.

FastDOM must remain open with fresh, non-delayed data. No phone app or server is involved. Quotes older than 15 seconds and completed bars more than 90 seconds past their closing time are rejected. History polling runs approximately every 15 seconds plus provider response time; candle-close alerts are not instantaneous. Missing session bars block VWAP/opening-range evaluation. After arming, resuming, restarting, reconnecting or changing data providers, rules establish a new baseline and do not replay crossings that happened while offline. Confirmation must hold on the crossing observation; becoming true later does not trigger. The manager displays waiting states and retains the latest 500 fired events. The alerts of the Power Earnings Gap list (More > Movers > PEG) appear in the same history, sound and toast; they are switched on and off on the PEG tab and are not among the saved rules here.



# AI and audio | Check Trend, Partner, and Desk

These features are advisory/read-only. They help interpret supplied evidence and do not themselves authorize a trade. They are distinct from the chart's active Manage control.



## Check Trend

Uses the chart's selected AI model to review completed-candle trendline anchors. The purpose is validating/refining displayed structure, not predicting a guaranteed target. Existing lines may remain after failure; read the completion message to know whether a new review succeeded.



## Partner

More > Partner opens a focused thesis workspace. Pick a quick question and use ANALYZE THESIS; you do not have to type a plan. CLEAR removes the conversation/display context in the window; it does not alter the account.



**Quick questions.** "LONG: entry plan" and "SHORT: entry plan" make Partner build the trade itself: entry price and trigger, stop, first target. "LONG/SHORT: hold, reduce or exit" is for a position you already have. "PICK A SIDE" chooses long or short and gives that side's plan. You can still type your own entry, stop and target, and Partner will judge that plan instead.



**The answer.** The first lines are the decision:

- **VERDICT** is GO (enter at the current price), WAIT (enter only at the stated price), NO_GO (wrong side here), or for a position HOLD, REDUCE or EXIT. WAIT always comes with a price; Partner may not answer "wait for confirmation" without one.
- **PLAN** shows side, entry, stop, target and reward/risk. FastDOM works out reward/risk from the three prices; it is not the model's arithmetic. "LEVELS INCONSISTENT" means the stop or target is on the wrong side of the entry: ignore that plan.
- **TRIGGER** is the event that must happen at the entry price. **VOID IF** says when the plan must not be taken, including how far is too far to chase.
- **PRICE NOW**, the last line, compares the plan with the price at the moment the answer is shown. An answer takes about a minute, so this line tells you whether the entry has been reached, how far price is from it, the reward/risk from the current price, or that the stop or target has already been passed and the plan is void.

The plan contains prices only, never a quantity. Nothing in it is sent as an order; use CREATE ALERT to be told when the entry price trades.



**Data quality.** For stocks on Schwab data, trades carry no buyer/seller side and the Level 2 book can be momentarily crossed. Partner then decides from candles, session levels, VWAP and the quote, says so under DATA QUALITY, and lowers its confidence. It still gives a verdict and a plan.



The result depends on the market evidence provided. Ask for invalidation, missing evidence, and contrary scenarios, not just agreement with a desired direction. A written suggestion to move a stop does not mean FastDOM submitted that modification from Partner.



## Desk

More > Desk supports broader research questions: what is moving, ORB opportunities, relative strength, regime/sentiment, catalysts, watch planning, and review of trading history. REFRESH RESEARCH refreshes the evidence; ASK THE DESK submits a question; CLEAR CHAT clears the conversation. One question can name up to ten symbols, and the Desk looks up each of them; if you name more, it is told which ones were left out and says so. The ready-made questions in the list are always answered by the Desk itself. A question you type becomes a Finviz screen, answered with a list of symbols, only when it asks for stocks that meet criteria you name. When the data source has no figure for SPY, QQQ or IWM, the board and the AI are told "n/a", never 0%; without a figure for QQQ no stock is called stronger or weaker than QQQ. When a question is about your trading history, today's orders and trades go to the AI with it, without your account number.



Read source times and gaps. A stale research snapshot does not become current because a model's response is newly generated. If your AI provider is missing, unavailable, or not signed in, follow Optional AI setup. Model access and request limits are separate from FastDOM's broker authorization.



## Daily watchlist from the Desk

CREATE WATCHLIST, next to REFRESH RESEARCH, opens a **daily watchlist** window with every symbol currently on the LIVE OPPORTUNITY BOARD, in board order. It becomes available once the board has loaded. The window is the same watchlist as the main window's: click a row to switch the DOM to that symbol, and the last price, change, sorting, add (+) and remove (×) work the same way. Trading hotkeys work while it has focus, as in the main window. Changes there never alter your main watchlist.



Pressing CREATE WATCHLIST again replaces its symbols with the current board and keeps the window's position. If the daily watchlist is open when you close FastDOM, it reopens with the same symbols next time. If you close the window yourself, it is forgotten. The board is research, not a recommendation: a symbol on the daily watchlist is not a signal to trade it.



# AI and audio | Manage: active AI position management

The chart's **Manage** control is an execution-capable exception to the generally advisory AI tools. It operates on an existing position for the chart's account and symbol, using the chart-selected model and current evidence. Do not use it as a synonym for opening the read-only Partner window.



Management is independent for each broker connection, account and symbol. Switching the chart does not stop another symbol; return to its chart to see or stop that lifecycle. You can enable Manage on another open position concurrently. Broker connection changes stop old management rather than routing its adjustments to the new broker.

When a virtual stop is already armed, Manage can reprice existing standalone profit targets in place while retaining that stop. Quantities and the number of target price levels stay unchanged. A fill, uncertain order, stale quote, or mismatched coverage holds further adjustments. Multiple native tranches at the same target price are managed together. Stops cannot be loosened.

## Starting a lifecycle

Confirm an open position, the exact account/symbol, current working protection, and fresh market data. Click Manage only when you intend to delegate the supported protection-management actions. The service first checks broker/account position state. If flat, it reports that an open position is required rather than opening one for you.



Read the management status, last check, next check, and detail messages. AI proposals pass through deterministic validation, the order service, and risk/broker checks; a proposal can be rejected or withheld. An accepted analysis response is not proof every requested protection order was accepted.

**What Manage sends.** Each review asks the model to hold or to propose a stop and profit targets; a proposal is then compared with the position and orders the broker reports at that moment:

- When part of the position has no working stop at the broker (for a stock, during the regular session), Manage places OCO exit orders (a stop and a limit target in each, GTC, regular session only) for the uncovered quantity, split across the proposed targets, without a confirmation. Lone target orders that are already working are cancelled first so they can be rebuilt as OCO pairs.
- When the position is already covered, Manage changes the prices of the working stop and targets in place. It does not change their quantities or their number, never loosens the stop, and holds when the proposed stop or a target is already crossed by the market. One review changes the whole position: the stops first, then the targets. Shares you add while Manage is on get the stop and the targets the position already has within a few seconds, without waiting for the model.
- A stop without a target, as Risk Buy STP places it, stays without one: Manage moves only the stop, also when other shares of the same position have targets. Before 27 December 2026 such a stop was never moved, and it kept the stops and targets of the other shares from being moved too.
- For a stock in pre-market or after-hours trading, where broker stop orders do not work, Manage arms a virtual stop (or moves the one already armed) instead of sending a stop order, and places extended-hours limit targets only when no exit order is working. During pre-market and after-hours trading an existing broker stop is carried over to a virtual stop at its price, including at the moment the regular session ends while Manage is running.
- Manage does not open, add to or reverse a position. Reviews repeat about once a minute. While the position is not fully covered by broker stops, the next one starts after 10 seconds. When a review fails after the AI was asked, for example because FastDOM refuses its answer, and the stop covers the whole position, the next one comes with the regular minute, so your AI plan is not used every 10 seconds. A review does not need order-book depth: where your data has none, the AI works from the quote and the candles, and missing depth alone no longer makes FastDOM refuse a stop change (before 27 December 2026 it could).



## Stopping and monitoring

Toggling management off cancels its ongoing lifecycle. Going flat causes disengagement. Verify existing broker-held orders independently afterward; stopping the analysis loop is not the same operation as canceling every stop or target. Avoid competing manual or copier changes without understanding how they affect the current lifecycle.



## Limits

AI does not know unseen liquidity, future news, or your intentions beyond the supplied context. Connectivity failures, stale evidence, and model errors can interrupt management. Broker-state verification remains essential. Never assume a protective line on the chart is a native accepted stop solely because Manage is active.



Complete AI setup first, then retry Manage explicitly. The setup dialog deliberately does not start management automatically after checking readiness. Keep read-only research and active order management conceptually separate even though both carry an AI badge.



# AI and audio | Squawk voice narration

Squawk is the chart's spoken event narrator. Toggle it on to hear "squawk on"; toggle it off to stop new chart callouts. It uses deterministic detection plus Windows text-to-speech and the default audio device. **It does not call any AI provider or use the selected AI model**.



## What it calls

Price action includes confirmed higher/lower highs and lows, double tops/bottoms, session extremes, and prior-day breaks. Its initial history pass is silent. Swing pivots are confirmed two completed bars later, so a call is intentionally delayed relative to the turning candle.



Footprint narration reads the newest completed one-minute footprint bar, regardless of the chart timeframe, after a short settling delay. It uses the same deterministic classification family as Footprint. It requires classified execution data and can describe climax, exhaustion, drives, or other qualifying patterns. Confirmation-dependent labels are not all available immediately.



Other enabled chart signals can contribute absorption or book-state callouts. Calls are deduplicated and paced by symbol/category; urgent events can bypass ordinary pacing. One shared speech worker keeps chart windows from speaking simultaneously. Already queued speech can briefly continue after a toggle change.



## If it is silent

Check Windows output device, volume, and speech availability. Confirm the toggle is on and new completed bars/data are arriving. Silence during initial history load or when no qualifying event occurs is expected. Read SQUAWK activity entries to distinguish event detection from audio output problems.



Squawk is not a news service, does not identify institutions, and never places orders. A voice call is an event interpretation, not a command to buy or sell.



# Automation | Trade Copier: copy trades to your other accounts

To copy your trades from one account to several accounts, open More > Trade Copier and follow the steps under Setup below. More > Trade Copier configures replication of supported FastDOM master actions to follower accounts. It starts **COPY OFF** at application startup. This is execution-capable: enabling it can cause one action to generate orders on more than one account.

Master and followers are accounts of the broker selected in the main window: the Schwab accounts of your sign-in, the accounts connected in NinjaTrader, or your configured Alpaca accounts. Nothing is copied from one broker to another. An Alpaca paper account and an Alpaca live account never copy each other, whichever of them is the master, and two rows with the same key are one account and are not copied either. The master chosen as its own follower is not copied to and not counted: its row says "not copied: it is the master account itself". A follower whose keys or sign-in the broker refuses says so beside its row: the follower's row then says **not copied** with the reason, and COPY FAIL repeats it when you trade.

Every entry is copied with the master's number of shares or contracts times the follower's multiplier, rounded down. That counts for ladder and chart clicks and for hot buttons, whether the button takes its size from the Size box, from Amount, from Risk or from a number of its own. Example: Risk Buy with $150 in the Risk box buys 100 shares on the master; a follower at x3 buys 300 shares and so risks about $450, a follower at 0.5 buys 50. The follower gets the same stop, and the targets of the same template. Where the result is less than one share, nothing is sent to that follower and COPY FAIL says so. A button that asks for a stop price asks once, for all accounts.

Flatten, Reverse, the cancel actions, Stop BE, Secure, Take 1 and the percentage buttons are copied too, without the multiplier: they run on every enabled follower and take their size from that follower's own position. V-Stop on the chart is copied as well: setting, moving and switching off the virtual stop, each for the whole position of that account.

A stop or target you drag on the ladder or a chart, and an order you cancel there or with x Cancel or Cancel All in the Orders window, is moved or cancelled in the followers too. That also holds for the exits a Risk Buy placed: FastDOM looks in the follower's account for the exit in the same place. Where it finds none, COPY FAIL says so and that follower's exit stays as it was.

Not copied: SUBMIT in the order ticket, and what Manage or a trailing stop does later on its own.

COPY FAIL also appears when a follower's order was refused, or when its stop or some of its targets were not accepted, with the reason. While copying is on, FastDOM compares each follower's position with the master's position times the multiplier every five seconds and reports POSITION DIVERGED, with a sound, when two checks in a row find a difference. A share or two that comes from rounding in each account, for example after a percentage button, is not reported. Positions an account already held when copying was turned on are not compared either; one line in the activity list names them.



## Setup

1. Identify the current master account shown by the window.

2. Add follower rows from available accounts. Set each row's enabled state and quantity multiplier.

3. Check that no unintended account is selected and that each follower has appropriate permission, buying power, and instrument support.

4. Learn the behavior in simulated/paper accounts before enabling live copying.

5. Turn copying on explicitly and inspect per-follower result/status after each supported action.



## Scope and limitations

The copier follows supported hot-button/DOM/chart actions through application paths. Do not assume it mirrors every broker-side manual order, every external platform action, or every account state change. A master fill is not proof of a follower fill. Multipliers, rounding, limits, latency, and rejection can create different quantities or prices.



Changing the master account or removing a follower is not a command to flatten existing follower positions. Turning COPY OFF stops new replication; it does not erase orders already accepted by a broker. Manage those positions and orders explicitly.



## Monitoring

Read individual follower messages rather than relying solely on the COPY ON indicator. If one follower fails, compare that account's actual working orders and position before repeating the master action. Repeating the master order to "fix" one follower can duplicate exposure elsewhere. Use account-by-account reconciliation to resolve differences.






# Configuration | Application settings reference

Open the main configuration gear. Save commits changes; some are applied immediately and others require reconnect/restart as labeled. The dialog focuses on application settings, with separate secure Schwab setup and broker-account configuration where needed.



## Brokers

Enable the brokers you use; the currently running broker cannot simply be disabled. Simulation, the practice account kept on this computer, is a tick box of its own and may be the only one ticked. The box beside each broker chooses where its quotes, order book and charts come from: the broker's own data unless you choose another feed (see "Choosing the data feed for each broker"). The setup groups below follow the order of the tick boxes. SIMULATION ACCOUNT holds the practice account's starting balance and buying power and the button that resets it (see "Simulation: a practice account without a broker").
NinjaTrader settings include bridge URL, default account, allowed accounts, and live-account access. Alpaca uses account rows with credentials and Paper selection. Schwab links to application setup and reconnect. These choices affect which connections are available, not the contents of external broker accounts.



## General

Default symbol, default quantity, DOM visible levels, and flatten offset define initial display/execution inputs. **Chart zoom on symbol switch** chooses what a chart's zoom does when the chart changes symbol or timeframe, or reloads: **Keep current zoom** (the default), which keeps how many candles you zoomed to while the price axis refits and the chart returns to the latest candle, or **Reset to latest 120 candles**. A copy of FastDOM installed before 23 December 2026 is switched to Keep once; pick Reset here if you prefer it, and it stays. A change applies to open charts at once. Order sounds toggle audio feedback. Reconciler controls automatic resizing of existing protection after fills. **Privacy mode (show only the last 3 characters of account numbers)** shows each account number as three dots and its last three characters in the main window's account box, Account Details, Margin, Performance, Learn and Trade Copier once you press Save, and Desk always shows it this way; while it is ticked, the Alpaca keys and NinjaTrader account names on the Brokers tab are hidden too. Always on top and font scale affect windows. Logging controls file output, size, and retention; some logging changes require restart.



Beta requires only a receiving email address and its verification code. Save email preferences separately from the rest of the dialog. Refresh status retrieves the server's current verification and subscription state. Product updates are optional; verification alone never opts you in. Developer keeps its personal SMTP controls. Email failures do not disable in-app sounds or submit orders.

## Resetting parts of your setup



Configuration > General > Reset to defaults returns selected parts of your setup to what a new installation has. Tick any of: window layout and zoom, hot buttons, keyboard shortcuts, position templates, chart timeframes and default indicators, ORB scan values; then press Reset selected and confirm. Parts you do not tick keep their values: hot buttons reset without the keyboard shortcuts keep the keys they had. Broker connections, risk limits, watchlists, drawings and trade history are never reset.



Before anything changes, FastDOM copies the current settings files to a dated folder named backups\reset-date-time inside its configuration folder and shows you the path. To undo a reset, close FastDOM and copy those files back over the ones in the configuration folder. After a reset the Configuration window closes without saving, so other edits made in it are discarded, and FastDOM offers to restart: Yes closes it and opens it again by itself with the defaults loaded; No keeps it running with the old buttons, templates and layout until the next start.






## Services and Indicators

Services holds the Movers / Market Desk refresh interval and the optional Finviz Elite token. Available features depend on the installed edition. Indicators chooses defaults for new charts. Saved charts restore their own settings. Order Management contains the active take-profit template. Storage selects the archive/authentication backend and requires restart; it does not copy history.



**Finviz Elite (Services tab).** Optional. A token saved before Windows was reinstalled, or before the FastDOM folder was moved to another PC or Windows account, cannot be read: the status line says so, FastDOM uses the free version, and pasting the token again followed by **Validate** replaces it. If you subscribe to Finviz Elite, paste your token into **Elite token** and press **Validate**: it stores the token and checks it with Finviz in the same step. The **Saved token** line then shows the stored token as eight dots and its last four characters, with "validated · Finviz Elite ON" or "not validated · Finviz Elite OFF", so you can tell which token **Remove token** would delete. You find the token on finviz.com under your profile menu, **API and Exports**. FastDOM stores it with Windows protection for your Windows account (in user-data, not in a settings file), clears the box, and never shows it again or writes it to a log; it is sent only to Finviz. The test makes five small requests a second and a half apart, one for each way Finviz may want an export asked for, and lists what each returned: WORKS with the number of rows and the column titles, or the reason it did not. **Remove token** deletes it from this PC and the Screener goes back to Finviz's free pages. Once the test has succeeded, the Screener uses Elite the next time it is opened; see "With Finviz Elite" under the Screener.

## Background tab

Configuration > Background lists everything FastDOM does without a window showing it: scheduled jobs (the ORB morning fill, the market snapshot, workspace save, account sync, chart history prefetch, options collectors), recorders (order-book and footprint archives), broker polling and streams, per-chart indicator refreshes and the display refresh loops.

Each row shows the job, its state (Has not run, Idle, Ran N s ago, Failed), the time and result of its last run, how many times it ran, skipped and failed since the app started, and its schedule. Select a row, or hover over its name, to read what the job does in plain words, when it last ran and how long it took, and why it last skipped. For example the ORB morning fill reads "Outside the fill window (08:20-08:29 Central on trading days)" for most of the day, or "Fill ORB UP / ORB DOWN is switched off on the ORB SCAN tab".

Recent events lists the last 500 runs, skips and failures, newest first; failures are red. A job that skips for the same reason again and again is listed once, when the reason changes. Fast loops such as display refresh and broker polling are counted in the table but not listed as events.

The tab only reports. It cannot start, stop or change a job, and its counts reset when the app restarts.

# Troubleshooting | Accounts work but charts or Watch do not

Start by identifying what succeeds. A populated Schwab account and positions prove trading/account access, not the independent Market Data Key. "Waiting for price history" plus "Schwab market-data authentication is unavailable" points toward history/data authorization rather than missing account discovery.

When the Schwab sign-in is renewed (the sign-in window finishes, or Configuration > Brokers > Reconnect to Schwab), charts and Watch tiles that showed this message load again by themselves; no restart is needed. Charts and tiles that were already drawn are left as they are. If a tile still shows the message afterwards, Refresh in the Watch toolbar reloads every tile.



## Recovery checklist

1. Confirm the intended broker/account and data provider, including NINJA MD state.

2. Open Schwab setup/reconnect and inspect the market-data application profile. Do not replace trading credentials with data credentials or vice versa.

3. Complete both browser approvals if either grant was rejected. Wait for FastDOM's result after the callback.

4. Refresh a supported symbol's chart. If all Watch tiles fail similarly, investigate the shared data path first.

5. If only one symbol/timeframe fails, inspect format, provider coverage, available session history, and contract mapping.

6. Check whether the executable/shortcut points to the intended edition and whether storage selection changed. A different configuration folder may have a different authentication store.



If both approvals completed but Refresh still fails, collect the failure time and redacted activity message. Do not repeatedly delete tokens or re-enter credentials without evidence. A rejected refresh grant needs fresh authorization; a network outage needs connectivity recovery; an unsupported symbol needs a different data request.



Live quotes can work while historical requests fail, and historical candles can remain on screen while live data is stale. Verify both independently before relying on a chart for current decisions.



# Troubleshooting | Missing depth, tape, options, or archive data

Match the missing panel to its dependency. L2 Heat, BookMap, imbalance, Near/Deep, and RSI × Book need depth. Footprint, true delta, and Big Trades need native trades/classification. Options overlays need chain snapshots and valid mappings. Pulse and Performance need the relevant archived records.



## Check in order

1. Correct symbol and futures contract month.

2. Correct effective data provider and healthy upstream connection.

3. Entitlement and actual messages for the required data class.

4. Timestamp progression and sample/level counts, where shown.

5. Selected storage backend and historical coverage for archive queries.

6. Feature-specific scope, timeframe, filters, and confidence/quality gates.



Do not treat a quiet market as a guaranteed outage. Do not treat an empty archive as evidence that the market had no trading. Enabling collection now cannot retroactively create uncollected native prints or depth history.



For options, compare expiration scope, chain completeness, and source time. For mapped futures options context, verify the configured proxy.



When reporting the problem, include the panel, symbol, timeframe/range, provider label, last update time, and whether other panels using the same data still work. This is more useful than only saying "the chart is empty."



# Troubleshooting | AI errors, audio, slow windows, and shutdown


## An error box from one window

A box titled **FastDOM Error** followed by a window's name (a chart window, the BookMap window, the Pulse window and so on) means something failed inside that one window. FastDOM keeps running: the main window, your other windows, working orders and virtual stops are not affected by the box itself.

- Read the first two lines; they name the error. Press OK.
- If the window now looks or behaves wrongly, close it and open it again.
- If you were placing or changing an order from that window when the box appeared, open Orders and check what the broker has before acting again.
- A window shows one error box at a time. While a box is open, further errors in that window are written to the log and not shown, so a window left failing overnight cannot pile up boxes. After you press OK, a different error that happened meanwhile is shown next (up to three, one after another; any more are in the log), and an error you have read stays quiet for half a minute. If it comes back after reopening the window, use More > Report a problem.

- A box that starts **FastDOM could not open** a window means the window failed while it was being created (for example a chart restored at startup). That window is not opened; FastDOM and every other window carry on. Try opening it again.

If FastDOM cannot start at all (a configuration file that cannot be read, for example), one box titled **FastDOM** says "FastDOM could not start" with the reason, and the program exits; nothing is left running in the background. Start it again, and send the message with the log files to support if it repeats.

A box titled **FastDOM Fatal Error** is different: it says the application will close. After restarting, check positions, working orders and virtual stops.

## AI

If a model name is visible but analysis fails, inspect AI readiness (Configuration > General > AI PROVIDER > Validate installation). Missing CLI, missing sign-in, inaccessible executable, network problems, model access, and account usage limits are different failures. Install/sign in under the same Windows environment, Check again, and explicitly retry the action. Do not start Manage just to test a read-only AI setup; use a read-only feature.



## Audio

Squawk and order sounds depend on Windows audio output. A logged event without speech suggests output/synthesizer trouble; no event can simply mean no qualifying condition. Check the specific toggle, completed-bar cadence, and volume. Email alerts are sent by FastDOM's email service to your verified address in Beta and through your SMTP settings in Developer; either way they are unrelated to Windows speaker settings.



## Responsiveness and closure

Large charts, archives, and external services can take time, but an indefinitely unresponsive window is not a normal completion state. Record the exact window, preceding action, timestamp, and error message. Allow normal shutdown to save workspace state. Closing the app is not a substitute for canceling orders or flattening positions at the broker.



If a fatal error appears, preserve a redacted screenshot and report it. After restart, reconcile account positions and working orders before resuming. The caret-style cyclic-reference error is a UI failure; it does not itself establish anything about order acceptance or authentication.



## Unexpected storage window

The isolated storage-preview window can be launched by development verification. Close it without saving unless you deliberately intend a storage change, then use the normal shortcut. If it appears on every ordinary launch, report the shortcut target/arguments rather than changing database providers.



# Reference | Glossary, limitations, and support

**Bid / ask / spread:** highest displayed buy quote, lowest displayed sell quote, and their difference. **Last:** latest reported trade, which may differ from either quote. **Depth/L2:** resting quantities beyond or around best quotes. **Tape:** execution prints.



**OHLC:** candle open, high, low, close. **Timeframe:** duration of one candle. **Completed bar:** interval has ended; the forming bar can still change. **RTH:** regular trading hours under the feature's session convention. **Premarket/extended:** trading outside that regular window.



**Delta:** meaning depends on context. Tape/footprint delta is classified buy volume minus sell volume. Options delta is price sensitivity. Book delta/imbalance concerns resting liquidity. They are not interchangeable units.



**R:** entry-to-stop distance in risk/target workflows. **OCO:** linked orders where one cancellation/execution relationship manages the other under broker/application rules. **Bracket:** entry/protection/target arrangement. **GTC:** good till cancelled subject to broker rules. **TIF:** time in force.



**POC:** price with highest volume in the relevant profile/footprint. **CP/CPR:** central pivot and central pivot range. **DTE/0DTE:** days to expiration / expiring today. **OI:** open interest. **Gamma:** sensitivity of options delta to underlying price under the calculation. **Proxy:** a mapped instrument used to supply context for another symbol.



## About and support

More > About shows the application's identity and build ID. How to reach support is under "Support | Contact support". Include edition/build, Windows environment, broker/data provider, reproducible steps, timestamps, and redacted messages when asking for help. Never include API secrets, passwords, refresh/access tokens, or a live authentication database.



## Scope of this guide

This manual covers the current user-facing windows, major controls, indicators, setup paths, and common failures. It is not an exhaustive broker API reference or a guarantee of every configuration's behavior. Customized scripts, provider changes, experimental features, and future releases can differ. The actual configured script, current status, and broker-confirmed state take precedence over a generic example.



The guide is bundled with the build so it works offline, and it describes the build it came with. Where an older FastDOM document differs, this in-app guide is the one that describes the current controls.



# Support | Contact support

## Email

To contact FastDOM support, email **support@decoglobal.us**. This is the address for questions, problems, bug reports and feedback. The same address is on the website, https://fastdom.decoglobal.us, under Support.

## What to include

Give the build ID from More > About, your Windows version, the broker you use, what you did, what you expected and what happened instead, and the exact text of any error. A screenshot helps; hide account numbers first. If you sent a problem report from FastDOM, include its FD- support ID.

## What never to send

Do not send passwords, API keys, application secrets, tokens, callback codes or your database. Support will never ask for them.

# Support | Ask FastDOM AI help



## Ask a question



Click the **chat AI icon after the More dropdown**, or open **More > Help > Ask FastDOM**, to ask about setup, features, or errors in plain language. Click an example, or type a question and select **Send** (Enter or Ctrl+Enter; Shift+Enter adds a new line). Questions and streamed answers appear in separate chat bubbles. Ask follow-up questions in the same conversation, or use **Copy answer** to copy a reply. Use the numbered buttons below the answer to open the related offline Help topics.



This optional assistant uses your selected AI provider (Codex or Claude Code) or FastDOM hosted DeepSeek, with relevant sections of this Help manual. It does not see your screen, read account details or logs, or perform actions. With **Include app context** checked, each question includes the selected DOM symbol, instrument type, trading mode, data provider, connection flags, and quote timestamps. The assistant uses that snapshot to explain likely causes; hosted AI also has a maintained equity calendar. It does not know whether a separate chart shows a different symbol. Uncheck the box to send the question without live app context. No local AI installation is needed for hosted help. Chart AI features remain separate.



## Choose an AI provider



Click **AI: Automatic · change** at the top of the chat to cycle the provider setting. The selection is remembered for this installation.



- **Automatic** checks whether your selected AI provider's CLI is installed and signed in. It uses that connection when ready, otherwise FastDOM hosted AI. The provider is shown for each request.

- **Local only** uses your selected AI provider and never falls back to the FastDOM server. Codex and Claude Code process requests in the cloud using your own account; local does not mean offline.

- **FastDOM hosted** uses the supplied DeepSeek service and its usage limits.



If a local AI request fails after starting, Automatic offers **Retry with hosted AI**; it does not silently send the conversation to the server. Local only requires an explicit mode change. For Codex, automatic discovery prefers the Codex desktop CLI over an older VS Code CLI on PATH. An explicitly configured CLI path is respected. Support chat always uses the provider's default model, independently of the chart model and saved model selection. Support chat does not inherit the provider's action tools or integrations. Arbitrary local model servers are not supported by this selector.



## Privacy and controls



The question, enabled app context, and up to four recent conversation messages are sent through the selected provider, together with relevant documentation. Hosted mode sends these to FastDOM's help server and DeepSeek. Local mode sends them through your AI provider account without contacting FastDOM hosted help. Never include passwords, API keys, authorization URLs, tokens, or account details. The chat is kept in memory and cleared when this window closes. The **＋** button at the top right (New chat) clears the current conversation. **Stop**, below the question box, stops waiting; any partial answer is incomplete.



Answers may be wrong or incomplete. Verify important instructions against the linked Help. If authorization, connectivity, provider availability, or a usage limit prevents an answer, offline Help and search remain available. Contact support@decoglobal.us for unresolved issues.



# Support | Report a problem and support IDs



## Prepare and review the report



Open **More > Report a problem**, use **Report a problem** in Help, or attach diagnostics from Ask FastDOM. Describe what happened and what you expected. The window freezes an incident snapshot: build, features, connection/quote context, and up to 1,000 redacted diagnostic events from the last 30 minutes. Events are memory-only; restarting the app loses the prior timeline.



Review the report before sending. Account and order identifiers become session aliases. Raw log/config files, credentials and balances are excluded. Trade details are optional. You may attach a small PNG screenshot after cropping/redacting private information; it is previewed before upload. A reply email is optional and used for support only. Check the consent box, then **Send report**. Nothing is uploaded merely by opening the window.



## Keep the support ID or save locally



Keep or copy the returned **FD- support ID** and include it when contacting support@decoglobal.us. Reports expire after 30 days. If uploading fails or reaches a limit, choose **Save local copy** or retry the same report. A retry does not create a duplicate. Local exports can contain the trade details and screenshot you selected; keep them private.



## Analyze the report in Ask FastDOM



**Analyze in Ask FastDOM** opens a separate chat with this report attached; press Send to request analysis. The selected AI provider receives the report text and at most the last 100 retained events, not the reply email or screenshot. Local AI still uses cloud processing. The assistant can explain observations, hypotheses and missing evidence. It cannot trade or change settings. A historical report, UI marker or accepted request does not establish a current broker fill or working order; verify broker state. Contact support for unresolved issues, using the support ID.
