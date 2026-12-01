---
title: Prepare your environment to interoperate with HMRC's MTD VAT web service
description: Learn how to set up the Making Tax Digital web service for value-added tax (MTD VAT) in the United Kingdom in Microsoft Dynamics 365 Finance.
author: liza-golub
ms.author: egolub
ms.topic: how-to
ms.custom: 
  - bap-template
ms.date: 11/30/2026
ms.reviewer: johnmichalak
ms.search.region: United Kingdom
ms.search.validFrom: 2021-07-30
ms.dyn365.ops.version: AX 10.0.22
---

# Prepare your environment to interoperate with HMRC's MTD VAT web service

[!INCLUDE [banner](../../includes/banner.md)]

This article explains how to set up the Making Tax Digital web service for value-added tax (MTD VAT) in the United Kingdom in Microsoft Dynamics 365 Finance.

> [!NOTE]
>
> - To meet security requirements, Microsoft implemented modifications to the direct system-to-system integration of Microsoft Dynamics 365 Finance with the HMRC web service that is used to submit value-added tax (VAT) returns for companies that are registered for VAT in the United Kingdom. These changes involve the adoption of an Electronic Invoicing service as an intermediary that facilitates secure access to the storage of credentials that are essential for software authorization in the HMRC APIs.
> - Learn about the transition of cloud-based deployments to the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature in [Security enhancements in UK MTD VAT integration (cloud-based deployments only)](emea-gbr-mtd-vat-security-enhancements.md).
> - By June 6, 2025, these services are no longer accessible from on-premises deployments. Learn more in [Deprecation of VAT return direct submission to UK MTD in Dynamics 365 Finance for on-premises deployments](https://www.microsoft.com/dynamics-365/blog/it-professional/2024/12/04/dynamics-365-finance-uk-mtd-vat-integration-deprecation/).
> - As of June 6, 2025, **batch-mode submission** of VAT returns through the **Making Tax Digital** feature is **no longer supported**. However, the report (**VAT 100**) in Excel and JavaScript Object Notation (JSON) formats can still be generated in batch mode.
> - If you encounter any issues or have questions about this feature, refer to the [FAQ article](emea-gbr-mtd-vat-frequently-asked-questions.md) for more guidance and troubleshooting steps.

After your company is [signed up for the Making Tax Digital (MTD) service for value-added tax (VAT) in His Majesty's Revenue and Customs (HMRC)](https://www.gov.uk/vat-record-keeping/sign-up-for-making-tax-digital-for-vat), complete the following tasks. These tasks prepare your Microsoft Dynamics 365 Finance environment to interoperate with HMRC's web service to retrieve information about your company's VAT obligations and submit VAT returns.

- [Import and set up Electronic reporting (ER) configurations](#configurations)
- [Set up application-specific parameters for the VAT Declaration format](#declaration)
- [Set up application-specific parameters for Making Tax Digital for VAT (MTD VAT) web request headers format](#headers)
- [Import a package of data entities that includes a predefined Electronic messaging (EM) setup](#entities)
- [Set up the VAT registration number of the company that's reporting VAT](#vrn)
- [Generate the VAT statement (VAT 100 report) in paper format](#format)
- [Enable VAT return reporting for companies that report as a VAT group in the same system database](#vatgroup)
- [Define a sales tax settlement period](#settlement)
- [Set up number sequences for Electronic messages functionality](#sequences)
- [Set up document management parameters](#docmanagement)
- [Set up security roles for electronic message processing](#processing)
- [Set up security roles to interoperate with HMRC's MTD VAT web service](#application)
- [Send fraud prevention data](#sending-headers)
- [Enable the Security enhancements in UK MTD VAT integration (cloud-based deployments only) feature](#security-enhancements-feature)

MTD VAT APIs require that you use TLS 1.1. For more information about how to enable TLS 1.2, see [How to enable TLS 1.2](/mem/configmgr/core/plan-design/security/enable-tls-1-2).

## <a id="configurations"></a>Import and set up ER configurations

To prepare Finance to interoperate with MTD VAT, import the following ER configurations.

| Number | ER configuration name | Type | Description |
|--------|-----------------------|------|-------------|
| 1      | Tax declaration model | Model | A generic model for different tax declarations. |
| 2      | Tax declaration model mapping | Model mapping | A generic model mapping for VAT declarations. |
| 3      | VAT Declaration JSON (UK) | Format (exporting) | A VAT return in JavaScript Object Notation (JSON) format for submission to HMRC. |
| 4      | VAT Declaration Excel (UK) | Format (exporting) | The **VAT 100** report (a declaration in Excel format). |
| 5      | MTD VAT interoperation (UK) | Format (exporting) | A format that is used to create a URL path for HMRC endpoints and request a test user. |
| 6      | MTD VAT importing model mapping (UK) | Model mapping (importing) | The importing model mapping for VAT obligations. |
| 7      | MTD VAT obligations importing JSON (UK) | Format (importing) | The format for importing VAT obligations that are retrieved from HMRC. |
| 8      | Electronic Messages framework model | Model | The model for the Electronic messages framework. |
| 9      | MTD VAT model mapping (UK) | Model mapping (exporting, importing) | A model mapping that supports interoperation for MTD VAT for the United Kingdom (UK). |
| 10     | MTD VAT return response importing JSON (UK) | Format (importing) | The importing ER format that is used for the response that is received from HMRC for the VAT declaration submission. This format is used to import the response into an electronic message. |
| 11     | MTD VAT web request headers format (UK) | Format (exporting) | A format that is used to create request header parameters for the Hypertext Transfer Protocol over Secure Sockets Layer (HTTPS) request. |
| 12     | MTD VAT authorization format (UK) | Format (exporting) | The request header parameters for the authorization code and access token. |
| 13     | MTD VAT import token format (UK) | Format (importing) | The ER format that is used to import the access token that is received from HMRC into the database. |

Import the latest versions of these configurations. The version description usually includes the number of the Microsoft Knowledge Base (KB) article that explains the changes that were introduced in the configuration version. Use the number of the KB in the [LCS Issue search portal](https://lcs.dynamics.com/v2) to learn more about the changes introduced. If the latest configuration version contains references to the objects that aren't available in your Finance version, the import process locks for that configuration version. In this case, import the latest version of the configuration that's available for your Finance version.

> [!IMPORTANT]
> Use the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature. To work with the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature, import the following versions or later of Electronic Reporting (ER) configurations into Finance:
>
> - MTD VAT model mapping, version 46.**75**, under the Electronic Messages framework model
> - MTD VAT authorization format (UK), version 46.**20**, under the Electronic Messages framework model
> - MTD VAT web request headers format (UK), version 46.**49**, under the Electronic Messages framework model
> - MTD VAT return response importing JSON (UK), version 46.**14**, under the Electronic Messages framework model
> - MTD VAT interoperation (UK), version 31.**12**, under the Tax declaration model

> [!NOTE]
> After you import all the ER configurations from the preceding table, set the **Default for model mapping** option to **Yes** for the following configurations:
>
> - Tax declaration model mapping, under the **Tax declaration model**
> - MTD VAT model mapping (UK), under the **Electronic Messages framework model**
>
> :::image type="content" source="../media/emea-gbr-default-for-model-mapping-parameter.png" alt-text="Screenshot of setting the Default for model mapping option to Yes for the Tax declaration model mapping configuration.":::

Learn more about how to import ER configurations in [Import Electronic reporting (ER) configurations from Dataverse](../global/workspace/gsw-import-er-config-dataverse.md).

## <a id="declaration"></a>Set up application-specific parameters for the VAT Declaration format

The nine boxes on the VAT declaration for the United Kingdom must contain values that you calculate based on the tax transactions relevant to the VAT settlement period that the company used during the reporting period.

Tax transactions can have different combinations of criteria, such as the transaction direction, the tax code, the country or region code of the tax code, and the tax type. The combination of criteria depends on the nature of the original business operation that caused tax transaction posting.

By using application-specific parameters, you can influence the collection of tax transactions that you must consider during the calculation of the reporting value in each box on the VAT declaration. For the VAT declaration for the United Kingdom, use the **ReportFieldLookup** application-specific parameter. The following table describes the result values that cover the basic, most common VAT reporting scenarios. The **Default setup of the classifier value** column lists the classifiers that the Microsoft-provided sample setup maps to each result value.

> [!NOTE]
> This table represents the setup for basic scenarios. Some business scenarios aren't covered by this basic setup and require additional result values that you must configure manually - for example, when you need to distinguish reverse-charge transactions from postponed VAT accounting (PVA) transactions for the same country/region. Those result values are described in [Result values for additional scenarios](#result-values-for-additional-scenarios).

| Result value | Calculation that the result value is used in | Default setup of the classifier value |
|--------------|----------------------------------------------|---------------------------------------|
| VATDue       | <ul><li>Tax amount from the **vatDueSales** box (Box 1).</li><li>Tax base amount from the **totalValueSalesExVAT** box (Box 6).</li><li>Tax base amount from the **totalValueGoodsSuppliedExVAT** box (Box 8). In addition, the reporting type of the item sales tax group isn't set to **Service**, and the country or region type of the sales tax code is set to **EU**.</li></ul> | <ul><li>Sales</li><li>SalesCreditNote</li><li>SalesReverseCharge</li><li>SalesReverseChargeCreditNote</li></ul> |
| VATDueEC     | <ul><li>Tax amount from the **vatDueAcquisitions** box (Box 2) and tax base amount from the **totalAcquisitionsExVAT** box (Box 9). In addition, the reporting type of the item sales tax group isn't set to **Service**, and the country/region type of the sales tax code is set to **EU**.</li><li>Tax amount from the **vatReclaimedCurrPeriod** box (Box 4).</li><li>Tax base amount from the **totalValuePurchasesExVAT** box (Box 7).</li></ul> | <ul><li>UseTax</li><li>UseTaxCreditNote</li></ul> |
| ECSupplies   | <ul><li>Tax base amount from the **totalValueSalesExVAT** box (Box 6).</li><li>Tax base amount from the **totalValueGoodsSuppliedExVAT** box (Box 8). In addition, the reporting type of the item sales tax group isn't set to **Service**, and the country/region type of the sales tax code is set to **EU**.</li></ul> | <ul><li>SaleExempt</li><li>SalesExemptCreditNote</li></ul> |
| VATReclaimed | <ul><li>Deductible sales tax amount from the **vatReclaimedCurrPeriod** box (Box 4).</li><li>Tax base amount from the **totalValuePurchasesExVAT** box (Box 7).</li><li>Tax amount from the **vatDueAcquisitions** box (Box 2). In addition, the reporting type of the item sales tax group isn't set to **Service**, and the country/region type of the sales tax code is set to **EU**.</li></ul> | <ul><li>Purchase</li><li>PurchaseCreditNote</li><li>PurchaseReverseCharge</li><li>PurchaseReverseChargeCreditNote</li><li>PurchaseExempt</li><li>PurchaseExemptCreditNote</li></ul> |
| Other        | Use the **Not blank** value for this result, and set it up at the end of your list of result values. | Not blank |


### <a id="result-values-for-additional-scenarios"></a> Result values for additional scenarios

The result values in this section aren't part of the basic setup and aren't included in the `UK MTD VAT ReportFieldLookup` sample data package. Configure them manually only if your business has the corresponding scenario. They require **VAT Declaration JSON (UK)** format **version 32.32** or later (and relevant version of the derived **VAT Declaration Excel (UK)** format).

Unlike the basic result values, these values have no default tax-code mapping. You must enter the specific sales tax codes that you used for the relevant transactions on each condition line. The reverse-charge and PVA legs share the same classifier (`SalesReverseCharge` / `SalesReverseChargeCreditNote`), so the sales tax code is the only thing that distinguishes them.

| Result value |	Scenario	| Reporting behavior |	Sales tax code to specify |	Classifier |
|-------------|---------|----------|-----------|-----------|
| ReverseCharge |	Reverse charge (for example, services) where the net base must be reported in Box 6. |<ul><li>Tax amount from the **vatDueSales** box (Box 1).</li><li>Tax base amount from the **totalValueSalesExVAT** box (Box 6).</li></ul> |	The sales tax code(s) that you use for the reverse-charge leg. |	<ul><li>SalesReverseCharge</li><li>SalesReverseChargeCreditNote</li></ul>|
| PVA |	Postponed VAT accounting for imported goods, where the net base must not be reported in Box 6. |	<ul><li>Tax amount from the **vatDueSales** box (Box 1).</li><li>**Not reported** in the **totalValueSalesExVAT** box (Box 6).</li></ul> | The sales tax code(s) that you use for the PVA leg. | <ul><li>SalesReverseCharge</li><li>SalesReverseChargeCreditNote</li></ul> |

**ReverseCharge** result value reports in Box 1 and Box 6. **PVA** (Postponed VAT Accounting ) result value reports in Box 1 only, and is deliberately excluded from Box 6. Reverse-charge and PVA transactions are distinguished by the sales tax code that you map to each result value, not by the classifier alone. Map the sales tax codes that you use for the negative reverse-charge leg to ReverseCharge, and the sales tax codes that you use for postponed VAT accounting to PVA.

> [!IMPORTANT]
> Conditions are evaluated in the order of their line numbers, and the first matching condition wins. Because the basic result values use a *Not blank* tax code (which matches any tax code), add the **ReverseCharge** and **PVA** conditions at the top of the list (line 1, line 2, and so on), above every *Not blank* line, and enter your specific tax codes on those top lines. If you place them below the *Not blank* lines, they're never reached and the transactions are reported incorrectly.

### Classifier definition

For each **Result value**, you can define a set of sales tax codes along with a classifier that connects to the direction of the tax transaction and the credit note identifier. The following table provides a definition of this classifier.

| Classifier value                | Condition |
|---------------------------------|-----------|
| PurchaseCreditNote              | <ul><li>Credit note</li><li>Tax direction = Sales tax receivable</li></ul> |
| Purchase                        | <ul><li>Not credit note</li><li>Tax direction = Sales tax receivable</li></ul> |
| SalesCreditNote                 | <ul><li>Credit note</li><li>Tax direction = Sales tax payable</li></ul> |
| Sales                           | <ul><li>Not credit note</li><li>Tax direction = Sales tax payable</li></ul> |
| PurchaseExemptCreditNote        | <ul><li>Credit note</li><li>Tax direction = Tax-free purchase</li></ul> |
| PurchaseExempt                  | <ul><li>Not credit note</li><li>Tax direction = Tax-free purchase</li></ul> |
| SalesExemptCreditNote           | <ul><li>Credit note</li><li>Tax direction = Tax-free sales</li></ul> |
| SaleExempt                      | <ul><li>Not credit note</li><li>Tax direction = Tax-free sales</li></ul> |
| UseTaxCreditNote                | <ul><li>Credit note</li><li>Tax direction = Use tax</li></ul> |
| UseTax                          | <ul><li>Not credit note</li><li>Tax direction = Use tax</li></ul> |
| PurchaseReverseChargeCreditNote | <ul><li>Credit note</li><li>Tax direction = Sales tax receivable</li><li>ReverseCharge\_W = Yes</li></ul> |
| PurchaseReverseCharge           | <ul><li>Not credit note</li><li>Tax direction = Sales tax receivable</li><li>ReverseCharge\_W = Yes</li></ul> |
| SalesReverseChargeCreditNote    | <ul><li>Credit note</li><li>Tax direction = Sales tax payable</li><li>ReverseCharge\_W = Yes</li></ul> |
| SalesReverseCharge              | <ul><li>Not credit note</li><li>Tax direction = Sales tax payable</li><li>ReverseCharge\_W = Yes</li></ul> |

For more information about how boxes on the VAT declaration for the United Kingdom use the result values that are defined for the **ReportFieldLookup** application-specific parameter, see [VAT setup details for VAT declarations in the United Kingdom](emea-gbr-mtd-vat-integration-declaration.md).

### ReportFieldLookup application-specific parameter setup

Before you use the **VAT Declaration JSON (UK)** and **VAT Declaration Excel (UK)** formats, set up the **ReportFieldLookup** application-specific parameter. You can download an example of this setup from the [Shared asset library in Microsoft Dynamics Lifecycle Services](https://lcs.dynamics.com/V2/SharedAssetLibrary). The example includes the setup for the **Result values**, which are provided in the **Default setup of the classifier value** column in the first table of this section.

To set up the **ReportFieldLookup** application-specific parameter, follow these steps:

1. In Microsoft Dynamics Lifecycle Services, go to the [Shared asset library](https://lcs.dynamics.com/V2/SharedAssetLibrary), and select **Data package** as the asset type. Then find the **UK MTD VAT ReportFieldLookup** file in the list of data package files, and download it to your computer.

    :::image type="content" source="../media/uk-mtd-reportfieldlookup.png" alt-text="Screenshot of downloading the UK MTD VAT ReportFieldLookup data package file from the LCS Shared asset library.":::

1. To set up the **ReportFieldLookup** application-specific parameter in the system, in Finance, open the **Electronic reporting** workspace. In the configuration tree, under **Tax declaration model**, select the **VAT Declaration JSON (UK)** format.
1. On the Action Pane, on the **Configurations** tab, in the **Application specific parameters** group, select **Setup**, and then select the version of the format that you want to use. Usually, Finance runs the latest configuration version that's available in your system.
1. To use the example of this setup that you downloaded from the Shared asset library as a preliminary step, select **Import** on the Action Pane, and then select the file that you downloaded.
1. To manually define conditions, select **ReportFieldLookup** on the **Lookups** FastTab, and then specify criteria on the **Conditions** FastTab. You can also use the example file as a starting point to set up conditions. If you manually specify conditions for **ReportFieldLookup**, set up the **Other** value as the last condition in the list. Although this value isn't used in the **VAT Declaration JSON (UK)** format, it must be set to **Not blank** for both columns of the criteria.

    > [!IMPORTANT]
    > When you finish setting up conditions, change the value of the **State** field to **Completed**, save your changes, and close the **Application specific parameters** page.
    >
    > :::image type="content" source="../media/uk-mtd-declaration-parameters.png" alt-text="Screenshot of changing the value of the State field to Completed and saving changes on the Application specific parameters page.":::

    You can easily export the setup of application-specific parameters from one version of a report and import it into another version. You can also export the setup from one report and import it into another report, if both reports have the same structure of lookup fields.

When your setup of **ReportFieldLookup** for the **VAT Declaration JSON (UK)** format is ready, export it, and then import it into the **VAT Declaration Excel (UK)** format.

1. In the configuration tree, under **Tax declaration model**, select the **VAT Declaration JSON (UK)** format.
1. On the Action Pane, on the **Configurations** tab, in the **Application specific parameters** group, select **Setup**, and then select the version of the format that you completed the setup of **ReportFieldLookup** for.
1. On the Action Pane, select **Export** to save your configuration in XML format, and then close the **Application specific parameters** page.
1. In the configuration tree, under the **VAT Declaration JSON (UK)** format, select the **VAT Declaration Excel (UK)** format.
1. On the Action Pane, on the **Configurations** tab, in the **Application specific parameters** group, select **Setup**, and then select the version of the format that you want to use.
1. On the Action Pane, select **Import**, select the file that you saved in step 6, and select **OK** to confirm the import.
1. Change the value of the **State** field to **Completed**, save your changes, and close the **Application specific parameters** page.

> [!IMPORTANT]
>
> - The setup of **ReportFieldLookup** is company specific.
> - Before you start to set up **ReportFieldLookup**, be sure to select the legal entity in which you want to generate the VAT declaration for the United Kingdom.
> - If you want to generate the VAT declaration for the United Kingdom from multiple legal entities in Finance, set up **ReportFieldLookup** for each legal entity. To replicate the application-specific parameters from one legal entity to multiple, use the **Replicate** button on the Action Pane of the **Application specific parameters** page.
> - The setup of **ReportFieldLookup** is mandatory for all legal entities that report VAT as a VAT group.

> [!TIP]
> The conditions of the **ReportFieldLookup** application-specific parameter are evaluated in the order of their line numbers, and the system applies the first condition whose criteria a transaction matches. The result values that are delivered in the sample setup use the *Not blank* value in the tax code column, which matches any tax code. Therefore, when you add the **ReverseCharge** and **PVA** conditions, place them at the top of the list, as line 1, line 2, line 3, and so on, before all the lines that use a *Not blank* tax code. On these top lines, specify the exact tax codes that you use for the reverse charge and PVA tax transactions. If you add the **ReverseCharge** and **PVA** lines below the *Not blank* lines, the *Not blank* conditions match first, and your reverse charge and PVA transactions are never classified by the new result values.

## <a id="headers"></a>Set up application-specific parameters for MTD VAT web request headers format

[By law](https://developer.service.hmrc.gov.uk/guides/fraud-prevention/), you must submit header data for the MTD VAT application programming interfaces (APIs) in the United Kingdom. When you use the MTD VAT APIs, MTD-compatible software must submit HTTP fraud prevention headers that include the public IP address of the client and the public IP address of the server.

To enable Finance to collect client and server public IP addresses, set up the **ExternalServiceEndpoints\_LOOKUP** application-specific parameter for the **MTD VAT web request headers format (UK)** format under **Electronic Messages framework model** in the **Electronic reporting** workspace.

To set up the **ExternalServiceEndpoints\_LOOKUP** application-specific parameter, follow these steps:

1. In Dynamics 365 Finance, go to **Electronic reporting** workspace.
1. In the configuration tree, under **Electronic Messages framework model**, select the **MTD VAT web request headers format (UK)** format.
1. On the Action Pane, on the **Configurations** tab, in the **Application specific parameters** group, select **Setup**, and then select the version of the format that you want to use. Usually, Finance runs the latest configuration version that's available in your system.
1. On the **Lookups** FastTab, select **ExternalServiceEndpoints\_LOOKUP**. Then, on the **Conditions** FastTab, add criteria.
1. In the **Lookup result** field, select **Gov-Client-Public-IP**. In the **ExternalServiceEndpoint** field, specify the HTTPS address of the external web service that the system calls when a request is initiated to HMRC's MTD VAT API to collect the client public IP address. Your privacy is important to us. To learn more, read our [privacy notice](emea-gbr-mtd-vat-integration.md#privacy-notice).
1. In the **Regex** field, specify a regular expression that's specific to the external web service that you specified in the **ExternalServiceEndpoint** field, and that enables the IP address in IPv4 or IPv6 format to be extracted from the response of the web service.
1. On the **Conditions** FastTab, select **Add** to add another line.
1. In the **Lookup result** field, select **Gov-Vendor-Public-IP**. In the **ExternalServiceEndpoint** field, specify the HTTPS address of the external web service that the system calls when a request is initiated to HMRC's MTD VAT API to collect the public IP address of the server. The length of this field's value is limited to 60 characters. Only HTTPS URLs are supported.

    The format for the Simple Traversal of User Datagram Protocol (UDP) through network address translation (NAT) server (STUN server) for Web Real-Time Communication (WebRTC) is just the STUN server address. When the endpoint doesn't start with `https://`, the system uses it as a STUN server.

1. Optional: In the **Regex** field, specify a regular expression that's specific to the external web service that you specified in the **ExternalServiceEndpoint** field, and that enables the IP address in IPv4 or IPv6 format to be extracted from the response of the web service. The length of this field's value is limited to 60 characters.

    If you leave this field blank, the system automatically applies the following default regular expression to the response from the specified web service: **(\[0-9\]\{1,3\}(\\.\[0-9\]\{1,3\})\{3\})\|((\[0-9A-Fa-f\]\{0,4\}:)\{2,7\}(\[0-9A-Fa-f\]\{1,4\}))**.

    > [!NOTE]
    > When you use character escapes in a regular expression, backslashes (\\) must also be escaped (as \\\\). For example, the plain regular expression for IPv4, **(\[0-9\]\{1,3\}(\\.\[0-9\]\{1,3\})\{3\})**, must be transformed to **(\[0-9\]\{1,3\}(\\\\.\[0-9\]\{1,3\})\{3\})**.

1. For both **Gov-Client-Public-IP** and **Gov-Vendor-Public-IP**, add as many different web services as you require to ensure that the IP addresses are obtained during requests to HMRC's MTD VAT API. The system calls the web services one by one until it collects all the required IP addresses.

    > [!IMPORTANT]
    > - When you finish setting up conditions, change the value of the **State** field to **Completed**, save your changes, and close the **Application specific parameters** page.
    > - Set up the **ExternalServiceEndpoint** application-specific parameter for the **MTD VAT web request headers format (UK)** format under **Electronic Messages framework model** for the legal entity that you interoperate with HMRC's MTD VAT API from.

## <a id="entities"></a>Import a package of data entities that includes a predefined EM setup

Setting up the [Electronic messages](../../general-ledger/electronic-messaging-setup.md) (EM) functionality for MTD VAT involves many steps. Because the ER configurations use the names of some predefined entities, use a set of predefined values that are delivered in a package of data entities for the related tables. Some records in the data entities in the package include a link to ER configurations. Before you start to import the data entities package, [import ER configurations](#configurations) into Finance.

To import a package of data entities, follow these steps:

1. In [LCS](https://lcs.dynamics.com/v2), go to the Shared asset library, and select **Data package** as the asset type. Then find `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` in the list of data package files, and download it to your computer.
1. After the `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` file is downloaded, in Finance, select the company that you want to interoperate with HMRC's MTD VAT API, and then go to **Workspaces** \> **Data management**.
1. Before you import setup data from the package of data entities, make sure that the data entities in your application are refreshed and synced. In the **Data management** workspace, go to **Framework parameters** \> **Entity settings**, and then select **Refresh entity list**. Wait for confirmation that the refresh is complete. For more information about how to refresh the entity list, see [Entity list refresh](../../../fin-ops-core/dev-itpro/data-entities/data-entities.md#entity-list-refresh).
1. Validate that the source data and target data are correctly mapped. For more information, see [Validate that the source data and target data are mapped correctly](../../../fin-ops-core/fin-ops/data-entities/data-import-export-job.md#validate-that-the-source-data-and-target-data-are-mapped-correctly).
1. Import data from the `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` file into the selected company. In the **Data management** workspace, select **Import**, and then, on the **Import** FastTab, in the **Group name** field, select a value.
1. On the **Selected entities** FastTab, select **Add file**.
1. In the **Source data format** field, select **Package**, and then select **Upload and add**.
1. Find and select the `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` file that you downloaded in step 1.
1. Wait until the data entities from the file are listed in the grid on the **Selected entities** FastTab, and then select **Close**.
1. On the Action Pane, select **Import** or **Import now** to start the import.

    :::image type="content" source="../media/uk-mtd-data-entities.png" alt-text="Screenshot of importing a package of data entities that includes a predefined EM setup.":::

For more information, see [Data management](../../../fin-ops-core/dev-itpro/data-entities/data-entities-data-packages.md?toc=%2ffin-and-ops%2ftoc.json).

The `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` package provides a setup for two sets of processing that you can use independently:

- **UK MTD VAT returns** – For interoperation with the **production** HMRC web service.
- **UK MTD VAT TEST** – For interoperation with the **sandbox** HMRC web service.

The `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` package also provides a setup for two web applications that are used to interoperate with HMRC web services:

- **Dynamics 365 Finance** – For interoperation with the **production** HMRC web service.
- **Sandbox HMRC** – For interoperation with the **sandbox** HMRC web service.

When you import the setup of Electronic messages functionality for MTD VAT from the `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` package that Microsoft provides, you import all the settings that are necessary to integrate with HMRC's APIs including access to credentials for the **Dynamics 365 Finance** web application into your system. Microsoft provides these credentials (Client ID and Client secret), and you use them for production and sandbox interoperation with HMRC.

For more information about the predefined setup that's included in the data entities in the package for MTD VAT, see [Checklist for Electronic messages setup for MTD VAT](emea-gbr-mtd-vat-integration-em-setup-checklist.md).

## <a id="vrn"></a>Set up the VAT registration number for the company that reports VAT

The `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` package provides the **Tax registration number** additional field for both **UK MTD VAT returns** and **UK MTD VAT TEST** EM processing. This field enables you to define a VAT registration number that's independent of the legal entity's primary address and registration ID for the company that must report VAT returns by using the MTD VAT feature in Finance. Therefore, legal entities that have multiple VAT registrations can easily submit VAT returns that are specific to their VAT registration in the United Kingdom. For more information about how to support filing for multiple VAT registrations, see [Multiple VAT registration numbers](../global/emea-multiple-vat-registration-numbers.md).

To define the VAT registration number that the MTD VAT feature in Finance uses to interoperate with HMRC's MTD VAT API and submit VAT returns, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** \> **Setup** \> **Electronic messages** \> **Electronic messages processing**, and select the **UK MTD VAT returns** processing.
1. On the **Message additional fields** FastTab, in the **Tax registration number** field, enter the VAT registration number that you want to use to send the VAT return to HMRC.
1. Save your changes.

If you don't specify the VAT registration number in the **Tax registration number** additional field of the **UK MTD VAT returns** processing, the system retrieves it from the registration ID that you define in the properties of the legal entity that's associated with the **VAT ID** registration category. Learn about detailed concepts, setup guidance, and examples in [Registration IDs](../../../fin-ops-core/dev-itpro/organization-administration/registration-ids.md).

> [!IMPORTANT]
> Use the VAT registration number that's linked to the HMRC user ID and password that you sign in with during authorization. Otherwise, the request to retrieve VAT obligations fails with the "code is invalid" error. For more information, see [Making Tax Digital (MTD) – VAT return integration - frequently asked questions](emea-gbr-mtd-vat-frequently-asked-questions.md).

## <a id="format"></a>Generate the VAT statement (VAT 100 report) in paper format

You can generate the **VAT 100** report in paper format by going to **Tax** \> **Declarations** \> **Sales tax** \> **Report sales tax for settlement period**. Alternatively, you can generate the statement for a selected sales tax payment transaction by going to **Tax** \> **Inquiries and reports** \> **Sales tax inquiries** \> **Sales tax payments**.

To generate the **VAT 100** report in Excel format instead of [SQL Server Reporting Services (SSRS) format](../../get-started/removed-deprecated-features-finance.md#vat-100-report-for-the-united-kingdom-in-ssrs-format), define an ER format on the **General ledger parameters** page.

To define an ER format on the **General ledger parameters** page, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** > **Setup** > **General ledger parameters**.
1. On the **Sales tax** tab, in the **Tax options** section, select **VAT Declaration Excel (UK)** in the **VAT statement format mapping** field.

## <a id="vatgroup"></a>Enable VAT return reporting for companies that report as a VAT group in the same system database

This part of the setup for the MTD VAT feature is mandatory only for companies that report as a VAT group in the same system database.

To prepare Finance to report a VAT return for a VAT group, ensure that your business processes and the system setup meet the following conditions:

- Tax information from all the subsidiaries is registered in the same system (in this case, Finance).
- The system correctly reflects all the tax transactions in accordance with the rules and principles of the United Kingdom.
- Settlement periods for all the legal entities that are involved in the VAT group are identically defined according to the period intervals that are defined in the HMRC online account.
- VAT settlement, and the [Settle and post sales tax](../../general-ledger/tasks/create-sales-tax-payment.md) job. Are completed in each subsidiary legal entity.
- [Application-specific parameters for the VAT Declaration format](#declaration) are set up for each subsidiary legal entity. The setup configurations are completed for both **VAT Declaration JSON (UK)** and **VAT Declaration Excel (UK)** formats.
- A [**VAT 100** report](#format) is correctly generated in paper format in each subsidiary legal entity.
- One legal entity is set up for interoperation with HMRC according to the information in this article, and users can request VAT obligations from this legal entity for the VAT group.
- [Sales tax settlement periods for the **Populate VAT return records** action](#settlement) are defined for each subsidiary legal entity.

To enable Finance to report VAT returns from multiple legal entities in the same system database, turn on the **Cross-company queries for the populate records actions** feature in Feature management. Go to **Workspaces** \> **Feature management**, find **Cross-company queries for the populate records actions** in the list, and then select **Enable now**.

## <a id="settlement"></a>Define a sales tax settlement period

The electronic message processing that you define for MTD VAT in the `UK MTD VAT setup_v6_KB5008136 from 10.0.22 ONLY` package isn't specific to any company. Therefore, you can implement it in any legal entity in Finance.

Both the **UK MTD VAT returns** processing for production and the **UK MTD VAT TEST** processing for testing purposes let you collect sales tax payment transactions in the legal entity. You can then generate a VAT return in JSON or Excel format, for either production or testing purposes. The collection of sales tax payment transactions is implemented by using the **Populate VAT return records** action of the **Populate record** type. To correctly collect sales tax payment transactions, you must define a sales tax settlement period for the **Populate VAT return records** action.

To define a sales tax settlement period, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** > **Setup** > **Electronic messages** > **Populate records actions**, and select **Populate VAT return records**.
1. On the **Datasource setup** FastTab, select the **VAT payment** record, and then select **Edit query**.
1. For the **Settlement period** field of the **Sales tax payments** table, define the sales tax settlement period that relates to the tax transactions from the selected legal entity that you must report to HMRC.

    :::image type="content" source="../media/emea-gbr-sales-tax-inquiry.png" alt-text="Screenshot of definition of a sales tax settlement period.":::

    If you don't set the **Settlement period** field, all tax transactions from the selected legal entity are considered for reporting for MTD VAT.

If your company must report a VAT return as a VAT group, ensure that you meet all the conditions that are described in the [Enable VAT return reporting for companies that report as a VAT group in the same system database](#vatgroup) section of this article. Set up the sales tax settlement period for all the legal entities that are included in the VAT group.

To set up the sales tax settlement period, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** > **Setup** > **Electronic messages** > **Populate records actions**. On the **Populate records action** page, the **Datasources setup** grid includes a **Company** field. For existing records that you create during the general setup of the MTD VAT feature, this field shows the identifier of the current legal entity. It's assumed that you set up the settlement period for the current legal entity during the general setup of the MTD VAT feature.
1. In the **Datasources setup** grid, add a line for each subsidiary legal entity that you must include in reporting for the VAT group. Set the following fields.

    | Field name             | Value |
    |------------------------|-------|
    | Name                   | Enter a text value that helps you understand where this record comes from. For example, enter **VAT payment of Subsidiary 1**. |
    | Message item type      | Select **VAT return**. This value is the only value that's available for all records. |
    | Account type           | Select **All**. |
    | Master table name      | Specify **TaxReportVoucher** for all the records. |
    | Document number field  | Specify **Voucher** for all the records. |
    | Document date field    | Specify **TransDate** for all the records. |
    | Document account field | Specify **TaxPeriod** for all the records. |
    | Company                | Select the ID of the subsidiary legal entity. |
    | User query             | This checkbox is automatically selected when you define criteria by selecting **Edit query**. |

1. For each new line, select **Edit query**, and specify a related settlement period for the legal entity that you specified in the **Company** field on the line.

    :::image type="content" source="../media/uk-mtd-populate-records-datasources.png" alt-text="Screenshot of setup of data sources for a VAT group.":::

For more information about how to populate records from multiple companies in EM, see [Populate records from multiple companies](../../general-ledger/electronic-messaging-setup.md#multiple-companies-populate).

## <a id="sequences"></a>Set up number sequences for electronic messages functionality

To work with the **Electronic Messages** functionality, you must define the related number sequences.

To define the related number sequences, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** > **Setup** > **General ledger parameters**.
1. On the **Number sequences** tab, set up two number sequences:
    - Message
    - Message item

## <a id="docmanagement"></a>Set up document management parameters

Before you start to submit a VAT return to HMRC, ensure that the **JSON** and **Excel** file types are defined on the **File types** tab of the **Document management parameters** page (**Organization administration** > **Document management** > **Document management parameters**). If the **JSON** file type isn't in the list, add it.


:::image type="content" source="../media/uk-mtd-json-file-type-setup.png" alt-text="Screenshot of setup of the JSON file type.":::

## <a id="processing"></a>Set up security roles for electronic message processing

Different groups of users might require access to different electronic message processing (**UK MTD VAT TEST** or **UK MTD VAT return**). You can limit access to each type of processing, based on security groups that you define in the system.

To limit access to the **UK MTD VAT TEST** processing, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** \> **Setup** \> **Electronic messages** \> **Electronic message processing**.
1. Select the **UK MTD VAT TEST** processing, and add the security groups that must work with this processing for testing purposes. If you don't define a security group for the processing, only a system admin can see the processing on the **Electronic messages** page.

To limit access to the **UK MTD VAT returns** processing, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** > **Setup** > **Electronic messages** > **Electronic message processing**.
1. Select the **UK MTD VAT returns** processing, and add the security groups that must work with this processing for real-life interoperation with the production HMRC environment. If you don't define a security group for the processing, only a system admin can see the processing on the **Electronic messages** page.

If you don't define security roles for electronic message processing, only a system admin can see the electronic message processing by going to **Tax** > **Inquiries and reports** > **Electronic messages** > **Electronic messages**.

## <a id="application"></a>Set up security roles to interoperate with HMRC's MTD VAT web service

When you retrieve an access token to each HMRC web application (production and sandbox) from HMRC, the system stores the token in the database in an encrypted format. You must use the access token whenever you send a request of any type to HMRC. For security reasons, limit access to the access token to the security groups that send requests to HMRC. If a user who isn't in one of those security groups tries to send a request to HMRC, a message notifies them that they aren't allowed to use the selected web application for interoperation.

To set up security groups that must have access to HMRC's access token for MTD VAT, follow these steps:

1. In Dynamics 365 Finance, go to **Tax** > **Setup** > **Electronic messages** > **Web applications**.
1. Select the web application that you want to define security groups for, and on the **Security roles** FastTab, add those security groups, which must be able to send requests to HMRC's API.

If you don't define security roles for a web application, only a system admin can use the selected web application for interoperation.

## <a id="sending-headers"></a>Send fraud prevention data

[By law](https://developer.service.hmrc.gov.uk/guides/fraud-prevention/), you must submit header data for the MTD VAT APIs in the United Kingdom. When you use the MTD VAT APIs, your MTD-compatible software must submit HTTP fraud prevention headers. These headers might include location information and other personal identifiers, such as IP addresses. Your privacy is important to us. To learn more, read our [privacy notice](emea-gbr-mtd-vat-integration.md#privacy-notice).

The MTD VAT feature in Finance supports the fraud prevention headers that HMRC requires for **WEB\_APP\_VIA\_SERVER**.

To review the general implementation details for the fraud prevention headers, see the [Fraud prevention headers table](/dynamics/s-e/365business/fraud_prevent_header).

Each time that a user initiates a request to HMRC's MTD VAT API, Finance starts to collect values for all the fraud prevention headers. When the values are collected, Finance shows them to the user.

> [!NOTE]
>
> - <a id="remark"></a>Finance provides an alternative to using external web addresses to retrieve public IP addresses of the client and server in cases where a system admin can manually identify and specify the values. Go to **Tax** \> **Setup** \> **Electronic messages** \> **Web applications**. On the **Supplementary headers** FastTab, manually define the values for the **Gov-Client-Public-IP** and **Gov-Vendor-Public-IP** headers. The system uses those values if you don't define external web services as described in the [Set up application-specific parameters for MTD VAT web request headers format](#headers) section of this article, or if the system didn't automatically obtain the IP addresses.
> - The system admin can also define the value for the **Gov-Vendor-Forwarded** header. The system uses that value if it wasn't able to obtain the IP address automatically. If you don't specify the value of the **Gov-Vendor-Forwarded** header, its value is composed from the values of the **Gov-Client-Public-IP** and **Gov-Vendor-Public-IP** headers.
>
> :::image type="content" source="../media/uk-mtd-fp-manually.png" alt-text="Screenshot of supplementary headers on the Web applications page.":::

To continue to submit your request, select the checkbox to consent to the transmission of the information on the page. The **Submit** button then becomes available. Select it to submit the request to HMRC.

:::image type="content" source="../media/uk-mtd-fp-values.png" alt-text="Screenshot of submitting fraud prevention headers to HMRC.":::

If you cancel the transmission at this point by selecting **Do not submit**, the status of the electronic message changes to **Error**, and a description of the error is attached to the action log. Select **Send report** to continue the transmission of the same electronic message.

> [!NOTE]
> As of June 6, 2025, **batch-mode submission** of VAT returns through the **Making Tax Digital** feature is **no longer supported**.

## <a id="security-enhancements-feature"></a>Enable the Security enhancements in UK MTD VAT integration (cloud-based deployments only) feature

To meet security requirements, Microsoft updated the direct system-to-system integration of Dynamics 365 Finance with the His Majesty's Revenue and Customs (HMRC) web service that you use to submit VAT returns for companies that are registered for VAT in the United Kingdom. These changes involve the adoption of an Electronic Invoicing service as an intermediary that facilitates secure access to the storage of credentials that are essential for software authorization in the HMRC application programming interfaces (APIs). Use the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature.

> [!IMPORTANT]
> Before enabling the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature, complete all the previous steps described in this article. Completing these steps in advance is essential for proper configuration and compliance.

### Check the system version

The **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature is introduced in Finance version 10.0.43.

It's also available in the following versions of Finance:

- 10.0.41 - 10.0.2015.236
- 10.0.42 - 10.0.2095.186
- 10.0.43 - 10.0.2177.108
- 10.0.44 - 10.0.2263.30

### Import the required ER configuration updates

To work with the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature, import the following versions or later of Electronic Reporting (ER) configurations into Finance:

- MTD VAT model mapping, version 46.**75**, under the Electronic Messages framework model
- MTD VAT authorization format (UK), version 46.**20**, under the Electronic Messages framework model
- MTD VAT web request headers format (UK), version 46.**49**, under the Electronic Messages framework model
- MTD VAT return response importing JSON (UK), version 46.**14**, under the Electronic Messages framework model
- MTD VAT interoperation (UK), version 31.**12**, under the Tax declaration model
  
Learn more about how to import ER configurations in [Import Electronic reporting (ER) configurations from Dataverse](../global/workspace/gsw-import-er-config-dataverse.md).

> [!NOTE]
> When you turn off the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature in your environment, and you submit requests to HMRC - such as retrieving VAT obligations or submitting a VAT return - use the following versions of the ER configurations:
>
> - MTD VAT model mapping, version 46.**72**, under the Electronic Messages framework model
> - MTD VAT authorization format (UK), version 46.**15**, under the Electronic Messages framework model
> - MTD VAT web request headers format (UK), version 46.**47**, under the Electronic Messages framework model
> - MTD VAT return response importing JSON (UK), version 46.**13**, under the Electronic Messages framework model
> - MTD VAT interoperation (UK), version 31.**10**, under the Tax declaration model

### Enable the Electronic Invoicing add-in

To comply with security requirements, enable the **Electronic Invoicing add-in**. This add-in acts as an intermediary, and ensures secure storage and management of credentials that are required for software authorization in the HMRC APIs. Enabling this functionality is a crucial step in maintaining a secure and compliant integration between Finance and the HMRC web service for the submission of VAT returns.

For more information, see [Install the add-in for Electronic invoicing microservices](../global/gs-e-invoicing-set-up-overview.md#install-the-add-in-for-electronic-invoicing-microservices).

### Enable security enhancements in UK MTD VAT integration

> [!IMPORTANT]
> Before you enable the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature in Finance, ensure you complete this step for all legal entities that interact with HMRC's APIs: [Import a package of data entities that includes a predefined EM setup](emea-gbr-mtd-vat-integration-setup.md#entities). Also, make sure you meet the following prerequisites: **Electronic Invoicing add-in** is enabled and the required Electronic Reporting (ER) configuration versions (or later) are imported.

To enable the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature in Finance, follow these steps:

1. Go to **Workspaces** > **Feature management**.
1. In the list of features, search for **Security enhancements in UK MTD VAT integration (cloud-based deployments only)**.
1. Select **Enable now**.

> [!NOTE]
>
> - This feature is for companies that use direct integration of their **cloud-based** Finance instance with MTD VAT APIs of HMRC.
> - When you enable this feature, your **UK MTD VAT TEST** and **UK MTD VAT return** electronic messaging processing automatically updates to enhance the security of your Finance integration for direct submission of VAT returns for your UK VAT registration.
> - The following actions of the **Web service** type change to the **Executable class** type: Retrieve VAT obligations, Test retrieve VAT obligations, Submit VAT return, Test submit VAT return, Request VAT liabilities, and Request VAT payments.
> - After you enable this feature, you can't disable it.

If the status of the  feature shows as unavailable (error), you might not meet the prerequisites. If you meet the prerequisites, but the feature is still unavailable, contact customer support.

After you enable the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature in your Finance sandbox environment, your environment is ready to work with MTD endpoints of HMRC.

### Further details

When you enable the **Security enhancements in UK MTD VAT integration (cloud-based deployments only)** feature in Finance, you don't need to authorize from the **Web application** page. The authorization from the **Web application** page isn't available. Instead, the system automatically controls the authorization period (100 days). It initiates the authorization when required during a request to an HMRC endpoint.

The **Client ID** and **Client secret** fields on the **Web application** page aren't used in the **UK MTD VAT TEST** and **UK MTD VAT returns** processing. The Electronic Invoicing add-in automatically provides client ID and client secret information while it transfers the requests to HMRC endpoints.

[!INCLUDE[footer-include](../../../includes/footer-banner.md)]
