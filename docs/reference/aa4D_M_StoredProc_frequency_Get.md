# aa4D_M_StoredProc_frequency_Get (preemptive, invisible)

## Overview

This page documents aa4D_M_StoredProc_frequency_Get in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_StoredProc_frequency_Get -> Real
```

| Parameter | Type | Description |
|---|---|---|
| Result: DelayBetween | Real | Defined in minute(s) the delay between two reports |

## Description

*(New in v4.60)*

The **aa4D_M_StoredProc_frequency_Get** function returns the current value of the delay between the creation of reports in the Stored procedure:

- If the real value returned = 0 : the Stored procedure is not running (on the Server)
- If the real value returned > 0 : the Stored procedure is running (on the Server), with the value as minute(s). This value might be different than an integer value: 0.25 (or 0,25) equal 15 seconds

(Can replace the older v4.20 shared method “aa4D_M_Schedule_Reports_Info” that was not preemptive.)

To change the value, use [aa4D_M_StoredProc_frequency_Set](aa4D_M_StoredProc_frequency_Set.md).

---

## Note for the shared methods description

**«(secured)»** next to the name of the shared method of this component means that if a Host database method named «aa4D_M_Host_Allow_Report_access» exists (and is shared), it will be called to allow the execution of the shared method (see the [Deployment of the Component](09_deployment.md) chapter for the code to be used in this Host method; in the Host template v10 this method is named «aa4D_Host_M_Allow_Report_access»).

This method «aa4D_M_Host_Allow_Report_access» is part of the Host template database that is available with this component.

**«(invisible)»** next to the name of the shared method: This method is not visible in “Execute method…”

**«(preemptive)»** next to the name of the shared method: This is executed in a preemptive code.

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_StoredProc_frequency_Set.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_RunningProcesses2Search.md)
<!-- NAV_BUTTONS_END -->
