---
title: "Signal-controlled positioning"
date: 2026-12-05T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
**Signal-controlled positioning** switches every controlled security between the lower and the upper limit of its allocation range during a [historical replay](../../historicalrun/). For example, a security may be fully invested above its 200-day moving average and fully sold below it. Uninvested amounts remain cash; other securities retain their original targets. In [portfolio monitoring](#in-portfolio-monitoring) it recommends the corresponding purchases and sales and reports every change of its state; GT never places orders with a broker.

## Assignment and signal binding
Attach the strategy to the portfolio based strategy, an asset class or a security. It controls the security leaves below that node that belong to the run's allocation, independently of its watchlist.
**Own price series** evaluates each controlled security separately. **Reference security** uses the security entered under **Reference security ID** for all controlled leaves. The reference must be visible to you and have an exchange calendar; cryptocurrencies use daily sessions. Currency pairs cannot serve as references. A reference need not be a hierarchy leaf and is neither purchased nor added to valuation merely because it supplies a signal. Attach separate strategies to asset classes when each should follow its own reference.

## Settings and templates
**Signal template** fills the signal check and the entry and exit expressions. It preserves the binding and reference. The field values are saved and remain editable; the template selection itself is not stored. Switch off **Active** to save an incomplete draft.

| Template | Entry | Exit |
|---|---|---|
| 200-day SMA | `PRICE > SMA(200)` | `PRICE < SMA(200)` |
| 10-month SMA | `PRICE > SMA(10, "M")` | `PRICE < SMA(10, "M")` |
| 200-day SMA, checked at month end | `PRICE > SMA(200)` | `PRICE < SMA(200)` |
| 200-day SMA with 2% band | `PRICE > SMA(200) * 1.02` | `PRICE < SMA(200) * 0.98` |
| 50/200-day SMA crossing | `SMA(50) > SMA(200)` | `SMA(50) < SMA(200)` |
| 200-day EMA | `PRICE > EMA(200)` | `PRICE < EMA(200)` |
| 12-month absolute momentum | `PRICE > CLOSE(12, "M")` | `PRICE < CLOSE(12, "M")` |
| 40-week SMA | `PRICE > SMA(40, "W")` | `PRICE < SMA(40, "W")` |
| 100-day breakout with volatility filter | `PRICE >= HIGHEST(100) AND VOLA(20) < 30` | `PRICE <= LOWEST(50)` |

Both expressions must return true or false and contain at most 500 characters each. Available inputs are `PRICE`, `PREVCLOSE`, `OPEN`, `HIGH`, `LOW`, `VOLUME` and the functions `SMA`, `EMA`, `RSI`, `HIGHEST`, `LOWEST`, `ZSCORE`, `MAXDD`, `ATR`, `CLOSE`, `VOLA`; an optional second argument counts weeks or months instead of trading days (see below). Fundamental, benchmark and dividend functions are excluded. Missing inputs prevent a decision.

## Lower and upper limit of the controlled security
How far the signal invests or reduces a security is not set in the strategy but on the security in the tree table, with **Lower limit (%)** and **Upper limit (%)** of its [allocation range](../../algo/#allocation-ranges). In the invested state the signal brings the security to its upper limit, in the reduced state to its lower limit. Without limits of your own the derived range from 0% to the **Weighting** applies: invested, the security holds its whole weighting; reduced, it is sold completely. Like the weighting, both limits refer to the target amount of the asset class.

| Weighting | Lower limit | Upper limit | Invested | Reduced |
|---|---|---|---|---|
| 10% | empty | empty | 10% | 0% |
| 10% | 5% | empty | 10% | 5% |
| 10% | 2% | 8% | 8% | 2% |

The weighting is the top of the range: a signal can hold back strategic exposure but never add to it. The [readiness](../../algo/#readiness-of-the-strategy) therefore requires lower limit ≤ upper limit ≤ weighting and prevents use as long as a limit of your own lies above it. When lower and upper limit are equal, the signal does not change the position. GT reports this with «Lower and upper limit of … are equal, so its exposure signal does not change the position» but prevents nothing.
The limits apply to every security the signal controls, also when the strategy sits on the asset class or on the portfolio based strategy. For the [Portfolio Rebalancing](../rebalancing/) they are no tolerance band: it measures a controlled security against the amount its state assigns to it. If a strategy previously stored an invested or reduced share, the update converted it into limits of the controlled securities: an invested share of 90% with a weighting of 50%, for example, became an upper limit of 45%.

## Signal check and state
**Signal check** sets the sessions on which GT decides. **Daily close** decides on every session. **Last weekly session** and **Last monthly session** use the final exchange session of each completed calendar period, accounting for weekends and holidays. A missing final-session quote is logged and the period skipped. A run ending before that session does not evaluate the unfinished period. Periods completed before the first run day provide warm-up only and never trigger retrospective orders.
The signal check does not change what an indicator counts. A period counts trading days unless a second argument names weeks or months: `SMA(200)` averages 200 daily closes, `SMA(40, "W")` 40 weekly and `SMA(10, "M")` ten monthly closes; `'M'` in single quotes works as well. Weeks run from Monday to Sunday and months are calendar months; the close of a period is its last close. `SMA(10, "M")` checked on the last monthly session therefore averages ten month-end closes including the latest, whereas `PRICE > SMA(200)` with **Last monthly session** compares the month-end close with the 200-day average and decides only once a month. If a weekly or monthly indicator is checked daily, the running period counts with its latest close. SMA requires one additional earlier observation. Warm-up may precede the opening date. GT keeps 2600 daily closes per instrument and, as for a market trading every day, reckons seven of them per week and 31 per month. At most 1000 daily, 371 weekly and 83 monthly observations are therefore possible: `SMA(82, "M")` is valid, `SMA(83, "M")` is not. Automatically filled non-trading days and connector-filled price gaps are excluded from signal observations.
Each run starts with an undetermined state. Entry alone sets it to invested, exit alone to reduced. If neither expression is true the state stays unchanged. If both are true it also stays unchanged, and the beginning of this ambiguous situation is logged. No earlier crossing is required to enter from a cash opening.

## Targets, execution and rebalancing
The target combines current equity with the portfolio and class weights and the security's limit that belongs to the state. Switching to invested buys a deficit only; switching to reduced sells an excess only. Sales include copied opening holdings across multiple custody accounts.
Orders execute at the next eligible close after the decision. Ordinary simulation rules apply to costs, taxes, exchange rates and affordability. When free cash cannot cover all purchases, their amounts are reduced proportionally. Outstanding target amounts are retried on up to five subsequent run days. An opposite signal discards that series' remaining orders; already booked fills remain. The log reports incomplete targets and any state never determined by the end of the run.
An optional [Portfolio Rebalancing](../rebalancing/) strategy corrects subsequent drift against the targets of the current state. Without it, signal orders occur only when the state changes. A leaf with an undetermined state, a change today, a future fill or an outstanding order is frozen for initial purchase and rebalancing. Initial construction waits for an invested state on controlled leaves. Uncontrolled siblings are purchased normally. While the state is unchanged, the amount between limit and weighting remains cash.

## In portfolio monitoring
When the strategy belongs to the portfolio based strategy that is assigned to [portfolio monitoring](../../algo/#portfolio-monitoring) and carries an active [portfolio rebalance](../rebalancing/), GT evaluates it once a day at the closing prices of the last completed day. The state is decided by the same expressions as in the simulation, at the newest observation that the **Signal check** allows up to that day: with **Daily close** the last session with a closing price, otherwise the last session of the newest completed week or month. If the server was not running for a few days, GT thus catches up with the newest observation instead of waiting for the next one. A closing price that arrives after the daily evaluation is still evaluated on the same day.

GT books nothing. When a controlled security is not at the limit of its state, the rebalancing recommendation contains a purchase or sale of that security for the whole difference to this limit, with the rationale "Signal switched to invested" or "Signal switched to reduced". This recommendation waits for no checkpoint of the rebalancing. It stands again after every evaluation until you have recorded the trade as an ordinary transaction and the security has reached its limit; the report [Asset Classes with Cash](../../../reportportfolio/securitycashaccountreport/) shows it at any time. A security at its limit takes part in the rebalancing of its asset class with the amount of its state, as in the simulation. As long as its state is undetermined, it is "Held unchanged by the exposure signal".

When the state changes, you receive a single message **Exposure signal** in your inbox. It names the new state, the observed security, its closing price and the day of the observation. The first determination of a state, for instance after the assignment to portfolio monitoring or after a change of the strategy, is reported only when it leads to a purchase or sale; otherwise GT records the state silently. If you change only the lower or upper limit of a security, the state is kept and only the amount of the recommendation changes. The checkbox **Alerts enabled** on the row of the strategy in the tree table switches the messages off. State and recommendations are still determined, and after switching the messages on again GT does not report the existing state as a change.

A draft with **Active** switched off is not evaluated. If an active strategy is invalid, or if it controls a security together with a second exposure signal or a Mean Reversion Dip, the portfolio based strategy is not [ready for use](../../algo/#readiness-of-the-strategy), and portfolio monitoring skips its daily evaluation including the rebalancing.

## Reserve for fees and costs
How much money the strategy invests results from three values multiplied together: the **Weighting** of the portfolio based strategy on the top level of the tree table, the weighting of the asset class, and the **Upper limit (%)** of the security, which equals its weighting unless you enter one. The weightings of the asset classes always add up to 100%; they merely divide the amount the top level releases. Whatever the top level does not release stays cash. An example with two asset classes, each controlled by its own signal and both invested:

| Node | Weighting | Share of equity |
|---|---|---|
| Portfolio based strategy | 98% | 98% |
| First asset class | 60% | 58.8% |
| Second asset class | 40% | 39.2% |

Whatever the top level does not release stays as a permanent reserve. Purchases of the signal invest at most up to the upper limit of the portfolio based strategy, without an upper limit of your own up to its **Weighting**, and never more than the cash available. Topping up a position that has fallen below its target amount and reinvesting dividends do not eat into this reserve either.

With 100% on the top level, on the other hand, there is no reserve. The strategy invests practically the entire equity on entry, across all cash accounts of the environment: if the cash in the security's currency does not suffice, the simulation converts balances in other currencies. A Swiss franc cushion you set aside for the [custody fees](../../historicalrun/fees/) is invested along with it. If the money for a custody fee is then missing, the simulation sells just enough from the largest position of the charged securities account to pay the fee. The history shows this sale as **Execution** with the reason «Partial sale to pay a custody fee the cash could not cover». Such a sale costs brokerage itself and deviates from the strategy; the tree table therefore points out a top level of 100% in red.

{{% callout style="tip" title="Tip" %}}
Set the **Weighting** of the portfolio based strategy to about 98% and leave the **Upper limit (%)** of the controlled securities empty. Around 2% of equity then stays cash, and this cushion is sized afresh with every signal. A strategy you create from a watchlist receives this value from the start. Do not lower the upper limit as well: 98% at the top and an upper limit of 98% with a weighting of 100% invest only about 96%. You change the top-level weighting directly in its cell of the tree table, in your own portfolio; inside a simulation environment the tree table is read only.
{{% /callout %}}

## False signals and costs
The daily 200-day SMA is the best known template, but also the most restless. When the price moves sideways around its average for a while, the state often changes several times a month. Every change costs brokerage, for a security in a foreign currency also the markup on the currency conversion, and frequently the position is sold lower and bought back higher. In an example run with an ETF on the S&P 500 from 2004 to 2026 and about USD 100,000 starting capital, this template triggered 154 purchases and sales; the transaction costs alone added up to about USD 30,000. The [Historical replay](../../historicalrun/) shows every change with its reason.
The other templates reduce the number of changes in different ways:

| Template | Behaviour in practice |
|---|---|
| 10-month SMA | Decides only on the last monthly session and therefore typically changes only a few times a year. A good starting point when false signals are a nuisance. |
| 200-day SMA, checked at month end | Uses the familiar 200-day average but decides only once a month; a brief dip below the average in the middle of the month triggers nothing. |
| 40-week SMA | Decides on the last weekly session and so lies between the daily and the monthly variant. |
| 200-day SMA with 2% band | The gap between entry and exit absorbs the small fluctuations around the average that cause most changes of the daily SMA. |
| 12-month absolute momentum | Compares once a month with the price a year earlier and changes very rarely. |
| 50/200-day SMA crossing | Produces few signals but reacts late to a change of trend. |
| 100-day breakout with volatility filter | Buys only on a new high in a calm market phase and sells only on a 50-day low. |

To reduce a position only partly instead of selling it completely, give the security a **Lower limit (%)**: with a weighting of 40% and a lower limit of 20%, half stays invested in the reduced state. A false signal then moves only half the amount; in exchange the position stays half invested in a downturn as well.

The expressions can also be combined, for example a band checked monthly: entry `PRICE > SMA(10, "M") * 1.02`, exit `PRICE < SMA(10, "M") * 0.98` with **Last monthly session**.

{{% callout style="warning" title="No investment advice" %}}
These notes describe how the templates behave and are no investment advice. Which template would have done better with your securities in the past is shown only by comparing them in your own simulations, and even that says nothing about the future.
{{% /callout %}}

## Limits and comparisons
Overlapping active exposure signals and overlap with an active Mean Reversion Dip on the same security are refused. A controlled security cannot belong to two asset classes. Security standing orders in the environment must not trade the same securities; cash standing orders remain allowed. Alerts on those instruments remain allowed but do not trade in the replay. A leaf with zero weight can only be sold.
There are two ways to compare. The cleanest is a separate portfolio based strategy with its own simulation environment for each scenario. You can also use a single strategy and create one environment per template, all with the same opening date and the same amounts. Keep in mind that an environment keeps only the result of its latest replay, whereas the strategy applies to all of its environments. Choose the template, start the replay of the matching environment and change the template only once that replay is visibly running. Every replay records the strategy valid at its start; the tab **Replay settings** shows which template it was calculated with. The same hierarchy without the signal serves as a buy-and-hold comparison. This strategy provides no short positions, leveraged products, cash replacement instrument or parameter optimization, and does not promise to reproduce published studies.
