# aa4D_NP_Util_CreateReport

## Overview

This page documents aa4D_NP_Util_CreateReport in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_NP_Util_CreateReport ({FacelessMode}; {ContentMode}; {CommentPointer}; {Nb processes list})
```

| Parameter | Type | Description |
|---|---|---|
| FacelessMode | Integer | If >0, hide the dialog after creating the report. |
| ContentMode | Integer | Define the mode of the description of report (for tables). Default is to describe all if this parameter is omitted (see [Description of the main parameter](04_main_parameter.md)) |
| CommentPointer | Pointer | Pointer to a text from the Host DB to be included in the report |
| Nb processes list* | Integer | Define the number of processes to list in the report |

## Description

The **aa4D_NP_Util_CreateReport** command is the main command of this component:  
This is the one you will ask your customers to use when you need to get a picture of the Hardware and Software configuration, 4D version and settings and volume of the database.

If you ask to execute it on 4D Server, there will be no dialog indicating when it is done, but waiting for a minute will secure that the report was created on the Server.

If executed in Local Mode or running Stand-Alone, a dialog will be displayed with the content of the report: from this dialog, you will be able to access the created text file(s).

The first time a report is created:
- A folder named “Folder_reports” will be created inside the “Logs” (if it does not exist)
- Some Launch of External process will parse some information about the computer
- A document “Array_profiler.json” will be created in the “Folder_reports”, with some constant values retrieved (only the first time a report is created after starting the 4D Application).

Please pay some attention to the Attention section of the report: we try to remind here what should be noticed (and in some cases changed).

**Note:** Nb processes list*: pass -1 for all tasks (up to the last 4000 current active ones).

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_CreateReport_faceless.md) | [Summary](./01_introduction.md) | [Next](./aa4D_NP_Util_CreateReport_Serv.md)
<!-- NAV_BUTTONS_END -->
