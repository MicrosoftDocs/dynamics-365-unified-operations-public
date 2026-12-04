---
title: IFRS 18 reporting in Dynamics 365 Finance 
description: IFRS 18 reporting in Dynamics 365 Finance uses main account categories, foreign exchange posting profiles, and Financial reporting. Learn how to configure your statements.
ms.date: 12/03/2026
ms.topic: concept-article
author: twheeloc
ms.author: twheeloc
ms.reviewer: twheeloc
ai-usage: ai-assisted
---

# IFRS 18 reporting overview

[!INCLUDE [banner](../../../finance/includes/banner.md)]

IFRS 18 reporting support in Microsoft Dynamics 365 Finance is a configuration and report-design approach that uses existing Finance capabilities to support IFRS 18 reporting scenarios. The approach combines main accounts, main account categories, currency revaluation posting profiles, Financial reporting, and Business performance analytics.

IFRS 18, *Presentation and Disclosure in Financial Statements*, was issued by the International Accounting Standards Board (IASB) in April 2024. It replaces IAS 1 and is effective for annual reporting periods beginning on or after January 1, 2027. Understanding how existing Finance capabilities map to IFRS 18 helps you classify accounts, route foreign exchange gains and losses, and present the statement of profit or loss in the required structure.

This approach doesn't provide accounting advice. Your organization must determine the appropriate accounting treatment and assess all applicable presentation and disclosure requirements. Explore, configure, and verify the approach in a non-production environment before applying it in production.

## Prerequisites

- Required classifications, subtotals, disclosures, and comparative reporting, defined with your finance team.
- A review of the chart of accounts, existing main account categories, and reports.
- Identification of the modules that generate foreign exchange gains and losses and the level of detail needed for their classification.
- A configured Financial reporting environment. If you use Business performance analytics, confirmation that it's deployed and that the required legal entities, periods, and data are available to the users who validate the reports.
- A non-production environment and a retained record of the existing configuration.

### IFRS 18 reporting requirements

IFRS 18 introduces a structured presentation of income and expenses in a profit or loss statement, including the following categories:

- Operating
- Investing
- Financing
- Income taxes
- Discontinued operations

The configuration approach focuses on classifying accounts, selecting foreign exchange gain and loss accounts, and report presentation. It doesn't address every IFRS 18 requirement, such as the complete preparation of management-defined performance measure disclosures.

### Capabilities that support IFRS 18 reporting

The configuration follows this sequence:

- determine the accounting classification
- organize the accounts
- configure foreign exchange posting accounts
- design the reports

| Capability | Role in the configuration |
| --- | --- |
| Main accounts | Record income and expense balances. Separate main accounts provide extra detail where amounts must be reported separately. |
| Main account categories | Group main accounts to organize income and expense balances for reporting. |
| Currency revaluation posting profiles | Select foreign exchange gain and loss posting accounts by module, currency, and supported account or group criteria. |
| Financial reporting | Define financial statement rows, account selections, calculations, columns, and reporting trees. |
| Business performance analytics | Analyze and reconcile financial data by using the reports, filters, and drill-in capabilities available in the configured data model. |

Main account categories, foreign exchange main accounts, and currency revaluation posting profiles enable transaction classification for IFRS 18 reporting. They organize balances and route foreign exchange adjustments to the appropriate accounts while preserving the existing revaluation calculation logic.

### Main accounts and categories

Main account categories organize income and expense accounts into the agreed reporting structure. For example, categories can represent operating, investing, financing, income taxes, and discontinued operations.

Configuration typically involves these actions:

1. Identify the income and expense accounts that contribute to each IFRS 18 category.
1. Create or adapt main account categories to support the agreed reporting structure.
1. Assign the appropriate category to each income or expense main account used in the reporting structure.
1. Create separate main accounts where the existing accounts combine amounts that require different presentation.
1. Review the effect of category changes on existing reports and posting profiles before you apply them.

A single category assignment isn't sufficient when an account contains transactions that require different classifications. Use explicit account selections in reports where extra detail is needed.

### Foreign exchange gain and loss posting accounts

Foreign exchange classification requires particular attention when existing posting accounts combine gains and losses from different activities. Dedicated foreign exchange accounts can preserve a reporting split when the posting-profile criteria distinguish the relevant sources.

### Realized and unrealized gains and losses

Foreign currency revaluation generates unrealized gains and losses. Realized gains and losses arise when transactions are settled, such as customer invoices and payments or vendor invoices and payments.

Unrealized gain and loss accounts can be selected for General ledger, Accounts payable, Accounts receivable, and Bank in **Currency revaluation posting profiles**. The documented realized gain and loss setup applies to Accounts payable and Accounts receivable.

For example, where your accounting policy requires separate presentation, you can create operating unrealized foreign exchange gain and loss accounts and financing unrealized foreign exchange gain and loss accounts. You can also create separate realized foreign exchange accounts for applicable customer and vendor settlement scenarios. These account names are illustrative; determine the classification from the underlying activity rather than the module name.

### Posting profile rules

Posting profile rules route foreign exchange gains and losses to dedicated main accounts.
To create the required foreign exchange gain and loss main accounts and assign them to the appropriate reporting categories, follow these steps:

1. Go to **General ledger** > **Currencies** > **Currency revaluation posting profile**.
1. Configure the relevant module and gain or loss type.
1. Use the currency selection to apply the rule to all currencies or a specific currency.
1. Select the account scope and the destination main account for the gain or loss.

This approach changes the selection and reporting classification of gain and loss accounts. It doesn't change the underlying revaluation calculation.

For more information about configuration and defaulting, see [Currency revaluation posting profiles](../../../finance/general-ledger/currency-revalue-posting-profile.md).

### Statement design in Financial reporting

Financial reporting defines the statement of profit or loss based on the agreed classifications. Main account category setup doesn't automatically create an IFRS 18 statement. You must configure and validate the account selections, presentation, and subtotal formulas in the report design.

A typical report design includes these elements:

1. Create or adapt a row definition for the statement.
1. Link the rows to the appropriate main accounts and, where needed, financial dimension values.
1. Group the rows into the required IFRS 18 categories.
1. Define the calculations for operating profit or loss, profit or loss before financing and income taxes, and other applicable totals.
1. Configure columns for the reporting periods and comparative information.
1. Use a reporting tree where reporting units are required.
1. Generate the report and reconcile its rows and subtotals to the ledger.

Include the dedicated foreign exchange accounts in the relevant report rows. Check for omitted accounts, overlapping account selections, and duplicate inclusion in calculations.

For more information, see [Financial reporting overview](../../../finance/general-ledger/financial-reporting-getting-started.md) and [Row definitions in financial report designer](row-definitions-financial-reporting.md).

### Validation with Business performance analytics

Business performance analytics complements Financial reporting by helping you investigate balances and transactions.
Available reports include:

- Profit and loss
- General ledger dimension details
- General ledger transaction details

Filters and drill-in capabilities depend on the report.

Business performance analytics data supports the following validation activities:

- Review balances in the accounts used for the IFRS 18 reporting structure.
- Investigate foreign exchange postings and the source transactions.
- Analyze financial dimensions and compare legal entities where the model, report, and permissions support those views.
- Reconcile analytical results with the ledger and Financial reporting.

Confirm that the model and report expose the account categories and other fields needed for your analysis. Where the standard report doesn't provide the required presentation, create a custom report. To modify a Microsoft Business performance analytics report, duplicate it to create a custom report.

Use consistent periods, currencies, filters, and data-refresh cutoffs when reconciling results. A standard Business performance analytics profit and loss report isn't, by itself, evidence that the IFRS 18 presentation requirements have been met.

For more information, see [Reports in Business performance analytics](../../../finance/business-performance-analytics/reports-in-bpa.md).

## Related content

- [IFRS 18: Presentation and Disclosure in Financial Statements](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements/)
- [Financial reporting overview](../../../finance/general-ledger/financial-reporting-getting-started.md)
- [Currency revaluation posting profiles](../../../finance/general-ledger/currency-revalue-posting-profile.md)
- [Foreign currency revaluation for General ledger](../../../finance/general-ledger/foreign-currency-revaluation-general-ledger.md)
- [Row definitions in financial report designer](row-definitions-financial-reporting.md)
- [What is Business performance analytics?](../../../finance/business-performance-analytics/business-performance-analytics-home-page.md)
