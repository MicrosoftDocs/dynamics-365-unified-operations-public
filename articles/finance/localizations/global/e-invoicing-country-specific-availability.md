---
title: Availability of Electronic Invoicing Service features by country or region
description: Learn about the out-of-box features that are available for each country or region, including overviews on generally available features.
author: ilikond
ms.author: ikondratenko
ms.topic: concept-article
ms.date: 11/30/2026
ms.custom: 
  - bap-template
ms.reviewer: johnmichalak
---

# Availability of Electronic Invoicing Service features by country or region

[!INCLUDE [banner](../../includes/banner.md)]

The availability of Electronic Invoicing Service globalization features depends on the country or region where you're located. Although some features are generally available, others are still in preview.

> [!NOTE]
> This article relates only to the globalization features introduced in the scope of the Electronic Invoicing Service. It doesn't cover other approaches for supported e-Invoicing capabilities for some countries or regions that are designed based on built-in X++ code and the Electronic Messaging framework.
> For more information, see [Electronic Invoicing](gs-e-invoicing-service-overview.md) and [Electronic messaging](../../general-ledger/electronic-messaging.md).

## Generally available features

The following table shows the Electronic invoicing globalization features that are generally available.

| Country or region | Globalization feature name | Business documents |
|-------------------|----------------------------|--------------------|
| Australia | [Electronic invoicing for Australia and New Zealand](../apac/gs-apac-aus-nzl-electronic-invoices.md) | Sales invoices and project invoices |
| Austria | Austrian electronic invoices (AT) | Sales invoices and project invoices |
| Belgium | [Belgian electronic invoice (BE)](../belgium/emea-bel-e-invoices.md) | Sales invoices and project invoices |
| Chile | [Chilean electronic invoice (CL)](../iberoamerica/ltm-chile-elec-invo-conncection.md) | Sales invoices, project invoices, and packing slips |
| Chile | [Chilean electronic invoice (CL)](../iberoamerica/ltm-chl-vend-e-invoice.md) | Import vendor invoices |
| Colombia | [Colombia Electronic Invoice (CO)](../iberoamerica/ltm-colombia-electronic-invoice-configuration.md) | Sales invoices and project invoices |
| Costa Rica | [Costa Rica electronic invoice (CRI)](../iberoamerica/ltm-costa-rica-ei-connect-configuration.md) | Sales invoices and project invoices |
| Denmark | [Danish electronic invoice (DK)](../denmark/gs-e-invoicing-dk-get-started.md) | Sales invoices and project invoices |
| Egypt | [Egyptian electronic invoice (EG)](../mea/gs-e-invoicing-eg-get-started.md) | Sales invoices and project invoices |
| Estonia | [Estonian electronic invoice (EE)](https://support.microsoft.com/en-US/servicing/dynamics/d365/hotfix/2020/03/a-country-specific-update-for-estonia-to-support-export-of-customers-electronic-invoices-in-microsof) | Sales invoices and project invoices (format generation only) |
| Europe | [PEPPOL electronic invoice](https://support.microsoft.com/en-US/servicing/dynamics/d365/update/2019/02/an-update-for-european-union-to-support-export-of-customers-electronic-invoices-in-peppol-bis-3-form) | Pan-European Public Procurement Online (PEPPOL) sales invoices and project invoices (format generation only) |
| Europe | [PEPPOL vendor invoice import](../europe/emea-peppol-import.md) | PEPPOL import vendor invoices |
| Finland | [Finnish electronic invoice (FI)](https://support.microsoft.com/en-US/servicing/dynamics/d365/update/2020/07/a-country-specific-update-for-finland-to-support-export-of-customers-electronic-invoices-in-microsof) | Sales invoices and project invoices (format generation only) |
| France | [French Chorus Pro submission (FR)](../france/e-invoicing-fr-get-started.md) | Sales invoices and project invoices |
| France | [French Chorus Pro vendor invoice import (FR)](../france/e-invoicing-fr-get-started.md#receive-electronic-invoices) | Import vendor invoices |
| France | [French electronic invoice (FR)](../france/emea-fra-einv-ereport.md) | Sales invoices and project invoices via EDICOM |
| Germany | [German electronic invoice (DE)](../germany/emea-deu-cust-e-invoices.md) | Sales invoices and project invoices (format generation only) |
| Indonesia | [Indonesian electronic invoice (ID)](../indonesia/gs-e-invoicing-id-get-started.md) | Sales invoices, project invoices, and vendor invoices |
| Italy | [Italian FatturaPA (IT)](../italy/gs-e-invoicing-ita-fatturapa-get-started.md) | Sales invoices and project invoices, and vendor invoices |
| Malaysia | [Malaysian electronic invoicing (MY)](../malaysia/apac-mys-e-invoices.md) | Sales invoices, project invoices, and self invoices |
| Netherlands | Dutch electronic invoice (NL) | Sales invoices and project invoices |
| New Zealand | [Electronic invoicing for Australia and New Zealand](../apac/gs-apac-aus-nzl-electronic-invoices.md) | Sales invoices and project invoices |
| Norway | [Norwegian electronic invoice (NO)](../norway/emea-nor-e-invoices.md) | Sales invoices and project invoices (format generation only) |
| Panama | [Panama Electronic Invoice (PA)](../iberoamerica/ltm-panama-ei-connec-configuration.md) | Sales invoices and project invoices |
| Paraguay | [Paraguay Electronic Invoice (PY)](../iberoamerica/ltm-paraguay-electronic-invoice-configuration.md) | Sales invoices, project invoices, and packing slips |
| Poland | [Polish electronic invoice (PL)](../poland/gs-e-invoicing-pol-get-started.md) | Sales invoices, project invoices, and advance invoices |
| Saudi Arabia | [Saudi Arabian Zatca submission (SA)](../mea/gs-e-invoicing-sa-get-started.md) | Sales invoices and project invoices |
| Saudi Arabia | [Saudi Arabian Zatca compliance check (SA)](../mea/gs-e-invoicing-sa-onboarding.md) | Onboarding process |
| Singapore | [Singaporean electronic invoice (SG)](../singapore/apac-singapore-electronic-invoices.md) | Sales invoices and project invoices |
| Spain | Spanish electronic invoice (ES) | Sales invoices and project invoices |
| United Arab Emirates | [UAE electronic invoice (AE)](../mea/uae-e-invoicing.md) | Sales invoices and project invoices, and vendor invoices |
| Uruguay | [Uruguay Electronic Invoice (UY)](../iberoamerica/ltm-uruguay-electronic-invoice-configuration.md) | Sales invoices, project invoices, and packing slips |

> [!IMPORTANT]
> Microsoft planned to transition NF-e/NFS-e and CFDI to the Electronic Invoicing service. For quite a while, the features and formats for NF-e/NFS-e were in preview in Brazil, and those for CFDI were in preview in Mexico. However, because of a lack of interest in adoption and transition to the new approach, Microsoft is still evaluating the timing of the switch to the Electronic Invoicing service platform in those countries or regions. The format of these documents doesn't contain the latest compliance changes that were published since the preview release. In the meantime, continue to use the built-in X++ implementations in Brazil and Mexico. **These implementations are kept up to date with the legislation.** For more information, see [Brazil NF-e process overview](../brazil/latam-bra-nf-e-process.md) and [Electronic invoices (CFDI)](../iberoamerica/latam-mex-CFDI-electronic-invoices.md).

> [!NOTE]
> Electronic invoicing capabilities for Brazil (NF-e for goods and NFS-e for services) are implemented in Dynamics 365 Finance by using Electronic Reporting (ER) configurations and country-specific localization features.  
> 
> As part of the Brazil tax reform updates, the generation of NF-e and NFS-e XML formats was transitioned to the Electronic Reporting framework to support evolving tax rules and classifications.
> 
> NF-e documents continue to be submitted to SEFAZ by using existing integration mechanisms in Finance, while NFS-e (Federal and São Paulo formats) are generated as XML files that require integration or a third-party solution for submission and digital signature.
> 
> For Brazil, don't use the Electronic Invoicing Service. Instead, use the built-in localization and ER-based configurations for compliant electronic invoice generation.

## Preview features

The following table shows the Electronic invoicing Service globalization features that are currently in preview.

| Country or region | Globalization feature name | Business documents |
|-------------------|----------------------------|--------------------|
| Brazil | Brazilian NF-e (BR)| Fiscal document model 55, correction letters, cancellations, and discards |
| Brazil | Brazilian NFS-e ABRASF Curitiba (BR) | Service fiscal documents |
| Brazil | Brazilian NF-e import from e-mail (BR) | Fiscal document model 55 |
| Mexico | Mexican CFDI Interfactura (MX) | Sales invoices, packing slips, inventory transfers, payment complements, and cancellations |
