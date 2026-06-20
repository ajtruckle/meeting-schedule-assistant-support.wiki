# General

![Settings window showing the General tab with options for report mode, excluded custom assignments, user counts, date format, and schedule types. The left panel displays tabs for General, Email, Monthly Workbook Data, Automatic Backup, and Check for Update.](<lib/IMG\_Settings\_Window.png>)

Figure 1: The Settings window showing the General tab.

## **Accessing the General Settings**

You can open the **General** settings page in two ways:

* **Options → Settings**
* **Toolbar → Settings**

The Settings window will open with the **General** tab selected by default.

## Using the General Settings

Use this page to control how Meeting Schedule Assistant displays information, calculates schedule dates, and handles assignment columns in the Assignments Editor. All settings on this page are saved with each schedule.

💡 *Remember to press* **OK** *to save your changes. They’ll remain in effect until you modify your application settings again.*

## Report Mode

Select how Meeting Schedule Assistant creates your reports.

* **Meeting** — Each row in the report represents a single meeting.
* **Weekly** — Each row in the report represents one week.

The default mode is **Meeting**.

## First day of week

Choose which day your week begins on. The default is **Monday**.

The list of days comes from the application’s interface language you’ve selected. This ensures dates are calculated and displayed correctly on the schedules you create.

## Date Format

**Control how dates are displayed on your reports.**

* **Use Custom Date** — Turn this on to specify a custom date format.
* **Sample** — Displays a live preview of the current format.
* **User Defined** — Lets you enter your own format when custom formatting is enabled.

For more information on available formatting codes, see the [Custom Date Formats](<msa-options-settings-dateformat>) help topic.

## Report Columns

Use these options to control which assignment columns appear in the **Assignments Editor** and how they behave on your schedules.

If your congregation does not use the **Platform** or **Platform Mike** assignments, you can disable them using the checkboxes provided. These options are enabled by default.

All custom assignments you’ve added through the [Custom Assignments Manager](<msa-options-custom-assign>)&nbsp; are also listed here. Each assignment has its own column on the schedules, and you can choose where that column should be excluded using the **Exclude from** dropdown:

* **None** — the assignment is included normally
* **All Meetings** — the assignment does not appear in the Assignments Editor
* **Midweek Meeting** — the assignment column is blank for midweek rows
* **Weekend Meeting** — the assignment column is blank for weekend rows

These settings help you tailor the Assignments Editor and your schedules to match the duties used in your congregation.

## Number of users / assignments

Use these dropdown lists to choose how many **Microphone**, **Sound**, **Attendant**, and **Cleaning** assignments your congregation needs. Each assignment type appears as its own column in the Assignments Editor and on the created schedules.

### **Available ranges**

| **Assignment Type** | **Allowed Range** |
| --- | --- |
| Sound Users | &#48;–4 |
| Microphone Users | &#48;–6 |
| Attendants | &#48;–4 |
| Cleaning Assignments | &#48;–2 |


## Show Notes

Enable this option if you want the **Notes row** to appear by default on every new schedule you create. The Notes row is the final merged row across all columns on the schedule.

## Offline Help Documentation

By default, Meeting Schedule Assistant uses [online help documentation](<https://www.publictalksoftware.co.uk/help-msa/> "target=\"\_blank\"") to keep the setup file size small.

This means you’ll need an internet connection to access the help system.

Enable this option if you prefer to have the help available **offline**.

When selected, the application downloads and installs the help file (in **CHM format**) from the website so it can be viewed without an internet connection.

💡 Did you know? The help documentation is also available as a [GitHub Wiki](<https://github.com/ajtruckle/meeting-schedule-assistant-support/wiki> "target=\"\_blank\""), and a PDF version can be provided on request.

## Display Tooltips

Tooltips provide brief context help when you hover over controls in the application. They are enabled by default, but you can turn them off using this option if you prefer not to see them.

## Schedule Types

Schedule Types store their own copy of the program’s settings. They let you quickly customise how Meeting Schedule Assistant behaves for different assignment workflows. Each type is included when you perform a [Backup](<msa-backup>) or [Restore](<msa-restore>) of your settings.

![Schedule Types](<lib/DLG\_Options\_ScheduleTypes.png>)

Figure 2: Example of the Schedule Types panel in Meeting Schedule Assistant.

| **Control** | **Description** |
| --- | --- |
| **Load** | Select a schedule type from the dropdown list (the default is always listed first) and click **Load**. The selected type becomes active, and all changes you make will apply to it. |
| **Save As** | Enter a description for the new schedule type before saving. Saving makes it active, and all subsequent changes are associated with it. Duplicate descriptions are not allowed. |
| **Delete** | Removes the currently selected schedule type. You cannot delete the default type. A confirmation prompt appears because this action cannot be undone. |


## Set File Associations

Meeting Schedule Assistant is available in both **32‑bit** and **64‑bit** editions.

The software uses two file types:

| **File Type** | **Description** |
| --- | --- |
| **MWB** | Meeting Workbook Schedule — used by the **Meeting Editor** |
| **SRR** | Assignments Rota — used by the **Assignments Editor** |


If you switch to a different edition of the program, click **Set File Associations** to update which version opens these files.

💡 *Remember to press* **OK** *to save your changes. They’ll remain in effect until you modify your application settings again.*

## Navigation

* Back to: [Settings](<msa-options-overview>)
* Next: [Email](<msa-options-email>)
