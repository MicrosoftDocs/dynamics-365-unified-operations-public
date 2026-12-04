---
title: Create and configure mobile device menu items
description: Learn how to configure the menu items that warehouse workers use to perform work on a mobile device with a table that defines various options.
author: Mirzaab
ms.author: mirzaab
ms.reviewer: kamaybac
ms.search.form: WHSRFMenuItem, WHSRFSysDirSort, WHSWorkUserDisplaySettings, WHSRFMenu
ms.topic: how-to
ms.date: 10/30/2026
ai-usage: ai-assisted
ms.custom:
  - bap-template
---

# Create and configure mobile device menu items

[!INCLUDE [banner](../includes/banner.md)]

This article describes how to configure the menu items that warehouse workers use to perform their work in the Warehouse Management mobile app.

For example, use the **Mobile device menu items** page to configure menu items for the following tasks:

- Process an inquiry or perform an activity, such as printing a label, generating license plate numbers, starting a production order, or quickly looking up information about items in a location.
- Create work that another process performs. For example, receiving an item for a purchase order can create putaway work for another worker.
- Perform work that another process creates (existing work), such as putaway work that was created when an item was received for a purchase order, or picking work related to a sales order.

## Configure menu items for activities and inquiries

To create a menu item for an activity or inquiry, set the **Mode** field to **Indirect**. You get a list of **Activity code** options, so you can select the type of inquiry or activity for the menu item. To create a menu item that generates warehouse work, set the **Mode** field to *Work*. You get a list of **Work creation process** options. To create a menu item that processes existing warehouse work, set the **Mode** field to *Work*, and then set the **Use existing work** option to *Yes*.

> [!NOTE]
> Depending on the mode you select for the menu item, and whether the menu item performs existing work, more fields might be available. Learn more about the additional field selections in the [Additional menu item options](#menu-options) section later in this article.

If you set the **Mode** field for a menu item to **Indirect**, you can create a menu item that performs a general activity or inquiry that doesn't create work. Examples include reprinting license plate labels and an inquiry about the items in a location. The following table lists the available options.

| Option | Description |
|---|---|
| None | This default value doesn't enable an activity or inquiry. |
| About | View information about the system, such as the version number, the warehouse ID, and the worker who is currently signed in. |
| Change warehouse | Change the warehouse that a worker is signed in to. |
| Location inquiry | View information about all items and quantities for a location. For license plate controlled locations, data is sorted by license plate number in descending order. The items are usually sorted by physical quantity (for both license plate controlled and non-license plate controlled locations) but the sort order might change depending on what SQL Server finds most optimal. |
| License plate inquiry | View the quantity of items on a license plate and the location of the license plate. |
| Start production order | Start a production order. |
| Production scrap | Enter the quantity of scrap that was created during production for each bill of materials (BOM) line. |
| Production last pallet | Indicate that the last pallet of items is produced for a production order, and that the status of the production order must be updated to **Reported as finished**. The status of the raw materials that weren't consumed during production changes back from *Picked* to *On order*, and the items can be returned to inventory. |
| Item inquiry | Scan an item to determine where it is in the warehouse. The inquiry returns all locations and quantities for the scanned item. |
| Reprint label | Reprint a license plate label. |
| License plate build | <p>Create a parent license plate by combining multiple license plates in the same location. This option is useful if you move multiple license plates at the same time. After the parent license plate is moved, you must perform a license plate break before you can pick items from each license plate.</p><p>**Tip:** To move a parent license plate, you must use a mobile device that's configured to create work for movements.</p> |
| License plate break | Break up a license plate build so that you can pick items from the license plates that were in the build. |
| Driver check in | If you're using Transportation management, register the arrival of a driver by scanning the outbound load ID, appointment ID, or shipment ID. For this option, a load must be assigned to the appointment, and the status of the load must be *Loaded*. |
| Driver check out | Register that a driver completed their appointment. |
| Flush number sequence cache | Delete number sequence numbers from the number sequence cache. A system administrator typically performs this activity to resolve caching issues when mobile devices are used. |
| Change batch disposition | Allow a worker to specify a batch disposition code for an item and batch. This selection updates the disposition code that's specified for the batch. |
| Display open work list | Show a list of available work to a particular user. The user then selects work to perform and is directed to it. This list is intended to be viewed on tablet devices that have a screen size of 7 inches or more. When you select this option, the **Edit query** and **Field list** menu items become available. The **Edit query** page lets you set up criteria for the work that appears in the list. The **Field list** page lets you select what fields appear in the work list. For example, you can reduce the number of fields that appear, so that the user can more quickly select the most appropriate work item. On the **General** FastTab, in the **Records per page** field, you can also select how many work records are shown per page. If you select the **Allow users to filter work by transaction type** option, the work list includes a **Filter work** control that the user can use to filter by transaction type. In the work list, users see only work that they have permission to access. You must ensure that users have permission for one or more user-directed menu items that support the specific work class types that they should be able to access. Permissions are verified when a user tries to perform work from the list.|
| Create transfer order from license plates | Allow warehouse workers to create and process transfer orders directly from the Warehouse Management mobile app. A worker starts by selecting the destination warehouse. The worker then scans one or more license plates by using the app. After the warehouse worker selects **Complete order**, a batch job creates the required transfer order and order lines, based on the on-hand inventory that's registered for those license plates. Learn more in [Create transfer orders from the warehouse app](../warehousing/create-transfer-order-from-warehouse-app.md). |
| Data inquiry | Enable the creation of warehouse app menu items that can be used to look up data from the mobile device as an inquiry list. Learn more in [Warehouse app data inquiry](data-inquiry.md). |
| Pack inventory into containers | Enable support for warehouse workers as they pack inventory items into containers. A worker starts by scanning a shipment to identify the inventory items that must be packed. The worker then identifies the destination shipping container by entering its ID or scanning its bar code. Finally, when the container is fully packed, the worker registers it as closed. This step makes the container ready for further processing by Microsoft Dynamics 365 Supply Chain Management. Learn more in [Packing containers with the Warehouse Management mobile app](../warehousing/warehouse-app-packing-containers.md). |
| Container creation | Enable the container creation process. This process is typically part of the process of [packing containers with the Warehouse Management mobile app](../warehousing/warehouse-app-packing-containers.md). |
| Container closing | Enable the container closing process. This process is typically part of the process of [packing containers by using the Warehouse Management mobile app](../warehousing/warehouse-app-packing-containers.md). |
| Print container label | Enable container label printing. This process is typically part of the process of [packing containers by using the Warehouse Management mobile app](../warehousing/warehouse-app-packing-containers.md). Learn more in [Container label layouts and printing](../warehousing/print-container-labels.md). |
| Receiving completed confirmation | Enable support for receiving clerks to indicate *Receiving completed* for a load. |
| Complete mixed license plate | Enable support for warehouse workers to [complete license plates](../warehousing/sales-returns-unannounced.md#complete-mixed-license-plate-receiving) recorded during [mixed license plate receiving](mixed-license-plate-receiving.md). |

## Resolve an invalid license plate scan

When you scan an ID in a process that expects an existing inventory license plate, the app might show the following error message:

> Invalid license plate.

Go to **Warehouse management** > **Setup** > **Warehouse** > **License plates**, and verify that the license plate ID exists. Also verify that the items and quantities on the license plate are available (not blocked).

## Configure menu items to create work for another worker or process

You can set up a menu item that creates work for another worker after an initial action is performed on the mobile device. For example, when one worker uses a mobile device to receive an item, the system creates putaway work for another worker. To set up a menu item that creates work, on the **Mobile device menu items** page, in the **Mode** field, select *Work*. In the following table, the options in the **Work creation process** field are arranged by work order type.

<table>
<thead>
<tr>
<th>Work order type</th>
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="9">Inbound shipment order</td>
<td>Inbound shipment order line receiving</td>
<td><p>Register the receipt of a quantity of an item by using the inbound shipment order number and line number, and create putaway work for another worker.</p>
</td>
</tr>
<tr>
<td>Inbound shipment order line receiving and put away</td>
<td><p>Register the receipt of a quantity of an item by using the inbound shipment order number and line number, and put away the items. The same worker performs both actions.</p>
</td>
</tr>
<tr>
<td>Inbound shipment order item receiving</td>
<td><p>Register the receipt of a quantity of an item for an inbound shipment order by registering the order number and item number, and create putaway work for another worker.</p>
</td>
</tr>
<tr>
<td>Inbound shipment order item receiving and put away</td>
<td><p>Register the receipt of a quantity of an item for an inbound shipment order by registering the order number, and put away the item. The same worker performs both actions.</p>
</td>
</tr>
<td>License plate receiving</td>
<td>Receive an inbound advance ship notice (ASN) by using the license plate ID.</td>
</tr>
<tr>
<td>License plate receiving and put away</td>
<td>Receive and put away an inbound ASN by using the license plate ID.</td>
</tr>
<tr>
<td>Load item receiving</td>
<td>Register the receipt of a quantity for a load by using the load ID, and create putaway work for another worker. The item number and product dimensions match the receipt to the order lines.</td>
</tr>
<tr>
<td>Load item receiving and put away</td>
<td>Register the receipt of a load by using the load ID, and put away the items. The item number and product dimensions match the receipt to the order lines. The same worker performs both actions.</td>
</tr>
<tr>
<td><a href="../warehousing/sales-returns-unannounced.md">Return item receiving</a></td>
<td>Record data captured during mixed license plate receiving.</td>
</tr>
<tr>
<td rowspan="8">Purchase order</td>
<td>Purchase order line receiving</td>
<td>Register the receipt of a quantity of an item by using the purchase order number and purchase order line number, and create putaway work for another worker.</td>
</tr>
<tr>
<td>Purchase order line receiving and put away</td>
<td>Register the receipt of a quantity of an item by using the purchase order number and purchase order line number, and put away the items. The same worker performs both actions.</td>
</tr>
<tr>
<td>Purchase order item receiving</td>
<td>Register the receipt of a quantity of an item for a purchase order by registering the purchase order number and item number, and create putaway work for another worker.</td>
</tr>
<tr>
<td>Purchase order item receiving and put away</td>
<td>Register the receipt of a quantity of an item for a purchase order by registering the purchase order number, and put away the item. The same worker performs both actions.</td>
</tr>
<tr>
<td>License plate receiving</td>
<td>Receive an inbound ASN by using the license plate ID.</td>
</tr>
<tr>
<td>License plate receiving and put away</td>
<td>Receive and put away an inbound ASN by using the license plate ID.</td>
</tr>
<tr>
<td>Load item receiving</td>
<td>Register the receipt of a quantity for a load by using the load ID, and create putaway work for another worker. The item number and product dimensions match the receipt to the purchase order lines.</td>
</tr>
<tr>
<td>Load item receiving and put away</td>
<td>Register the receipt of a load by using the load ID, and put away the items. The item number and product dimensions match the receipt to the purchase order lines. The same worker performs both actions.</td>
</tr>
<tr>
<td rowspan="3">Return order</td>
<td>Return order receiving</td>
<td>Register the receipt of a quantity of an item by registering the RMA number, and create putaway work for another worker.</td>
</tr>
<tr>
<td>Return order receiving and put away</td>
<td>Register the receipt of a quantity of an item by registering the RMA number, and put away the items. The same worker performs both actions.</td>
</tr>
<tr>
<td><a href="../warehousing/sales-returns-unannounced.md">Return item receiving</a></td>
<td>Record data captured during mixed license plate receiving.</td>
</tr>
<tr>
<td rowspan="6">Transfer order</td>
<td>Transfer order item receiving</td>
<td><p>Register the receipt of a quantity of an item, and create putaway work for another worker.</p>
<p><strong>Note:</strong> Use this option only if the items were shipped from a warehouse that isn't enabled for warehouse management processes (WMS).</p></td>
</tr>
<tr>
<td>Transfer order item receiving and put away</td>
<td><p>Register the receipt of a quantity of an item, and put away the items. The same worker performs both actions.</p>
<p><strong>Note:</strong> Use this option only if the items were shipped from a warehouse that isn't enabled for WMS.</p></td>
</tr>
<tr>
<td>Transfer order line receiving</td>
<td>Register the receipt of a quantity of an item, and create putaway work for another worker.</td>
</tr>
<tr>
<td>Transfer order line receiving and put away</td>
<td>Register the receipt of a quantity of an item, and put away the items. The same worker performs both actions.</td>
</tr>
<tr>
<td>License plate receiving</td>
<td>Receive an inbound ASN by using the license plate ID.</td>
</tr>
<tr>
<td>License plate receiving and put away</td>
<td>Receive and put away an inbound ASN by using the license plate ID.</td>
</tr>
<tr>
<td rowspan="4">Production</td>
<td>Report as finished</td>
<td>Register a quantity of a finished item that is finished for a production, and create putaway work for another worker. The quantity can be some or all of the quantity that was planned for production.</td>
</tr>
<tr>
<td>Report as finished and put away</td>
<td>Register a quantity of a finished item that is finished for a production, and put away the items. The quantity can be some or all of the quantity that was planned for production. The same worker performs both actions.</td>
</tr>
<tr>
<td>Kanban</td>
<td>Indicate that a kanban is completed, and create putaway work for another worker.</td>
</tr>
<tr>
<td>Kanban put away</td>
<td>Indicate that a kanban is completed, and put away the items. The same worker performs both actions.</td>
</tr>
<tr>
<td rowspan="5">Inventory</td>
<td>Movement</td>
<td>Register that items are moved from one location to another. The worker specifies the location that the items are moved from and where they're moved to.</td>
</tr>
<tr>
<td>Quarantine</td>
<td>Change the status of the on-hand inventory for a license plate or location to make damaged or missing inventory items unavailable.</td>
</tr>
<tr>
<td>Movement by template</td>
<td>Move items from one location to another in a semi-automated manner. The worker selects the location to move items from. The system uses the location directive to determine where to move the items to.</td>
</tr>
<tr>
<td>Warehouse transfer</td>
<td><p>Register that items are transferred from one warehouse to another. This option requires that the worker be allowed to perform work in both warehouses.</p>
<p><strong>Note:</strong> This menu item requires a default inventory transfer journal where the <strong>Voucher draw</strong> field is set to <em>Posting</em>.</p></td>
</tr>
<tr>
<td>License plate loading</td>
<td>Use this option when you're setting up your warehouse for the first time. Scan all the license plates in all locations in the warehouse. The locations must be license plate–controlled. You can't use this option if <em>Serial number</em> or <em>Batch number</em> is listed above <em>Location</em> in the inventory reservation hierarchy.</td>
</tr>
<tr>
<td rowspan="3">Cycle count</td>
<td>Adjustment in</td>
<td>Increase the quantity of items in inventory. Specify the location, license plate, item, quantity, unit of measure, and status.</td>
</tr>
<tr>
<td>Adjustment out</td>
<td>Reduce the quantity of items in inventory. Specify the location, license plate, item, quantity, unit of measure, and status of the inventory.</td>
</tr>
<tr>
<td>Spot cycle counting</td>
<td>Start a count for a location. The worker must count all items in the location. When the result of a count is less than the expected quantity, the missing quantity is considered a loss.</td>
</tr>
</tbody>
</table>

> [!NOTE]
>
> - Set up mobile device menu items, such as [*Mixed license plate receiving (and putaway)*](mixed-license-plate-receiving.md), to embed some of the flows from the previous table in the process.
> - To prevent accidental selection, the **Cancel** button doesn't appear during *cycle counting* mobile workflows.

### Change inventory status for part of a batch

To change the inventory status for part of a batch, create or edit a Warehouse Management mobile app menu item on the **Mobile device menu items** page with the following settings:

- Set **Mode** to *Work*.
- Set **Use existing work** to *No*.
- Set **Work creation process** to *Movement*.
- Set **Display inventory status** to *Yes*.

## Configure menu items to process existing work

In addition to setting up menu items to create warehouse work, you can set up menu items to process existing work. Set the **Mode** field to *Work*, and select the **Use existing work** option. Some additional options become available on the **General** tab. You can control access to the menu item by assigning one or more work classes on the **Work class** FastTab. The work classes define the work that the menu item can process. Use the work class to grant access to specific user roles or to separate processing for different types of operations. The following table describes the available options. Choose the option under the **Directed by** field in the **Mobile device menu items** page.

<table>
<thead>
<tr class="header">
<th>Option</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>None</td>
<td>This default value doesn't process work.</td>
</tr>
<tr class="even">
<td>System directed</td>
<td>Supply Chain Management controls the type of work that it assigns to a worker and the order that the worker performs the work in. When you select this option, you can select <strong>System-directed work</strong> on the Action Pane to open the <strong>System-directed sorting order</strong> page, where you can set up sorting criteria for the work. The sorting criteria control the order that the worker performs the work in. You can add as many criteria as you require.</td>
</tr>
<tr class="odd">
<td>User directed</td>
<td>The worker selects the work to perform and the order to perform it in.</td>
</tr>
<tr class="even">
<td>User grouping</td>
<td>The worker manually groups work. This option is useful when, for example, a worker can pick multiple items at the same time in a location. After the worker finishes picking all the required items, they can put away the items.</td>
</tr>
<tr class="odd">
<td>System grouping</td>
<td><p>Supply Chain Management groups work for the worker, based on a specified field. For example, picking work is grouped when a worker scans a shipment ID, load ID, or any value that can link each work unit. If you select this option, the following fields are required:</p>
<ul>
<li><strong>System grouping field</strong> – Select the field that the worker scans to group the work.</li>
<li><strong>System grouping label</strong> – Enter text to instruct the worker what to scan to group the work.</li>
</ul></td>
</tr>
<tr class="even">
<td>Validated user directed</td>
<td><p>The worker selects the work to perform when work is associated with a larger entity, such as a load or shipment. The worker determines the order that the items are picked in. If you select this option, the following fields are required:</p>
<ul>
<li><strong>Validated user directed field</strong> – Select the field that the worker scans to group the work.</li>
<li><strong>Validated user directed label</strong> – Enter text that instructs the worker what to scan when the system groups picking work.</li>
</ul>
<p>This option is useful when, for example, multiple pallets are staged for a load. If you select <em>LoadId</em> in the <strong>Validated User Directed</strong> field, the worker can pick any pallet that is associated with the load. The worker receives an error message if they scan an item that isn't associated with the load.</p></td>
</tr>
<tr class="odd">
<td>Cluster picking</td>
<td>The worker groups work into clusters. Clusters let workers pick items from a single location for multiple work orders at the same time.</td>
</tr>
<tr class="even">
<td>Cycle count grouping</td>
<td>The worker selects a zone, work pool, or location, and Supply Chain Management assigns work, based on the selection. If you select this option, you can select <strong>Cycle counting</strong> on the Action Pane to specify additional information to display, and you can also specify the number of times that the worker must repeat the count if a difference is found.</td>
</tr>
 <tr class="odd">
<td>Transport loading</td>
<td>This feature allows several warehouse workers to load inventory from the same or different loads onto the same truck, with loads that are fully or partially shipped.</td>
</tr>
</tbody>
</table>

<a name="menu-options"></a>

## Additional menu item options

You can find more options for menu items on the **Mobile device menu items** page. The options vary depending on the process that you're configuring the menu item for.

The following table describes these options.

<table>
<thead>
<tr class="header">
<th>Field</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Allow splitting of work</td>
<td><p>Select this option to let workers put items for a work order into more than one target license plate. This option is useful when, for example, a target license plate is full, and the worker must add the remaining items to another license plate. The worker can select <strong>Full</strong> to indicate that the license plate is full and stop receiving picking work for it. The put location for the picked items is then displayed, and the picking work that you already completed is moved to a new work order. The remaining picking work for the target license plate stays on the original work order.</p>
<p>To skip items and do partial picking for sales and transfer orders, set <strong>Allow splitting of work</strong> to <em>Yes</em> on the <strong>General</strong> FastTab for each relevant menu item.</p>
<p>If a split pick across multiple batches fails with the message "The quantity is not valid for unit %1.", use <a href="../warehousing/work-exceptions-log.md#example-of-how-a-worker-can-create-a-work-exception">short picking</a> in the Warehouse Management mobile app. If the batches are at the same location, you can also use <strong>Full</strong>.</p></td>
</tr>
<tr class="even">
<td>Anchoring</td>
<td>Select this option to let workers specify a location that overrides the suggested staging or loading location. All the remaining putaway work is directed to the new location. This option is useful when, for example, a worker who must put items for order 1 in a staging location by Dock 1 can't, because a previous load hasn't cleared the location. Instead of waiting for the Dock 1 staging location to become available, the worker can decide to use the staging location for Dock 2. In this case, the worker overrides the suggested staging location. The put location for all remaining items for the work order is then updated to the Dock 2 staging location. If you select this option, you must set the <strong>Anchor by</strong> field.</td>
</tr>
<tr class="odd">
<td>Anchor by</td>
<td>If you're using anchoring, you must specify whether to anchor by shipment or by load.</td>
</tr>
<tr class="even">
<td>Audit template ID</td>
<td>Select the work audit template that interrupts the work process for this menu item so that another operation can be performed. For example, if this menu item is for inbound work, the audit template might require that the worker check the temperature in the delivery container. The point at which the process is interrupted is specified on the audit template. This point can be, for example, when work is started or completed, or when its status changes.</td>
</tr>
<tr class="odd">
<td>Cluster profile ID</td>
<td>Select the cluster profile to use for cluster picking. The cluster profile includes settings such as whether to create clusters automatically, the names of positions and the number of work units that they can be assigned, when to break clusters into individual units, and whether verification is required. This field is available only if <em>Cluster picking</em> is selected in the <strong>Directed by</strong> field.</td>
</tr>
<tr class="even">
<td>Count total item quantity first</td>
<td>Select this option to require workers to count the total quantity first during a count. If a difference is found, the worker must provide more information, such as the license plate number, batch number, and serial numbers.</td>
</tr>
<tr class="odd">
<td>Create movement</td>
<td>Select this option to let a worker create work for a movement, but without requiring the worker to perform the work immediately. This option is useful if, for example, a quality inspection is completed, and the inspector wants the item to be moved from the quality inspection area.</td>
</tr>
<tr class="even">
<td>Directive code</td>
<td>To use a specific location directive, select the directive code that's associated with the location directive. This field is available when you create work and the work creation process is <em>Movement by template</em>.</td>
</tr>
<tr class="odd">
<td>Disable cycle count thresholds</td>
<td>Select this option to ignore the cycle count thresholds. If you select this option, cycle count work isn't created when threshold values are exceeded.</td>
</tr>
<tr class="even">
<td>Display batch disposition code</td>
<td><p>Select this option to display batch disposition codes. For example, you can display batch disposition codes when you receive a returned batch. Workers can then evaluate the status or quality of a batch, and select the appropriate code. The rules on the batch disposition code determine whether the batch is available to other warehouse processes. If you don't select this option, one of the following batch disposition codes is used:</p>
<ul>
<li>If you receive a new batch number, the default batch disposition code that's specified on the item model group.</li>
<li>The batch disposition code that's already assigned to the batch.</li>
</ul></td>
</tr>
<tr class="odd">
<td>Display disposition code</td>
<td>Select this option to display disposition codes. For example, display disposition codes when you receive return items. Workers can then evaluate the status or quality of the items, and select the appropriate code. The rules on the disposition code determine whether the items are available to other warehouse processes.</td>
</tr>
<tr class="even">
<td>Display inventory status</td>
<td>Select this option to display the status of items in inventory. This option is available for all menu items that use existing work, except cycle counting. It's also available for <strong>Movement</strong> menu items.</td>
</tr>
<tr class="odd">
<td>Display summary of pick screen</td>
<td>Select this option to display a summary of picking work for the selected work order. The summary is displayed until the first work line is processed for the work order.</td>
</tr>
<tr class="even">
<td>Generate license plate</td>
<td>Select this option to generate a unique license plate number, based on the number sequence selection. For example, generate a license plate number for items that you receive for purchase orders.</td>
</tr>
<tr class="odd">
<td>Group put away</td>
<td>Select this option to group the putaway work. This option is available when the work is grouped either by the worker or by Supply Chain Management. When the worker finishes all the picking work in the group, putaway work is created for the same group.</td>
</tr>
<tr class="even">
<td>Inventory adjustment types</td>
<td>Select the inventory adjustment type that determines the inventory counting journal that is used to post the adjustment, and whether to remove reservations. This field is available only for the <em>Adjustment in</em> or <em>Adjustment out</em> work creation process.</td>
</tr>
<tr class="odd">
<td>Override batch number</td>
<td>Select this option to let workers who report a quantity as finished for a production order enter a batch number that differs from the batch number that is assigned to the production order.</td>
</tr>
<tr class="even">
<td>Override target license plate</td>
<td>Select this option to let workers specify a target license plate number that differs from the suggested target license plate. Use this option when the first pick for a work order is for the entire quantity of an item on a license plate. This option is useful when, for example, a pallet is reused.</td>
</tr>
<tr class="odd">
<td>Pick and pack</td>
<td><p>Select this option to let workers combine work for a sales order or load into a single work unit. A worker can perform work only for the sales order or load. This option is useful when, for example, you must increase a quantity for a sales order after the load, shipment, and work are created for a sales order. This option is available when the menu item uses existing work, and the work is directed by the user or system.</p><p>Only work headers that contain a single initial pick work line can be combined by using this group picking concept.</p></td>
</tr>
<tr class="even">
<td>Pick oldest batch</td>
<td><p>Indicate whether the worker must pick the oldest batch in a location first. The following options are available:</p>
<ul>
<li><em>None</em> – The worker can pick any batch in the location. The worker receives no message.</li>
<li><em>Warn</em> – The worker can pick any batch in the location, but they receive a warning message if a batch isn't the oldest batch.</li>
<li><em>Force</em> – The worker must pick the oldest batch in the location. The worker receives an error message if a batch isn't the oldest batch. <strong>Note:</strong> This option is relevant only if <em>Batch number</em> is lower than <em>Location</em> in the reservation hierarchy that is assigned to the item.</li>
</ul></td>
</tr>
<tr class="odd">
<td>Print label</td>
<td>Select this option to let workers print license plate labels.</td>
</tr>
<tr class="even">
<td>System grouping field</td>
<td>Select the field that determines how Supply Chain Management groups picking work for workers. For example, if you select the <strong>ShipmentId</strong> field, the worker scans the shipment ID to group the picking work. All work for the shipment is then assigned to the worker. This field requires that you create a menu item to use existing work that is grouped by the system. You must also enter text in the <strong>System grouping label</strong> field to instruct the worker what to scan.</td>
</tr>
<tr class="odd">
<td>System grouping label</td>
<td>Enter the text that instructs the worker what to scan when Supply Chain Management groups picking work. For example, if you're using the <strong>ShipmentId</strong> field to group picking work by shipment, you might enter <em>Shipment ID</em> in the field. This field requires that you create a menu item to use existing work that is grouped by the system. You must also select the field to group by in the <strong>System grouping</strong> field.</td>
</tr>
<tr class="even">
<td>Use default data</td>
<td>Select this option to enable the <strong>Default data</strong> button on the Action Pane, where you can select fields to display data that a worker typically requires in their daily work. This option is useful if, for example, a worker often picks items from the same location. You can select the <strong>From location</strong> field to display the location by default.</td>
</tr>
<tr class="odd">
<td>Validated User Directed Field</td>
<td>Select the field that the worker scans to group the work. For example, if you select <em>LoadId</em>, a worker can pick any work that's associated with a selected load. You must also enter text in the <strong>Validated User Directed Label</strong> field to instruct the worker what to scan.</td>
</tr>
<tr class="even">
<td>Validated User Directed Label</td>
<td>Enter the text that instructs the worker what to scan when picking work is grouped by a validated user-directed field. For example, if you're using the <strong>LoadId</strong> field to group picking work for a load, you might enter <em>Load ID</em> in the field.</td>
</tr>
<tr class="odd">
<td>Work template code</td>
<td>Select the work template that creates the work for a process. For example, if you receive an item for a purchase order, the putaway work is generated based on the work template. If you don't select a work template, Supply Chain Management assigns a template, based on query criteria. For more information about work templates, see <a href="../warehousing/control-warehouse-location-directives.md">Controlling warehouse work with work templates and location directives</a>.</td>
<tr class="even">
<td>Show work line list</td>
<td>Select an option for how workers can view and interact with the lines for the currently selected picking work. For more information about this option, see <a href="pick-line-overview.md">Set up a mobile device menu item to provide a pick line overview</a>.</td>
</tr>
<tr class="odd">
<td>Display tracking dimension control for last on-hand</td>
<td><p>Select one of the following options to specify how the <em>tracking dimension below location</em> control, including <em>batch below number</em> and <em>serial below number</em>, is shown for the last on-hand item. The setting of this field has no impact on the display of <em>tracking dimension above location</em>, such as <em>batch above number</em> or <em>serial above number</em>.</p>
<ul>
<li><em>Default from warehouse management parameters</em> – The menu item follows the configuration on the <strong>Warehouse management parameters</strong> page. Learn more in <a href="mobile-device-parameters.md">Global mobile device parameters</a>.</li>
<li><em>Display tracking dimension control</em> – The current menu item always shows the tracking dimension below location control (batch below number or serial below number), regardless of the settings of warehouse management parameters.</li>
<li><em>Hide tracking dimension control</em> – The current menu item always hides the tracking dimension below location control (batch below number or serial below number), regardless of the setting of warehouse management parameters.</li>
</ul>
<p><strong>Note:</strong> This setting affects only menu items that process a supported work order type (currently only sales orders). Unsupported work order types (such as transfer orders and purchase orders) aren't affected.</p>
</td>
</tr>
</tbody>
</table>

## Require workers to confirm the product, location, or quantity when they pick items

Set up work confirmations that require a worker to use a mobile device to register the location or quantity when they perform work in the warehouse. Work confirmations help ensure that the worker is at the correct location or is handling the correct quantity of items. You can also enable Supply Chain Management to automatically confirm the worker's registration. If you enable automatic confirmation, you can't also require confirmations for location or quantity. Work confirmations also include products and product variants. You can register confirmations by scanning a bar code. To confirm products and product variants, you must enter an ID for the product or product variant. This ID can be a product ID, product search ID, external ID, GTIN, or bar code. After you enter the ID or scan the bar code, the dimensions for the product variant are displayed on the mobile device.

The following table describes the various work types that you can use work confirmations with.

| Option | Description |
|--|--|
| Pick | Require confirmation when items are picked. |
| Put | Require confirmation when items are put in a location. |
| Counting | Require confirmation during cycle counting. |
| Adjustments | Require confirmation when inventory quantities are adjusted. |
| Custom | Require confirmation for custom work. |
| Quarantine | Require confirmation when items are moved to quarantine. |
| License plate building | Require confirmation when items are consolidated to build a license plate. |
| Print | Require confirmation when license plate labels are printed. |
| Status change | Require confirmation when the status of inventory is changed. |

> [!NOTE]
> You can require product confirmation only for pick and put work types.

## <a name="mobile-device-menu"></a>Set up mobile device menus

Mobile device users can access the menu items you create by using the **Mobile device menu items** page after you add them to one or more menus by using the **Mobile device menu** page.

On the **Work users** page (**Warehouse management** > **Setup** > **Worker**), you can select the top-level menu that each worker can access on the mobile app. (Learn more in [Mobile device user accounts](mobile-device-work-users.md).) In this way, you can set up a system that supports several different menu structures, where each worker sees only the menu items that are relevant to them.

To set up menus for mobile devices, follow these steps:

1. Go to **Warehouse management** > **Setup** > **Mobile device** > **Mobile device menu**.
1. Perform one of the following actions:
    - To add a new menu or submenu, on the Action Pane, select **New**.
    - To edit an existing menu or submenu, on the list pane, select the menu you want to edit. Then, on the Action Pane, select **Edit**.

1. In the header of the menu, make the following settings:
    - **Name**: Enter a name for the menu or submenu. This name is internal and must be unique. You can't edit this field after you save the record.
    - **Description**: Enter a short description for the menu or submenu.

1. In the **Mobile device menus** section, find and select a menu item or submenu you'd like to add in the **Available menus and menu items** column. Then select the right arrow button to move selected item to the **Menu structure** column.
1. Use the up arrow and down arrow buttons next to the **Menu structure** column to arrange the items in the menu.

    > [!TIP]
    > Workers can only access menu items that are included in the menu that is assigned to their [mobile device user account](mobile-device-work-users.md) (or a submenu of that menu). This restriction also applies to menu items that are intended for use as [detours](detours.md), but which you might not want workers to access directly from the menu. In this case, add the detour items to the relevant menus and then hide the items. To hide an item included in a menu, right-click on it in the **Menu structure** column and select **Hide**. To show an item that is currently hidden, right-click on it and select **Show**. (Select **Edit** from the Action Pane if you don't see the **Hide** or **Show** options.)

1. On the Action Pane, select **Save**.

## Test mobile device menu items

Only an administrator account can access the browser-based mobile device app emulator. For testing and live warehouse processes, use the [Warehouse Management mobile app](install-configure-mobile-app.md) instead.

## Related information

- [Set up a mobile device menu item for completing work of type Purchase order](set-up-mobile-device-menu-item-purchase-order-putaway.md)
- [Set up a mobile device menu item to register received items](set-up-mobile-device-menu-item-register-received-items.md)
- [Inventory statuses](../inventory/inventory-statuses.md)

[!INCLUDE[footer-include](../../includes/footer-banner.md)]
