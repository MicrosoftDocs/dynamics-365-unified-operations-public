---
title: KSeF numbers and collective identifiers (Payment UUID) in vendor payments for Poland (preview)
description: Learn how to set up and use KSeF numbers and KSeF collective identifiers (Payment UUID) in vendor payment journals for Poland in Microsoft Dynamics 365 Finance.
author: mukumarm
ms.author: mukumarm
ms.topic: how-to
ms.custom: 
  - bap-template
ms.date: 12/01/2026
ms.reviewer: twheeloc
ms.search.region: Poland
ms.search.validFrom: 2026-11-27
ms.search.form: AssetBook, AssetDepreciationGroup_W, AssetParameters, AssetPosting
ms.dyn365.ops.version: AX 10.0.50
---

# KSeF numbers and collective identifiers in vendor payments for Poland (preview)

[!include [banner](../../includes/banner.md)]
[!include [preview banner](../../includes/preview-banner.md)]

This article explains how to set up Microsoft Dynamics 365 Finance so that vendor payments for Poland carry the identifiers that the Polish National e-Invoicing System (Krajowy System e-Faktur [KSeF]) assigns to structured invoices. It also explains how to generate a KSeF collective identifier for a vendor payment that settles two or more invoices.

## Overview

When KSeF accepts a structured invoice, it assigns the invoice a unique *KSeF number*. KSeF can also generate a *collective identifier* (identyfikator zbiorczy) for a list of KSeF numbers. A collective identifier covers at least two structured invoices from the same seller, and you can use it in the payment reference (transfer title) when one payment settles several invoices.

Polish regulations require that, from January 1, 2027, payments for structured invoices between active VAT taxpayers include the KSeF number of the invoice, or a collective identifier when the payment covers more than one invoice. For the authoritative description of this requirement, see [KSeF number and collective identifier](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/numer-ksef-i-zbiorczy-identyfikator/) on the Ministry of Finance website.

In Finance, the following fields hold these identifiers:

| Field | Where | Contents |
|---|---|---|
| **Invoice UUID** | Posted vendor invoice (**Accounts payable** \> **Inquiries and reports** \> **Invoice** \> **Invoice journal**) | The KSeF number of the vendor invoice. |
| **Payment UUID** | Vendor payment journal line, **Payment** tab | The KSeF collective identifier that the Electronic invoicing service returns for the invoices that the payment settles. |

The collective identifier is generated through the Electronic invoicing service by using the **Polish collective identifier (PL)** Globalization feature. When you run **Generate Payment UUID** on a payment journal line, the system sends the KSeF numbers of the marked invoices to KSeF, and then automatically writes the returned collective identifier to the **Payment UUID** field.

<!-- PM TO CONFIRM: Behavior for a payment that settles a single invoice (is Payment UUID populated with the invoice's KSeF number?). The source repro guides cover only the multi-invoice collective-identifier scenario. -->

## Prerequisites

Before you begin, complete the following prerequisites:

- The primary address of the legal entity must be in Poland. For more information, see [Electronic invoicing for Poland](gs-e-invoicing-pol-get-started.md).
- Complete the common Electronic invoicing setup for Poland that's described in [Electronic invoicing for Poland](gs-e-invoicing-pol-get-started.md):
  - Install the Electronic invoicing add-in in Power Platform admin center.
  - Enable the **Electronic Invoicing integration** feature.
  - Configure the Azure Key Vault and the Key Vault parameters. The collective identifier requires the following key vault elements:
    - The secret that holds the shared access signature (SAS) token of the storage account.
    - The certificate of the **Authentication in KSeF system** type.
    - The secret for the client ID. The value must equal the taxpayer's tax identification number (NIP).
  - Successfully synchronize Finance with the Electronic invoicing service.
- The KSeF user that's associated with the authentication certificate must have a KSeF permission that allows it to work with collective identifiers.

> [!NOTE]
> The public key secret (**PolishPublicKey**) that's required to receive incoming invoices isn't required to generate collective identifiers.

> [!NOTE]
> If you only want to enter KSeF numbers on vendor invoices manually, you don't need the Azure, add-in, or service setup. That setup is required only to generate collective identifiers.

## Turn on the features

1. In Finance, go to **Workspaces** \> **Feature management**.
2. On the **All** tab, filter by **Name contains UUID**, and select **Payment UUID for supplier payments in Poland**. If the feature isn't listed, select **Check for updates**.
3. Select **Enable now**, review the terms, and then select **Enable**.
4. Make sure that the following features are also enabled:
   - **Electronic Invoicing integration**
   - **Electronic documents configuration per legal entities in Electronic Invoicing** (required if you scope the electronic document registration to a specific legal entity)
5. Close and reopen any open vendor payment journal pages so that the new fields and actions appear.

## Import the Polish collective identifier feature

1. Go to **Globalization Studio**, and select the **Electronic invoicing** tile.
2. Make sure that the provider filter includes **Microsoft**.
3. Import the latest version of the **Polish collective identifier (PL)** Globalization feature, together with its configurations. For more information, see [Import features from the repository](../../localizations/global/gs-e-invoicing-import-feature-global-repository.md).
4. Verify that the feature contains the **Get KSeF collective identifier** feature setup.

## Configure the collective identifier feature

1. Create a copy of the **Polish collective identifier (PL)** feature and select your configuration provider for it. For more information, see [Create a Globalization feature](../../localizations/global/gs-e-invoicing-create-new-globalization-feature.md).
2. On the **Versions** tab, verify that the **Draft** version is selected.
3. On the **Feature parameters** tab, specify the following parameters.

   | Parameter | Data type | Value |
   |---|---|---|
   | **EnvironmentName** | String | The KSeF environment: **Test**, **Demo**, or **Prod**. |
   | **PolishClientID** | Secret name | The client ID (NIP) secret that you created in the key vault. |
   | **PolishCertificate** | Certificate | The KSeF authentication certificate that you created in the key vault. |

   > [!IMPORTANT]
   > When you create the copy, the wizard might suggest a default value for the client ID. Verify that **PolishClientID** references the client ID secret and not another secret, such as the storage SAS token secret.
   >
   > For **PolishCertificate**, select the value from the lookup, and make sure that you select an entry of the **Certificate** type. Don't type the name manually.

4. On the **Setups** tab, select the **Get KSeF collective identifier** feature setup, and then select **Edit**.
5. Verify that the processing pipeline contains the **KSeF v2 Collective Identifier Generation** action with the following inputs: **KSeF Environment**, **KSeF Client ID**, **KSeF Certificate**, and **Invoice list**.
6. On the **Applicability rules** tab, make sure that the following clauses are combined with the **And** operator.

   | Field | Operator | Value |
   |---|---|---|
   | **CountryISOCode** | Equals | PL |
   | **LegalEntity** | Equals | The ID of your Polish legal entity |
   | **DocumentType** | Equals | VendorPaymentCollectiveIdentifier |

7. Select **Validate**, and make sure that you receive the **Validation is successful** message.
8. On the **Application setup** tab, verify the following values. Don't replace them with invoice mappings.

   | Setting | Value |
   |---|---|
   | **Table name** | Journal lines |
   | **Context configuration** | KSeF collective identifier model mapping (PL) |
   | **Context mapping** | KSeF vendor payment context (PL) |
   | **Electronic document configuration** | KSeF collective identifier model mapping (PL) |
   | **Electronic document mapping** | KSeF collective identifier mapping (PL) |

9. Select **Save**, and close the page.
10. Complete and deploy the feature. In the deployment dialog, set **Activate application setup** to **Yes** and **Deploy to the service** to **Yes**, and enter an effective date. For more information, 
see [Complete and deploy a Globalization feature](../../localizations/global/gs-e-invoicing-complete-publish-deploy-globalization-feature.md).

## Configure electronic document parameters

1. Go to **Organization administration** \> **Setup** \> **Electronic document parameters**.
2. On the **Electronic document** tab, find the **Journal lines** record that the deployment created, and verify that it uses the mappings from the previous section.
3. In the **Company** field, select your Polish legal entity. If you leave this field blank, the registration applies to all legal entities.
4. Select **Save**.

## Enter KSeF numbers on vendor invoices

Each vendor invoice that you want to include in a collective identifier must have its KSeF number in the **Invoice UUID** field. When you receive incoming invoices from KSeF, 
as described in [Receive incoming electronic invoices](gs-e-invoicing-pol-get-started.md), the system populates the KSeF number automatically. 

For a vendor invoice that already exists in Finance, you can enter the KSeF number manually:

1. In the KSeF portal, open the purchase invoice, and copy its full KSeF number. Don't use the supplier's invoice number or a truncated value.
2. In Finance, go to **Accounts payable** \> **Inquiries and reports** \> **Invoice** \> **Invoice journal**.
3. Filter by the vendor account, and select the invoice that matches the KSeF invoice. Make sure that the seller NIP, buyer NIP, supplier invoice number, invoice date, currency, and gross amount match.
4. Select **Invoice UUID**.
5. Paste the full KSeF number, and then select **OK**.
6. Select **Invoice UUID** again to confirm that the complete value is saved.

> [!NOTE]
> The **Invoice UUID** field might show only part of the number. Confirm the full value instead of relying on the visible text.
>
> Manually entering a KSeF number doesn't create, import, or post an invoice.

## Generate a collective identifier for a vendor payment

A collective identifier requires at least two posted, open invoices from the same vendor, each with its KSeF number in the **Invoice UUID** field.

1. Go to **Accounts payable** \> **Payments** \> **Vendor payment journal**, and create a journal.
2. Select **Lines**, and create a payment line for the vendor.
3. Select **Settle transactions**, and mark the invoices that the payment settles. Selecting a row isn't the same as marking it. Select each invoice, and then select **Mark selected**. Verify that the **Mark** check box is selected for each invoice before you select **OK**.
4. On the **List** tab, select the payment line.
5. Select **Generate Payment UUID**. Use Generate Payment UUID only when one payment settles two or more invoices. A collective identifier requires at least two posted, open invoices from the same vendor, each with its KSeF number in the Invoice UUID field.

   > [!NOTE]
   > When a vendor payment settles only one invoice, the system uses the invoice's **Invoice UUID** as the **Payment UUID**. You don't have to generate a collective identifier.

6. In the dialog, set **Resubmit documents** to **No** for the first submission. Optionally, on the **Run in the background** FastTab, set **Batch processing**.
7. Select **OK**. A message such as "1 documents were submitted" confirms that the request was sent. It doesn't confirm that processing is complete.
8. Go to **Organization administration** \> **Periodic** \> **Electronic documents** \> **Electronic document submission log**. Select the **Journal lines** document type, and find the submission for your payment line.
9. Wait until the submission status is **Completed**. The status might be **Scheduled** or **Executing** while the service processes the request. These states don't indicate a failure, and you don't have to resubmit the request.
10. Reopen the payment journal line. On the **Payment** tab, verify that the **Payment UUID** field contains the collective identifier.

You can then generate the payment file and post the payment as usual. <!-- PM TO CONFIRM: whether the Payment UUID is transferred automatically to the payment reference/transfer title in bank file formats, and which ER formats support it. -->

### What happens when the marked invoices change

If you change the settlement marks on a payment after a collective identifier is generated, the system clears the **Payment UUID** field. Generate a new collective identifier for the updated set of invoices. <!-- PM TO CONFIRM: invalidation behavior is supported and by design (observed in internal testing). -->

## Troubleshooting

| Issue | Resolution |
|---|---|
| **Generate Payment UUID** isn't shown. | Verify that the legal entity's primary address is in Poland, that the **Payment UUID for supplier payments in Poland** feature is enabled, and then reopen the page. |
| **Generate Payment UUID** is unavailable. | On the **List** tab, select the payment line. |
| Invoices aren't included in the request. | Make sure that the invoices are marked (not only selected) in **Settle transactions**, and that each invoice has a KSeF number in **Invoice UUID**. |
| The message "0 documents were submitted" appears. | The payment line might already have been submitted. Check the **Electronic document submission log** before you submit again. Use **Resubmit documents** only when you intend to resend. |
| Saving electronic document parameters returns "Failed to retrieve token" or "Unable to retrieve token". | Verify that the Electronic invoicing add-in is installed (not only enabled) in Power Platform admin center for the environment. Then save the parameters again. Don't reinstall an add-in that's already installed. |
| Validation fails with an error that the **ClientCertificate** action parameter value isn't deserializable. | On the **Feature parameters** tab, select **PolishCertificate** again from the lookup, and choose the **Certificate** type entry. Save, and validate again. |
| The submission is **Completed**, but **Payment UUID** is blank. | Verify that the submission belongs to the correct payment line, and that the application setup uses the mappings that are listed in this article. Don't enter the value manually. |
| A collective identifier can't be generated for one invoice. | A collective identifier requires at least two invoices from the same seller. |

## Additional resources

- [Electronic invoicing for Poland](gs-e-invoicing-pol-get-started.md)
- [Configure Azure resources for Electronic invoicing](../../localizations/global/gs-e-invoicing-set-up-azure-resources.md)
- [Work with Electronic document submission log]../../localizations/global/e-invoicing-submission-log.md)

