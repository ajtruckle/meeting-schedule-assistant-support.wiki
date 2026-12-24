# Frequently Asked Questions

Quick answers to common questions about the Report Builder. Each answer links to the topic with the full details.

## Getting started

### Where do I start?

With the [tutorial](<report-builder-tutorial>). It takes you through a real report in four short lessons. If you would rather look around first, open **Sample - All Blocks** in the **Saved Reports** list and click through its blocks.

### Do I need to know XSLT or any programming?

No. You build a report from blocks, such as headings, text and tables, and the preview shows you the result as you go. See [Blocks](<report-builder-blocks>).

### Can I break my schedules by experimenting?

No. A report only reads your data. Nothing you do in the Report Builder changes your schedules, and **Edit \> Undo** takes back changes to the report itself.

### How do I change one of the built-in reports?

The built-in reports have a padlock and can't be changed. Open the one you want, click **Save As** and give it a new name. You can then change your copy as much as you like. See [The Window](<report-builder-window>).

## Showing information

### What is the difference between Add after and Add inside?

**Add after** puts the new block alongside the selected one. **Add inside** puts it inside the selected one. For example, a Table that lists your meetings goes *inside* a Records block, while a title for the report goes *before or after* it.

### Why is Save greyed out?

Your report is new and doesn't have a name yet. Click **Save As**, or press **Ctrl+S**.

### What is a Records block?

It decides *which* information the report uses: the source (for example Weekend meetings), the date range, the sort order and any filters. The blocks inside it decide what is shown for each record. See [Records](<report-builder-records>).

### Why is my report empty?

Check these in turn:

1. Is there a **Records** block, and is there something inside it, such as a Table or some Fields?
1. Does the **date range** include weeks that you have schedules for?
1. Is a **filter** leaving everything out? Remove it for a moment to see.
1. Is the content inside an **If** whose test is not being met?

**Tip**: tick **Show a message when there are no records** in the Records block, so that you can tell when nothing was found. See [Records](<report-builder-records>).

### Why does the same thing appear over and over?

The blocks inside a Records block are repeated for every record. If something should appear only once, such as the report title, move it out of the Records block.

## Laying out the report

### How do I put several values on one line?

A Field is drawn on its own line. Add a **Paragraph** and put the Fields inside it. You can choose what goes between them, such as a space, comma or dash. See [Paragraph](<report-builder-block-paragraph>).

### How do I put things side by side?

Use a **Columns** block and put your blocks inside each Column. You can pick a ready-made layout or drag the column widths. See [Columns](<report-builder-block-columns>).

### Why can't I add a Table?

A Table must go straight inside a **Records** block. Select the Records block and use **Add inside**.

### How do I add a label such as "Chairman:" that disappears when there is no name?

Type it in the Field's **Before** box instead of adding a separate Text block. **Before** and **After** text only appear when the field has a value. See [Field](<report-builder-block-field>).

### How do I show something only in certain cases?

Put it inside an **If** block and set the test. Add an **Else** if you want to show something different the rest of the time. See [If and Else](<report-builder-block-if>).

## Changing how it looks

### How do I change the font for the whole report?

Set it on the **Report** row at the top of the blocks list. Every block follows it unless that block, or something it is inside, has a font of its own. See [Appearance](<report-builder-appearance>).

### I changed the font for the report, but one part hasn't changed. Why?

That block, or a block it is inside, has its own font. Open its **Appearance** settings and pick the default font again, and it will go back to following the report. See [Appearance](<report-builder-appearance>).

### I use the same blocks in lots of places. Do I have to change each one?

No. Make them into a **Snippet**. You then edit the snippet once and every place that uses it changes too. See [Snippet](<report-builder-block-snippet>).

## Using your reports

### Where do I find my report once I have saved it?

Open the **Report Builder** tab in the Meeting Editor or in the Report Viewer, and pick your report in the **Style** list. See [Running Your Reports](<report-builder-run-reports>).

### How do I print my report or save it as a PDF?

Right-click in the preview and choose to print or to export to PDF. Paper size, orientation and margins are set on the **Report** row. See [Appearance](<report-builder-appearance>).

### Can I finish my report off in Word?

Yes. Right-click in the preview, choose **Copy for Word**, then paste into Word. See [Running Your Reports](<report-builder-run-reports>).

### Why does the preview show different weeks from the Meeting Editor?

If you opened the Report Builder from the main window, it doesn't know which weeks you have open, so it shows the current workbook period. In the Meeting Editor the report follows the weeks you choose there. See [The Window](<report-builder-window>).

### Can I give my report to someone else?

Yes. Select it and click **Export**, then send them the file. They click **Import** to add it to their own list. Any snippets and labels of yours that the report uses go with it, but none of your schedules. See [Report Builder](<report-builder>).

### Where can I find more reports?

Have a look in the [Report Builder discussions](<https://github.com/ajtruckle/meeting-schedule-assistant-support/discussions/categories/report-builder>) on GitHub. Download a report and click **Import**. You are welcome to post your own there too.

### Are my reports included in MSA's backups?

Yes, they are backed up with the rest of your MSA data.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Running Your Reports](<report-builder-run-reports>)
* Next topic: [Tutorial: Your First Reports](<report-builder-tutorial>)