# Backup

Regularly creating a backup is strongly encouraged. In the event of a computer failure or other data loss, you can restore your entire Meeting Schedule Assistant environment with a single click.

## How to Access

You can access this feature from:

* **File — Backup**
* **Toolbar – Backup**

## What the Backup Includes

This feature creates a **complete backup** of your Meeting Schedule Assistant data.\
The ZIP archive contains:

* All personal **settings and preferences**
* All **databases** (congregation, publishers, assignments, schedules, etc.)
* All **templates**, including custom ones
* All **S‑89 assignment slip files**
* Any other data stored in your MSA application folders

In other words, the backup contains **everything needed to restore Meeting Schedule Assistant to its previous working state**.

### How the schedule databases are backed up

Meeting Schedule Assistant takes a safe copy of each schedule database and checks it before it goes into the backup.

If a database cannot be copied safely (for example, because another program has locked it), a message tells you and no backup is created. Close the other program and try again.

## Off‑Site Backup Recommendations

To protect against catastrophic data loss, it is recommended that you also create an **off‑site backup** by:

* Sharing the ZIP file with a trusted friend
* Saving it to an external USB memory stick
* Using a cloud storage service such as OneDrive or Dropbox

This feature is also useful when sharing your data with another person who helps prepare schedules, or when handing over the assignment entirely.

**💡 Tip:** You can also configure Meeting Schedule Assistant to create backups automatically. For details, see [Automatic Backup](<msa-options-automatic-backup>).

## Progress Monitoring

During the backup process, a progress bar is displayed to show the current status:

![Progress bar showing the backup process in Meeting Schedule Assistant. The bar is at 68% and displays the current file being processed (“AssignmentSlips\\2020\\s‑89‑ptg.css”). The local congregation name is shown on the right side of the window.](<lib/DLG\_MSA\_ProgressMonitoring.png>)

*Figure 21. The backup progress window showing the current status.*

## Video Tutorial

(Note: This video tutorial is based on an older version of the software.)

Watch the video tutorial on [YouTube](<https://www.youtube.com/embed/ZV4b5Ps3C\_s> "target=\"\_blank\"").

## Navigation

* Parent topic: [File Menu](<msa-file-menu>)
* Next topic: [Restore](<msa-restore>)