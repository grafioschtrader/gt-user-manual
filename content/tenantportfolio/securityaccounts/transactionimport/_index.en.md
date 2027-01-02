---
title: "Transaction import"
date: 2026-12-28T12:00:00+01:00
draft: false
weight: 15
archetype: "default"
---
Many users have been trading on the stock exchange for several years and prefer to import their transactions rather than enter them manually. There are therefore several options for this **import**, whereby one method is better suited for an **initial** **import** and the other for an **ongoing import**.

{{% callout note %}}
**Why is the transaction import at the level of a single securities account?** The CSV import also enables account transactions, but the transaction import is still at the level of a single securities account. A portfolio can contain several securities accounts; this forced preselection means that the securities account does not have to be determined from the documents to be imported. 
{{% /callout %}}

## Initial import
**CSV import** is recommended for the initial import if the trading platform offers a complete CSV document where possible. Unfortunately, such exports often lack the fees or tax data and are only suitable to a limited extent for importing securities transactions. The other alternative is **GT-Transform-Import**, where all PDF documents of a directory structure can be imported, anonymized and the result exported as a text file. This text file is then uploaded to GT.

## Ongoing import
The ongoing import refers to the import after the initial import, whereby a transaction is imported relatively quickly after it has been executed on the trading platform. Most trading platforms provide a corresponding PDF document shortly after a transaction has been executed. This PDF document can possibly be imported into GT using drag & drop.

## Prerequisite for the import
The import is only offered if the **securities account** is linked to the corresponding **trading platform plan**. With this link, the import is imported with the corresponding **import templates** from the **import template group**.

## Currency minor units (GBp, GBX, ZAc)
Some trading platforms show prices of securities on the London Stock Exchange in pence (GBp or GBX) or on the Johannesburg Stock Exchange in cents (ZAc). During the import, such values are automatically converted into the main currency GBP or ZAR, i.e. the price is divided by 100 and the currency is replaced accordingly. The import position and the transaction created from it therefore always contain the main currency. For manual entry, see [Securities transaction](../../../transaction/security/).

## Currency pairs during the import
If an import position contains an exchange rate, because the security and account currency differ or because it is an account transfer between two currencies, GT needs the corresponding **currency pair**. If it does not exist yet, it is created automatically while the position is processed and supplied with price data, see [Currency pair](../../../watchlistinstrument/instrument/currencypair/).

## CSV import
Before uploading the CSV document, the appropriate import template must be selected if there are several import templates. When selecting, the "**templateId**" is displayed with the purpose of the template. To determine the correct import template, it is advisable to first compare the header of the CSV document with the import template, see also [Import transaction template](../../../basedata/imptranstemplate/createimptranstemplate/).

By default, a CSV file may contain at most 20,000 lines. An administrator can set this limit between 1,000 and 200,000 with the global setting `gt.import.csv.max.lines`. DEGIRO has its own procedure, see [DEGIRO account statement](./degiro/).

### First line of the CSV document
The first line of the CSV file is used to assign the **columns** to the corresponding **fields**. This assignment is based on the field definition in the import template. As a rule, the user does not have to make any adjustments in this line.

## PDF import
The PDF import can currently only be used for securities transactions.

### Dividend statement without a share count
If the statement omits the quantity, GT can use a [suitable import template]({{% relref "/basedata/imptranstemplate/createimptranstemplate/pdf#dividend-without-units" %}}) to look up the holding in the selected securities account on the calendar day before the ex-dividend date. Import earlier purchases and sales first. If GT cannot identify a single positive holding, the dividend remains open for review.

### GT-PDF-Transform
This **desktop JavaFX application** can be used to transform and anonymize a large number of PDF documents. This application is recommended for the initial import, see also "[Import of securities transaction as PDF](../../../transaction/security/)" and "[GT-PDF-Transform](./gtpdftransform)".

### Transfer PDF to GT with drag & drop
**Drag & drop** can be used to import a few or individual transactions. If the PDF import fails, an import group is created and switched to the **transaction import view**. The **name of the import group** is also derived from the current date and local time.  
The same happens if a transaction of the PDF document may already exist, for example because the same document was dropped a second time. No transaction is then created, and a message points to the possibly existing transaction. In the **transaction import view**, the affected import position is marked with the property **Has maybe transaction**. If it is nevertheless an independent transaction, it can be released there with **Skip the maybe transaction** and then created, see [Transaction import view]({{% relref "/tenantportfolio/securityaccounts/transactionimport/viewtransactionimport" %}}). If several identical PDF documents are dropped at the same time, a transaction is created only from the first one.
```mermaid
graph TD
    A[Drop PDF with drag & drop] --> B{All transactions recognized?}
    B -- no --> I[Import group in the transaction import view]
    B -- yes --> C{Transaction may already exist?}
    C -- yes --> I
    C -- no --> D[Transactions are created]
```
{{% callout warning %}} 
If you have concerns about the data protection of the GT instance you are using, you should probably not use this variant. 
{{% /callout %}}

### Transaction limit during import
The [per-client transaction limit](../../../transaction/) is respected during import. As many positions as fit under the limit are imported. Transactions that have already been created are kept and are not rolled back. Positions that would exceed the limit are not imported and remain in the import list, so they can be imported later after existing transactions have been deleted. A notice informs you how many positions were not imported for this reason.

## Your documents for the GT project
There may not yet be any **import templates** for your **trading platform** in GT. You can create these yourself, see [Procedure for creating a PDF import template](../../../basedata/imptranstemplate). If you would like to leave this work to others, we would be grateful for your pseudonymized CSV and/or PDF documents. You can send these to us in accordance with the instructions on [Import transaction template](https://github.com/grafioschtrader/gt-import-transaction-template). 
Unfortunately only in German:
{{< youtube xzXmhcBHSHM >}}