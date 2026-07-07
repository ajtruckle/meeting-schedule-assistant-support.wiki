# Assignments Editor

The **Assignments Editor** is the main workspace for creating and managing assignment schedules. Whether you create a new schedule or open an existing one, this is where you enter assignments, review availability, preview the finished schedule, and prepare it for printing or exporting.

When you open an existing schedule, all previously saved assignments are displayed automatically. The active schedule name appears in the upper-left corner of the window, and any changes you make remain in the editor until you save or discard them.

💡 **Tip:** As you navigate through the schedule, the **Not Available** list updates automatically, to show brothers who cannot be assigned to the currently selected meeting. This helps you avoid conflicts while assigning duties.

![Assignments Editor](<lib/MAP\_SRREditor.png>)

*Figure 182. The Assignments Editor window.*

## How to Access

You can open the **Assignments Editor** in any of the following ways:

* Select **File → Create Assignments Schedule** to create a new schedule.
* Select **File → Edit Assignments Schedule** to open an existing schedule.
* Use the **Assignment Schedules** panel on the main window:

  * Click **Create** to create a new schedule for the selected date range.
  * Click **Edit** to open an existing schedule or choose one from the recent schedules list.

## Getting Started

The **Assignments Editor** is divided into several areas, each designed for a specific task. Most of your work takes place on the **Editor** tab, where you create and modify assignments. When your schedule is complete, switch to the **Preview** tab to review the finished layout before printing or exporting.

💡 **Tip:** You don't need to complete a schedule in one session. Save your work at any time and reopen it later to continue editing.

## Menus

The Assignments Editor provides several menus that include options for creating and saving schedules, automatically assigning duties, editing schedules, changing the display, accessing supporting databases, and configuring editor behaviour.

ℹ️ **See also:** [Menus](<srr-editor-menus>) for an complete overview of each menu and links to detailed topics.

## Editor Tabs

The Assignments Editor features two tabs, each serving a distinct purpose:

| **Tab** | **Purpose** |
| --- | --- |
| **Editor** | Create schedules, add or modify meetings, and assign brothers. |
| **Preview** | Review the finished schedule using your current report settings before printing or exporting. |


💡 **Tip:** Switch to the **Preview** tab before printing or exporting to ensure the schedule appears as expected.

## Working with the Schedule

### Dates

The Assignments Editor automatically fills in meeting dates based on your chosen date range and program [options](<msa-options-settings#DATE\_FORMAT>).

You can change a date by **double‑clicking** it and adjusting the values using the arrows or by typing manually.

![Date cell in edit mode with up and down arrows for adjusting day, month, and year components](<lib/DLG\_SRREditor\_Dates.png>)

Dates follow your PC’s regional settings or your customised format.

### Filling Assignments

To fill an assignment manually, click the drop-down list to display available names and select one.

![Drop-down list displaying available publishers for assignment selection](<lib/DLG\_SRREditor\_Select.png>)

The list depends on:

1. Names stored in the [Publishers Database](<msa-database-publishers>).
1. The meeting day (only those available for that meeting appear).
1. Any exclusions applied to that meeting.

You can also **double-click** a cell to type directly, which is useful for adding a temporary name or clearing contents.\
Press **Enter** to confirm or **Escape** to cancel.

### Schedule Notes

You can include notes at the bottom of your schedule.

Manage them via the [context menu](<srr-editor-context-menu#NOTES>).

💡 **Tip:** Double-click the notes cell to edit existing text.

## Managing Availability

### Not Available

This list shows publishers who will be ignored when using **Auto Assign** or **Single Column** tools.\
It updates automatically as you select rows in the schedule.

Order of precedence:

1. Names that do not appear in any assignment cell drop-down list.
1. Names excluded by default.
1. Names with Midweek Meeting assignments.

### Midweek Meeting Assignments

![Midweek Meeting Assignments checklist](<lib/DLG\_SRREditor\_OCLM\_Assignments.png>)

Publishers with these assignments can be added to the **Not Available** list.

Toggle checkboxes as needed — settings are [schedule‑type](<msa-options-settings#SCHEDULE\_TYPES>) aware.

The list is disabled when the row is not classified as a Midweek or Weekly meeting.

Assignment data is retrieved from the [Assignment History](<mwb-editor-section6>) database.

### Weekend Meeting Assignments

![Weekend Meeting Assignments checklist](<lib/DLG\_SRREditor\_Weekend\_Assignments.png>)

Similar to midweek assignments, toggle checkboxes to mark brothers unavailable for weekend meetings.

The list is disabled when the row is not a Weekend or Weekly meeting.

Assignment data is also retrieved from the [Assignment History](<mwb-editor-section6>) database.

## Producing Reports

![Highlight Brother panel with options for printing individual assignment reports](<lib/DLG\_SRREditor\_Highlight.png>)

The Highlight Brother panel lets you highlight assignments for one or more brothers when previewing, printing, or exporting schedules.

### Highlight Options

| **Option** | **Description** |
| --- | --- |
| **None** | Removes all highlighting. Highlighted cells appear in cyan. |
| **All (Separate Pages)** | Prints or exports a report for each brother with assignments highlighted. |
| **Selected (Separate Pages)** | Same as above, but only for selected brothers. Use the **Select Brothers** button to choose who to include. |


### Selecting Brothers

When **Selected (Separate Pages)** is chosen, click **Select Brothers** to choose which brothers to include in the report.

This allows you to create individual reports without generating pages for every brother in the schedule.

### Refreshing the List

If a schedule contains manually entered names or names not found in the Publishers Database, click the **Refresh** button to update the list of available brothers.

The Refresh button scans the active schedule and adds any assigned names to the selection list.

💡 **Tip:** Use **Refresh** after adding a new name manually so it becomes available for selection.

ℹ️ **Note:** The refreshed list is temporary and is rebuilt when the Assignments Editor is opened again.

### Notice Board

Available only in advanced modes.

Enable this option to create an additional version of the schedule without highlighting, suitable for displaying on a notice board.

## Status Bar

The status bar shows information about the selected row and provides shortcuts to common features.

### Date

Displays the date for the selected row, using your PC’s regional settings or custom format.

### Zoom

Lets you enlarge or reduce the view of the schedule.

Available only in [Preview mode](<srr-editor-preview-tab>).

### Calendar to Use

Hover over this pane to see which calendars you are [synchronising](<msa-options-calendars>) with.

![Status bar tooltip showing list of calendars being synchronised](<lib/DLG\_SRREditor\_StatusBar\_CalendarsToUse.png>)

### Reminder

Shows which meeting the selected date belongs to.

![Status bar showing the meeting type for the selected date](<lib/DLG\_SRREditor\_Reminder.png>)

## Other Features

### Hotkeys

The Assignments Editor supports the following keyboard shortcut:

| **Hotkey** | **Action** |
| --- | --- |
| **ALT + SHIFT + W** | Opens the working data folder in File Explorer and selects the active schedule template file. |


### Exit

Click **Exit** to close the Assignments Editor and return to the main window.

If there are unsaved changes, you’ll be prompted to save before closing.

## Related Topics

* [Assignment Schedules](<msa-assignment-schedules>)

## Navigation

* Parent topic: [Editors](<msa-editors>)
* Next topic: [Meeting Editor](<mwb-editor>)