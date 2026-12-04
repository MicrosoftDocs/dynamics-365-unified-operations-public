---
# required metadata

title: Install and set up preboarding in Dynamics 365 Human Resources (preview)
description: Learn how to set up preboarding in Microsoft Dynamics 365 Human Resources after you set up the HR Recruiting app.
author: ramagadu
ms.date: 12/01/2026
ms.topic: how-to
ms.reviewer: twheeloc
# optional metadata

ms.search.form: HRMParameters
# ROBOTS: 
audience: Application User
# ms.devlang: 

# ms.tgt_pltfrm: 
ms.assetid: 
ms.search.region: Global
# ms.search.industry: 
ms.author: ramagadu
ms.search.validFrom: 2026-10-23
ms.dyn365.ops.version: Human Resources

---

# Install and set up preboarding in Dynamics 365 Human Resources (preview)

[!INCLUDE [banner](../includes/banner.md)]

[!include [Applies to Human Resources](../includes/applies-to-hr.md)]

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

This article describes how to set up preboarding in Microsoft Dynamics 365 Human Resources after you set up the HR Recruiting app.
Preboarding in Dynamics 365 Human Resources (preview) is part of the Dynamics 365 Human Resource recruiting add-on and Dynamics 365 Human Resources careers. Set up the Recruiting app first, and then complete the steps in this article. For the requirements, see [Prerequisites for preboarding](hr-preboarding-prerequisites.md).

## Set up the Recruiting app

Follow these articles:

1. [Set up the HR Recruiting app](hr-recruit-setup.md) - describes the prerequisites and recruitment feature.

1. [Set up the careers site in the HR Recruiting app](hr-recruit-career.md) - describes the installation of the **Dynamics 365 Human Resources careers** app and the activation of the site.

If you already installed the Recruiting app and the careers site, update both apps to the latest version. In the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), go to **Resources** > **Dynamics 365 apps**. Install or update the **Dynamics 365 Human Resource recruiting add-on** first, and then the **Dynamics 365 Human Resources careers** app.

During the installation, the Recruiting add-on checks if your version of Human Resources supports preboarding. Preboarding requires Human Resources version 10.0.50 or later.

- If it's supported, the installation adds the **HCM Recruiting Preboarding** solution, which contains the preboarding flows, and creates the Human Resources virtual tables that preboarding uses. The first installation or update that includes preboarding can take longer than usual.
- If it isn't supported, the installation skips the **HCM Recruiting Preboarding** solution. The rest of the Recruiting app, such as offer management, installs and works as usual. After you upgrade Human Resources, add preboarding as described in [Add preboarding after you upgrade Human Resources](#add-preboarding-after-you-upgrade-human-resources).
- If Human Resources offers only some of the preboarding data entities, for example, because an update didn't finish, the installation stops and lists them. Finish updating Human Resources, and then select **Retry installation**.

> [!NOTE]
> If the installation fails, select **Retry installation**. The installation reuses the tables that it already created.

### Add preboarding after you upgrade Human Resources

If you installed the Recruiting add-on and the Human Resources version is earlier than 10.0.50, you didn't install preboarding. After you upgrade Human Resources to version 10.0.50 or later, install the Recruiting add-on again to add it.

To install the add-on, follow these steps:

1. Sign in to [Power Apps](https://make.powerapps.com/), and select the environment where the Recruiting add-on is installed.
1. Select **Solutions**, and then select the **Managed** tab.
1. Select **HCM Recruiting anchor solution** (`msdyn_HCMRecruitingAnchor`), and then select **Delete**. This solution contains no components, so deleting it doesn't remove anything else. It lets the Power Platform admin center offer the Recruiting add-on for installation again.
1. In the [Power Platform admin center](https://admin.powerplatform.microsoft.com/), select your environment, and then select **Resources** > **Dynamics 365 apps**.
1. Select **Install app**, search for **Dynamics 365 Human Resource recruiting add-on**, and install it. You keep your Recruiting data and settings. The installation adds the **HCM Recruiting Preboarding** solution and creates the preboarding tables, which can take an hour or more.
1. When the **Status** is **Installed**.
2. Set up the connection reference, turn on the preboarding flows, and set up the careers site for preboarding, including the telemetry flow.

> [!IMPORTANT]
> You can't remove the preboarding tables after you create them.

### Turn on preboarding in Dynamics 365 Human Resources

1. In Dynamics 365 Human Resources, open the **Feature management** workspace, and select **Check for updates**.
1. Turn on these two features, in this order:

   1. **Enhanced recruiting candidate experience (preview)**. It adds the **Candidates (preview)** page.
   1. **Preboarding (preview)**. It adds the **Preboarding (preview)** tabs on the **Human resources parameters** page and in the **Onboarding** workspace.

1. Go to **Human resources** > **Setup** > **Human resources parameters**.
1. On the **Preboarding (preview)** tab, set **Enable preboarding** to **Yes**, and then select **Save**.

Set up preboarding for each legal entity. Repeat steps 3 and 4 in each legal entity that uses preboarding.
For more information about configuration, see [Configure preboarding](hr-preboarding-configuration.md).

> [!IMPORTANT]
> If the legal entity already has candidates, don't run **Process candidate statuses** until you finish configuring preboarding. The job always places existing candidates as **Offer first**, whatever the **Offer timing** type is. For more information, see [Update existing candidates](hr-preboarding-configuration.md#update-existing-candidates).

### Use preboarding with offer management

If you use offer management in the Recruiting app, turn it on in the Recruiting app under **Setup** > **Offer management**, and set **Enable offer management** to **Yes**.

We recommend that offers wait for the candidate's lifecycle in Human Resources when you use preboarding with offer management.

1. In the Recruiting app, go to **Setup** > **Preboarding (preview)**.
1. Select **Edit**, set **Enable preboarding** to **Yes**.
1. Select **Save**.

When this setting is on, you can create an offer for an applicant with a **Ready for offer** status, and only one offer per applicant. **New Offer** and the offer's **Applicant** lookup list only those applicants. The same check applies when an offer is created by import or through the API, or when an offer's applicant is changed. By using **Preboarding first**, the applicant reaches **Ready for offer** after preboarding and the pre-employment check are completed. By using **Offer first**, the applicant has a **Ready for offer** status at the start.

This setting is available only when preboarding is installed. On Human Resources versions earlier than 10.0.50, the page shows "Couldn't read the preboarding setting. Try again later." You can ignore this message as offers work.

### Set up the connection reference

The Recruiting setup covers every connection reference that preboarding uses except one. Preboarding uses the **Recruiting FinOps connection** to attach the documents that candidates upload to the candidate in Dynamics 365 Human Resources.

1. In [Power Apps](https://make.powerapps.com/), select **Solutions** > **Default solution** > **Connection references**.
1. Open **Recruiting FinOps connection**, add a new or existing **Fin & Ops apps (Dynamics 365)** connection, and make sure that it's turned on.

### Preboarding flows

The preboarding flows are in the **HCM Recruiting Preboarding** solution.
To turn on the flows after the Recruiting add-on installation is complete, follow these steps:

1. In [Power Apps](https://make.powerapps.com/), select **Solutions**, and then select the **Managed** tab.
1. Open **HCM Recruiting Preboarding**, and then select **Cloud flows**. If you don't see this solution, preboarding wasn't installed. For more information, see [Add preboarding after you upgrade Human Resources](#add-preboarding-after-you-upgrade-human-resources).
1. Turn on every flow that's off.
1. Run **Preboarding Flow F4 - Address Setup Daily Refresh** once. It copies the address and contact information purposes from Human Resources for the first time. After that, it runs daily.

The following flows copy address setup from Human Resources and record careers site errors:

| Flow | Description |
| --- | --- |
| Preboarding Flow B4 - Postal code validation | When ZIP/postal code validation is turned on in Human Resources, checks the candidate's postal codes against the Human Resources postal code list before any address is written. Called by Flow B. |
| Preboarding Flow F1 - Address parameters sync | Copies the ZIP/postal code validation setting from Human Resources to Dataverse. |
| Preboarding Flow F2 - Purpose sync | Copies the address and contact information purposes from Human Resources to Dataverse. |
| Preboarding Flow F3 - Purpose translation sync | Copies the translated purpose descriptions from Human Resources to Dataverse. |
| Preboarding Flow F4 - Address setup daily refresh | Runs daily, and brings the purposes and the ZIP/postal code validation setting in Dataverse back in step with Human Resources. |
| Preboarding Flow X - Portal failure telemetry | Records errors that the careers site reports. Called from the careers site. For more information, see [Add the telemetry flow to the careers site](#add-the-telemetry-flow-to-the-careers-site). |

### Set up the careers site for preboarding

#### Give the careers site access to Human Resources data

> [!IMPORTANT]
> Complete this step even if you use preboarding on its own. Without it, candidates can't select values such as their country/region, state, ID type, or skills on the careers site, and can't complete preboarding.

Candidates don't have a user in Human Resources. When the careers site shows the following lists from Human Resources:

- countries/regions
- states
- postal codes
- identification types
- issuing agencies
- skills
- rating levels
- education levels
- certificate types
- screening types

 Human Resources reads them as the anonymous access user. That user needs read access to those lists.

1. In Dynamics 365 Human Resources, go to **System administration** > **Users** > **Users**.
1. Select the user that the careers site uses, or create one. For example, create a user named **Careers site** that doesn't belong to a person.
1. Select **Assign roles**, and assign these roles:

   - **Dataverse Virtual entity anonymous user**
   - **Portal authenticated user for Recruitment**

1. Go to **System administration** > **Setup** > **System parameters**, and select the **Power Apps Portals** tab.
1. In **Anonymous access user id**, enter the user, and then select **Save**.

If a user is already set in **Anonymous access user id**, for example, because you set up the careers site for recruiting, check that it has both roles.

The **Portal authenticated user for Recruitment** role gives read-only access to these lists. It doesn't give access to candidate data. Candidates can only see and change their own preboarding information using the **Preboarding Candidate** web role on the careers site.

For more information, see [Enable careers to access Dynamics 365 Human Resources virtual entities](hr-recruit-career.md#enable-careers-to-access-dynamics-365-human-resources-virtual-entities).

#### Add the telemetry flow to the careers site

The careers site uses the **Preboarding Flow X - Portal Failure Telemetry** cloud flow to record errors that candidates run into on the preboarding pages. Add the flow to the site, and give the **Preboarding Candidate** web role access to it. Without this step, those errors aren't recorded. Candidates can still complete preboarding.

Before you start, make sure that the **HCM Recruiting Preboarding** solution is installed and that **Preboarding Flow X - Portal Failure Telemetry** is turned on. For more information, see [Preboarding flows](#preboarding-flows).

1. Sign in to [Power Pages](https://make.powerpages.microsoft.com/), and select the environment where the careers site is installed.
1. Select the careers site, and then select **Edit**.
1. Go to the **Set up** workspace, and under **Integrations** > **Cloud flows**.
1. Under **Cloud flows in this site**, look for **Preboarding Flow X - Portal Failure Telemetry**.

   - If it's listed and shows a register icon, select the icon to register the flow.
   - If it's listed, check that **Roles** includes **Preboarding Candidate**. If it doesn't, edit the flow, select **+ Add roles**, select **Preboarding Candidate**, and then select **Save**.
   - If it isn't listed, select **+ Add cloud flow**, search for and select **Preboarding Flow X - Portal Failure Telemetry**, select **+ Add roles**, select **Preboarding Candidate**, and then select **Save**.

Give access only to the **Preboarding Candidate** web role. Don't add **Anonymous Users** or **Authenticated Users**.

Repeat these steps after you update the careers site, after you move the site to another environment, and after you add preboarding to an existing installation, as described in [Add preboarding after you upgrade Human Resources](#add-preboarding-after-you-upgrade-human-resources).

#### Candidate sign in

Candidates who don't have an account on the careers site yet accept their invitation by creating one. We recommend that you let them sign up with a trusted identity provider, such as Microsoft Entra External ID, Microsoft, Google, or LinkedIn. For more information, see [Configure external identity providers](hr-recruit-career.md#configure-external-identity-providers).

#### Make the site public

In Power Pages, under **Set up** > **Site visibility**, ensure that the site is **Public**. If the site is private, candidates can't access the sign-in page.

### User access

HR users who work with preboarding in Dynamics 365 Human Resources must have the **Human resource assistant** security role, or both the **Human resource assistant** and **Human resource manager** roles. The **Human resource manager** role on its own isn't enough. These roles give access to the **Candidates (preview)** page, the preboarding actions, the preboarding setup pages, and the **Preboarding (preview)** tab of the **Onboarding** workspace.

To assign a role, go to **System administration** > **Users** > **Users**, select the user, and then select **Assign roles**.

You don't need to create new security roles. Dynamics 365 Human Resources adds preboarding access to the existing **Human resource assistant** and **Human resource manager** roles, and to the **Recruiting application** role that the preboarding flows use to connect to Human Resources.

### Confirm setup

1. In Dynamics 365 Human Resources, go to **Human resources** > **Recruitment** > **Candidates (preview)**, and select a test candidate whose status is **Ready for preboarding** and who has a primary email address.
1. On the **Preboarding** tab, select **Initiate**, and confirm.
1. Check that the invitation email arrives, and that its link opens the careers site.
1. Open the invitation link, sign in as the test candidate, and start preboarding. On the **Address** step, check that the **Country/region** list shows your countries and regions. If it's empty, see [Give the careers site access to Human Resources data](#give-the-careers-site-access-to-human-resources-data).
1. In Power Pages, under **Set up** > **Cloud flows**, check that **Preboarding Flow X - Portal Failure Telemetry** is listed with the **Preboarding Candidate** role.

If the invitation doesn't arrive, in Power Apps, check the run history of **Preboarding Flow A - Initiate**. On the **Human resources parameters** page, check the **Career portal URL** on the **Preboarding (preview)** tab.

## Related information

- [Prerequisites for preboarding](hr-preboarding-prerequisites.md)
- [Configure preboarding](hr-preboarding-configuration.md)
- [Set up the HR Recruiting app](hr-recruit-setup.md)
- [Set up the careers site in the HR Recruiting app](hr-recruit-career.md)
