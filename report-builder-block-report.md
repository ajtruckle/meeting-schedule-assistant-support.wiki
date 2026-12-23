# Report

The first row of every report is the **Report** row. Whatever you set here applies to the whole report: the paper, the font, and the places where the report is listed. You can't move or remove it.

![Report window with paper size, orientation, margins, table options, appearance settings and a Parameters button.](<lib/rb-block-report.png>)

*Figure 274. Setting up the page and the default look of the whole report.*

## The Report tab

* **Page**: the paper size (A4 or Letter), the orientation and the margins in millimetres. A small sketch shows the result. A new report starts with your PDF settings.
* **Table**: the look of every table in the report. **Striped rows** shades every other row, **Compact** makes the rows tighter, and **Borders** draws lines.
* **Duplicate names**: whether a name used twice in one meeting is highlighted, and in which colours. See below.
* **Appearance**: the font, size, colours and spacing that every block starts with. A block can still have its own. See [Appearance](<report-builder-appearance>).
* **Parameters...**: the questions the report asks when it runs. See [Parameters](<report-builder-parameters>).

## Showing your report on other tabs

Your report is always on the **Report Builder** tab of the Meeting Editor and of the Report Viewer. To list it somewhere else too, go to the **Show this report in** tab, tick the places you want, and save the report.

| **Window** | **Tabs you can tick** |
| --- | --- |
| Meeting Editor | Editor, Workbook, Worksheet, Slips, Custom |
| Report Viewer | Congregations, Publishers, Public Talks, Meeting Attendance |


It then appears in that tab's **Style** list, below the built-in styles, as *Report name (Report Builder)*. See [Running Your Reports](<report-builder-run-reports>).

A report ticked for **Slips** can be used even if the S-89 slip templates are not installed.

### Following the choices made on that tab

A report can use the choices the reader has already made there, so you don't have to ask again.

**Report Viewer tabs.** The report can read the tab's **Setup** window. Click **{ }** in a Text, Heading or Field window and pick the tab's name to see the values. For example, a report on the **Publishers** tab can use {pubElders} in an **If** block to show something only when Elders is ticked. Dates follow the date format chosen in Setup, unless a Field or column has its own.

**Worksheet tab.** The report can read the ticks under **Selected worksheets**:

| **Value** | **Selected worksheets item** |
| --- | --- |
| {worksheetChairman} | Midweek Chairman |
| {worksheetAuxClass1} | Auxiliary Class 1 |
| {worksheetAuxClass2} | Auxiliary Class 2 |
| {worksheetWeekendChairman} | Weekend Chairman |
| {worksheetMemorial} | Memorial |


Put a page inside an **If** block that tests one of these, and it only prints when that item is ticked.

## Highlighting duplicate names

It is easy to give a brother two parts in the same meeting without noticing. A Field or table column can highlight such a name, if you tick **Highlight duplicate names** on it. The setting here decides *when* the highlight is shown.

| **Choice** | **What happens** |
| --- | --- |
| **As the window decides** (the usual choice) | You see it in the Report Builder's preview, and on the Meeting Editor's **Editor** tab. It is left out where you print, such as the Workbook tab, and in the Report Viewer |
| **Always** | You see it everywhere, including on paper |
| **Never** | It is switched off for the whole report |


The colours are white on red until you choose others. **Reset** goes back to them.

[Field](<report-builder-block-field>) explains which names are compared.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Next topic: [Heading](<report-builder-block-heading>)