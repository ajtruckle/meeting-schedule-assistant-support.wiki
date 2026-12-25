# Revision History

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 27.3.0 - 2027 Edition (x.01.2027)

* New [Report Builder](<report-builder>): design your own reports without editing XSL, using blocks such as tables, columns, charts, images and reusable snippets. Choose what to show with filters and parameters, start from the built-in reports, and share reports by importing and exporting them.
* The Meeting Editor now uses the **“Sing Out Joyfully” to Jehovah** songbook in Gujarati, beginning the week of January 4, 2027, and a number of song titles were updated.&nbsp;
* Excluded public talks can now have an end date, so a talk can be excluded between two dates. The **Exclude talk** check box has been replaced by a tick box inside the [Exclude from](<msa-talkdb-manage-public-talks#EXCLUDE\_FROM>) date, and the Public Talk reports show the end date too.
* Fixed excluded public talks not being hidden from the correct date in the Meeting Editor and Away Talk window, and a booked talk losing its talk number if it was later excluded. The Away Talk window also opens faster.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 27.2.0 - 2027 Edition (18.11.2026)

* New: the public talk list now has a filter box. Type a talk number or some text to narrow the list. This also works in the Away Talk window.
* New: the same filter box is on the song lists in the Meeting Editor and the Bethel speaker / Memorial special events.
* New: in the Script Editor, a folded code block now shows { … }.
* New: you can select up to 26 weeks on the main window calendar (was 90 days).
* Special events and reminders now have an amber frame on the main window calendar, so they are easy to see in dark mode.
* Assignment history now comes only from the schedule database. Old history files are no longer used, and "Import from MWB History" has been removed.
* Talk history, next booked dates and yearly talk reviews now use the schedule database.
* The Talk Setup and Review windows now show the correct latest history year.
* The Assignments Editor import now supports separate Midweek and Weekend tabs. Your existing import mappings still work.
* MWB files are no longer in the Recent Files list. The Bulk Importer is now on that menu button instead.
* Cancelling the message about newly created weeks now takes you back instead of opening the editor.
* Menus now follow the app's light/dark setting, even when Windows uses a different one.
* The app should now redraw correctly when the display scaling changes or when you move it to a monitor with a different scaling (settings windows not yet covered).
* Many icons have been updated, including the Meeting Editor, Script Editor and history (eye) icons. They now stay sharp in dark mode and at all display scaling settings.
* Small improvements to the Calendar Settings window.
* The News Feed labels look better in light mode.
* The splash screen no longer has a 3D border.
* Fixed: keyboard shortcuts were not working in some windows.
* Fixed: folding code in the Script Editor did not work.
* Fixed: the eye button on the Public Talk tab did not show the history.
* Fixed: some public talk history displays showed the wrong history.
* Fixed: the talk history did not update when you picked a speaker from the list.
* Fixed: a speaker added through Manage did not show their talk history until you selected them again.
* Fixed: renaming a speaker or a congregation did not update the schedules stored in the database.
* Fixed: the link button between Chairman and Opening Prayer did not mark the week as changed.
* Fixed: the date box in the Away Talk window did not display correctly in dark mode.
* Meeting Workbook Transfer has moved from the Meeting Editor to the main window: use the arrow on the Meeting Editor button (Ctrl+Shift+X to send, Ctrl+Shift+I to receive).
* Received weeks are now saved straight into your schedule, without opening the Meeting Editor.
* Locked weeks are never changed by a transfer and are listed at the end.
* After a transfer is received you now see how many weeks were added and updated.
* Clearer messages when a transfer file can't be used (wrong language or data set, newer version, or not a transfer file).
* Transfer files use a new format that older versions can't open; transfer files from older versions can still be received.
* Calendar: double-click a day with a special event or a reminder to edit it. The Special Events Manager or the Reminders window opens on that item. If the day has both, a small menu lets you choose. Your selected date range is kept. The calendar now also updates its marked days straight after you edit a reminder.
* Meeting Editor: new compact layout for small screens and laptops. The Program and Audio/Video team fields move to a new first tab ("Program \& A/V") so the whole editor fits on screens such as 1366 x 768. It switches on automatically when the screen is too short, and you can also turn it on or off from the editor's Options menu.
* The calendar now updates its marked days straight after you edit a reminder.
* New: You can now double-click a day on the main calendar to add or edit a Special Event or reminder. A day with just one of them opens its window; any other day shows a small menu with Add, Edit and a link to each window, and Add or Edit is greyed out when the week already has (or does not have) one. The calendar now updates its marked days straight after you edit a reminder. ([#214](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/214>))
* Added an **Updated** filter to the Public Talks filter menu, which shows only talks with a pending talk update. ([#176](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/176>))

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
* Previous topic: [Report Builder](<report-builder>)
* Next topic: [Contacting Me](<contact-form>)