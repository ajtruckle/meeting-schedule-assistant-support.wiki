# Publishers

The **Publishers Database** is available from the **Database** menu.

![Database menu - Publishers](<lib/MNU\_Item\_PublisherDB.png>)

***

![Publishers Database](<lib/MAP\_DLG\_PublisherDB.png>)

![Note Icon](<lib/IMG\_Note.png>)Learn more about **Publishers Database** by looking through the rest of this help topic. Or, as an alternative, click on the option you are interested in on the screenshot above.

## Overview

The **Publishers Database** is at the very heart of *Meeting Schedule Assistant*. It was introduced in version 17.0.9. Up until then, the personnel was managed from different locations within the application and in some instances, you had to duplicate names so that they would show in all the required drop lists. In addition, extra information (like notes, dates not available or default exclusions) were all stored in external data files.

All of these various aspects of the application have now been brought together so they can be managed in one place. The database itself is an XML data file and is held in the user application data folder.

![Note Icon](<lib/IMG\_Note.png>)It is beyond the scope of this help topic to describe the syntax of the XML file. Do not manually alter the database unless you know what you are doing. Making such modifications outside of the application is done entirely at your own risk of data loss.

***

## Importing Publishers

The **Import Publishers** menu item is only enabled if the [Public Talks](<https://www.publictalksoftware.co.uk/public-talks/> "target=\"\_blank\"") application is installed. This feature has been provided to assist you in populating the Publishers Database.

![Image](<lib/MNU\_Item\_PublishersImport.png>)

It reads the *Public Talks* *Database* and displays a list of all those who are not yet already in the *Publisher Database:*

![Import Publishers](<lib/DLG\_ImportPublishers.png>)

From this list you can then decide on who to import them by setting the check box against their name. In addition, you can set up some of the basic information, like:

* Their *gender*
* If they are a *publisher* or *serving* in some capacity
* Or their *availability*

![Notes Icon](<lib/IMG\_Note.png>)All other refinements (like assignments) would need to be made once they have been added to the publisher database.

## Exporting Publishers

The **Export Publishers** menu item allows you to export a list of all the publishers' names into a simple XML document.

![Image](<lib/MNU\_Item\_ExportPublishers.png>)

For example:

| \<?xml version="1.0" encoding="utf-8" standalone="yes"?\> &nbsp; \<**Names** xmlns="**http://www.publictalksoftware.co.uk/msa**"\> &nbsp; \<**Name**\>**Publisher 1**\</**Name**\> &nbsp; \<**Name**\>**Publisher 2**\</**Name**\> &nbsp; \<**Name**\>**Publisher 3**\</**Name**\> &nbsp; \<**Name**\>**Publisher 4**\</**Name**\> \</**Names**\> |
| --- |


## Import

Meeting Schedule Assistant supports several ways to import publisher information from external applications. The list below shows all publisher importers currently available in your installation.

#### Available importers:

* [From Deckhand](<msa-import-publishers-deckhand>)
* [From KHS](<msa-import-publishers-khs>)
* [From NWS Desktop](<msa-publishers-db-import-nws>)

## Import from CLM Explorer

Open the [Importing Students from CLM Explorer](<msa-publishers-db-import-clm>) window which allows you to automatically populate the database from the [CLM Explorer](<https://www.tmsware.com/> "target=\"\_blank\"") software. Click the link to learn more.

![Menu - Import from CLM Explorer](<lib/DLG\_Import\_From\_CLM\_Explorer\_Menu.png>)

## Report Viewer

The [Report Viewer](<msa-congdb-report-viewer>) is a powerful tool that allows you to select from a variety of reports for printing or saving as PDF. Here’s what you can do with it:

* **Select Reports**: When you open the Report Viewer, you’ll find a list of available reports. Choose the one that suits your needs — whether it’s congregation statistics, public talk summaries, or other relevant information.
* **Custom Templates**: In version 24.0.0, several custom templates were moved from the **Meeting Editor** to the **Report Viewer**. These templates provide flexibility in formatting and content. You can tailor them to your specific requirements.
* **Field Service Group Template**: Additionally, a brand-new template was added specifically for displaying Field Service Group information. This template ensures that group details are presented in a visually appealing report format.
* **Field Ministry Assignments Template**: Another new template allows you to display Field Ministry arrangements in a clear, visually appealing report format.

Feel free to explore the reports and templates available in the Report Viewer.

***

# Managing the Publisher Database

## Publisher List

This displays a list of all of the publishers held in your database. There are three actions that you can take:

| ![Publisher List](<lib/DLG\_PublisherDB\_List.png>) **Select** an existing publisher so that you can make any needed changes. Press the **Add** button to add a new publisher to the database. Press the **Delete** button to remove a publisher from the database. Press the [Lookup](<mwb-editor-selecting-students#LOOKUP>) button to display a list of all the student assignments the publisher has given. Click on the link to learn more about this feature. The **Lookup** button behaves like this: If you simply click the button it will display the students **congregation** history information. If you click the arrow you can choose to display the students history information for the **congregation** or the **foreign language group**. |
| --- |


### Display Filter

You can limit the names displayed in the list by using this filter.

![Display drop-list](<lib/DLG\_PublisherDB\_DisplayFilter.png>)

There are three choices available:

* **Everyone**\
This option displays all publishers held in the database.
* **Congregation**\
This option only displays the publishers who have been assigned to the Congregation.
* **Foreign-Language Group**\
This option only displays the publishers who have been assigned to the Foreign-Language Group.

### Filter by Group

Click the drop-down arrow on the right to display a drop-down **group**&nbsp; menu to fine tune which publishers are displayed.

![Filter by Group](<lib/DLG\_PublisherDB\_GroupFilter.png>)

You can filter by:

* The **empty** option at the top will **include** **everyone** in the publishers database.
* The **Unassigned** option at the bottom will include those who are **not assigned** to any field service group.
* All other options will only include publishers for the respective field service group.

### Extra Publisher Filters

Click the drop-down arrow on the right to display a drop-down **filter** menu to fine tune which publishers are displayed.

![Filter menu](<lib/DLG\_PublisherDB\_ExtraPublisherFilter.png>)

Select any combination of options that you want to filter by and the list of publishers will be updated.

![Notes Icon](<lib/IMG\_Note.png>)Did you know you can easily reset the current filter by clicking the **Clear Filter** button?

### Filter by Name

It is also possible to limit the displayed list of publishers by using this **text filter**.

![Puiblisher Filter](<lib/DLG\_PublisherDB\_PublisherFilter.png>)

All publishers that contain the text you have entered into the filter will be displayed. The text can appear **anywhere** in their names and the search is **case insensitive**.

![Note Icon](<lib/IMG\_Note.png>)Please note that the publisher list and buttons etc. are disabled if you are in the middle of editing an existing publisher.

## Publisher Details

![Publisher Details](<lib/DLG\_PublisherDB\_Details.png>)

Use the top part of the window to specify the publishers **name**. Then use the drop lists (these are self explanatory) to set their:

* **Gender**\
Brother / Sister
* **Serving As**\
Unbaptised Publisher / Publisher / Regular Pioneer / Other
* **Appointed As**\
Not Appointed / Ministerial Servant / Elder

### Assigned To

The publisher can be assigned to the **Congregation** and / or the **Foreign-Language Group**. The majority of Congregations do not sponsor a group. However, if you do, please remember to correctly assign each publisher.

Use the **Notes** area as you require.

### Field Service Group

Click on the **Manage** button to use the [Field Service Group Manager](<msa-group-manager>) to add, edit, or delete groups and manage the assignment of publishers to specific groups.

![Field service group](<lib/DLG\_PublisherDB\_Groups.png>)

You can also indicate if the publisher is the:

* Group Overseer
* Group Assistant

![Notes Icon](<lib/IMG\_Note.png>)Only **appointed** brothers can be set as the **Group Overseer**.

## Publisher Assignments

![Image](<lib/DLG\_PublisherDB\_Assign.png>)

The **left column** presents a list of all possible **assignments** that are available in *Meeting Schedule Assistant.* This includes all the mandatory assignments and any [custom assignments](<msa-options-custom-assign>) that you have added.

The **right column** is for setting up **exclusion defaults**. There may be instances where a brother can be available for some assignments and not others on the same meeting. As an example, the *Watchtower Conductor* would not be available as the *Reader* or for *Microphones* etc.

![Note Icon](<lib/IMG\_Note.png>)Note that there are both **Assistant** and **Student** assignments (**Bible Reading** / **Discussion** / **Talk**)\! Also, that default exclusions are only applied when creating new schedules. You need to also be aware that they are only applied to the [active](<msa-options-settings#SCHEDULE\_TYPES>) schedule type (for most users, this will be the default schedule type).

## Custom Assignments

| ![Custom Assignments](<lib/DLG\_PublisherDB\_CustomAssignments.png>)In the **Publisher** window, you can choose from a preset list of assignments and specify whether the publisher is available for all meetings or only for certain ones. The [Custom Assignments](<msa-options-custom-assign>) feature allows you to include tasks not included in the default list. This feature accommodates any unique tasks within your congregation or any new assignments that may arise in the future. By using the Custom Assignments window, you can incorporate/remove/edit these assignments as needed. |
| --- |


![Notes Icon](<lib/IMG\_Note.png>)Use the [Options](<msa-options-settings>) dialogue to specify which of these custom assignments you would like to include or exclude from each schedule.

## Publisher Availability

![Publisher Availability](<lib/DLG\_PublisherDB\_Availability.png>)Unlike default exclusions, the publishers' availability takes affect no matter what the active schedule type is. These options determine which meetings that the selected brother will be available for. This will be applied *across all assignments*. These settings determine if his name will be available for a given meeting when creating a schedule.

| ![Dates Not Available](<lib/DLG\_PublisherDB\_Dates.png>)This displays the next **twelve months** worth of dates. Using this list you can **uncheck** any dates when the currently selected publisher might not be available. Doing this will remove them from *all assignments* on the schedules you create that encompass the relevant dates. If appropriate, they will also be excluded from automatic assignments. As with the availability check options described above, this set of dates are applied *across all assignments*. Sometimes, you may need to adjust dates across several weeks. To help with this, use the **Date Range** button. It opens a window where you can select the start and end dates, specifying when the someone is available or unavailable. |
| --- |


![Note Icon](<lib/IMG\_Note.png>)Please note that the dates displayed in the list will use the [custom date format](<msa-options-settings#DATE\_FORMAT>) that is specified in the options dialogue (if set).

&nbsp;

| Publisher Availability - Order of Precedence As you can see, there are several ways that you can indicate when a publisher is available. Each of them has their uses. However, they all come together to provide a **composite overview** of the publishers' availability for a given assignment. Thus, the application follows a strict *order of precedence* to decide if a publisher can be used: It first checks the dates list to see if they are available for the meeting date (*Dates Not Available*) Next, it checks their basic availability for the meeting type (*Midweek Meeting* / *Weekend Meeting*) Finally, it looks at what their *exclusion defaults* are for the given assignment |
| --- |


## Notes

The **Notes** field can be used to include any additional information about the publisher.

![Notes Icon](<lib/IMG\_Note.png>)Did you know that you can [filter](<mwb-editor-selecting-students#FILTER\_PUBLISHER\_NOTES>) on the **publisher notes** field when **selecting students** in the **Meeting Editor**?
