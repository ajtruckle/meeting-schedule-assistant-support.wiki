# Testing

Thank you for testing. This page lists things worth trying and what to tell the developer.

## Before you start

* Use the three sample reports as a guide: **Sample - All Blocks**, **Sample - Expressions** and **Sample - Home and Away Talks**. They are in your Saved Reports list and are read only. Open one, change things, and use **Save As** to keep your changes under another name. (If a sample is missing, use **Import** to load the .msarb file you were sent.)

- If the **Preview** shows placeholders such as {today} as typed instead of the date, the program's report generator file is out of date. Ask the developer for the latest copy.

## Things to try

**Basics**

* Make a new report: Heading, Text with Printed on {today}, Separator.
* Open and save; close and reopen; Save As; Copy; Rename; Delete; Export then Import.
* Edit a block, press Cancel, check nothing changed. Add a block and Cancel, check it is removed.

**Records and tables**

* Records on each of the three sources, with a Table inside. Try each date range choice.
* Sort by two fields. Filter with and and or. Filter for an empty value.
* Nested Records: Weekend meetings with Away talks inside, linked on Week. Try (Not linked).
* Change a Records block's source after adding columns: check the warning appears.

**Layout**

* Field with Before / After text, and a custom date format.
* Paragraph with several pieces and different "Between pieces" text.
* Columns with different widths, a Records block inside a column.
* Group selected blocks, then Ungroup.
* Move blocks with the buttons, with Alt+Up / Alt+Down, and by dragging.

**Appearance**

* Change the report font on the Report row; check blocks follow.
* Give a Group a colour and a bold setting; switch bold off for one block inside.
* Check light and dark colours (MSA in dark mode, and the preview).
* Banner on a Heading.

**Placeholders and parameters**

* {today} in a Text, a Heading and a Field's Before.
* {row} and {rows} inside Records, and inside a nested Records.
* {{today}} shows {today}; a misspelt placeholder stays as typed.
* Add parameters of each type on the Report row; use {name} in text; use **View \> Parameter Values...**.
* Dark mode: the **{ }** menu and the parameter windows.

**If and Else**

* Records with an If inside: Row = Not last, holding a Separator. Check there is no line after the last record.
* Row = First, Odd and Even; add an Else and check each record shows one or the other.
* A Condition on a field and on a parameter; and / or groups.
* An If outside Records: Row offers only Any; Field offers only parameters and {today}.
* Else: greyed in the Add menu except inside an If without one; cannot be dragged out of its If; Duplicate is greyed on it.
* Hover a Group, a Records block, and an If with an Else: check the outline, light and dark.

**Expressions**

* Open **Sample - Expressions**; use **View \> Parameter Values...** and type another name.
* A Field with **Expression** ticked, and a Text of the kind **Expression**. Try each function once.
* In the Expression window, click inside functions placed inside each other, inside quoted text, and in a function you have not finished typing: check the **Help**.
* Type mistakes (a missing bracket or quote, an unknown name): check the message.
* An If condition with **Expression...**: a number result offers number tests. Open the If and press OK: the condition stays. **Cancel** in the Expression window changes nothing.

## Known limits (not bugs)

* {start} and {end} outside a Records block show a sample range.
* Songs show numbers, not titles.
* Special-event and circuit-visit weeks are listed like normal weeks.
* Column widths are not checked: widths that add up to more than 100 % overflow.
* Paper size is set in PDF settings, not on the Report row.
* Placeholder names are English.

## What is coming

* Running a report from other editors (with the parameter questions beside the report).
* More fields (for example the individual students and assistants of each part).

## What to tell the developer

For anything that looks wrong, please send:

* what you did, step by step, and what you expected,
* what happened instead (a screenshot of the window and the Preview helps),
* the report: **Export** it from the Saved Reports toolbar and send the .msarb file,
* whether MSA was in light or dark appearance, and the screen scaling if the window looked cramped.

*This help is kept up to date as the Report Builder changes. Ask for the latest copy before a new round of testing.*

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Sources and Fields](<report-builder-sources-and-field>)
* Next topic: [Window](<report-builder-window>)