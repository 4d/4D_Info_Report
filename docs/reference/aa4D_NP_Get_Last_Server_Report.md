# aa4D_NP_Get_Last_Server_Report

## Overview

This page documents aa4D_NP_Get_Last_Server_Report in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_NP_Get_Last_Server_Report ({Report_Name_p}; {Report_Content_p})
```

| Parameter | Type | Description |
|---|---|---|
| Report_Name_p | Pointer | Pointer to a text to retrieve the name of the report |
| Report_Content_p | Pointer | Pointer to a text to retrieve the content of the report |

## Description

The **aa4D_NP_Get_Last_Server_Report** command allows you to retrieve the last report created in the Folder reports of the database, even from 4D Remote.

Without parameter, it will display its content in a dialog. You can then save it in your computer.  
(If run in Local mode, it will retrieve the last report of your application.)

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_NP_Schedule_Reports_Server.md) | [Summary](./01_introduction.md) | [Next](./aa4D_NP_Report_Analyse_Display.md)
<!-- NAV_BUTTONS_END -->
