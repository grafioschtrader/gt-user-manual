---
title: "Transaction"
date: 2026-12-23T12:00:00+01:00
draft: false
weight: 20
archetype: "default"
---
A distinction is made between **transactions** that relate only to **bank accounts** and those involving an **instrument**. In addition, some transactions can be **imported** via **PDF** or **CSV** but can certainly be **entered manually**. For existing **security transactions**, GT can also generate its own PDF receipts, see [Transaction receipts](./receipt/).

## Transaction overview
Transactions in GT can originate from five different subsystems. The following diagram shows this high-level flow:

{{< mermaid >}}
graph LR
    M[Manual Entry] --> T((Transaction))
    I[Import<br/>CSV / PDF] --> T
    PP[Import from<br/>Portfolio Performance] --> T
    SO[Standing Order] --> T
    SIM[Simulation<br/>portfolio copy] -.-> T
    T --> C[Cash Transaction<br/>Deposit, Withdrawal,<br/>Interest, Fee,<br/>Account Transfer]
    T --> S[Security Transaction<br/>Buy, Sell,<br/>Dividend, Financing Cost]
{{< /mermaid >}}

- **Manual Entry** — the user creates each transaction by hand in the application. All transaction types are supported.
- **Import CSV/PDF** — securities transactions can be imported from broker statements via [transaction import](../tenantportfolio/securityaccounts/transactionimport).
- **Import from Portfolio Performance, Ghostfolio or Parqet** — the complete transaction history of an export file is taken over into new portfolios (experimental, not tested against real portfolios), see [Import from Portfolio Performance](../tenantportfolio/portfolioperformance/).
- **Standing Order** — recurring deposits, withdrawals, buys or sells are created automatically on a schedule.
- **Simulation (portfolio copy)** — when a simulation tenant is created from an algorithm strategy, transactions are copied from the main portfolio.

### Which origin creates which transaction type
Not every origin supports every transaction type. The diagram below shows the mapping:

{{< mermaid >}}
graph TD
    subgraph origins [Transaction Origins]
        M[Manual Entry]
        I[Import CSV/PDF]
        PP[Import Portfolio Performance]
        SO[Standing Order]
        SIM[Simulation Copy]
    end
    subgraph cashtx [Cash Transactions]
        DEP[Deposit]
        WD[Withdrawal]
        INT[Account Interest]
        FEE[Fee / Cost]
        AT[Account Transfer]
    end
    subgraph sectx [Security Transactions]
        BUY[Buy]
        SELL[Sell]
        DIV[Dividend / Interest]
        FC[Financing Cost]
    end
    M --> cashtx
    M --> sectx
    I --> BUY
    I --> SELL
    I --> DIV
    PP --> cashtx
    PP --> BUY
    PP --> SELL
    PP --> DIV
    SO --> DEP
    SO --> WD
    SO --> BUY
    SO --> SELL
    SIM -.->|copies existing| cashtx
    SIM -.->|copies existing| sectx
{{< /mermaid >}}

### What a transaction requires
Every transaction references a cash account, a transaction type and a transaction time. Depending on the type, additional data is required. Solid lines indicate required references, dashed lines indicate conditional ones.

{{< mermaid >}}
graph TD
    TX[Transaction] --> CA[Cash Account<br/>always required]
    TX --> TT[Transaction Type]
    TX --> TIME[Transaction Time]
    TT --> CASH[Cash Transaction]
    TT --> SEC[Security Transaction]
    CASH --> AMOUNT[Cash Amount]
    CASH -.-> |Account Transfer| PAIR[Currency Pair +<br/>Connected Transaction]
    SEC --> SA[Securities Account]
    SEC --> SECURITY[Security / Instrument]
    SEC --> UNITS[Units + Price per Unit]
    SEC -.-> |different currencies| CP[Currency Pair +<br/>Exchange Rate]
    SEC -.-> |optional| COSTS[Tax + Transaction Cost]
    SEC -.-> |bonds| ACCR[Accrued Interest]
    SEC -.-> |margin instruments| CONN[Connected Transaction]
{{< /mermaid >}}

If two currencies meet in a transaction, that is in an account transfer between two currencies or when the instrument and account currency differ, GT needs a **currency pair** for the exchange rate. If it does not exist yet, it is created automatically during entry, see [Currency pair](../watchlistinstrument/instrument/currencypair/).

## Properties and plausibilities
Certain plausibility checks are omitted or carried out regardless of the **transaction type**.
- An account can be overdrawn, i.e. a negative account balance is possible.
- **Transaction time**:
  - Transaction times for securities transactions are permitted on trading days defined in the global trading calendar.
  - There is no restriction on the transaction time for account transactions.
  - The transaction time is the local time as printed on the statement. It is stored without a time zone and always shown the same, regardless of the time zone of the computer. A sale entered on 15.09.2026 at 16:00 in New York still shows 15.09.2026 at 16:00 after travelling to Sydney. This keeps the transaction day, and everything depending on it such as the exchange rate of the day, the holdings and the tax year, independent of where the user happens to be.
- **Closed until**: Transactions whose transaction time lies on or before the effective **Closed until** date can neither be created nor changed nor deleted. The date is taken from the [portfolio](../tenantportfolio/portfolio/) or, as a fallback, from the [client](../tenantportfolio/client/#properties). Exempt are the functions **Toggle taxable status** and **Set ex-date from tax data** of the [Dividends and interest](../reportportfolio/dividends/) report, as these only change tax-related attributes.

{{% callout style="note" title="Transaction times from earlier versions" %}}
Up to version 0.37.1 the transaction time was shown shifted according to the time zone of the computer, in Switzerland for example one to two hours later. If such a transaction was edited and saved, GT kept the shifted time. For entries late in the evening this could even show the following day. Once such a transaction was saved, it actually belonged to the following day, including the holdings and the exchange rate of that day. These shifts cannot be detected automatically and are not corrected. If the time of an older transaction does not match the statement, it can be corrected by hand.
{{% /callout %}}

## Maximum number of transactions per client
The total number of transactions per client is limited. The administrator sets the maximum through the limit **Transaction** of the limit type **Total number**, which is counted by **Client** (default 5000, see [Limit information class]({{% relref "/admindata/entitylimit" %}})). Once this limit is reached, no further transactions can be added until existing ones are deleted or the administrator raises the maximum. Deleting transactions frees up space again, because the current count is always evaluated.

{{% callout style="info" title="Behaviour when the limit is reached" %}}
GT behaves differently depending on where a transaction originates:
- **Manually entered single transaction**: entry is rejected with an error message.
- **Account transfer and security action** (ISIN change, security transfer): these create several related transactions at once. They are rejected if the limit is already reached. If the count is still below the limit, the operation is carried out in full, even if this slightly exceeds the limit.
- **Import**: before the first write operation it is checked whether the whole import fits under the limit. If it does not, the import is rejected in full and not a single transaction is taken over; the message names the limit, the existing stock and the number of transactions to be added. An import that only updates existing transactions always succeeds, because it adds nothing.
- **Standing order**: automatic executions are also stopped when the limit is reached. The affected execution is recorded as a failure and is resumed automatically on the next run once space is available again.
{{% /callout %}}

## Import of securities transactions as CSV
**CSV** is probably the best alternative for the initial import of a portfolio's transactions, provided that the **CSV file** also contains information such as the **transaction costs** and the **tax amount** for the **securities transactions**. Unfortunately, experience has shown that many **trading platforms** only provide incomplete **CSVs**. **CSV files** can only become transactions indirectly via [transaction import](../tenantportfolio/securityaccounts/transactionimport); as with **PDF import**, this requires an **import template** from the [import template group](../basedata/imptranstemplate/). The basic advantages of **CSV** are:
- Anonymization is probably not necessary or easy to accomplish.
- All information required for a transaction could be available.

If you keep your investments in Portfolio Performance, Ghostfolio or Parqet, you can take over accounts, securities accounts and the complete transaction history with the [import from Portfolio Performance](../tenantportfolio/portfolioperformance/) (experimental, not tested against real portfolios). It needs no import template.

## Accuracy of amounts and prices
A compromise was found between the Iranian Rial and Bitcoin currencies for the numerical format of amounts and prices. The pre-decimal places are based on the Iranian rial and the decimal places on Bitcoin.

#### Pre-decimal places
A maximum of 14 digits before the decimal point is possible for amounts and exchange rates. This should be sufficient for displaying the Iranian rial currency.

#### Decimal places
Amounts and exchange rates are always saved internally with 8 decimal places. This can lead to minor inaccuracies. A real example: There is an interest rate of 1355.70 for the quantity of 1300 shares, this results in an interest rate of "1.04284615384615..." per share. Only 1.04284615 can be entered and saved in GT. The calculation 1.04284615 x 1300 results in 1355.699995. This small inaccuracy is still visible in the current GT version. Depending on their level, GT displays prices with fewer digits, see [Decimal places of prices]({{% relref "/reportportfolio#decimal-places-of-prices" %}}).

#### Different accuracies for currencies
Most currencies have a subdivision of 100, such as the CHF, EUR and USD. The Kuwait Dinar is a thousand-dollar currency, so an accuracy of 3 decimal places is expected. For cryptocurrencies such as Bitcoin, 8 decimal places are expected. Finally, there are also currencies that do not use decimal places, such as the Japanese yen. These different accuracies are covered by the global setting «gt.currency.precision», which the administrator can adjust in the [global settings](../admindata/globalsettings/). Currencies without an entry are handled with 2 decimal places. This accuracy is taken into account when validating the total amount of a transaction and in the automatic correction described below.

{{% callout style="info" title="Automatic correction of exchange rate or Price/Div/etc." %}}
Rounded or truncated decimal places may be specified in the transaction documents. Based on the decimal places of a currency, the GT backend attempts to achieve the desired amount of the account entry. For example, from the account entry CHF 2887.84995323 an amount of CHF 2887.85 is sought by adjusting the exchange rate, if available, or otherwise by adjusting the Price/Div/etc. In reality, an amount of CHF 2887.84999998 may be reached in this example.
{{% /callout %}}
