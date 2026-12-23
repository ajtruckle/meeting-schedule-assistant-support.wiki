# Report Builder

Have you ever wanted a report that MSA doesn't have? Perhaps a list of the talks for the next three months, or a tidy card for the notice board. With the Report Builder you can make it yourself, without writing any code.

You put a report together from **blocks**: a heading here, a table there, a line of text underneath. A live preview shows the result as you go. When you are happy with it, save it, and it is there to use again in the Meeting Editor and the Report Viewer.

To open it, choose **Tools \> Report Builder** on the main window. You can also click the edit button (the pencil) on the **Report Builder** tab of the Meeting Editor or the Report Viewer.

![Report Builder left pane showing the Saved Reports list with the Sample - All Blocks report selected, and the blocks outline below.](<lib/rb-window.png>)

*Figure 269. The left side of the Report Builder: saved reports above, the blocks of the open report below. See The Window for the full window.*

## Where to start

**If this is your first time**, follow the [tutorial](<report-builder-tutorial>). In four short lessons you will make a real report, and by the end the rest of these topics will make sense.

**If you like to explore**, open one of the built-in reports, such as **Sample - All Blocks**, and click around. Click anything in the preview to see which block made it.

**If you are in a hurry**, this is the whole idea in five steps.

## A first report in five steps

1. Click **New** above the list of saved reports.
1. Click **Add after** and choose **Heading**. Type a title and click **OK**.
1. Click **Add after** and choose **Records**. This says *which* information to use: pick a source, for example **Weekend meetings**.
1. Select the Records block, click **Add inside** and choose **Table**. This says *what* to show: add the columns you want.
1. Click **Save As** and give the report a name.

**Add after** puts a block below the selected one. **Add inside** puts it *in* the selected one. The table goes inside the Records block because it shows that block's records.

## Topics

| **Topic** | **Use it to…** |
| --- | --- |
| [Tutorial: Your First Reports](<report-builder-tutorial>) | Learn the Report Builder step by step |
| [The Window](<report-builder-window>) | Find your way round: the lists, the preview, the menus and the keys |
| [Blocks](<report-builder-blocks>) | See every block and what it is for |
| [Records](<report-builder-records>) | Choose, sort, filter and group the information |
| [Sources and Fields](<report-builder-sources-and-field>) | Look up what each source can show |
| [Expressions](<report-builder-expressions>) | Work something out, such as a count, a total or a date |
| [Parameters and Placeholders](<report-builder-parameters>) | Ask a question when the report runs, and put today's date and other values in your text |
| [Labels](<report-builder-labels>) | Use words that change to the reader's language |
| [Appearance](<report-builder-appearance>) | Set fonts, colours, spacing and borders |
| [Running Your Reports](<report-builder-run-reports>) | Use, print and copy a finished report |
| [Frequently Asked Questions](<report-builder-faq>) | Get a quick answer |


## Sharing a report

Made something others would like? Select it, click **Export**, and send them the file. It carries everything the report needs, including any snippets and labels of your own, but none of your schedules. On their computer the report shows *their* information.

When someone sends you a report, click **Import**. You can also use the **Import** button in the Meeting Editor and the Report Viewer, which accepts report files (\*.msarb) and ZIP files.

If a report with that name is already in your list, you are asked before it is replaced. A built-in report is never replaced: you are asked for another name instead.

The file may also hold a snippet or label with the same name as one of yours, but different. You are asked about each one:

* **Replace mine** uses the one in the file. Every report of yours that uses it changes too.
* **Add as** a new name keeps yours and adds the other beside it. This is the safe choice.
* **Cancel** stops, and nothing is imported.

When something has been added or replaced, a message lists it.

You can find reports made by other users, and post your own, in the [Report Builder discussions](<https://github.com/ajtruckle/meeting-schedule-assistant-support/discussions/categories/report-builder>) on GitHub.

## Good to know

* **Your schedules are safe.** A report only reads your data. Nothing you do in the Report Builder changes it.
* **Your reports are backed up.** Each one is a small file (\*.msarb) in MSA's data folder, and is included in MSA's backups.
* **Reports follow light and dark mode** on screen, and are always printed in light colours.

## Navigation

* Parent topic: [Meeting Schedule Assistant](<MeetingScheduleAssistant>)
* Previous topic: [Editors](<msa-editors>)
* Next topic: [Revision History](<msa-revision-history>)