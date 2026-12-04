---
title: ERP security APIs for Dynamics 365 ERP MCP
description: Learn about the read-only custom APIs that let administrators query users, security roles, duties, privileges, and role assignments in finance and operations apps through the Dynamics 365 ERP MCP server.
author: jaredha
ms.author: jaredha
ms.reviewer: twheeloc
ms.topic: reference
ms.custom:
  - bap-template
ms.date: 11/30/2026

---

# ERP security APIs for Dynamics 365 ERP MCP

[!INCLUDE [banner](../../../../includes/banner.md)]

Administrators often need to answer questions about the security configuration of Dynamics 365 finance and operations apps, such as which users are assigned a security role, which privileges a role grants, or which menu items and other entry points a privilege secures. The Dynamics 365 ERP MCP server doesn't give agents access to system administration pages, such as **Users**, **User role assignment**, and **Security configuration**, through the form tools. For more information, see the known limitations in [Use Model Context Protocol for finance and operations apps](../copilot-mcp.md#known-limitations).

To let agents answer security questions without opening those pages, finance and operations apps include a set of read-only custom APIs. These APIs expose security objects, including users, security roles, duties, privileges, role assignments, and entry points, to agents that connect through the Dynamics 365 ERP MCP server.

## How agents use the security APIs

The security APIs are classes that implement the `ICustomAPI` interface. Agents access them through the action tools of the Dynamics 365 ERP MCP server, in the same way as other actions:

- Agents discover the APIs by using the `api_find_actions` tool.
- Agents call the APIs by using the `api_invoke_action` tool.

For more information about action tools, see [Action tools](../copilot-mcp.md#action-tools).

The security APIs have the following characteristics:

- **Read-only:** The APIs return information about security objects and assignments. They don't create, update, or delete users, roles, duties, privileges, or role assignments. To change the security configuration, administrators continue to use the security pages in finance and operations apps.
- **Governed by existing security:** The APIs run in the security context of the authenticated user, like every other MCP request. An agent can find and invoke an API only if the user's security roles grant access to the action menu item associated with the API. The APIs don't elevate privilege. For more information, see [Security for Dynamics 365 ERP MCP](mcp-security.md#authorization-and-access-control).
- **Designed for search, then lookup:** The *find* APIs search for objects by name or other criteria and return lightweight results. The *get* APIs retrieve the details of a single object by its exact identifier, such as a user ID or an AOT name. An agent typically uses a find API to resolve the object that the user describes, and then uses a get API or a traversal API to retrieve details.
- **Bounded results:** APIs that traverse the security hierarchy accept an optional filter and a result limit. Their responses include an `isTruncated` indicator that shows whether the result limit cut off the results. When `isTruncated` is `true`, the agent can narrow the filter or increase the result limit.

## Available security APIs

The following table lists the read-only security APIs that are available through the Dynamics 365 ERP MCP server.

| Action | Description |
| ------ | ----------- |
| `McpFindUsersCustomAPI` | Finds users by using optional filters for name, email or network alias, enabled state, and the maximum number of results. Returns lightweight user descriptors that contain the user ID, name, email, and enabled status. |
| `McpGetUserCustomAPI` | Retrieves a single user by exact user ID. Returns the user's identity, name, email, and enabled status. If the user doesn't exist, the API returns an error instead of an empty response. |
| `McpGetCurrentUserCustomAPI` | Resolves the identity of the user for the current authenticated MCP session. Returns the current user's profile, locale, company, party ID, enabled roles, and extension properties. |
| `McpGetUserRolesCustomAPI` | Accepts a user ID, verifies that the user exists, and returns the user's security role assignments. Each assignment includes its status, assignment mode, and validity dates. |
| `McpFindRolesCustomAPI` | Searches security roles by role name or AOT name. Results include each role's identity, license classification, and number of assigned users. Use this API to resolve a role before you retrieve its exact details or traverse its effective access. |
| `McpGetRoleCustomAPI` | Retrieves a single security role by exact AOT name. Returns the role's metadata, license type, and number of assigned users. If the role doesn't exist, the API returns an error. |
| `McpFindUsersWithRoleCustomAPI` | Accepts an exact role AOT name and returns the enabled users who are assigned to that role. The API verifies that the role exists before it reads the role's user assignments. |
| `McpFindRoleEffectiveDutiesCustomAPI` | Accepts a role AOT name, an optional duty filter, and a result limit. Returns the role's effective duties. The API traverses the full role-to-duty hierarchy instead of returning only the duties that are directly assigned to the role, so inherited duties are included. The response includes an `isTruncated` indicator. |
| `McpFindRoleEffectivePrivilegesCustomAPI` | Accepts a role AOT name, an optional privilege filter, and a result limit. Returns all of the role's effective privileges, including inherited privileges, by traversing the role-to-privilege hierarchy. The response includes an `isTruncated` indicator. |
| `McpFindDutiesCustomAPI` | Searches duties by using an optional name filter and result limit. Returns each duty's AOT name, display name, and description, so that an agent can map a functional responsibility to the corresponding duty. |
| `McpGetDutyCustomAPI` | Retrieves a single duty by exact AOT name and returns its AOT name, display name, and description. Use this API to get the details of a duty after you locate it through a search or a role traversal. |
| `McpFindDutyPrivilegesCustomAPI` | Accepts a duty AOT name, an optional privilege filter, and a result limit. Resolves the duty and returns the privileges associated with it. The response includes an `isTruncated` indicator. |
| `McpFindPrivilegesCustomAPI` | Searches privileges by name, AOT name, or description. Returns the privilege descriptors that are needed to retrieve the details of a specific privilege or its entry points. |
| `McpGetPrivilegeCustomAPI` | Retrieves a single privilege by exact AOT name and returns its identity and description. This API is the exact-lookup counterpart to `McpFindPrivilegesCustomAPI`. |
| `McpFindPrivilegeEntryPointsCustomAPI` | Accepts a privilege AOT name and returns the securable entry points that the privilege grants access to. Each result identifies the entry point name, object type, and grant level. |

### Example scenarios

The following examples show how an agent can combine the security APIs to answer common administrator questions.

| Administrator question | How the agent uses the APIs |
| ---------------------- | --------------------------- |
| Which users are assigned the Accounts payable clerk role? | The agent calls `McpFindRolesCustomAPI` to resolve the role's AOT name, and then calls `McpFindUsersWithRoleCustomAPI` to return the enabled users who are assigned to the role. |
| What security roles are assigned to a specific user? | The agent calls `McpFindUsersCustomAPI` to resolve the user ID, if needed, and then calls `McpGetUserRolesCustomAPI` to return the user's role assignments, including their status and validity dates. |
| What can users with a specific role access? | The agent calls `McpFindRoleEffectivePrivilegesCustomAPI` to return the role's effective privileges, and then calls `McpFindPrivilegeEntryPointsCustomAPI` for a privilege to return the entry points that it grants and their grant levels. |
| Which privileges does a specific duty include? | The agent calls `McpFindDutiesCustomAPI` to resolve the duty's AOT name, and then calls `McpFindDutyPrivilegesCustomAPI` to return the privileges associated with the duty. |
| What access does this agent have? | The agent calls `McpGetCurrentUserCustomAPI` to return the identity of the current MCP session, including its enabled roles. |

## Related content

- [Security for Dynamics 365 ERP MCP](mcp-security.md)
- [Use Model Context Protocol for finance and operations apps](../copilot-mcp.md)
- [Create AI tools with finance and operations business logic](../copilot-ai-plugins.md)
- [Role-based security](../../sysadmin/role-based-security.md)
