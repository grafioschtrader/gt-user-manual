---
title: "Instrument defects"
date: 2026-12-29T12:00:00+01:00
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
- **Connector missing**: An active instrument has no connector for its historical or its intraday prices, or a security has a **Distribution Frequency** but no dividend connector. It therefore receives no such prices or dividends. Instruments that need no connector are not reported: derived instruments, securities at a trading venue without market prices, for risk-free rates the intraday prices, and for bonds and CFDs the dividends.
- **Connector not available**: The instrument refers to a connector that this installation does not offer, for example because it is switched off or needs an API key.
- **Prices out of date**: The history connector reports no error but has not delivered a new price for more than 30 days. The administrator changes this period with the global setting `gt.defect.stale.days`; the value 0 switches the cause off. For non-investable indices three times this period applies, because some of them have a value only once a month.

GT records the first three causes as soon as an update or a background job detects them. It determines **Retry limit reached**, **Connector missing**, **Connector not available** and **Prices out of date** from the current state of the instrument each time the tab opens. Each instrument and field shows only one defect. For price data, **Last successful** shows until when the field still worked: for the history connector the date of the newest price a connector loaded, for the intraday connector the day of the last update. Filled, calculated or manually entered prices do not count.

You see all defective public instruments and the private securities of your own tenant. Instruments registered as an [Instrument without price data]({{% relref "/basedata/bankruptsecurity" %}}) and securities whose trading ended before today do not appear.

The table is wider than most windows and can be scrolled horizontally. The **View** menu opens the dialog **Turn on/off columns**. In it you show or hide every column except **Instrument / field**, and with **Columns fixed on the left** you set whether up to four of the leading columns stay in place while scrolling, see [Fixed header row and fixed columns]({{% relref "/intro/userinterface/user_setting_ui_controls" %}}#fixed-header-row-and-fixed-columns).

### The Solution column
For each security, **Solution** says what the last search and the weekly check of the security actions have found. If there are several solutions, it shows the one that comes first in this table:

| Solution | What you do |
|---|---|
| **Record … of …** | The security lacks a security action whose details are complete. Record it in the work list [Open hints]({{% relref "/basedata/securityaction/hints" %}}). |
| **End on …** | The security is no longer traded. Save its end with **Correct defects**. |
| **Stock exchange … with a new connector** | There are still prices at another stock exchange. Save it with **Correct defects**. |
| **New connector found** | Save it with **Correct defects**. |
| **Mark as without price data** | No source delivers prices any more. Save the mark with **Correct defects**. |
| **Check hint** | There is a hint to a security action, but its details are missing or have to be checked. |

Only an administrator sees security actions, hints, ends, stock exchanges and marks, because they concern all tenants. An empty column means that no search has been made yet or that nothing was found.

## Fixing a defect
Select the instrument or one of its defects and choose **Edit** in the context menu. The usual edit dialog of the security or currency pair opens. Replace the connector there, correct the URL extension or the product hyperlink, and save. GT resets the retry counter of the changed field. The table then shows a tick under **Resolved**, and the fixed defect disappears with the next **Refresh**.

Whether and up to when prices exist is shown by **EOD as table** and **EOD as line chart** in the lower area, as in the watchlist. To find a replacement, open **Stock exchange hyperlink**, **Product hyperlink**, **Intraday data hyperlink** or **Historical data hyperlink** from the context menu of the selected instrument. The two data hyperlinks show how the configured connector requests the prices at the data provider, as in the watchlist. An entry without a link is greyed out.

Depending on your rights, you cannot change an instrument created by someone else directly. The dialog then sends a change request to its creator, and GT reports "Change request sent to the creator of the instrument". The defect remains until the creator accepts the request.

You can remove a recorded defect with **Dismiss defect** without changing the instrument, provided you may edit the instrument. If a security needs no dividend connector because it distributes nothing, also set its **Distribution Frequency** to **None**; otherwise **Connector missing** appears afterwards. The four determined causes cannot be dismissed, because they would appear again with the next opening.

## Correcting many defects at once
If many instruments are defective, you do not have to edit each one. Choose **Correct defects...** in the context menu. The dialog shows one row per defective history connector, intraday connector and dividend connector. An administrator also sees rows that concern the whole security: its [end](#ending-securities-that-are-no-longer-traded), [another stock exchange](#changing-stock-exchange-and-connector-together) or the mark [without price data](#marking-as-an-instrument-without-price-data). The dialog covers all currency pairs and all public securities with a valid ISIN. Private securities and split connectors are still corrected one by one.

A search is needed first. An administrator starts it with **Search corrections**; other users do not see the button but can use the results. The search runs in the background, see [task 63]({{% relref "/admindata/taskdatachangemonitor/taskdescription/pricedata#JOB63" %}}), and takes several seconds per instrument. You can close the dialog in the meantime. If it stays open, the results appear as they are found. After 30 days a result counts as outdated and the row shows **Not searched yet** again.

The search requests prices or dividends from every connector in question and compares them with those already stored in GT. If another GTNet instance offers **Security Metadata**, GT asks it at the start of the search for the state of all defective securities: stock exchange, connectors, distribution frequency, end and the mark without price data. GT tests its connectors in the same way as your own. **Used by** then names these instances. You benefit in this way when somebody else has already repaired the same security.

A currency pair has no ISIN, no stock exchange, no dividends and no end. GT tests only connectors that work without a special address. finanzen.ch, finanzen.net and comdirect need the name of a page for a currency pair and are therefore missing from the selection.

```mermaid
graph TD
    A["Connector delivers prices or dividends"] --> B{"Data recent and matching the stored ones?"}
    B -- no --> X["Not offered"]
    B -- yes --> C{"Data confirmed?"}
    C -- no --> D["Offered but not preselected"]
    C -- yes --> E["The most suitable one is preselected"]
```

If a connector has only reached the retry limit, the search tests it again as well. If it delivers again, it is offered like the others. When you save it, GT resets the retry counter and requests the connector again; the stored prices stay unchanged.

The most suitable connector is at the top of the selection. For historical prices the following counts, in this order: whether it continues the stored prices without a gap, whether only a few trading days are missing in the past year, whether it also delivers opening, high and low prices, whether its prices match the stored ones exactly, and how well it works for other securities of this stock exchange. The oldest date decides only when GT has hardly any prices, because the stored prices are kept when the connector changes.

For dividends GT compares the ex-dates and the amounts of the last years. What counts first is which connector knows the latest dividend and misses the fewest, then how well it works for other securities of this stock exchange. It is preselected only if the stored dividends or a second connector confirm its data.

| Column | Meaning |
|---|---|
| **Save** | Tick at the rows that will be saved |
| **Defective field** | The defective connector, **Active until date** for an end, **Stock exchange and connector** or **Without price data** |
| **Correction** | Selection of the possible corrections; an empty entry leaves the row unchanged |
| **Assessment** | **Matches**: the prices or dividends agree with those in GT or, without stored data, with those of another connector. **Cannot be compared**: there was nothing to compare with. **Out of date**, **Deviates**, **No connector found** and **No current dividend** say why there is nothing to choose. **Stored prices presumably in** names another currency, see below. |
| **Reason for failure** | Why the row could not be saved the last time, for example because the data provider refuses the connection |
| **Price / dividend** | Last price or last dividend of this connector; a dividend is in its own currency |
| **Last price / ex-date** | Day of the last price or last ex-date |
| **Missing days** | Trading days of the past year without a price of this connector |
| **Number of dividends** | Dividends since 1 January five years ago |
| **Deviation %** | Typical deviation from the prices or dividends in GT; for the intraday connector from the latest closing price |
| **Change request** | Tick when you may not change the instrument yourself. Saving then sends a change request to its creator. |

Check the ticked rows, choose another connector where needed and click **Save selected**. GT saves one instrument after the other, with the same checks and rights as in the edit dialog. If one fails, the others are saved all the same. The row of the failed one stays in the dialog, and **Reason for failure** says what prevented GT from saving it. Choose another connector in that case. If the security has changed since the search, the correction is no longer offered; read the corrections again or search once more. After saving, GT loads the historical prices or the dividends with the new connector.

Sometimes the stored prices are wrong and not the connector. A security in US dollars can, for example, hold prices from Frankfurt in euros. **Stored prices presumably in EUR** appears when at least two connectors agree and only GT differs from them by an exchange rate. Such a connector can be chosen. It is preselected only if another GTNet instance uses it to load the security in the same currency at the same stock exchange. Otherwise check first whether the currency of the security is right. With the new connector GT then replaces all prices. The old ones stay in the [archive of historical price data]({{% relref "/watchlistinstrument/externaldata/historyquote/pricedata/archive" %}}) but are not mixed with the new ones. GT recognises the other currency only if it knows its exchange rates and these fluctuate. A currency pegged to that of the security is not recognised.

If a row shows **Deviates**, the stored data are sometimes the wrong ones as well, for example because dividends have not been adjusted after a split yet. In that case check the data of the security and edit it individually.

**No current dividend** means that no connector delivers a dividend of the last 15 months. The security may no longer distribute anything. In that case set the **Distribution Frequency** in the edit dialog to **None**, and the defect disappears.

If another GTNet instance keeps the security with a different frequency, you can choose that one in the row of the dividend connector as well, for example **Distribution frequency: None**. GT offers this value only if no distribution of the last two years is known. It is preselected if, in addition, all instances agree and all sources that were asked have answered. You can choose any other frequency on its own or together with a dividend connector; without a connector the defect remains.

### Ending securities that are no longer traded
Some securities need no new connector, because they are no longer traded. The dialog then offers their end to an administrator. This happens when a security action recorded in your installation has replaced the security, or when another GTNet instance has already ended it. No end appears while someone still holds the security or while a security action with known details is still missing.

The statement of another instance is not enough as proof. GT compares it with your own prices and transactions, with the last prices of the other instances and with the connectors that still deliver prices:

| Assessment | Meaning | Preselected |
|---|---|---|
| **Replaced by a security action** | A security action recorded here has replaced the security. | yes |
| **No later price known** | Nothing contradicts the end. | yes |
| **Later prices exist** | Prices or transactions are more than 7 days after the stated end. | no |
| **Different ends stated** | The instances state different days. | no |
| **Check the hint to a security action first** | The security may have a successor. | no |

If you choose the end, the connectors of the same security need no correction any more. Their rows then show **Not needed because of another correction**. When saving, GT checks again whether someone holds the security and whether there are later prices or transactions.

### Changing stock exchange and connector together
Sometimes the connector is not at fault. The security is no longer traded at the stock exchange entered, and no connector can deliver prices for it. If another GTNet instance keeps the security at a different stock exchange and a connector delivers prices there, GT offers both together to an administrator. The row **Stock exchange and connector** appears only for a defective history connector for which there is no usable replacement at the present stock exchange. The new stock exchange must already exist in GT.

| Assessment | Meaning | Preselected |
|---|---|---|
| **Prices match; …** | The prices of the new stock exchange fit the stored ones. | yes |
| **Other instances name different stock exchanges** | The security is kept at several places. | no |
| **Prices of this exchange are not confirmed** | There was nothing to compare with. | no |
| **A source did not answer; …** | The present stock exchange may still work after all. Search again later. | no |
| **Prices on … deviate by …%** | The stock exchange does not fit the stored prices and cannot be chosen. | no |

When saving, GT changes the stock exchange and the history connector in one step and loads the prices again. The previous prices stay in the [archive of historical price data]({{% relref "/watchlistinstrument/externaldata/historyquote/pricedata/archive" %}}) and fill days the new connector does not deliver. If the search also finds an intraday connector for the new stock exchange, GT sets it as well. Otherwise it removes the previous one, because that would deliver prices of the old stock exchange, and **Connector missing** appears as a defect of its own. GT does not change **Ticker/symbol** and **Stock exchange hyperlink**. Check both in the edit dialog afterwards.

### Marking as an instrument without price data
If no source delivers prices any more and no end is known either, only the mark as an [Instrument without price data]({{% relref "/basedata/bankruptsecurity" %}}) helps. GT then fills the prices with the last known value, and the reports stay complete. If another GTNet instance has marked the security in this way, the dialog offers an administrator the same mark with the reported day in the row **Without price data**, for example **No data since 2026-03-14**. This requires that your own search has found no recent prices either and that nobody names an end or a successor.

| Assessment | Meaning | Preselected |
|---|---|---|
| **No source delivers prices any more** | The last price of your installation is at most 7 days before the reported day, and all sources have answered. | yes |
| **There are later prices** | Your installation or another instance has a price after the reported day. | no |
| **The dates differ** | The instances name different days, or the prices of your installation end much earlier. | no |
| **A source did not answer; …** | There may still be prices. Search again later. | no |

If all instances also name the same day without trading, **…, no trading since …** is available as a further choice. GT never preselects it, because this date changes [historical simulations]({{% relref "/basedata/bankruptsecurity#effect-on-the-simulation" %}}). The note of another instance is not transmitted.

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

Select a trading venue and choose **Apply** in the context menu. GT opens the edit dialog of the security with this stock exchange and immediately starts the [lookup at the data providers]({{% relref "/watchlistinstrument/instrument/securityderived/security/securitylookup" %}}), like the **Search** button in the dialog. After a few seconds it shows which connectors deliver prices at this stock exchange and how far back they reach. Choose the connectors and **Apply**. GT leaves a connector you do not choose unchanged; it then still delivers the prices of the previous stock exchange. Only saving changes the security. If the stock exchange, the history connector or its URL extension changes, GT loads the historical prices again and keeps the previous ones in the archive.

Stock exchange and connector do not have to match. You can, for example, enter Hamburg as the stock exchange and obtain the prices from Xetra. To do so, enter the connector **Xetra** in the dialog with the URL extension `XETR:` and the ISIN, such as `XETR:DE0006969603`, or with `XFRA:` for Frankfurt. Without this prefix the connector requests the prices of the entered stock exchange. If your installation only permits connectors that support the stock exchange, GT refuses such a combination when saving.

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
If it remains open why a security has no prices any more, an administrator can let a language model search the web for the reason. Possible reasons are a delisting, a liquidated fund, a bond redeemed early, an insolvency or suspended trading. The search costs money and passes details on to third parties. GT therefore never starts it by itself. Where else GT asks a language model is shown under [AI and language models]({{% relref "/intro/settings/ai" %}}).

Select the security and choose **Research cause with AI...** in the context menu. Only an administrator sees this entry. If a research is not possible, the entry is disabled and gives the reason in parentheses:

| Reason | What you can do |
|---|---|
| **ISIN change or merger already recorded** | The cause is known, a search would bring nothing new. End the old security, see [End of a replaced security](#end-of-a-replaced-security). |
| **open hint to a security action** | Settle the hint first, if necessary with [Research with AI]({{% relref "/basedata/securityaction/hints#research-with-ai" %}}). A hint that rests only on a recorded reverse split does not block the research. |
| **only for public securities with a valid ISIN** | The cause cannot be researched for private securities, currency pairs and securities without a valid ISIN. |
| **no connector defective** | Only another field is affected, such as the **Product hyperlink**. Correct it in the edit dialog. |

The entry is also disabled while a research is waiting or running.

Before the start GT shows the most the run can cost, who pays for it and which details leave the installation. With **Do not show this message again** every further research in this browser starts without this question, until you delete the site data of GT. If a key is missing, GT states the reason instead. The required keys, the maximum numbers and the transmitted details are the same as for **Research with AI**, and both share the web searches per day. In addition the language model receives the [trading venues with the day of their last price](#trading-venues-with-recent-prices), the recorded splits, [another ISIN at onvista](#another-isin-at-the-data-provider) with ticker and name, and your language. It can thus search for the reason why trading ended at one of them. GT does not show a delisting as the end of the security if the security still has prices at another venue after that date.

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

Before the first web search GT looks at the website that the **Product hyperlink** of the security leads to, even if the product page itself no longer exists. Many issuers still publish their notices of mergers and liquidations there after years. An entered **Product hyperlink** therefore improves the result, even if it is outdated. If the first search explains nothing, GT searches a second time with the name alone. GT searches once specifically for the change of the number when there is one of these indications: onvista lists the security under another ISIN, a page that was read names a newer CUSIP, or a reverse split from the three years before the last price is recorded in GT. The split alone triggers no search when Consorsbank or onvista names a later price under the present ISIN. The maximum numbers shown apply to all searches together.

### Checking the result
Expand a defect of the security. GT names each event with its date and the kind of date, and the sources with publisher, title and link. Below them are the passages on **Security**, **Date** and **Event**, which GT has copied from the page itself. GT leaves out an event that no source proves and states only the number. If the source names the security only by ticker or name, GT points this out; then check especially whether this security is meant. The name may differ slightly, for example when a fund has changed its provider and the provider's name in front is missing. For a removed trading line GT shows the exchange according to the source next to the one of the security.

After a reverse split a share in the USA and Canada receives a new CUSIP and thus a new ISIN. If you still have the old one recorded, GT accepts a source with the new number when the number of the issuer, the name and the ticker match. GT then shows the newer ISIN. If somebody still holds the security, record the [ISIN change]({{% relref "/basedata/securityaction" %}}) with its ratio first. GT never assigns a cash amount from such a source to the old share, because it applies to the new one.

#### Another ISIN at the data provider
When GT asks onvista for a replaced ISIN, onvista often answers with the present one. GT then shows it at the top of the result, together with the ticker, the name and the link to onvista. If a matching reverse split is recorded in GT, it is shown below. The note also appears when the research found nothing else.

An example is Ashford Hospitality Trust: for US0441038694 onvista names the ISIN US0441037944 with the ticker AHTR. The reverse split of 2024-10-28, in which ten old shares became one new share, fits this.

The note is a statement of the data provider and not a proof. Confirm it with a notice of the issuer or the exchange, then record the [ISIN change]({{% relref "/basedata/securityaction/securityisinrename#isin-change-with-a-split" %}}) with the date and the ratio of the split. GT does not count the split that is already recorded a second time. onvista names only the present ISIN. If there were several changes, record each one separately. If the research finds a source with both numbers, GT creates a hint under **Open hints** instead.

A delisting also counts as proved when the source states the last trading day and a completed takeover.

**Assessment of the language model, not proven** tells you in your language what has happened in the view of the language model. The text appears even if no source proves anything. It may use search results whose pages GT could not read, and it may contain conversions. GT does not check it and offers nothing from it to take over. It helps you to read up on specific points. A research before version 0.41.1 contains no assessment.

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
- If you deliberately do without intraday prices for an instrument, **Connector missing** stays visible nevertheless.
- If a security distributes although its **Distribution Frequency** is set to **None**, GT recognises the missing dividend connector only through the dividend calendar.
- Consorsbank and onvista mainly know securities that are traded in Germany. If a trading venue is missing from the list, the security may still be traded there.
- GT cannot assign some trading venues, such as Tradegate or gettex, to a stock exchange of its own. They appear in the list but cannot be applied.
- The research with AI finds only what is public, readable without signing in and available as a web page, text or PDF. It does not read pages that load their content only in the browser.
- On the website of the issuer GT reads only a few pages. Websites that list their documents only in the browser, such as those of large ETF providers, yield nothing.
- A proved event shows what the source says, not whether it is true. GT does not recognise a negation such as "will not be delisted" or a shifted row in a PDF table. Therefore read the quotation and the page.
- onvista does not know every replaced ISIN. If the note on another ISIN is missing, the ISIN may still have changed.
- On a page that was read GT recognises the newer number only for a CUSIP and only if the source names no other CUSIP or ISIN. The change itself counts as proved only when a readable source names both numbers. The site of the US securities regulator (sec.gov) and many portals with press releases block automated requests.
- GT does not close any position. Every tenant records liquidation proceeds or a redemption itself. If you entered a security as an **Instrument without price data** because someone held it, end it by hand once the position is closed.
- A security that someone still holds can also be ended by hand. GT then reports it to the tenants concerned.
- After a suspension, a simulation trades the security again only once the entry under **Instrument without price data** is deleted.
- Connectors removed before version 0.41.0, such as ariva or stock-world, create no defect.
- A **Retry limit reached** defect appears only when the counter reaches the limit. For historical prices this can take several days, depending on `gt.history.retry`.
- A security whose prices now come through GTNet remains visible with **Retry limit reached** until someone replaces the connector. If you clear the connector, **Connector missing** appears instead.
- A **Product link broken** appears only after two unsuccessful requests to the issuer, made at the interval of the regular update of the sector data.
- Currency pairs get no suggestions from GTNet, because the GTNet security lookup only knows securities. Their recorded defects are also not part of the personal data export.
- The **Solution** column shows the state of the last search and of the last weekly check. If another instance has recorded something since then, you see it only after a new search or when you expand the defect. Without GTNet the administrator records the security action by hand.
- **Correct defects** takes connectors and ends from GTNet. Another stock exchange, another **Distribution Frequency** and the entry **Instrument without price data** are still recorded one by one.
- A chain of ISIN changes is offered one step at a time: after adopting the first, the successor may show the next.
- Another instance running a version before 0.41.0 delivers no security actions. It also delivers the URL extension of historical prices for intraday, dividend and split of the same connector. Such a suggestion is rejected by the connector check when saving.
