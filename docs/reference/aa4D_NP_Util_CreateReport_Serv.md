# aa4D_NP_Util_CreateReport_Serv

## Overview

This page documents aa4D_NP_Util_CreateReport_Serv in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_NP_Util_CreateReport_Serv ({FacelessMode}; {ContentMode}; {CommentPointer}; {Nb processes list})
```

| Parameter | Type | Description |
|---|---|---|
| FacelessMode | Integer | If >0, hide the dialog after creating the report. |
| ContentMode | Integer | Define the mode of the description of report (for tables). Default is to describe all if this parameter is omitted (see [Description of the main parameter](04_main_parameter.md)) |
| CommentPointer | Pointer | Pointer to a text from the Host DB to be included in the report |
| Nb processes list | Integer | Define the number of processes to list in the report |

## Description

The **aa4D_NP_Util_CreateReport_Serv** command is very similar to the [aa4D_NP_Util_CreateReport](aa4D_NP_Util_CreateReport.md) command.

The only difference is that it will create the report on the 4D Server computer “Folder_reports” when executed in Remote application.

**Note:** In a Server / Remote configuration, when executed, no dialog is displayed.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_NP_Util_CreateReport.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Report_CreateOnServerSee.md)
<!-- NAV_BUTTONS_END -->
