---
title: "Import transaction template"
date: 2026-12-29T12:00:00+01:00
draft: false
weight: 35
archetype: "default"
---

Most trading platforms offer an export function for transactions. The result of this export can possibly be imported into GT. As each trading platform implements its own **document** design, one or more **import templates** must be created in GT according to these documents. GT can process the two document types **PDF** and **CSV**.

{{% callout note %}} 
GT's aim with these import templates is to generalize the transaction import as much as possible. This avoids many specific implementations per trading platform. In addition, a document change of the trading platform only leads to an update of GT in a few cases, which is very useful for the user and software developer. 
{{% /callout %}}

{{% callout style="info" title="«Grafioschtrader» template group" %}}
Besides the template groups for trading platforms, there is a **unique** template group «**Grafioschtrader**» delivered with GT. It contains the templates to read back GT's own exports, the CSV export of the transactions and the transaction receipts. This template group should neither be edited nor created a second time, see [Grafioschtrader import](../../tenantportfolio/securityaccounts/transactionimport/grafioschtrader/). Before the clients can use it, an **administrator** has to designate it once for that purpose: select the template group and choose **Use as Grafioschtrader template set** from the context menu. That choice applies to the whole installation; the individual client then only decides whether it wants to use the templates, see [Client](../../tenantportfolio/client/).
{{% /callout %}}
## Purpose of the import template group
There can be one or more import templates for a trading platform, so these are kept in a **template group**.

## Template group properties
- **Template group name**: Name of the template group.
- **Transaction implementation**: In some cases, the processing of **PDF/CSV documents** requires a **special transaction import implementation** in the **back-end**. In most cases, the general import function implemented in GT with the corresponding import templates is sufficient for processing the transaction documents of a trading platform. In all other cases, an import function must be implemented in GT.

## Create and edit template group
An **import template group** is created, edited and deleted in the main area in the "**Import template group**" view.
- **Delete import template group**: This menu item only becomes active if no import templates for this template group exist.

## Rights to the import templates
The rights to an import template depend on its **template group**, because every template affects all imports of this group. Whoever created the template group may create, edit, upload and delete import templates in it. **Administrators** and **privileged users** may do so in every template group. It does not matter who created an individual template.

In the template group of another user, saving creates a **data change request**. This also applies to a **new** import template: it only appears in the table and is only used for imports once the owner of the template group, an administrator or a privileged user has accepted the request. The recipient can adjust the template before accepting it. You cannot delete an import template in a template group of another user.

{{% callout style="tip" title="Working without approval" %}}
Create your own template group if you want to create and try out import templates without approval. For the import to use them, the **trading platform plan** of your securities account must refer to this template group.
{{% /callout %}}

## Functions on selected view Import template group
There is additional functionality in addition to editing the template group. These functions support the creation of import templates. 
Unfortunately only in German:
{{< youtube DXVgkHk1qc4 >}}

### Export and import of import templates
The **import templates** can be exported or imported. The [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) project on **GitHub** is intended for exchanging import templates. You may find the import templates for your trading platform there. If you want to make your self-created import templates available to the public, you can export them and add them to this project.

{{% callout style="info" title="File name and uniqueness" %}}
The properties Category, Language, Template, Document type and Valid from are used for the export and import of import templates. The combination of these four properties is unique. In addition, the file name of an import template is generated from these properties.
{{% /callout %}}

When you drag files onto the area **Template files here**, GT then reports exactly one result for each file:
- **Successfully created** and **Successfully updated** only occur in template groups that you may edit. These templates are saved.
- **Data change requests for new templates** and **Data change requests for existing templates** are created in the template group of another user. GT enters the file name as the reason.
- **Unchanged** means that the template in GT already has the same content or that you have already submitted the same data change request. GT then saves nothing.
- **Error in Filename** and **Content error** count the skipped files. The others are processed nevertheless.

For users with limits, every saved template and every data change request counts towards the daily limit. Once it is used up, the upload stops with a message, and the files already processed remain saved. Simply upload all files again the next day: those already done then count as unchanged and do not use up the limit.

### Update the included import templates
The import templates of the trading platforms that GT includes in a new installation are as of 1 May 2021. An update of GT does not change them. As an administrator, you add newer versions yourself:
1. Download the [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) project as a ZIP file and unpack it. Each trading platform has its own folder, with the templates in the subfolder `template` or `templates`.
2. In GT, select the group of your trading platform under **Import template set**. If it is missing, create the group first.
3. Drag the files with the extension `.tmpl` onto the area **Template files here**. Select the files themselves, not the folder, and leave the file names unchanged.

GT then reports how many templates were created and updated and how many are unchanged. If category, document type, valid from and language match an existing template, that template is overwritten. All other templates of the group are kept, even if they no longer exist in the project.
{{% callout warning %}}
If you have adapted an included template yourself, your change is lost when it is overwritten. Export your import templates beforehand.
{{% /callout %}}

### Transform PDF to text
This function allows you to transform a PDF document to text so that it can be used for other functions. 
{{% callout warning %}} 
The transformation of the PDF document to text takes place in the **back-end**. If you have concerns about the data protection of the GT instance you are using, you should probably not use this function. 
{{% /callout %}}

### Create and edit import template
- Create an **import template** via the **context menu**.
- Edit an **import template** via the **context menu** when **an import template is selected**.
- Delete an **import template** via the **context menu** when **an import template is selected**.

### What GT checks when saving
GT only saves an import template that can work and otherwise names the error. This applies to the dialog and to uploading. A template is refused, for example, if a field name or a configuration is unknown, if a transaction type, a date format or a regular expression is invalid, or if a mandatory field is missing in a PDF template: date, transaction type, account currency and total amount. These fields must not be marked as optional either.

Templates that are already saved and break one of these rules but still read documents remain in use. You have to correct the error the next time you edit them. The import leaves out a PDF template that cannot be executed at all.

### Check import templates with PDF as text
This function can be used to check a text created with the "**Transform PDF to text**" function for correct recognition. There are two fundamentally different results:

- **Document recognized**: The text or document was recognized, i.e. an import template could be found whose mandatory fields were filled with a field value.
- **Document not recognized**: There is a tabular view with all **import templates** in the **template group**. The last successfully recognized **field** per **import template** is displayed.

If the quantity or the total amount is missing in the document, GT does not show a calculated amount. A text may have at most 20,000 characters.

## Properties and table columns
The "PDF/CSV template" property is by far the most complicated input field in GT and is described in detail in the [Import transaction template](./createimptranstemplate/) chapter. The **purpose of the template** property is a free text that describes the purpose of the template for the **user**. The other four properties must be unique per **template group**, as they form the key when **importing** an **import template**. If the property values are congruent, the existing template is overwritten, otherwise a new import template is created.
- **Category**: The category best describes the purpose of the import template for the **system**.
- **Document type**: This specification defines whether it is a template for CSV or PDF documents.
- **Valid since**: The first day on which the trading platform uses this document design. The date only decides if several PDF templates match the same document: GT then takes the most recent one that is already valid on the day of the document. If only one template matches, GT uses it regardless of the date. If the trading platform changes its design, keep the old template and create a new one with the new date.
- **Template language:** This is the language of the template. The import templates work with anchor points and these are often fixed to **static texts** in the **document**.

## Procedure for creating a PDF import template
If you have connected an AI assistant to GT, it can draft and check the template for you, see [Creating an import template with an assistant]({{% relref "/intro/settings/ai/assistant#creating-an-import-template-with-an-assistant" %}}). To do it by hand, proceed as follows.

If there are already **import templates** in the **template group**, you should first check whether an existing import template can be generalized. PDF documents from the purchase and sale of instruments are often very similar and can be handled with a single **import template**. An import template can be created interactively as follows:
1. Double login to GT. The first (**S1**) session for creating the import template and the second (**S2**) for checking it. Then select the **Import template group** view in both sessions.
2. **S1/S2**: Select the corresponding template group or create the template group in one of the sessions. In the other session, selecting the **import template group** again forces the loading of the template group just created.
3. **S1**: Convert the **PDF document** to be processed into text using the "**Transform PDF to text**" function.
4. **S2**: Trigger the "**Check templates with PDF as text**" function and copy the document available as text into the "**PDF form as text**" input field.
   - If you want to publish the import template, certain text sections in the transformed text should also be anonymized. This certainly includes the address and any numbers or text referencing your account and/or securities account.
5. **S1**: Trigger the "**Create import template**" function and copy the document available as text into the "**PDF/CSV template**" input field of the dialog.
6. **S1**: Fill in the **Category** etc. input fields as described above.
7. **S1**: In the text of the **PDF/CSV template** input field, replace the values to be read with the corresponding fields, see [Import transaction template](./createimptranstemplate/).
8. **S1**: Save import template.
9. **S2**: Press the "**Check templates with PDF as text**" button. According to the result, the import template must be edited again in S1 by repeating **steps 7-9**.

Unfortunately only in German:
{{< youtube YB8ZcY35tY4 >}}

### Publish the import template
You can help GT by publishing the import template you have created via the GitHub [gt-import-transaction-template](https://github.com/grafioschtrader/gt-import-transaction-template) project. For example, follow the instructions of ["Send us your PDF or CSV documents with or without import templates](https://github.com/grafioschtrader/gt-import-transaction-template)." 

Unfortunately only in German:
{{< youtube MhRXGeNBe1A >}}
