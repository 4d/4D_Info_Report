# aa4D_M_Folder_Rep_GetPath_local (invisible / secured)

## Overview

This page documents aa4D_M_Folder_Rep_GetPath_local in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Folder_Rep_GetPath_local (vp_FolderPath)
```

| Parameter | Type | Description |
|---|---|---|
| vp_FolderPath | Pointer | Pointer to the text variable that will get the Full pathname of the current local folder report (if set before). $1-> will contain the current Full pathname |
| Result: Vb_OK | Boolean | No error was detected for this operation: $0=True. |

## Description (updated in v4.98)

The **aa4D_M_Folder_Rep_GetPath_local** function lets you get the current location of the local report.  
(if you have used before the method [aa4D_M_Folder_Rep_SetPath_local](aa4D_M_Folder_Rep_SetPath_local.md) to define its location)

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Folder_Rep_SetPath_local.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Get_Component_Version.md)
<!-- NAV_BUTTONS_END -->
