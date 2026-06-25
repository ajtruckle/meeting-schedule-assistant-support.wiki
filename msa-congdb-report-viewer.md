# Report Viewer

![Report Viewer window](<lib/MAP\_DLG\_ReportViewer.png>)

Figure 1: Report Viewer with the Congregations tab selected.

## How to Access

You can access it directly from:

* **Database → Report Viewer**

You can open the **Report Viewer** from several locations throughout *Meeting Schedule Assistant*. It is available from the **View** menu on the following windows:

* **Main Application Window**
* **Congregation Manager**
* **Speakers Manager**
* **Publishers Database Manager**
* **Field Service Group Manager**
* **Meeting Attendance**
* **Weekend Meeting Editor**
* **Public Talk Manager**

## **Using the Report Viewer**

The Report Viewer displays your selected report in a preview area. You can choose different templates, import new styles, and print or export the report.

### **Style**

Use the **Style** dropdown list to select the report template you want to use.

| **Prefix** | **Description** |
| --- | --- |
| **CongDB** | Templates for the [Congregations](<msa-database-congregations#REPORT\_VIEWER>) database. |
| **PublisherDB** | Templates for the [Publishers](<msa-database-publishers#REPORT\_VIEWER>) database. |
| **TalkDB** | Templates for the the [Public Talks](<msa-database-publishers#REPORT\_VIEWER>) database. |
| **AttendDB** | Templates for [Meeting Attendance](<msa-meeting-attendance>) reports. |


### **Import**

Click **Import** to open a file selection window. You can import **CSS**, **XSL**, or **ZIP** archives containing report templates.

* Share your custom templates in the [Meeting Editor — Templates](<https://www.publictalksoftware.co.uk/support-forums/forum/meeting-schedule-assistant/midweek-editor-styles/> "target=\"\_blank\"") supportforum.
* Browse sample templates in the [Meeting Editor — Template Samples](<https://www.publictalksoftware.co.uk/support-forums/forum/meeting-schedule-assistant/sample-midweek-editor-styles/> "target=\"\_blank\"") support forum.

⚠️ *Importing third‑party templates is at your own risk. This topic does not cover writing custom XSL templates.*

### **Setup**

Use the **Setup** button to define what information appears in your report. The setup window displayed depends on the selected view mode:

| **Report Type** | **Setup Window** |
| --- | --- |
| **Congregations** | Displays the **Congregations** [Setup](<msa-congdb-report-viewer-setup>) window.&nbsp; |
| **Publishers** | Displays the **Publishers** [Setup](<msa-pubdb-report-viewer-setup>) window. |
| **Public Talks** | Displays the **Public Talks** [Setup](<msa-talkdb-report-viewer-setup>) window.&nbsp; |
| **Meeting Attendance** | Displays the **Meeting Attendance** [Setup](<msa-attend-report-viewer-setup>) window. |


### **Print**

Displays the familiar **Microsoft Edge Print** interface, allowing you to print the report or save it as a PDF.

## **Context Menu**

Right‑click the preview area to open the **Context Menu**, which provides shortcuts for common tasks:

![Context menu](<lib/MNU\_IE\_Context\_Menu.png>)

Figure 2: Report Viewer context menu

| **Option** | **Description** |
| --- | --- |
| **Refresh** | Reload the schedule view |
| **Export** | Save as CSV, HTML, or PDF |
| **Print** | Print or save as PDF |
| More Tools → Share | Opens the Windows Share dialog to share the exported report through apps such as Outlook, Teams, WhatsApp, or Nearby Sharing. |
| **View → CSS / XML / XSL / Source** | Inspect or customise the underlying template files |
| **Find** | Search for specific words or phrases |
| **Open File Location** | Open the working data folder in File Explorer |
| **Inspect** | Analyse the report structure using [Edge DevTools](<https://learn.microsoft.com/en-us/microsoft-edge/devtools-guide-chromium/css/inspect> "target=\"\_blank\"") |


💡 *The “View” options are useful for creating or customising templates.*

## Navigation

* Back to: [Database Menu](<msa-database-menu>)
* Previous: [Special Events](<msa-database-special-events>)
* Next: [Options](<msa-database-options>)
