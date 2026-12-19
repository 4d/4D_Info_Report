# Presentation

## Overview

This page documents Presentation in the 4D_Info_Report reference.

This information component is mainly designed to provide in readable text documents a description of:
- The computer (Hardware / Operating system)
- The version of the 4D Application
- The Host database settings (and tables summary)

---

- **Supported version of 4D (component updated in v4.98.5 or later):**
    - 4D **20** versions, 4D **21 LTS**, up to 4D 21 R5, and next Feature releases when available
    - _19 LTS versions with similar features are available with v4.98.5_

*Archives of older versions :*  
*For 4D 18: version v4.97.5*  
*For 4D 17: version v4.33 (one built for 64-bit only, another one also built for 32-bit)*  
*For 4D 16: version v4.9rZC rev3, for 4D 15: version v4.9rZ8 rev2,*  
*For 4D 14: version v4.9rZ2 rev1, for 4D 13: version v4.9rZ2 rev1,*  
*For 4D 13: version v4.9rZ2 rev1, for 4D 12: version v4.9rZ*

All versions of the component can handle reports created with 4D 21 Rx, 21, 20 Rx, 20, 19 Rx, 19, 18, 17, 16, 15, 14, 13, 12, with English or French description.

---

## Some information about this component:

- It does not require or use plug-ins or another component (including 4D SVG).
- It can be used with any Host database or as a stand-alone starting with **4D 20 (LTS or FR)**.  
  (The component will ask for an initial creation of a data file when used stand-alone).
- This component does not create or use table / record in the Host database (or in an external DB).

**Confidentiality:**  
The component does not access or share any record content, resource content, etc...  
It will only describe some basic elements of the structure (number and name of the tables, number of fields or indexes (but not their name or their type), and the number of records for each table. (optional parameter values let you hide some details).  
It will get some details on the computer and operating system, and the path names used for the database and the application.

**Compatibility:**  
4D_Info_Report can handle reports created by aa4D_Report (since v3-2011), with French or English content (the two possible languages currently used in the reports).

## Supported language for the interface and the content of the reports:
(Based on the release of 4D used: in French with a French release of 4D, otherwise in English.  
The built menu bars of the dialogs match other foreign languages (except Japanese))

## Supported Operating Systems, processors:
All Operating systems compatible with 4D, Intel/AMD processors, Apple Silicon (19.x, 20 and later)
- Also tested with Windows 11 26H2, currently an Insider Preview version from Microsoft
- Also tested with MacOS 27.0 (Golden Gate), currently a beta version (beta 6)

## Naming convention:
- **Name of the component:**  
  The current name of the component is now «**4D_Info_Report**» (previously: «4D_Info_Report_v4»).

  The **current v4.98.x updated zip archives** for 4D 20 LTS or upper are available for Intel/AMD including Silicon processors via the free 4D GitHub section:  
  [https://github.com/4d/4D_Info_Report](https://github.com/4d/4D_Info_Report)

  This GitHub link also includes this pdf documentation, A Host template DB with some example Host methods, and archives of the components for older 4D versions.

  **Archives updated on December 18, 2026:**
  - 4D_Info_Report_v4_98_5_I_19.zip (I= built for Intel(+AMD) only, compatible Rosetta mode)
  - 4D_Info_Report_v4_98_5_IS_19.zip (IS = built for Intel+AMD+Silicon)

  Not updated on January 13, 2026 or later:
  - 4D_Info_Report_v4_97_5_v18.zip (built for Intel(+AMD) only, compatible Rosetta mode)
  - 4D_Info_Report_v4_83_I_19R6.zip (I= built for Intel(+AMD) only, compatible Rosetta mode)
  - 4D_Info_Report_v4_83_IS_19R6.zip (IS = built for Intel+AMD+Silicon)

  Older versions archives ends with the corresponding 4D version: «_12» to «_17»

- **Name of the shared methods** (not changed for historical reasons)  
  The name of the shared methods always begins with «aa4D_».

- **Name of the created processes or worker:** always begins with «4DIReport_» ($ can lead)

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./01_introduction.md) | [Summary](./01_introduction.md) | [Next](./03_list_of_shared_methods.md)
<!-- NAV_BUTTONS_END -->
