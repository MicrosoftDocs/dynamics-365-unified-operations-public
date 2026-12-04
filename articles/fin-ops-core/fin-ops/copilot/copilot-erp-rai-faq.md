---
title: Responsible AI FAQ for Copilot in Dynamics 365 ERP apps (preview)
description: Learn how Copilot in Dynamics 365 ERP apps uses AI and data, its limitations, and the controls available to administrators.
author: jkhaira7
ms.author: jkhaira
ms.topic: faq
ms.date: 12/08/2026
ms.custom:
  - bap-template
  - responsible-ai-faqs
ms.reviewer: johnmichalak
ms.collection:
  - bap-ai-copilot
ms.search.region: Global
ai-usage: ai-assisted
---

# Responsible AI FAQ for Copilot in Dynamics 365 ERP apps (preview)

> [!IMPORTANT]
> This is a preview feature. Preview features aren't meant for production use and might have restricted functionality. These features are subject to [supplemental terms of use](https://learn.microsoft.com/en-us/legal/microsoft-365/supplemental-terms), and are available before an official release so customers can get early access and provide feedback. Use this feature only in sandbox environments.

These frequently asked questions describe the AI technology in Copilot in Dynamics 365 ERP apps, how it uses data, and what to consider for responsible use.

## What is Copilot in Dynamics 365 ERP apps?

In finance and operations apps, select **Copilot** to open the switcher, and then select **M365 Copilot**. It opens a Microsoft 365 Copilot chat pane that runs the **Dynamics 365 ERP apps** agent. Users ask questions about their enterprise resource planning (ERP) data in plain language, and can ask Copilot to create, update, or delete records. The same agent is also available in the Microsoft 365 Copilot app.

The **App Chat** option opens the existing Copilot sidecar for generative help and guidance.

## What can it do?

- Look up records, including the record that's open on the current page.
- Analyze and summarize lists of records, with totals and groupings.
- Create, update, and delete records after the user reviews and allows each change.

Learn more in [Use Copilot in Dynamics 365 ERP apps](copilot-erp-use.md).

## What is its intended use?

Business users of finance and operations apps use Copilot to find, analyze, and update ERP data that they already have permission to work with.

Copilot doesn't replace review of business records. Users should check answers and changes against the source records before they act on them.

## How was it evaluated? What metrics are used to measure performance?

The D365 ERP App was evaluated through rigorous testing across a range of scenarios in Finance and Operations apps, including the procure-to-pay business process. The evaluation dataset contains over thousands of examples and covers both action (Create/Update/Delete) and non-action (Read) operations. Performance was measured on task success rate (TSR), groundedness, recency, structure, depth, latency, cost (token count) and user satisfaction ratings. We also assessed the overall impact on user productivity and application usability. In addition, the App was tested on critical non-ERP scenarios, such as harmful content, security and compliance, and groundedness. These tests used both single-turn and multi-turn examples, and the App performed satisfactorily.

## How does Copilot process a request?

1. A user selects **Copilot** > **M365 Copilot** in a finance and operations app and enters a prompt.
2. The app sends the prompt to Microsoft 365 Copilot, along with the current page and selected record.
3. The **Dynamics 365 ERP apps** agent reads finance and operations data through the Dynamics 365 ERP MCP server, as the signed-in user. When the user allows a change, the agent creates, updates, or deletes data the same way.
4. Copilot returns the answer in the pane.

The pane embeds the Microsoft 365 Copilot experience and uses the same **Dynamics 365 ERP apps** agent that's available in the Microsoft 365 Copilot app.

## What data does Copilot use?

| Data | Used for |
| --- | --- |
| The user's prompt and the conversation history | Understanding the question and follow-up questions |
| Page context: the current page and selected record | Resolving references such as "this customer." Sent only from the pane inside the app. |
| Finance and operations data that the user can access | Building the answer |

## Can Copilot see data I don't have access to?

No. Copilot uses your finance and operations security roles.

- Copilot runs as the signed-in user. The MCP server filters entities, fields, actions, and data based on the user's finance and operations security roles.
- Users can't get data through Copilot that they can't open in the app, and can't make changes that they can't make in the app.

## Is it safe to use in a production environment?

No. Copilot in Dynamics 365 ERP apps is a preview feature. Use it only in sandbox environments, not in production environments. Preview terms still apply.

## What are the limitations, and how can users minimize their impact?

- **Answers can be wrong.** Copilot uses generative AI. Users should check answers against the source records before they act on them. Learn more in [Use Copilot in Dynamics 365 ERP apps](copilot-erp-use.md).
- **Changes can target the wrong record or value.** Copilot asks the user to allow each create, update, or delete. Users should review the record ID, legal entity, and values before they allow a change.

For the current list, see [Known limitations](copilot-erp-use.md#known-limitations).

## What controls do administrators have?

| Control | Where | What it does |
| --- | --- | --- |
| Turn Copilot in Dynamics 365 ERP apps on or off | Feature management in finance and operations apps | Shows or hides Copilot in Dynamics 365 ERP apps in the app |
| Choose which users can open it in the app | The **SysM365CopilotChatView** privilege in security configuration | Limits access to users who have a role with the privilege |
| Choose which users get the agent | Microsoft 365 admin center | Limits the agent to specific users and groups |
| Control what data Copilot can use | Finance and operations security roles | Copilot can use only the data and actions that each user's roles allow |
| Stop data flow between Microsoft 365 and finance and operations apps | Microsoft 365 admin center | Remove or uninstall the agent. You can't stop the data flow and keep the agent. |

Learn more in [Turn on Copilot in Dynamics 365 ERP apps](../../dev-itpro/copilot/copilot-erp-enable.md).

## How do I give feedback?

Select thumbs up or thumbs down on each response. Learn more in [Share feedback](copilot-erp-use.md#share-feedback).

If you encounter inappropriate generated content, report it to Microsoft by using this feedback form: [Report abuse](https://msrc.microsoft.com/report "https://msrc.microsoft.com/report"). Your feedback helps improve the functionality.

Microsoft might disable Copilot-driven features for selected customers if abuse of the functionality is detected.

## Related information

- [Security for Dynamics 365 ERP MCP](../../dev-itpro/copilot/mcp/mcp-security.md)
- [Copilot controls security and governance](/copilot/implement/copilot-controls-security-governance)
- [Responsible AI FAQs for the Microsoft Dynamics 365 finance and operations platform](../../dev-itpro/responsible-ai/responsible-ai-overview.md)
