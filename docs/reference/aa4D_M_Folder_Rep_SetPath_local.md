# aa4D_M_Folder_Rep_SetPath_local (invisible)

## Overview

This page documents aa4D_M_Folder_Rep_SetPath_local in the 4D_Info_Report reference.

## Syntax

```4d
aa4D_M_Folder_Rep_SetPath_local (vp_FolderNewPath)
```

| Parameter | Type | Description |
|---|---|---|
| vp_FolderNewPath | Pointer | Point to the text variable containing the Full pathname of the new local Folder reports to be used. After modifying the local Folder reports location, $1-> will contain the new Full pathname |
| Result: Vb_OK | Boolean | If the path is a valid folder path: $0=True. |

## Description (updated in v4.98)

The **aa4D_M_Folder_Rep_SetPath_local** function lets you set a new location for your local folder (not under 4D Server).

This method must be called after each restart of the Host database to set once by code the local folder.

**Note:** Since v4.98.1, the new shared method [aa4D_M_Folder_Reports_Path_Set](aa4D_M_Folder_Reports_Path_Set.md) replaces this method to set the location of the ‘Folder_Reports’ (on the Server).

---

### Example Host method code to use this shared method:

```4d
// Method: aa4D_M_Host_Change_Folder
// (Thomas.Schlumberger, August 2026, compatible 19 LTS and later)

#DECLARE($pathLocalFolder : Text)
var $question; $Selected_Folder : Text
var $vb_FolderPath_OK : Boolean
var $oPathFolder : Object
If (Application type#4D Server)
	ARRAY TEXT($at_Components; 0)
	COMPONENT LIST($at_Components)
	If (Find in array($at_Components; "4D_Info_Report@")>0)
		EXECUTE METHOD("aa4D_M_Folder_Rep_GetPath_local"; $vb_FolderPath_OK; ->$pathLocalFolder)
		If ($vb_FolderPath_OK)
			$question:="Use your current local folder? : "+$pathLocalFolder
			CONFIRM($question; "Yes"; "No")
			If (OK=0)
				$vb_FolderPath_OK:=False
			End if
		End if
		If ($vb_FolderPath_OK=False)
			$Selected_Folder:=Select folder("Select a local folder"; $pathLocalFolder; Allow alias files+Package open)
			If (OK=1)
				$oPathFolder:=Folder($pathLocalFolder; fk platform path)
				$pathLocalFolder:=$Selected_Folder
				$vb_FolderPath_OK:=True
			End if
		End if
		If ($vb_FolderPath_OK=False)
			CONFIRM("Create a folder 'Local_Folder_reports' on the Desktop?")
			If (OK=1)
				$oPathFolder:=Folder(fk desktop folder; *)
				$pathLocalFolder:=$oPathFolder.platformPath+"Local_Folder_reports"
			End if
		End if
	End if
	If ((OK=1) | ($vb_FolderPath_OK))
		EXECUTE METHOD("aa4D_M_Folder_Rep_SetPath_local"; $vb_FolderPath_OK; ->$pathLocalFolder)
	End if
End if
```

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./aa4D_M_Get_Build_4D_Text_Call.md) | [Summary](./01_introduction.md) | [Next](./aa4D_M_Folder_Rep_GetPath_local.md)
<!-- NAV_BUTTONS_END -->
