---
title: Use Copilot in Dynamics 365 ERP apps (preview)
description: Learn how to open Copilot in Dynamics 365 ERP apps, ask about your data, write prompts, check answers, change records, and share feedback.
author: jkhaira7
ms.author: jkhaira
ms.topic: how-to
ms.date: 12/08/2026
ms.custom: bap-template
ms.reviewer: johnmichalak
ms.collection:
  - bap-ai-copilot
ms.search.region: Global
ai-usage: ai-assisted
---

# Use Copilot in Dynamics 365 ERP apps (preview)

> [!IMPORTANT]
> This is a preview feature. Preview features aren't meant for production use and might have restricted functionality. These features are subject to [supplemental terms of use](https://learn.microsoft.com/en-us/legal/microsoft-365/supplemental-terms), and are available before an official release so customers can get early access and provide feedback. Use this feature only in sandbox environments.

Copilot in Dynamics 365 ERP apps puts a Microsoft 365 Copilot chat pane inside your finance and operations apps. From the pane, you can ask questions about your enterprise resource planning (ERP) data in plain language, without leaving the page you're working on.

The pane runs the **Dynamics 365 ERP apps** agent. The same agent is also available in the Microsoft 365 Copilot app. Because the pane opens next to your work, Copilot knows which page and record you have open. You can ask about "this customer" or "this order" instead of typing an ID.

## Where you can access Copilot

Copilot in Dynamics 365 ERP apps doesn't replace any existing functionality. The existing Copilot sidecar is available as **App Chat** in the switcher that opens when you select **Copilot**.

> [!NOTE]
> The Dynamics 365 ERP apps plugin for Copilot Cowork is a different experience. The plugin connects Copilot Cowork to your ERP data so you can run multistep work across ERP, email, and documents. Learn more in [Use Copilot Cowork with Dynamics 365 ERP](use-copilot-cowork-erp.md).

## Before you start

Your administrator must [turn on Copilot in Dynamics 365 ERP apps](../../dev-itpro/copilot/copilot-erp-enable.md). You need permission to access the records you ask about and to make any changes you request.

## Open Copilot

1. Open a page in your finance and operations app.
2. Select **Copilot** near the upper-right corner of the page to open the switcher.

   :::image type="content" source="media/copilot-erp-button.png" alt-text="Screenshot of the Copilot button in the finance and operations apps toolbar.":::

3. Select **M365 Copilot**.

   :::image type="content" source="media/copilot-erp-switcher.png" alt-text="Screenshot of the open Copilot switcher showing the M365 Copilot and App Chat options.":::

4. The Copilot pane opens on the right side of the page with the **Dynamics 365 ERP apps** agent selected.

You can expand or collapse the pane as you work.

To get help with how to use the app, select **Copilot** > **App Chat** instead. Learn more in [Generative help and guidance with Copilot](copilot-generative-help.md).

## What you can do

Use Copilot in Dynamics 365 ERP apps to:

- **Look up records.** For example, get the contact details for the customer on the current page, or show the open sales orders for that customer.
- **Analyze lists of records.** For example, group open production orders by delivery month and status, or find purchase orders where the confirmed receipt date is later than the requested date.
- **Summarize ERP data** with totals and groupings that you would otherwise build with manual queries and exports.
- **Add, update, or remove records.** For example, create a purchase requisition by describing your request in plain language. Copilot asks you to allow each change before it makes it.

Copilot shows only data that you already have permission to see in finance and operations apps.


## Ask about the record on your page

When you open Copilot from a page, the app passes the page and the selected record to Copilot. You can refer to that record without typing its ID.

1. Open a list or record. For example, go to **Accounts receivable** > **Customers** > **All customers**, and select a customer.
2. In the Copilot pane, enter: *Get me the contact details for this customer.*
3. Follow up in the same conversation: *Show me this customer's open sales orders.*

> [!NOTE]
> Page context is available only in the pane inside finance and operations apps. When you use the same agent in the Microsoft 365 Copilot app, name the record in your prompt, for example *Show the contact details for customer US-001.*

## Ask questions across records

You can also ask questions that aren't about one record. For example:

- *Analyze all 2026 production orders that aren't finished, grouped by delivery month and status. Summarize revenue from the related sales orders by customer.*
- *Which purchase orders in USMF have a confirmed receipt date later than the requested receipt date?*

If your organization has more than one legal entity, include the company in your prompt.


## Create, update, and delete records

You can ask Copilot to make changes in finance and operations apps for you. For example, Copilot can create a purchase requisition, change a value on a customer record, or delete a record that you no longer need.

Copilot makes each change as you. It uses your security roles, and the app's business logic, validations, and workflows still apply. Copilot can't make a change that you can't make in the app yourself.

### How Copilot makes changes

Copilot connects to your environment through the Dynamics 365 ERP MCP server. Learn more in [Use Model Context Protocol for finance and operations apps](../../dev-itpro/copilot/copilot-mcp.md).

### Review and allow changes

Copilot asks for your permission before it changes data. Before you allow a change, check:

- The record ID and the legal entity.
- Each field and value that Copilot will set.
- Dates. Copilot sends dates in year-month-day format, such as 2026-12-08, regardless of your language settings.

If anything is wrong, decline the change and correct your prompt.

> [!IMPORTANT]
> Copilot can choose the wrong record or value, even when your security roles allow the change. Review every change before you allow it, and check the result in the app.

### Create a record

1. Open the page for the type of record you want to create. For example, go to **Procurement and sourcing** > **Purchase requisitions** > **All purchase requisitions**.
2. In the Copilot pane, describe the record and include the values it needs. For example: *Create a purchase requisition in USMF for 10 units of item [item number], needed by 2026-12-15.*
3. If Copilot asks for missing values, answer in the same conversation.
4. Review the change, and then allow it.
5. Copilot returns the ID of the new record. Open the record to check it.

For records that have lines, such as orders and journals, Copilot creates the header first and then adds the lines in separate steps. If a step fails, ask Copilot to show what it already created before you try again, so you don't create duplicate records.

### Update a record

Replace the bracketed values in the following prompts with your customer ID, legal entity, and the currency used for the existing credit limit.

1. Open the record you want to change. For example, go to **Accounts receivable** > **Customers** > **All customers**, and select a customer.
2. Ask Copilot for the current value and currency: *What is the credit limit and its currency for customer [customer ID] in legal entity [legal entity]?*
3. Ask for the change: *Change the credit limit for customer [customer ID] in legal entity [legal entity] to 50,000 [currency].*
4. Review the change, and then allow it.
5. If the page doesn't show the new value, refresh the page.

To update several records, name each record, for example *Set the delivery terms to FOB on sales orders [order 1], [order 2], and [order 3] in USMF.* Start with a few records, and check the results before you ask for more.

### Delete a record

1. Name the record and legal entity exactly. For example: *Delete purchase requisition [requisition ID] in USMF.*
2. Check the record ID and legal entity in the confirmation, and then allow the change.
3. Search for the record in the app to confirm that it's deleted.

Copilot follows the same delete rules as the app. If a record can't be deleted, for example because of its status or related transactions, the delete fails and Copilot shows the message from the app.

> [!CAUTION]
> You can't undo a delete from Copilot. Make sure you have the right record before you allow the change.

### What Copilot can't change

| Area | Details |
| --- | --- |
| **Records outside your permissions** | Copilot can change only the records, fields, and actions that your security roles allow. |
| **System administration pages** | Copilot can't use pages such as **Feature management**, **Users**, **User groups**, and security configuration pages. |
| **Some field types** | Copilot can't set values in some controls, such as calendar, radio button, time, HTML editor, image, and custom controls. Make these changes in the app. |
| **Attachments** | Copilot can't add attachments to records from the Copilot pane. |
| **Servicing windows** | Changes fail while your environment is unavailable, such as during servicing. Try again after servicing ends. |

## Write effective prompts

Copilot answers best when your prompt names what to look at, how to filter it, and what to return.

> [!NOTE]
> The preview is available across finance and operations apps, but Microsoft tuned and measured it first on procure-to-pay: from purchase requisition through purchase order, product receipt, and vendor invoice. Evaluation coverage is deepest in these processes today, so expect the strongest results there.

### Tips

| Tip | Why it helps | Example |
| --- | --- | --- |
| **Start from the right page** | Copilot gets the record you have open, so you can say "this" | On a vendor page: *What are this vendor's open invoices?* |
| **Name the legal entity** | Many environments have several companies | *...in USMF* |
| **Use business terms** | Copilot understands finance and operations terms | *sales order*, *vendor invoice*, *customer credit limit* |
| **Set filters and time ranges** | Narrows the records Copilot reads | *created in 2026, excluding finished orders* |
| **Say how to shape the answer** | Gets you a summary you can use | *grouped by month and status, with totals* |
| **Build in steps** | Follow-up prompts keep context | *Now show only customers in Germany.* |

### What to avoid

- **Vague change requests.** When you ask Copilot to create, update, or delete a record, name the record ID, legal entity, and values. Learn more in [Create, update, and delete records](#create-update-and-delete-records).
- **Very broad lists.** Long lists are hard to read in chat and might be shortened. Add filters or ask for a summary.
- **Questions about documents outside the app.** Copilot doesn't search your organization's SharePoint documentation in this preview.

## Known limitations

This preview has the following limitations. Microsoft updates this list as limitations are resolved.

| Area | Limitation | What to do |
| --- | --- | --- |
| **List size** | List answers might return a limited number of rows. | Add filters, or ask for a summary or totals instead of a full list. |
| **Response time** | Some answers take longer than expected, especially for analysis across many records. | Narrow the prompt. If a response is slow, select thumbs down. |
| **Knowledge sources** | Copilot in Dynamics 365 ERP apps can't yet search your own SharePoint documentation, such as guides for custom modules. | Use Microsoft 365 Copilot or another agent for document questions. |
| **Page context** | Page context is available only in the pane inside finance and operations apps. | In Microsoft 365 Copilot, name the record and legal entity in your prompt. |
| **Other agents** | Other agents that you use don't receive ERP data unless they're built to. | Switch back to **Dynamics 365 ERP apps** for ERP questions. |

For access requirements, see [Turn on Copilot in Dynamics 365 ERP apps](../../dev-itpro/copilot/copilot-erp-enable.md).

## Share feedback

Your feedback helps improve answers during the preview.

- Select thumbs up on answers that are correct and useful.
- Select thumbs down on answers that are wrong, incomplete, slow, or that fail.
- In your feedback, describe what you expected and what was missing or wrong.

## Related information

- [Turn on Copilot in Dynamics 365 ERP apps](../../dev-itpro/copilot/copilot-erp-enable.md)
- [Responsible AI FAQ for Copilot in Dynamics 365 ERP apps](copilot-erp-rai-faq.md)
- [Use Model Context Protocol for finance and operations apps](../../dev-itpro/copilot/copilot-mcp.md)
