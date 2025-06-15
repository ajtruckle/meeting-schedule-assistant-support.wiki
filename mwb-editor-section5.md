# Section 5: Living as Christians

![Living as Christians section](<lib/MAP\_DLG\_MWBEditor\_LAC.png>)

This section explains how to configure the “Living as Christians” portion of the meeting, including songs, assignments, timings, and customization options.

## Middle Song

### Selecting the Song

* Use the dropdown list to select the middle song.
* 💡 **Tip**: Type the first three digits (e.g., 001, 010, 100) to jump quickly to a song.

![Middle song](<lib/DLG\_MWBEditor\_SongMiddle.png>)

### Customizing the Middle Song

If you need to use a song not in the songbook:

1. Click the ✏️ **Pencil** icon next to the middle song field.
1. In the pop-up, enter the custom song text.
1. Click **OK** to save.

![Middle Song — Custom Text](<lib/DLG\_MWBEditor\_SongMiddleCustom.png>)

* Hover over the pencil icon to preview the current custom text.
* Custom text is saved to the MWB data file and appears on the schedule.

![Custom song title - tooltip](<lib/DLG\_MWBEditor\_SongMiddleCustom\_Tooltip.png>)

📝 **Note**: Default templates support custom song text starting from **version 24.2.9**. Update older custom templates accordingly.

## Living as Christian Items

You can assign up to **three parts** for the “Living as Christians” section. These usually total **15 minutes** combined.

### Assignments

* Tick the checkboxes to enable up to three items.
* Brothers listed here are pulled from the **Publishers Database** with a "Living" assignment.

![Living as Christians items](<lib/DLG\_MWB\_Editor\_LACItems.png>)

### Themes and Methods

Usually, these are filled in by data volunteers. If not:

* Enter the **Theme** and **Method** manually.
* Use the pencil icon to:

  * Add to list – Save current entry.
  * Edit list – Manage saved entries in the [Customize List](<mwb-editor-options-menu#CUSTOMIZE\_LISTS>)ist window.

![Image](<lib/DLG\_MWB\_Editor\_LACItems\_CustomizeLists.png>)

### Overriding Assignment Times

By default, the combined time is 15 minutes. Here's how you can override this:

### Automatic Adjustments

* **If only 1** item is selected → it’s automatically set to 15 minutes.
* **If 2** items are selected:

  * Adjusting one item’s time via the dropdown will auto-adjust the other to keep the total at 15 minutes.

### Manual Adjustments

You can manually enter times:

* This disables the auto-adjustment, allowing for more or less than 15 minutes combined.
* Use this if you've modified the meeting format.

#### Example:

* Set 2 items.
* First item: 10 mins (dropdown).
* Second item: 10 mins (typed manually).
* Total = 20 minutes → Reduce Congregation Bible Study by 5 minutes (to 25 mins).

![Override Times](<lib/DLG\_MWBEditor\_OverrideTimes.png>)

### Extending Closing Comments

You can also extend the closing comments section:

* Reduce Congregation Bible Study or one of the earlier items.
* E.g., reduce Bible Study to **20 mins** → closing comments can be **8 mins** instead of 3.

![Image](<lib/DLG\_MWBEditor\_ClosingComments.png>)

💡 Tip: These adjustments help with special cases such as talks, student presentations, or scheduling needs.

## Final Item Options

There are three options for the final item of the meeting:

![Image](<lib/DLG\_MWBEditor\_FinalItemType.png>)

### &#49;: Congregation Bible Study (Default)

![Congregation Bible Study](<lib/DLG\_MWBEditor\_CBS1.png>)

* Assign a [CBS Conductor](<msa-database-publishers#PUBLISHER\_ASSIGNMENTS>) / [CBS Reader](<msa-database-publishers#PUBLISHER\_ASSIGNMENTS>)&nbsp; from the Publishers Database.
* Default time is **30 minutes**, but you can reduce it as needed.
* Time saved here is added to **Closing Comments**.

📝 You can also type a name manually or use assignment history to select.

### &#50;: Circuit Visit - Service Talk

![Circuit Overseer Service Talk mode](<lib/DLG\_MWBEditor\_COVisit.png>)

* Select this when the **Circuit Overseer** visits.
* Editor adjusts automatically:

  * Chairman gives final comments before introducing the Overseer.
  * New [Notes and Images](<mwb-editor-notes-images>) button appears.

Use the Notes and Images pop-up to:

* Provide visual or reference material needed for the talk.

📝 Use the [Special Events Manager](<msa-database-special-events>) to flag circuit visits so the schedule detects them automatically.

🎵 The Circuit Overseer selects the **Closing Song**. Be sure to contact him for the song number before finalizing the schedule.

### &#51;: Group Circuit Visit – Congregation Bible Study

When a **Circuit Overseer visits a Foreign Language Group**, the format may include:

* A **Public Talk** and a **Service Talk** during the **Weekend Meeting**.

📝 This applies when the Circuit Overseer visits the Group, not the entire Congregation.

![Image](<lib/DLG\_MWBEditor\_COVisit\_Group.png>)

## Closing Song

### Selecting the Song

![Image](<lib/DLG\_MWBEditor\_SongClose.png>)

* Use the dropdown list to select the closing song.
* 💡 Quick select: Type the first three digits (e.g., 001, 010).

### Customizing the Closing Song

To use a custom song:

1. Click the ✏️ **Pencil** icon.
1. Enter custom text in the popup.
1. Click **OK**.

![Closing Song — Custom Text](<lib/DLG\_MWBEditor\_SongCloseCustom.png>)

* The custom title shows as a tooltip when hovering over the pencil.
* It will appear on the schedule and be saved to the data file.

![Custom closing song - tooltip](<lib/DLG\_MWBEditor\_SongCloseCustom\_Tooltip.png>)

📝 **Supported since version 22.0.3**. Update your templates if needed.

## Closing Prayer

![Closing Prayer](<lib/DLG\_MWBEditor\_ClosePrayer.png>)

* Use the dropdowns to assign who will say the final prayer.
* Brothers listed are from the **Publishers Database** ([Midweek Prayer](<msa-database-publishers#PUBLISHER\_ASSIGNMENTS>) assignment).
* You may:

  * Type a name manually.
  * Use assignment history to choose someone previously assigned.
