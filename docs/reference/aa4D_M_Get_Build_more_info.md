# aa4D_M_Get_Build_more_info (New in v4.98.1, preemptive)

## Overview

This page documents aa4D_M_Get_Build_more_info in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Get_Build_more_info ({buildNum}; {MainVers_txt}) -> Text
```

| Parameter | Type | Description |
|---|---|---|
| buildNum | Integer | Build number (optional) |
| MainVers_txt | Text | Main version, for example “21 R3” (optional) |
| Result | Text | Identified Public release or Hotfix |

## Description

This preemptive new method returns the identified Public release or Hotfix:

- Without parameter (for the current build of 4D):  
  “21 R3 Hotfix 1 (August 17, 2026)” or an empty line (if a Nightly build)
- With the two optional parameters ($buildNum=100203, and $MainVers_txt=“21 R3”):  
  “21 R3 Public release (April 21, 2026)”

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Win_Manufact_Model_Get.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_StoredProc_frequency_Set.md)
<!-- NAV_BUTTONS_END -->
