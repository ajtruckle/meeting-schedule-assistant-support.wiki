# Repeat

A **Repeat** block shows the blocks inside it once for each **pass**, and gives every pass a value you can use inside. It saves you building the same thing seven times, once for each day of the week, or once for each meeting on a day.

![Repeat window named meeting, counting from 1 to MaxPerDay, arranged one below the other.](<lib/rb-block-repeat.png>)

*Figure 281. Repeating blocks a set number of times.*

## How it works

* **Name**: a short name for the value, for example day. Inside the Repeat you write {day} to use the current value.
* **Count from / to / step**: the passes count from the first number to the second. **Step** is optional (the default is 1; the hint (default: 1) appears only when the step is something else); a negative step counts down, for example from 3 to 1 with a step of -1.
* **Each of these values**: instead of counting, type the values one on each line. There is one pass for each line.
* **Arrange**: **One below the other** shows the passes one after another, exactly as if you had written the blocks out several times. **Side by side** puts each pass in its own cell of equal width, and **Grid lines** draws lines between the cells.
* A Repeat shows at most 100 passes.

From, to and step can each be a number, a field of the [Records](<report-builder-records>) block round the Repeat (for example MaxPerDay), a {parameter}, the value of another Repeat round this one, or an [expression](<report-builder-expressions>). If **to** is empty, or the numbers are not whole numbers, there are no passes.

### Page breaks

These two settings are only available when **Arrange** is **One below the other**.

* **Page break after every**: starts a new page after every 1 to 10 passes, or uses the Meeting Editor's page break setting. There is never a page break after the last pass. Choose **None** for no page breaks.
* **Don't split a pass across two pages**: works with or without page breaks. When a page fills up, a pass that would be cut in half moves whole to the next page, so its heading and its text stay together. With **Page break after every** set to **None**, each page holds as many whole passes as fit. A pass taller than one page is still split.

In the preview, a dashed line with the next page's number shows where each printed page starts. Where there is a page break, the line runs through the middle of the grey band.

## Using the value

{day} works in:

* [Heading](<report-builder-block-heading>) and [Text](<report-builder-block-text>) blocks, and in the **Before** and **After** text of a Field.
* [Expressions](<report-builder-expressions>), where it is listed with the other values.
* A Records **filter value**, for example *Day number =* {day}. The same Records is then filtered again for every pass.
* An [If](<report-builder-block-if>) condition. A counting Repeat gives a number, so you get the number tests; a list of values gives text.

Press the **{ }** button in a block's window to see the Repeat names you can use there.

## Rules

* The name needs letters, digits and \_, and must start with a letter. It cannot be the name of a parameter, a built-in value (today, start, end, row, rows and so on) or another Repeat round it. Two Repeats side by side may use the same name.
* A Repeat can hold any block except a Table, a Column or an Else. A Table must sit straight inside a Records, so put the Records (with its Table) inside the Repeat.
* A Repeat cannot go inside a Paragraph, and cannot be placed straight inside a Columns block.
* Repeats can be put inside each other. Use a different name for each.
* **Padding** on a Repeat that is side by side is the space inside each cell. **Vertical alignment** works for side by side too.

## Examples

**A column for each day.** Add a Repeat named day, counting from 1 to 7, arranged **Side by side**. Inside it put one Records block, filtered *Day number =* {day}. The built-in report *Workbook S-140 Midweek* does this for the field service meetings.

**One block for each meeting of a day.** Add a Repeat named meeting, counting from 1 to MaxPerDay, arranged **One below the other**. Inside it, an If with the condition *Order =* {meeting}. *Workbook S-140 Midweek* does this too.

**A short list of values.** Add a Repeat named colour with the values Red, Green and Blue. Inside it add a Heading with the text {colour}: it shows three headings.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Chart](<report-builder-block-chart>)
* Next topic: [Records](<report-builder-records>)