# aa4D_M_Agent_Get_Records_Call (invisible)

## Overview

This page documents aa4D_M_Agent_Get_Records_Call in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Agent_Get_Records_Call ({Vt_format_answer}; {SQL_time_min}; {SQL_time_max}) -> Text
```

| Parameter | Type | Description |
|---|---|---|
| Vt_format_answer | Text | “JSON” or “XML” (optional, default is JSON) |
| SQL_time_min | Integer | Minimal SQL timestamp to retrieve results (optional) |
| SQL_time_max | Integer | Maximal SQL timestamp to retrieve results (optional) |
| Result: Content result | Text | Answer in JSON (or XML) containing the results for the SQL time limits. |

## Description

The **aa4D_M_Agent_Get_Records_Call** command can retrieve calculated results (using a buffer of the last 100 values) depending of the criteria.  
**Note:** The stored procedure must be activated first ([aa4D_NP_Agent_Schedule_Call](aa4D_NP_Agent_Schedule_Call.md)).

---

## Note for the shared methods description

**«(secured)»** next to the name of the shared method of this component means that if a Host database method named «aa4D_M_Host_Allow_Report_access» exists (and is shared), it will be called to allow the execution of the shared method (see the [Deployment of the Component](09_deployment.md) chapter for the code to be used in this Host method; in the Host template v10 this method is named «aa4D_Host_M_Allow_Report_access»).

This method «aa4D_M_Host_Allow_Report_access» is part of the Host template database that is available with this component.

**«(invisible)»** next to the name of the shared method: This method is not visible in “Execute method…”

**«(preemptive)»** next to the name of the shared method: This is executed in a preemptive code.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_NP_Agent_Schedule_Call.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Dialogs_Margins_Set.md)
<!-- NAV_BUTTONS_END -->
