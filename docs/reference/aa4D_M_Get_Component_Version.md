# aa4D_M_Get_Component_Version

## Overview

This page documents aa4D_M_Get_Component_Version in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Get_Component_Version ({vp_TextResult})
```

| Parameter | Type | Description |
|---|---|---|
| vp_TextResult | Pointer | Pointer to the text variable (or field) to get the result. |

## Description

The **aa4D_M_Get_Component_Version** function lets you get the current version of the component 4D_Info_Report.

Example of content in the pointed variable, executing this shared method: `"4.98.5 21 (2026-12-18)"`

If the method is called without parameter, the version will be displayed in an ALERT.

See also the preemptive function [aa4D_M_Get_Component_Version_t](aa4D_M_Get_Component_Version_t.md).

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Folder_Rep_GetPath_local.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Get_Component_Version_t.md)
<!-- NAV_BUTTONS_END -->
