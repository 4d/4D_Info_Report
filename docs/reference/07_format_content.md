# The Format and content of the generated reports

## Overview

This page documents The Format and content of the generated reports in the 4D_Info_Report reference.

## 1/ All generated files have a structured name:

For example, if a report is created on November 18, 2026: “Report_2026_11_18__08_15_45.txt”

All reports name begins with “Report_”, followed by a Time stamp formatted this way:

“YYYY_MM_DD__HH_MM_SS” (Y=year, M=Month, D=day, H=hour, M=minute, S=second)

If a report is created during End of Daylight Saving Time, and detected as older than a previous daily report, it will have a “-2” added to its name: Report_2022_10_25__02_19_55-2.txt

To later process a report via the component, don’t change the name of the document.

## 2/ Each document is generated with a UTF-8 format, with all lines ending with CR+LF, or LF

They are Cross platform (macOS and Windows).

There was 3 byte BOM at the beginning of the document: No more the case in v4.50 (default settings)

## 3/ The content of the report is structured, allowing the component to find searched items.

Also, Reports created with French releases of 4D can have French labels, with parsing compatibility.

---

## A/ The Header: (general description of the computer):

### Overview

This section provides a snapshot of the computer system where the report was generated.

```text
Information report version 4.98.5 21R4 (2026-12-18*) V_English
// *(Date of the version of the component)

Date:    2026-12-18 14:36:09 // (Date format depends of the O.S. language setting)

Computer name:                        Mac mini som tillhör Administrator
Computer user:                        Administrator
Manufacturer:                         Apple
Computer Kind:                        Mac 14,12 _Mac mini (2023, M2 Pro)

Total RAM:                            32768 MB (32 GB)

Number of Processors:                 1
Processor Name:                       Apple M2 Pro
CPU Speed:                            3.49 GHz
Total number of Cores:                10
Total number of CPU threads:          10

Operating System:                     macOS 15.8.1 (24H32) Sequoia

System language:                      Swedish    (29) sv

IP Address:                           192.168.130.89

Latest System Web Browser:            Safari 27.0 (20625.1.29.18.28)
Current printer:                      _4D_PDF_PRINTER

Computer started since:               4 days, 1 hour, 37 minutes
Application started since:            0 day, 4 hours, 15 minutes.
```

### Key Information

- The date format in the report header depends on the operating system's language settings
- CPU and memory information helps identify potential performance bottlenecks

---

## B/ Description of the 4D Application: (version and build of 4D, version of the built application)

### Overview

This section contains detailed information about the 4D application, including version numbers, build information, release details, and compilation mode.

```text
=========== 4D Information ===========

Application type:                          4D Server (US)
Application version:                       21 R4 (F0012140)
Version build of 4D:                       21 R4 (100263)
Version build of Application:              202601220 (21R4 100203) // customized by developer.
More info on 4D release:                   21 R4 Hotfix 2 (December 9, 2026)

(“More info on 4D release” line is added if the build number is identified as a Hotfix or a Public release).

Mode:                                      Compiled

Application:
«C:\4D\__4D_21_R4_Product_Line\Bench_21_R4\Server_build\Bench_21_R4.exe»

PICTURE CODEC LIST: (21)
  .4pct .jpg .png .bmp .gif .tif .pdf .svg .jp2 .astc .ktk .heic .heics .ico .icns .psd .tga .exr .pbm .pvr .dds
```

### Notes

- **Build identifier** (F0012140): Internal 4D build reference for tracking
- **Compiled mode**: Application has been compiled (vs. interpreted)
- **Customized**: The version build of the application can be customized by the developer
- **Supported codecs**: 21 image formats are natively supported by this 4D version

---

## C/ Description of the Database (size, location, plugins, components, settings):

### Overview

This section provides comprehensive information about the 4D database structure, including file locations, sizes, plugins, components, backup settings, and system resources.

```text
========= 4D Database =========

Main UUID:    (Project) (Application)
Main UUID:    9F463893A87C478F9F3127EB3AA30DE0             (Data)


Structure File:
« C:\4D\__4D_21R4_Tests\Bench_21R4\Server_build\ Server Database\ Bench_21R2.4DZ »
      Size:       6 476 KB           Modif:    2026_04_23__08_54_49

Data File:
« D:\4D\__4D_21R4_Tests\Bench_21R4\Bench-test.4DD»
      Size:       14 589 248 KB            Modif:                2026_04_26__09_54_42


   <------ Plugins -------

 4D for OCI
 4D Internet Commands
 DynaPDF Plugin
 MyConnect Plugin
 ObjectTools
 SuperReport Pro
 XL Plugin

   ------- Plugins ------>


   <------- Plugins Bundle ------

    --- Database ---
 4D for OCI.bundle                    Version: 20 R5 (100282)
 4D InternetCommands.bundle           Version: 20 R10 (100310)
 DynaPDF Plugin.bundle                Version: 2.2.3
 hmCal.bundle                         Version: 21.0 (7170)
 MyConnect Plugin.bundle         CFBundleShortVersionString: 5.0.0
 ObjectTools.bundle              CFBundleShortVersionString: v5.1r2
 SRP.bundle                      CFBundleShortVersionString: SuperReport Pro 4.6.3
 XL Plugin.bundle                CFBundleShortVersionString: 3.0.0
 XL Plugin.bundle                Executable Key:             2.1.0

   ------- Plugins Bundle ------>

   <------ Components -------

 4D AIKit
 4D Labels
 4D NetKit
 4D Progress
 4D SVG
 4D ViewPro
 4D Widgets
 4D WritePro Interface
 4D_Info_Report

   ------- Components ------>


   <------- Components info ------

    --- Internal User Components ---
 4D Labels.4dbase                 4D version:           21 R2 (100203)

    --- Database ---
  4D_Info_Report.4dbase (alias)      4DIR version:      4.98.0 IS 21R3 (2026-09-02)


   -------   Components info ------>

<------ Backup infos -------

Backup.4DSettings location:
« D:\Bench_21R4\4D Server\Settings\backup.4DSettings»

Backup.XML Scheduler:
Daily, every 1 day

Log File:
(No Log File found.)

Last Backup:
«E:\_Backup_Files\ Bench_21R2 [0001].4BK»
Size:    14 589 248 KB     Modif: 2026_09_01__21_01_02

Last Backup Infos:
( Last Backup date & time (in Backup.XML) : 2026_04_05__21_01_02 )

( GET BACKUP INFORMATION;2 : Err.: 0 : No detected error.)
( GET BACKUP INFORMATION;0 : 2026_09_01__21_01_02 )

Next Backup:
( GET BACKUP INFORMATION;4 : 2026_09_02__21_00_00 )

Preferences Backup Advanced:

<BackupFailure>
TryBackupAtTheNextScheduledDate: False
TryToBackupAfter: 0000_00_00__00_01_00.000
AbortIfBackupFail: False
RetryCountBeforeAbort: 5

(Automatic Restore)
Restore last backup if database is damaged: False
Integrate last log if database is incomplete: True

AutomaticRestart: True

------- Backup infos ------>

----------------------------------------------------
Involved disk description:

 Disk       NbPart.    Type Status       Media Type                      Total Size      Description
        0        2       SCSI  OK          Fixed hard disk media             102 398 MB    RHEL DISK SCSI Disk Device
Involved volume description:

 Letter         Disk     NumPart.        Type                  Total Size        FileSystem
  C:             0          0            2 (Fixed)                35 837 MB         NTFS
  D:             0          1            2 (Fixed)                66 558 MB         NTFS

Involved volume        (free space):

Volume          C:\ (Operating System)                                  4 217 MB
Volume          D:\                                                    47 959 MB

              ----------------------------------------------------
Description of the memory modules:

  Locator                  Capacity      Speed          Type           Manufacturer
 Controller0-DIMMA1         16 GB       2133 MHz       DDR4           G Skill Intl
 Controller0-DIMMA2         32 GB       2133 MHz       DDR4           Micron Technology
 Controller1-DIMMB1         16 GB       2133 MHz       DDR4           G Skill Intl
 Controller1-DIMMB2         32 GB       2133 MHz       DDR4           Micron Technology

            ===========================

             <------ Comment -------

(content of a pointed text variable ($3) if passed).

             ------- Comment ------>

Application PID:                                   7120

Maximum number of users (license):                 1001

User list size:                                    2
Group list size:                                   0

Web: The Web Server is started                     (Port: 80)
Count tasks:                                       970
Count user processes:                              967
Number of users:                                   483
Count of total http requests:                      200 // Since the start of the Web server
Count of new requests per minute:                  1,4 // average of new hits since prev. report

    ------ Database parameters ------

Database Cache:                             5 500 MB
Adaptative Cache:                           0
Cache fixed size:                           5 000 MB
Reserved Memory (other):                    128 MB
  ----
Percentage of memory:                       30 %
Minimum size:                               100 MB
Maximum size:                               10 000 MB
  ----
Flush buffers every:                        60 seconds   (1 minute)
Min size to free in cache:                  500 MB

Selector 28 (4D Server Log Recording):                         0
Selector 29 of WEB OPTION (Web log recording):                 1 = CLF (Common Log Format)
Selector 34 (Debug Log Recording):                             3
Selector 53 (stack size of preemptive thread):                 1024 KB
Selector 61 (Maximum Temporary Memory Size):                   500 MB
Selector 69 (Direct2D Status):                                 3
Selector 74 (Direct2D Get active status):                      3
Selector 79 (Diagnostic Log Recording):                        1
Selector 90 (Circular log limitation):                         1000
Selector 92 (Number of formulas in cache):                     0
Selector 95 (Cache flush periodicity):                        20 seconds
Selector 105 (Min TLS version):                               TLS 1.3

    ------ other info via GET MEMORY STATISTICS: ------

    Used cache Size :                         1 476 470 KB
    Free Memory :                            31 838 820 KB
    Used physical memory :                    1 804 908 KB
    Used virtual memory :                     2 821 048 KB
    Size of stacks :                            733 197 KB

Processing duration in the report: 120 Milliseconds


     ---- other info via Get application info ----

cpuUsage:                              0.03
networkInputThroughput:                500
networkOutputThroughput:               569
volumeShadowCopyStatus:                notAvailable
headless:                              False

newConnectionsAllowed:                 True // on Server only
TLSEnabled:                            False // on Remote or Server

  ----- Get database measure (average per minute since previous report) -----

Cache ReadBytes:         4 799 KB
Cache MissBytes:             3 KB
Disk ReadBytes:            280 KB
Disk WriteBytes:             0 KB
```

### Key Information

- **Database Identifiers**: UUIDs uniquely identify the database project and data
- **Structure File (4DZ)**: Contains the database schema and method definitions
- **Data File (4DD)**: Contains the actual data records (~14.5 GB in this example)
- **Plugins**: Installed plugins and the version of each plugin bundle
- **Components**: Loaded components (internal user components and database components) with their versions
- **Backup settings**: Define automatic backup scheduling and recovery options
- **Disk information**: Shows available disk space and partition layout
- **Memory modules**: Details about installed RAM and specifications
- **Runtime information**: Processes, users, Web server, database parameters, memory statistics and database measures

### Attention section

```text
             *********** Attention section ***********

Information : Operating System: Windows 11 Pro 26H2 (26340.10280)
Attention : (any Attention content, that will create an «Attention_Report.txt» file).
Attention : Backup activated without Logfile!
Information : Administration window opened on Server

(Raised information there cannot compensate for an in-depth analysis)
```

**Note:** It is important to read this **Attention section**, as it contains a summary of possible causes of problems, and also some reminders (Information).

Typical elements in the Attention section:

- Attention when a log is activated
- Attention or Information about the Operating system (mainly under macOS)
- Some low limits are reached (available space in a volume, memory, cache usage)
- Some settings are not the recommended ones.
- Some Hardware (real or emulated) numbers are low (RAM, CPU speed, number of CPU-threads).
- The current IP of the 4D Application has changed.
- Information if a Virtual machine is detected
- Information if the Legacy network layer is detected*

When this section Attention is populated in a report, a new «**Attention_Report.txt**» file is generated if previous Attention content has changed, with the content of this section, so it is quite easy to detect and read, when checking the content of the Folder_reports.

When this Attention section is updated, the new content is sent to the Host database if the Host method «aa4D_M_Host_Attention_Reported» exists in the Host database and shared with components.

```4d
  // Method: aa4D_Host_M_Attention_Reported (was aa4D_M_Host_Attention_Reported)
  //
  // IMPORTANT: This method must keep its original name and be shared with components,
  // to be used by 4D_Info_Report.
  // If a new Attention_report.txt is created in Folder_reports,
  // This Host method will receive the content of this file via a Blob.

#DECLARE ($blob : blob)->$result

C_TEXT($text)
If (Count parameters>=1)
	$text:=Convert to text($blob;"UTF-8")  // (to be compatible with non Unicode mode database)
	
	  // -- you can customize this part to handle or not the Attention received --
	If (Application type#4D Server)  // Don't show an Alert on the Server
		  // ALERT($text)  // To verify that you have received something
	End if
	
	  // ---- Add your own code to process the Attention content here ----
End if
```

*Just edit the file and change the value to true for the key askHostMethodCreation if you want to remember this request daily (if the Host database is run interpreted and the component is loaded).*

### Preferences folder

To access the folder “**4D_Info_Report_Prefs**”, use the new method “`aa4D_M_Show_Preferences`”.
(You can also execute it via the Run/Method…/aa4D_M_Show_Preferences)

This preferences folder is created and used in your Operating System user computer, and is used each time the component is called:

- Under Windows: “C:\Users\{PC user}\AppData\Roaming\4D\4D_Info_Report_Prefs\”
- Under macOS: “Macintosh HD:Users:{mac user}:Library:Application Support:4D:4D_Info_Report_Prefs”

In this folder (created if missing), there is a json file “4DIR_General_Prefs.json”, with this content:

```json
{"version":3,"date_year":2025,"date_month":11,"date_day":25,"askHostMethodCreation":false,"doNotSaveFixedReports":false,"doNotFixOS":false,"Default_Report_FontSize":12,"anonymizePublicIP_Name":false,"speedParsingLargeFolder":false}
```

Note: Under Windows, the version 4.98.0 remove the files related to VBScript in this folder, as they are now replaced by PowerShell scripts execution.

Note2: if you add in this local folder a file named “French_Interface.txt”, the reports created next time will have French labels.

---

## D/ Info on the Tables (num, name, nb records, fields, indexed fields, subtables, triggers):

### Overview

This section contains detailed information about all tables in the database, including record counts, field information, indexes, and trigger descriptions.

```text
========== TABLES ===========
(Triggers description: N = On saving New record, E = On saving Existing record,
D = On Deleting a record), L = On Loading a record (deprecated since v11 SQL).
Total number of records:			58 095 555
Number of tables:	167		Number of valid tables:	167
Total number of valid fields: 		1079
Total number of indexed fields: 	412
Num  Name                        Nb of Records Fields (Index) Trig
T.:    3  Cities  ---------------------      43 607     4  (   1 ) N---
T.:    2  Companies  ------------------      68 850     5  (   2 ) ----
T.:  110  Companies0005  --------------      40 000     5  (   0 ) NE--
T.:  247  Companies0006  --------------      70 000     5  (   0 ) ----
T.:  245  Companies0007  --------------      30 000     5  (   0 ) ----
T.:  243  Companies0008  --------------      40 000     5  (   0 ) --D-
T.:  241  Companies0009  --------------      60 000     5  (   0 ) ----
T.:  239  Companies0010  --------------      50 000     5  (   0 ) ----
T.:  237  Companies0011  --------------      80 000     5  (   0 ) ----
[…]
```

The table description is optional, you can avoid listing them, hide structure information (only showing the number of records), hide “Invisible” tables, etc.

See ContentMode Value in page 14 for the optional setting of the format of this list.

The total number of records will always be reported. (with option on Invisible tables).

### Key Information

- **Total records**: Cumulative count across all tables (over 58M records)
- **Tables**: 167 tables in database; all are valid
- **Indexes**: 412 indexed fields across the database
- **Triggers**: Codes indicate which save/delete events have triggers (N/E/D/L)

<!-- NAV_BUTTONS_START -->
## Navigation

[Previous](./06_pref_graph_svg.md) | [Summary](./01_introduction.md) | [Next](./08_changes.md)
<!-- NAV_BUTTONS_END -->
