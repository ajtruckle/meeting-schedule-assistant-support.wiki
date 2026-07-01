# Public Talk Manager

## How to Access

You can open the **Public Talks Manager** by either:

* Selecting **Database \> Public Talks \> Manage**.
* Clicking the **Public Talks** button on the toolbar.

![Manage Public Talks window](<lib/MAP\_DLG\_TalkDB\_Manage.png>)

*Figure 45. Public Talks Manager window*

This window allows you to view, update, and maintain all public talk outlines, along with congregation‑specific history and speaker information.

## Public Talks List

This list displays all available public talk outlines. Selecting a talk shows its details, history, and speakers.

Each outline displays:

* **Talk number and theme**
* **Outline date** (bottom left)
* **Category** (bottom right)
* **Has multimedia** indicator (bottom left)

## Filtering Options

The Public Talks Manager includes several filtering tools to help you narrow the list of outlines:

* **Category Filter** — filter by outline category
* **Additional Filters** — toggle‑based filters such as Has Media or Never Given
* **Advanced Filters** — precise filtering using date, number, or text conditions

Full details are documented in the dedicated topic: [Filtering Options](<msa-talkdb-manage-pt-filters>) .

&nbsp;

## Category Filter

The **Category Filter** appears above the **Public Talks** list and lets you quickly narrow the list by outline category.

* When **no category** is selected, all talks are displayed.
* When you select a category, **only talks assigned to that category** are shown.
* The filter is applied immediately and does **not** affect any congregation-specific data (such as **Count**, **Notes**, and **Last Given**).

Use the filter to quickly locate talks within a particular category, such as *Family/Youth, Christian Living, Prophecy*, or any other category defined in the database.

## Additional Filters

The Filter button above the talk list opens the Additional Filters menu.

These toggle‑based filters let you refine the list further (e.g., Has Media, Booked, Never Given, Unassigned).

Full details are documented in the dedicated topic: [Additional Filters](<msa-talkdb-manage-pt-filters#ADDITIONAL\_FEATURES>)

## Advanced Filters

The Filter menu also includes an **Advanced** option.

When enabled, an extra panel is enabled above the list, allowing precise filtering based on:

* **Filter type** (Date, Number, or Text)
* **Operator** (such as Equals, Contains, Before, Between, etc.)
* **Value** to filter against

Advanced Filters work alongside the Category Filter and Additional Filters, allowing very fine‑grained combinations.

Full details are documented in the dedicated topic: [Advanced Filters](<msa-talkdb-manage-pt-filters#ADVANCED\_FILTERS>)

### **How Filters Work Together**

All filters are applied **at the same time:**

For example, you can combine:

* Category Filter
* Additional Filters
* Advanced Filters

The talk list updates instantly as you adjust any of theme.

### Double-click Behaviour

Double‑clicking a talk in the list will:

* Add a new update for that talk, or
* Edit the existing update for that talk\
(depending on whether an update already exists)

This is equivalent to choosing **Add Update for This Talk…** or **Edit Update for This Talk…** from the **Talk Updates** menu button.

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

These options replace the older “Submit Update” button. The workflow is now more flexible and supports multiple pending updates before submission.

For full details about creating or editing a talk update, see the dedicated help topic:

[Submitting Talk Submitting Talk Updates](<msa-talkdb-manage-pt-update>)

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

### Category Filter

When nothing is selected, all talks are displayed. When a specific filter is clicked, only talks within that category are shown

## Details Panel

This information is stored locally in a secondary database and can be edited as needed.

**Count**

How many times this talk has been given in your congregation.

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

## Talk History

Shows all dates when the talk was given in your congregation, including:

* Date
* Speaker
* Congregation

This list is populated from your Assignment History database.

## Speakers List

Shows all speakers who give this talk, including:

* Speaker name
* Congregation

## Report Viewer (View → Report Viewer)

You can open the [Report Viewer](<msa-tools-report-viewer>) from the **View** menu on this window. The Report Viewer allows you to generate and export Meeting Attendance reports. For full details on available report types and templates, see the **Report Viewer** topic.

## Search (Find)

Use [Find](<msa-database-find>) to search by number, text, or date within the public talk database.

Supported fields:

* **Number**: Talk number, Count
* **Text**: Theme, Notes
* **Date**: Outline, Last given, Exclude from

**Find Next** (or **F3**) continues the search and wraps around automatically.

## Navigation

* Back to: [Public Talks](<msa-database-publictalks>)