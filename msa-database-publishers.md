# Publishers

The **Publishers Database** is the central place for managing publisher information in *Meeting Schedule Assistant*. From here you can add and edit publishers, manage assignment availability, configure field service groups, record notes, and import or export publisher information.

![Publishers Database](<lib/MAP\_DLG\_PublisherDB.png>)

*Figure 47. The Publishers Database window*

## How to Access

You can open the **Publishers Database** by either:

* Selecting **Database \> Publishers**.
* Clicking the **Publishers** button on the toolbar.

## Export Publishers

The **Export Publishers** command lets you export a list of publisher names to a simple XML file for use with other applications or for reference.

![ Menu bar showing the “Database” menu open with the “Export Publishers” option highlighted.](<lib/MNU\_Item\_ExportPublishers.png>)

*Figure 48. Selecting Export Publishers from the Database menu.*

For example:

```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
  <Names xmlns="http://www.publictalksoftware.co.uk/msa">
  <Name>Publisher 1</Name>
  <Name>Publisher 2</Name>
  <Name>Publisher 3</Name>
  <Name>Publisher 4</Name>
</Names>
```

## Import

You can import publisher information from several supported applications. Select one of the available importers below for detailed instructions.

#### Available importers:

* [From Deckhand](<msa-import-publishers-deckhand>)
* [From Hourglass](<msa-import-publishers-hourglass>)
* [From KHS](<msa-import-publishers-khs>)
* [From NWS Desktop](<msa-import-publishers-nws>)
* [From PTS](<msa-import-publishers-pts>)

## Import from CLM Explorer

The **Import from CLM Explorer** command opens the **Importing Students from CLM Explorer** window, allowing you to populate the publisher database automatically from **CLM Explorer**.

**See also:** [Importing Students from CLM Explorer](<msa-publishers-db-import-clm>).

![Import menu open showing options to import assignment history from CLM Explorer, Deckhand, Hourglass, KHS, NWS Desktop, and PTS.](<lib/DLG\_Import\_From\_CLM\_Explorer\_Menu.png>)

*Figure 49. Importing publisher data from CLM Explorer.*

## Report Viewer

You can open the **Report Viewer** from the **View** menu on this window. The Report Viewer lets you generate, preview, print, and export reports.

**See also:** [Report Viewer](<msa-tools-report-viewer>)

# Managing the Publisher Database

The following sections describe each area of the **Publishers Database** window in more detail.

## Publisher List

The **Publisher List** displays every publisher currently stored in the database.

![Publishers panel showing display and group filters, a scrollable list of publisher names, and buttons to add, delete, or look up records.](<lib/DLG\_PublisherDB\_List.png>)

*Figure 50. The Publishers panel*

From this panel you can:

* Select a publisher to edit their information.
* Click **Add** to create a new publisher.
* Click **Delete** to remove the selected publisher.
* Click **Lookup** to view the publisher's assignment history.

The **Lookup** button displays congregation assignment history by default. Clicking the drop-down arrow lets you choose whether to display assignment history for the **Congregation** or the **Foreign-Language Group**.

### Display Filter

Use the **Display Filter** to control which publishers appear in the list.

Choose one of the following:

* **Everyone** — Displays every publisher in the database.
* **Congregation** — Displays only publishers assigned to the congregation.
* **Foreign-Language Group** — Displays only publishers assigned to the foreign-language group.

### Filter by Group

Use the **Group** filter to limit the list to publishers assigned to a particular field service group.

Available options include:

* **(Blank)** — Displays publishers from all field service groups.
* **Unassigned** — Displays publishers who are not assigned to a field service group.
* **Individual groups** — Displays publishers assigned to the selected group.

### Extra Publisher Filters

Additional filters allow you to refine the publisher list even further.

Select any combination of filter options to update the displayed list.

**Tip:** Click **Clear Filter** at any time to remove all currently applied filters.

### Filter by Name

Use the text filter to quickly locate publishers by name.

The search is **case-insensitive** and matches text anywhere within the publisher's name.

**Note:** The publisher list and its controls are temporarily disabled while you are editing a publisher.

## Publisher Details

Use this section to enter and maintain a publisher's personal information.

![Publisher Details](<lib/DLG\_PublisherDB\_Details.png>)

Specify the publisher's **name**, then select the appropriate values from the available drop-down lists:

| **Setting** | **Available Values** |
| --- | --- |
| **Gender** | Brother Sister |
| **Serving As** | Unbaptised Publisher Publisher Regular Pioneer Other |
| **Appointed As** | Not Appointed Ministerial Servant Elder |


### Assigned To

Specify whether the publisher belongs to the **Congregation**, the **Foreign-Language Group**, or both.

If your congregation supports a foreign-language group, ensure that each publisher is assigned correctly.

Use the **Notes** field to record any additional information.

### Field Service Group

Click **Manage** to open the [Field Service Group Manager](<msa-group-manager>), where you can create groups, edit existing groups, and assign publishers.

![Field service group](<lib/DLG\_PublisherDB\_Groups.png>)

You can also identify whether the publisher serves as:

* Group Overseer
* Group Assistant

**Note:** Only appointed brothers can be assigned as **Group Overseer**.

## Publisher Assignments

![Image](<lib/DLG\_PublisherDB\_Assign.png>)

The **Assignments** list shows every assignment available in *Meeting Schedule Assistant*, including any custom assignments you have created.

Use **Exclusion Defaults** to specify assignments that the publisher would not normally receive. For example, a brother serving as the **Watchtower Conductor** might normally be excluded from assignments such as **Reader** or **Microphones**.

**Note:**\
Student assignments include both **Student** and **Assistant** roles for **Bible Reading**, **Discussion**, and **Talk**. Default assignment exclusions are applied only when creating new schedules and only for the currently active **Schedule Type**.

## Custom Assignments

Custom assignments allow you to create congregation-specific assignments that are not included in the standard assignment list.

You can add, edit, or remove custom assignments as needed. Once created, they become available alongside the built-in assignments when configuring publisher availability.

**Note:** Use the [Options](<msa-options-settings>) dialog to specify which custom assignments are included in each schedule.

## Publisher Availability

Publisher availability determines when a publisher can be scheduled. These settings apply across all assignments and help ensure that unavailable publishers are not selected when schedules are created.

Use these options to specify whether a publisher is available for:

* Midweek meetings
* Weekend meetings

### Dates Not Available

This list displays the next **twelve months** of meeting dates.

![Image](<lib/DLG\_PublisherDB\_Dates.png>)

Clear the check box beside any date when the publisher will be unavailable. Those dates will be excluded from both manual and automatic scheduling for every assignment.

If you need to update several consecutive dates, click **Date Range** to specify a start and end date.

**Note:** Dates are displayed using your configured custom date format, if one has been specified in **Options**.

### Order of Precedence

When creating schedules, *Meeting Schedule Assistant* determines publisher availability in the following order:

1. **Dates Not Available**
1. **Meeting Availability** (Midweek and Weekend)
1. **Assignment Exclusion Defaults**

A publisher must satisfy all three conditions before they are considered available for an assignment.

## Notes

The **Notes** field can be used to store any additional information about the publisher.

**Tip:** Publisher notes can also be used when [filtering](<mwb-editor-selecting-students#FILTER\_PUBLISHER\_NOTES>) the list of available students in the **Meeting Editor**.

## Navigation

* Back to: [Database Menu](<msa-database-menu>)
* Previous: [Congregations](<msa-database-congregations>)
* Next: [Field Ministry Manager](<msa-field-ministry-manager>)