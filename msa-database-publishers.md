# Publishers

The **Publishers Database** is the central place for managing publisher information in *Meeting Schedule Assistant*. From here you can add and edit publishers, manage assignment availability, configure field service groups, record notes, and import or export publisher information.

![Publishers Database window](<lib/MAP\_DLG\_PublisherDB.png>)

*Figure 48. The Publishers Database window*

## How to Access

You can open the **Publishers Database** by either:

* Selecting **Database \> Publishers**.
* Clicking the **Publishers** button on the toolbar.

## Importing and Exporting

### Import Publisher Data

Meeting Schedule Assistant can import publisher information from several supported applications. Select one of the available importers below for detailed instructions.

#### Available importers:

* [From Deckhand](<msa-import-publishers-deckhand>)
* [From Hourglass](<msa-import-publishers-hourglass>)
* [From KHS](<msa-import-publishers-khs>)
* [From NWS Desktop](<msa-import-publishers-nws>)
* [From PTS](<msa-import-publishers-pts>)

#### Import from CLM Explorer

The **Import from CLM Explorer** command opens the **Importing Students from CLM Explorer** window, allowing you to populate the publisher database automatically from **CLM Explorer**.

See also: [Importing Data from CLM Explorer](<msa-publishers-db-import-clm>).

### Export Publishers

The **Export Publishers** command lets you export a list of publisher names to a simple XML file for use with other applications or for reference.

![Export Publishers command](<lib/MNU\_Item\_ExportPublishers.png>)

*Figure 49. Selecting Export Publishers from the Database menu.*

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

# Managing the Publisher Database

The following sections describe each area of the **Publishers Database** window.

## Publisher List

The **Publisher List** displays every publisher currently stored in the database.

![Publishers panel](<lib/DLG\_PublisherDB\_List.png>)

*Figure 50. The Publishers panel*

From this panel you can:

* Select a publisher to edit their information.
* Add a new publisher.
* Delete the selected publisher.
* View the publisher's assignment history.

The **Lookup** button displays congregation assignment history by default. Use its drop-down arrow to switch between **Congregation** and **Foreign-Language Group** assignment history.

### Filtering the List

Several filters are available to help you locate publishers quickly.

#### Display Filter

Choose one of the following:

* **Everyone** — Displays every publisher.
* **Congregation** — Displays only congregation publishers.
* **Foreign-Language Group** — Displays only foreign-language group publishers.

#### Group Filter

Use the **Group** filter to display:

* All field service groups.
* Unassigned publishers.
* A specific field service group.

#### Additional Filters

Additional filter options can be combined to further narrow the list.

Click **Clear Filter** to remove all active filters.

#### Name Filter

Use the name filter to locate publishers quickly. Searches are case-insensitive and match text anywhere within a publisher's name.

> [!NOTE]
> The publisher list is temporarily disabled while you are editing a publisher.


## Publisher Details

![Publisher Details panel](<lib/DLG\_PublisherDB\_Details.png>)

*Figure 51. The Publisher Details panel.*

Use this section to enter and maintain a publisher's information.

### Personal Information

Enter the publisher's **name**, then choose the appropriate values from the available lists.

**Gender**

* Brother
* Sister

**Serving As**

* Unbaptised Publisher
* Publisher
* Regular Pioneer
* Other

**Appointed As**

* Not Appointed
* Ministerial Servant
* Elder

### Congregation Assignment

Specify whether the publisher belongs to the **Congregation**, the **Foreign-Language Group**, or both.

Use the **Notes** field to record any additional information about the publisher.

### Field Service Groups

![Field Service Group section](<lib/DLG\_PublisherDB\_Groups.png>)

*Figure 52. The Field Service Group section.*

Click **Manage** to open the **Field Service Group Manager**, where you can create groups, edit existing groups, and assign publishers.

You can also indicate whether the publisher serves as:

* Group Overseer
* Group Assistant

Only appointed brothers can be assigned as **Group Overseer**.

See also: [Field Service Group Manager](<msa-group-manager>)

## Publisher Assignments

![Publisher Assignments section](<lib/DLG\_PublisherDB\_Assign.png>)

*Figure 53. The Publisher Assignments section.*

The **Assignments** list displays all standard and custom assignments available in *Meeting Schedule Assistant*.

Use **Exclusion Defaults** to specify assignments that the publisher would not normally receive. For example, a brother serving as **Watchtower Conductor** might normally be excluded from assignments such as **Reader** or **Microphones**.

Student assignments include both **Student** and **Assistant** roles for **Bible Reading**, **Discussion**, and **Talk**. Default assignment exclusions are applied only when creating new schedules and only for the currently active **Schedule Type**.

See also: [Schedule Types](<msa-options-settings#SCHEDULE\_TYPES>)

## Custom Assignments

Custom assignments allow you to create congregation-specific assignments that are not included in the standard assignment list. Once created, they become available alongside the built-in assignments when configuring publisher availability.

Use **General Settings** to specify which custom assignments are included in each schedule.

See also: [General](<msa-options-settings>)

## Publisher Availability

Publisher availability controls when a publisher can be scheduled for assignments.

Specify whether the publisher is available for:

* Midweek meetings
* Weekend meetings

### Dates Not Available

The list displays the next **twelve months** of meeting dates.

![Availability section](<lib/DLG\_PublisherDB\_Dates.png>)

*Figure 54. The Availability section.*

Clear the check box beside any date when the publisher will be unavailable. Those dates are excluded from both manual and automatic scheduling.

To update a range of consecutive dates, click **Date Range**.

Dates are displayed using your configured custom date format, if one has been specified in **Options**.

### How Availability Is Determined

When creating schedules, Meeting Schedule Assistant checks publisher availability in the following order:

1. Dates Not Available
1. Meeting Availability
1. Assignment Exclusion Defaults

A publisher must satisfy all three conditions before being considered available for an assignment.

## Notes

Use the **Notes** field to store additional information about the publisher.

Publisher notes can also be used when [filtering](<mwb-editor-selecting-students#FILTER\_PUBLISHER\_NOTES>) the list of available students in the **Meeting Editor**.

## Supporting Tools

### View Menu — Report Viewer

You can open the **Report Viewer** from the **View** menu on this window. The Report Viewer lets you generate, preview, print, and export reports.

**See also:** [Report Viewer](<msa-tools-report-viewer>)

## Navigation

* Parent topic: [Database Menu](<msa-database-menu>)
* Previous topic: [Congregations](<msa-database-congregations>)
* Next topic: [Field Ministry Manager](<msa-field-ministry-manager>)