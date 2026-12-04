---
title: Turn on Copilot in Dynamics 365 ERP apps (preview)
description: Learn how to turn on Copilot in Dynamics 365 ERP apps, manage access, plan a phased rollout, and turn the feature off.
author: jkhaira7
ms.author: jkhaira
ms.topic: how-to
ms.date: 12/08/2026
ms.custom: bap-template
ms.reviewer: johnmichalak
ms.collection:
  - bap-ai-copilot
ms.search.region: Global
ai-usage: ai-assisted
---

# Turn on Copilot in Dynamics 365 ERP apps (preview)

> [!IMPORTANT]
> This is a preview feature. Preview features aren't meant for production use and might have restricted functionality. These features are subject to [supplemental terms of use](https://learn.microsoft.com/en-us/legal/microsoft-365/supplemental-terms), and are available before an official release so customers can get early access and provide feedback.

Copilot in Dynamics 365 ERP apps is off by default. To make it available, an administrator completes the following tasks:

1. Make the Dynamics 365 ERP apps agent available in Microsoft 365.
2. Turn on the feature in finance and operations apps.
3. Optional: Roll out Copilot to specific users with finance and operations security roles.

## Prerequisites

Before you turn on Copilot, review the licensing requirements.

### Licensing

Users need an eligible Dynamics 365 license and an eligible Microsoft 365 subscription that provides access to Microsoft 365 Copilot Chat.

- **Full users:** Eligible Finance, Supply Chain Management, Commerce, Project Operations, and Human Resources licenses, including Finance Premium and Supply Chain Management Premium, include the basic embedded experience without an additional Microsoft 365 Copilot license.
- **Microsoft 365 grounding:** An additional eligible Microsoft 365 Copilot entitlement is required for grounding in Microsoft 365 content, such as email, chats, and files.

Licensing doesn't grant additional access to ERP data or actions. Users must have the appropriate finance and operations security permissions.

## Make the agent available in Microsoft 365

Do this step in the Microsoft 365 admin center. It controls which users can use the agent, both in the Microsoft 365 Copilot app and in the pane inside finance and operations apps.

1. Sign in to the [Microsoft 365 admin center](https://admin.microsoft.com) as a global admin or AI admin.
2. Go to **Agents** > **All Agents**.
3. Select **Dynamics 365 ERP apps** to open the agent details.
4. On the agent's details page, select **Activate**.
5. Deploy the agent to all users, or to specific users and groups.

> [!TIP]
> For detailed instructions, see [Governance and lifecycle actions for agents available in Microsoft 365 admin center](/microsoft-agent-365/admin/agent-actions).

## Turn on the feature in finance and operations apps

1. In finance and operations apps, go to **System administration** > **Workspaces** > **Feature management**.
2. If you don't see the feature, select **Check for updates**.
3. Search for **M365 Copilot Chat**.
4. Select the feature, review the preview terms, and then select **Enable now**.
5. Refresh your browser. The Copilot pane doesn't appear until the page reloads.

## (Optional) Plan a phased rollout

When you turn on the feature in Feature management, it's on for the whole environment. To start with a smaller group, such as a pilot team, use finance and operations security roles to control who can open the Copilot pane.

### Step 1: Remove the privilege from the System user role

1. Go to **System administration** > **Security** > **Security configuration**.
2. On the **Role** tab, select **System user**.
3. Select **Privileges**, select **SysM365CopilotChatView**, and then select **Remove**.

> [!IMPORTANT]
> Don't publish yet. If you publish this change before you complete step 2, no one can open Copilot in Dynamics 365 ERP apps.

### Step 2: Give the privilege to the users who need access

Stay on the **Security configuration** page, and choose one of the following options.

#### Option 1: Create a new role for Copilot access

Use this option to give access to a specific list of users.

1. On the **Role** tab, select **Create new**.
2. Enter a name, such as *Copilot in Dynamics 365 ERP apps user*, and then select **OK**.
3. With the new role selected, select **Privileges**, and then select **Add references**.
4. Select the **SysM365CopilotChatView** privilege, and then select **OK**.

#### Option 2: Add the privilege to an existing role

Use this option to give access to everyone who has a specific role, such as a procurement role.

1. On the **Role** tab, select the existing role.
2. Select **Privileges**, and then select **Add references**.
3. Select the **SysM365CopilotChatView** privilege, and then select **OK**.

### Step 3: Publish your changes

1. On the **Security configuration** page, select **Unpublished objects**.
2. Review the changes, and then select **Publish all**.

### Step 4: Assign the new role to users

If you chose option 1, assign the new role to your users. If you chose option 2, skip this step.

1. Go to **System administration** > **Security** > **Assign users to roles**.
2. Select the role that you created.
3. Select **Manually assign / exclude users**.
4. Select the users, and then select **Assign to role**.

After you finish, make sure the users who have access are included in the agent deployment in the Microsoft 365 admin center. Then ask them to refresh their browser.


## Turn off Copilot in Dynamics 365 ERP apps

Choose the option that matches what you want to stop.

| Goal | What to do | Effect |
| --- | --- | --- |
| Remove the pane from finance and operations apps | In Feature management, select the feature, and then select **Disable**. Users refresh their browser. | Users can't open **M365 Copilot** from the app. The agent stays available in the Microsoft 365 Copilot app. |
| Stop data from flowing between Microsoft 365 and finance and operations apps | In the Microsoft 365 admin center, remove access to or uninstall the **Dynamics 365 ERP apps** agent. | The agent isn't available in either place. |
| Limit who can use the agent | In the Microsoft 365 admin center, change the users and groups the agent is deployed to. | Only the users you choose can use the agent. |
| Remove the pane for specific users | In **Assign users to roles**, remove the Copilot access role from those users. Users refresh their browser. | Those users can't open **M365 Copilot** from the app. The agent stays available to them in the Microsoft 365 Copilot app unless you also change the agent deployment. |

> [!NOTE]
> You can't turn off only the data flow and keep the agent. To stop the data flow, remove the agent.
