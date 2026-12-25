# Records

A **Records** block fetches information from MSA and repeats the blocks inside it, once for each record. Read it as a sentence: "**for each** weekend meeting in these weeks, show…". The Records block is the first half. What you put inside it is the second.

If this is new to you, [Lesson 1 of the tutorial](<report-builder-tutorial-start>) shows it in action.

![Records window with Midweek meetings as the source and the date range taken from parameters.](<lib/rb-block-record.png>)

*Figure 284. Choosing which records the report includes.*

The **source** is at the top of the window, because everything else depends on it. The tabs below set the dates, the order, the filters and the look.

## Source: what kind of record

| **Source** | **One record for each…** | **Uses the date range** |
| --- | --- | --- |
| Midweek meetings | week, with the whole meeting: chairman, talks, students, prayers | Yes |
| Midweek parts | part of the midweek meeting that is not a student item | Yes |
| Student items | Bible reading, student item, discussion with video or What Would You Say? item, for each class | Yes |
| Assignment Slips | assignment slip | Yes |
| Announcements | opening or closing announcement of a midweek meeting | Yes |
| Weekend meetings | week with a weekend meeting | Yes |
| Weekend parts | song, talk or study in the weekend meeting, with its times | Yes |
| Away talks | talk given in another congregation | Yes |
| Meetings For Field Service | field service meeting on each day of each week | Yes |
| Public talks | talk in the public talks list, with how often it has been heard | No |
| Congregations | congregation | No |
| Speakers | visiting speaker | No |
| Speaker talks | talk that a speaker can give | No |
| Meeting attendance | meeting in your own congregation | Yes |
| Attendance by month | month, with the average attendance | No |
| Publishers | publisher | No |
| Field service groups | field service group | No |
| Field ministry meetings | meeting in the usual field service arrangements | No |
| Special events | special event | Yes |
| Reminders | reminder | Yes |
| Backup log | backup that MSA has made | Yes |


[Sources and Fields](<report-builder-sources-and-field>) lists what each one can show.

If you change the source later, blocks inside may use fields that the new source doesn't have. You are told, and can change your mind.

## Date range: which weeks

This is on the **Records** tab.

| **Choice** | **What you get** |
| --- | --- |
| **All dates** | Every week MSA has |
| **Weeks in the Meeting Editor** | The weeks you are working on. See below |
| **Last … months** | The months up to this week |
| **Next … months** | The months from this week |
| **From … to …** | Two fixed dates |
| **Period** | This, last or next service year (1 September to 31 August) or calendar year |
| **From year … for … years** | Whole calendar years |
| **Parameters** | Dates that the person running the report chooses |


Last, Next and Period are worked out from today's date each time the report runs, so the report never goes out of date.

Sources with **No** in the table above always list every record.

### Weeks in the Meeting Editor

This is the usual choice for a schedule, and a new Records block starts with it. The report shows whatever weeks the editor is set to show with its **Display Options** button:

| **Editor setting** | **The report shows** |
| --- | --- |
| **Current week** is ticked | Only the week selected in the editor |
| **Weeks to Include**, all weeks | Every week in the editor |
| **Weeks to Include**, some weeks | Just those weeks, even if they are not next to each other |


In the Report Builder's own preview you see the current workbook period, unless you opened it from the Meeting Editor. In the **Report Viewer** there are no editor weeks, so every week is used.

### Letting the reader choose the dates

Choose **Parameters**, then pick a Date parameter for **From** and for **to**. If the reader leaves one blank, that end is open. See [Parameters](<report-builder-parameters>).

## Page breaks and empty lists

These are also on the **Records** tab.

**Page break after every … records** starts a new page after that many records. Choose **Meeting Editor setting** to follow the page breaks you have set there.

If there are no records, the block shows nothing at all. Tick **Show a message when there are no records** so the reader knows that it isn't a mistake. A table always shows a message.

## Sort: in what order

Without a sort, records come in their natural order, normally by date. On the **Sort** tab, click **Add** to sort by a field. A second row decides the order when the first is the same, for example by congregation, and then by speaker.

Numbers sort by value, so talk 20 comes before talk 100. Text sorts from A to Z whether or not it has capital letters or accents. Empty values come first.

### Limit to

**Limit to** keeps only the first so many records. Sort from highest to lowest and limit to 10, and you have a "Top 10". Leave it empty to show everything.

It comes after the filters and the sort. Counts and totals only include the records that are left. Inside another Records block it applies to each outer record separately.

### Letting a Setup window choose the order

The **Field** and **Order** lists can also hold a value in curly brackets. The report then sorts by whatever that value says when it runs.

* On the **Public Talks** tab of the Report Viewer, use {talkSortBy} and {talkSortOrder} to follow that tab's **Setup** window.
* On the **Congregations** tab, use {congSortBy} and {congSortOrder}.
* A Text or Choice parameter of your own works too. For the field, its value is the field's name as you see it in the list. For the order, it is ascending or descending.

If the value doesn't name a field, that sort is left out.

## Group by: one heading for each…

Do you want your public talks under a heading for each category, or your publishers under their field service group? That is what **Group by** is for. It is on the **Sort** tab.

Normally the blocks inside are repeated for every record. With Group by, they are repeated once for each *different value* of the field you choose. To list the records of each group, put a second Records block inside. It links itself to the group.

**Example: public talks by category**

1. Add a **Records** block and choose **Public talks**.
1. On the **Sort** tab, sort by **Category**, then set **Group by** to **Category**.
1. Inside it, add a **Heading**. Tick **Expression** and enter Category.
1. Inside the same Records block, below the Heading, add a second **Records** block and sort it by **Talk number**.
1. Inside the second block, add the fields you want for each talk.

The built-in **Public Talk Report by Category** is made like this.

A few things to know:

* Sort by the Group by field if you want the groups from A to Z.
* Records with nothing in the field form a group of their own. To leave them out, add a filter: the field, **NOT LIKE**, and an empty value.
* **Limit to** and page breaks count groups, not records.
* A field placed straight in a grouped block shows the value from the group's first record. A **Table** there has one line for each group.
* You can put groups inside groups. If you change the outer Group by, the lists inside follow.

To count or add up a group, see [Expressions](<report-builder-expressions>).

## Filter: leaving some out

A filter keeps the records you want. Each row of the **Filter** tab has a **field**, a **test** and a **value**, such as *Chairman CONTAINS Smith*.

| **Kind of field** | **Tests** |
| --- | --- |
| Text | LIKE (is), NOT LIKE (is not), CONTAINS, NOT CONTAINS, STARTS WITH, ENDS WITH, is one of |
| Number | &nbsp;= \!= \< \<= \> \>=, is one of |
| Date or time | The same signs, with a date or time picker |
| Yes / No | &nbsp;= Yes, or = No |


**LIKE** means that the whole value is the same. Capital letters don't matter. A name field can hold more than one name, so **CONTAINS** is usually the best test when you are looking for a person.

### Empty and not empty

* To find weeks with **no** chairman: *Chairman LIKE*, and leave the value empty.
* To find weeks that **have** one: *Chairman NOT LIKE*, and leave the value empty.

For a number, use = and \!= in the same way. For a date or time, also untick the box in the picker to leave it empty.

### More than one filter

Rows are joined by **and** or **or**. With **and**, both must be true. With **or**, either will do.

> Chairman CONTAINS Smith\
**or** Opening prayer CONTAINS Smith

shows the weeks where Smith is the chairman or gives the opening prayer.

If you mix the two, **and** goes first: each **or** starts a new set of conditions.

### Using an answer or a setting as the value

Click the **{ }** button beside the value to use a parameter. If the reader leaves that question empty, the filter is skipped and every record passes.

For text fields the same button offers {congregationName}, so *Congregation LIKE {congregationName}* keeps only your own congregation.

**Outer record.** In a Records block inside another Records block, the **{ }** button of a filter value has **Outer record** at the end. Choose a field of the outer record, and the filter compares with its value in the record being printed. The choice offers fields of the same type as the field you filter; a text field also offers number fields. It is not offered for "is one of".

### is one of

Use this to match any item in a list. Type the items with semicolons between them, such as 3; 12; 57. The whole value has to match, so 1 does not match talk 10. If the list is empty, every record is shown.

A report on the Report Viewer's **Congregations** tab can click **{ }** and pick {congList} (the congregations ticked in Setup) or {congTalkList} (the talk numbers chosen there).

### Fields with fixed words

Some fields only ever hold certain words, such as **Gender**, **Appointed**, **Serving**, **Meeting type**, **Item kind** and the days of the week. For these you pick the value from a list. The filter still works when MSA is used in another language.

### Filtering on something you work out

Choose **Expression...** at the bottom of the field list to test the result of an [expression](<report-builder-expressions>).

**Example: only the weeks that have a second Living as Christians part**

1. Inside the Records block for the weeks, add another Records block: source **Midweek parts**, linked on Week, filtered to *Assignment LIKE living2*. Give it the **Name** second and tick **Totals only**.
1. On the Filter tab of the weeks block, add a filter: **Expression...** Count({second}), test \>, value 0.

A filter can't count the block it belongs to, because its records are not known until the filter has finished.

## Records inside Records

Put one Records block inside another to show matching details. Weekend meetings with Away talks inside, for example, lists each week's away talks under that week.

The inner block has a **Link** group with two fields, one from each source. It shows only the records where the two are equal. MSA suggests **Week = Week** when both have a week. Other useful pairs:

| **Outer source** | **Inner source** | **Link (outer = inner)** |
| --- | --- | --- |
| Congregations | Speakers | Name = Congregation |
| Speakers | Speaker talks | Speaker and congregation = Speaker and congregation |
| Public talks | Speaker talks | Talk number = Talk number |
| Field service groups | Publishers | Name = Group |
| Attendance by month | Meeting attendance | Month start = Month start |
| Midweek meetings | Student items | Next week = Week |


The last one shows next week's students. It works even for the last week of the date range.

Choose **(Not linked)** to show *all* the inner records under every outer one.

* A linked block follows the outer block's dates, so its own date range is greyed out. Its sort and filters still apply.
* Fields inside the inner block come from the *inner* source.

## Name and Totals only: counting records

Give a Records block a **Name** if you want to count or add up its records somewhere else in the report. A name has letters, digits and \_, starts with a letter, and can't be used twice in a report or be the name of a parameter.

Tick **Totals only** if the block is there just to be counted. It does all its work but prints nothing. See [Totals and counts](<report-builder-expressions>).

## The order of work

When a result surprises you, it helps to know what happens first: date range, then filters, then sort, then group, then **Limit to**.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Repeat](<report-builder-repeat>)
* Next topic: [Table](<report-builder-block-table>)