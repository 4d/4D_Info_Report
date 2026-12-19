# aa4D_M_Get_Component_Version_t (New in v4.60, preemptive, invisible)

## Overview

This page documents aa4D_M_Get_Component_Version_t in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Get_Component_Version_t -> Text
```

| Parameter | Type | Description |
|---|---|---|
| Result: vt_TextResult | Text | text with the version |

## Description

The **aa4D_M_Get_Component_Version_t** function lets you get the current version of the component 4D_Info_Report.

Example of content of the returned text value, after executing this shared method:  
`"4.98.5 IS 21 (2026-11-16)"`: (version 4, build 98.5, for 4D 21 LTS, date of the component).

---

## Note for the shared methods description

**«(secured)»** next to the name of the shared method of this component means that if a Host database method named «aa4D_M_Host_Allow_Report_access» exists (and is shared), it will be called to allow the execution of the shared method (see the [Deployment of the Component](09_deployment.md) chapter for the code to be used in this Host method; in the Host template v10 this method is named «aa4D_Host_M_Allow_Report_access»).

This method «aa4D_M_Host_Allow_Report_access» is part of the Host template database that is available with this component.

**«(invisible)»** next to the name of the shared method: This method is not visible in “Execute method…”

**«(preemptive)»** next to the name of the shared method: This is executed in a preemptive code.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Get_Component_Version.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Get_Information_Text.md)
<!-- NAV_BUTTONS_END -->
