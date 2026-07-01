# Public Talk Manager

## How to Access

You can open the **Public Talks Manager** by either:

* Selecting **Database \> Public Talks \> Manage**.
* Clicking the **Public Talks** button on the toolbar.

![Manage Public Talks window](<lib/MAP\_DLG\_TalkDB\_Manage.png>)

*Figure 45. Public Talks Manager window*

This window allows you to view, update, and maintain all public talk outlines, along with congregation‑specific history and speaker information.

## Public Talks List

This list displays all available public talk outlines. Selecting a talk updates the Details Panel, Talk History, and Speakers List for that outline..

Each outline displays:

* **Talk number and theme**
* **Outline date** (bottom left)
* **Category** (bottom right)
* **Has multimedia** indicator (bottom left)

Double-clicking a talk opens the Talk Update workflow. If an update already exists, it is opened for editing; otherwise a new update is created.

## Filtering Options

The Public Talks Manager includes several filtering tools to help you narrow the list of outlines:

* **Category Filter** — filter by outline category
* **Additional Filters** — toggle‑based filters such as Has Media or Never Given
* **Advanced Filters** — precise filtering using date, number, or text conditions

Full details are documented in the dedicated topic: [Filtering Options](<msa-talkdb-manage-pt-filters>) .

## Talk Updates Menu Button

The **Talk Updates** button provides access to all update‑related actions for the selected outline.

![Image](<lib/DLG\_TalkDB\_Manage\_Talk\_Updates.png>)

Menu options include:

* **Add Update for This Talk…**\
Create a new update entry for the selected outline.
* **Edit Update for This Talk…**\
Enabled when an update already exists.
* **Remove Update for This Talk…**\
Remove the existing update entry.
* **Send Pending Updates…**\
Submit all pending updates you have created.
* **Clear Pending Updates**\
Remove all pending updates without sending.

These options replace the older “Submit Update” button. Updates are queued and can be submitted in batches.

For full details about creating or editing a talk update, see the dedicated help topic:

[Submitting Talk Updates](<msa-talkdb-manage-pt-update>)

## Closing the Window With Unsaved Talk Updates

If you attempt to close the **Manage Public Talks** window while you still have **pending talk updates**, a confirmation dialog will appear. This prevents accidental loss of work.

![Image](<lib/DLG\_TalkDB\_Manage\_Close-Popup.png>)

The dialog presents three choices:

* **Send Updates and Close**\
Immediately sends all pending updates and then closes the window.
* **Keep Editing (Don’t Close)**\
Returns you to the window so you can continue reviewing or modifying your updates.
* **Close Without Sending**\
Closes the window and discards all pending updates.

Use this prompt to ensure you don’t unintentionally lose changes you intended to submit.

## Outline Information

Displayed at the bottom of the window:

* **Outline date**\
The official issue date (e.g., “September 2015”).\
*Read‑only.*
* **Category**\
The outline’s category from the S‑99a document.\
*Read‑only.*
* **Has multimedia**\
Indicates whether the outline includes official images or videos.\
*Read‑only.*

If you notice an official change, please use **Talk Updates \> Add Update for This Talk…** to notify us.

## Details Panel

This information is stored locally in a secondary database and can be edited as needed.

**Count**

Number of times this talk has been given in the congregation.

**Notes**

Use this field for any congregation‑specific notes (e.g., “Excluded per announcement sheet, March 2024”).

**Last given**

Select the date the talk was last given.

You may use the dropdown arrow or adjust the date fields manually.

**Talk never given**

When checked:

* The date field is disabled
* The date is automatically set to **01‑01‑1900**
* The talk is treated as “never given” in date‑ordered reports

The software refreshes **Count** and **Last given** automatically at startup, provided your Assignment History database is up‑to‑date.

The following information is stored in a secondary database within the user application data folder. You can update this information as needed.

## Availability

**Exclude from**

Specify the date from which the talk should be excluded.

**Exclude talk**

Temporarily removes the talk from selection lists when managing talk exchanges.

## Supporting Tools

### Talk History

Shows all dates when the talk was given in your congregation, including:

* Date
* Speaker
* Congregation

This list is populated from your Assignment History database.

### Speakers List

Shows all speakers who give this talk, including:

* Speaker name
* Congregation

### Report Viewer (View → Report Viewer)

You can open the [Report Viewer](<msa-tools-report-viewer>) from the **View** menu on this window. The Report Viewer allows you to generate and export Meeting Attendance reports. For full details on available report types and templates, see the **Report Viewer** topic.

### Search (Find)

Use [Find](<msa-database-find>) to search by number, text, or date within the public talk database.

Supported fields:

* **Number**: Talk number, Count
* **Text**: Theme, Notes
* **Date**: Outline, Last given, Exclude from

**Find Next** (or **F3**) continues the search and wraps around automatically.

## Navigation

* Back to: [Public Talks](<msa-database-publictalks>)