# Headings

Use this window to control the default report title and column headings that appear on new schedules. These headings are used throughout the **Assignments Editor**, where they form the column titles on the generated schedule.

You can access this feature from:

* **Options — Headings**

***

### **Headings Window**

The Headings window lists every column that can appear on a schedule. Select a heading from the list to edit its text. Any changes you make will be reflected on printed and exported schedules, and saved with the schedule file if you choose to save it.

![Headings](<lib/DLG\_Headings.png>)

Figure 1: Headings window — customise the report title and column headings displayed on printed or exported schedules.

## **Report Title**

The report title appears at the top of printed and exported schedules. You can type the title directly into the **Report Title** box, or you can insert special date variables using the **Insert Date** button. These variables automatically display the start, end, or meeting date for the schedule.

### **Insert Date**

Press **Insert Date** to open the pop‑up window. Although you can type the variables manually, using this window is the simplest way to insert them.

![Insert Date Window](<lib/DLG\_InsertDate.jpg>)

Figure 2: Insert Date window — choose which date to display and how it should appear in the report title.

**Note:** The **Meeting Date** option is only active when using the *Customise Lists* feature in the Meeting Editor.

In the Insert Date window:

* Select the date you want to insert (Start, End, or Meeting).
* Choose how the date should appear:\
• **Full Month**\
• **Abbreviated Month**\
• **Customised Date** (see [Custom Date Formats](<msa-options-settings-dateformat>) for details)
* Click **OK** to insert the variable at the current cursor position in the title.

### **Variable Syntax**

| **Date Type** | **Full Month** | **Abbreviated Month** | **Custom Format** |
| --- | --- | --- | --- |
| **Start** | $M1 | $MA1 | $MC1\[...\] |
| **End** | $M2 | $MA2 | $MC2\[...\] |
| **Meeting** | $MG | $MGA | $MGC\[...\] |


**Example:**\
*Sound and Attendants for $M1 – $M2*

## **Heading Alignment**

To change the alignment of a heading, select (or edit) the heading concerned and click the appropriate alignment button. All headings default to **left alignment**, but you can choose **centre** or **right** alignment as needed.

![Text alignment](<lib/DLG\_Headings\_AlignTooltip.png>)

Figure 3: Alignment buttons — choose left, centre, or right alignment for the report heading.

## Video Tutorial

(Note: This video tutorial is based on an older version of the software.)

Watch the video tutorial on [YouTube](<https://www.youtube.com/embed/Cr1ENXZQjYQ> "target=\"\_blank\"").

## Navigation

* Back to: [Options Menu](<msa-options-menu>)
* Previous: [Settings](<msa-options-overview>)
* Next: [Calendar Options](<msa-options-calendars>)
