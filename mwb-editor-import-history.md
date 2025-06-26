# Import

The **Import** window is available from the **File** menu.

![File men — Import from History Database](<lib/MNU\_Item\_ImportHist.png>)

This feature enables you to **automatically** populate specific assignments on your schedule using data from the selected **History Database** or **CSV** file#8202;**.**

***

![Dialog — Import from History Database](<lib/MAP\_DLG\_ImportHistory.png>)

The **Import** tool is a versatile feature that can be useful in various scenarios. Here are some examples:

* **Disaster Recovery**\
Are you looking to recreate your schedule? You no longer have to manually repopulate it. Simply press **F7** to reset the week’s data (if needed), and then automatically fill in the assignments from the **Meeting Editor** history database.
* **Sync with Assignments Editor**\
Do you assign some of the personnel using the [Assignments Editor](<srr-editor>)? Now you can use this tool to import from assignments from the **Assignments Editor** history database.
* **Importing from other software**\
Various scheduling applications support **data export**, which can then be imported into other tools. This allows users to take advantage of the **unique features** offered by each application.

While this tool is not designed to replace a robust [backup](<msa-options-automatic-backup>) system, it can serve as a useful resource when the need arises.

## Weeks to import

You have the option to specify which weeks you’d like to import. By default, all dates are **selected**. If there are any meeting dates you don’t need processed, simply **uncheck** them.

![Weeks to import](<lib/MAP\_DLG\_ImportHistory\_WeeksToImport.jpg>)

Use the **Quick Select** feature to easily make bulk selections:

![Quick Select](<lib/MAP\_DLG\_ImportHistory\_QuickSelect.jpg>)

## Import from

You can import assignments from several different history databases:

* **Meeting Editor**\
Select this database if you want to populate the schedule from the [Meeting Editor](<mwb-editor>) history. This will import all possible data (based on your chosen settings). See [Section 5: Assignment History](<mwb-editor-section6>) for more details about this database.
* **Assignments Editor**\
Select this database if you want to populate the schedule from the [Assignments Editor](<srr-editor>) (duty) history. This will import all possible data (based on your chosen settings). See [Duty Assignment History](<msa-advanced-srr-duty-hist>) for more details about this database.
* **CSV — Duties**\
Select this option if you want to populate the Audio / Visual duties on your schedule from a CSV file. This will import all possible data (based on your chosen settings). Refer to the [CSV — Duties](<mwb-import-history-csv-duties>) section for more details about the format of these CSV files.
* **CSV — Midweek Meetings**\
Select this option if you want to populate your schedule from a CSV file. This will import all possible data (based on your chosen settings). Refer to the [CSV — Midweek Meetings](<mwb-import-history-csv-midweek>) section for more details about the format of these CSV files.
* **CSV**\
Select this option if you want a more generic approach to importing from CSV. Refer to the [section](<mwb-editor-import-history#FIELD\_MAPPINGS>) below for more details.

## Midweek Assignments / Weekend Assignments

The way this part of the **Import** window looks is dependant on the type of **history database** you choose to **import from**.

### Meetings Editor Database

Each tab displays checklist of assignments that you can populate from the imported history database.

| This is the **Midweek Assignments** tab. ![Image](<lib/MAP\_DLG\_ImportHistory\_MWB\_MidweekAssignments.png>)All you need to do is **check** the assignments that you want to **include** when importing. To clarify: **Treasures 1** — This is the first talk. **Treasures 2** — This is the Gems item. **Teaching** — This is the special [Discussion with Video](<mwb-editor-section4#EDIT\_DISCUSSION\_VIDEO\_ASSIGNMENTS>) items. **Student Info** — This is for all students / assistants. |
| --- |
| This is the **Weekend Assignments** tab. ![MWB History - Weekend Assignments](<lib/MAP\_DLG\_ImportHistory\_MWB\_WeekendAssignments.png>)Again, all you need to do is **check** the assignments that you want to **include** when importing. To clarify: **Home Talk Info** — This is a general term that embraces all the information about the local talk being given in the Kingdom Hall (eg. Speaker name, theme, talk number etc.). **Away Talk Info** — This is a general term that embraces all the information about the talks being given in other Kingdom Halls (eg. Speaker name, talk number and congregation). |


### Assignments Editor Database

The Assignments Editor is designed for different types of schedules and the [Duty Assignment History](<msa-advanced-srr-duty-hist>) is designed differently. Each tab still lets you select which assignments to import into. But, in addition, you need to map (associate / link / connect) that assignment to the appropriate assignment in the Duty history.

This is the **Midweek Assignments** tab:

![SRR History - Midweek Assignments](<lib/MAP\_DLG\_ImportHistory\_SRR\_MidweekAssignments.png>)

This is the **Weekend Assignments** tab:

![SRR History - Weekend Assignments](<lib/MAP\_DLG\_ImportHistory\_SRR\_WeekendAssignments.png>)

![Note Icon](<lib/IMG\_Note.png>)As you can see, the list of assignments that you can import into are different for the **Duty Assignment History Database** mode.

## Field Mappings

![Importing CSV](<lib/MAP\_DLG\_ImportHistory\_CSV.png>)

1. Click [Select CSV File](<mwb-editor-import-history#DETECT\_SELECT\_CSV\_FILE>) from the **Detect** menu and choose the CSV file you want to import. This will populate the grid with all available **fields**.
1. Check the **fields** that you want to **import**.
1. Indicate which **meeting** each field should be imported into.
1. Select the **property** / **assignment** to field should be **linked** to.

The **Detect** button also have a menu which some additional features: [Load Mappings](<mwb-editor-import-history#DETECT\_LOAD\_MAPPINGS>) / [Save Mappings](<mwb-editor-import-history#DETECT\_SAVE\_MAPPINGS>).

![Notes Icon](<lib/IMG\_Note.png>)One field must be **linked** to the **Date** property as this is the only way to determine which meeting the records are for.

There are some rules that you need to keep in mind about the structure of the CSV file data:

* The date field value must be in the YYYY/MM/DD format.
* The delimiter should be a comma or semi-colon.
* Including public talk information? Then please ensure the fields are listed in *order of priority*:
1) &nbsp;

   1) Congregation
   1) Speaker
   1) Talk Outline

![Notes Icon](<lib/IMG\_Note.png>)This needs to be done for the validation checker to work properly. Any errors will be displayed to you at the end of the import process.

## Detect

![Image](<lib/Assign\_ImportHistory\_Detect\_MenuButton.png>)

* **Select CSV File**: Displays file selection window for you to choose the CSV file to import.
* **Load Mappings**: Displays file selection window for you to choose the JSON mappings file to load.
* **Save Mappings**: Displays file selection window for you to choose the JSON mappings file to save to.

## Check all
## Uncheck all

Use these buttons to easily toggle the **check** state for all the assignments.
