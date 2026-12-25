# Expressions

Sometimes the value you want isn't stored anywhere. It has to be worked out: a name in capitals, the number of talks in a list, or the date a week from now. That is what an **expression** is for. If you have used a formula in a spreadsheet, you will feel at home.

For example, Upper(chairman) shows the chairman's name in capitals. **Upper** is a **function**: it takes what is in the brackets and gives something back.

You don't have to remember any of this. The Expression window lists everything, explains it, and shows you the result as you type.

## Where you can use one

| **Place** | **How** |
| --- | --- |
| [Field](<report-builder-block-field>) or [Heading](<report-builder-block-heading>) block | Tick **Expression** |
| [Text](<report-builder-block-text>) block | Set **Show** to **Expression** |
| [If](<report-builder-block-if>) condition, or a Records [filter](<report-builder-records>) | Choose **Expression...** in the **Field** list |
| [Chart](<report-builder-block-chart>) label or series | Click **Expression...** |


In the blocks list a Field or Text with an expression shows **=** followed by the expression. Table columns cannot use expressions.

## The Expression window

![Expression window showing an expression, lists for inserting functions and values, help for the Upper function, and the result.](<lib/rb-expression-window.png>)

*Figure 296. Writing an expression and checking its result.*

Press **...** beside the expression. In an If or a filter, choosing **Expression...** opens the window.

* **Expression**: type here.
* **Insert**: opens a menu. Whatever you choose goes in at the cursor.

  * **Function**: if you have selected some text, it becomes the function's first value.
  * **Value**: a field, a parameter, {today}, a named Records block, the value of a [Repeat](<report-builder-repeat>) round the block, or (inside Records) {row} and {rows}.
  * **Label...**: opens the Labels window and puts in Label("Key").

* **Help panel** (with the information icon): click anywhere inside a function, or on its name, to see how it is written, which value the cursor is in, what the function does and what that part gives. The value the cursor is in, or the function's name, is shown bold and underlined. With functions inside functions, the help is for the innermost one round the cursor.
* A warning sign and a message appear while something is wrong. **OK** is only accepted when the expression is right.
* **Result**: what the expression gives for the **first record** of the source, using the parameters' starting values. {row} and {rows} therefore show 1 here. **(empty)** means there is nothing to show. The line is blank if the expression is not right yet, or there is no record to try it on. It is also blank for a count or total that depends on the record around it: look at the preview instead.

## How to write one

* An expression is one value or one function. You can put one function inside another, as in Upper(Left(Speaker, 3)). To show two things together, join them with **Concat**: Concat(Upper({customHost}), " ", Upper({congregationName})).

- There are no signs such as + or \&. Use **Add**, **Subtract** and **Concat**.
- **Fields** are typed as the Value list shows them (capital letters matter): Speaker, MeetingDate, chairman. They only work inside a Records block.
- **Parameters** and built-in values go in curly brackets: {name}, {today}, {row}, {rows}.
- **Fixed text** goes in double quotes: "Chairman: ". To show a double quote inside it, type it twice.
- **Whole numbers** are typed as they are: 7, -1.
- Values are separated by commas. Function names are always English; capital letters do not matter in them.
- An expression can be up to 500 characters long, with functions up to 10 deep.

## Functions

| **Function** | **Gives** |
| --- | --- |
| Upper(text) | The text in upper case |
| Lower(text) | The text in lower case |
| Proper(text) | Each word with a capital first letter |
| Trim(text) | The text without spaces at either end |
| Left(text, count) | That many characters from the start |
| Right(text, count) | That many characters from the end |
| Replace(text, find, with) | The text with every occurrence of *find* changed to *with* (capital letters must match) |
| Concat(value, value, ...) | &#50; to 10 values joined together |
| IfEmpty(value, otherwise) | The value, or *otherwise* when the value is empty or only spaces |
| Length(text) | The number of characters |
| Add(number, number) | The two whole numbers added |
| Subtract(number, number) | The first whole number less the second |
| FormatDate(date, format) | The date written with date codes (the codes are listed under [Field](<report-builder-block-field>)) |
| AddDays(date, days) | The date moved on by that many days (back with a minus) |
| Date(year, month, day) | A date made from three numbers |
| Label("Key") | The [Label](<report-builder-labels>) with that key, in the report language. The key must be typed in double quotes |
| Count({name}) | The number of records the named Records block has here |
| Row({name}) | The number of the current record in a named Records block round your block |
| Sum({name}, "Field") | A field added up over the records. Values that are not whole numbers are left out |
| Min({name}, "Field") | The smallest value of a field in the records |
| Max({name}, "Field") | The largest value of a field in the records |
| First({name}, "Field") | A field from the first record, in that block's sort order |
| Last({name}, "Field") | A field from the last record, in that block's sort order |
| Year(date) | The year of a date |
| Month(date) | The month of a date, 1 to 12 |


### Duplicate names

| **Function** | **What it gives** |
| --- | --- |
| Duplicates("midweek") | How many names are used more than once in the midweek meeting of the record's week |
| Duplicates("weekend") | The same, for the weekend meeting |
| DuplicateNames("midweek", ", ") | Those names, A to Z, with a comma and a space between them |
| DuplicateNames("weekend", ", ") | The same, for the weekend meeting |


These find the same names that **Highlight duplicate names** shows in red. They work whether highlighting is on or off.

They need a week to look at, so put them inside a Records block whose source has a **Week** field. Anywhere else they give nothing. The preview result in the Expression window is empty for them; run the report to see the answer.

**Example: a warning that only shows when there is something to warn about**

1. Inside your Records block, add an **If** block.
1. On its Condition tab, click **Add**. In the Field list choose **Expression...** (the last item).
1. Type Duplicates("midweek") and click OK.
1. Set the test to \> and the value to 0.
1. Inside the If, add a Field block with the expression DuplicateNames("midweek", ", ").

## Totals and counts

How many talks are in the list? What was the highest attendance? These functions look at *all* the records of a block, not just the current one.

First give that Records block a **Name**, for example weeks. Then write the name in curly brackets: Count({weeks}). When a function also needs a field, the field goes in quotes: Sum({meetings}, "InPerson"). You will find the names under **Insert \> Value**.

You can name a Records block that is round your block, or one beside your block at the same level or further out (before or after it, so a Header can show the count of a list further down). You cannot name a block that is inside another Records or Repeat block unless your block is inside it too. Row only works for a block round your block. For a linked block, only the records of the current outer record are counted.

A date from Min, Max, First or Last shows as year-month-day; use FormatDate to change it.

**Example, how many Living items each week has:** inside the Records block for the weeks, add a Records block for Midweek parts, linked on Week, **Name** living, **Totals only** ticked, filtered on *Assignment STARTS WITH living*. Below it, add a Text block with the expression Count({living}).

### Counting and adding up a group

Inside a Records block that has **Group by** set, the name {groupRows} stands for the records of the current group:

* Count({groupRows}) is how many records the group has.
* Sum({groupRows}, "Total") adds up a field over the group.
* Min, Max, First and Last work in the same way.

Row({groupRows}) is not allowed.

## Dates

A date on its own, including the result of **AddDays** or **Date**, appears as year-month-day (2026-11-30). Put **FormatDate** round it to choose how it is written.

## When a result is empty

A function that is given a value it cannot use (for example a word where a number or date is needed, or month 13) gives an **empty** result. The report is still made.

## Examples

| **Expression** | **Result** |
| --- | --- |
| IfEmpty(Upper(chairman), "(no chairman yet)") | The chairman in capitals, or the note when nobody is assigned |
| Concat(FormatDate(MeetingDate, "%#d %B"), ": ", Speaker) | &#54; December: John Smith |
| FormatDate(Date(Year, Month, 1), "%B %Y") | November 2026 (source Attendance by month) |
| Upper(Label("MainHall")) | MAIN HALL (in the report language) |
| Concat(Label("Chairman"), ": ", chairman) | Chairman: John Smith |


The built-in report **Sample - Expressions** shows more.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Sources and Fields](<report-builder-sources-and-field>)
* Next topic: [Parameters and Placeholders](<report-builder-parameters>)