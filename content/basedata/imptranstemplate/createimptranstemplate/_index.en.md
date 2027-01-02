---
title: "Import transaction template"
date: 2026-12-26T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---
The import template for **PDF** and **CSV** have some similarities. An indication is required of where the relevant values can be determined from the document. This is done by assigning **fields**. In addition, a **configuration** is required so that the read values of the **fields** are interpreted correctly.

## Assignment of fields
The values determined for the transaction are read from the fields. The **mandatory** fields that are independent of the transaction type are shown **_in bold italics_**:
- **ac**: Accrued interest may be incurred when buying or selling a bond.
- **_cac_**: **Currency of the bank account**, an [ISO 4217](https://de.wikipedia.org/wiki/ISO\_4217) value is expected. This is used to determine the bank account.
- **cct**: Currency of the transaction costs and tax, should be used if the costs are not incurred in the currency of the instrument.
- **cex**: The **exchange rate**.
- **cin**: The **currency** of the **instrument**.
- **_datetime_**: **Transaction time**, whereby the time is optional. Instead of **datetime**, the combination **date** and **time** can also be used.
  - **date**: If the date and time are separate, this field can be used. This is the part of the **date**.
  - **time**: If the date and time are separated, this field can be used. This is part of the **time**.
- **exdiv** is the [ex-dividend date](../../../transaction/security/cashbased/). GT needs this date to look up the number of shares eligible for a dividend.
- **isin**: The ISIN is important as it allows a fairly precise determination of the instrument.
- **per**: For bonds, the **nominal value** is listed under **units** and divided by 100 if the **per** field is set, i.e. contains any character or character string. For example, if the nominal value is 10,000.00, it is divided by 100. The value of the **per** field itself is not evaluated.
- **quotation**: This is the **price**, **dividend per unit** or the **interest rate in percent for bonds**.
- **symbol**: If the document does not have an **ISIN**, the **symbol** of the instrument is the worse alternative.
- **sf1**: This field is reserved for **special transaction import implementations**. This is used to read a value from the document and feed it into a special implementation.
- **_ta_**: The **total sum**; a calculation is used to check whether the other details lead to this sum.
- **tc1**: The main transaction costs, i.e. the **fees of the trading platform**.
- **tc2**: A second transaction cost item, such as third-party fees.
- **tc3**: A third transaction cost item, such as an additional exchange execution fee. The amounts of **tc1**, **tc2** and **tc3** are added, and any discount from **reduce** is deducted. Missing costs count as zero. Taxes remain in **tt1** and **tt2**. The field is available for PDF and CSV and requires a GT version supporting **tc3**. Existing templates without **tc3** remain valid.
- **reduce**: A trading platform may offer a discount on the transaction costs. This amount is deducted from the transaction costs.
- **_transType_**: This specification is used to determine the **transaction type** via a **corresponding configuration**.
- **tt1**: The main tax costs.
- **tt2**: Sometimes two items are required for the tax costs.
- **units**: The number of units in the transaction and for bonds the **nominal value**, see **per**.

### Mandatory fields depending on the transaction type
A distinction is made between **account transactions** and **securities transactions**. Only the requirements for **securities transactions** are described here.
- **Recognition of the instrument**: This is preferably done via the value of the **isin** field and, if necessary, with the value of the **symbol** field.
- **Quantity and price** let GT check the total amount (**ta**). Read **units** and **quotation** from the statement. If a dividend statement omits the quantity, you can omit **units** and set **DIVIDEND_UNITS_FROM_HOLDINGS** under **otherFlagOptions**.

## Configuration
The **[END]** section follows at the end of the import template. This contains the **configuration** for processing the **template** or the **document** to be imported. A mandatory configuration is shown **_in bold italics_**.
- **ignoreTaxOnDivInt**: This dividend is not subject to tax. The text is then expected as for **transType**. For example, with the configuration "ignoreTaxOnDivInt=Capital Gain" in the **transaction**, the **Subject to tax** property is not set with this configuration for dividends or interest, whereby this refers to the text "Capital Gain". The functionality corresponds to **NO_TAX_ON_DIVIDEND_INTEREST**, whereby this configuration generally refers to an import template.
- **_transType_**: This is an assignment of the text to a **transaction type**. The configuration consists of the transaction type separated by "|" one or more texts. For example "transType=DIVIDEND|Interest,Dividend" whereby this also corresponds to the two line configuration "transType=DIVIDEND|Interest" and "transType=DIVIDEND|Dividend". The following transactions are supported in CSV and PDF templates:
  - **ACCUMULATE**: Is a purchase of an instrument.
  - **DIVIDEND**: Is for the interest or dividend of an instrument.
  - **REDUCE**: Is a sale of an instrument.
  - **FINANCE_COST**: Is the [finance cost](../../../transaction/security/marginbased/) of an open margin position (Forex and CFD). The **units** field contains the number of days and the **quotation** field the finance cost per day. When the transaction is created, GT automatically links the finance cost to the open position of the instrument in the corresponding securities account. This only succeeds if exactly one open position exists at the transaction time, otherwise the import position receives an error message and the transaction must be entered manually. Opening and closing margin positions is not supported by the import.
  - **transType only valid for CSV**: The following **transaction types** can also be used in an import template for **CSV**:
    - **DEPOSIT**: Is a deposit into an account.
    - **FEE**: Costs for account management or custody account fees.
    - **INTEREST_CASHACCOUNT**: Is the interest for an account.
    - **WITHDRAWAL**: Is a withdrawal from an account.
- **_dateFormat_**: The format is used for the **datetime** field. Two possible examples are "dd.MM.yyyy" or "dd.MM.yyyy HH:mm". The **date** field also uses this format, but time-specific format specifications must not be used.
  - **yyyy** or **yy**: For two or four-digit year.
  - **MMM** or **MM**: Month abbreviated to 3 letters or as a two-digit number. Abbreviated month names are recognised in the user's language and additionally in English or German. German abbreviations without a dot, as printed by some trading platforms, for example "Mär", "Mai", "Okt" or "Dez", are accepted as well.
  - **dd**: Day of the month as a two-digit number.
  - **HH**: The hours as a two-digit number from 0-23.
  - **hh**: The hours as 1-12.
  - **mm**: Minute as a two-digit number.
  - **ss**: Seconds as a two-digit number.
  - **a**: If the 12-hour format is used, this information should not be missing. So that the assignment of **AM** and **PM** works correctly.
- **timeFormat**: Sometimes the documents also provide an exact transaction time. The format corresponds to the format specified above for the time.
- **overRuleSeparators**: The expected country-specific **digit grouping** and **decimal separators** of the document are determined by the user's **country/language** settings. It is possible to override these with the configuration "**language-country<digit grouping|decimal separator>"**. **Several characters** can be specified for the **digit grouping**; only one character is possible for the **decimal separator**. For example, the configuration "**de-CH<'|.>de-DE<,|.>**" overwrites the **country/language** setting of the user with "de-CH" or "de-DE". A configuration with **ALL** sets the corresponding configuration regardless of the user. For example, "**All<''|.>**" expects the character "'" or "'" as the **digit grouping** and the **decimal point** as the **decimal separator**.
- **otherFlagOptions**: Specification of additional configurations, these are separated with "|".
  - **BOND_QUOTATION_CORRECTION**: Bonds can rarely pay interest two or more times a year. However, the document to be imported only shows the annual interest rate. In this case, the system may adjust this interest rate or the rate derived from it accordingly.
  - **CASH_SECURITY_CURRENCY_MISMATCH_BUT_EXCHANGE_RATE**: Sometimes a dividend is paid in a currency other than the security currency, but there is no conversion rate or it is not imported. The system sets the expected currency pair and calculates the exchange rate and adjusts the dividend according to the account currency per unit.
  - **BASE_CURRENCY_MAYBE_INVERSE**: The **base currency** may not be the expected currency of the instrument. It may be the base currency of the account.
  - **BOND_ADJUST_UNITS_AND_QUOTATION_WHEN_UNITS_EQUAL_ONE**: Certain trading platforms show the value 1 in the **units** field in the CSV document for **interest rate transactions** for bonds. **GT** wants the correct **number** as specified in the purchase. This configuration allows GT to adjust the **number** and **interest rate** via the **units** and **quotation** fields. This adjustment is only carried out when the transaction is created.
  - **DIVIDEND_UNITS_FROM_HOLDINGS** fills in a missing dividend quantity using the holding in the selected securities account on the calendar day before the ex-dividend date. The template must read the ex-dividend date (**exdiv**) and the dividend per share (**quotation**). GT must be able to identify the security. A quantity read from the statement takes precedence. See [SaxoTrader dividend without a share count]({{% relref "/basedata/imptranstemplate/createimptranstemplate/pdf#dividend-without-units" %}}).
  - **NO_TAX_ON_DIVIDEND_INTEREST**: With this configuration, the **subject to tax** property is not set for dividends or interest in the **transaction**, i.e. the amount is tax-free. Otherwise the **Subject to tax** property is set.
- **calcRounding**: When the **total amount** is calculated from the imported values, tiny rounding differences from the **total amount** shown in the document can occur. This configuration defines up to which amount such a deviation is accepted automatically. The **import position** then becomes **transaction-capable** without manual intervention, the **total amount** shown in the document is credited to the bank account, and the deviation is recorded as a **rounding difference** on the transaction. The first value is the default; in addition, deviating values can be specified per currency. For example, "calcRounding=0.01" accepts a deviation of one Rappen or cent, and "calcRounding=0.01,JPY=1,CHF=0.05" uses a whole unit for the Japanese yen and five Rappen for the Swiss franc (Swiss rounding). This configuration applies to **CSV** and **PDF** templates.
- **quotationDecimals**: Some trading platforms print the **price** or the **dividend per unit** rounded. For example, a document shows a dividend of 0.04 per unit, although the gross dividend of 135.80 and 3500 units result in exactly 0.0388. With the rounded value, the calculation never matches the **total amount**. This configuration specifies to how many decimal places the document rounds the price. If the calculation does not match, GT calculates the price back from the **total amount**, taking taxes, transaction costs, accrued interest and the exchange rate into account. The calculated price is only accepted if it rounds to the printed price. With two decimal places and a printed price of 0.04, these are values from 0.035 to 0.045. If the calculated price lies outside, the printed price is kept, the difference remains visible and the **import position** receives a **transaction error**. This indicates an inconsistent document or a wrongly read value. The first value is the default; in addition, deviating values can be specified per currency of the price, for example "quotationDecimals=2,JPY=0". 0 to 8 decimal places are allowed. The configuration applies to buy, sell as well as interest and dividend, but not together with **BOND_QUOTATION_CORRECTION**. It applies to **CSV** and **PDF** templates.
