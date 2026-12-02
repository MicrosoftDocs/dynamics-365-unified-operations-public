---
title: Use the LATAM extension in vendor payments journals
description: Learn how to use payment methods in vendor payments, including prerequisites and a process for adding LATAM information to vendor payment journal lines.
author: Cpicon85
ms.author: v-cpicon
ms.topic: how-to
ms.date: 11/23/2026
ms.custom: bap-template
ms.reviewer: johnmichalak
---

# Use the LATAM extension in vendor payments journals

[!INCLUDE [banner](../../includes/banner.md)]

[!include [does not apply to](includes/does-not-apply-to.md)]

This article explains how to use the vendor payment process with the Latin American (LATAM) extension and the payment methods functionality in the vendor payment journal. The LATAM localization adds fields that you can use to provide extra data to represent payment methods according to the legislation of each country or region.

## Prerequisites

Before you complete the procedures in this article, make sure you meet the following prerequisites:

- Enable both the country/region-specific LATAM feature and the general LATAM feature.
- Create a document class for each payment method.

> [!NOTE]
> Payment proposals and Advanced bank reconciliation are not currently supported with LATAM localization enabled. To post vendor payments with LATAM information, follow the LATAM-specific process described in this article. To post bank expenses with LATAM information, please visit [Post bank expenses for Latin America](ltm-core-bank-expenses.md).

## Add LATAM information to vendor payment journal lines

1. Go to **Accounts payable** \> **Payments** \> **Vendor payment journal**.
1. On the Action Pane, select **New**.
1. In the **Name** field, select a vendor payment journal.
1. On the Action Pane, select **Lines**.
1. In the **Account** field, select a vendor account.
1. On the **LATAM** tab, in the **Document class Id** field, select **OP** as the document class ID for a payment order document.
1. Select **Settle transactions**, and then select the invoices that you want to pay to the vendor.

## Add information to the Payment method page

Use the **Payment method** page to select one or more payment methods for the same transaction. After you complete the **LATAM** tab on the vendor line, complete the following procedures for each payment method that you must use.

### Use a bank transfer

Follow these steps to select a bank transfer payment.

1. Go to **Accounts payable** \> **Payments** \> **Vendor payment journal**.
1. On the Action Pane, select **LATAM** \> **Payment methods**.
1. On the **Payment method** page, select **New**.
1. In the **Document class id.** field, select **TRB** as the document class ID for a bank transfer. For more information, see [Document classes for Latin America](ltm-core-document-class.md).
1. In the **Account number** field, select a bank account.
1. In the **Document number** field, enter the bank transfer number that the bank assigns. If the document class ID is configured as automatic, the number is automatically filled in.
1. Close the page, and review the information in the vendor payment journal before you post.

### Use your own checks

Follow these steps to record your own checks. Use the same steps for both current-date checks and deferred (postdated) checks, because the entry of values is similar for both types and has the same impact on the vendor account. Only the entry of additional data differs.

1. Go to **Accounts payable** \> **Payments** \> **Vendor payment journal**.
1. On the Action Pane, select **LATAM** \> **Payment methods**.
1. On the **Payment method** page, select **New**.
1. In the **Document class id.** field, select a document class ID that represents your company checks. For more information, see [Document classes for Latin America](ltm-core-document-class.md).
1. In the **Document Number** field, enter the check number. If numbering is configured as automatic, the check number is automatically assigned.
1. In the **Document Date** field, enter the date when the check was issued.
1. In the **Amount in Transaction Currency** field, enter the check amount.
1. In the **Exchange Rate** field, enter the exchange rate value. By default, if the currency isn't the base currency, the nearest exchange rate is assigned.
1. In the **Due Date** field, enter the expiration date of the postdated check.
1. Close the page, and review the information in the vendor payment journal before you post.

### Use checks that you receive from customers

1. Go to **Accounts payable** \> **Payments** \> **Vendor payment journal**.
1. On the Action Pane, select **LATAM** \> **Payment methods**.
1. On the **Payment method** page, select **Select payment media**.
1. On the **Select payment media** page, in the **Action** field, select **Exit action**.
1. In the **Document class Id** field, select a document class ID that represents the type of customer check.
1. Select one or more checks, and then close the page.

> [!NOTE]
> After you close the page, confirm the selection in the verification message.

When you select the checks, the system automatically creates lines on the **Payment method** page. The number of lines matches the number of selected checks.

[!INCLUDE[footer-include](../../../includes/footer-banner.md)]
