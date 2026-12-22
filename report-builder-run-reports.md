# Running Your Reports

### In the Meeting Editor

Open the **Report Builder** preview tab and pick a report in the **Style** list. The spanner button asks the report's parameter questions again (greyed if there are none). Print, export and preview in browser work on this report. **Display Options** chooses the weeks for reports that use {editorFrom} to {editorTo} (see [Records](<report-builder-records>)).

![Image](<lib/rb-editor-tab.png>)

*Figure 298. The Meeting Editor's Report Builder tab*

### In the Report Viewer

The **Report Builder** tab lists your saved reports in the **Style** list. **Edit** opens the builder and **Setup** asks the parameter questions. There is no date range here. You can print, export to HTML or PDF and preview in a browser.

![Image](<lib/rb-report-viewer-tab.png>)

*Figure 299. The Report Viewer's Report Builder tab*

### On the other tabs

A report can also be listed beside the built-in styles. Tick the tabs you want on the **Show this report in** tab of the [Report](<report-builder-block-report>) window and save the report.

1. Open the tab, for example **Workbook** in the Meeting Editor or **Publishers** in the Report Viewer.
1. Open the **Style** list. Your reports are below the built-in styles, each ending in **(Report Builder)**.
1. Choose the report. It runs straight away, and the tab remembers it for next time.

Print, export, preview in browser and **Copy for Word** work as they do on the Report Builder tab. The tab keeps its own zoom.

The spanner button depends on the tab:

* **Editor, Workbook, Worksheet, Custom**: it asks the report's parameter questions (greyed if there are none).
* **Congregations, Publishers, Public Talks, Meeting Attendance**:it opens the tab's usual Setup window. Your report can use the choices you make there. If the report has parameters, the window also has a Parameters tab with its questions. Change what you need and click OK: the report is made again with the new choices. Dates in the report use the date format from the Setup window, or the Windows short date if Use custom date is not ticked.

On the **Editor** tab a report that uses the editor's weeks shows the week that is open. Pick another week in the list and the report is made again for that week. On the **Worksheet** tab, ticking or unticking an item under **Selected worksheets** makes the report again.

**Personal Copies** on the Workbook tab always uses its own template, whichever style is chosen.

If you delete the report, rename it or untick the tab, the tab goes back to a built-in style.

### Copying a Report into Word

To carry on working on a report in Word, copy it with **Copy for Word**. This works in the Report Builder window's preview, on the **Report Builder** tab of the Meeting Editor and of the Report Viewer, and on any other tab while it is showing one of your reports.

1. Right-click the report preview and choose **Copy for Word**.
1. When the message says that the report has been copied, switch to Word.
1. Paste (**Ctrl+V**).

The report is prepared for Word as it is copied:

* Columns, and Repeats shown side by side, become Word tables.
* Charts become pictures, drawn in light colours and the same size as on the screen. They cannot be edited in Word.
* Bullet lists become Word bullet lists.
* The report's page breaks are kept.
* Light colours are used, even when the app is in dark mode.
* Icons are left out, because Word cannot show them. Add any you need in Word yourself.

Word lays out pages in its own way, so check the page size, the margins and where each page ends after pasting.

Use **Copy for Word** rather than selecting the preview and copying it: an ordinary copy loses the column layout.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Appearance](<report-builder-appearance>)
* Next topic: [Frequently Asked Questions](<report-builder-faq>)