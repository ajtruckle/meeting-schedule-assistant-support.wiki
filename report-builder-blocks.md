# Blocks

Blocks are the pieces you build a report from. They are shown on the page in the order you see them in the list, from top to bottom.

You will use five of them most of the time: **Heading** and **Text** for your own words, **Records** to fetch information, and **Table** or **Field** to show it. The rest are there for when you need them.

Add a block with **Add after** or **Add inside**. Its window opens so you can fill it in. If you click **Cancel**, the new block goes away again. To change a block later, double-click it.

| **Block** | **Use it for** | **Can hold other blocks?** |
| --- | --- | --- |
| [Report](<report-builder-block-report>) | Settings for the whole report (always the first row) | No |
| [Heading](<report-builder-block-heading>) | A title (three levels) | No |
| [Header](<report-builder-block-header>) | The page heading, printed at the top of every page or only the first (always the first block, at most one) | Yes |
| [Text](<report-builder-block-text>) | A line or paragraph of your own text, today's date, or the date range | No |
| [Separator](<report-builder-block-separator>) | A horizontal line | No |
| [Image](<report-builder-block-image>) | A picture from a file or a web address | No |
| [Chart](<report-builder-block-chart>) | A line, bar or pie chart | No |
| [Repeat](<report-builder-repeat>) | Shows its blocks once for each pass, counting numbers or going through a list of values, one below the other or side by side | Yes |
| [Records](<report-builder-records>) | Chooses which information is used and repeats its blocks for each record | Yes |
| [Table](<report-builder-block-table>) | A ready-made table of the records | No (goes inside Records) |
| [Field](<report-builder-block-field>) | One value from the current record | No (goes inside Records) |
| [Paragraph](<report-builder-block-paragraph>) | Several pieces (text and fields) on one line | Yes (Text and Field only) |
| [Columns / Column](<report-builder-block-columns>) | Side-by-side columns | Yes |
| [Group ](<report-builder-block-group>) | Gathers blocks so they share one look | Yes |
| [Notes area](<report-builder-block-notes-area>) | A box to write in by hand on the printed page | Yes |
| [Snippet](<report-builder-block-snippet>) | A set of blocks made once and used in many places; change the definition and every instance changes | No (its blocks are edited in the definition) |
| [If](<report-builder-block-if>) | Shows its blocks only when a test passes (first or last record, odd or even, or a condition) | Yes |
| [Else](<report-builder-block-if>) | Shows its blocks when the If before it did not pass | Yes (only inside an If) |
| [Comment](<report-builder-block-comment>) | A note to yourself about the report; it prints nothing | No |


## Undo, copy and paste

**Undo and redo**: Press Ctrl+Z to undo a change to the report and Ctrl+Y to redo it. Both are also on the Edit menu and on the right-click menu. Up to 50 changes are kept until you open another report or close this one.

**Cut, copy and paste**: Select a block (or Shift+click to select several), then use Ctrl+X or Shift+Del to cut, or Ctrl+C or Ctrl+Ins to copy. Ctrl+A selects all the blocks. The blocks inside a selected block are shaded to show that they are included. Ctrl+V or Shift+Ins pastes after the selected block, and Ctrl+Shift+V or Ctrl+Shift+Ins pastes inside it. You can also paste into another report. Blocks can only be pasted where they are allowed. If they use fields that are not available there, you are asked before those items are removed. Press Del to remove the selected blocks. A Records block's Name can only be used once in a report. If you paste a named Records block into a report that already uses that name, the pasted block arrives without a name. A block that you cut and paste back keeps its name.

**Pasting a report from another program**: You can also paste report text written by another program, such as a chatbot's reply. Copy the reply, select the place in the blocks list and press Ctrl+V. It may be a whole report or copied blocks, with other text around it. The blocks are added to your report, together with any snippets they use and any parameters your report does not have yet. The page settings of the pasted report are not used. If the text is not a report, you are told that it cannot be pasted.

## Where each block can go

* **Field** and **Table** only make sense for a record, so they can only go inside a **Records** block (directly, or inside a Paragraph, Columns or Group that is inside Records). **Table** must sit directly inside Records.

- A **Paragraph** holds only Text and Field blocks, so an **Image** cannot go inside one.

* **Columns** holds only **Column** blocks. A Column cannot hold a Table.
* A **Group** can hold anything except a Table or a Column.
* A **Snippet** can go anywhere a Group can. Each block in the snippet must be allowed where it is used. For example, a snippet that holds a Field can only be used inside a Records block.
* A **Header** is always the first block in the report, and a report can have only one. It can hold anything a Group can.
* A **Chart** can go anywhere a Records block can, except inside a Header or a Paragraph. Nothing can be put inside a Chart.
* Blocks can be nested only a limited number of levels deep. If you try to go deeper you get a message.

- An **If** can go anywhere a Group can. A **Table** or **Column** cannot go inside an If or an Else.
- An **Else** can only go inside an If, and an If can have only one. The Else is always the last block in its If.
- A Comment can go anywhere except inside a Paragraph.

When a choice is not allowed at the selected place it is greyed out in the Add menu.

## The Appearance tabs

Most block editors include appearance settings (the Table, Records and Group editors have an **Appearance** tab; Heading, Text and Field show it on the page). They are the same everywhere and are described in [Appearance](<report-builder-appearance>).

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [The Window](<report-builder-window>)
* Next topic: [Sources and Fields](<report-builder-sources-and-field>)