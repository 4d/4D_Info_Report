# aa4D_M_StoredProc_frequency_Set (preemptive, invisible)

## Overview

This page documents aa4D_M_StoredProc_frequency_Set in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_StoredProc_frequency_Set ({Frequency})
```

| Parameter | Type | Description |
|---|---|---|
| Frequency | Real | If >0, new frequency to be applied to the stored procedure. |

## Description

*(New in v4.60)*

The **aa4D_M_StoredProc_frequency_Set** command sets the frequency of the Stored procedure that creates reports (on the Server): the delay, in minute(s), between the creation of two reports.

To read the current value, use [aa4D_M_StoredProc_frequency_Get](aa4D_M_StoredProc_frequency_Get.md).

---

## Note for the shared methods description

**«(secured)»** next to the name of the shared method of this component means that if a Host database method named «aa4D_M_Host_Allow_Report_access» exists (and is shared), it will be called to allow the execution of the shared method (see the [Deployment of the Component](09_deployment.md) chapter for the code to be used in this Host method; in the Host template v10 this method is named «aa4D_Host_M_Allow_Report_access»).

This method «aa4D_M_Host_Allow_Report_access» is part of the Host template database that is available with this component.

**«(invisible)»** next to the name of the shared method: This method is not visible in “Execute method…”

**«(preemptive)»** next to the name of the shared method: This is executed in a preemptive code.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Get_Build_more_info.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_StoredProc_frequency_Get.md)
<!-- NAV_BUTTONS_END -->
