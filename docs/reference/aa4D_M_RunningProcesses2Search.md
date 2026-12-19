# aa4D_M_RunningProcesses2Search (New in v4.50)

## Overview

This page documents aa4D_M_RunningProcesses2Search in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_RunningProcesses2Search ({Text2Search}) -> Text
```

| Parameter | Type | Description |
|---|---|---|
| Text2Search | Text | A text string, for example “msEdge” |
| *or* | Collection | A string of collection, for example `["Sentinel", "Activity monitor"]` |
| *or* | Pointer | Pointer to an Array text: Mytext2Search{1}, Mytext2Search{2}, etc. |
| Result: Content result | Text | A string of collection: answer with a collection of paired values (name, pid) |

## Description

The **aa4D_M_RunningProcesses2Search** function searches every process running on the computer whose name begins with each name listed as parameter.

If there is a file inside the Resources folder of the component named «ProcessesToListServer.txt», you don’t need to pass a parameter to search: the list will be inside the document, formatted as a collection.  
If this file contains “[STOP]”, you prevent the use of this shared method.

When creating the first report, the same search is done with the content of «ProcessesToListServer.txt» and the result is included in the «ProcessesInfoList» property of the Array_profiler.json file (see the example in [Version 4.50 of Last implementations/Changes](08_changes.md#version-450)).

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_StoredProc_frequency_Get.md) | [Summary](./01_introduction.md) | [Next](./04_main_parameter.md)
<!-- NAV_BUTTONS_END -->
