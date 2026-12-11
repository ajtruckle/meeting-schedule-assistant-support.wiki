# Report

The first row of the blocks list. It cannot be moved, removed or copied. Open it to set the look of the **whole** report.

* **Page**: paper size (A4 or Letter), Portrait or Landscape, and the top, bottom, left and right margins in millimetres (0 to 50). A sketch shows the page. A new report starts with the values in PDF settings.

- **Table**: three switches for every table in the report: **Striped rows**, **Compact** (tighter rows), **Borders**.
- **Duplicate names** (a group box labelled **Highlight:**): whether Fields with **Highlight duplicate names** ticked are highlighted. **As the window decides** leaves it to the window running the report (see below); **Always** and **Never** decide for every window. The grey hint (default: as the window decides) is shown only when another option is chosen.
- **Highlight colours** (in the same group box): the **Background** and **Text** colours used for a duplicated name. The buttons show the defaults, red text on white, until you pick a colour. **Reset** goes back to them. One pair is used for the whole report, in every window that highlights. If you set only one of the two, the other keeps its default.
- **Appearance**: the report's font, size, bold / italic / underline, alignment, line spacing and colours. Every block starts from these and can override them. See [Appearance ](<report-builder-appearance>).
- **Parameters...**: questions the report asks when it is run. See [Parameters and placeholders](<report-builder-parameters>).

The row's grey summary shows the font and size (and, when there are parameters, the number of them, for example {2}).

![Report window with paper size, orientation, margins, table options, appearance settings and a Parameters button.](<lib/rb-block-report.png>)

*Figure 275. Setting up the page and the default look of the whole report.*

### Which windows highlight duplicate names

With **As the window decides**:

| **Window** | **Highlights** |
| --- | --- |
| Report Builder window (its preview) | Yes, so you can see what the tick does |
| Meeting Editor, Report Builder tab | No (it is a tab for printing, like Workbook) |
| Report Viewer | No |


This matches the Meeting Editor, where duplicates show only on the Editor tab.

Not available yet (planned for later): an If test for "is a duplicate", highlighting a person you choose, a different colour for each Field, and a brother giving an away talk while also on the home weekend meeting.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Next topic: [Heading](<report-builder-block-heading>)