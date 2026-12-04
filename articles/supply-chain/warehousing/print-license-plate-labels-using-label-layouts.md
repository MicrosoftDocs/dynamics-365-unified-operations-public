---
title: License plate label layouts and printing
description: Learn how to set up and print license plate labels using label layouts, including an outline on enabling license plate label layouts.
author: Mirzaab
ms.author: mirzaab
ms.reviewer: kamaybac
ms.search.form: WHSLabelLayout, WHSLabelLayoutDataSource, WHSDocumentRouting, WHSWorkTemplateTable, WHSRFMenuItem
ms.topic: how-to
ms.date: 10/09/2026
ms.custom:
  - bap-template
ai-usage: ai-assisted
---

# License plate label layouts and printing

[!INCLUDE [banner](../includes/banner.md)]

Label layouts control what information prints on a label and how it's arranged. You can define a license plate label layout in two ways:

- **Document routing label layouts** – These layouts provide basic layout capabilities.
- **Label layouts** – These layouts let you build more advanced layouts. Your layouts can have repeating structures and include header, body, and footer elements. You can print information from the related tables and define custom date, time, and number formats.

This article describes how to create and use *label layouts* for license plate labels. Learn more about *document routing label layouts* in [Document routing label layouts](document-routing-layout-for-license-plates.md).

## Enable license plate label layouts

To enable license plate label layouts, set up the following elements (as described later in this article):

- **[Warehouse management parameters](#parameters)** – Define whether to use document routing label layouts or label layouts.
- **[License plate label layout](#lp-label-layout)** – Define the label layout to use for the license plate labels.
- **[License plate label routing](#routing)** – Define which Zebra Programming Language (ZPL) layouts should print to which network printer and under which conditions.

## <a name="parameters"></a>Set up warehouse management parameters

Follow these steps to set up warehouse parameters for license plate label printing.

1. Go to **Warehouse management** > **Setup** > **Warehouse management parameters**.
1. On the **General** tab, on the **License plates** FastTab, set the **Use label layouts for license plate labels** option to *Yes* to use label layouts for your license plates (as described in this article). Set it to *No* to use [document routing label layouts](document-routing-layout-for-license-plates.md) instead.

## <a name="lp-label-layout"></a>Create a license plate label layout

The label layout controls what information prints on the label and how it's arranged. Enter the ZPL code to send to the printer. Typically, you copy this code from a label designer program.

As the system generates a label, it replaces field and method names that the label layout uses with actual values. You can find text that the system replaces by looking for dollar signs (`) in the code.

### Create a basic label layout

Follow these steps to create a license plate label layout.

1. Go to **Warehouse management** > **Setup** > **Document routing** > **Label layout**.
1. At the top of the list pane, set the **Label layout type** field to *License Plate Label*.
1. On the Action Pane, select **New** to create a label.
1. Set the following fields for the new label:

    - **Label layout ID** – Enter a name for the layout (for example, *License plate*).
    - **Description** – Enter a short description of the layout (for example, *License plate*).
        - **Definition type** – Select the method used to define the label layout:

        - *ZPL* – Define the label layout by using ZPL.
        - *Variables* – Define a label layout that you can use with an external service. (Learn more in [Print labels using an external service](../supply-chain-dev/label-printing-using-external-label-service.md).) If you select this option, the **Printer text layout** FastTab provides grids where you define system variables and data variables. Under **System variables**, set the **LabelFile** field to the path of the label design in the external system, and set the **Quantity** field to the number of labels to print. Under **Data variables**, define the values that Microsoft Dynamics 365 Supply Chain Management sends by mapping them to the corresponding placeholders in the label design from the external system.
        - *Variables (script)* – Use the script format to define a label layout that you can use with an external service. (Learn more in [Print labels using an external service](../supply-chain-dev/label-printing-using-external-label-service.md).) On the **Printer text layout** FastTab, define the label file, the quantity, and the values to send. Here's an example.

            ```plaintext
            "filePath": "/Instant Print/GS1-128.nlbl", 
            "quantity": "1",
            "dataSources": [
            {
                "GTIN of Contained Trade Items": "06183928726611",
                "Product_name": "D365FO: $ItemName$"
            }
            ]
            ```

    - **Label layout data source ID** – Leave this field blank if you use only license plate data. If you must include data from other tables, select a label layout data source that has the required joins. The next section in this article describes how to set up and use a label layout data source.
    - **Enable label template support** – Leave this option set to *No* for now. (When it's set to *Yes*, you can add header, row, and footer elements to your layout, as described later in this article.)
    - **Date, time, and number format** – Select the language to use when date, time, and number values that appear in the label layout are formatted.
    - **Printer stock type** – Select a *printer stock type*. A printer stock type typically describes the type of paper that a specific printer uses. It's also used to specify the type of paper that a specific label layout should be printed to. Learn more about how to set up printer stock types in [Set up printer stock types](dynamic-printing-selection.md#stock-type).

1. On the **Printer text Layout** FastTab, enter label code in a way that's appropriate for the selected definition type. The following example shows code that you can copy and paste for testing if the **Definition type** field is set to *ZPL*.

    ``` ZPL
    CT~~CD,~CC^~CT~
    ^XA~TA000~JSN^LT0^MNM,0^MTT^PON^PMN^LH0,0^JMA^PR8,8~SD15^JUS^LRN^CI27^PA0,1,1,0^XZ
    ^XA
    ^MMT
    ^PW831
    ^LL609
    ^LS0
    ^FT19,59^A0N,28,28^FH\^CI28^FDLicense plate label^FS^CI27
    ^FT19,148^A0N,42,43^FH\^CI28^FDItem: ^FS^CI27
    ^FT128,148^A0N,42,43^FH\^CI28^FD$ItemId$ ^FS^CI27
    ^BY3,3,180^FT116,525^BCN,,Y,N
    ^FH\^FD$LicensePlateId$^FS
    ^FT19,206^A0N,42,43^FH\^CI28^FDQty:^FS^CI27
    ^FT128,206^A0N,42,43^FH\^CI28^FD$Qty$^FS^CI27
    ^PQ1,0,1,Y^XZ
    ```

    > [!NOTE]
    > While you're customizing the label code on the **Printer text layout** FastTab, you can add valid field and method names by following these steps:
    >
    > 1. In the **Tables** list, select the table.
    > 1. Depending on the type of item that you want to add, select either the **Fields** tab or the **Methods** tab, then select the name of the field or method to add.
    > 1. If the **Definition type** field is set to *ZPL* or *Variables (script)*, select **Insert at end of text** to add the field or method to the end of the code. As you require, move the new field or method to the place in the code where you want to use it.
    > 1. If the **Definition type** field is set to *Variables*, select a row in the **Data variables** table, then select **Insert field reference** to add the field or method as a field value.

1. On the Action Pane, select **Save**.

### Set up and use a label layout data source

In the label layout in the preceding example, you use only the license plate ID (`$LicensePlateId`), and this value is available directly in the license plate table. If you want to include related information, such as the order number that's related to a license plate, and the required layout label data source doesn't already exist, follow these steps to create it and then select it in your label layout.

1. Go to **Warehouse management** > **Setup** > **Document routing** > **Label layout data source**.
1. On the Action Pane, select **New**.
1. Set the following fields for the new label layout data source:

    - **Label layout data source ID** – Enter a name for the data source, such as `LPPlusPurchOrder`.
    - **Description** – Enter a short description of the data source, such as `License plate + Purchase order`.
    - **Label layout type** – Select *License plate label*.
    - **Join type** – Select the type of joins to use in the data source. Choose one of the following options:
       - *Inner* – Use inner joins, which only return rows where there's a match in both tables. This join type creates more specialized joined tables. This option is the default behavior.
       - *Outer* – Use outer joins, which return all rows from the left table and the matched rows from the right table. This join type creates larger joined tables that contain more information.

    Using outer joins can sometimes help reduce the number of label layout data sources that you need to set up. For example, a license plate label with an inner join to batch requires two label layout data sources: one for items that are batch enabled and one for items that aren't. However, an outer join would let you use just one label layout data source because it returns all items, regardless of whether they're batch enabled. If you instead only want to print labels for non-batch items, then an inner join might work better.

1. On the Action Pane, select **Save**.
1. On the Action Pane, select **Edit query**.
1. A standard query editor dialog box appears. On the **Joins** tab, add joins to the required tables. For example, if you want your label to show the order number, you might make a join to the purchase order table.
1. Go to **Warehouse management** > **Setup** > **Document routing** > **Label layout**.
1. Create or select a label layout, and then, in the **Label layout data source ID** field, select the record that you just created.
1. You can now add the new field values to the print layout code. Be sure to reference the correct `table.field-names` values in the ZPL code. The additional tables include a number as a suffix (`_#`).

> [!CAUTION]
> On the **Label layout data source** page, be careful about removing a table from the query for an existing record. You might remove field and method names that are already used in existing label layouts.

### <a name="label-template"></a>Enable label template support

Label templates let you design labels that have more advanced layouts, which can include header, row, and footer elements. Follow these steps to format a label that includes label template elements.

1. Go to **Warehouse management** > **Setup** > **Document routing** > **Label layout**.
1. At the top of the list pane, set the **Label layout type** field to *License Plate Label*.
1. Follow one of these steps:

    - To create a new layout, select **New** on the Action Pane.
    - To edit an existing layout, select the layout on the list pane, then select **Edit** on the Action Pane.

1. In the **Label layout data source ID** field, select a data source. (You need a data source to enable label template support. However, if you need only license plate data, you can select a simple data source where no joins are defined.)
1. Set the **Enable label template support** option to *Yes*.
1. Use the `{{Header ... }}`, `{{Row ... }}`, and `{{Footer ... }}` elements in your code. The following example shows a label that includes all these elements. It prints data about items that are put in a license plate.

    ``` ZPL
    {{LabelStart
    ^FX ... ZPL commands that will be printed on every label ...
    CT~~CD,~CC^~CT~
    ^XA
    ~TA000
    ~JSN
    ^LT0
    ^MNM,0
    ^MTT
    ^PON
    ^PMN
    ^LH0,0
    ^JMA
    ^PR8,8
    ~SD15
    ^JUS
    ^LRN
    ^CI27
    ^PA0,1,1,0
    ^XZ
    ^XA
    ^MMT
    ^PW831
    ^LL609
    ^LS0
    }}
    {{Header
    ^FT31,59^A0N,28,28^FH\^CI28^FDLicense plate label with work lines^FS^CI27
    ^BY3,3,180^FT116,300^BCN,,Y,N
    ^FH\^FD$WHSLicensePlateLabel.LicensePlateId$^FS
    }}
    {{Row Table=WHsWorkLine_1 StartY=400 IncY=68 RowsPerLabel=5
    ^FT19,$position.YPos$^A0N,42,43^FH\^CI28^FDLine:^FS^CI27
    ^FT128,$position.YPos$^A0N,42,43^FH\^CI28^FD$WHSWorkLine_1.ItemID$^FS^CI27
    ^FT250,$position.YPos$^A0N,42,43^FH\^CI28^FD$WHSWorkLine_1.QtyWork$^FS^CI27
    }}
    {{LabelEnd
    ^PQ1,0,1,Y
    ^XZ
    }}
    ```

    > [!NOTE]
    > Because of the `RowsPerLabel=5` attribute, this example loops over license plate lines and splits out a label for each set of five license plate lines. If you change the attribute to `RowsPerLabel=1`, a label is generated for each line.
    >
    > This example prints one copy of each label. If you need more copies (for example, one copy for each side of the license plate), set the `n` value for the `\^PQn` section in the footer to the required number of copies. For example, to print two copies of each label, specify `\^PQ2`.

## <a name="routing"></a>Set up license plate label routing

To specify the license plate label layouts and where to print them, define a document routing record as described in the following procedure.

1. Go to **Warehouse management** > **Setup** > **Document routing** > **Document routing**.
1. At the top of the list pane, set the **Work order type** field to *Purchase orders*.
1. On the Action Pane, select **New** to create a routing record.
1. On the header of the new routing record, set the following fields:

    - **Sequence number** – Enter an integer to define the order that the routing record is evaluated in. Each routing must have a unique sequence number. The system evaluates routings in order of ascending sequence numbers and uses the first routing that meets the criteria.
    - **Name** – Enter a name for the routing record. For example, enter *License plate*.

1. On the **Overview** FastTab, use the following fields to define the criteria that select the label routing:

    - **Warehouse** – Specify the warehouse where the routing is used.
    - **Mobile device user ID** – Specify the user ID that the routing is used for. To use the routing for any worker, leave this field blank.
    - **Account number** – Specify the vendor account that the routing is used for. To use the routing for any vendor, leave this field blank.
    - **Carrier** – Specify the carrier that the routing is used for. To use the routing for any carrier, leave this field blank.
    - **Work template** – Specify the work template that the routing is used for. To use the routing for any work template, leave this field blank.
    - **From zone ID** and **To zone ID** - Specify the range of zones that the routing is used for. To use the routing for any zone, leave these fields blank.
    - **Run query** – To add custom selection criteria to a routing record, set this option to *Yes*, then select **Edit query** on the Action Pane. A standard query editor dialog box appears, where you can add more selection criteria.

1. On the **Document routing printers** FastTab, assign the printer and label layout that should be used when the criteria for the routing record are met. Select **New** on the toolbar to add a line to the grid. Then set the following fields for the new line:

    - **Name** – Select an appropriate ZPL printer. Learn more in [Install the Document Routing Agent to enable network printing](../../fin-ops-core/dev-itpro/analytics/install-document-routing-agent.md). Leave this field blank if you want to use [dynamic printer selection](dynamic-printing-selection.md).
    - **Use specified printer** – If you want to use dynamic printer selection and use the configured printer as a fallback when dynamic printer selection doesn't find a more specific printer, set this field to *As fallback printer*. If this field is set to *Always* and a printer is configured, then dynamic printer selection is disabled.
    - **Label layout ID** – Select the label layout to use. The example label layout ID value that was suggested earlier in this article was *License plate*.

## Automatically print labels when purchase orders are received by using the mobile app

If you want to automatically print a license plate label each time a new purchase order is received, configure mobile device menu items as described in the following procedure.

1. Go to **Warehouse management** > **Setup** > **Mobile device** > **Mobile device menu items**.
1. Follow one of these steps:

    - To create a new menu item, select **New** on the Action Pane.
    - To edit an existing menu item, select it in the list pane, and then select **Edit** on the Action Pane.

1. Set the following fields for the new or selected menu item:

    - **Menu item name** – Enter an internal name for the new menu item. For example, enter *Mixed*.
    - **Title** – Enter the item name as it should appear in the Warehouse Management mobile app. For example, enter *Mixed LP Receiving*.
    - **Mode** – Select *Work*.
    - **Work creation process** – Select *Mixed license plate receiving*.
    - **Print label** – Set this option to *Yes*.

1. Close the page.

If you create a new mobile device menu item, you must add it to the mobile device menu, as shown in the following example. In this example, you add it to the existing **Inbound** mobile device menu.

1. Go to **Warehouse management** > **Setup** > **Mobile device** > **Mobile device menu**.
1. On the Action Pane, select **Edit**.
1. In the list pane, select the **Inbound** menu.
1. In the **Available menus and menu items** column, select the mobile device menu item that you created (for example, *Mixed*).
1. Select the **Add** button (right arrow) to move the menu item into the **Menu structure** column.
1. Close the page.

## Control when a label prints by using a work template

The **Print label** option on a mobile device menu item prints a license plate label only after every step in the related work template is completed. When you need the label earlier in the process, add a line that has a work type of *Print* to the work template, and position it at the point where the label should print.

This approach is useful for outbound flows. For example, in a sales order picking process, you can print the license plate label as soon as the last item is picked, so that the worker can apply the label before moving the license plate to a staging or baydoor location.

Follow these steps to add a print step to a work template.

1. Go to **Warehouse management** > **Setup** > **Work** > **Work templates**.
1. In the **Work order type** field, select the work order type that the template applies to (for example, *Sales orders*).
1. In the list, select the work template to modify. Then, on the Action Pane, select **Edit**.
1. On the **Work template details** FastTab, select **New** to add a line, and set the following fields:

    - **Work type** – Select *Print*.
    - **Work class ID** – Select the same work class that's used by the surrounding lines in the template. Workers can process only the work classes that are allowed on the mobile device menu item that they use.
    - **Mandatory** – Set this option to *Yes* if the label must always print. Set it to *No* if the print step can be skipped.

1. Use the **Move up** and **Move down** buttons to position the new line where the label should print. For example, to print the label as soon as picking is complete, position the print line immediately after the last *Pick* line.
1. On the Action Pane, select **Save**. Confirm that the **Valid** checkbox is selected.

A print line isn't a step that workers complete on their mobile device. It has no location, and the system closes it automatically when the work reaches it.

> [!NOTE]
> Set the **Print label** option to *No* on the mobile device menu item when the work template controls the printing. If you leave both settings turned on, the system prints a label twice: once at the print line, and again when all the work steps are completed.

## Run a scenario to print license plate labels

To experiment with printing license plate labels, set up a scenario for mixed license plate receiving through the Warehouse Management mobile app. Learn more in [Mixed license plate receiving](../supply-chain-management-mobile-app/mixed-license-plate-receiving.md). Follow the instructions in that article, and confirm that the scenario described in this article is supported.

## Related information

- [Document routing label layouts](document-routing-layout-for-license-plates.md)
- [Container label layouts and printing](print-container-labels.md)
- [Custom label layouts and printing](custom-label-layouts-and-printing.md)
- [Configure number sequences for warehouse flows](configure-number-sequence-extensions.md)
- [Dynamic printer selection](dynamic-printing-selection.md)
- [Create and configure mobile device menu items](../supply-chain-management-mobile-app/mobile-device-menu-items.md)
