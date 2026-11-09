# Revision History

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 27.x.x - 2027 Edition (xx.11.2026)

* Cancelling the notice about newly created weeks now takes you back instead of opening the editor.
* Fixed the Public Talk tab’s talk history list so the lookup eye works again when schedule history is held in the database.
* Fixed adding a speaker through Manage: the speaker’s talk history now refreshes straight away instead of only after re-selecting them.
* Fixed the talk history list in the Public Talks database window so it shows the correct history when using the database.
* Talk history, the “next booked” date and the yearly talk review on the Public Talk tab now read from the database history.
* Renaming a congregation now updates all schedule data held in the database.
* The talk setup and review screens now show the correct latest history year when using database history.
* Replaced the history eye icons with a new, cleaner set: an eye for a lookup, and an eye with a “+” where future items exist. They are used in the talk history list, the docked history panel, the Student Picker, the auto-assign name picker, the brochure dialog and the “What do you say” dialog. They stay sharp at all screen scalings and in dark mode.
* The Assignments Editor’s import from the schedule database now has separate Midweek and Weekend tabs when your schedule has a row for each meeting, so the same column can be filled from both meetings. Saved import mappings load onto the tabs, including ones saved before.
* Assignment history now comes only from the schedule database, and the old assignment history files are no longer read or updated (they are left on disk untouched). The “import from MWB history” option is removed from the Meeting Editor.
* Clicking the link button between the Chairman and Opening Prayer now marks the week as changed, on both the Midweek and Weekend tabs.
* Fixed the date box in the Away Talk window not drawing correctly in dark mode.
* Refreshed several icons in the Meeting Editor with a cleaner set that stays sharp at all screen scalings and in dark mode.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 27.0.0 - 2027 Edition (08.11.2026)

* Meeting Schedule Assistant now uses a database instead of separate MWB data files. See the [Moving your schedules to the database](<msa-migrate-to-database>) topic which provides an overview of the migration process.
* A new [Bulk Import of Workbooks](<msa-import-workbooks>) tool has been added. This is part of the migration process but can also be used on demand to import one or more meeting workbooks into the database.
* The new [Database Tools](<msa-database-tools>) window lets you take control of your Meeting Schedule Assistant database. Preview and remove outdated data, recover unused space, and automate routine database maintenance with the new Database Tools window.&nbsp;
* The Script Editor is now a separate window with tabs, so you can open several files at once and keep using the rest of the program while it is open.
* You can open the Script Editor from the right-click menu of any schedule preview (**View** \> **Script Editor**). It opens the main script together with the files it uses.
* The Script Editor follows the view you are working in (for example, the Midweek Meeting editor or the Database Report Viewer) and only shows the files for that view. Tabs with unsaved changes are kept open.
* Built-in script files are always read-only in the Script Editor and show a padlock. To customise one, save it under a new name.
* Read-only tabs reload automatically if the file changes on disk.
* The XML data used to build a preview can now be viewed (read-only) in the Script Editor, along with any other XML files the script loads.
* Script Editor tabs show clear file-type icons that look sharp at every display scale and suit both light and dark mode.
* Script Editor tabs can no longer be dragged out of order by accident.
* The Script Editor now suggests CSS properties and values as you type and shows help tips for them.
* The Script Editor now indents new lines automatically to match the markup or code you are typing.
* The Script Editor now follows your dark mode setting, and its margin is shaded so the edge of the editing area is easy to see.
* The Notes and Images window now shows a list of thumbnails that you can reorder, and warns you before you lose unsaved changes.
* Added F6 and F7 keyboard shortcuts to the meeting editor.
* The Students window in the Midweek Meeting editor now opens much faster and appears all at once.
* The window for choosing a student or assistant now opens faster and responds faster as you type in the filter boxes or change the filter options.
* Dark mode improvements: tabs, tab scroll arrows and list box borders now display correctly in dark mode.
* Fixed padlock images that showed incorrectly at 200% display scaling.

## Navigation

* Parent topic: [Meeting Schedule Assistant](<MeetingScheduleAssistant>)
* Previous topic: [Editors](<msa-editors>)
* Next topic: [Contacting Me](<contact-form>)