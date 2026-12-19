# aa4D_M_Folder_Reports_Path_Set (New in v4.98.1)

## Overview

This page documents aa4D_M_Folder_Reports_Path_Set in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Folder_Reports_Path_Set ({Report_Name_p})
```

| Parameter | Type | Description |
|---|---|---|
| Report_Name_p | Pointer | Pointer to a text containing the platformPath of the folder |
| Result: Vb_OK | Boolean | The result and memorized path is a valid folder path. |

## Description

**Note:** This method replaces the previously named method: [aa4D_M_Folder_Rep_SetPath_local](aa4D_M_Folder_Rep_SetPath_local.md).

This new shared method sets the full pathname of the ‘Folder_Reports’, where new reports will be created on the Server, and parsed via the dialogs of the component.

The **aa4D_M_Folder_Reports_Path_Set** method must be executed before creating new reports, and defines a specific location for the folder of reports where new reports will be recorded by the Server. This shared method executes the required code on the Server, so it can be executed on remote mode too.

- If the pointed text is “Default”, the Folder will get the default new path: `Folder(fk logs folder; *)` + "Folder_reports"
- If the passed path already exists as the current path for this folder, nothing changes.
- If the passed path does not exist, the folder will be created and remembered as the new one.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_NP_Dialog_About_4DIR.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Win_Manufact_Model_Get.md)
<!-- NAV_BUTTONS_END -->
