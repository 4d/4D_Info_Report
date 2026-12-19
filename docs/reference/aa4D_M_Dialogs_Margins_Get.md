# aa4D_M_Dialogs_Margins_Get (invisible)

## Overview

This page documents aa4D_M_Dialogs_Margins_Get in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Dialogs_Margins_Get -> Object
```

| Parameter | Type | Description |
|---|---|---|
| Result | Object | Object with the current dialogs margins |

## Description

The **aa4D_M_Dialogs_Margins_Get** function returns an object with this kind of content:

```json
{"Dialogs_Top_Margin": 56, "Dialogs_Left_Margin": 8}
```

Currently, an ALERT displays the content of this object when executed.

The values are stored in the ‘4D_Info_Report_Dialogs.xml’ file (to access this file, execute the shared method [aa4D_M_Show_Preferences](aa4D_M_Show_Preferences.md)).

To set the margin values, use [aa4D_M_Dialogs_Margins_Set](aa4D_M_Dialogs_Margins_Set.md).

---

## Note for the shared methods description

**«(invisible)»** next to the name of the shared method: This method is not visible in “Execute method…”

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Dialogs_Margins_Set.md) | [Summary](./01_introduction.md) | [Next](./aa4D_NP_Dialog_About_4DIR.md)
<!-- NAV_BUTTONS_END -->
