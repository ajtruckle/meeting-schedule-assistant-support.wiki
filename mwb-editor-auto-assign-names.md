# Select Starting Names

The **Select Starting Names** window is displayed during the auto assign operation when this setting is switched on the [Auto Assign Settings](<mwb-editor-auto-assign-settings#SELECT\_STARTING\_NAMES>) window.

![Select starting names - checkbox](<lib/DLG\_MWBEditor\_AutoAssign\_StartingNames.png>)

***

![Auto Assign - Select Starting Names window](<lib/MAP\_DLG\_MWBEditor\_AutoAssign\_StartingNames.png>)

![Note Icon](<lib/IMG\_Note.png>)Learn more about the **Select Starting Names** window by looking through the rest of this help topic. Or, as an alternative, click on the item you are interested in on the screenshot above.

# Overview

This window is only displayed during the **Auto Assign** operation when the [Select Starting Names](<mwb-editor-auto-assign-names>) option is switched on in the settings. It is split into two panels.

There are two reasons for using this feature:

1. It enables you to continue populating the schedule *relative* to the last schedule.
1. It can assist in *avoid conflicts* of assignment.

![Note Icon](<lib/IMG\_Note.png>)The tool will automatically select a *random name* from the drop-down list when this option is *switched off*.

## Left Panel

| **Assignment** | All *assignments* that have the [Auto Assign](<mwb-editor-auto-assign-settings#AUTO\_ASSIGN>) option switched on in the settings will be displayed in this list. ![Note Icon](<lib/IMG\_Note.png>)They are listed in [order of priority](<mwb-editor-auto-assign-settings#PRIORITY>). |
| --- | --- |
| **Starting Name** | Use the drop-down list to *select* the starting name for that assignment on the schedule. ![Note Icon](<lib/IMG\_Note.png>)You can also use the [right-panel](<mwb-editor-auto-assign-names#NAME>) to select the name to use. |


## Right Panel

| **Date** | This displays the last date that each publisher had the specified assignment. The [Weeks to include](<mwb-editor-auto-assign-settings#WEEKS\_TO\_INCLUDE>) mode on the settings window determines what the cut-off date is: *All weeks* — The cut off date is the first meeting on the schedule (that **is not** a [Referenced Schedule](<mwb-editor-file-menu#REFERENCED\_SCHEDULES>) week). *All weeks and Referenced Schedule weeks* — The cut-off date is the first week on the schedule. *Select week* — The cut off date is the selected week. |
| --- | --- |
| **Name** | This displays the name of the publisher who had the specified assignment on that date. ![Note Icon](<lib/IMG\_Note.png>)Selecting this name in the history list will automatically set them as the [Starting Name](<mwb-editor-auto-assign-names#STARTING\_NAME>) for the specified assignment. |
| **Lookup** | Click the **Lookup** button to display all available history the publisher has for the specified assignment. This includes: All previous dates. All future dates (within the Meeting Editor). All future dates (held in the database, beyond the schedule date range). ![Note Icon](<lib/IMG\_Note.png>)Learn more about the **Lookup** window [here](<mwb-editor-weekend-meeting#LOOKUP>). |


