# Bulk Import of Workbooks

Use **Bulk Import of Workbooks** to catch up your schedule database with many Meeting Workbook (.mwb) files at once. It is meant for when you have a folder of older workbooks and want all of their weeks in the schedule database without opening and saving each one in the editor.

You can open it from the main window without opening the editor first.

> **Tip:** The weeks are written to the schedule database that is in use. If you use a foreign language group, switch to that mode first, so that the weeks go to the right database.

## Opening the window

On the main window, choose **Import \> Bulk Import of Workbooks...**

![• The Import menu on the main window with the Bulk Import of Workbooks command highlighted between the Speakers and About importing data items.](<lib/IMG\_BULK\_IMPORT\_MENU.png>)

*Figure 123. The Bulk Import of Workbooks command on the Import menu.*

The same command is on the **File** menu of the editor.

## The Bulk Import window

![• The Bulk Import of Meeting Workbooks window. At the top is a Schedule Database information grid, below it a list of workbook files with File, Folder and Result columns, then the Add, Remove, Clear, Backup, Import and Close buttons, and a status bar showing the date of the last backup.](<lib/IMG\_BULK\_IMPORT\_WINDOW.png>)

*Figure 124. The Bulk Import window showing the schedule database information, the list of workbooks and the buttons.*

The window has these parts:

* **Schedule Database:** shows what the database in use holds now, so you know what the import will add to. It lists the number of weeks stored, the first and last week, when the database was last saved, the file size, the schema version and the file location.
* **The list of workbooks:** the files that will be imported, with the folder each one is in and, after the import, what happened to it.
* **The status bar:** shows the progress of a backup or an import, and the date and time of your **last backup**. If no backup has been recorded, it says so.

## Step 1: Back up your data

Importing can replace weeks that are already in the database, and a replaced week cannot be undone. We recommend that you make a backup first.

1. Click **Backup...**
1. Choose where to save the backup file. The window suggests the folder of your last backup.
1. Click **Save**. The status bar shows the progress.
1. A message tells you where the backup was saved.

![Backup progress](<lib/NewItem 136.png>)

* **File name:** bulk-import-backup-progress.png
* **Caption:** The progress bar in the status bar while the backup is created.
* **Alt text:** The bottom of the Bulk Import window with a progress bar on the left of the status bar and the last backup date on the right.

This is the same backup as **File \> Backup** on the main window, and it is added to your backup log.

## Step 2: Add the workbooks

Add the Meeting Workbook files you want to import in either of these ways:

* Drag the .mwb files from Windows Explorer onto the list.
* Click **Add...** and select one or more files.

To change the list:

* **Remove** takes the selected files out of the list.
* **Clear** empties the list.

> **Note:** If the same week is in more than one file, the file that is lower in the list wins. If it matters which version of a week is kept, arrange the files so that the one you want is last.

![Workbooks added to the list](<lib/NewItem 135.png>)

* **File name:** bulk-import-file-list.png
* **Caption:** Workbooks added to the list, waiting to be imported.
* **Alt text:** The list of workbooks in the Bulk Import window with several files showing the status Waiting in the Result column.

## Step 3: Import

1. Click **Import**.
1. If some of the weeks in the files are already in the database, you are asked what to do. Your choice applies to the whole batch:

   * **Replace the weeks in the database** – the weeks in the files overwrite the ones in the database.
   * **Keep the weeks in the database and import only the new weeks** – weeks that are already stored are left alone.

1. The status bar shows the progress, one file at a time. To stop early, click **Close** or press **Esc**. The import stops after the current file.

![Replace or keep question](<lib/NewItem 134.png>)

* **File name:** bulk-import-replace-or-keep.png
* **Caption:** The question shown when some weeks are already in the database.
* **Alt text:** A message saying that some weeks in these files are already in the database, with two choices: replace the weeks in the database, or keep them and import only the new weeks.

Each file is imported on its own. If a file cannot be imported, the other files are not affected.

### The Result column

When the import finishes, the **Result** column shows what happened to each file:

| **Result** | **Meaning** |
| --- | --- |
| **New: 5, replaced: 0, skipped: 1** | How many weeks in the file were added, replaced and skipped. |
| **Skipped: different language group** | The file belongs to another language group from the database in use, so nothing was imported. |
| **Failed: ...** | The file could not be imported. The reason is given. |


A summary then tells you how many weeks were added, replaced and skipped, and how many files were not imported.

![Import summary](<lib/NewItem 133.png>)

* **File name:** bulk-import-summary.png
* **Caption:** The summary shown when the import has finished.
* **Alt text:** A message headed Import finished listing the number of new weeks, replaced weeks, skipped weeks and files not imported.

## After the import

The **Schedule Database** information is updated, so you can check the number of weeks and the first and last week. When you close the window, the main window and the editor show the imported weeks straight away.

## Other Images

![Image](<lib/NewItem 139.png>)

## Navigation

* Parent topic: [Import Menu](<msa-import-menu>)
* Previous topic: [Speakers](<msa-import-speakers>)