# Field

One value from the current record, for example the chairman or the meeting date. Choose the **Name** (the field), and optionally:

* **Expression**: tick it to show the result of an [expression](<report-builder-expressions>) instead of the field, for example Upper(chairman). Type it, or press **...** to open the Expression window. **Name** and **Use Custom Date** are greyed out while it is ticked (use **FormatDate** for a date). Ticked but left empty counts as not ticked.
* **Before** and **After**: text shown before and after the value, for example Chairman: . They only appear when there is a value. The **{ }** button inserts placeholders (it goes into whichever of the two boxes you used last). The same button inserts a translated [label](<report-builder-parameters>).&nbsp;
* **Use Custom Date** (date fields only): choose how the date is written. Type a format such as %a, %b %d, or pick one from the list. The sample line shows the result.

![Image](<lib/rb-block-field.png>)

*Figure 280. Using an expression to control what a Field shows.*

A Field is drawn as its own line. To put several values on one line, use a Paragraph.

### Custom date formats

Date fields (such as Week and Meeting date) normally follow MSA's date format. With **Use Custom Date** you can choose another, using these codes:

| **Code** | **Meaning** | **Example** |
| --- | --- | --- |
| %d | Day of the month, two digits | &#48;7 |
| %#d | Day of the month, no leading zero | &#55; |
| %a / %A | Weekday, short / full | Mon / Monday |
| %b / %B | Month, short / full | Nov / November |
| %m | Month number | &#49;1 |
| %y / %Y | Year, two / four digits | &#50;6 / 2026 |


Anything else you type (commas, spaces, words) is shown as typed.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Table](<report-builder-block-table>)
* Next topic: [Paragraph](<report-builder-block-paragraph>)