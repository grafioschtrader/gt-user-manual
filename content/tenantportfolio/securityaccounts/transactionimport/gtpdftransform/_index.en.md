---
title: "GT-PDF-Transform"
date: 2026-12-30T12:00:00+01:00
draft: false
weight: 10
archetype: "default"
---
GT-PDF-Transform is an open source desktop **JavaFX application** that allows you to transform a variety of PDF files with the subsequent option of anonymization. For example, you can recursively read in all PDF files in a directory structure. The text lines that are not relevant for the import can then be removed in mass processing. If the majority of your securities transactions are available as PDF files, you can process them with GT-PDF-Transform and then import them into GT.

## Install GT-PDF-Transform
The GitHub repository [gt-pdf-transform](https://github.com/grafioschtrader/gt-pdf-transform) contains information on the installation and creation of **GT-PDF-Transform**.

## Transform for transaction import
GT-PDF-Transform is particularly suitable for the initial import, see [Transaction import](../.) and [Import of securities transaction as PDF](../../../../transaction/security).

### Data protection of the GT instance
The transaction import is mainly processed in the **back-end**. The **transformation** is sufficient if you have no concerns regarding the data protection of the **GT instance** you are using. Otherwise, anonymization or pseudonymization must also take place.

#### Anonymize and pseudonymize
When anonymizing, most of the personal lines are removed from the document after the transformation, as they are irrelevant for the successful transaction import. These lines are usually found at the beginning and end of a PDF document. The lines with personal texts that are located within the [readable area](../../../../basedata/imptranstemplate/createimptranstemplate/pdf/) should only be deleted with caution. This data should be pseudonymized as a precaution.

## Pseudonymization for the GT project
With GT-PDF-Transform, transformed and pseudonymized PDF documents can be made available to the version management [Import transaction template](https://github.com/grafioschtrader/gt-import-transaction-template) of the GT project on GitHub. The lines in the transformed PDF documents should not be deleted but **replaced** with **anonymized values** so that the document is **pseudonymized**. Please follow the instructions on [Import transaction template](https://github.com/grafioschtrader/gt-import-transaction-template).

The video **Data protection and pseudonymization**: 
Unfortunately only in German:
{{< youtube sn024iNnG_E >}}

## Preparing documents for an AI assistant
An [AI assistant]({{% relref "/intro/settings/ai/assistant#creating-an-import-template-with-an-assistant" %}}) can create an import template from a few documents. The text of the documents goes to the provider of the assistant. With GT-PDF-Transform you first remove your personal details from several documents at once:
1. Import some documents of the same trading platform, if possible one of each kind, that is buy, sell and dividend. If there are documents with a tax deduction or in a foreign currency, include one of those as well.
2. Remove name, address, account and custody account number and IBAN with **Remove text** or **Anonymize number**, see [step 3](#step-3-anonymize-and-pseudonymize). Personal lines at the beginning and end of the document may be dropped entirely. Leave the lines with the details of the transaction and the lines directly above and below them unchanged, and the ISIN as well.
3. Select each document once in the **Files** area and read through the text field on the right. The place of residence, the contact person at the bank, reference numbers and the header of the second page are easily overlooked. In some documents part of the address is on the same line as the date or the telephone number of the bank.
4. Mark the documents and export them to a text file with **Export marked PDF as text**.
5. Give this text file to the assistant and tell it the template group. Continue with [Creating an import template with an assistant]({{% relref "/intro/settings/ai/assistant#creating-an-import-template-with-an-assistant" %}}).

The text file contains all documents one after the other. GT, however, checks each document as its own text and at most five at a time. The assistant therefore has to split the file. It is best to say so in your request:
```
Create import templates in GT for the documents in this file. Each document starts
with a line of the form [number|file path]. Pass each document to GT unchanged
as its own text, at most five per check.
```
An import template created this way also reads the original PDF files, as long as it relies only on lines you have not changed. Verify this by importing one of the documents as a PDF.
### File path in the text file
Each document is preceded by a line with its number and the full path of the PDF file. If you load the text file into an import group with **Upload from GT Transform**, GT keeps the path with the import position. With **Copy file name to clipboard** in the context menu you can then find the document on your hard disk again, for example when looking for an error. The path is not needed to create an import template. If the assistant should not see it, for example because it contains your user name, shorten it to the file name in a copy of the file: `[1|Buy01.pdf]`.
{{% callout warning %}}
The file with the saved replacements contains your name and your account numbers in plain text. Do not pass it on, not even to the assistant. ISIN, quantities, prices and amounts remain in the documents, so the provider of the assistant sees them.
{{% /callout %}}

## Subdivision of the user interface
In addition to the **menu bar**, the user interface is divided into three areas: **Files**, **Replacement** and **PDF**. The menu bar also contains a **Help** entry that opens this online manual in your default browser.
- **Files**: The imported PDF documents are listed in a table. One PDF document per table row.
- **Replacement**: Text replacements are displayed in this table. The individual table cells can be edited.
- **PDF**: The transformed PDF document is displayed here according to the selection of **files**. The text field on the right shows the **transformed PDF with replacement**.

## General functionality
1. Starting GT-PDF-Transform
2. Import PDF documents with menu bar -> File -> "New PDF import".
   -   You can import individual PDF files or recursively import all PDF files in a directory structure.
   -   **Import directory**: There are additional input fields if this checkbox is selected, otherwise several selected files can be imported.
       - **Exclude file name patterns**: A regular expression can be specified for the exclusion of file names. For example, with the regular expression "(ver|sale)", all files containing "ver" or "sale" in the name are not imported.
       - **Include subdirectories**: With this option, the PDF documents are imported recursively from all subdirectories.
3. The explanations in this step depend on the purpose of the export. It is intended for **anonymizing and pseudonymizing**.
4. Select the files to be exported in the **Files area**.
5. Export the marked PDF files as text via the menu bar -> File -> "Export marked PDF as text"

**The basic video:**{{< youtube 5f3NuBP8\_T8 >}}

### Step 3: Anonymize and pseudonymize
As mentioned above, anonymization or pseudonymization should be used in certain constellations. In the left-hand **text field** of the **PDF** area, the "Remove text" function can be executed on a **selected text** using the context menu. This creates a new entry in the **Replacement** area. The result of this **replacement** can be viewed immediately in the right-hand **text field**. The **replacements** are applied to each individual document.

The context menu additionally offers the **"Anonymize number"** function. It is intended for the common case where a fixed label is followed by a **number that changes from document to document** (e.g. `Kontonummer 43332202` or `Unsere Referenz: 174634516`). Executed on a selection such as `Kontonummer 43332202`, it creates a **regular-expression** entry with the source text `Kontonummer \d+` and a target text that masks the digits (`Kontonummer 88888888`). Because the source matches the digits generically via `\d+`, the same rule anonymizes the corresponding number in **every** document and at **every** position where it occurs. The generated target text remains editable.

#### Edit replacement
The table rows in the **Replacement** area can be edited. A single click on the corresponding cell changes the value of the cell in the **selection box** or activates the **edit mode** for a **text input field**. The **Enter key** is used for the line break, so **Shift** + **Enter** **accepts** the **cell value** and ends editing. The use of [regular expressions](https://www.tutego.de/blog/javainsel/2018/09/einfuehrung-in-regulaere-ausdruecke-mit-der-java-api/) is possible.

The **Regular expression** checkbox marks a rule as a regular expression: when checked, the **source text** is interpreted as a search pattern (e.g. `\d+`) and the **target text** may use back-references such as `$1`. The "Anonymize number" function sets this checkbox automatically.

{{% callout info %}} 
For those familiar with the Java programming language, the replaceAll method is used for the replacement. As a result, **every** occurrence of a match is replaced in each document, not just the first. 
{{% /callout %}}

#### Save replacement
The content of the **Replacement** area can be saved for another session. The functions for saving and loading the replacement can be found under Menu bar -> File.
