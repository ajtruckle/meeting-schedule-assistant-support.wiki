# Field

A Field shows one piece of information from the current record, for example the chairman or the meeting date. It goes inside a [Records](<report-builder-records>) block, so it is repeated for each record.

Choose what to show in **Name**. The rest is optional:

* **Expression**: tick it to show the result of an [expression](<report-builder-expressions>) instead of the field, for example Upper(chairman). Type it, or press **...** to open the Expression window. **Name** and **Use Custom Date** are greyed out while it is ticked (use **FormatDate** for a date). Ticked but left empty counts as not ticked.
* **Before** and **After**: text shown before and after the value, for example Chairman: . They only appear when there is a value. This is the easy way to add words such as "Chairman:" that disappear when there is no name. The **{ }** button puts in a placeholder, a [labels](<report-builder-labels>) or an icon, in whichever of the two boxes you used last.
* **Use Custom Date** (date fields only): choose how the date is written. Type a format such as %a, %b %d, or pick one from the list. The sample line shows the result.

- **Highlight duplicate names**: tick it on a name (for example the chairman or a student) to show the name in the report's highlight colours (white on red unless you chose others in the [Report](<report-builder-block-report>) block) when the same person is used more than once in that meeting of that week. Only the name is highlighted, not the Before / After text. Whether highlighting is on is set in the [Report](<report-builder-block-report>) block. The box is only available for fields that hold a person's name (for example Chairman, Student, Assistant, Speaker or Reader); it is greyed out for other fields, such as a theme, a time or a date, and while **Expression** or **Use Custom Date** is ticked.

![Field window with an expression, text before and after the value, and appearance settings.](<lib/rb-block-field.png>)

*Figure 284. Using an expression to control what a Field shows.*

Each Field starts a new line. To put several on one line, place them in a [Paragraph](<report-builder-block-paragraph>).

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

### Duplicate names

The midweek meeting and the weekend meeting are checked **separately**: a brother who is on both meetings in the same week is not a duplicate. Names are counted for the sources Midweek meetings, Midweek parts and Student items (midweek) and Weekend meetings and Weekend parts (weekend). On the weekend, Hospitality, Misc and away talks are not counted.

**Show a warning icon and how many times**

Tick this as well to show a red warning triangle after a duplicated name, with the number of times the name is used in that meeting, for example ×2. It is only available while **Highlight duplicate names** is ticked. Names that are used once show nothing extra.

Tip: tick it once on the Field inside a [Snippet](<report-builder-block-snippet>) (for example Student name) and every use of the snippet highlights.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Table](<report-builder-block-table>)
* Next topic: [Paragraph](<report-builder-block-paragraph>)