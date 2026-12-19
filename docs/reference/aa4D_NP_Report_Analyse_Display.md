# aa4D_NP_Report_Analyse_Display

## Overview

This page documents aa4D_NP_Report_Analyse_Display in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_NP_Report_Analyse_Display ({Report name or Full path}; {ReportContent})
```

| Parameter | Type | Description |
|---|---|---|
| Report name or Full path | Text | Name of the report or full path name of the report |
| ReportContent | Text | Text content of the corresponding report |

## Description

The **aa4D_NP_Report_Analyse_Display** command allows you to display a dialog that lets you compare the (last created) report with an earlier one (or a later one), and see for example the variation of records in each table (by value and percentage), to get an idea of what is moving most.

If you pass a Full path in $1, the Report will be directly parsed to retrieve its content.  
If you pass the Report Content in $2, the content will be parsed without opening the report file.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_NP_Get_Last_Server_Report.md) | [Summary](./01_introduction.md) | [Next](./aa4D_NP_Report_Compare_Display.md)
<!-- NAV_BUTTONS_END -->
