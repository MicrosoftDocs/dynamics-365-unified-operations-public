---
title: Commerce MCP tools for shift and cash management (preview)
description: Learn how to use Commerce MCP tools to review shifts, record cash movements, reconcile transactions, and close shifts.
author: ritakimani1
ms.topic: article
ms.date: 11/30/2026
ms.author: ritakimani
ms.reviewer: mirao
ms.search.region: Global
ai-usage: ai-generated
ms.custom:
  - bap-template
ms.collection:
  - bap-ai-copilot
---

# Commerce MCP tools for shift and cash management (preview)

[!INCLUDE [preview-banner](~/../shared-content/shared/preview-includes/preview-banner.md)]

The Dynamics 365 Commerce Model Context Protocol (MCP) server provides tools that help an AI agent assist store managers and associates with shift and cash management. You can review shifts, open a shift on the calling register, review X and Z reports, record cash movements, reconcile transactions, and blind-close or fully close a shift.

These tools use Commerce shift and cash management capabilities. They don't replace physical cash counting, change your POS session, or verify that offline transactions have synchronized.

## Prerequisites

Before you use the shift and cash management tools, confirm you meet the following prerequisites:

- Commerce version 10.0.48 or later, with a cloud-hosted Commerce Scale Unit (CSU) that has Commerce MCP enabled and includes the shift and cash management preview tools. Confirm availability for your deployed build and preview configuration with Microsoft. For server enablement, see [Dynamics 365 Commerce MCP server](commerce-mcp.md).
- The agent connects to the store MCP endpoint, `/mcp/store`, with an authenticated Commerce employee identity and the appropriate store context. A shopper token or an anonymous session doesn't authorize these tools.
- Register-dependent operations have activated-register context. Include the `DeviceToken` header for the activated device when opening or closing shifts, generating report content, recording cash movements, retrieving cash management options or safe snapshots, or creating reconciliation groups.
- The employee has the applicable Commerce operation permissions. Generating reports requires **Allow X-report printing** or **Allow Z-report printing**, as appropriate. For shift setup and permission guidance, see [Shift and cash drawer management](shift-drawer-management.md).
- A drawer is configured for the calling register before you use `open_shift`. Shared-shift behavior follows the drawer configuration. You can't open a shift through this tool by using POS's nondrawer option.
- The store's payment methods and currencies are configured. For named safe transactions, configure the safes and set **Enable cash traceability** to **Yes** in the functionality profile. Synchronize the configuration to the channel. For instructions, see [Cash management](cash-mgmt.md).
- The calling register has an open shift before you request a safe snapshot. Safe transactions require an accounting shift; you can supply its original register and shift identifiers, or use the calling register's active shift.

The **Require starting amounts and tender declaration** functionality-profile setting controls the applicable declaration checks. Payment-method counting settings identify which tenders require counting; they don't establish whether a declaration has already been recorded.

> [!NOTE]
> The shift and cash management tools are available starting in Commerce version 10.0.48. Closing a shift from a different register requires Commerce version 10.0.50 or later. Shopper sign-in examples in the server overview aren't a substitute for employee and device authentication.

## Supported scenarios

Use the tools for employee-assisted operations in a store. Select each shift by its original register identifier and shift identifier. A shift's original register can differ from the register that currently hosts it.

| Supported | Not supported through these tools |
| --- | --- |
| List store registers and current shifts, with optional closed-shift history. | Cross-store shift management or opening shifts for another employee. |
| Open a shift on the calling register by using a configured drawer. | Opening a shift on another register, resuming a suspended shift, or deleting an invalid shift. |
| Review X report content and closed-shift details, with Z content when available. | Physical report printing or verification of POS-local offline queues. |
| Record supported shift and safe cash movements. | Physical cash handling or automatic recording and matching of both sides of a transfer. |
| Review, reconcile, and undo eligible whole reconciliation groups. | Partial-group undo or reconciliation of tender declarations. |
| Blind-close or fully close an eligible shift in the employee's store. | Forced full close, automatic sign-out of other users, or unattended scheduled closing supplied by the tools themselves. |

If a task isn't supported, use the store's POS process. An agent that combines several tools must review each operation's result separately.

## Tools at a glance

The store endpoint provides the following shift and cash management tools.

| Tool | Purpose | Effect |
| --- | --- | --- |
| `get_registers` | List store registers and, when available, the calling register's configured drawers. | Read-only. Doesn't return drawer configuration for other registers. |
| `get_store_shifts` | List current nonclosed shifts and optional closed-shift history. | Read-only. Doesn't return financial totals or report content. |
| `open_shift` | Open one shift for the signed-in employee on the calling register. | Creates a shift. Doesn't declare a starting amount or change the POS session. |
| `get_shift_report` | Retrieve an exact shift's details and applicable X or Z report content. | Report generation is logged by Commerce. Doesn't physically print. |
| `close_shift` | Blind-close or fully close one eligible same-store shift. | Changes shift status. Doesn't record counts or reconcile transactions. |
| `get_cash_management_options` | Retrieve currency, tender, counting, drop, cash traceability, and declaration-policy options. | Read-only. Doesn't establish declaration history. |
| `get_safe_snapshot` | List or identify configured safes and their balances for the calling register's open shift. | Read-only. Doesn't return a physical count, balances by currency, or movement history. |
| `record_cash_movement` | Record one confirmed starting amount, float entry, tender removal, safe drop, bank drop, or tender declaration. | Records one financial transaction. Doesn't record a counterpart, reconcile, or close a shift. |
| `manage_cash_reconciliation` | Review cash management lines, reconcile selected lines, or undo eligible groups. | Review is read-only. Reconcile and undo change reconciliation records. |

## Review registers and shifts

Ask the agent to list the store's registers and current shifts. Use the returned register and shift identifiers to select the shift for a report or operation.

`get_store_shifts` returns current nonclosed shifts, including open, suspended, blind-closed, and invalid shifts. To include closed shifts, enable closed history and specify the period when the shifts were opened.

- Closed-shift history supports an opening-time range of up to 31 elapsed days.
- Supply both the start and end of the range, or omit both. The start is inclusive, and the end is exclusive.
- If you omit the range, closed history covers store-local midnight through the time of the request.
- Use an explicit time-zone offset for a local-time range. Dates and times without an offset are interpreted as UTC.

> [!NOTE]
> The opening-time range filters only closed-shift history. Current nonclosed shifts can include shifts opened before that range. Don't treat the entire response as shifts opened during the requested period, or confuse an opening-time range with a closing-time range.

## Open a shift and declare its starting amount

To open a shift through the agent, follow these steps:

1. Ask the agent to show the calling register's configured drawers by using `get_registers`.
1. Select a drawer and request `open_shift`.
1. Review the returned shift identifier and status.
1. If required by your store's process, provide and confirm the starting amount as a separate `record_cash_movement` operation.

The shift opens for the signed-in employee on the calling register. The drawer configuration determines whether it's a shared shift.

Opening a shift doesn't open physical hardware, sign you in to the shift in POS, or declare its starting amount. If Commerce reports an existing-shift blocker, review the current shifts. Use POS to resume a suspended shift or recover an invalid shift.

## Review an X or Z report

Use `get_shift_report` for one selected shift.

| Shift status | Information returned |
| --- | --- |
| Open or blind-closed | Shift identity and X report content. Use the X content for current financial figures; stored financial sections aren't returned. |
| Closed | Financial details stored when the shift closed. Request report content to also retrieve the selected shift's Z report when available. |
| Other statuses | Available structured details. A request for formatted content returns a limitation. |

If exact Z content isn't available, the tool retains the selected shift's structured details and explains the limitation. It doesn't substitute another shift's report.

The default report format follows the store's country or region configuration. You can also request the generic US format without changing the store's country, currency, or language.

> [!NOTE]
> Generating report content requires calling-register configuration and the appropriate X or Z report permission, even though no report is physically printed. Commerce logs report generation as a report operation.

Zero totals, an empty tender section, or counting configuration don't prove that a tender declaration is missing or already recorded. Verify declaration history in POS when needed.

## Review cash management options and safes

Use `get_cash_management_options` to retrieve the calling register's store currency, supported currency codes, effective payment methods, counting and drop eligibility, cash traceability setting, and starting-amount and tender-declaration policy.

Use these options rather than assuming a universal cash payment-method identifier. Retrieve them before a safe drop, bank drop, or tender declaration unless current options are already available.

Use `get_safe_snapshot` to list safes or identify one by its exact number or name. If a name matches more than one safe, select the correct safe before recording a movement.

> [!IMPORTANT]
> Safe balances are for the calling register's open shift. They aren't a store-wide physical cash count or balances by currency. The tool requires an open shift on that register. After you close that shift, a safe snapshot requires a new open shift.

## Record a cash movement

Use `record_cash_movement` only after you confirm the exact movement, shift or safe, amounts, and source or destination. To record a cash movement, follow these steps:

1. Identify the target shift by its original register and shift identifiers, or select the configured safe.
1. Select the movement type and applicable payment methods.
1. Provide the original amount and currency for each line. Don't convert the amounts yourself.
1. For cash traceability transactions, identify the source or destination required for the movement. For a bank drop, provide the bank bag number.
1. Review and confirm the complete movement before it's recorded.
1. Review the recorded transaction reference and amounts.

The following movements are supported.

| Movement | Shift target | Safe target with cash traceability |
| --- | --- | --- |
| Starting amount | Record the drawer's starting amount. With cash traceability, identify the source safe. | Record the safe's starting amount from the bank. |
| Float entry | Add cash. With cash traceability, identify the source safe or other shift. | Receive cash from another safe or a shift. |
| Tender removal | Remove cash. With cash traceability, identify the receiving shift. | Remove cash to another safe or a shift. |
| Safe drop | Record cash removed from the shift for a safe. With cash traceability, identify the destination safe. | Not supported. Use the applicable safe receiving operation instead. |
| Bank drop | Record a bank deposit from the shift, with a bank bag number. | Record a bank deposit from the safe, with a bank bag number. |
| Tender declaration | Record counted amounts against the shift. | Not supported directly against a safe. |

Without cash traceability, only shift targets are supported. Named safe or shift counterparties aren't accepted for those transactions.

Starting amount, float entry, and tender removal each accept one amount line. A starting amount can be zero; float entries, tender removals, and drops must be positive. Drops and declarations require a payment-method identifier on every amount line. With cash traceability, each shift safe drop accepts one amount line.

One call records one transaction. Recording one side of a transfer doesn't record, match, or reconcile the other side. Complete the receiving operation and reconciliation required by the store's process.

### Declare counted amounts

Use the tender declaration movement to record the counted amounts for the shift. This operation doesn't close the shift.

> [!WARNING]
> Review every payment method and currency that requires counting. Eligible tender-declaration amounts that you omit are recorded as zero. An omitted amount isn't evidence that cash was physically counted.

If Commerce requires a recount, recount the specified payment method and resubmit the complete declaration with the updated recount information.

## Reconcile cash management transactions

Use `manage_cash_reconciliation` to review pending lines or existing reconciliation groups for selected shifts that aren't closed or invalid. To reconcile cash management transactions, follow these steps:

1. Select the shifts to review.
1. Request pending lines or reconciled groups.
1. Review the amounts and source and destination of each line.
1. Select the pending lines to reconcile, provide a description, and request reconciliation.
1. Review the resulting group.

A request can select up to 50 shifts. Reconcile and undo requests can include up to 500 selected transaction lines. Creating a group requires activated-register context.

To undo reconciliation, select a line in the reconciled group and request undo. Undo applies to the whole group. A group can't be undone if it includes closed-shift members or members outside the selected shifts.

> [!NOTE]
> Reconciliation covers starting amounts, float entries, tender removals, safe drops, and bank drops. It excludes tender declarations. An empty reconciliation result doesn't prove that a tender declaration was recorded.

If a write succeeds but the refreshed details aren't available, review the transactions again rather than repeating the write.

## Blind-close or fully close a shift

Use `close_shift` only when you want to change the shift's status. Don't use it to check whether the shift is ready to close. To blind-close or fully close a shift, follow these steps:

1. Identify the shift you want to close.
1. Complete the cash counting, declarations, and reconciliation required by your store's process.
1. Request blind close or full close.
1. Review the returned status and all warnings.

A blind close makes the shift inactive but leaves final closing pending. A full close completes an open or blind-closed shift. A shift that's already closed isn't closed again.

Starting-amount, tender-declaration, and reconciliation checks depend on Commerce configuration and cash drawer rules. A successful close doesn't mean that every optional financial check ran. Resolve the specific validation errors Commerce returns.

You must resume a suspended shift in POS before you close it through MCP. You must recover invalid shifts in POS. Starting in Commerce version 10.0.50, you can request closure of a shift on another register in the same store. Target register activity must have stopped. Before closing a shared shift, ensure other users sign out; MCP doesn't sign them out.

> [!WARNING]
> MCP doesn't inspect POS-local offline databases or verify that another register's activity stopped. Verify that all offline transactions for the shift are uploaded and synchronized. Transactions still awaiting upload aren't included in the close. Review all returned warnings, including when a shift is already closed.

## Handle errors and recovery

Use the returned Commerce error and the latest shift or transaction state to decide what to do next.

| Situation | Recommended action |
| --- | --- |
| Employee, store, or device context is missing or doesn't match. | Verify employee authentication, store access, activated-register context, and the device header. Don't substitute a shopper identity or another register's context. |
| Opening a shift is blocked. | Review current shifts and drawer configuration. Use POS for suspended or invalid shift recovery. Don't infer invalid status from an opening error alone. |
| Safe snapshot requires an open shift. | Use the calling register's appropriate open shift. Don't interpret the error as a zero safe balance. |
| Exact Z content isn't available. | Use the returned selected-shift details and review the reported limitation. Don't substitute a different shift's Z report. |
| A tender declaration requires a recount. | Recount the specified tender and resubmit all declaration amounts with updated recount information. |
| A reconciliation selection is stale or a group is ineligible for undo. | Review current lines and group membership again. Don't split a group or include closed-shift members. |
| Closing returns a financial validation error. | Address the specific declaration or reconciliation requirement through the applicable tool or POS process, then inspect current state before retrying. |
| A write fails or its outcome is uncertain. | Verify current Commerce or POS state before retrying. Don't assume that an error means no change was saved. |

An attempted cash-movement transaction reference identifies the attempt for investigation. It doesn't prove that the transaction was saved. Don't automatically repeat a cash movement after a failed or uncertain response.

## Related information

- [Dynamics 365 Commerce MCP server](commerce-mcp.md)
- [Commerce MCP tools for assisted returns](commerce-mcp-returns.md)
- [Shift and cash drawer management](shift-drawer-management.md)
- [Cash management](cash-mgmt.md)
