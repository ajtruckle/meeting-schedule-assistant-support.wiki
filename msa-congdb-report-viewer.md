# Report Viewer

The **Report Viewer** can be displayed from three locations in *Meeting Schedule Assistant*.

* [Database](<msa-database-publishers#REPORT\_VIEWER>) menu on the **Publishers Database** window.
* [Congregations](<msa-database-congregations#REPORT\_VIEWER>) sub-menu on the main application **Database** menu.
* [Congregations Database](<mwb-editor-weekend-meeting>) menu on the Weekend Meeting Editor window.

And the **Congregations Database Report Viewer** can be displayed directly from the main application [toolbar](<msa#TOOLBAR>).

![Report Viewer toolbar icon](<lib/MAP\_DLG\_ReportViewer\_Toolbar.png>)

***

![Report Viewer window](<lib/MAP\_DLG\_ReportViewer.png>)

The **Report Viewer** is automatically resized to fit your monitor when it is displayed to give you the best user experience.

![Notes Icon](<lib/IMG\_Note.png>)To learn more about the features of this window, glance down the table below or highlight the control you are interested in by clicking on the screenshot above.

## Style

Use the drop-down list to select the report **style** (template) that you want to use.

* **CongDB**\
prefixed templates are designed to display information from the [Congregations](<msa-database-congregations#REPORT\_VIEWER>) database.
* **PublisherDB**\
prefixed templates are designed to display information from the [Publishers](<msa-database-publishers#REPORT\_VIEWER>) database.
* **TalkDB**\
prefixed templates are designed to display information from the [Public Talks](<msa-database-publishers#REPORT\_VIEWER>) database.

## Import

Click this button to display a **file selection** window. You can then select **CSS/XSL** files or a **ZIP Archive** and import them directly into the application. The list of files is filtered to display those with the right file names.

* Do you have an idea for a new report? Then consider asking about it in the [Meeting Editor — Templates](<https://www.publictalksoftware.co.uk/support-forums/forum/meeting-schedule-assistant/midweek-editor-styles/> "target=\"\_blank\"") support forum.
* Have you designed your own report and want to share it with other users of *Meeting Schedule Assistant*? Then consider making it available in the [Meeting Editor — Template Samples](<https://www.publictalksoftware.co.uk/support-forums/forum/meeting-schedule-assistant/sample-midweek-editor-styles/> "target=\"\_blank\"") support forum.

![Note Icon](<lib/IMG\_Note.png>)It is beyond the scope of this help topic to explain the fundamentals of writing CUSTOM XSL templates. Disclaimer: import and use third-party XSL/CSS files at your own risk.

## Setup

Displays the **Congregation Database** [Setup](<msa-congdb-report-viewer-setup>) window (other Setup variations may be added in the future). Use this window to specify the type of report to create and what information to include.

![Notes Icon](<lib/IMG\_Note.png>)The **Setup** button is *disabled* when you have displayed the **Report Viewer** from the [Publishers Database](<msa-database-publishers#REPORT\_VIEWER>) window.

## Print

Displays the familiar Microsoft Edge Print user interface for you to print the report to a printer or save it as a PDF file.

## Context Menu

Did you know that you can right-click the preview area to display this context menu? This menu provides the following shortcuts:

![Context menu](<lib/MNU\_IE\_Context\_Menu.png>)

* **Refresh** the schedule view.
* **Export** the schedule to CSV, HTML or PDF.
* [Print](<msa-congdb-report-viewer#PRINT>) the schedule (you can also save as PDF this way).
* **Screenshot**\
The [Screenshot](<https://www.groovypost.com/howto/use-the-web-capture-tool-in-microsoft-edge-for-screenshots/> "target=\"\_blank\"") tool allows you to take screenshots of the schedule. You can use it to take sections of the schedule or the entire schedule itself. You can also use the tool to annotate your shot with comments or highlights, for example.
* **View \> CSS**\
View the underlying **CSS stylesheets** used in conjunction with the XSL transformation template to format the schedule's appearance.

- **View \> XML**\
Access the raw **XML data** that, along with the XSL transformation template, is used to generate the schedule..
- **View \> XSL**\
View the **XSL transformation** template that processes the XML data to create the schedule.
- **View \> View Source**\
View the underlying **HTML** code used to render the schedule on the page.

![Notes Icon](<lib/IMG\_Note.png>)The *View CSS / XML / XSL / Source* features are used to **customize** or **create templates**.

* **Find**\
Quickly **search** for specific words or phrases within the schedule.
* **Open File Location**\
Open the working data folder in **File Explorer** and automatically highlight the active schedule template file.
* **Inspect**\
Analyse the schedule's structure and content using the [Inspect](<https://learn.microsoft.com/en-us/microsoft-edge/devtools-guide-chromium/css/inspect> "target=\"\_blank\"") tool for a deeper understanding.

Click on the respective links to learn more about each of these features.
