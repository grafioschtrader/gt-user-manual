---
title: "Instrument defects"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 6
archetype: "default"
---
Data providers disappear, change their addresses or block automated requests. An instrument then stops receiving prices, dividends or splits without this being noticed at once. The **Instrument defects** tab collects such instruments in one place. You reach it by selecting **Watchlist - Correlation matrix / Defects** in the navigation tree and opening the **Instrument defects** tab there.

## Which defects GT shows
The table shows one row per instrument and, below it, every defect of the instrument. There are the following causes:
- **Connector removed**: GT removed a connector with an update that the instrument used. **Currency / old value** and **Old URL extension** show the former connector and its URL extension. With version 0.41.0 this concerns the removed onvista connector for historical prices.
- **Dividend connector missing**: The dividend calendar reports an ex-date for the security, but it has no dividend connector. You still receive the existing message about it as well.
- **Product link broken**: The issuer of a fund no longer finds the product under the entered **Product hyperlink**, see [Sector assignment of the security]({{% relref "/watchlistinstrument/sectorpanel#product-link-the-issuer-no-longer-knows" %}}).
- **Retry limit reached**: A connector failed so often that GT no longer requests it for this instrument. The **Retries** column shows the counter.
- **Connector not available**: The instrument refers to a connector that this installation does not offer, for example because it is switched off or needs an API key.
- **Prices out of date**: The history connector reports no error but has not delivered a new price for more than 30 days. The administrator changes this period with the global setting `gt.defect.stale.days`; the value 0 switches the cause off. For non-investable indices three times this period applies, because some of them have a value only once a month.

GT records the first three causes as soon as an update or a background job detects them. It determines **Retry limit reached**, **Connector not available** and **Prices out of date** from the current state of the instrument each time the tab opens. Each instrument and field shows only one defect. For price data, **Last successful** shows until when the field still worked: for the history connector the date of the newest price a connector loaded, for the intraday connector the day of the last update. Filled, calculated or manually entered prices do not count.

You see all defective public instruments and the private securities of your own tenant. Instruments registered as an [Instrument without price data]({{% relref "/basedata/bankruptsecurity" %}}) and securities whose trading ended before today do not appear.

The table is wider than most windows and can be scrolled horizontally. The **View** menu opens the dialog **Turn on/off columns**. In it you show or hide every column except **Instrument / field**, and with **Columns fixed on the left** you set whether up to four of the leading columns stay in place while scrolling, see [Fixed header row and fixed columns]({{% relref "/intro/userinterface/user_setting_ui_controls" %}}#fixed-header-row-and-fixed-columns).

## Fixing a defect
Select the instrument or one of its defects and choose **Edit** in the context menu. The usual edit dialog of the security or currency pair opens. Replace the connector there, correct the URL extension or the product hyperlink, and save. GT resets the retry counter of the changed field. The table then shows a tick under **Resolved**, and the fixed defect disappears with the next **Refresh**.

Whether and up to when prices exist is shown by **EOD as table** and **EOD as line chart** in the lower area, as in the watchlist. To find a replacement, open **Stock exchange hyperlink**, **Product hyperlink**, **Intraday data hyperlink** or **Historical data hyperlink** from the context menu of the selected instrument. The two data hyperlinks show how the configured connector requests the prices at the data provider, as in the watchlist. An entry without a link is greyed out.

Depending on your rights, you cannot change an instrument created by someone else directly. The dialog then sends a change request to its creator, and GT reports "Change request sent to the creator of the instrument". The defect remains until the creator accepts the request.

You can remove a recorded defect with **Dismiss defect** without changing the instrument, provided you may edit the instrument. This makes sense when a security needs no dividend connector. The three determined causes cannot be dismissed, because they would appear again with the next opening.

## Deleting an unused security
Often a repair is not worth it, because nobody uses the security any more. It only remains in a few watchlists, sometimes in those of other tenants, and therefore cannot be deleted in any single watchlist. You can remove such a security here with **Delete Instrument...** from the context menu. The entry appears only when you may edit the security and nothing but watchlists refers to it: no transactions, security transfers or standing orders, no ISIN change, spin-off or merger, no algorithmic trading and no correlation matrix, no derived instrument, no risk-free rate, no benchmark of a portfolio, tenant or indicator column, no sector data of another security and no tax data. Currency pairs cannot be deleted here.

After the usual delete confirmation GT asks a second time when the security is contained in watchlists. The message states the number of these watchlists and how many of them belong to other tenants, for example "The instrument is contained in 3 watchlist(s), 1 of them of other tenants. Deleting removes it from all these watchlists. Continue?". Only after this confirmation does GT remove the security from all watchlists, including those of other tenants, and delete it together with its prices, dividends and splits. The row disappears from the table. If someone has used the security in the meantime, GT refuses the deletion.

## Trading venues with recent prices
Prices are often missing because a security is no longer traded at its stock exchange, but still is at another one. To find out, expand a defect of the history connector or the intraday connector. GT then asks Consorsbank and onvista at which trading venues the security has prices in its currency. This works for every public security with a valid ISIN, even without GTNet and without AI. The two providers receive only the ISIN.

| Column | Meaning |
|---|---|
| **Trading venue** | Name of the trading venue at Consorsbank or onvista |
| **Stock exchange in GT** | The matching stock exchange in GT. The field is empty when GT cannot assign one. |
| **Current** | Tick at the stock exchange entered for the security |
| **Still quoted** | Tick when the last price is at most 30 days old |
| **Last price on**, **Price** | Day and amount of the last price |
| **Units in 4 weeks** | Units traded in the last four weeks, if the provider states them |

An example is the Osram share (DE000LED4000): in Stuttgart the last price dates from 30 June 2021, while Hamburg still has prices.

Select a trading venue and choose **Apply** in the context menu. GT tries the connectors for this venue and opens the edit dialog of the security with the stock exchange, the connectors and the URL extensions. This can take a few seconds. If no connector delivers recent historical prices, GT reports this and you choose the connector in the dialog yourself. Only saving changes the security. GT then loads the historical prices from the new stock exchange.

The entry is greyed out for the current stock exchange, for a venue without recent prices and for one without a **Stock exchange in GT**.

## Correction suggestions from GTNet
If your installation is part of [GTNet]({{% relref "/admindata/gtnet" %}}) and at least one other instance offers **Security Metadata**, a defect of a public security can be expanded. The security needs a currency and an ISIN or a ticker symbol. On the first expansion GT asks the other instances which connector and URL extension they use to load the same security, or which product hyperlink they use. The answer serves all defects of this security, so a second defect triggers no further request.

```mermaid
graph TD
    A["Expand a defect"] --> B["Ask other GTNet instances for the security"]
    B --> C{"Same currency and same ISIN?"}
    C -- no --> X["Discard the hit"]
    C -- yes --> D{"Connector switched on here and allowed for the security?"}
    D -- no --> X
    D -- yes --> E{"Different from the defective value and not at the retry limit there?"}
    E -- no --> X
    E -- yes --> F["Show as a suggestion with its source"]
```

The table in the expanded row shows under **Kind of correction** whether a suggestion concerns a **Connector**, a **Product hyperlink**, a **Security Action** or an earlier **Active until date**. Next to it are the **Source**, i.e. the instances using the suggestion, and the **Connector** and **URL extension** or the **Product hyperlink**. If several instances use the same value, it appears only once with all sources. If nothing usable is found, it reads "No correction found".

Select a suggestion and choose **Apply** in the context menu. GT opens the edit dialog of the security with the suggested value. Check it and save as usual. Only saving changes the security, with the same checks and rights as an entry by hand.

### Security action or earlier end
Some defects cannot be fixed with any other connector, because the issuer replaced the security: its ISIN changed, the fund merged into another one, a part was spun off, or the company was taken over. If another instance recorded an [ISIN change]({{% relref "/basedata/securityaction/securityisinrename" %}}), a spin-off or a [cash-and-stock merger]({{% relref "/basedata/securityaction/merger" %}}) for it, this appears as a suggestion of the kind **Security Action**. The **Description** column names the kind of action, the old and the new ISIN or, for a spin-off, the delivered securities, and a ratio other than 1:1. For a merger it names the successor with its ratio, the cash per old share in the currency of the old share, or both, for example "Cash-and-stock merger: US83088V1026 → US79466L3024 USD (1250:97) + 26.79 USD". **Date** shows the action date. GT does not suggest an action that is already recorded in your installation. Because a security has at most one merger, GT no longer suggests a merger once your installation has recorded one for the security, even if the date differs. Another instance passes an action on only if none of the securities involved is private.

If no instance recorded a security action but one has already ended the security earlier, GT suggests this earlier **Active until date**. It does so only when the date lies before today and before your own **Active until date**.

Both kinds concern the security as a whole and therefore appear when any of its defects is expanded, together with the suggestions for the field of that defect.

| Kind of correction | Menu entry | Who | Effect |
|---|---|---|---|
| **Security Action** | **Adopt security action** | an administrator only | Opens the dialog **Create ISIN change**, **Record spin-off** or **Create merger**, filled with your security, the action date, the ratio and the new ISIN or the delivered securities. For a merger, the successor currency, **Cash per old unit** and **Price of cash settlement** are filled in as well. The **German tax treatment of the merger** does not travel, because every installation decides it itself: it is set to **Undetermined** with a successor and stays empty for a takeover in cash only. The **Comment** reads "GTNet:" with the sources. Comments of other instances are not transmitted. |
| **Active until date** | **Apply** | whoever may edit the security | Opens the edit dialog of the security with the suggested **Active until date**. Without this right, a change proposal to the creator is sent, as with the other suggestions. |

Other users see a suggestion of the kind **Security Action** but cannot adopt it, because only an administrator records security actions. In that case report it to your administrator. In both cases only saving changes anything, with the same checks as an entry by hand. GT then reads the defects of the security again and asks GTNet anew, so an adopted action is no longer suggested. If the security thereby ends before today, it disappears from the table on the next **Refresh**.

Private securities never leave your installation: GT asks no other instance about them.

## End of a replaced security
If your installation has recorded an ISIN change or a merger for a public security, no other connector is of any use to it. An administrator can therefore expand one of its defects even without GTNet and gets, as the only suggestion, a matching **Active until date** with the **Source** "This installation". The suggested date is the day of the security action or, if later, the day of the last delivered price or of the last transaction. GT suggests only a date before today. **Apply** opens the edit dialog, and only saving ends the security.

The suggestion appears only when no tenant holds the security any more and none still receives it because it has not applied an earlier security action of the same chain. As long as someone needs it, GT also suppresses an earlier end suggested by another instance.

## Research cause with AI
If it remains open why a security has no prices any more, an administrator can let a language model search the web for the reason. Possible reasons are a delisting, a liquidated fund, a bond redeemed early, an insolvency or suspended trading. The search costs money and passes details on to third parties. GT therefore never starts it by itself.

Select the security and choose **Research cause with AI...** in the context menu. The entry appears only for a public security with a valid ISIN whose defect concerns a connector. It is missing when a successor is already recorded or an open hint to a security action exists; [Research with AI]({{% relref "/basedata/securityaction/hints#research-with-ai" %}}) serves that case. Before the start GT shows the most the run can cost, who pays for it and which details leave the installation. If a key is missing, GT states the reason instead. The required keys, the maximum numbers and the transmitted details are the same as for **Research with AI**, and both share the web searches per day. In addition the language model receives the [trading venues with the day of their last price](#trading-venues-with-recent-prices). It can thus search for the reason why trading ended at one of them. GT does not show a delisting as the end of the security if the security still has prices at another venue after that date.

The research runs in the background and takes a few minutes, see [task 61]({{% relref "/admindata/taskdatachangemonitor/taskdescription#JOB61" %}}). The column **AI research**, which only an administrator sees, shows its progress and then the result. It refreshes itself.

```mermaid
graph TD
    A["Research cause with AI"] --> B{"What do the sources prove?"}
    B -- "Successor or spin-off" --> C["Hint to a security action"]
    B -- "End of the security" --> D{"Does a tenant still need it?"}
    D -- no --> E["Take over end"]
    D -- yes --> F["Enter as instrument without price data"]
    B -- "Insolvency or trading suspended" --> F
    B -- "Trading line removed" --> G["Edit security"]
    B -- "Still traded" --> H["Replace the connector"]
    B -- nothing --> I["Unclear"]
```

Before the first web search GT looks at the website that the **Product hyperlink** of the security leads to, even if the product page itself no longer exists. Many issuers still publish their notices of mergers and liquidations there after years. An entered **Product hyperlink** therefore improves the result, even if it is outdated. If the first search explains nothing, GT searches a second time with the name alone. The maximum numbers shown apply to both searches together.

### Checking the result
Expand a defect of the security. GT names each event with its date and the kind of date, and the sources with publisher, title and link. Below them are the passages on **Security**, **Date** and **Event**, which GT has copied from the page itself. GT leaves out an event that no source proves and states only the number. If the source names the security only by ticker or name, GT points this out; then check especially whether this security is meant. The name may differ slightly, for example when a fund has changed its provider and the provider's name in front is missing. For a removed trading line GT shows the exchange according to the source next to the one of the security.

**Pages read** lists all addresses GT has read. If a later research settled nothing, the earlier result remains and GT mentions the later one below it. **Discard research** removes the result; the defects stay.

### Taking over an event
Depending on the event GT offers a button that opens the matching dialog filled in. Only your saving changes anything.

| Button | When | Effect |
|---|---|---|
| **Take over end ...** | The security is delisted, liquidated or redeemed, and no tenant needs it any more. | Opens the edit dialog with the **Active until date**. If there are prices or transactions after the event, the end lies correspondingly later. |
| **Enter as instrument without price data** | A tenant still holds the security, or it is insolvent or suspended from trading. | Opens the dialog [Instrument without price data]({{% relref "/basedata/bankruptsecurity" %}}) with the security, the dates and a comment made of the event and the source. **No trading since** stays empty for an insolvency, because it does not end the trading. |
| **Edit security** | Only a trading line was removed. | Opens the edit dialog so that you can change the exchange or the connector. |

There is no button for a date in the future or an approximate date, except for a removed trading line. It is also missing for an event after which, according to a source, the security is still traded, unless the event is an insolvency.

If a source proves a successor or a spin-off, GT creates a hint under [Open hints]({{% relref "/basedata/securityaction/hints" %}}), there with the origin **AI research of a defect**. You record the security action as with any other hint.

Notices of mergers often state the successor only by its name. The hint then shows this name in place of the ISIN and reports that a value is missing. The ratio is often missing too, because it is calculated only on the day of the merger. Add both from another source before recording, for example from the statement of your bank.

## Limitations
- An instrument for which no connector has ever delivered a price does not count as out of date.
- A rarely traded security can appear temporarily with **Prices out of date**. The defect disappears with the next price. Enter a security that no longer receives prices as an **Instrument without price data**. For a currency pair only another connector helps.
- After a change of the connector, **Prices out of date** stays visible until new prices are loaded.
- **Last successful** can also be a price that came through GTNet.
- GT recognises outdated intraday prices only by the retry limit.
- Consorsbank and onvista mainly know securities that are traded in Germany. If a trading venue is missing from the list, the security may still be traded there.
- GT cannot assign some trading venues, such as Tradegate or gettex, to a stock exchange of its own. They appear in the list but cannot be applied.
- The research with AI finds only what is public, readable without signing in and available as a web page, text or PDF. It does not read pages that load their content only in the browser.
- On the website of the issuer GT reads only a few pages. Websites that list their documents only in the browser, such as those of large ETF providers, yield nothing.
- A proved event shows what the source says, not whether it is true. GT does not recognise a negation such as "will not be delisted" or a shifted row in a PDF table. Therefore read the quotation and the page.
- GT does not close any position. Every tenant records liquidation proceeds or a redemption itself. If you entered a security as an **Instrument without price data** because someone held it, end it by hand once the position is closed.
- A security that someone still holds can also be ended by hand. GT then reports it to the tenants concerned.
- After a suspension, a simulation trades the security again only once the entry under **Instrument without price data** is deleted.
- Connectors removed before version 0.41.0, such as ariva or stock-world, create no defect.
- A **Retry limit reached** defect appears only when the counter reaches the limit. For historical prices this can take several days, depending on `gt.history.retry`.
- A security whose prices now come through GTNet stays visible with **Retry limit reached** until someone replaces or clears the connector.
- A **Product link broken** appears only after two unsuccessful requests to the issuer, made at the interval of the regular update of the sector data.
- Currency pairs get no suggestions from GTNet, because the GTNet security lookup only knows securities. Their recorded defects are also not part of the personal data export.
- GT asks GTNet only when a defect is expanded. The table therefore does not show in advance for which securities another instance recorded a security action. An administrator finds this in the work list [Open hints]({{% relref "/basedata/securityaction/hints" %}}). Without GTNet the administrator records the security action by hand.
- A chain of ISIN changes is offered one step at a time: after adopting the first, the successor may show the next.
- Another instance running a version before 0.41.0 delivers no security actions. It also delivers the URL extension of historical prices for intraday, dividend and split of the same connector. Such a suggestion is rejected by the connector check when saving.
