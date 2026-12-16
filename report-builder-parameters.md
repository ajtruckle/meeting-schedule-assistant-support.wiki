# Parameters and Placeholders

**Placeholders** put changing values into your text: today's date, the number of the current record, or an answer to a question the report asks. **Parameters** are those questions.

## Placeholders

A placeholder is a word in curly brackets, typed in a Heading, a Text block or a Field's **Before** / **After** text. When the report is made, MSA replaces it with its value.

Instead of typing it, click the **{ }** button next to the text box and choose from the list; the placeholder goes in at the cursor (or replaces the selected text).

| **Placeholder** | **Shows** | **Where it works** |
| --- | --- | --- |
| {today} | Today's date | Anywhere |
| {start} | The first date of the Records block's date range | Anywhere (see note) |
| {end} | The last date of the date range | Anywhere (see note) |
| {row} | The number of the current record (1, 2, 3...) | Only inside a Records block |
| {rows} | How many records there are | Only inside a Records block |
| {name} | The value of a parameter you declared | Anywhere |
| {label:Key} | A word or phrase in the report language, see Labels below | Anywhere |
| {icon:name} | A Font Awesome icon (solid style). {icon:regular:name} gives the outline (regular) style. See Icons below | A Heading, a Text block, the title of a Table column, and a Field's **Before** / **After** text |
| {congregationName} | Your congregation's name (the word *Congregation* if there is none). It is also in the **{ }** list and the Expression window, for example Upper({congregationName}) | Anywhere |


{row} and {rows} count the records *after* sorting and filtering. Inside a nested Records block they count the records **under the current outer record** and start again at 1 for each one.

**Note on {start} and {end} outside a Records block.** Inside a Records block they show that block's real range. Outside one they currently show a *sample* range (the start of this month to the end of the month three months on). This will change.

### Examples

| **Type this** | **Result** |
| --- | --- |
| Printed on {today} | Printed on 24 November 2026 |
| Heading inside Records: Talks from {start} to {end} | Talks from 2 November 2026 to 28 December 2026 |
| Field **Before** {row}.&nbsp; | &#49;. 2. 3. ... in front of each record |
| Field **Before** {row} of {rows}:&nbsp; | &#49; of 4: 2 of 4: ... |


### Showing curly brackets

To show a real { or }, type it twice: {{ shows { and }} shows }. So {{today}} shows the word {today}.

### When a placeholder is not recognised

A placeholder the builder does not know (a typing mistake, or a parameter that has since been deleted), or {row} / {rows} used outside a Records block, is **left as typed** so you can see and fix it.

The placeholder names are always English ({today}, not a translation), in every language.

## Labels

A **label** is a word or phrase, such as *Chairman* or *Main Hall*, that MSA holds in many languages. Use labels instead of typing the words and the same report prints in each user's language. When a label has no text in that language, the English is shown. In foreign language group mode, the group's language is used.

To insert one, click the **{ }** button, choose **Label...**, select the label and click **Insert**. The text box then holds, for example, {label:Chairman}. Labels work in a Heading, a Text block and a Field's **Before** / **After** text. Table column titles and parameter questions cannot use them.

Labels do not include a colon. Type it yourself: {label:Chairman}:

| **Where** | **Type this** | **English result** |
| --- | --- | --- |
| Heading | {label:MeetingAttendance} | Meeting Attendance |
| Field **Before** | {label:MainHall}: | Main Hall: (then the value) |
| Expression | Upper(Label("MainHall")) | MAIN HALL |
| Expression | Concat(Label("Chairman"), ": ", chairman) | Chairman: John Smith |


A label that does not exist is shown in square brackets, for example \[Chairmann\], and the block editor tells you about it. Capital letters in the key do not matter.

To look up, change or add labels, see [The Labels window](<report-builder-labels>).

## Icons

An **icon** is a small picture, such as a person, a book or a clock, that you put in front of a heading or a label. Icons come from Font Awesome Free and are installed with MSA, so they work without internet and in PDFs.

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

## Parameters

A parameter is a question the report asks. You declare them with the **Parameters** button on the blocks toolbar, or **View \> Parameters...**. You can also open the Report row and click Parameters.... You can have up to **8** parameters.

For each parameter you set:

| **Setting** | **Meaning** |
| --- | --- |
| **Name** | The word used in {name}. Letters, digits and \_ only, starting with a letter, and unique. Other characters are not accepted as you type. today, start, end, row, rows and the program's own values (such as showFieldMinistry, showDuplicates,&nbsp; editorFrom,&nbsp; editorTo and editorWeeks) are reserved. |
| **Label** | The question shown to the person running the report |
| **Type** | Choice, Date, Number (whole numbers), Text or Yes / No. A Choice is a list to pick from, one item per line (see **Built-in lists** below). The types are listed in alphabetical order in your language. |
| **Default** | The starting answer. A Date can default to **Today**. |


The **order** of the list is the order the questions are asked. Use **Add**, **Remove**, **Move Up** and **Move Down**.

You can use a parameter's value in text with {name}: a Date appears in MSA's date format, Yes / No as Yes or No.

### Built-in lists

A Choice parameter can use a list that MSA fills in for you, so you do not have to type the names. Click the **{ }** button beside the **Choices** box and pick one:

| **List** | **Offers** |
| --- | --- |
| {congregations} | Every congregation in the congregation database, including your own, A to Z |
| {localSpeakers} | Every speaker of your own congregation, A to Z |


The list is added on a new line. You can type other choices on their own lines too, and use both lists together; a name is only offered once. A list already in the box is ticked in the menu and cannot be added twice.

The report keeps the list's name, not the names themselves, so it always offers the current ones, and a report you share offers the other person's names.

For example, give a Choice parameter called speaker the choice {localSpeakers}, then filter a **Speaker talks** Records block with **Speaker equals** {speaker}. Leave the answer blank to show everyone.

### Answering the questions

In the Report Builder, click the **Parameter Values** button (the spanner) on the blocks toolbar or the large toolbar, or choose **View \> Parameter Values...**. A small window asks the questions. The button and menu item are greyed out when the report has no parameters. Click OK and the preview is made again with your answers. The answers are remembered for next time, except a Date whose default is Today, which always starts at today.

The preview refreshes by itself as you edit; it does not stop to ask. It uses the last answers (or the defaults).

### Using a parameter as a filter value or a date range

A parameter can also control *which records* a Records block shows.

**As a filter value.** On the Records block's **Filter** tab, click the **{ }** button next to the value and choose a parameter. The value then shows as {name}. Only parameters that suit the field are listed: a Text or Choice parameter for a text field, and a parameter of the same type for a number, date or Yes / No field. Choose the ticked parameter again to go back to typing a value yourself.

**Your own congregation.** For a text field the **{ }** menu also offers {congregationName}, your congregation's name. It is not a parameter, so you do not declare it and nobody is asked for it. For example, **Congregation equals {congregationName}** keeps only your own congregation's records. If MSA has no local congregation set, nothing matches.

**As a date range.** On the Records block's **Records** tab, choose **Parameters** and pick a Date parameter for **From** and for **To**. Leave one blank to leave that end open. Two more choices are listed for From and To: {editorFrom} and {editorTo}. They are not parameters you declare and you are not asked for them: the Meeting Editor supplies them (see [Records](<report-builder-records>)).

An *empty* parameter means "no limit":

* a filter that refers to an empty parameter is skipped, so a Choice left blank means "everyone",
* an empty From or To leaves that end of the date range open, and with both empty every date is used.

If the From date is after the To date, no records match.

Running a builder report from the meeting editors, with the questions shown beside the report.

### Using a parameter in an If

An **If** block can test a parameter. In its **Condition** tab, choose the parameter ({name}) in the **Field** list. For example, a Yes / No parameter showNotes with the test "equals Yes" shows a block only when the person running the report answered Yes. Add an **Else** to show something when the answer is No. As with filters, a condition on an empty parameter passes.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Expressions](<report-builder-expressions>)
* Next topic: [Labels](<report-builder-labels>)