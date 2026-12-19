# Table

A one-step table. Inside a Records block, **Add inside \> Table** and choose the columns. The table shows one row for each of the records.

![Table window listing the Speaker, Ministerial servant, Number of talks and Talk numbers columns with their titles and widths.](<lib/rb-block-table.png>)

*Figure 284. Choosing the columns of a table.*

For each column you choose:

* **Field**: which value to show (see [Sources and Fields](<report-builder-sources-and-field>)),
* **Title**: the heading above the column. Click the **{ }** button next to it to add a label or an icon, for example {icon:users} Group (see [Parameters and Placeholders](<report-builder-parameters>)),
* **Width (%)**: 0 means automatic,
* **Alignment**: left, centre or right,
* **Highlight duplicate names**: tick this to show the column's values in red with white text when the same name appears more than once in that meeting of the week. It works for the midweek and weekend sources (not for away talks, Hospitality or Misc), and is greyed when the column uses a custom date. The highlighting shows in the Report Builder preview. In the Meeting Editor, duplicates are shown by design on the Editor tab only, so a report run for the Report Builder tab shows them only if its Report block's Duplicate names is set to Always. See the Field block topic for the full rules.
* for date fields, **Use Custom Date** and a **Format** (see below).

Use **Add**, **Remove**, **Move Up** and **Move Down** to build the list; the **Del** key also removes the selected column. **Add All** adds every field of the source. A table needs at least one column. The table's own **Appearance** tab styles the table.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Records](<report-builder-records>)
* Next topic: [Field](<report-builder-block-field>)