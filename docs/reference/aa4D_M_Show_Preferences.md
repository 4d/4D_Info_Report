# aa4D_M_Show_Preferences (invisible)

## Overview

This page documents aa4D_M_Show_Preferences in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Show_Preferences ({vp_TextResult})
```

| Parameter | Type | Description |
|---|---|---|
| vp_TextResult | Pointer | Pointer to the text variable (or field) to get the Path. |

## Description

The **aa4D_M_Show_Preferences** command without parameter shows on Disk the content of the folder «4D_Info_Report_Prefs».

If a pointer is passed as parameter, the path of the folder is returned via $1->. If the new preferences file «4DIR_General_Prefs.json» did not exist, it is created with the default values.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Get_Information_Text.md) | [Summary](./01_introduction.md) | [Next](./aa4D_NP_Reports_Max_Set_Limit.md)
<!-- NAV_BUTTONS_END -->
