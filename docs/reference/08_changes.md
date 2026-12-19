# Last implementations/changes

## Navigation rapide

- [Version 4.98.5](#version-4985)
- [Version 4.98.2](#version-4982)
- [Version 4.98.1](#version-4981)
- [Version 4.98.1 (2)](#version-4981-2)
- [Version 4.97.6](#version-4976)
- [Version 4.97.5](#version-4975)
- [Version 4.97.2](#version-4972)
- [Version 4.97.1](#version-4971)
- [Version 4.96](#version-496)
- [Version 4.90](#version-490)
- [Version 4.80](#version-480)
- [Version 4.7x](#version-47x)
- [Version 4.60](#version-460)
- [Version 4.50](#version-450)
- [Version 4.40](#version-440)

## Version 4.98.5

### Fixed

- The components generated up to v4.98.2 could not execute under macOS 27 (Silicon mac).
- A proposed creation of a local folder could raise unexpectedly, also, the dialog was in French (Many thanks to Wayne Stewart to raise this issue).
- Few models of Apple computers had a wrong screen size description (also repaired when parsing the reports).
- Many other fixed bugs.

### Implemented in v4.98.5 (compared to earlier versions)

- The components generated up to v4.98.2 could not execute under macOS 27.
- A new pdf documentation is available (this document).
- A new Host template database is available via GitHub: the methods have been renamed: …Host_M
  - `4D_Info_Report_Host_T_v10_20.zip` (compatible 19 LTS and later)
- Last Public releases and Hotfixes identified:
  - 21.3 LTS Public release build 100721 (December 14, 2026)
  - 21 R4 Hotfix 2 build 100263 (December 9, 2026)
  - 21 R4 Hotfix 1 build 100224 (November 10, 2026)
  - 21.2 LTS Hotfix 2 build 100653 (November 6, 2026)
  - 21.2 LTS Hotfix 1 build 100611 (October 13, 2026)
  - 21 R4 Public release build 100185 (October 12, 2026)
- Last Security Attentions about macOS are updated (also during a parsing of a report):
  - update to 27.3 or later // Golden Gate
  - update to 26.7.4 or later // Tahoe
  - update to 15.8.4 or later // Sequoia
  - update to 27.3 or later // Safari
- All new mac models of 2026 are now identified.
- Full compatibility with some components (for the version retrieval), also when loaded via the Dependency manager:
  - Foundation (thanks to Wayne Stewart)
  - DisplayScale & Text to SVG (thanks to Keisuke Miyako)
  - Some updated components from Maurice Inzirillo
- If a file is detected with a pathname inside OneDrive (under Windows), an information is added in the Attention section:
  `Information : Pathname detected inside /OneDrive/`
- If a file is detected with a pathname inside Dropbox (under Windows), an information is added in the Attention section:
  `Information : Pathname detected inside /Dropbox`

### Array_profiler.json

The content of the **Array_profiler.json** file has been updated (the new or updated elements are `SDIMode`, `canUseFluentUI` and the last three lines).

Advantages of the changed format of the last three lines: the values don't change, and are no more related to the startup date and time of the start of the computer or the application.

```json
{
    "Manufacturer": "Micro-Star International (MSI)",
    "Model_identifier": "B760 GAMING PLUS WIFI DDR4 (MS-7D98)",
    "Memory": "98304 MB (96 GB)",
    "System_version": "Windows 11 Pro 26H2 (26340.10280)",
    "Number_of_processors": "1",
    "Processor_name": "Intel Core i7-12700KF (12th Gen)",
    "CPU_speed": "3.60 GHz",
    "Total_number_of_cores": "12",
    "Total_number_of_CPU_threads": "20",
    "System_web_browser": "Microsoft Edge 160.0 (160.0.4443.21)",
    "Application_type": "4D (US, VF)",
    "Application_version": "21 R4 (F0012140)",
    "Internal_build_4D": "21 R4 (100263)",
    "More_info_on_4D_release": "21 R4 Hotfix 2 (December 9, 2026)",
    "Date_modified": "2026-12-05",
    "Copyright": "4D SAS 1985-2026.All rights reserved.",
    "Host_compiled_mode": true,
    "Project_mode": true,
    "Application_pid": "9248",
    "volumeShadowCopyStatus": "notAvailable",
    "headless": false,
    "Launched_as_service": false,
    "SDIMode": false,
    "canUseFluentUI": true,
    "4DIR_component_version": "4.98.5 IS 21R4 (2026-12-18)",
    "Computer_started_since": "2026_12_18__03_23_58",
    "Application_started_at": "2026_12_18__07_49_38",
    "This_file_completed_at": "2026_12_18__07_49_43"
}
```

### Attention display level in the SVG graph

- A new SVG icon is displayed at the bottom right of the SVG graph, to display or change the level of Attentions pink polygon display (and the related Attention section of the selected report in the graph). (The click action on it is similar to the click on the 'Attention' button on top of the dialog.)

  The 3 possible levels of Attentions display: if you click the circle, you increase (or hide) the level of the Attention display.

  ![The three states of the Attention display level circle at the bottom right of the SVG graph](images/08_changes/image11.png)

### Ram disks

- Identification of some popular Ram disks under Windows and their association with the volumes:

  ![Information dialog, selector (16) Disk & Volume, listing RAM disks and their volumes under Windows](images/08_changes/image12.png)

### New Host method aa4D_Host_M_Allow_on_Server

- There is a new Host method `aa4D_Host_M_Allow_on_Server` that is tested under Remote access to the Server application, when executing [`aa4D_M_Get_Information_Text`](aa4D_M_Get_Information_Text.md):

```4d
// Method: aa4D_Host_M_Allow_on_Server (available in the new Host template v10)
// (Thomas Schlumberger, Preemptive method created in December 2026)
// This method is executed on the Server Application if a remote user asks to access Server info
// Like via 'aa4D_M_Get_Information_Text'
// If rejected by your code in this method, the remote user can try again 10 minutes later.

#DECLARE($vxBlob_Array : Blob)->$Allow : Integer
var $vlCompressed; $vlExpandedSize; $vlCurrentSize : Integer
ARRAY TEXT($aa4D_at_InfosUsers; 0)

BLOB PROPERTIES($vxBlob_Array; $vlCompressed; $vlExpandedSize; $vlCurrentSize)
If ($vlCompressed>0)  // compressed
	EXPAND BLOB($vxBlob_Array)
End if
BLOB TO VARIABLE($vxBlob_Array; $aa4D_at_InfosUsers)
If (Size of array($aa4D_at_InfosUsers)>=4)
	// - ($at_infos{1}:=Current user)
	// - ($at_infos{2}:=(local) IP. address
	// - ($at_infos{3}:=Current machine)
	// - ($at_infos{4}:=Current machine owner)
	// - ($at_infos{5}:=Calling component method (optional)
	
	// --- set your own conditions, depending on the 5 array elements, for example ---
	
	If ($aa4D_at_InfosUsers{2}="192.168@")  // "127.0.0.1")
		// ALERT("OK")
		$Allow:=1  // Accept
	Else 
		$Allow:=-1  // Reject
	End if 
End if
```

### aa4D_M_Get_Information_Text redesigned

- The method [`aa4D_M_Get_Information_Text`](aa4D_M_Get_Information_Text.md) has been redesigned. For example, when executed on 4D Remote (without parameter), this new dialog is displayed:

  ![New "Information Server" dialog with the -/+, Copy text, Local and json controls, displaying the Server information](images/08_changes/image13.png)

  If the new Host method `aa4D_Host_M_Allow_on_Server` has been implemented in your Host database (and shared with components with this exact same name), a restriction to access the information from the Server can be rejected, depending on your code.

  There is a "json" checkbox to change the format of the displayed information from json to text.

  Under remote, there is a "Local" checkbox to get the information related to the local machine.

> **Note:** some selector results have been grouped to be more useful, see [aa4D_M_Get_Information_Text](aa4D_M_Get_Information_Text.md) for their description.

Also, under remote, if you have not created a local report, one will be created in a temporary location to be able to display the content of the local Array_profiler.json file.

---

## Version 4.98.2

### Fixed

- When changing the level of Attention display in the SVG, the current selection of a report could be lost.
- Few models of Apple computers had a wrong screen size description (also repaired when parsing the reports).
- Few minor cosmetic bugs.

### Implemented in v4.98.2 (compared to earlier versions)

- Last Public releases and Hotfixes are identified:
  - 20.9 Public release build 102090 (September 23, 2026)
  - 21 R3 Hotfix 2 build 100192 (September 9, 2026)
  - 21.2 Public release, build 100579 (September 7, 2026)
  - 20.8 Hotfix 4 build 102083 (August 20, 2026)
- The base frequency of recent AMD Ryzen Threadripper processors are now identified.
- Last Security Attentions about macOS are updated (also during a parsing of the report):
  - update to 26.7.1 or later // Tahoe
  - update to 15.8.1 or later // Sequoia
  - update to 27.0 or later // Safari
  - (27.0.1 is not a macOS security update, so no current security Attention about Golden Gate)
- When parsing reports created under macOS, unidentified recent MacX,Y (without the " _" description) are post identified if now identified.
- New mac models identified:
  - Mac18,5: MacMini (2026, M6)
  - Mac17,16: MacMini (2026, M5 Pro)
  - Mac17,15: MacStudio (2026, M5 Ultra)
  - Mac17,14: MacStudio (2026, M5 Max)
  - Mac17,13: MacBook Air (2026, M5, 13.6')
- The SVG now includes (at the lower right) a clickable circle showing the Attention display level.
- The two components for the version 19 LTS are also updated with the same features.

Many thanks again to Cédric Gareau, for his continuous support and assistance.
Thomas Schlumberger

---

## Version 4.98.1

Major changes (and fixes) in this version 4.98.1 compared to previous versions:

**The component has been renamed "4D_Info_Report" instead of "4D_Info_Report_v4".**

Explanations about this change of name of the component:

- When downloaded via the dependencies manager, it is already named "4D_Info_Report"; the component installed manually in one of the "Components" folder could previously be installed twice, because its original name was different from the one installed via the Dependencies manager.
- It must be avoided to add the version of a component to its name.
- If in the future, a version 5 of the component is available, the name will remain the same.

- If a "4D_Info_Report_v4" component is detected, an Attention is raised:
  `Attention : the old '4D_Info_Report_v4' component is detected, remove it!`
- The component is compatible with a launch with the "--dataless" parameter.
- For this reason, the default location of the "Folder_reports" is now inside the `Folder(fk logs folder; *)` (the previous default location next to the data file is tested, and if it is still there, the folder is moved to the new location).
- The component under Windows no more uses VBScript, it uses PowerShell instead.
- Last Hotfixes are identified:
  - 21 R3 Hotfix 1 build 100180 (August 17, 2026)
  - 21.1 Hotfix 2 build 100562 (August 19, 2026)
- Last Security Attentions about macOS are updated:
  - update to 26.6.2 or later // Tahoe
  - update to 15.7.9 or later // Sequoia
  - update to 14.8.9 or later // Sonoma
- This version also identifies all recent mac available currently in 2026 (up to September 2nd, 2026). For example: `Mac17,8 _MacBook Pro (2026, M5 Pro, 16.2')`. Size of screen more precise now.

---

## Version 4.98.1 (2)

Four new shared methods:

### aa4D_M_Win_Manufact_Model_Get

See [aa4D_M_Win_Manufact_Model_Get](aa4D_M_Win_Manufact_Model_Get.md).

This preemptive new method returns under Windows an object with the manufacturer and the model of the computer:

```json
{"manufacturer": "HP", "model": "HP ZBook Firefly 14 inch G8 Mobile Workstation PC"}
```

### aa4D_M_Get_Build_more_info

See [aa4D_M_Get_Build_more_info](aa4D_M_Get_Build_more_info.md).

This preemptive new method returns the identified Public release or Hotfix:

- Without parameter (for the current build of 4D):
  "21 R3 Hotfix 1 (August 17, 2026)" or an empty line (if a Nightly build)
- With the two optional parameters (`$buildNum=100203`, and `$MainVers_txt="21 R3"`):
  "21 R3 Public release (April 21, 2026)"

### aa4D_M_Folder_Reports_Path_Set

See [aa4D_M_Folder_Reports_Path_Set](aa4D_M_Folder_Reports_Path_Set.md).

> **Note:** This method replaces the previously named method: [aa4D_M_Folder_Rep_SetPath_local](aa4D_M_Folder_Rep_SetPath_local.md)

This new shared method sets the full pathname of the 'Folder_Reports', where new reports will be created on the Server, and parsed via the dialogs of the component.

`aa4D_M_Folder_Reports_Path_Set ({Report_Name_p}; {Report_Content_p})`

| Parameter | var type | Description |
|---|---|---|
| Report_Name_p | Pointer | Pointer to a text containing the platformPath of the folder |
| Vb_OK | Boolean | The result and memorized path is a valid folder path. |

#### Description

The aa4D_M_Folder_Reports_Path_Set must be executed before creating new reports, and defines a specific location for the folder of reports where new reports will be recorded by the Server. This shared method executes the required code on the Server, so it can be executed in remote mode too.

- If the pointed text is "Default", the Folder will get the default new path: `… Folder(fk logs folder; *)+"Folder_reports"`
- If the passed path already exists as the current path for this folder, nothing changes.
- If the passed path does not exist, the folder will be created and remembered as the new one.

### aa4D_M_Folder_Rep_Path_Pre_Obj (invisible, preemptive)

> **Note:** If you have previously used aa4D_M_Folder_Reports_Path_Set, the current path of the Folder used is not returned, only the default path is returned.

`aa4D_M_Folder_Rep_Path_Pre_Obj ({->Object with the default path of "Folder_reports"})`

| Result | var type | Description |
|---|---|---|
| Vb_OK | Object | The path of the folder "Folder_reports" (on the Server) |

#### Description

The aa4D_M_Folder_Rep_Path_Pre_Obj can be called at any time, as this path does not change.

---

## Version 4.97.6

- Under macOS, following the latest Apple public releases, update of these attentions:
  - Attention : Security risk : (earlier Tahoe) update to macOS 26.6 or later
  - Attention : Security risk : (earlier Sequoia) update to macOS 15.7.8 or later
  - Attention : Security risk : (earlier Sonoma) update to macOS 14.8.8 or later
  - Attention : Security risk : update to Safari 26.6 or later

  When parsing reports with such kind of Security attention(s), they are updated with these last recommended updates.
- The shared method: aa4D_M_Schedule_Reports_Info was not preemptive: this is now done.
- The stop of the stored procedure creating reports is much quicker now (few seconds), via:
  - `EXECUTE METHOD("aa4D_NP_Schedule_Reports_Server";0)`
  - Click of the button "Stop" in the Manage display dialog
- A new shortcut added to modify the level of Attention display (Pink polygon): Ctrl/Cmd a, easier to remember for Attention display level (previous shortcut (Ctrl/Cmd f) still active).
- Parsing a report from a version older than v4.90, the RAM description is completed with the missing GB info.
- More results retrieved when parsing the version and build of older plugins.
- The two components for 19 LTS have also been updated.

---

## Version 4.97.5

- Via File/Show version and build, or the corresponding shared method: much more kinds of file or folder can be identified, even old built applications or versions of 4D.
- Identification of these new public release/Hotfixes:
  - 21 R3 Public release identified: build 100164 (July 7, 2026)
  - 21.1 Hotfix 1 identified: build 100522 (June 26, 2026)
  - 21 R2 Hotfix 2 identified: build 100219 (June 18, 2026)
  - 20.8 Hotfix 3 identified: build 102063 (June 5, 2026)
- Under macOS, following latest Apple public releases, update of these attentions:
  - Attention : Security risk : (earlier Tahoe) update to macOS 26.5.2 or later
  - Attention : Security risk : update to Safari 26.5.2 or later
- Components for 19 LTS and 18 LTS also updated with same features/fixes (v4.97.5).

---

## Version 4.97.2

- Identification of these new public release/Hotfixes:
  - 21 R2 Hotfix 1 identified: build 100216 (May 21, 2026)
  - 21.1 LTS Public release identified: build 100468 (May 20, 2026)
- With a direct use of the component, when using File/Show version and build:
  - Under macOS, unless Shift down is pressed, you can now select first a folder or application package (with Alias resolved) (if you cancel the dialog, it will be proposed to select a file (the historical behavior)).
  - Much more kinds of files, when selected, are raising an incompatibility message.
  - Many selected .4DZ files are returning the corresponding version (based on their modified date), for most recent Public releases and Hotfixes, including all existing 21.1 LTS at this date.
  - Many more selected components (via their .4DZ file, Info.plist) or applications return the correct version.
- If 4D_Info_Report is loaded via the dependencies, the current version is listed in a new dependencies section of the components.

(This is mainly an updated version of the component, compared to v4.96.1, focused on fixes and interface improvements, and adapted to the latest versions of 4D, including 21 R3 and the following one when available.)

This version also identifies all recent mac available currently in 2026. For example: `Mac17,8 _MacBook Pro (2026, M5 Pro, 16.2')`. Size of screen more precise now.

---

## Version 4.97.1

- Identification of these new public release/Hotfixes:
  - 21 R2 Public release identified (build 100203, April 21, 2026)
  - 21.0 LTS Hotfix 2 identified (build 100422, March 18, 2026)
  - 21.0 LTS Hotfix 1 identified (build 100378, February 19, 2026)
  - 20.8 LTS Hotfix 2 identified (build 102009, February 6, 2026)
- The component dialogs have been adjusted, to adapt both to:
  - Fluent UI (under Windows 25H2, since 21 R2)
  - and Liquid Glass rendering (macOS Tahoe) since 21 R3.

### Fluent UI

If you have installed under Windows 25H2 the Windows library to activate Fluent UI on your PC ("Windows App SDK" clicked at the end of the 21 R2 Setup Wizard), the aspect of the dialogs is changed, also in the component.

Without Fluent UI activated under Windows, or with 4D versions before 21 R2:

![Compare dialog without Fluent UI (Windows, 4D before 21 R2)](images/08_changes/image14.png)

With Fluent UI activated under Windows, starting with 21 R2:

![Compare dialog with Fluent UI activated (Windows, 21 R2 or later)](images/08_changes/image15.png)

Attention (security under macOS) has been updated when not using the last current public version of each supported version of macOS.

The component dialogs have been adjusted, to adapt both to: **Fluent UI** (under Windows 25H2, since 21 R2), and **Liquid Glass** rendering (macOS Tahoe) since 21 R3.

### Retrieve of the Compare arrays

The interaction with 4D Server (on 4D Remote), or in Stand-Alone has been improved in this dialog:

![Retrieve of the Compare arrays dialog with its report selection radio buttons and export checkboxes](images/08_changes/image16.png)

**New in v4.97:** Clicking another radio button will update the corresponding value (calculated via the parsing of the reports on the Server: be aware of this).

Identification (and post identification) of these new public release/Hotfixes:

- 21 R2 Public release identified (build 100203, April 21, 2026)
- 21.0 LTS Hotfix 2 identified (build 100422, March 18, 2026)
- 21.0 LTS Hotfix 1 identified (build 100378, February 19, 2026)
- 20.8 LTS Hotfix 2 identified (build 102009, February 6, 2026)

### Project Dependencies

New logo.svg displayed in the Project Dependencies dialog:

![New logo.svg of the component in the Project Dependencies dialog](images/08_changes/image17.png)

(Many thanks to Saadia Aboutarouc, with the assistance of Vincent de Lachaux.)

Debug and testing of the version v4.97: thanks to Omar Hcine, and as always, special thanks to Cedric Gareau for the tests and last update of the GitHub section for the component.

---

## Version 4.96

### There are 4 new columns in the Compare dialog

![The 4 new columns of the Compare dialog: OS, Version 4D, RAM and More Info 4D](images/08_changes/image18.png)

(grouped here via the new possible movable rows setting of the List Box)

The '**OS**' column width is reduced by default, to only show the OS platform. When enlarged, the full description is visible. Like:

![Enlarged OS column showing the full Windows and macOS descriptions](images/08_changes/image19.png)

The '**Version 4D**' first indicates if the report was created in Stand-alone, Remote or on the Server, followed by the version and the build number.

If this version of 4D/4D Server is a Public release or a Hotfix, the '**More Info 4D**' new column provides this information.

The '**RAM**' column shows the (rounded GB value) size of the memory of the computer.

> **Note:** As described in the Graph section of this document (see [Explanations of the Pref Graph and SVG form](06_pref_graph_svg.md)), these 3 or 4 new values can be displayed in the SVG Graph, when there is no 'Attention' in the Attention section of the moved over report, if the Attention full display is set:

![SVG graph tooltip showing the Version 4D, More info, RAM and OS values of the hovered report](images/08_changes/image20.png)

Also, these new columns are included in the exported files from the Compare dialog.

### 4D_Info_Report_Dialogs.xml

This local preference file is completed: `4D_Info_Report_Dialogs.xml`

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no" ?>
<preferences>
<window_sizes>
<report_size>top="0" left="8" height="0" width="0"</report_size>
<dialog_compare_size>dialog_compare_top="56" dialog_compare_left="8" dialog_compare_height="0" dialog_compare_width="0"</dialog_compare_size>
<dialog_graph_size>dialog_graph_top="674" dialog_graph_left="8" dialog_graph_height="420" dialog_graph_width="1121" dialog_graph_mini="false"</dialog_graph_size>
<dialogs_margins>dialogs_margin_top="56" dialogs_margin_left="8"</dialogs_margins>
</window_sizes>
</preferences>
```

(to access this file, execute the shared method [aa4D_M_Show_Preferences](aa4D_M_Show_Preferences.md))

- 'dialogs margins' define the minimal top and left margins to be applied to any dialog of the component. The dialogs_margin_top cannot be lower than 56, to handle possible bar.
- The Compare and Graph dialogs position and size are also set in this file, and match the latest used position and size, to be applied for the next usage of the component.

### Two new shared methods allow to interact with these settings

#### aa4D_M_Dialogs_Margins_Set *(invisible)*

See [aa4D_M_Dialogs_Margins_Set](aa4D_M_Dialogs_Margins_Set.md).

`aa4D_M_Dialogs_Margins_Set (topMargin {leftMargin})`

| Parameter | var type | Description |
|---|---|---|
| topMargin | Longint | Number of pixels for the top margin of the MDI/Screen |
| leftMargin | Longint (optional) | Number of pixels for the left margin of the MDI/Screen |

##### Description

The aa4D_M_Dialogs_Margins_Set command (to be executed at first usage of the component) sets the minimal margins of all the component dialogs (Report, Compare, Graph, Export) displayed in the MDI or current screen. Left margin is an optional parameter. The set values are stored in the `4D_Info_Report_Dialogs.xml` file.

> **Note:** a minimum of 56 is forced for the top margin of these dialogs.

#### aa4D_M_Dialogs_Margins_Get *(invisible)*

See [aa4D_M_Dialogs_Margins_Get](aa4D_M_Dialogs_Margins_Get.md).

`aa4D_M_Dialogs_Margins_Get ->Object`

| Parameter | var type | Description |
|---|---|---|
| None | Object | No error was detected for this operation: $0=True. |

##### Description

The aa4D_M_Dialogs_Margins_Get function returns an object with this kind of content:

```json
{"Dialogs_Top_Margin": 56, "Dialogs_Left_Margin": 8}
```

Currently, an ALERT displays the content of this object when executed.

### Export in xml format completed (xml standard, xml for Excel)

The 4 new columns are now included, not only in the Blob format export, but also in the xml formatted file. Only the column with the Attention content is excluded in the export in xml formatted file. There is also the path of the original folder of the reports included in the file (and the version of the component for later compatibility changes).

With additional information, an exported xml file can also be imported in the Compare dialog, and processed: if the original folder of report location is valid, you can access via double-click to the reports. Also true if the exported file is moved later inside a copy of this folder report.

These xml exported files selected in a folder can be directly dropped in the Compare dialog for import:

![Exported xml files dragged from a Windows folder and dropped onto the Compare dialog](images/08_changes/image21.png)

> **Note:** in the Export dialog, if an export was already processed, the name of the previous export folder is reminded, to avoid setting again the location of the next export folder:

![Export format dialog reminding the name of the previous export folder](images/08_changes/image22.png)

Reminder: an xml Export for Excel can be directly opened in Microsoft Excel.

### Updated compatibility

Compatibility of the component for 20 LTS, 20 R10 with 20 R9, 4D 21 LTS and the next feature releases.

Also, a new build of this version of the component (v4.96.1) is available for 19 LTS and 18 LTS (same new features, compatibility, preferences as for 20 LTS or later).

Identification (and post identification) of these new public release/Hotfixes:

- 21.0 LTS Public release identified (build 100301, January 13, 2026)
- 20 R10 Hotfix 2 identified (build 100310, December 16, 2025)
- 20 R10 Hotfix 1 identified (build 100282, November 7, 2025)
- 20.8 Hotfix 1 identified (102009, December 12, 2025)
- 20.8 Public release identified (build 101985, November 6, 2025)

More AMD processors are now correctly returning the base performance processor speed.

Under macOS, following latest Apple public releases, update of these attentions:

- Attention : Security risk : (earlier Tahoe) macOS 26.2 or later
- Attention : Security risk : (earlier Sequoia) macOS 15.7.3 or later
- Attention : Security risk : (earlier Sonoma) macOS 14.8.3 or later
  (macOS 13 Ventura no more supported by Apple since mid September 2025)

The display of an exported SVG file including the Attention section is now compatible with Firefox.

Reminder, the component dialogs are fully compatible with the "Dark mode" of macOS.

Also, via the Preferences Graphics / Graph background, selecting Dark mode or Black mode: a Dark mode kind of SVG graph will be displayed, also under Windows:

![Graph background menu (White, Light grey, Medium grey, Dark mode, Black mode) and a Dark mode SVG graph](images/08_changes/image23.png)

---

## Version 4.90

### 4DIR_Preferences.json file (two new selectors, with default value false)

- « .anonymizePublicIP_Name »

  When this selector is set to true:

  - If the IP of the computer is public, instead of the real IPv4, you get:
    `IP Address:                    (anonymized Public IP)`
  - Instead of the Current system user name, you get:
    `Computer user:                 (anonymized Current user)`

- « .speedParsingLargeFolder »

  If you set this Key to True, when parsing folder of reports, no checking and fix of the parsed report will apply: this will really speed-up the parsing of a large folder of reports.

  Same speed effect will apply if you keep the Shift button down after selecting the folder to parse.

  > **Note:** when a report is opened (also via a double-click in the Compare or the Graph dialog), the corrections applied to the report are always saved in the file (with same date and time).

### New shortcuts in the File menu (when run in Stand-Alone) and others

- (See the deployed File menu in [Discover the Component run in stand-Alone](05_standalone.md))
- In the compare dialog: a new shortcut for the Graph button: (letter G).
- In the graph dialog:
  - A new square icon with a question mark (?)

    ![](images/08_changes/image1.png)

    (Ctrl/Cmd ? to activate it, to display the list of available shortcuts)
- 20 R9 Hotfix 1 identified.
- New shortcuts in the Graph dialog:
  - Cmd/Ctrl b: (lowercase B) increase darkness of the graph background
  - Cmd/Ctrl B: (Uppercase B) decrease darkness of the graph background

### Already in v4.89.25

Improved Backup information handling

If a "/Settings/backup.4DSettings" is next to the Data file, it is now tested first and parsed.

Compatibility* the macOS 26 (Tahoe)

Compatibility* the 20 R10 (and 4D 21 when available)

Handling of missing activated wmic (like with a fresh install of Windows 11)
(* at this current date)

---

## Version 4.80

### with v4.89.7

In complement to the existing shortcut in the Graph dialog:

- «Command/Ctrl g»: Switch the kind of display of the left scale of the graph

New shortcuts added

- «Command/Ctrl d»: Switch between the "Report" view and the "Day" view.
- «Command/Ctrl f»: Switch the level of display of the Attention thick pink polygon.
- «Command/Ctrl r»: Switch between the "Normal" and the "Mini" vertical size of the dialog.
- «Command/Ctrl t»: Put the focus in the Graph Title text area.
- «Command/Ctrl p»: Switch between the normal and light thickness of the polygons drawing.
- «Command/Ctrl y»: Switch between the value displayed as the 8th polygon
- «Command/Ctrl l»: (lowercase L) Switch normal and big label for the vertical scales
- «Command/Ctrl b»: Added in v4.90, to change the background darkness
- «Command/Ctrl ?»: Display in a separate dialog the list of these shortcuts.

### with v4.89

- Completed macOS model identifiers: (reports, Array_profiler.json)

All new mac models of 2025 until end of July are identified with a completed model name: for example, "Mac16,11" is completed as "Mac16,11 _Mac mini (2024, M4 Pro)"

Starting with v4.82, the updates of the components are available via GitHub:

<https://github.com/4d/4D_Info_Report>

The old historic link reserved to Partners also redirects to GitHub:

<https://taow.4d.com/Tool-4D-Info-Report/PS.1938271.en.html>

Improved handling of the limitation of reports

When a limitation of the number of reports is set via the shared method [aa4D_NP_Reports_Max_Set_Limit](aa4D_NP_Reports_Max_Set_Limit.md). New: any new limit will be handled after each new report created.

A new pre-emptive Worker handles the limitation of the reports (delete oldest reports): "4DIReport_W_Limit_MaxReports".

This Worker can now delete as much as 500 oldest reports (after the creation of a second report).

---

## Version 4.7x

### More options for the Graph display:

Via the button "Prefs Graph…" of the Compare dialog:

- Added background color for the SVG Graph (also available on Windows)

![](images/08_changes/image2.png)

Note: you can also alternate them in the Graph dialog by clicking the rectangle between the "ID:" and "DATE-TIME REPORT". By default, a click will use the following darker background. Use Shift Key for reverse.

![](images/08_changes/image3.png)

- Added Setting for the display of the "Attention" polygon by default. 'Light' setting is most convenient
- Added checkbox "Gradient Color" to apply a vertical gradient (ignored in Dark or Black mode).

![](images/08_changes/image4.png)

---

## Version 4.60

### aa4D_M_StoredProc_frequency_Set (preemptive, invisible)

See [aa4D_M_StoredProc_frequency_Set](aa4D_M_StoredProc_frequency_Set.md).

`aa4D_M_StoredProc_frequency_Set ({Frequency})`

| Parameter | var type | Description |
|---|---|---|
| Frequency | Real | If >0, new frequency to be applied to the stored procedure. |

#### Description

The aa4D_M_StoredProc_frequency_Set command sets the delay, in minute(s), between the creation of two reports by the Stored procedure (on the Server).

### aa4D_M_StoredProc_frequency_Get (preemptive, invisible)

See [aa4D_M_StoredProc_frequency_Get](aa4D_M_StoredProc_frequency_Get.md).

`aa4D_M_StoredProc_frequency_Get`

| Result | var type | Description |
|---|---|---|
| DelayBetween | Real | Defined in minute(s) the delay between two reports |

#### Description

The aa4D_M_StoredProc_frequency_Get returns the current value of the delay between the creation of reports in the Stored procedure:

- If the real value returned = 0 : the Stored procedure is not running (on the Server)
- If the real value returned > 0 : the Stored procedure is running (on the Server), with the value as minute(s). This value might be different than an integer value: 0.25 (or 0,25) equal 15 seconds

(Can replace the older v4.20 shared method "aa4D_M_Schedule_Reports_Info" that was not preemptive.)

### Completed macOS model identifiers: (reports, Array_profiler) (since v4.53)

If model is only identified as "MacX,Y", the family model will be added after " _"
for all mac models handled, the year of the model, the processor, and screen size* complete the description (*If applicable).

For example:

```text
"MacPro 7,1" will be identified as "Mac Pro 7,1 _ (2019, Xeon)
"Macmini 9,1" will be identified as "Mac mini 9,1 _ (2020, M1)
"Mac 14,15" will be identified as "Mac 14,15 _MacBook Air (2023, M2, 15')
"Mac 14,14" will be identified as "Mac 14.14 _Mac Studio (2023, M2 Max)"
"Mac 14,12" will be identified as "Mac 14.12 _Mac mini (2023, M2 Pro)"
"Mac 14,6" will be identified as "Mac 14.6 _MacBook Pro (2023, M2 Max, 16')"
```

The Year of the model and the model info can be useful to identify for example what (older) mac models are not compatible with Sonoma, like this one: iMac18,3 _ (2017, i7, 27')

(not all mac computers are identified, but many Mac Pro, Desktop and Laptop are).

---

## Version 4.50

### INTERFACE (New in 4.50):

#### 1/ Zoom buttons (and changed font under Windows: Consolas for proportional font)

- In the dialog displayed after creating a report, there are now two buttons ("-" and "+") to decrease/increase the font size of the report area (see [Discover the Component run in stand-Alone](05_standalone.md))
- These buttons are also visible when you open an existing report (double-click inside the List box of the compare dialog or the Graph area)

![](images/08_changes/image5.png)

#### 2/ Attention button ("Att.")

- If there is at least one Attention detected in the report, a button "Att." is also enabled (top right)
- If you click on this button, a new window will display the content of the Attention section:

![](images/08_changes/image6.png)

(notice that in this example, the zoom factor has been changed in the frontmost dialog).

#### 3/ Doubled buttons (to allow a click without Right-click):

- In the "Compare" dialogs (when there is more than one report listed):

![](images/08_changes/image7.png)

- There is a new button at the right of the "Graph…" button: " + "
- When clicking on it, there is a New process displaying a Graph dialog, even if there is already one linked to the Compare dialog process.

- In the "Graph" dialogs:
- There are two new buttons "SVG" after existing buttons:

![](images/08_changes/image8.png)

- The first one ("SVG" next to the "Save" button) will include in the saved .svg file the interacted display of the Graph:

![](images/08_changes/image9.png)

The second one ("SVG" next to the "Update" button) will alternate the display of the right polygons.

These two buttons behave as if you use the Shift Key while clicking, as before.

They are more convenient when using a Touch screen, or when just using a mouse.

You can alternate the white or grey background of the graph:

Click the (empty or filled) rectangle next to the ID rectangle to alternate the background

![](images/08_changes/image10.png)

---

## Version 4.50

### 4DIR_Preferences.json file (New in 4.50):

This new file is in the "Resources" folder of the component, and can be removed (not suggested) and is also used by 4D Server when creating new reports.

It has these default values:

```text
{
Use_LF_for_end_of_line: true
Dont_add_a_BOM: true
Default_FolderReportsName: «Folder_reports»
Default_Report_FontSize: 12
}
```

Use_LF_for_end_of_line and Dont_add_a_BOM: true is set by default

You can change them if you need it (false instead of true to get back to the original reports text, that include a BOM and end lines with CR/LF), but keeping the default true value will save one Byte per line (and 3 Bytes in header of the files):

This reduction of the size of the Reports is significant with many lines.

If the file "4DIR_Preferences.json" is removed (or the Key removed/renamed), the new reports will keep their historical format: BOM (UTF-8) and CR/LF at the end of each line.

Default_FolderReportsName: «Folder_reports»

You can set your own default folder name, that will be used if the default name "Folder_reports" is not found next to the Data file (or if the default path name of the folder is not set via the shared method: [aa4D_M_Folder_Rep_SetPath_local](aa4D_M_Folder_Rep_SetPath_local.md))

Default_Report_FontSize: 12

This is the default font size that will be applied at the opening of the component (with Host database or not). It is applied to the area of the report when you create and display a report, or when you open a report.

You can decrease the default font size down to size 10, and up to size 18.

As this default size is applied to all users of the component, you can overwrite this preference, by setting your own preferred size in the same key in your local file: "4DIR_General_Prefs.json".

(Method [aa4D_M_Show_Preferences](aa4D_M_Show_Preferences.md) to access this local file.)

For example, if you use the component in Stand-alone to analyse a folder of reports, and you are using a large screen, you can set this value size to 16 in your "4DIR_General_Prefs.json".

All new Windows displaying a report will use this default size.

As explained above (*1/ Zoom buttons* of the Version 4.50 interface), you can increase/decrease the default size for the session, via the "-" and "+" Buttons, or when the focus is inside the report area.

The last current size will be applied for all new windows displaying a report until you quit 4D.

### Array_profiler.json file (completed in v4.47 and v4.50):

(reminder, this file is replacing the historical text file Array_profiler.txt since v4.40)

```text
{
Manufacturer: "ASUS"
Model_Identifier: "PRIME X299-A"
Memory: "65536"
System_version: "Windows 11 Pro (26100.3194) 24H2"
Number_of_Processors: "1"
Processor_Name: "Intel Core i7-7820X"
CPU_Speed: "3.60 GHz",
Total_Number_Of_Cores: "8"
Total_number_of_CPU_threads: "16"
System_Web_browser: "Microsoft Edge 133.0 (133.0.3065.82)"
Internal_build_4D: "20 R7 (100359)"
More_info_on_4D_release: "20 R7 Hotfix 1  (February 14, 2025)"
Application_type: "4D Server" // <=== NEW in v4.47
Date_modified: "2025-02-24" // <=== NEW in v4.47
TLSEnabled: false
useLegacyNetworkLayer: false
volumeShadowCopyStatus: "Available"
headless: false,
Launched_As_Service: false
Other_4DServer_Run_as_Service: "Total: 15"
Product_version: "20250221_20R7 (100359)" // <=== Now a separate and renamed property.
File_Description: "(My_Server_Application)", // <=== NEW in v4.47
Copyright: "(My_Copyright)" // <=== NEW in v4.47
"Host_compiled_mode": true,
"Application_pid": 18168,
"Project_mode": true,
"4DIR_Component_version": "4.89.7 20 (2025-02-25)",
This_file_creation_date: «2025-02-15», // <=== NEW in v4.50
Computer_started_since: «8 days, 7 hours, 25 minutes» // <=== NEW in v4.50
Application_started_since: «0 day, 0 hour, 0 minute» // <=== NEW in v4.50
«ProcessesInfoList»: [  // <=== NEW in v4.50 (v18/v19, use a variant for $1) // see note below
    {
        «name»: «SentinelAgent.exe»,
        «pid»: 12728
    }
]
}
```

- If a file «ProcessesToListServer.txt» is in the "Resources" folder of the component, and contains "[SentinelAgent]": when creating the first report, this method will search all processes with a name beginning with "SentinelAgent" in this example.

To prevent any execution of the method (as it might consume few seconds to execute), just let in this file the default content: "[STOP]".

This collection will also be returned when calling the shared method: aa4D_M_RunningProcesses2Search, with or without argument.

See documentation of this new shared method aa4D_M_RunningProcesses2Search below.

---

## Version 4.50

### New shared method: aa4D_M_RunningProcesses2Search

See [aa4D_M_RunningProcesses2Search](aa4D_M_RunningProcesses2Search.md).

`aa4D_M_RunningProcesses2Search`

| Parameter | var type | Description |
|---|---|---|
| A text string | Text | "msEdge" |
| *Or* a collection | A string of collection | "["Sentinel", "Activity monitor"]" |
| *Or* a pointer | Pointer to Array text | Mytext2Search{1}, Mytext2Search{12}, etc |

| Result | Type | Description |
|---|---|---|
| Content result | A string of collection | Answer with a collection of paired values: (name, pid) |

#### Description

The aa4D_M_RunningProcesses2Search searches every process running on the computer whose name begins with each name listed as parameter:

If there is a file inside the Resources folder of the component named «ProcessesToListServer.txt», you don't need to pass a parameter to search: the list will be inside the document, formatted as a collection.

If this file contains "[STOP]", you prevent the use of this shared method.

See the example above (Array_profiler.json file).

---

## Version 4.40

\* available for 4D 18, 4D 19 (->19R5) and another one for v19R6 (and later):

- Array_profiler.txt has been replaced by Array_profiler.json (easier to parse by code)
  (in label names, " " are replaced by "_" to be able to address directly the content.)
- There is a new information section (above the Attention section):

```text
----- Get database measure (average per minute since previous report) -----

Cache ReadBytes:     10 230 KB
Cache MissBytes:        127 KB
Disk ReadBytes:       9 327 KB
Disk WriteBytes:       3615 KB
```

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./07_format_content.md) | [Summary](./01_introduction.md) | [Next](./09_deployment.md)
<!-- NAV_BUTTONS_END -->
