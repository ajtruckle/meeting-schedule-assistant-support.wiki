# Meeting Workbook Transfer

The **Meeting Workbook Transfer** tools are available from the **File** menu.

![File menu item — Meeting Workbook Transfer](<lib/MNU\_Item\_MeetingWorkbookTransfer.jpg>)

***

The **Life and Ministry Meeting Overseer** is responsible for making the assignments for the **Midweek Meeting**. This also includes the **Student** assignments. But brothers (maybe the **Coordinator of the Body of Elders**) might have oversight for the **Weekend Meeting** and/or **Audio-Visual Team**. The Transfer tool has been designed to make transferring the relevant information between each other as simple as possible.

## Publisher Database

The **Transfer** data file includes all essential publisher information and will automatically add or update the target database as required.

## Congregations Database

The **Transfer** data file includes all essential congregation information and will automatically add or update the target database as required.

The target database is updated using the following rules (in order of priority):

* Merge **Congregation** if it does not exist in the target database.
* Merge **Speaker** if it does not exist in the target database.
* Otherwise **replace** all assigned talk outline numbers.

![Notes Icon](<lib/IMG\_Note.png>)The **Meeting Workbook Transfer** tools are disabled if you have a [Referenced Schedule](<mwb-editor-file-menu#REFERENCED\_SCHEDULES>) attached.

There are two modes:

* [Transfer to another PC](<mwb-editor-workbook-transfer#TRANSFER\_TO\_PC>)
* [Transfer from another PC](<mwb-editor-workbook-transfer#TRANSFER\_FROM\_PC>)&nbsp;

***

## Transfer to another PC

![Meeting Workbook Transfer window — Export](<lib/DLG\_MWTransfer\_Export.jpg>)

| **Weeks to include** | Select one or more weeks to include in the exported MWT transfer file. **All weeks** are selected by default. |
| :---: | --- |
| **Assignments to include** | Select one or more types of assignments to include in the exported MWT transfer file. The **Midweek** and **Students** sections are selected by default. Thereafter it will remember the selected choices. |
| **Export** | Click this button to display a file window where you can specify the name and location of the exported MWT transfer file. ![Notes Icon](<lib/IMG\_Note.png>)At-least **one week** and **one section** needs to be selected for the **Export** button to be enabled. |
| **Cancel** | Click this button to abort the MWT transfer. |


## Transfer from another PC

![Meeting Workbook Transfer window — Import](<lib/DLG\_MWTransfer\_Import.jpg>)

A file window is displayed for you to select the MWT transfer file to import. And then you will see the settings window for you to customize which data will be imported.

![Notes Icon](<lib/IMG\_Note.png>)Don't forget to **update assignment history** after the transfer has completed. You can do this when you [save](<mwb-editor-file-menu#SAVE>) the schedule.

&nbsp;

| **Weeks to include** | Select one or more weeks to import from the selected MWT transfer file. **All weeks** are selected by default. |
| :---: | --- |
| **Assignments to include** | Select one or more types of assignments to import from the selected MWT transfer file. You can only select from the sections that are stored in the MWT transfer. **All available sections** are selected by default. |
| **Where to save images** | Use the **Browse** icon on the right to select where to save any special event media. It defaults to the applications working data folder. ![Notes Icon](<lib/IMG\_Note.png>)Existing special event data will be **automatically added** (or **overwritten**) with the imported special event data. **This operation can't be undone.** |
| **Import** | Click this button to import MWT transfer file into your active schedule. ![Notes Icon](<lib/IMG\_Note.png>)At-least **one week** and **one section** needs to be selected for the **Import** button to be enabled. |
| **Cancel** | Click this button to abort the MWT transfer. |


