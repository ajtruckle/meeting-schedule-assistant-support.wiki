# The Window

The window has two sides. The left side holds the list of saved reports, the list of blocks in the open report, and the **Properties and Snippets** panel. The right side shows the **preview** of the report. **View \> Swap Sides** puts the lists on the other side. You can drag the splitter bars to change the sizes.

![overview.png	Report Builder window with saved reports and blocks lists on the left and a live preview of headings and text on the right.](<lib/rb-window-overview.png>)

**Figure 270. The Report Builder window.**

## The menu bar

**Report** (new, open, save, copy, rename, delete, import, export, open containing folder, snippets), **Edit** (undo, redo, cut, copy, paste, paste inside, copy appearance, paste appearance, select all), **Block** (add, edit, duplicate, group, remove, move), **View** and **Tools**. **Report \> Snippets...** shows the panel's Snippets tab.

## Saved Reports

A list of your saved reports with a toolbar above it.

| **Button** | **What it does** |
| --- | --- |
| New | Starts an empty report |
| Open | Opens the selected report (double-clicking a report in the list does the same) |
| Close | Closes the open report |
| Save | Saves the open report |
| Save As | Saves it under another name |
| Copy | Makes a copy of the selected saved report. |
| Rename | Renames the selected report |
| Delete | Deletes the selected report (you are asked to confirm) If the Meeting Editor or the Report Viewer was showing that report, it shows the first report in the list instead. |
| Import | Loads a report file (\*.msarb) from anywhere, for example one a friend sent you, and saves it in your list |
| Export | Saves the selected report to a file you choose, to share it |


**Report \> Open Containing Folder** opens the folder where your reports are kept in File Explorer. If the open report has been saved, its file (\*.msarb) is selected. This is handy for backing up a report or sending it by email, but use **Import** and **Export** to bring reports in and out, so they are checked.

If you leave a report with unsaved changes (with New, Open, Import or Close, or by closing the window), you are asked whether to save them.

**Large toolbar** – the toolbar across the top of the window gives quick access to the report commands, Undo, Redo, Cut, Copy and Paste, the block commands, Parameters and Parameter Values. Hover over a button to see its name. If the window is narrow, the buttons wrap onto another row.

## Blocks

Below the reports is the **blocks list**: the report as an outline. The first row is always the **Report** row, which holds the settings of the whole report. Under it come your blocks in the order they appear in the report. A block that can hold other blocks (Records, Paragraph, Columns, Column, Group) has an arrow to open and close it, and the list remembers which are closed.

Each row shows the block's icon, its type, and a short grey summary, for example the heading text, the source of a Records block, or the name of a snippet. A Paragraph or Table shows its first piece or column and how many there are, for example *Date (4)*. A Field or Text that uses an [Expressions](<report-builder-expressions>) shows **=** and the start of the expression. To see everything about a block, select it and look at the **Properties** tab below the list.

To edit the blocks of a [Snippet](<report-builder-block-snippet>), double-click it and click **Edit snippet definition**. The item opens in its own window, so this blocks list always shows the whole report.

Hover over a row and a thin outline appears round the block that holds it (a Group, Records, Paragraph, Columns, If and so on). An If and its Else are outlined together. It is only a visual aid and is hidden while you drag a block. The Add menus now list **If** and **Else**; **Else** is greyed unless the selected block is an If without an Else.

### The blocks toolbar

| **Button** | **What it does** |
| --- | --- |
| Add after | Opens a menu of block types and adds the new block after the selected one |
| Add inside | Adds the new block inside the selected block (only for blocks that can hold others) |
| Edit | Opens the block's editor (double-click or Enter does the same) |
| Duplicate | Makes a copy of the block, with everything inside it |
| Remove | Removes the block, with everything inside it |
| Up / Down | Moves the block up or down among its neighbours |
| Parameters | Opens the report's parameters (the same as View \> Parameters...) |
| Parameter Values | Asks the report's questions again and remakes the preview (greyed out when the report has no parameters) |


Choices that are not allowed at that place are greyed out. For example a **Field** or **Table** can only go inside a **Records** block. The same commands are on the right-click menu and on the **...** button that appears on the selected row. The right-click menu also has **Add before**, **Group selected blocks**, **Ungroup**, **Make snippet...** and, on a Snippet block, **Convert to blocks**. See [Snippet](<report-builder-block-snippet>).

### Moving blocks

Use Up and Down, or drag a block to a new place. While dragging, a line shows where the block will land: a line above or below a row means before or after it, a frame around a row means *inside* it. A block that cannot go there gives a message when you let go. Press **Esc** to cancel a drag.

You can also drag a [snippet](<report-builder-block-snippet>) from the **Library** tab onto the blocks list. It works the same way: the line or frame shows where the use will go, the pointer shows a no-entry sign where it cannot go, and **Esc** cancels. See [The Snippets tab](<report-builder-window#\_Snippets>).

### Selecting several blocks

Click a block, then **Shift+click** another block with the same parent (or use **Shift+Up / Shift+Down**) to select a run of blocks. With a run selected, **Group selected blocks** (right-click menu) puts them into a new Group. **Ungroup** takes a Group apart again, keeping the blocks that were inside it.

### Finding a block

![Image](<lib/rb-window-find-bar.png>)

*Figure 271. The find bar. The filter button limits Find to blocks shown in the preview.*

**Finding a block.** The bar above the blocks list finds a block by what is in it. Type some words and the list jumps to the first block that holds them: its row is selected, any collapsed block around it opens, and the preview marks it and scrolls to it. The list is not filtered, so you still see the whole report. Next to the box, **"2 of 5"** says which match you are on and how many there are, and **0 of 0** means nothing holds those words. The bar is switched off while no report is open. Use the **Next** and **Previous** buttons, or **Enter** and **Shift+Enter** in the box, to move between the matches. After the last match it goes round to the first. The matches count again when the report changes, for example after an edit or an **Undo**. Press **Ctrl+F** in the blocks list to go to the box, and **Esc** in the box to clear it and go back to the list.

The same bar is above the blocks list in the [Snippet definition window](<report-builder-block-snippet#\_Snippet\_Definition\_Window>), where it searches the blocks of the item being edited. There, **only blocks shown in the preview** counts the item's blocks as they appear in the item's first use in the report; an item that is not used anywhere has nothing in the preview, so nothing is found while the button is on. The button starts off each time the window opens.

Find ignores capital letters. It looks at the block's type, the summary shown in its row, its Id and the text it holds: the text of a **Heading**, **Text** or **Comment**; a **Field**'s field name and its text before and after; expressions; the values of an **If** condition; the headings of a **Table**'s columns; and, for a Library item, the item's name and the values you filled in. In the main list a use of a Library item is found by the item's name and its values; the blocks inside the item are found in the Library item window.

**Only blocks shown in the preview.** The filter button to the left of the "2 of 5" turns this on (it looks pressed while it is on). Some blocks put nothing on the page, for example an **If** whose condition is false for the values you have chosen, or one that depends on a special event the weeks shown do not have. Find normally still finds them, so **Next** can seem to do nothing because there is nothing to mark in the preview. With the button on, Find only counts blocks that have output in the preview now, and the "x of y" counts only those, so **Next** always marks something. Click the button again to find every block. The count is worked out again each time the preview refreshes, so changing a parameter so that an **If** becomes true adds its blocks to the count. The button is off each time you open the Report Builder; it is not remembered.

Find cannot see values that only exist when the report runs, such as a publisher's name or a talk title from the database. To find the block that shows one, click it in the preview (the list selects it), or search for the field name instead.

### Keys

| **Key** | **Action** |
| --- | --- |
| Ctrl+F | Go to the find bar above the blocks list (Esc in the bar clears it and returns to the list) |
| Enter | Edit the selected block |
| Delete | Remove the selected block |
| Alt+Up / Alt+Down | Move the block up or down |
| Left / Right arrow | Close or open a block that holds others |


## The Properties and Snippets panel

The **Snippets** tab lists the report's [snippets](<report-builder-block-snippet>), with the number of variables and uses of each. When you select a Snippet block in the blocks list, its item is selected here too, and the text to the right of the buttons says which use it is, for example *Instance 2 of 5*.

### Properties

The **Properties** tab lists everything about the selected block: its type, its Id (for example *b17*), its own settings, and an **Appearance** group with the look the block sets itself. The look it takes from the blocks around it is not listed. You cannot change anything here. Click **Edit**, double-click a row or press Enter to open the block's editor.

When you select a run of blocks with Shift, the tab only shows how many blocks are selected.

![Properties tab for a Library item block, listing its item name, number of uses and the value given to each input.](<lib/rb-panel-properties.png>)

*Figure 272. The Properties tab for Snippet block.*

For a Snippet block, the tab shows the snippet's name and how many instances it has. **Values for this instance** lists each variable and the value this instance gives it.

Colours are shown with a small sample of the colour beside the name or code.

### Snippets

Snippets tab: lists the report's [snippets](<report-builder-block-snippet>), your library and the built-in snippets. **Instances** shows how often this report uses each. The text beside the buttons reads, for example, *Instance 2 of 5*.

Empty list: If the report has no snippets yet, the list says how to make one.

![Library tab listing library items with their input and use counts, and buttons to place, find, edit, rename and delete.](<lib/rb-panel-snippets.png>)

*Figure 273. The Library tab.*

| **Button** | **What it does** |
| --- | --- |
| Place | Adds a use of the selected item after the selected block (or drag the item onto the blocks list to choose the spot). If the item has inputs, its window opens so you can fill them in |
| Next Instance | Selects the next place where the selected item is used, in the blocks list. Blocks that hold it are opened. After the last use it goes back to the first. Greyed out when the item is not used |
| Edit | Opens the [Snippet Definition](<report-builder-block-snippet#\_Snippet\_Definition\_Window>) window for the selected item (double-clicking the item, or Enter, does the same) |
| Rename | Renames the item; every use follows |
| Duplicate | Makes a copy named "Name (2)" |
| Delete | Deletes the item. This is not allowed while the item is used: use **Next Use** to find its uses, then **Convert to blocks** on each one |


**Placing by dragging.** Each item in the list has a small grip (a column of dots) to the left of its name. Press on an item and drag it onto the blocks list. A line above or below a row means before or after that block, and a frame around a row means inside it. Where the item cannot go, for example inside a Paragraph or Columns block, the pointer shows a no-entry sign and you get a message when you let go. Letting go does the same as **Place** at that spot: the use is added in one step that **Undo** takes back, and if the item has inputs, its window opens so you can fill them in. Drop an item below the last row to add it at the end, or just under the **Report** row to add it first. Press **Esc** to cancel. A short click on an item still just selects it, and double-clicking still edits it.

If the report has no library items yet, the list says how to make one.

## The preview

* The preview shows the finished report. It refreshes by itself every time you change something, and stays at the place you were looking at. Right-click in the preview to print, export to HTML or PDF, or change the PDF settings. **F5** refreshes it.
* A dashed line with the next page's number shows where each printed page starts; where you set a page break, the line runs through the middle of the grey band. The lines are a guide at 100 % scale: printing at another scale, or the printer's own handling of the last lines of a page, can move a break by a line or two. They are never printed.

### Seeing the script

**View \> Script Editor** opens the [script editor](<msa-advanced-editor>) beside the builder with the files behind the report:

| **Tab** | **What it shows** |
| --- | --- |
| Report.xsl | The XSLT that the builder has written from your blocks |
| Report.css | The style sheet |
| *name*.msarb | The saved report file (only once the report has been saved) |
| ReportData.xml | The data the preview was made from |


The files are read-only: they are for the curious and for checking. They follow the builder: change a block and the XSL and CSS update in the editor, and the tab you are looking at stays selected. The .msarb tab shows the report as last saved, so it changes when you save, rename or open another report. Choosing **View \> Script Editor** again goes to the open editor. Closing the builder closes the editor too.

## Finding a block from the preview

You can use the preview to find a block in the blocks list.

* **Click** any part of the preview to select the block that drew it. The blocks list scrolls to that block and highlights it. If you click inside a Group, Columns, If or Records block, the innermost block under the pointer is selected, so click the text itself to select a Field or Text block, or click its margin to select the container.
* **Double-click** the same place to open that block's editor, as if you had double-clicked it in the blocks list.

This is useful in a long report such as the S-140, where the list has hundreds of rows. Selecting a block by clicking in the preview does not move the preview, so the page stays where you are looking.

A block inside a Records block appears once for every record. Clicking any copy selects the same block in the list.

To find a block by what it says instead, use the find bar above the blocks list: see [Blocks](<report-builder-window#\_finding\_a\_block>).

The selected block has a blue outline in the preview. A small tab on the outline names the type of block; for a Records block it also names the source, and for a snippet the snippet. The outline and tab are never printed.

## The View menu

* **Swap Sides** moves the lists to the other side of the window.
* **Script Editor** opens the script editor with the report's XSL, CSS, .msarb and data files (read-only). See [Seeing the script](<report-builder-window#\_seeing\_the\_script>).
* **Properties and Snippets** shows or hides the panel under the blocks list.
* **Parameters...** opens the list of the report's parameters, where you add, change or remove them. See [Parameters and placeholders](<report-builder-parameters>).
* **Parameter Values...** asks the questions of a report that has parameters (greyed out when the report has none). See [Parameters and placeholders](<report-builder-parameters>).

- **Large Toolbar** shows or hides the toolbar across the top of the window.
- **Display Options...** changes settings for the preview, such as the material shown, assignment slips, selected worksheets, date and time, and page breaks. It lists only the settings the report uses, and is greyed out when there are none. They start as set in the Meeting Editor and Report Viewer. Your changes apply to this preview only and are not saved to those settings. **Reset** puts the starting values back.
- **Weeks in the Meeting Editor** and **the current workbook period** (named by its months and year) choose which weeks the preview uses for a report whose date range is {editorFrom} to {editorTo}. The first is only listed when the builder was opened from the Meeting Editor.

## The Tools menu: Labels

**Tools \> Labels...** opens the Labels window (the labels manager). A label is a word or phrase, such as *Chairman* or *Main Hall*, that MSA holds in many languages, so a report prints in each user's language.

In this window you can:

* find a label by typing part of it, or by choosing a group,
* change the wording of a built-in label, or put it back,
* add and delete your own labels.

![Labels window with a filter and group list, a table of labels on the left, and the selected label's text in each language on the right.](<lib/rb-labels-window.png>)

*Figure 274. Finding a label and editing its text in each language.*

**OK** saves your changes and **Cancel** throws them away. See [The Labels window](<report-builder-labels>).

***

## Where reports are kept

Each report is one .msarb file in the Report Builder folder inside MSA's data folder. These files are part of MSA's backups. Several sample reports come with MSA and are a good way to see what each block does:

**Built-in reports**

* **Brothers Assignments**: the brothers A to Z, with a tick for each standard duty they can be given.
* **Congregation Report**: congregations, their speakers, or the speakers for chosen talk numbers, as set in the Congregations tab's Setup.
* **Dashboard**: assignments and conflicts for each week, midweek and weekend side by side.
* **Field Ministry Arrangements**: the usual meetings for field service.
* **Field Service Groups**: a card for each group, with its overseer, assistant and members.
* **Meeting Attendance**: attendance by month for the service year, with averages.
* **Meeting Attendance - Averages by Month**: each month's averages, meetings and totals.
* **Meeting Attendance - Trends**: a line chart of the attendance at each meeting.
* **Public Talk Report**: the list of public talks, a summary and an annual review.
* **Publishers Assignments**: what each publisher can be assigned, for midweek, weekend and duties.
* **Workbook S-140 Full**, **Midweek** and **Weekend**
* **Worksheet**: the meeting worksheets. It prints the chairman's worksheet, the auxiliary classroom counsellor worksheets and the weekend meeting worksheet, following the Meeting Editor's **Selected worksheets**. Each sheet starts on a new page. Parts have a notes box with your chairman's notes (or the speaker's notes and pictures) at the top, and student items have boxes for points for commendation and for development. A classroom sheet is only printed when the week has a counsellor for that class. The Memorial sheet and special event cards are not in this report yet.

**Samples**: All Blocks, Databases, Expressions, Field Ministry Meetings, Home and Away Talks, Midweek Programme.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Next topic: [Blocks](<report-builder-blocks>)