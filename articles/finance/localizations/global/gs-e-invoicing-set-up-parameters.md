---
title: Configure Electronic invoicing parameters
description: Learn how to set up the Electronic invoicing parameters in Globalization Studio, including a step-by-step overview for setting up electronic documents.
author: ilikond
ms.author: ikondratenko
ms.topic: how-to
ms.date: 11/30/2026
ms.custom: 
  - bap-template
ms.reviewer: johnmichalak
ms.search.validFrom: 2024-01-29
ms.dyn365.ops.version: 10.0.39
---

# Configure Electronic invoicing parameters

[!INCLUDE [banner](../../includes/banner.md)]

## Import ER configurations from the repository

To submit electronic documents to the Electronic invoicing service, you need to generate a message in Microsoft Dynamics 365 Finance or Dynamics 365 Supply Chain Management. This message must follow a unified structure that matches the structure of the Electronic reporting (ER) invoice model and metadata (*context*). Because ER generates the message, you can customize and flexibly adjust its structure.

Before you can submit documents to Electronic invoicing and process responses, you must import ER configurations from the repository and define them in parameters.

> [!NOTE]
> Most of the ER configurations mentioned in the following procedure are automatically imported when you import related Globalization features. For more information, see [Import features from the repository](../global/gs-e-invoicing-import-feature-global-repository.md). If you need to reimport configurations, use the following procedure.

To set up, adjust, or review electronic documents directly in your Finance or Supply Chain Management environment, follow these steps:

1. In the **Globalization Studio** workspace, select the **Electronic reporting** tile.
1. In the **Configuration providers** section, select the **Microsoft** configuration provider, and then select **Repositories**.
1. Select the repository of the **Dataverse** type, and then, on the Action Pane, select **Open**.
1. Import the following ER configurations:

    - **Customer invoice context model**
    - **Invoice model**
    - **Fiscal documents** (for Brazilian scenarios, if required)
    - **Retail channel data** (for Saudi Arabian retail-specific scenarios, if required)
    - **Invoices Communication Model** (for Malaysian and Indonesian batch submission scenarios, if required)
    - **Response message model**
    - **Invoice model mapping**
    - **Fiscal documents mapping** (for Brazilian scenarios, if required)
    - **Advance invoice model mapping** (for Polish scenarios, if required)
    - **Retail fiscal document mapping** (for Saudi Arabian retail-specific scenarios, if required)
    - **Pending vendor invoice model mapping** (for Danish responses scenarios, if required)
    - **Invoices communication model mapping (ID)** (for Indonesian batch submission scenarios, if required)
    - **Consolidated Invoice Model Mapping (MY)** (for Malaysian batch submission scenarios, if required)
    - **Invoice status model mapping** (for French lifecycle statuses scenarios, if required)
    - **AR response context** (for French lifecycle statuses scenarios, if required)
    - **AP response context** (for French lifecycle statuses scenarios, if required)

## Set up Electronic document parameters

1. Go to **Organization administration** \> **Setup** \> **Electronic document parameters**.
1. On the **Electronic document** tab, above the **Electronic reporting** grid, select **Add**.
1. Depending on the scenarios that you want to support, enter the following information in the grid, and then save your changes.

   | Table or view name | Document context | Electronic document model mapping | Features that it's required for |
   |------------|------------------|-----------------------------------|---------------------------------|
   | CustInvoiceJour | <p><b>Mapping name:</b> Customer invoice context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Customer Invoice</p><p><b>Configuration:</b> Invoice model mapping</p> | <ul><li>Austrian electronic invoices (AT)</li><li>Belgian electronic invoice (BE)</li><li>Danish electronic invoice (DK)</li><li>Egyptian electronic invoice (EG)</li><li>Estonian electronic invoice (EE)</li><li>Finish electronic invoice (FI)</li><li>French Chorus Pro submission (FR)</li><li>German electronic invoice (DE)</li><li>FatturaPA (IT)</li><li>Dutch electronic invoice (NL)</li><li>Norwegian electronic invoice (NO)</li><li>Polish electronic invoice (PL)</li><li>Spanish electronic invoice (ES)</li><li>PEPPOL electronic invoice</li><li>Saudi Arabian electronic invoice (SA)</li><li>Australian electronic invoice (AU)</li><li>New Zealand electronic invoice (NZ)</li><li>Malaysian electronic invoicing (MY)</li><li>Singaporean electronic invoice (SG)</li><li>UAE electronic invoice (AE)</li></ul> |
   | ProjInvoiceJour | <p><b>Mapping name:</b> Project invoice context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Project Invoice</p><p><b>Configuration:</b> Invoice model mapping</p> | <ul><li>Austrian electronic invoices (AT)</li><li>Belgian electronic invoice (BE)</li><li>Danish electronic invoice (DK)</li><li>Egyptian electronic invoice (EG)</li><li>Estonian electronic invoice (EE)</li><li>Finish electronic invoice (FI)</li><li>French Chorus Pro submission (FR)</li><li>German electronic invoice (DE)</li><li>FatturaPA (IT)</li><li>Dutch electronic invoice (NL)</li><li>Norwegian electronic invoice (NO)</li><li>Polish electronic invoice (PL)</li><li>Spanish electronic invoice (ES)</li><li>PEPPOL electronic invoice</li><li>Saudi Arabian electronic invoice (SA)</li><li>Australian electronic invoice (AU)</li><li>New Zealand electronic invoice (NZ)</li><li>Malaysian electronic invoicing (MY)</li><li>Singaporean electronic invoice (SG)</li><li>UAE electronic invoice (AE)</li></ul> |
   | CzCustAdvanceInvoiceTable | <p><b>Mapping name:</b> Advance invoice context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Advance invoice model mapping</p><p><b>Configuration:</b> Advance invoice model mapping</p> | Polish electronic invoice (PL) |
   | RetailTransactionFiscalTransDocumentView | <p><b>Mapping name:</b> Retail fiscal document context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Retail fiscal document</p><p><b>Configuration:</b> Retail fiscal document mapping</p> | Saudi Arabian electronic invoice (SA) |
   | VendInvoiceInfoTable | <p>**Mapping name:** Pending vendor invoice context</p><p>**Configuration:** Customer invoice context model</p> | <p>**Mapping name:**  Pending vendor invoice model mapping</p><p>**Configuration:** Pending vendor invoice model mapping</p> | <ul><li>Danish electronic invoice (DK)</li><li> Chilean electronic invoice (CL)</li></ul> |
   | LedgerJournalTrans | <p>**Mapping name:** Prepayment invoice context</p><p>**Configuration:** Customer invoice context model</p> | <p>**Mapping name:**  Customer prepayments</p><p>**Configuration:** Invoice model mapping</p> | Saudi Arabian Zatca submission (SA) |
   | VendInvoiceJour | <p><b>Mapping name:</b> Self invoice context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Self invoice</p><p><b>Configuration:</b> Self invoice model mapping</p> | Malaysian electronic invoicing (MY) |
   | <p>CustInvoiceJour</p><p>ProjInvoiceJour</p><p>(*In case of batch submission*)</p> | <p><b>Mapping name:</b> Batch submission</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Invoices communication model mapping (ID)</p><p><b>Configuration:</b> Invoices communication model mapping (ID)</p> | Indonesian electronic invoice (ID) |
   | <p>CustInvoiceJour</p><p>(*In case of batch submission*)</p> | <p><b>Mapping name:</b> Batch submission</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Consolidated Invoice Model Mapping (MY)</p><p><b>Configuration:</b> Consolidated Invoice Model Mapping (MY)</p> | Malaysian electronic invoicing (MY) |
   | LTMCustInvoiceJour | <p><b>Mapping name:</b> Customer invoice context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Customer E-Invoice</p><p><b>Configuration:</b> Invoice model mapping LATAM</p> | <ul><li>Chilean electronic invoice (CL)</li><li>Costa Rican electronic invoice (CR)</li><li>Panama electronic invoice (PA)</li><li>Uruguay electronic invoice (UY)</li></ul> |
   | LTMProjInvoiceJour | <p><b>Mapping name:</b> Project invoice context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Project E-Invoice</p><p><b>Configuration:</b> Invoice model mapping LATAM</p> | <ul><li>Chilean electronic invoice (CL)</li><li>Costa Rican electronic invoice (CR)</li><li>Panama electronic invoice (PA)</li><li>Uruguay electronic invoice (UY)</li></ul> |   
   | LTMCustPackingSlipJour | <p><b>Mapping name:</b> Customer Packing Slip context</p><p><b>Configuration:</b> Customer invoice context model</p> | <p><b>Mapping name:</b> Customer E-Invoice</p><p><b>Configuration:</b> Invoice model mapping LATAM</p> | Chilean electronic invoice (CL) |
   | CustInvoiceJournalDomesticB2B_FR | <p><b>Mapping name:</b> Customer invoice context</p><p><b>Configuration:</b> Customer invoice context model (FR)</p> | <p><b>Mapping name:</b> Customer Invoice </p><p><b>Configuration:</b> Invoice model mapping (FR)</p> | French electronic invoice (FR) |
   | ProjInvoiceJournalDomesticB2B_FR | <p><b>Mapping name:</b> Project invoice context</p><p><b>Configuration:</b> Customer invoice context model (FR)</p> | <p><b>Mapping name:</b> Project Invoice</p><p><b>Configuration:</b> Invoice model mapping (FR)</p> | French electronic invoice (FR) |
   | BusinessDocumentApplicationARResponseView | <p><b>Mapping name:</b> Data channel context</p><p><b>Configuration:</b> AR response context</p> | <p><b>Mapping name:</b> Customer Invoice status</p><p><b>Configuration:</b> Invoice status model mapping</p> | French electronic invoice status (FR) |
   | BusinessDocumentApplicationAPResponseView | <p><b>Mapping name:</b> Data channel context</p><p><b>Configuration:</b> AP response context</p> | <p><b>Mapping name:</b> Vendor Invoice status</p><p><b>Configuration:</b> Invoice status model mapping</p> | French electronic invoice status (FR) |

If you derive a configuration from the configuration that's mentioned in the preceding table, define the new configuration.

> [!NOTE]
> By default, configured Electronic document parameters apply to all legal entities. To activate a configuration for specific legal entities, enable the **Electronic documents configuration per legal entities** feature in Feature management. For more information, see [Feature management overview](../../../fin-ops-core/fin-ops/get-started/feature-management/feature-management-overview.md).

To set up the rules to process responses from the Electronic Invoicing service, and to update Finance and Supply Chain Management data based on invoices that are processed by the service, set up response types. In most scenarios, this setup is country/region-specific. Therefore, we recommend that you follow the country/region-specific instructions. For more information, see [Availability of Electronic Invoicing Service features by country or region](e-invoicing-country-specific-availability.md).

## Create a Key Vault reference

1. On the **Electronic document parameters** page, on the **Electronic Invoicing** tab, on the **Key Vault settings** FastTab, select **Key Vault parameters**.
1. On the **Key Vault parameters** page, select **New** to create a Key Vault reference.
1. In the **Name** field, enter the name of the Key Vault reference.
1. In the **Description** field, enter a description.
1. In the **Key Vault URI** field, paste the Key Vault URI from the key vault (`https://<your key vault>.vault.azure.net/`). For more information, see [Create an Azure Key Vault in the Azure portal](gs-e-invoicing-create-azure-key-vault-azure-portal.md).
1. In the **Certificates** section, select **Add**.
1. In the **Name** field, enter the name of the storage account secret or certificate. This name should match the name of the Key Vault secret that holds the shared access signature (SAS) token of the storage account. For more information, see [Create an Azure storage account in the Azure portal](gs-e-invoicing-create-azure-storage-account-azure-portal.md).
1. In the **Description** field, enter a description.
1. In the **Type** field, select either **Secret** or **Certificate**, depending on what you're configuring.

    > [!NOTE]
    > In some scenarios, you must use public certificates that have the .cer file name extension. However, Key Vault doesn't support importing and storing certificates of this type as Key Vault certificates. In these scenarios, save the .cer file as a Base-64-encoded X.509 (.CER) string. Then, in a Key Vault secret, store the string that appears between the **BEGIN CERTIFICATE** line and the **END CERTIFICATE** line in the file. In the service environment, you should still create a reference to the Key Vault record and set the **Type** field to **Certificate**.
    >
    > Alternatively, use the following PowerShell script to generate a Base-64 string of the .cer certificate file.
    >
    > ```powershell
    > $FilePath = ''
    > $Cer = New-Object -TypeName System.Security.Cryptography.X509Certificates.X509Certificate2($FilePath)
    > $BinCert = $Cer.GetRawCertData()
    > $Base64Cert = [System.Convert]::ToBase64String($BinCert)
    > echo $Base64Cert
    > ```

1. If your specific scenarios require a chain of certificates to apply digital signatures or establish a secure (Secure Sockets Layer \[SSL\]) connection to external web services, create a chain of certificates where the certificates are in the following order: *Root certificates* \> *Intermediate certificates* \> *End-user certificates*. Root certificate authorities (CAs) are a trusted source of certificates. Intermediate CA certificates are bridges that link the end-user certificates to the root CA certificates. To create and set up a chain of certificates, follow these steps:

    1. On the Action Pane, select **Chain of certificates**.
    1. Select **New** to create a chain of certificates.
    1. In the **Name** field, enter the name of the chain of certificates.
    1. In the **Description** field, enter a description.
    1. In the **Certificates** section, select **Add** to add a certificate to the chain.
    1. Use the **Up** or **Down** button to change the position of the certificate in the chain. Keep the CA root certificate at the top of the list and the end-user certificate at the bottom.
    1. Save the data, and close the **Chain of certificates** page.

1. Save the data, and close the **Key Vault parameters** page.
1. In the **Key Vault** field, select the key vault that you created in previous steps.
1. In the **Storage SAS token secret** field, select the name of the storage account secret that must be used to authenticate access to the storage account.

### Configure number sequences

If your scenarios require number sequences, such as in file names, use number sequences that work across globalization features or number sequences for a specific globalization feature. After you define a number sequence, use it in variables and processing pipelines. To track the use of a number sequence, check the **Current Value** field and the selected **In use** checkbox on the **Number sequences** FastTab on the **Electronic Invoicing** tab of the **Electronic document parameters** page.

To create a number sequence, select **New** on the **Number sequences** FastTab. Then enter a name and description.

To delete a number sequence, select **Delete**.

## Inactivate legacy Electronic invoicing functionality

To deactivate old (legacy) ER functionality for some features, and to activate additional functionality in Finance and Supply Chain Management for some country/region-specific scenarios, enable the corresponding feature on the **Features** tab of the **Electronic document parameters** page.

When you enable a feature in the list, the legacy functionality is deactivated for the corresponding country or region and feature name.
