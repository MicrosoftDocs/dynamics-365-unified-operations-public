---
title: Overview of Copilot capabilities in finance and operations apps
description: Learn about Copilot capabilities in finance and operations apps, how to use them, and guidelines for using AI responsibly.
author: cabeln
ms.author: cabeln
ms.reviewer: kamaybac
ms.search.form:
ms.topic: overview
ms.date: 12/03/2026
ms.update-cycle: 180-days
audience: Application User
ms.search.region: Global
ms.custom: bap-template
ms.collection:
  - bap-ai-copilot
ai-usage: ai-assisted
---

# Overview of Copilot capabilities in finance and operations apps

[!INCLUDE [banner](../includes/banner.md)]

Copilot gives users access to AI capabilities that augment the application experiences and functionality of finance and operations apps.

## Types of Copilot experiences

Copilot brings a growing set of skills that help users complete various tasks. It can appear in many different user experiences. Here are some examples:

- **Copilot pane**: Select the **Copilot** button at the top of a page to open the switcher. Choose **M365 Copilot** to work with ERP data or **App Chat** for help and guidance in a pane alongside the application. Learn more in [The Copilot button](#the-copilot-button).
- **Embedded**: These Copilot features add intelligent capabilities to the application itself. In this way, they bring AI to the center of the application experience. For example, in the [Confirmed purchase orders with changes workspace](../../../supply-chain/procurement/purchase-order-changes-after-confirmation.md), AI capabilities that are built into the page help users understand and react to changes in confirmed purchase orders.
- **Outside**: External agents help orchestrate across different apps and tasks. For example, users can use Copilot to ask questions about finance and operations data. For more information, go to [Chat with finance and operations data](../../dev-itpro/copilot/chat-with-fno-data.md).

## The Copilot button

When Copilot in Dynamics 365 ERP apps is enabled, selecting the **Copilot** button at the top of a page opens a switcher with two options: **M365 Copilot** and **App Chat**. Select an option to open its pane on the right side of the page.

The following table compares the two experiences.

| | M365 Copilot (preview) | App Chat |
| --- | --- | --- |
| **What it is** | Microsoft 365 Copilot with the Dynamics 365 ERP apps agent | The existing Copilot sidecar in finance and operations apps |
| **Use it to** | Find, analyze, create, update, and delete ERP records, using the page and record you have open | Get help with how to use the app, and use your organization's Copilot extensions |
| **What it draws on** | Your finance and operations data, within your security roles | Public documentation for finance and operations apps, plus any knowledge your administrator adds |
| **Learn more** | [Use Copilot in Dynamics 365 ERP apps](copilot-erp-use.md) | [Generative help and guidance with Copilot](copilot-generative-help.md) |

> [!IMPORTANT]
> Copilot in Dynamics 365 ERP apps is a preview feature. Use it only in sandbox environments, not in production environments.

:::image type="content" source="media/copilot-erp-switcher.png" alt-text="Screenshot of the open Copilot switcher showing the M365 Copilot and App Chat options.":::

## Available Copilot features in all finance and operations apps

[!INCLUDE[ai-all-finops-apps](../../../../finops-shared/ai-all-fin-ops.md)]

### Dynamics 365 Commerce

[!INCLUDE[copilot-commerce](../../../../finops-shared/copilot-commerce.md)]

### Dynamics 365 Finance

[!INCLUDE[copilot-finance](../../../../finops-shared/copilot-finance.md)]

[!INCLUDE[ai-finance](../../../../finops-shared/ai-finance.md)]

### Dynamics 365 Project Operations

[!INCLUDE[copilot-project-operations](../../../../finops-shared/copilot-project-operations.md)]

[!INCLUDE[ai-project-operations](../../../../finops-shared/ai-project-operations.md)]

### Dynamics 365 Supply Chain Management

[!INCLUDE[copilot-scm](../../../../finops-shared/copilot-scm.md)]

[!INCLUDE[ai-scm](../../../../finops-shared/ai-scm.md)]

## Responsible AI

Microsoft is committed to applying [responsible AI practices](../../dev-itpro/responsible-ai/responsible-ai-overview.md) with Copilot. We ensure user privacy through stringent data protection measures and oversee content generation to maintain relevance and safety. To learn more about responsible AI practices in Microsoft finance and operations apps, read the following articles:

- [Responsible AI FAQs for the Microsoft Dynamics 365 finance and operations platform](/dynamics365/fin-ops-core/dev-itpro/responsible-ai/responsible-ai-overview)
- [Responsible AI FAQs for Dynamics 365 Supply Chain Management](/dynamics365/supply-chain/responsible-ai-overview)
- [Responsible AI FAQs for Dynamics 365 Finance](/dynamics365/finance/transparency-note)
- [Responsible AI FAQs for Dynamics 365 Human Resources](/dynamics365/human-resources/transpar-note-hr)
- [Responsible AI FAQs for Microsoft Dynamics 365 Commerce](/dynamics365/commerce/responsible-ai/responsible-ai-overview)
- [Responsible AI FAQs for Microsoft Dynamics 365 Project Operations](/dynamics365/project-operations/responsible-ai/responsible-ai-overview)

## Next steps

- [Enable Copilot capabilities in finance and operations apps](../../dev-itpro/copilot/enable-copilot.md)
- [Extend Copilot capabilities in finance and operations apps](../../dev-itpro/copilot/extend-copilot.md)
