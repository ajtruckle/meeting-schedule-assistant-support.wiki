# Parameters and Placeholders

Some things in a report change each time you run it. Today's date is one. Another is the answer to a question, such as "Which congregation?" This topic is about both.

* A **placeholder** is a word in curly brackets, such as {today}. MSA puts the real value in its place.
* A **parameter** is a question the report asks. Its answer has a placeholder of its own.

## Placeholders

Type Printed on {today} in a Text block, and the report says *Printed on 24 November 2026*.

You don't need to remember the words. Click the **{ }** button beside the box and pick from the list.

| **Placeholder** | **Shows** | **Where it works** |
| --- | --- | --- |
| {today} | Today's date | Anywhere |
| {congregationName} | Your congregation's name | Anywhere |
| {name} | The answer to a parameter with that name | Anywhere |
| {row} | The number of the current record: 1, 2, 3… | Inside a Records block |
| {rows} | How many records there are | Inside a Records block |
| {start}, {end} | The first and last date of the Records block's date range | Inside a Records block |
| {label:Key} | A word in the reader's language. See [Labels](<report-builder-labels>) | Anywhere |
| {icon:name} | A small picture. See **Icons** below | A heading, a text, a Table column's title, and a Field's **Before** and **After** |


{row} and {rows} count after sorting and filtering. When one Records block is inside another, they start again for each outer record.

**Examples**

| **Type this** | **Result** |
| --- | --- |
| Printed on {today} | Printed on 24 November 2026 |
| A Field with **Before** set to {row}. and a space | &#49;. John Smith, then 2. Peter Jones, and so on |
| A Text inside Records: Talks from {start} to {end} | Talks from 2 November 2026 to 28 December 2026 |


If a placeholder is **left as you typed it**, MSA doesn't know it. Look for a typing mistake, a parameter that has been deleted, or a {row} outside a Records block.

To show real curly brackets, type them twice: {{today}} shows {today}.

## Parameters

With a parameter, one report can do the work of many. Instead of a report for each speaker, make one that asks "Which speaker?"

[Lesson 2 of the tutorial](<report-builder-tutorial-choose>) takes you through making one.

### Making a parameter

Choose **View \> Parameters...**, or click the **Parameters** button (the cog) above the blocks list, and click **Add**. A report can have up to 8, and they are asked in the order of the list.

| **Setting** | **Meaning** |
| --- | --- |
| **Name** | A short name for use in the report, such as speaker. Letters, digits and \_ only, starting with a letter. A few names, such as today and row, are already taken, and you are told if you choose one |
| **Label** | The question people see, such as *Which speaker?* |
| **Type** | Choice (a list to pick from), Date, Number, Text or Yes / No |
| **Default** | The answer it starts with. A Date can start with today |


For a **Choice**, type the items one on each line.

### Built-in lists

MSA can fill in some lists for you, so you don't have to type the names or keep them up to date. Click the **{ }** button beside the **Choices** box and pick one:

| **List** | **Offers** |
| --- | --- |
| {congregations} | Every congregation in the congregation database, including your own, A to Z |
| {localSpeakers} | Every speaker of your own congregation, A to Z |


The list is added on a new line. You can type other choices on their own lines too, and use both lists together; a name is only offered once. A list already in the box is ticked in the menu and cannot be added twice.

The report keeps the list's name, not the names themselves, so it always offers the current ones, and a report you share offers the other person's names.

For example, give a Choice parameter called speaker the choice {localSpeakers}, then filter a **Speaker talks** Records block with *Speaker LIKE {speaker}*. Leave the answer blank to show everyone.

### Using the answer

A parameter does nothing until you use its answer somewhere. There are four ways:

* **In your text.** Write {speaker} in a heading or a text.
* **As a filter.** In the Records block, on the **Filter** tab, click **{ }** beside the value and pick the parameter. Only those that suit the field are offered.
* **As a date range.** On the **Records** tab, choose **Parameters** and pick a Date parameter for each end.
* **In an If.** Choose {name} in the condition's **Field** list. A Yes / No question such as *Show the notes?* can then show or hide part of the report.

**An empty answer means "no limit".** A filter that uses it is skipped, so leaving *Which speaker?* empty shows everyone. An empty date leaves that end open.

### Answering the questions

In the Report Builder, click the **Parameter Values** button (the spanner). The preview is made again with your answers. They are remembered for next time, except for a date that starts with today.

The preview never stops to ask while you are working. It uses your last answers.

## Icons

An **icon** is a small picture, such as a person, a book or a clock. One in front of a heading makes a report easier to scan. They are installed with MSA, so they work without the internet and in PDFs.

To insert one, click the **{ }** button, choose **Icon...**, find the icon and click **OK**. The text box then holds, for example, {icon:user-check}. Icons work in a Heading, the title of a Table column, a Text block and a Field's **Before** / **After** text.

In the **Insert Icon** window:

* Type in the search box to narrow the list. You can search by the icon's name or by what it means, for example *calendar*, *person* or *warning*. Press the Down arrow to move into the icons.
* Click an icon, or press **Enter**, to select it. The line under the list shows its name and the placeholder it will insert. Double-click an icon to insert it at once.
* **Solid** is the filled icon. **Regular** is the outline version. Regular is greyed out for an icon that has no outline version.

An icon is the same size and colour as the text it is in. To give it a colour of its own, click the **Colour** button in the Insert Icon window and pick a colour. Click **Reset** to go back to the colour of the text. A colour you pick is used in both the light and dark appearance, so choose one that shows on both.

To change an icon you have already inserted, click inside its {icon:...} text, then choose **{ } \> Icon...** again. The window opens on that icon and its colour.

If you prefer to type it, add the colour after a bar: {icon:triangle-exclamation\|#C00000}.

| **Type this** | **Result** |
| --- | --- |
| {icon:user-check} Assignments | (a person with a tick) Assignments |
| {icon:regular:star} {label:Chairman} | (an outline star) Chairman |
| Field **Before** {icon:book-open}  | (a book) in front of the value |


The names in the Insert Icon window are the ones the placeholder uses. You can also type any other Font Awesome Free name yourself (lower case, with hyphens). A name that does not exist, or that needs Font Awesome Pro, shows nothing in the report.

Icons are not included when you copy a report into Word.

## Your own role names

The Meeting Editor's **Labels** window lets you choose your own wording for some roles, for example *Video Operator* instead of *Host*. A report shows your wording with these placeholders:

| **Placeholder** | **Role** |
| --- | --- |
| {customHost} | Host |
| {customCoHost} | Co-host |
| {customZoomAttendant} | Zoom attendant |
| {customBibleVersesReader} | Bible verses reader |
| {customInterpreter} | Interpreter |
| {customHospitality} | Hospitality |
| {customMisc} | Miscellaneous |


They are also at the bottom of the **{ }** list (with your wording beside each), and in the Expression window's **Value** list, for example Upper({customHost}). They have no colon: type {customHost}: if you want one. They are kept for each language, and are not part of the labels described above.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Expressions](<report-builder-expressions>)
* Next topic: [Labels](<report-builder-labels>)