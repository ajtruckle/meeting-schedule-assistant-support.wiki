# Assignments Editor

The **Assignments Editor** is where you create, edit, and manage your meeting schedules. It opens automatically when you choose **Create Report** or **Open Report** from the main application **File** menu.\
If you open a saved report, the grid displays all previously made assignments, and the file name appears in the top‑left corner of the window. You can maximise the window for a larger viewing area — this preference is saved automatically.

As you select rows in the schedule, the **Not Available** list updates to show which brothers cannot be assigned.\
There are several ways to populate the schedule, and this topic explains each method in detail.

![Assignments Editor](<lib/MAP\_SRREditor.png>)

*Figure 182. The Assignments Editor window.*

## How to Access

You can open the **Assignments Editor** by either:

* Selecting **File → Create Assignments Schedule** to start a new assignment schedule.
* Selecting **File → Edit Assignments Schedule** to load an existing schedule.
* Using the **Assignment Schedules** panel on the main window:

  * Click **Create** to launch the editor with a new schedule for your chosen date range.
  * Click **Edit** to open an existing schedule or choose one from the recent schedules list.

# Using the Assignments Editor

## Menus

The editor includes several menus, each with its own set of tools:

* [File Menu ](<srr-editor-file-menu>)\
This help topic provides details about the Assignments Editor File menu.

- [Auto Assign Menu ](<srr-editor-auto-assign-menu>)\
This help topic provides details about the Assignments Editor Auto Assign menu.

* [Database Menu ](<srr-editor-database-menu>)\
This help topic provides details about the Assignments Editor Database menu.

- [Edit Menu ](<srr-editor-edit-menu>)\
This help topic provides details about the Assignments Editor Edit menu.

* [View Menu ](<srr-editor-view-menu>)\
This help topic provides details about the Assignments Editor View menu.

- [Options Menu ](<srr-editor-options-menu>)\
This help topic provides details about the Assignments Editor Options menu.

* [Help Menu ](<srr-editor-help-menu>)\
This help topic provides details about the Assignments Editor Help menu.

- [Context Menu ](<srr-editor-context-menu>)\
This help topic provides details about the Assignments Editor Context menu.

## Editor Tabs

Two tabs are available:

* **Editor** — add or remove meetings and fill in assignments.
* **Preview** — view the schedule using your current report settings.

## Date

The editor automatically fills in meeting dates based on your chosen date range and program [options](<msa-options-settings#DATE\_FORMAT>).

You can change a date by **double‑clicking** it and adjusting the values using the arrows or by typing manually.

![Image](<lib/DLG\_SRREditor\_Dates.png>)

Dates follow your PC’s regional settings or your customised format.

## Schedule Notes

You can include notes at the bottom of your schedule.

Manage them via the [context menu](<srr-editor-context-menu#NOTES>).

Tip: double‑click the notes cell to edit existing text.

## Fill Manually

To fill an assignment manually, click the dropdown list to display available names and select one.

![Drop list of names](<lib/DLG\_SRREditor\_Select.png>)

The list depends on:

1. Names stored in the [Publishers Database](<msa-database-publishers>).
1. The meeting day (only those available for that meeting appear).
1. Any exclusions applied to that meeting.

You can also **double‑click** a cell to type directly, useful for adding a temporary name or clearing contents.

Press **Enter** to confirm or **Escape** to cancel.

## Select a Brother

Use this dropdown to highlight all assignments for a specific brother.

This helps when printing or exporting reports that focus on one individual.

## Highlight Brother

![Highlight Brother](<lib/DLG\_SRREditor\_Highlight.png>)

If a schedule contains names not found in your database or manually entered names, click the **Refresh** symbol to update the dropdown list.

This scans the active schedule and adds all assigned names.

Use with caution — the operation cannot be undone, but the list resets when the editor restarts.

Highlighting options:

| **Option** | **Description** |
| --- | --- |
| **None** | Removes all highlighting. Highlighted cells appear in cyan. |
| **All (Separate Pages)** | Prints or exports a report for each brother with assignments highlighted. |
| **Selected (Separate Pages)** | Same as above, but only for selected brothers. Use the **Select Brothers** button to choose who to include. |


When printing or exporting, only brothers with assignments are included.

## Notice Board

Enabled only in advanced modes.

Select this option to include a version of the schedule without highlighting for display on the notice board.

## Exit

Click **Exit** to close the Assignments Editor and return to the main window.

If unsaved changes exist, you’ll be prompted to save before closing.

## Not Available

This list shows publishers who will be ignored when using **Auto Assign** or **Single Column** tools.\
It updates automatically as you select rows in the schedule.

Order of precedence:

1. Names not found in any cell dropdown list.
1. Names excluded by default.
1. Names with Midweek Meeting assignments.

## Midweek Meeting Assignments

![Midweek Meeting Assignments checklist](<lib/DLG\_SRREditor\_OCLM\_Assignments.png>)

Publishers with these assignments can be added to the **Not Available** list.

Toggle checkboxes as needed — settings are [schedule‑type](<msa-options-settings#SCHEDULE\_TYPES>) aware.

The list is disabled when the row is not classified as a Midweek or Weekly meeting.

Assignment data comes from the [Assignment History](<mwb-editor-section6>) database.

## Weekend Meeting Assignments

![Weekend Meeting Assignments checklist](<lib/DLG\_SRREditor\_Weekend\_Assignments.png>)

Similar to midweek assignments, toggle checkboxes to mark brothers unavailable for weekend meetings.

The list is disabled when the row is not a Weekend or Weekly meeting.

Assignment data also comes from the [Assignment History](<mwb-editor-section6>) database.

## Status Bar

The status bar shows information about the selected row and provides shortcuts to common features.

## Date

Displays the date for the selected row, using your PC’s regional settings or custom format.

## Zoom

Lets you enlarge or reduce the view of the schedule.\
Available only in [Preview mode](<srr-editor-preview-tab>).

## Calendar to Use

Hover over this pane to see which calendars you are [synchronising](<msa-options-calendars>) with.

![Image](<lib/DLG\_SRREditor\_StatusBar\_CalendarsToUse.png>)

## Reminder

Shows which meeting the selected date belongs to.

![Reminder](<lib/DLG\_SRREditor\_Reminder.png>)

## Hotkeys

| **Hotkey** | **Action** |
| --- | --- |
| **ALT + SHIFT + W** | Opens the working data folder in File Explorer and selects the active schedule template file. |


## Navigation

* Parent topic: [Editors](<msa-editors>)
* Next topic: [Meeting Editor](<mwb-editor>)