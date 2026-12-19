# aa4D_M_Dialogs_Margins_Set (invisible)

## Overview

This page documents aa4D_M_Dialogs_Margins_Set in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Dialogs_Margins_Set (topMargin {; leftMargin})
```

| Parameter | Type | Description |
|---|---|---|
| topMargin | Longint | Number of pixels for the top margin of the MDI/Screen |
| leftMargin | Longint (optional) | Number of pixels for the left margin of the MDI/Screen |

## Description

The **aa4D_M_Dialogs_Margins_Set** command (to be executed at first usage of the component) sets the minimal margins of all the component dialogs (Report, Compare, Graph, Export) displayed in the MDI or current screen. Left margin is an optional parameter. The set values are stored in the ‘4D_Info_Report_Dialogs.xml’ file.

**Note:** a minimum of 56 is forced for the top margin of these dialogs.

This local preference file is completed: 4D_Info_Report_Dialogs.xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<preferences>
<window_sizes>
<report_size>top="0" left="8" height="0" width="0"</report_size>
<dialog_compare_size>dialog_compare_top="56" dialog_compare_left="8"
dialog_compare_height="0" dialog_compare_width="0"</dialog_compare_size>
<dialog_graph_size>dialog_graph_top="674" dialog_graph_left="8" dialog_graph_height="420"
dialog_graph_width="1121" dialog_graph_mini="false"</dialog_graph_size>
<dialogs_margins>dialogs_margin_top="56" dialogs_margin_left="8"</dialogs_margins>
</window_sizes>
</preferences>
```

(to access this file, execute the shared method [aa4D_M_Show_Preferences](aa4D_M_Show_Preferences.md))

- ‘dialogs margins’ define the minimal top and left margins to be applied to any dialog of the component. The dialogs_margin_top cannot be lower than 56, to handle possible bar.
- The Compare and Graph dialogs position and size are also set in this file, and match the latest used position and size, to be applied for the next usage of the component.

To read the current values, use [aa4D_M_Dialogs_Margins_Get](aa4D_M_Dialogs_Margins_Get.md).

---

## Note for the shared methods description

**«(invisible)»** next to the name of the shared method: This method is not visible in “Execute method…”

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Agent_Get_Records_Call.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Dialogs_Margins_Get.md)
<!-- NAV_BUTTONS_END -->
