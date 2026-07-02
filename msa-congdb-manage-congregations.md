# Congregation Manager

## How to Access

You can open the **Congregation Manager** by either:

* Selecting **Database \> Congregations \> Manage**.
* Clicking the **Congregation Manager** button on the toolbar.

![Screenshot of the Congregation Manager window showing the congregation list on the left and the details panel on the right. The selected congregation is Arrakis, marked as local, with meeting days and times, coordinator, and speaker information displayed.](<lib/MAP\_DLG\_Congregation.png>)

*Figure 37. Congregation Manager window*

The **Congregation Manager** gives you a clear, organised place to maintain all congregation details used throughout Meeting Schedule Assistant. From basic information and meeting times to coordinator notes and speaker assignments, everything is kept together so you can update records quickly and confidently.

> [!NOTE]
> You must supply at least the **congregation name** for it to be added to the database.

## Congregation List

The **Congregation List** on the left shows all congregations stored in your database. Selecting a congregation updates the details panel on the right, where you can review and edit its information. Use the buttons below the list to add new congregations or remove ones you no longer need.

### Add

Add a new congregation to the database.

### Delete

Removes the selected congregation from the database.

## Details

The **Details** panel shows all stored information for the selected congregation. Here you can update core details, meeting times, history, links, and any notes or memo fields.

### Congregation

Enter the **name** for the congregation.

### Local

Set this option if the selected congregation is **your** local congregation. Only one congregation can be marked as local.

[!IMPORTANT]
Setting this option correctly is important, as it is used to populate the list of **Away Speakers** on the Weekend Meeting Editor window.

### Talk Coordinator

Enter the name of the congregation’s **Public Talk Coordinator**.

### Meeting Day and Time

Select the congregation’s **meeting days** and **start times**. Times are entered in **24‑hour format**. If the congregation’s weekend meeting time varies, use the [Time Changes Manager](<msa-congdb-times-manager>). The weekend time field is disabled when time changes are enabled.

### Last Invited

Shows the date when a speaker from this congregation **last** gave a talk in your Kingdom Hall. This date is updated automatically when you record an exchange. Ensure your [Assignment History](<mwb-editor-section6>) is kept up to date when [saving](<mwb-editor-file-menu#SAVE>) **Meeting Editor** schedules.

### Location Map

Use this menu button to manage the hyperlink associated with the congregation’s **location**. You can add, edit, or delete the link. Selecting **Add Hyperlink** opens the Hyperlinks window.

![Location Map menu button showing options to add, edit, or delete a hyperlink.](<lib/DLG\_Congregation\_LocationMap.png>)

*Figure 38. Location Map menu button*

Once set, clicking the button opens the linked location. If no link is set, the tooltip displays **“Location Map”**.

**See also:** [Hyperlinks](<msa-congdb-congregation-links>)

### Congregation Link

Use this menu button to manage a general **congregation hyperlink**. You can add, edit, or delete the link. Selecting **Add Hyperlink** opens the Hyperlinks window.

Once set, clicking the button opens the linked page. If no link is set, the tooltip displays **“Congregation Link”**.

**See also:** [Hyperlinks](<msa-congdb-congregation-links>)

### Notes and Memo Information

You can use the note and memo fields to record any additional information about the **congregation** or the **talk coordinator**.

The descriptive labels used for these fields may vary depending on your configuration. You can customise them in the [Options](<msa-database-options>).

### Window Actions

Use the buttons at the bottom of the window to manage your changes:

* **Apply Changes** — Saves updates to the database. You must apply changes before adding or editing speaker information.
* **Cancel Changes** — Reverts all unsaved edits since the last save.
* **Close** — Closes the window and prompts you to save any pending changes.
* **Options** — Opens the Options window, where you can customise various application settings.

## Supporting Tools

### Managing Speakers

Use the **Speakers** panel to add, edit, or remove public talk [Speakers](<msa-congdb-manage-speakers>) for the selected congregation.

![Speakers panel showing the list of speakers for the selected congregation, with options to add, edit, delete, or change congregation.](<lib/DLG\_Congregation\_Speakers.png>)

*Figure 39. Speakers panel*

You can move a speaker from one congregation to another within the database. When you do this, the **Choose Congregation** window appears, allowing you to select the target congregation. All of the speaker’s talk numbers are transferred automatically.

**Note:**

* Duplicate speaker names are not permitted in the target congregation.
* This option is disabled if you have unsaved changes. Click **Apply Changes** before transferring a speaker.

### View Menu —Report Viewer

You can open the [Report Viewer](<msa-tools-report-viewer>) from the **View** menu on this window. The Report Viewer allows you to generate and export Meeting Attendance reports. For full details on available report types and templates, see the **Report Viewer** topic.

## Search (Find)

Use **Find** to search within the current database window.

For full search instructions, see [Finding Entries](<msa-talkdb-manage-pt-filters>).

## Navigation

* Back to: [Congregations](<msa-database-congregations>)
* Next: [Speakers](<msa-congdb-manage-speakers>)