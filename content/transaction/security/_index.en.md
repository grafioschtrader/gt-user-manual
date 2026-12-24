---
title: "Securities transaction"
date: 2026-12-10T22:54:47+01:00
draft: false
weight: 10
archetype: "default"
---
A securities transaction also includes the transaction of an instrument. GT supports different booking approaches. For example, the trading of Forex is booked differently than the stock exchange deal with an ETF.

## General plausibilities
- The quantity in a transaction is checked. For example, you cannot sell more shares of a stock held in the securities account than you hold at the time of the sale.
- If the securities account has [trading periods]({{% ref "/tenantportfolio/securityaccounts" %}}#trading-periods) defined, the instrument type of the security and the transaction date must match at least one permitted trading period. Otherwise, the transaction is rejected.
- When entering a transaction, only **securities accounts** and **accounts** that are active on the selected **transaction date** are offered for selection. An entry dated after the **Active until or maturity date** of an account or securities account is rejected. See [Deactivating an account]({{% ref "/tenantportfolio/cashaccount#deactivating-an-account" %}}).

## Determination of base currency and quote currency
A currency pair must be determined if the currency of the instrument and the account are different. The **base currency** is determined by the **instrument** and the **quote currency** by the **account**. If an instrument has the currency USD and the account the currency CHF, this results in the currency pair USD/CHF.

### Transaction statement with different base currency
Sometimes the securities transaction documents have a different **base currency** than expected by **GT**. In such cases, the additional input field to the right of the **rate/div/usw**, **tax** etc. input fields can be used to accept the value in the **rate currency**. The value of this input field is only used to **calculate** the corresponding value of the base currency. This calculation only takes place from the value of the **exchange rate currency** towards the **base currency**, i.e. the input value of the **base currency** is adjusted according to the **exchange rate** and the input value of the **base currency**.

{{% callout note %}} 
Sometimes the dividend is not paid in the currency of the instrument or the **portfolio** does not have an account in the relevant currency. In such cases, this will automatically result in a currency pair according to the rules above. The exchange rate entered or applied should fairly accurately reflect an exchange rate on that day, otherwise this will result in inaccurate currency gain calculations
{{% /callout %}}

### Calculating Price/Div/etc. from the account posting
Some statements show the relevant amount only as the **account posting** in the currency of the account, but not the matching value per unit. An example: a dividend is credited to a CHF account with 209.27, the statement shows 400 shares and a dividend of 0.63 USD per share. If the security is held via the CHF account, no exchange rate is entered, and the value per share in CHF would have to be calculated by hand as 209.27 / 400. The **f(x)** button to the right of the **Price/Div/etc.** input field takes over this calculation. It opens a dialog in which the **Account posting** from the statement is entered. With **Apply**, GT puts the calculated value into **Price/Div/etc.**, in the example 0.523175.

The calculation is exactly the reverse of the form's calculation of the **Account posting**. Values already entered such as **Tax (every kind)**, **Transaction cost**, **Accrued interest** and an entered **Exchange rate** are therefore taken into account. If, for example, the withholding tax and the fees are entered, the result is the gross dividend per share. It is therefore advisable to enter these values before pressing the button. The amount can be entered without a sign; GT recognises from the transaction whether the account is debited or credited. Only an exceptionally negative amount, such as a negative dividend, is entered with a minus sign.

{{% callout note %}}
The button only becomes active once the **Quantity** has been entered. When a margin-based position is opened it stays inactive, because the account posting does not depend on the price there.
{{% /callout %}}

## Quotation in pence and cents (GBp, GBX, ZAc)
On the London Stock Exchange, many securities are quoted in pence (GBp or GBX) instead of pounds (GBP); the Johannesburg Stock Exchange uses cents (ZAc) instead of rand (ZAR). GT keeps every security exclusively in the main currency, i.e. GBP or ZAR. The historical and intraday prices are automatically converted into the main currency by the data providers. Whether a trade document shows pence or pounds depends on the trading platform: the same security may be documented in GBp on one platform and in GBP on another.
{{% callout note %}}
When entering a transaction manually, values shown in pence or cents on the document must be divided by 100 by the user. For example, a price of 1600 GBp is entered as 16.00 GBP. A forgotten conversion is usually detected by the check of the **account booking**, as the calculated booking deviates from the document by a factor of 100. With the [transaction import](../../tenantportfolio/securityaccounts/transactionimport/), this conversion is performed automatically.
{{% /callout %}}

## Different booking approaches
Different investment products can be traded with GT. Due to the type of **transaction**, there are basically two different booking approaches in GT.

### Booking of the underlying asset
When trading shares, ETFs, etc., the underlying **asset** is **booked** when buying or selling.

### Booking the price difference
When booking the price difference, there is a transaction that opens the position, plus one or more transactions that close this open position. Only the closing of the position generates an account-relevant posting, in which the **price difference** is posted. This **transaction** is also referred to in this documentation as **a margin-based transaction**.

## Influence of splits
Splits do not require any activity on your part if you hold a security at the time of a split. GT always calculates the number of units held according to the splits assigned to the security.

## Creating and editing transactions
In **GT**, a previously untraded instrument can only be purchased for the first time via a watchlist. Otherwise, purchases are possible via the **securities account** or **named securities account** view.

### Create purchase transaction
A previously untraded instrument can only be purchased for the first time via a watchlist. Otherwise, **purchases** are possible via the **securities account** or **named securities account** view. The instrument of the corresponding **watchlist** can be selected in the**"Security**" input field. The instrument selected in the **watchlist** is preselected in this input field.

### Edit and delete existing transactions
The "**Edit transaction**" function via the context menu is offered in many different views; the corresponding transaction must be selected. There are special views for **transactions** and general views that refer to one **account** or one **instrument** per table row. The latter often contains a list of transactions via the expanding table row. The "**Edit transaction**" function also works in these **expanded table rows**.

## Properties and table columns
Regardless of the booking approach, all transactions share certain properties. These are described here unless they are self-explanatory:
- **Exchange rate**: See above "**Transaction statement with different base currency**".
- **Account booking**: This is calculated and is also used to check the other entries.
- **Gain** and **Gain %**: The gain of a sale is its proceeds less the cost of the units sold. Which purchases a sale consumes is decided by the [cost basis method]({{% relref "/reportportfolio/costbasismethod" %}}). The tooltip on the gain of a sale names the method applied, and with FIFO or LIFO the sale row can be expanded and shows under **Purchases consumed by this sale** the individual purchases with quantity and cost.
- **Cumulative gain main currency**: The sum of all gains and losses up to and including this transaction, that is from sales, dividends and accrued interest. The column shows how the result of a security built up over time, see [Cumulative gain](#cumulative-gain).
- **Forex gain main currency**: The contribution of this single transaction to the Forex gain of the position. A value is shown for every transaction, so for purchases, dividends and accrued interest as well. The individual amounts of a position add up to the Forex gain that appears for this instrument in the reports. For an instrument already denominated in the main currency the column stays empty. See [Forex gain]({{% ref "/reportportfolio#forex-gain" %}}).

### Cumulative gain
The column **Cumulative gain** appears in the expanded transactions of a security and carries the main currency in its header. GT adds up the gains and losses in the currency of the security and converts the sum into the main currency at today's exchange rate. In a report with a reporting date the exchange rate of that day applies. An example: a dividend of USD 100 and a later gain of USD 500 on a sale give first CHF 80 and then CHF 480 at today's USD/CHF exchange rate of 0.80.

If you still hold the security, the list ends with the row **Sell hypothetical**. There the gain not yet realized is added, after deducting the [disposal costs]({{% ref "/reportportfolio#disposal-costs" %}}) if GT estimates them. Before the first transaction with a gain or loss the column stays empty, and likewise when the exchange rate is missing.

{{% callout note %}}
The column **Gain** in the main currency adds up to a different amount, because it converts each transaction at the exchange rate of its own day. What the movement of the exchange rate accounts for is shown in the column **Forex gain** and is not part of the cumulative gain.
{{% /callout %}}

### Showing and hiding columns
In the expanded transactions of a security every column except **Date** can be hidden. Click into the transactions and choose **Turn on/off columns** in the **View** menu. GT saves your selection in the web browser. Not every report has the same columns, the **Cash account** for instance is missing in some; your selection therefore applies to all reports with the same columns. For [margin based transactions](marginbased/) all columns are always visible, and there is no cumulative gain.

## Import securities transaction as PDF
Many trading platforms offer the executed transactions as a **PDF file**. These can be downloaded immediately or a few hours after the transaction has been executed. GT supports the import of such **PDF files**, whereby a PDF must be available for each transaction. It should be noted that such PDF files are processed on the **back-end**. The following flowchart provides information on how transactions are processed if they are available as PDF files. Further information on this topic can be found under [Import template group](../../basedata/imptranstemplate/) and [Transaction import](../../tenantportfolio/securityaccounts/transactionimport). 
{{< mermaid >}} 
graph TB 
  A(Securities transaction as PDF) --> B{Many transactions?}; 
  B -- Quantity >= 10 --> C[GT-PDF-Transform]; 
  C -- Import/anonymize/export --> C; 
  C -- Import --> D[Transaction import]; 
  B -- Quantity < 10 --> G{GT Instance trustworthy?}; 
  G -- No --> I{Despite import}; 
  I -- Yes --> C; I -- No --> K[Enter manually]; 
  K --> F[(GT Database)]; 
  G -- Yes -> Drag and Drop ----> E{"Transaction(s)" recognized?};
  D -- Import add/correct --> D; 
  E -- No --> D; 
  D -- Processed to transaction --> F; 
  E -- Processed to transaction --> F; 
{{< /mermaid >}}
