# Labels

Type the word *Chairman* in a report and it says Chairman for everyone. Use the **label** for it instead, and a brother who uses MSA in Spanish sees the Spanish word. MSA already has hundreds of labels, in many languages.

The Labels window is where you look them up, change the wording and add your own.

## Opening the window

![Labels window with a filter and group list, a table of labels on the left, and the selected label's text in each language on the right.](<lib/rb-labels-window.png>)

*Figure 295. Finding a label and editing its text in each language.*

| **From** | **OK button** |
| --- | --- |
| **Tools \> Labels...** in the Report Builder | **OK** saves your changes |
| **{ }** \> **Label...** in a block editor | **Insert** saves your changes and puts the selected label in the text |
| The Expression window: arrow on the Value **Insert** button \> **Label...** | **Insert** saves your changes and puts in Label("Key") |


**Cancel** closes the window and throws your changes away, without asking.

## Finding a label

The list on the left shows each label's **Key**, its **Text** and its **Type**.

* **Filter**: type part of a key or of a text.
* **Group**: show one group only, for example Midweek or Attendance.

| **Type** | **Meaning** |
| --- | --- |
| Built-in | Comes with MSA |
| Changed | A built-in label whose text you have changed |
| Mine | A label you added |


When you are inserting, double-click a label to insert it.

## Changing a text

The list on the right shows the selected label's text in English and in each language, including those that can be used for a foreign language group.

1. Select the label on the left.
1. Double-click the text for the language on the right, or select it and press **F2**.
1. Type the new text and press **Enter**. **Esc** puts the old text back.

An empty text means the English is used. A change affects every report that uses the label.

## Adding your own label

1. Click **New...**.
1. Type a **Key**: letters A to Z and numbers, starting with a letter, for example StageManager. The key must not already be in use.
1. Choose a **Group** and click OK.
1. Type the English text, which is needed, then any other languages.

## Making a label from text you have typed

In a block editor you can turn words you have already typed into a label.

1. Select the words in the text box, for example *Student name*.
1. Click **{ }** and choose **Make label from selection...**.
1. Check the suggested **Key**, for example StudentName, choose a **Group** and click **OK**. A key can only have the letters A to Z and numbers, so for words in Arabic, Russian and other alphabets the box is empty: type a key in English letters, for example MainHall.
1. The Labels window opens on the new label. Add the text in any other languages you know.
1. Click **Insert**.

{label:StudentName} takes the place of the words. A colon after them stays in your text. **Cancel** leaves your text as it was and adds no label.

The words are first put in as the English text, which every label needs. If you typed them in another language, type the English over them: your words are then kept as the text for MSA's language (or the group's language in foreign language group mode).

If a label already has the same text, you are asked whether to use it instead.

## Delete and Reset to built-in

* **Delete** removes a label you added. A report that still uses it shows the key in square brackets.
* **Reset to built-in** removes your changes to a built-in label. Built-in labels cannot be deleted.

If you click either by mistake, **Cancel** brings things back.

## Using a label in a report

| **Where** | **Type this** | **English result** |
| --- | --- | --- |
| Heading | {label:MeetingAttendance} | Meeting Attendance |
| Field **Before** | {label:MainHall}:  | Main Hall: (then the value) |
| Table column **Title** | {label:Chairman} | Chairman |
| Expression | Upper(Label("MainHall")) | MAIN HALL |
| Expression | Concat(Label("Chairman"), ": ", chairman) | Chairman: John Smith |


Labels have no colon, so type it yourself. When a label has no text in the reader's language, the English is shown. If you type a label that doesn't exist, it appears in square brackets, for example \[Chairmann\], so you can see the mistake.

## Good to know

* The report language is MSA's language, or the group's language in foreign language group mode.
* Your own labels and changed texts are kept in the file UserLabels.xml in the Report Builder folder, and are part of MSA's backups.
* When you **Export** a report, any labels of yours that it uses go with it.
* Your own role names, such as *Video Operator* instead of *Host*, are not labels. They are set in the Meeting Editor's Labels window.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Parameters and Placeholders](<report-builder-parameters>)
* Next topic: [Appearance](<report-builder-appearance>)