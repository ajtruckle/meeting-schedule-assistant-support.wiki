# Restore

Restoring a backup lets you return your entire Meeting Schedule Assistant environment to a previously saved state. This is helpful after a computer issue, data loss, or when passing the assignment to another brother.

The **Restore** window displays your available backups in **descending date order**, so the most recent one always appears first.

![Restore Settings window showing the Backup History list with multiple ZIP files sorted by date and time. The right‑hand panel includes buttons for Restore, Browse, Open File Location, Cancel, and Help.](<lib/IMG\_File\_RestoreSettings.png>)

*Figure 22. The Restore window showing the list of available backups.*

## How to Access

You can access this feature from:

* **File — Restore**
* **Toolbar — Restore**

## How to Restore a Backup

Select the backup file you want to restore, then click **Restore**.

The application performs the following steps:

1. **Verifies** that the backup file still exists.
1. **Asks for confirmation**, since the restore process cannot be undone.
1. **Restores all data** from the selected backup.

During the restore process, a progress bar is displayed:

![Progress bar showing the restore process in Meeting Schedule Assistant. The bar is at 68% and displays the current file being processed (“AssignmentSlips\\2020\\s‑89‑ptg.css”). The local congregation name is shown on the right side of the window.](<lib/DLG\_MSA\_ProgressMonitoring.png>)

*Figure 23. The progress bar shows the current status of the restore.*

### How the schedule databases are restored

The databases in the backup are checked before anything is restored. Nothing is restored if:

* a database in the backup is damaged
* a database was made by a newer version of Meeting Schedule Assistant (update the program first)
* another program is using your current database (close it and try again)

### Getting your previous schedules back

Just before your schedule databases are replaced, a copy of them is kept in the BeforeRestore folder, inside the Database folder of your Meeting Schedule Assistant data folder. Only the copies from your most recent restore are kept.

To go back to them:

1. Close Meeting Schedule Assistant.
1. Open the Database folder, then the BeforeRestore folder.
1. Copy the .db files from BeforeRestore into the Database folder, replacing the files there.
1. Start Meeting Schedule Assistant.

## Browse

If the backup you want to restore is **not** shown in the history list, click **Browse**.

You can then navigate to any ZIP file and restore it manually.

## Open File Location

Select any backup in the list and click **Open File Location** to open File Explorer with the selected ZIP file highlighted.

![Example of using the Open Folder Location tool](<lib/MNU\_File\_RestoreSettings2.png>)

*Figure 24. Example of using the Open File Location tool.*

## Video Tutorial

(Note: This video tutorial is based on an older version of the software.)

Watch the video tutorial on [YouTube](<https://www.youtube.com/embed/ZV4b5Ps3C\_s> "target=\"\_blank\"").

## Navigation

* Parent topic: [File Menu](<msa-file-menu>)
* Previous topic: [Backup](<msa-backup>)
* Next topic: [Install S-89 Assignment Slip Templates](<msa-install-s89-slips>)