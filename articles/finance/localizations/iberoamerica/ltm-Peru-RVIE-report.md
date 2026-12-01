---
title: Configure printing for the Electronic Sales and Income Registry (RVIE) report for Peru
description: Learn how to configure printing for the Electronic Sales and Income Registry (RVIE) report for Peru in Microsoft Dynamics 365 Finance.
author: MatiasPizmeny01
ms.date: 12/01/2026
ms.topic: how-to
ms.custom: bap-template
ms.reviewer: johnmichalak
ms.author: v-mpizmeny
---
# Configure printing for the Electronic Sales and Income Registry (RVIE) report for Peru

[!INCLUDE [banner](../../includes/banner.md)]

This article explains how to configure printing for the Electronic Sales and Income Registry (RVIE) report for Peru in Microsoft Dynamics 365 Finance including the Excel output of annex 5.

The RVIE report in Peru is a record of sales and income. It's used to modify proposed reports by the National Superintendency of Customs and Tax Administration (SUNAT). The RVIE report includes annexes 2, 3, and 5.

## Prerequisites

Before completing the procedures in this article, ensure the following prerequisites are met:

- Enable both the country/region-specific Latin American (LATAM) feature for Peru and the general LATAM feature.
- Set the company's address to Peru.
- Download the specific report configurations from the Dataverse configuration repository:

| Element |                    Format name                    |
|:-------:|:-------------------------------------------------:|
| Model   | :::no-loc text="LTM Tax Report":::|
| Mapping | :::no-loc text="LTM Tax Report mapping":::|
| Format  | :::no-loc text="RVIE-ANEXO 2":::|
| Format  | :::no-loc text="RVIE-ANEXO 3":::|
| Format  | :::no-loc text="RVIE-ANEXO 5":::|
| Format  | :::no-loc text="Sales Register PE":::|

Learn more in [Import Electronic reporting (ER) configurations from Dataverse](../global/workspace/gsw-import-er-config-dataverse.md).
- Configure the Electronic reporting (ER) parameters. Learn more in [Configure the Electronic reporting (ER) framework](../../../fin-ops-core/dev-itpro/analytics/electronic-reporting-er-configure-parameters.md).

> [!NOTE]
> The Excel output files are intended for internal control and validation purposes only.

## Additional configuration required for RVIE annex reports including the Excel output

- You must create a SUNAT tax application code to use on the report. Learn more in [Tax application for Latin America](ltm-core-tax-application.md).
- When you configure document classes for sales invoices, debit notes, and credit notes, the tax application code must be set according to SUNAT table 3, "Types of Payment Receipts or Documents."
- You can associate debit notes and credit notes with invoices through the source document as required.

    1. In Dynamics 365 Finance, go to **Accounts receivable** \> **Inquiries and reports** \> **Invoice** \> **Invoice journal**.
    1. On the FastTab for the desired transaction, select **LATAM** \> **Source Documents**.
    1. Select **New**.
    1. Add the required record.

- Set up the tax application code of the tax ID types that are used with the codes from SUNAT table 1. Learn more in [Tax ID types for Latin America](ltm-core-tax-id-type.md).
- When you create a person of the **Person** type, you can use the **Phonetic last name** field to add a second last name as required.
- Go to **General ledger** \> **Currencies** \> **Currencies**, and complete the currency tax application code with the appropriate three-letter code from SUNAT table 2, "Currency Type."

## Configure application-specific parameters for the RVIE annex reports including the Excel output

To configure application-specific parameters for an RVIE report, follow these steps:

1. In Finance, go to **Organization administration** \> **Workspaces**, and select **Reporting configurations**.
1. In the **LTM Tax report** group, for each format that is listed in the [Prerequisites](#prerequisites) section, on the Action Pane, on the **Configurations** tab, in the **Application specific parameters** group, select **Setup**.
1. On the **Application specific parameters** page, on the **Lookups** FastTab, select **CustomerInvoiceIsApplicable**.
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **Yes**.
1. In the **Document classification Id (VoucherClassId)** field, select all document classes that are required for customer transactions.
1. To ensure that the report shows the transactions that meet the configured conditions, set all the **Lookup result** fields as **No**, and specify **Blank** and **Non-blank** conditions.
1. On the **Lookups** FastTab, select **TaxType**.
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **IGV / IPM**.
1. In the **Tax code** field, select **General Sales Tax or Municipal Promotion Tax code**.
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **BIA**.
1. In the **Tax code** field, select the tax code that is configured for "Taxable base."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **ME**.
1. In the **Tax code** field, select the tax code that is configured for "Exempt amount."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **MI**.
1. In the **Tax code** field, select the tax code that is configured for "Non-taxable amount."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **OT**.
1. In the **Tax code** field, select the tax code that is configured for "Other taxes."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **IVAP**.
1. In the **Tax code** field, select the tax code that is configured for "Tax on sales of polished rice."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **ISC**.
1. In the **Tax code** field, select the tax code that is configured for "Selective Consumption Tax."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **ICPB**.
1. In the **Tax code** field, select the tax code that is configured for "Tax on consumption of plastic bottles."
1. On the **Conditions** FastTab, select **Add**.
1. In the **Lookup result** field, select **VFE**.
1. In the **Tax code** field, select the tax code that is configured for "Invoiced export value."
1. To ensure that the report shows the transactions that meet the configured conditions, set all the **Lookup result** fields as **NotApplicable**, and specify **Blank** and **Non-blank** conditions.

## Generate an RVIE annex report

To generate any RVIE annex report, follow these steps:

1. In Finance, go to **Tax** \> **Inquiries and reports** \> **LATAM** \> **Tax reporting**.
1. In the **Format mapping** field, select a value listed in the [Prerequisites](#prerequisites) section.
1. Select **OK**.
1. In the **Tax application ID** field, enter the tax application code that was created for this report.
1. In the **From date** and **To date** fields, set the date range for the report.
1. Select **OK**.
