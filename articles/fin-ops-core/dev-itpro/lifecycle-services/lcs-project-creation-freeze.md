---
title: Lifecycle Services project creation freeze
description: Learn about the freeze on new Lifecycle Services project creation, which scenarios qualify for an exception, and how to submit an exception request.
author: laneswenka
ms.author: laswenka
ms.topic: concept-article
ms.date: 12/04/2026
ai-usage: ai-generated
ms.reviewer: johnmichalak
audience: Developer, IT Pro
ms.search.region: Global
---

# Lifecycle Services project creation freeze

[!INCLUDE [banner](../includes/banner.md)]

Starting February 16, 2026, you can't create new cloud implementation projects in Microsoft Dynamics Lifecycle Services for Dynamics 365 Finance, Dynamics 365 Supply Chain Management, and Dynamics 365 Project Operations. New customers for these products should use the [Microsoft Power Platform admin center](/power-platform/admin/unified-experience/finance-operations-apps-overview) for environment and project management. If your scenario still needs a Lifecycle Services project, you must submit an exception request and get approval from Microsoft before you can create the project.

## What changed

New Lifecycle Services project creation is frozen for new Finance, Supply Chain Management, and Project Operations customers. New deployments go through the Power Platform admin center instead. This change is part of the broader transition to the [Power Platform admin center](/power-platform/admin/unified-experience/finance-operations-apps-overview) as the unified administration experience for these products.

## When did this take effect

The freeze on new Lifecycle Services project creation took effect on February 16, 2026. A code freeze was implemented in January 2026 to prepare for this change.

## Who is affected

This change affects new customers and tenants who start new cloud implementation projects for the following products:

- Dynamics 365 Finance
- Dynamics 365 Supply Chain Management
- Dynamics 365 Project Operations

The freeze also applies when you need a new cloud implementation project for Dynamics 365 Commerce, a Dynamics AX 2012 upgrade, an on-premises to cloud migration, or a tenant-to-tenant migration. In these scenarios, you need an approved exception before you can create the project. For more information, see [Scenarios that qualify for an exception](#scenarios-that-qualify-for-an-exception).

## Who isn't affected

The following scenarios aren't affected by this change:

- **Existing customers** who already have active Lifecycle Services projects can continue to use them.
- **On-premises implementations** can still create Lifecycle Services projects as needed.

## What to do instead

New customers should use the [Power Platform admin center](https://aka.ms/OneAdmin-Overview) to manage their Finance, Supply Chain Management, and Project Operations environments. The Power Platform admin center provides a unified administration experience for these products.

Existing customers can use the self-service migration feature, now available in public preview, to move management of eligible environments from Lifecycle Services to the Power Platform admin center. Migration is a one-way, per-environment operation. For preparation, limitations, and step-by-step instructions, see [Migrate finance and operations environments from Lifecycle Services to Power Platform admin center](migrate-lifecycle-services-environments-power-platform-admin-center.md).

## Exception process

If you have a business-critical need to create a new Lifecycle Services project, you can submit an exception request through the [Exception Request Form for Dynamics Lifecycle Services Project Creation](https://aka.ms/LCSProjectCreationException). Microsoft reviews exception requests on a case-by-case basis. Approval isn't guaranteed and depends on the specific circumstances of the request.

### Scenarios that qualify for an exception

You can request an exception for the following scenarios:

- **Dynamics 365 Commerce**: You need Lifecycle Services to deploy and manage Commerce components, such as Commerce Scale Units, for a new Commerce implementation. Commerce in the Power Platform admin center is currently in preview, and this scenario qualifies only until it's generally available. For more information, see [Manage Dynamics 365 Commerce deployments in Power Platform admin center (preview)](../../../commerce/dev-itpro/commerce-power-platform-admin-center.md).
- **Dynamics AX 2012 upgrade**: You're upgrading from Dynamics AX 2012 to finance and operations apps. For more information, see [Upgrade from AX 2012 to finance and operations](../migration-upgrade/upgrade-overview-2012.md).
- **On-premises to cloud migration**: You're moving a finance and operations on-premises implementation to the cloud. For more information, see [Move Lifecycle Services implementation projects from on-premises to the cloud](move-on-prem-to-cloud.md).
- **Tenant-to-tenant migration**: You're moving a Lifecycle Services implementation project to a different Microsoft Entra tenant. For more information, see [Move Lifecycle Services implementation projects to different Microsoft Entra tenants](../get-started/move-lcs-implementation-project-tenant.md).

> [!NOTE]
> Some of these scenarios qualify only for a limited time, and Microsoft might retire them. The exception request form always lists the scenarios that Microsoft currently accepts.

### What you need before you request an exception

Before you submit a request, gather the following information:

- **Tenant ID**: The Microsoft Entra tenant ID for your organization. To find it, see [How to find your Microsoft Entra tenant ID](/entra/fundamentals/how-to-find-tenant).
- **Licenses**: The primary licenses that you purchased for this request: Dynamics 365 Finance, Dynamics 365 Supply Chain Management, Dynamics 365 Commerce, or Dynamics 365 Project Operations. The tenant must have active, purchased licenses that match the scenario that you select. Lifecycle Services also requires a minimum number of base licenses to create an implementation project. For more information, see [Licenses required to create an implementation project](expired-subscription-data-deletion.md#licenses-required-to-create-an-implementation-project).
- **Lifecycle Services geography**: The Lifecycle Services endpoint where you need the project. Microsoft grants the exception for the geography that you select. For the list of geographies and endpoints, see [Supported geographies and endpoints](../deployment/deployment-options-geo.md#supported-geographies-and-endpoints).
- **Source and target tenant IDs**: For a migration, the tenant ID of the source tenant that you're migrating from. For a tenant-to-tenant migration, also the tenant ID of the target tenant. The target tenant must also have licenses.
- **Email contacts**: The email addresses of other people to notify about the request.

### Request an exception

1. Open the [Exception Request Form for Dynamics Lifecycle Services Project Creation](https://aka.ms/LCSProjectCreationException).
2. In **Tenant ID**, enter your Microsoft Entra tenant ID.
3. In **Primary Licenses Purchased**, select every primary license that applies to the request.
4. In **Choose your LCS geography location**, select the Lifecycle Services endpoint where you need the project.
5. In **Reason for Exception Request**, select the scenario that matches your request.
6. If your scenario is a migration, enter the source tenant ID in **Source Tenant Id**. For a tenant-to-tenant migration, also enter the target tenant ID in **Target Tenant Id**.
7. Optionally, in **Additional Comments**, add context that helps Microsoft review your request, such as your project timeline.
8. In **Email Contacts**, enter the email addresses of other people to notify. Separate multiple addresses with semicolons.
9. Choose whether you want Microsoft to contact you about the request, and then select **Submit**.

### After you submit a request

After you submit the form, Microsoft reviews the request and sends updates to the email contacts that you entered. If Microsoft approves the request, the exception applies to the Lifecycle Services geography that you selected, and you can create the project there.

## Timeline and key milestones

| Date | Milestone |
|------|-----------|
| January 2026 | Code freeze in preparation for the Lifecycle Services project creation freeze |
| February 16, 2026 | New Lifecycle Services project creation frozen for new customers |
| September 2026 | Self-service environment migration available in public preview for existing Lifecycle Services customers |

[!INCLUDE[footer-include](../../../includes/footer-banner.md)]
