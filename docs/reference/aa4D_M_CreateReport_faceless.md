# aa4D_M_CreateReport_faceless

## Overview

This page documents aa4D_M_CreateReport_faceless in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_CreateReport_faceless ({ContentMode}; {CommentPointer}; {Nb processes list})
```

| Parameter | Type | Description |
|---|---|---|
| ContentMode | Integer | Define the mode of the description of report (for tables). Default is to describe all if this parameter is omitted (see [Description of the main parameter](04_main_parameter.md)) |
| CommentPointer | Pointer | Pointer to a text from the Host DB to be included in the report |
| Nb processes list | Integer | Define the number of processes to list in the report |

## Description

The **aa4D_M_CreateReport_faceless** command allows you to create a report within the current process of your Host database. It was mainly designed as a tool to debug your code, when you need for example to get details on the memory and cache usage at a particular condition, or when repeating in a loop a part of your code to detect memory leaks. (it is usual to hide the Table list via the ContentMode parameter in this case).

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./03_list_of_shared_methods.md) | [Summary](./01_introduction.md) | [Next](./aa4D_NP_Util_CreateReport.md)
<!-- NAV_BUTTONS_END -->
