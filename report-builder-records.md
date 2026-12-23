# Records

A **Records** block chooses *which information* the report uses, then repeats the blocks inside it **once for every record**. Think of it as "for each week in this period, do this". The Records editor has these parts.

![Records window with Midweek meetings as the source and the date range taken from parameters.](<lib/rb-block-record.png>)

*Figure 283. Choosing which records the report includes.*

## Source

Choose where the information comes from:

* **Midweek meetings**: one record for each week (the whole meeting: chairman, talks, students, prayers and so on).
* **Midweek parts**: one record for each programme item that is not a student item (songs, comments, talks, Living as Christians parts, Congregation Bible Study).
* **Student items**: one record for each Bible reading, student item, discussion with video and What Would You Say? item, per class.
* **Announcements**: one record for each opening or closing announcement of a midweek meeting.
* **Weekend meetings**: one record for each week with a weekend meeting (chairman, speaker, talk, Watchtower Study and so on).

- **Weekend parts**: one record for each song, talk and study in the weekend meeting, with its times.

* **Away talks**: one record for each talk given away (speaker from the congregation, time, congregation visited).
* **Public talks**: one record for each talk in the public talks list, with how often it has been heard.
* **Congregations**: one record for each congregation.
* **Speakers**: one record for each visiting speaker.
* **Speaker talks**: one record for each talk a speaker can give.
* **Meeting attendance**: one record for each meeting attendance entry of your own congregation.
* **Attendance by month**: one record for each month, with the average attendance.
* **Publishers**: one record for each publisher.
* **Field service groups**: one record for each field service group.
* **Field ministry meetings**: one record for each field ministry meeting arrangement.

- **Meetings For Field Service**: for each week, one record for each field service meeting on each day (and one for a day with none).

* **Special events**: one record for each special event.
* **Reminders**: one record for each reminder.
* **Backup log**: one record for each backup MSA has made.

The fields you can use are listed in [Sources and Fields](<report-builder-sources-and-field>).

If you change the source of a block that already uses fields the new source does not have (columns, fields, filters, sort orders), you are told which will be removed and can say Yes or No.

## Name and Totals only

Give a Records block a **Name** if you want to count or add up its records elsewhere in the report, for example weeks. The name is optional. It uses letters (A-Z), digits and \_, and starts with a letter. It cannot be the name of a parameter, a built-in value, a Repeat block round it or another Records block. A duplicated Records block has no name.

Tick **Totals only** for a Records block that is there only to be counted or added up. It reads its records as usual, using its date range, link, filters and sort order, but neither it nor the blocks inside it print.

## Date range

Which weeks to include. Choose one:

| **Choice** | **Meaning** |
| --- | --- |
| **All dates** | Every week MSA has |
| **Last N months** | The N months up to this week |
| **Next N months** | N months starting this week |
| **From ... to ...** | Two fixed dates you pick |
| **Period** | This / last / next **service year** (1 September to 31 August) or this / last / next calendar **year** |
| **From year ... for N years** | N calendar years starting with the year you enter |
| **Parameters** | A From and a To value, each one a Date parameter of the report, {today} or a Meeting Editor week; a blank one leaves that end open |
| **Parameters, with {editorFrom} and {editorTo}** | The weeks chosen in the Meeting Editor (see below) |


"Last", "next" and "Period" are worked out from today's date every time the report runs, so a saved report never goes out of date. A start date is moved back to the Monday of its week.

The date range only applies to sources whose records belong to a week: **Midweek meetings**, **Midweek parts**, **Weekend meetings, Weekend parts**, **Away talks**, **Meetings For Field Service**, **Meeting attendance**, **Special events**, **Reminders,** **Backup log, Student items** and&nbsp; **Announcements**. The other sources (Public talks, Congregations, Speakers, Speaker talks, Attendance by month, Publishers, Field service groups and Field ministry meetings) always list every record and ignore the date range.

**Parameters** can always be chosen, even when the report has no Date parameters. With **Parameters**, the person running the report chooses the dates (see [Parameters and placeholders](<report-builder-parameters>)). If both are blank, every week is used. Weeks before the From date or after the To date are left out. A Records block inside another one that is linked to it follows the outer block's range.

When a report is shown on the Meeting Editor's Report Builder tab, it can show just the weeks the editor is set to show. Choose **Parameters**, then pick **{editorFrom}** for **From** and **{editorTo}** for **To**. You must pick both.

The weeks come from the editor's **Display Options** button (the Report Builder tab uses only these two items):

| **Editor setting** | **The report shows** |
| --- | --- |
| **Current week** ticked | Only the week selected in the editor |
| **Weeks to Include**, all weeks | Every week in the editor |
| **Weeks to Include**, some weeks ticked | Just those weeks, even if they are not next to each other |
| Nothing ticked | No weeks |


You are not asked for these dates when the report runs. Outside the Meeting Editor (for example in the Report Builder's own preview) there are no editor weeks, so the range is open and every week is used.

## Sort

A list of fields and a direction (**ascending** or **descending**). The first row is the main sort; later rows break ties. Use **Add**, **Remove**, **Move Up** and **Move Down** to build the list; the **Del** key also removes the selected row. With no sort rows, records come in the order MSA reads them (normally by date).

Number fields (such as Talk number) sort by their value, so talk 20 comes before talk 100. Date and Time fields sort by date and time. Text fields sort alphabetically, ignoring capital letters. Empty values come first when ascending.

### Letting the user choose the sort order

The **Field** and **Order** lists can also hold a value in braces, such as {talkSortBy}, instead of a fixed field or order. The report then sorts by whatever that value says each time it runs.

* A report shown on the **Public Talks** tab can use {talkSortBy} for the field and {talkSortOrder} for the order, so it follows that tab's **Setup** window.
* A report shown on the **Congregations** tab can use {congSortBy} and {congSortOrder} in the same way.
* A Text or Choice parameter of your own works too. For a field, its value is the name of the field as you see it in the Field list. For the order, use a Choice parameter with ascending and descending.

If the value doesn't name a field, that sort is left out.

## Group by

**Group by** is on the **Sort** tab. Leave it on **None** to repeat the blocks inside once for every record. Choose a field and the blocks repeat once for each **different value** of that field instead, so you can have a heading for each category, or a line for each field service group.

A field shown directly in a grouped block is the value from the group's first record.

### Listing the records of each group

Add a Records block **inside** the grouped one. It starts with the same source, linked on the group's field, so it lists exactly the records of each group. The outer block's filters and date range apply to it too, and you can give it filters and a sort of its own.

**Example, public talks by category:**

1. Add a **Records** block and choose **Public talks**.
1. On the **Sort** tab, sort by **Category**, then set **Group by** to **Category**.
1. Inside it, add a **Heading**. Tick **Expression** and enter Category.
1. Inside the same Records block, below the Heading, add a second **Records** block. Sort it by Talk number.
1. Inside the second block, add the fields you want for each talk.

### Good to know

* The order of work is: date range, filters, sort, group, **Limit to**. So Limit to 5 gives the first 5 groups, each complete.
* Groups come in the order their first record comes after sorting. For groups from A to Z, sort by the Group by field.
* Records with nothing in the field form a group of their own. To leave them out, add a filter on the field: **does not equal** (or **\!=**), with the value left empty.
* **Page break after every ... records** counts groups, as does an If block that tests for the first or last record.
* A **Table** directly inside a grouped block has one line for each group. For a table for each group, put the Table inside the second Records block.
* Groups can be placed inside groups: give the inner Records block a Group by of its own.
* If you change the outer block's Group by to another field, the lists inside it follow.

## Filter

Filters keep only the records you want. The Filter tab is a list of **conditions**. Each condition has a **Field**, a **Test** and a **Value**.

Add conditions with **Add** and take them away with **Remove** or the **Del** key. Every row after the first starts with **and** or **or**:

* **and**: both conditions must be true,
* **or**: either may be true.

**and** is stronger than **or**. Read the list like a sentence, where each **or** starts a new set of "and" conditions. For example:

Chairman contains Smith

or&nbsp; Opening prayer contains Smith

shows weeks where Smith is chairman or gives the opening prayer. And

Week \>= (a start date)

and Chairman = (empty)

shows weeks from that date that have no chairman.

### is one of

Shows a record when the field is one of the items in a list. It is offered for text and number fields.

* Type the items with a semicolon between them, for example 3; 12; 57.
* Or press **{ }** and pick a list. A report shown on the **Congregations** tab is offered {congList} (the congregations ticked in Setup) for text fields and {congTalkList} (the talk numbers chosen in Setup) for number fields.

The whole value has to match, so 1 does not match talk 10. Capital letters don't matter. If the list is empty, every record is shown.

### Filtering on an expression

A filter normally tests one field. It can also test what an expression gives.

1. Open the Records block and go to the **Filter** tab.
1. Click **Add**, open the Field list and choose **Expression...** at the bottom.
1. Enter the expression, click OK, then choose the test and the value as usual.

The expression is worked out for each record. It can use:

* the fields of the record
* named Records blocks round this block
* named Records blocks inside this block, counted for that record

It cannot use Count or Row of the block being filtered, because its records are not known until the filter has finished.

**Example: only the weeks that have a second Living part**

1. Inside the Records block for the weeks, add another Records block: source Midweek Parts, linked on Week, filtered to the second Living part, **Name** second, **Totals only** ticked.
1. On the Filter tab of the weeks block, add a filter: **Expression...** Count("second"), test \>, value 0.

Weeks without a second Living part are left out of the report.

### Tests

The tests offered depend on the kind of field:

| **Field kind** | **Tests** |
| --- | --- |
| Text (names, themes...) | equals, does not equal, contains, does not contain, starts with, ends with |
| Number (talk number) | \= \!= \< \<= \> \>= |
| Date (Week, Meeting date) | the same symbols, with a date picker for the value |
| Time (Meeting time) | the same symbols, with a time picker |
| Yes / No (Confirmed, Symposium, Local, Serving, Can chairman...) | equals Yes or No |


Matching of text is not case sensitive. A name field can hold several names ("Smith, John, Jones, Peter" for a part with two helpers), so **contains** is usually the test you want when looking for a person.

### Item kind

For the **Item kind** field, **Value** is a drop-down list of the known values: **reading**, **student**, **discussion** and **wwys**. You can also type a value, for example part of one for use with **contains**.

### Empty and not empty

To find records where a field is empty, use **equals** (or =) and leave the value empty. To find records where it has a value, use **does not equal** (or \!=) and leave the value empty. For dates and times, untick the picker's box to leave it empty.

### Using a parameter as the value

A filter's value can be a **parameter**, so the person running the report chooses the name. Click the **{ }** button next to the value and pick one: it shows as {name}. Choose it again to go back to typing a value. If the parameter is empty (for example a Choice left blank), the filter is skipped, so every record passes. See [Parameters and placeholders](<report-builder-parameters>).

For a text field the same menu also offers {congregationName}, so **Congregation equals {congregationName}** shows only your own congregation, without asking any question.

Some fields have a fixed set of words that MSA shows in your language: **Gender**, **Appointed**, **Serving**, **Meeting type**, a backup's **Type** and **Mode**, and the day fields. For these the Test is **equals** or **not equals**, and you pick the Value from the drop-down list (or type it).

The value is saved independently of the language, so a report filtered on **Female** or **Thursday** shows the same records when MSA runs in another language, and the value is displayed in that language.

An [expression](<report-builder-expressions>) on one of these fields works on the word as it is shown, so its result changes with the language. For a report that will be used in more than one language, filter on the field itself.

## Records inside Records (nested)

A Records block can be put **inside another Records block**. For every outer record the inner block shows only the records that **match** it. The commonest use is **Weekend meetings** (outer) with **Away talks** (inner): each week shows its own away talks. Other useful pairs:

The editor of an inner Records block has a **Link** group:

* **Outer record field**: a field of the outer source (for example Week),
* **This record field**: a field of this block's source (for example Week).

| **Outer source** | **Inner source** | **Link (outer = inner)** |
| --- | --- | --- |
| Congregations | Speakers | Name = Congregation |
| Speakers | Speaker talks | Speaker key = Speaker key |
| Public talks | Speaker talks | Talk number = Talk number |
| Field service groups | Publishers | Name = Group |
| Midweek meetings | Student items | Next week = Week |


A block linked on **Next week** finds the following week even when it is after the end of the date range.

Records are shown where the two values are equal. The suggested link is **Week = Week**. Choose **(Not linked)** to show *all* of the inner block's records under every outer record.

Good to know:

* With a link set, the inner block's own **Date range** is greyed out: it follows the outer block. Its Sort and Filter still apply.

- If the outer record has no matching inner records, the inner block shows its "no rows" message for that week only, if **Show a message when there are no records** is ticked (a Table always shows it).

* Fields inside the inner block read the **inner** source. Fields of the outer record cannot be used inside the inner block.

## What goes inside a Records block

Anything that shows data: **Table**, **Field**, **Paragraph**, **Columns**, **Group**, and also **Heading**, **Text**, **Separator** and **If / Else** (repeated for every record, which is handy for a line between records). Placeholders such as {row} can be used inside a Records block (see [Parameters and placeholders](<report-builder-parameters>)).

If there are no records, the block shows nothing. To show a message instead, tick **Show a message when there are no records** on the **Records** tab. A **Table** inside the block always shows its own "no rows" message.

On the **Records** tab, **Page break \> After every ... records** starts a new page after that many records. Choose **None**, **1** to **4**, or **Meeting Editor setting** to follow the page break setting used by the Meeting Editor.

## Appearance tab

The Records block has an **Appearance** tab. Settings here (font, colours and so on) apply to everything inside the block unless a block inside changes them. See [Appearance](<report-builder-appearance>).

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Repeat](<report-builder-repeat>)
* Next topic: [Table](<report-builder-block-table>)