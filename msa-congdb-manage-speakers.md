# Speakers

## How to Access

You can open the **Speakers** window by either:

* Selecting **Database → Congregations → Manage**, then choosing a speaker and clicking **Edit** (or **Add** to create a new one).
* Using **Manage Speakers** from the context menu in the **Weekend Meeting Editor**.

![Screenshot of the Speaker window in Meeting Schedule Assistant. The window is divided into three sections: Details for speaker information, Availability for managing dates when the speaker is unavailable, and Talk Numbers for selecting assigned or favourite public talks.](<lib/MAP\_DLG\_Speaker.png>)

*Figure 40. Speaker window*

The **Speakers** window in the **Congregation Manager** lets you maintain all information for each public talk speaker. You can manage contact details, availability, and assigned talk outlines.

The window is divided into three main sections.

## Details

Use the left‑hand side to maintain the speaker’s **contact details**, including:

* Name
* Notes
* Memo 1–5

**Note:** Memo labels can be customised using **Options → Labels**.

### Ministerial Servant

Enable **Ministerial Servant** if the brother serves in this appointed capacity. His name will appear in dropdown lists using the configured text colour (see [Options](<msa-database-options>) for details).

## Availability

You can record a speaker’s **availability** throughout the year. This is especially useful for managing your own congregation’s speakers when they are temporarily unavailable due to:

* Holidays
* Sickness
* Temporary inactivity

Unavailable speakers appear in dropdown lists using the configured text colour.

**Note:** The **Not Available** colour overrides the **Ministerial Servant** colour.

### Not Available at All

Select **Not available at all** to mark the speaker unavailable until you manually clear the setting.

### Date Range

Use **Date Range** to set availability across multiple weeks. Choose a start and end date and specify whether the speaker is available or unavailable.

### Reset

Marks all dates as available.

## Assigned Talks

Check all the public talks the speaker gives. Each checkbox has three states:

* **Checked** — assigned public talk
* **Intermediate** — favourite public talk
* **Unchecked** — not assigned

### Jump To

Use **Jump To** to quickly locate talks. As you type, the list highlights the first match. Use the spinner to move to the next or previous match.

### Update List

You can type talk numbers directly into the text box or paste a comma‑separated list.

![Screenshot of the Update List section in the Speaker window. A text box shows talk numbers entered as “49, 133, \*166, 190,” and a pointer hovers over the Update List button beside it.](<lib/DLG\_Speaker\_UpdateList.png>)

*Figure 41. Updating the speaker’s assigned and favourite talk numbers.*

#### Syntax Rules

* Separate talk numbers with commas
* Any order is allowed
* Mark favourites with an asterisk (e.g., 1, 5, \*10, 50)
* Spaces are optional

#### Updating the List

Click **Update List** to synchronise the talk list after editing the text.

#### Validation

The program checks all numbers for validity. Invalid entries (e.g., 1,,5 or 1, xyz) trigger an error message.

### Window Actions

Use the buttons at the bottom of the window to manage your changes:

* **Apply** — Saves updates to the database without closing the window.
* **Apply \& Add** — Saves updates and opens a new blank speaker record for immediate entry.
* **OK** — Saves updates and closes the window.
* **Cancel** — Reverts all unsaved edits since the last save and closes the window.
* **Help** — Opens the help topic for the Speakers window.

## Supporting Tools

### View Menu — Report Viewer

You can open the [Report Viewer](<msa-tools-report-viewer>) from the **View** menu on this window. The Report Viewer allows you to generate and export Meeting Attendance reports. For full details on available report types and templates, see the **Report Viewer** topic.

## Related Topics

* [Weekend Meeting Editor](<mwb-editor-weekend-meeting>)

## Navigation

* Back to: [Congregations](<msa-database-congregations>)
* Previous: [Congregation Manager](<msa-congdb-manage-congregations>)
* Next: [Hyperlinks](<msa-congdb-congregation-links>)