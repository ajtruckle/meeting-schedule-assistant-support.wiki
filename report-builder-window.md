# The Window

The Report Builder window has two sides. On the left you choose a report and build it. On the right, the **preview** shows what it looks like. Whatever you change on the left appears on the right straight away.

![overview.png	Report Builder window with saved reports and blocks lists on the left and a live preview of headings and text on the right.](<lib/rb-window-overview.png>)

**Figure 272. The Report Builder window.**

The left side has three parts, from top to bottom:

1. **Saved Reports**: all your reports, and the ones that come with MSA.
1. The **blocks list**: the open report, block by block.
1. The **Properties and Snippets** panel: details of the selected block, and your reusable sets of blocks.

Drag the bars between the parts to resize them. If you prefer the lists on the right, choose **View \> Swap Sides**.

## Saved Reports

Your own reports are listed first, then the built-in ones, each from A to Z. A padlock marks a built-in report. You can open and copy it, but not change it, so there is always a good original to go back to.

| **Button** | **What it does** |
| --- | --- |
| New | Starts an empty report |
| Open | Opens the selected report. Double-clicking it does the same |
| Close | Closes the open report |
| Save | Saves the open report. For a new report, use **Save As** the first time |
| Save As | Saves the report under another name |
| Copy | Makes a copy of the selected report |
| Rename | Renames the selected report |
| Delete | Deletes the selected report, after asking you |
| Import | Adds a report file (\*.msarb), for example one a friend sent you |
| Export | Saves the selected report to a file that you can share |


If you are about to leave a report with unsaved changes, you are asked whether to save them.

**Report \> Open Containing Folder** shows the report's file in File Explorer. To pass reports on, use **Export** and **Import** instead, because they also bring along any snippets and labels the report needs. See [Sharing a report](<report-builder>).

## The blocks list

This is your report as an outline. The first row, **Report**, holds the settings for the whole report. The blocks follow in the order they appear on the page. A block that holds others, such as a Records or a Group, has an arrow to open and close it.

Each row shows what the block is and a short grey summary, for example the text of a heading. An equals sign (**=**) means that the block shows the result of an [expression](<report-builder-expressions>).

Hover over a row and a thin outline appears round the block that holds it. It helps you to see what is inside what.

### Adding and changing blocks

| **Button** | **What it does** |
| --- | --- |
| Add after | Adds a block below the selected one |
| Add inside | Adds a block inside the selected one, if it can hold others |
| Edit | Opens the block's window. Double-clicking the block, or pressing Enter, does the same |
| Duplicate | Makes a copy, with everything inside it |
| Remove | Removes the block, with everything inside it |
| Up / Down | Moves the block among its neighbours |
| Parameters | Opens the questions the report asks. See[ Parameters](<report-builder-parameters>) |
| Parameter Values | Asks those questions again and remakes the preview |
| Display Options | Changes the settings the preview uses. See **Trying different settings** below |


A choice is greyed out when it isn't allowed at that place. For example, a **Table** can only go inside a **Records** block.

There are more commands when you right-click a block, or click the **...** on its row: **Add before**, **Group selected blocks**, **Ungroup**, **Make snippet...** and others. The same commands are on the **Block** menu, and the most used ones are on the large toolbar across the top of the window.

### Moving blocks

Drag a block to where you want it. A line above or below a row means before or after that block. A frame round a row means *inside* it. If a block can't go there, you are told when you let go. Press **Esc** to cancel.

### Selecting several blocks

Click the first block, then **Shift+click** the last one. They must be neighbours at the same level. You can then group, copy, move or remove them together.

### Finding a block

In a long report, such as the S-140, you will want some help to find the right block. There are two ways.

**Click it in the preview.** The blocks list jumps to the block that made it. Double-click to open it. Where blocks are inside each other, you get the innermost one, so click the text for a Text or Field, or the space beside it for the block around it.

**Search for it.** Press **Ctrl+F** and type in the box above the blocks list. The list jumps to the first match, and the preview scrolls to it. Press **Enter** for the next match and **Shift+Enter** for the previous one. **"2 of 5"** tells you where you are.

![Image](<lib/rb-window-find-bar.png>)

*Figure 273. The find bar. The filter button limits Find to blocks shown in the preview.*

&nbsp;

Find looks at the things you typed or chose: headings, texts, comments, field names, column titles, expressions, conditions and snippet names. It can't find something that comes from your data, such as a publisher's name. For that, click the name in the preview.

Sometimes Next seems to do nothing. The block it found has nothing on the page at the moment, for example an **If** whose condition isn't met. Click the **filter** button next to the box to skip blocks like that.

## The preview

The preview shows the finished report on a sheet of the size you chose. It keeps your place when it refreshes. A blue outline marks the selected block, and a small tab on it says what the block is. These marks are never printed.

A dashed line with a page number shows where each new page starts. It is a close guide rather than a promise, because your printer has the last word. A grey band is a page break that you asked for.

Right-click the preview to print it, export it as HTML or PDF, change the PDF settings, or use **Copy for Word**.

### Which weeks it shows

Many reports use the weeks in the Meeting Editor. If you opened the Report Builder from the Meeting Editor, the preview shows the same weeks. Otherwise it shows the current workbook period. When both are available, you can switch between them on the **View** menu: **Weeks in the Meeting Editor**, or the period named by its months.

### Trying different settings

Some reports follow settings that you make elsewhere, such as whether to include field ministry information or how many weeks go on a page. **View \> Display Options...** lets you try other settings without leaving the Report Builder.

Only the settings that the report uses are listed, each with a short description. They start as you have set them in the Meeting Editor or the Report Viewer. Your changes are for this preview only and are not saved. **Reset** puts them back.

## The Properties and Snippets panel

### Properties

This tab lists everything about the selected block, so you can check it without opening its window. To change something, click **Edit** or double-click a row.

Under **Appearance** you only see what is set on the block itself, not what it takes from the blocks around it. For a snippet, **Values for this instance** shows what has been filled in at this place.

![Properties tab for a Library item block, listing its item name, number of uses and the value given to each input.](<lib/rb-panel-properties.png>)

*Figure 274. The Properties tab for Snippet block.*

### Snippets

A **snippet** is a set of blocks that you make once and use in many places. This tab lists them in three groups: **In this report**, **My library** and **Built-in**. **Instances** is the number of times this report uses each one.

![Library tab listing library items with their input and use counts, and buttons to place, find, edit, rename and delete.](<lib/rb-panel-snippets.png>)

*Figure 275. The Snippets tab.*

| **Button** | **What it does** |
| --- | --- |
| Place | Adds the snippet after the selected block. You can also drag it onto the blocks list |
| Next Instance | Jumps to the next place where it is used |
| Edit snippet blocks | Opens the snippet so you can change it. Double-clicking it does the same |
| Rename | Renames it everywhere it is used |
| Duplicate | Makes a copy |
| Delete | Deletes it. If the report still uses it, you are asked what to do |
| Save to my library | Makes it available to all your reports |
| Copy into this report | Gives this report its own copy of a library snippet |


[Snippet](<report-builder-block-snippet>) explains how to make and use them.

## Seeing the script

Curious about what goes on behind the scenes? **View \> Script Editor** opens the [Script Editor](<msa-advanced-editor>) with the files that the Report Builder has written for you: the XSLT, the style sheet, the saved report and the data. They are read-only, and they update as you change the report. You never need them to make a report.

## Keys

| **Key** | **Action** |
| --- | --- |
| Ctrl+N | New report |
| Ctrl+S | Save |
| Ctrl+P | Print |
| F5 | Refresh the preview |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+X / Ctrl+C / Ctrl+V | Cut / copy / paste after the selected block |
| Ctrl+Shift+V | Paste inside the selected block |
| Ctrl+A | Select all the blocks |
| Ctrl+F | Find a block. **Esc** clears the box and returns to the list |
| Enter | Edit the selected block |
| Del | Remove the selected block |
| Alt+Up / Alt+Down | Move the block up or down |
| Left / Right arrow | Close or open a block that holds others |
| Shift+Up / Shift+Down | Select a run of blocks |


## Built-in reports

These come with MSA. Use them as they are, or save a copy and change it.

| **Report** | **What it shows** |
| --- | --- |
| Workbook S-140 Full, Midweek and Weekend | The meeting schedule: both meetings, or one of them |
| Workbook S-140 Legacy | The midweek schedule in the older S-140 layout |
| Worksheet | Worksheets for the chairmen and the auxiliary class counsellors. See below |
| Student Assignment Slips | A reminder slip for each student, with a button to copy it into a message |
| Dashboard | Assignments and conflicts for each week, midweek and weekend side by side |
| Meeting Attendance | Attendance by month for the service year, with averages |
| Meeting Attendance - Averages by Month | Each month's averages, meetings and totals |
| Meeting Attendance - Trends | A line chart of the attendance at each meeting |
| Public Talk Report | The list of public talks, a summary and an annual review |
| Public Talk Report by Category | The public talks, grouped by category |
| Congregation Report | Congregations, their speakers, or the speakers for chosen talk numbers |
| Publishers Assignments | What each publisher can be assigned |
| Brothers Assignments | The brothers, with a tick for each standard duty they can be given |
| Field Service Groups | A card for each group, with its overseer, assistant and members |
| Field Ministry Arrangements | The usual meetings for field service |
| Sample - All Blocks, Sample - Expressions, Sample - Home and Away Talks | Examples to explore and learn from |


### The Worksheet report

It follows the Meeting Editor's **Selected worksheets** and starts each sheet on a new page. Each part has a box for notes, with your chairman's notes (or the speaker's notes and pictures) already at the top. Student items have boxes for points for commendation and for development. A classroom sheet is only printed when the week has a counsellor for that class.

Tick **Memorial** to print a sheet for a week with a Memorial, a Bethel speaker, a videoconference assembly or convention, or another special event.

### Changing the words on the assignment slips

The sentences above and below the details on a **Student Assignment Slip** are two labels, **SlipReminder** and **SlipUnable**. Change them in **Tools \> Labels...**. To change the layout, save a copy of the report.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Tutorial: Your First Reports](<report-builder-tutorial>)
* Next topic: [Blocks](<report-builder-blocks>)