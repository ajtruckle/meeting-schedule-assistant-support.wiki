# Report Builder

The Report Builder lets you design your own reports from the information in the MSA database, without writing any XSLT. You build a report from **blocks** (headings, text, lists of records, tables, columns and so on), see the result straight away in a live preview, and save the report to use again.

![Report Builder left pane showing the Saved Reports list with the Sample - All Blocks report selected, and the blocks outline below.](<lib/rb-window.png>)

*Figure 269. The left side of the Report Builder: saved reports above, the blocks of the open report below. See The Report Builder window for the full window.*

## A first report in five steps

Blocks nest. **Add inside** puts a block *inside* the selected one; **Add after** puts it *alongside* it. That's how a Table ends up inside a Records block, and a Heading sits above both.

1. Open the Report Builder and click **New** in the Saved Reports toolbar.
1. Click **Add after** and choose **Heading**. Type a title and click OK. The preview updates at once.
1. Add a **Records** block. This chooses *which* information the report uses: pick a source (for example *Weekend meetings*) and a date range.
1. Select the Records block, click **Add inside** and add a **Table**. Choose the columns you want (for example Meeting date, Talk theme, Speaker).
1. Click **Save** and give the report a name. It now appears in the Saved Reports list.

## Topics

Each topic covers one part of the builder, roughly in the order you'll need them — start with the window, then dip into whichever area you need.

| **Topic** | **Use it to…** |
| --- | --- |
| [The Report Builder window](<report-builder-window>) | The saved reports list, the blocks list, the toolbars, the Preview / XSL / CSS tabs, menus and keys |
| [Blocks](<report-builder-blocks>) | Every block type: Report, Heading, Header, Text, Separator, Image, Chart, Repeat, Records, Table, Field, Paragraph,&nbsp; Columns, Column, Group, Snippet, If, Else and Comment. |
| [Sources and Fields](<report-builder-sources-and-field>) | The fields you can use from the meetings, public talks, congregations, speakers, attendance, publishers, field service groups, special events, reminders and the backup log |
| [Expressions](<report-builder-expressions>) | Working values out with functions such as Upper, Concat and FormatDate, and the Expression window |
| [Parameters and placeholders](<report-builder-parameters>) | Questions asked when the report is made, and {today}, {row}, {name} and the other placeholders in your text |
| [The Labels window](<report-builder-labels>) | Translated words for reports: finding, changing and adding labels |
| [Appearance](<report-builder-appearance>) | Fonts, colours, light and dark, spacing, and how a look is inherited from the Report to its blocks |
| [Running your reports](<report-builder-run-reports>) | Using a saved report in the Meeting Editor and the Report Viewer |
| [Testing notes and what is coming](<report-builder-testing>) | Things to try, known limits and the next features |


## Sharing a report

**Export** writes the report to a file. The file also carries the library snippets the report uses, and any labels of your own that it uses, so it works on another computer.

**Import** adds anything in the file that you do not have. Anything you already have that is the same is left alone. If yours is different, you are asked about each one:

* **Replace mine**: your snippet or label is changed. Every report of yours that uses it changes too.
* **Add as a new name**: yours is kept, the new one is added with a number, and the imported report uses the new one.
* **Cancel**: nothing is imported.

A built-in snippet that your computer already has is never replaced. When something was added or replaced, a message lists it.

## Good to know

* A report is saved as a small file (extension .msarb) in the Report Builder folder inside MSA's data folder. These files are included in MSA's backups.
* The report you see in the preview is exactly what the finished report looks like. It follows MSA's light or dark appearance.
* Nothing you do in the builder changes your schedule data. A report only reads the data.

- Use **labels** for headings such as *Chairman* so that a report prints in the user's language. See [Parameters and Placeholders](<report-builder-parameters>).

## Navigation

* Parent topic: [Meeting Schedule Assistant](<MeetingScheduleAssistant>)
* Previous topic: [Editors](<msa-editors>)
* Next topic: [Revision History](<msa-revision-history>)