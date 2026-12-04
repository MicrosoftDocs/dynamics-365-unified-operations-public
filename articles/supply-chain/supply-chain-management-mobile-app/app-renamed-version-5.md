---
title: Warehouse Management mobile app renamed for version 5
description: Learn how the Warehouse Management mobile app is renamed to the Dynamics 365 Supply Chain Management mobile app in version 5.0.0.0, what changes, and what stays the same for users and mobile device management.
author: pefreita
ms.author: pefreita
ms.reviewer: kamaybac
ms.topic: concept-article
ms.date: 12/03/2026
ms.custom:
  - bap-template
ai-usage: ai-assisted
---

# Warehouse Management mobile app renamed for version 5

[!INCLUDE [banner](../includes/banner.md)]

Starting with version 5.0.0.0, the *Warehouse Management* mobile app is being renamed to the *Dynamics 365 Supply Chain Management* mobile app. This is a branding change only—just the name is changing. The app wasn't rewritten, and it works and deploys just as before. Technical identifiers, like the bundle ID, package name, configuration key, and so on also remain unchanged.

## What changes

The following table summarizes the changes made in version 5.0.0.0.

| Where | Before version 5 | From version 5 |
|---|---|---|
| App Store / Google Play listing | Warehouse Management | Dynamics 365 Supply Chain |
| Name under the app icon on the device | Warehouse Management | Supply Chain |
| Full marketing name (documentation) | Warehouse Management mobile app | Dynamics 365 Supply Chain Management mobile app |

Store descriptions, screenshots, and documentation are updated to match.

## Why the name is changing

The app now supports functionality beyond just warehouse flows. The new name lets us bring other Dynamics 365 Supply Chain Management modules into the app, so all workers can use the same app instead of several different ones.

## What doesn't change

In version 5.0.0.0, only the branding is changing, nothing else.

- **No code rewrite.** Version 5.0.0.0 is the same app, with the same features and behavior. Only the name and store assets change. Your extensions will continue to work as they do now.
- **No interface changes.** Screens, menus, and workflows look and behave the same. Users don't need retraining.
- **No reinstall.** Devices receive version 5.0.0.0 as a normal update of the existing app.
- **No re-authentication.** Users stay signed in. Saved connections and settings are kept.
- **Same technical identity.** The app identifiers do not change:
    - iOS bundle ID: `com.microsoft.WarehouseManagement`
    - Android package name: `com.Microsoft.WarehouseManagement`
- **Same back end.** The app connects to Supply Chain Management the same way. No server, Microsoft Entra ID app registration, or redirect URI changes are needed.

## Mobile device management

Your existing mobile device management (MDM) setup, such as Microsoft Intune or SOTI MobiControl, keeps working. You don't need to change your policies.

### What stays the same in MDM

MDM solutions identify and target an app by its *bundle ID (iOS)* or *package name (Android)*, not by its display name. These identifiers stay the same in version 5.0.0.0, so:

- **App assignments and deployments** continue to target the same app. The update is delivered like any other version update.
- **Managed app configuration** keeps working. The configuration key is still `ConnectionsJSON`, and its format (including the optional `ClientSettings` object and the `LockClientSettings` and `LockConnectionSettings` locks) is unchanged. On Android, the key is still read from the app restrictions; on iOS, it is still read from the managed app configuration.
- **Sign-in and broker settings** keep working. Microsoft Entra ID redirect URIs come from the bundle ID, package name, and signing certificate, and none of these change.
- **App protection and allow/deny lists** that reference the bundle ID or package name need no update.

### What administrators might notice

When the version 5.0.0.0 update rolls out, administrators might notice the following effects:

- In the MDM console and in managed app stores (for example, Managed Google Play or Apple Business Manager), the app appears with its new name after the store listing is updated. If you search for the app by name, search for *Dynamics 365 Supply Chain*.
- Any policy, group, or profile names that you created yourself (for example, *Warehouse Management – config*) aren't changed. Rename them if you want them to match the new name.
- Internal documentation, training materials, and kiosk or launcher configurations that show the app by name may need updated screenshots or labels. Launchers that pin the app by package name keep working.

## Frequently asked questions

### Do users need to do anything?

No. The app updates as usual. The only visible difference is the new name on the device home screen. The app icon is the same as before.

### Is this a new app in the store?

No. The app continues to use the same store listing, just with an updated name.

### Do I need to update my MDM configuration?

No. The bundle ID, package name, and managed configuration key stay the same.

### Will more modules be added?

The new name prepares the app to support additional Supply Chain Management modules. Any new module will be announced separately.

### Will all of my modifications and extensions work after I upgrade?

Yes. The underlying app package remains the same, so any modifications and extensions that worked with the previous version continue to work after the upgrade.

## Related information

- [What's new or changed in the Warehouse Management mobile app](whats-new.md)
- [Warehouse Management mobile app release schedule](control-updates.md)
- [Install the Warehouse Management mobile app](install-configure-mobile-app.md)
- [Mass deploy the mobile app with user-based authentication](intune-user-based.md)
- [Connection settings reference for the Warehouse Management mobile app](connection-settings.md)
- [Client settings reference for the Warehouse Management mobile app](client-settings.md)
