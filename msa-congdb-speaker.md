# Speaker

The **Speaker** window lets you manage a public talk speaker's contact details, availability, and assigned talks.

The window is divided into three main sections:

* **Details** — Speaker information, with **Notes** and **Dates** tabs below.
* **Availability** — Dates when the speaker is available or unavailable (the **Dates** tab).
* **Talk Numbers** — The speaker's assigned and favourite public talks.

![Screenshot of the Speaker window in Meeting Schedule Assistant, showing sections for speaker details, availability, and assigned public talks.](<lib/MAP\_DLG\_Speaker.png>)

*Figure 42. Speaker window*

## How to Access

You can open the **Speaker** window by either:

* Selecting **Database → Congregations → Manage**, then selecting a congregation and choosing a speaker to **Add** or **Edit**.
* In the **Meeting Editor**, on the **Weekend** tab, clicking the **menu (☰) button next to the Speaker dropdown**, then selecting **Manage**, followed by **Add** or **Edit**.

## Details

The **Details** section at the top left contains the speaker's name and the **Ministerial Servant** setting.

### Ministerial Servant

Enable **Ministerial Servant** if the brother serves in this appointed capacity. In the **Meeting Editor** (**Weekend** tab), the speaker’s name appears in dropdown lists using the chosen text colour.

**See also:** [Options](<msa-database-options>)

## Notes and Dates Tabs

Below the details, a small tab bar lets you switch between two pages:

* **Notes** — Notes and Memo 1–5.
* **Dates** — The speaker's availability.

### Notes

Use this tab to record notes about the speaker, plus Memo 1–5.

> [!TIP]
> Memo labels can be customised using **Options → Labels**.

### Dates (Availability)

You can record a speaker’s **availability** throughout the year. This is especially useful for managing your own congregation’s speakers when they are temporarily unavailable due to:

* Holidays
* Sickness
* Temporary inactivity

In the **Meeting Editor** (**Weekend** tab), unavailable speakers are shown in the speaker dropdown lists using the chosen text colour.

> [!TIP]
> The **Not Available** colour overrides the **Ministerial Servant** colour.

#### Not Available at All

Select **Not available at all** to mark the speaker unavailable until you manually clear the setting.

#### Date Range

Use **Date Range** to set availability over a range of dates. Choose a start and end date and specify whether the speaker is available or unavailable.

#### Reset

Click **Reset** to mark all dates as available.

## Talk Numbers

The list on the right shows every public talk, with three columns:

* **Check box** — The talk's assignment state.
* **Theme** — The talk number and theme.
* **Status** — Shows an icon if the talk is excluded.

Check each public talk assigned to the speaker. Click the check box, or press **Space** on the selected row, to change the state. Each click cycles through the states below.

* **Checked** — assigned public talk
* **Intermediate** — favourite public talk
* **Unchecked** — not assigned

> [!TIP]
> Press **Tab** to move out of the list to the next control.

### Excluded Talks

A talk that has been excluded in the **Public Talk Manager** shows an **excluded** icon in the **Status** column. Hover over the icon to see the date the exclusion starts and, if there is one, the date it ends. The icon goes once the end date has passed.

![Image](<lib/MAP\_DLG\_Speaker\_Excluded\_Talks.png>)

The talk stays in the list, so you can still check it or mark it as a favourite. The **Meeting Editor** (**Weekend** tab) does not offer the talk for meetings that fall inside the excluded period.

**See also: [**Public Talk Manager](<msa-talkdb-manage-public-talks>)

### Jump To

Use **Jump To** to quickly locate talks. As you type, the list highlights the first match. Use the spinner buttons to move to the next or previous match.

### Update List

You can type talk numbers directly into the text box or paste a comma‑separated list.

![Screenshot of the Update List section showing talk numbers entered in the text box and the Update List button.](<lib/DLG\_Speaker\_UpdateList.png>)

*Figure 43. Updating the speaker’s assigned and favourite talk numbers.*

#### Syntax Rules

* Separate talk numbers with commas
* Any order is allowed
* Mark favourites with an asterisk (e.g., 1, 5, \*10, 50)
* Spaces are optional

#### Updating the List

Click **Update List** to synchronise the talk list after editing the text.

#### Validation

The program checks all numbers for validity. Invalid entries (for example, 1,,5 or 1, xyz) trigger an error message.

## Window Actions

Use the buttons at the bottom of the window to manage your changes:

* **Apply** — Saves updates to the database without closing the window.
* **Apply \& Add** — Saves updates and opens a new blank speaker record for immediate entry.
* **OK** — Saves updates and closes the window.
* **Cancel** — Reverts all unsaved edits since the last save and closes the window.

## Supporting Tools

### View Menu — Report Viewer

You can open the **Report Viewer** from the **View** menu on this window. The Report Viewer lets you generate, preview, print, and export reports.

**See also:** [Report Viewer](<msa-tools-report-viewer>)

## Navigation

* Parent topic: [Congregation Manager](<msa-congdb-manage-congregations>)
* Next topic: [Hyperlinks](<msa-congdb-congregation-links>)