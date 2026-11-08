# Revision History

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

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.8.0 - 2026 Edition (23.10.2026)

* **New:** Added a [Stopwatch](<mwb-editor-stopwatch>)&nbsp; to the **Tools** menu of the main window and the meeting editor. It counts up or down, can stay on top of other programs, and turns amber then red as time runs out, showing any overrun. In the meeting editor, choose a part of the selected week to load its allotted time.
* **Fixed:** typing or pasting into the **Bible Reading material** box on the first-half page of the meeting editor copies the text into the other classes' Bible reading material boxes again, as it did before.
* **Fixed:** keyboard shortcuts such as **Shift+F6** (import English schedule information) and **F6** (import schedule information) now work when you are on the first-half or second-half pages of the meeting editor. Before, they only worked on the main part of the editor.
* **Dark mode:** Disabled tree lists, such as those in the Assignment History window, now keep their dark background with dimmed text, instead of turning light grey.
* **Dark mode:** The grid cells in the Assignment Editor now show dark drop-down lists, text boxes and drop-down arrows instead of white ones.
* **Improved:** The **Position in schedule** option for the "What Would You Say?" item can now place it after any student item, not just before or after all of them. The list shows each student assignment by number and type, based on the **Students** tab. The part numbers and times on the schedule follow the chosen position.
* **Templates:** The built-in workbook and worksheet templates have been updated to show the "What Would You Say?" item in the chosen position.
* **Templates:** The **New Look** worksheet now shows the "What Would You Say?" and "Discussion with Video" items.
* **Custom templates:** Templates that used the Position attribute of the "What Would You Say?" item will need updating. It has been replaced by the AfterStudentItem attribute (0 = before the student items, 1 to 3 = after that student item, 4 = after the student items).
* **Google Calendar:** The "What Would You Say?" item now appears in the position chosen for the week, instead of always after the student assignments.
* **Outlook Calendar:** Midweek meeting events now include the "What Would You Say?" item, in the position chosen for the week. Before, it was left out.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.9 - 2026 Edition (16.10.2026)

* Meeting Editor: Added a “Position in schedule” option to the “What Would You Say?” item, letting you place it before or after the student items. The default is after the student items, and all built-in templates have been updated to respect this setting.
* The Time (in mins.) drop-downs for both “Discussion with Video” items on the Brochure window now offer durations from 1 to 15 minutes.
* Added Song 164 (Sing Out Joyfully to Jehovah) in all languages except Dutch

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.7 - 2026 Edition (01.10.2026)

* The News and Change Log pages are now standard web pages, so they will keep displaying correctly in all web browsers.
* Web browsers are dropping support for a feature that let schedule XML files open directly as web pages. If you share a schedule by linking straight to its XML file, that link may stop displaying properly. Meeting Schedule Assistant already turns most schedules into web pages itself, so most users won't notice any difference. If you find a schedule that no longer displays correctly, please let us know.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.6 - 2026 Edition (14.09.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Improved:** Small adjustment to the layout of the Meeting Editor.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.5 - 2026 Edition (06.09.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Songs 18, 38, 57, 64, 81, 108 and 125 are now available in Gujarati.

- **Internal:** Updated **Google Calendar Interface** NuGet Packages.
- **Internal**: Updated **MSA Tools** NuGet Packages.
- **Internal:** Updated **MSA Tools Library** NuGet Packages.
- **Internal**: Updated **WebView2** NuGet packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.4 - 2026 Edition (17.08.2026)

* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Minor bug fixes.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.3 - 2026 Edition (12.08.2026)

* ![Image](<lib/IMG\_New.png>) **Improved:** Added a **Show Material** submenu to the **Options** menu in the **Meeting Editor**. When this setting is enabled, the *What Would You Say?* material can now be included on workbook schedules. Several built‑in workbook templates have been updated to support this new option. Custom templates will need to be updated accordingly.
* ![Image](<lib/IMG\_New.png>) **Improved:** The name fields on the *What Would You Say?* window are now simple drop‑down lists rather than editable ones. This makes it easier to select who is giving the item and prevents accidental changes to the names.
* ![Image](<lib/IMG\_New.png>) **Improved:** We’ve made several behind‑the‑scenes enhancements to the **Meeting Editor** to make it smoother and easier to maintain. These improvements help ensure a more reliable experience when preparing your schedules.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Addressed multiple issues affecting navigation within the **Meeting Dates** list in the **Meeting Editor**.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Minor bug fixes.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.2 - 2026 Edition (10.08.2026)

* ![Image](<lib/IMG\_New.png>) **Improved:** The Padlock button has been enlarged, repositioned, and moved to the new button panel.
* ![Image](<lib/IMG\_New.png>) **Improved:**&nbsp; The Edit Special Events button has been enlarged, repositioned, converted into a Menu Button for clearer intent, and moved to the new button panel.
* ![Image](<lib/IMG\_New.png>) **Improved:** Added handy shortcut buttons to the Weekend Meeting Editor for **Reset Meeting Assignments** and **Auto‑Assign Settings**.
* ![Image](<lib/IMG\_New.png>) **Improved:** The **Chairman Notes** button has been moved to the new upper button panel.
* ![Image](<lib/IMG\_New.png>) **Improved:** All new buttons now display tooltips that support dark mode.
* ![Image](<lib/IMG\_New.png>) **Improved:** The Meeting Date drop-down on the Meeting Editor is now a List Control and supports dark mode.
* ![Image](<lib/IMG\_New.png>) **Improved:** The Date Picker and Time Picker now support dark mode.
* ![Image](<lib/IMG\_New.png>) **Improved:** The *Number of Classes* field is now a List Control instead of a drop‑down list.
* ![Image](<lib/IMG\_Language.png>) **Translations:** Updated **song 152** in Punjabi.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Pressing ENTER in an edit control or editable combo box no longer closes the editors.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Selecting a Speaker on the Weekend Meeting Editor now correctly updates the drop-down list with their assigned outlines at the top.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Middle and closing song titles on the schedule now display correctly in the Meeting Editor.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Selecting a Bible Reading study number now updates the schedule correctly.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.1 - 2026 Edition (31.07.2026)

* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Correct issue with using the Weekend Meeting Editor.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.7.0 - 2026 Edition (27.07.2026)

* ![Image](<lib/IMG\_Bug.png>) **Fixed:** *What Would You Say?* items now synchronise correctly with Google Calendar.
* ![Image](<lib/IMG\_New.png>) **User Interface:** The [Meeting Editor](<mwb-editor>) has been redesigned and now uses less screen space. A new tabbed interface separates Parts 1–2 and Part 3.
* ![Image](<lib/IMG\_New.png>) **User Interface:** The [Weekend Meeting Editor](<mwb-editor-weekend-meeting>) has received a similar redesign. It now features a tabbed interface with separate tabs for Public Talk, Watchtower Study, and Away Talks.
* ![Image](<lib/IMG\_New.png>) **User Interface:** As a result of these improvements, scrollbars are no longer required in either editor.
* ![Image](<lib/IMG\_New.png>) **High-DPI:** We have started improving support for high-DPI displays (text scaling). This requires providing graphics at multiple resolutions. This work is ongoing.
* **Maintenance:** Updated all supported NuGet packages to their latest compatible versions.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.6.3 - 2026 Edition (07.07.2026)

* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Corrected a second regression that prevented some GUI translations from updating properly.
* ![Image](<lib/IMG\_Language.png>) **Updated:** Spanish translations revised to match the updated phrasing in the November–December 2026 Meeting Workbook.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.6.2 - 2026 Edition (06.07.2026)

* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Public talk selection now correctly includes talks whose exclusion date begins *after* the relevant week. Previously, excluded talks were omitted even when the exclusion only applied from a later date.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Corrected a regression that caused some GUI translations to display incorrectly.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.6.1 - 2026 Edition (02.07.2026)

* ![Image](<lib/IMG\_New.png>) The Meeting Editor has been updated to correctly display multiple S-89 assignment slips per page. The S-89 templates must be re-downloaded or requested again to take advantage of this improvement.
* ![Image](<lib/IMG\_New.png>) The [Report Viewer](<msa-tools-report-viewer>) has been moved to the Tools menu.
* ![Image](<lib/IMG\_New.png>) The [Videoconferencing](<msa-database-specialevents-vconf>) window has been updated to match the look and feel of the [Memorial](<msa-database-specialevents-mem>) window.
* ![Image](<lib/IMG\_Bug.png>) Resolved an issue in the **Special Events database** where multiline formatting in the *Info Before* and *Info After* fields was being lost.
* ![Image](<lib/IMG\_Bug.png>) All built-in workbook templates have been updated to correctly display **Videoconferencing** events..
* ![Image](<lib/IMG\_Bug.png>) Fixed: Cosmetic issues.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.6.0 - 2026 Edition (23.06.2026)

* ![Image](<lib/IMG\_New.png>) Improved the existing **MSA** and **PTS** congregation importers for better accuracy and consistency
* ![Image](<lib/IMG\_New.png>) Improved the recently added **NWS Desktop** and **KHS** publisher **importers** for greater reliability
* ![Image](<lib/IMG\_New.png>) Added support for importing **congregations** from **MSA (CSV)**
* ![Image](<lib/IMG\_New.png>) Added support for importing **congregations** from **PTS (CSV)**
* ![Image](<lib/IMG\_New.png>) Added support for importing **congregations** from **NWS Desktop (CSV)**
* ![Image](<lib/IMG\_New.png>) Added support for importing **publishers** from **Deckhand (CSV)**
* ![Image](<lib/IMG\_New.png>) Added support for importing **publishers** from **Hourglass (JSON)**
* ![Image](<lib/IMG\_New.png>) Added support for importing **speakers** from **Hourglass (CSV)**
* ![Image](<lib/IMG\_New.png>) Added support for importing **speakers** from **NWS Desktop (CSV)**
* All importers are now grouped together on a dedicated **Import menu** in the **main application window** (see [Importing Data](<msa-import-menu>))
* ![Image](<lib/IMG\_New.png>) The importers available in the **Publishers Database** window can now also be accessed from its own **Import menu**
* ![Image](<lib/IMG\_New.png>) Added a link to the **Center Cursor on Screen** utility under **Tools \> More Tools**
* ![Image](<lib/IMG\_New.png>) Renamed **Backup Settings** and **Restore Settings** to [Backup](<msa-backup>) and [Restore](<msa-restore>) to better reflect that these commands apply to all program data, not just settings.
* ![Image](<lib/IMG\_New.png>) Added [Start Live Chat…](<msa-help-menu#START\_LIVE\_CHAT>) to the Help menu, providing real‑time assistance through a Tawk.to chat window.
* ![Image](<lib/IMG\_New.png>) Replaced the RSS Feed icon on the Social Icons Panel with a new Start Live Chat button, providing direct access to real‑time support via Tawk.to
* ![Image](<lib/IMG\_New.png>) Completed a major review and restructuring of the **online help documentation**, including improved navigation, updated menu topics, and clearer explanations throughout
* ![Image](<lib/IMG\_New.png>) Moved the [Reminders](<msa-database-reminders>) feature from the Options menu to the Database menu to better reflect that reminders are congregation data stored in the XML file.
* ![Image](<lib/IMG\_Bug.png>) Fixed: Minor issues.
* ![Image](<lib/IMG\_Bug.png>) Fixed: Cosmetic issues.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.5.1 - 2026 Edition (06.06.2026)

* ![Image](<lib/IMG\_New.png>) Added support for importing **speakers** from NWS Desktop (CSV)
* ![Image](<lib/IMG\_New.png>) Added support for importing **publishers** from NWS Desktop (CSV)
* ![Image](<lib/IMG\_New.png>) Added support for importing **publishers** from KHS (CSV)
* ![Image](<lib/IMG\_Language.png>) Corrected minor **Japanese translations**

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.5.0 - 2026 Edition (30.05.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Improved** the [Assignment Material](<mwb-editor-section4-material>) window with a clearer tab‑based layout and added full support for the new **What Would You Say?** item introduced in the September/October 2026 Meeting Workbooks.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Added** new [validation](<mwb-editor-data-validation>) errors for the **What Would You Say?** item, helping monthly data volunteers ensure the theme, material, and prompts are all correctly entered.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Introduced the new [What Would You Say?](<mwb-editor-section4-other-assign#WHAT\_WOULD\_YOU\_SAY>) assignment window, providing a dedicated interface for entering themes, material, and prompts from the Meeting Workbook.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Estonian** Public Talks database has been updated (**S-34-ST 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Finnish** Public Talks database has been updated (**S-34-ST 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **German** Public Talks database has been updated (**S-34-X 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Greek** Public Talks database has been updated (**S-34-G 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Gujarati** Public Talks database has been updated (**S-34-GU 2025**).

- ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Gun** Public Talks database has been updated (**S-34-EG 2025**).
- ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Haitian Creole** Public Talks database has been updated (**S-34-CR 2024**).
- ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Hindi** Public Talks database has been updated (**S-34-HI 2026**).
- ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Hungarian** Public Talks database has been updated (**S-34-H 2026**).
- ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Fixed an issue with the new interactive worksheet.
- **Internal**: Updated **WebView2** NuGet packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.4.2 - 2026 Edition (04.05.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Armenian** Public Talks database has been updated (**S-34-REA 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Bulgarian** Public Talks database has been updated (**S-34-BL 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Cebuano** Public Talks database has been updated (**S-34-CV 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Chinese Simplified** Public Talks database has been updated (**S-34-CHS 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Cibemba** Public Talks database has been updated (**S-34-CW 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Croatian** Public Talks database has been updated (**S-34-C 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Czech** Public Talks database has been updated (**S-34-B 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Danish** Public Talks database has been updated (**S-34-D 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **English** Public Talks database has been updated (**S-34-E 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Vietnamese** Public Talks database has been updated (**S-34-VT 2026**).

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.4.1 - 2026 Edition (26.04.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Songs 14, 17, 23, 68, 89, 111, 120 and 129 are now available in Gujarati.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Afrikaans** Public Talks database has been updated (**S-34-AF 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Albanian** Public Talks database has been updated (**S-34-AL 2025**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Amharic** Public Talks database has been updated (**S-34-AM 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Arabic** Public Talks database has been updated (**S-34-A 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Dutch** Public Talks database has been updated (**S-34-O 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **French** Public Talks database has been updated (**S-34-F 2025**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Italian** Public Talks database has been updated (**S-34-I 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Portuguese Brazil** Public Talks database has been updated (**S-34-T 2025**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Spanish** Public Talks database has been updated (**S-34-S 2026**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Tagalog** Public Talks database has been updated (**S-34-TG 2025**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Turkish** Public Talks database has been updated (**S-34-TK 2025**).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Zulu** Public Talks database has been updated (**S-34-ZU 2024**).

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.4.0 - 2026 Edition (15.04.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Added [Screen Capture](<mwb-editor-tools-menu#SCREEN\_CAPTURE>) to the **Tools** menu (Shift + LWin + S) to launch the Windows Snipping Tool overlay for quick screen captures.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Renamed *Worksheet‑New‑Look* to **Worksheet‑S‑140‑New‑Look**, now using the improved XML data in the Meeting Editor.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Enhanced the **Worksheet‑S‑140‑New‑Look** template with Scroll to Top, AV Team duties, and support for Weekend Meeting and Memorial worksheets.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Added a new [Display Options](<mwb-editor-display-options>) menu in the Meeting Editor to choose which worksheet types are shown; this currently applies only to the new Worksheet‑S‑140‑New‑Look template.
* ![Image](<lib/IMG\_Language.png>) ![Image](<lib/IMG\_MWB.png>) Updated meeting songs: added **song 163** in many languages and refreshed **song 152** in Saramaccan.
* ![Image](<lib/IMG\_New.png>) Updated Public Talk titles: English 47, 103, 112, 131, 132, 166
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Improved the **Submit Talk Updates** feature: talk data is now sorted by talk number and the CategoryId field is correctly included.
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Applied minor cosmetic refinements to the **Storage Manager** within the new worksheet.
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Fixed an issue where the **Notes** caption was always visible on the new worksheet.
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Fixed duplicate popup messages after updating meeting attendance via Weekly Overview.
* ![Image](<lib/IMG\_Bug.png>) Fixed an issue in [Advanced Filters](<msa-talkdb-manage-pt-filters#ADVANCED\_FILTERS>) where **date comparisons** incorrectly included the time component, causing some date‑based filters (such as Last Given or Outline Date) to return unexpected results.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.3.7 - 2026 Edition (03.04.2026)

* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Fixed a bug in the **Meeting Editor** where the **tab control** (used to change the view mode) became **disabled** whenever there was a special event, such as the Memorial.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Implemented the new [Interactive Worksheet](<mwb-editor-worksheet>) template, now using Bootstrap 5 and Font Awesome 7. This update also adds support for custom notes in several areas of the worksheet.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Introduced a [This Week](<mwb-editor-section1#WEEK\_OF\_MEETING>) button in the **Meeting Editor**, making it easy to jump straight back to the current week whenever it’s available.
* ![Image](<lib/IMG\_New.png>) You can now keep [Meeting Attendance](<msa-week-overview#UPDATING\_MEETING\_ATTENDANCE>) up to date directly from the **Weekly Overview** panel on the main window.
* ![Image](<lib/IMG\_New.png>) Did you know you can adjust the [zoom level](<msa#ADJUSTING\_THE\_ZOOM\_LEVEL>) of the **News Feed** panel on the main window? Your chosen zoom level is now remembered.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.3.4 - 2026 Edition (18.03.2026)

* ![Image](<lib/IMG\_Bug.png>) Fixed an issue where [Auto Assign](<srr-editor-auto-assign-menu#AUTO>) could crash if an assignment had no eligible names (reported on [GitHub](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/175> "target=\"\_blank\"")).
* **Internal**: Updated **WebView2** NuGet packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.3.3 - 2026 Edition (04.03.2026)

* ![Image](<lib/IMG\_Bug.png>) Fixed an issue with [Copy Special Event](<msa-database-special-events#COPYEVENT>) for dark mode users ([Google Groups Discussion](<https://groups.google.com/g/meeting-schedule-assistant-support/c/8n2684-3lL0> "target=\"\_blank\"")).
* ![Image](<lib/IMG\_Bug.png>) Fixed an issue where the checkbox focus rectangle rendered incorrectly in dark mode. The bug only affected right‑aligned checkboxes.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.3.2 - 2026 Edition (02.03.2026)

* ![Image](<lib/IMG\_New.png>) Added a **Google Groups** icon to the [Social Icons](<msa#SOCIAL\_ICON\_NEWS\_FEED>) panel, linking to the new support community at [https://groups.google.com/g/meeting-schedule-assistant-support](<https://groups.google.com/g/meeting-schedule-assistant-support> "target=\"\_blank\"").
* ![Image](<lib/IMG\_New.png>) Added new [Additional Filters](<msa-talkdb-manage-public-talks#ADDITIONAL\_FILTERS>) to the **Public Talk Manager**, providing quick toggle‑based options such as Has Media, Booked, Never Given, and Unassigned.
* ![Image](<lib/IMG\_New.png>) Introduced [Advanced Filters](<msa-talkdb-manage-public-talks#ADVANCED\_FILTERS>) in the **Public Talk Manager**, enabling precise filtering by type (Date, Number, Text), operator (Equals, Contains, etc.), and value.
* Internal: Updated internal libraries ([Scintilla](<https://www.scintilla.org/> "target=\"\_blank\"") version 5.6.0).
* Internal: Updated internal libraries ([Lexilla](<https://www.scintilla.org/Lexilla.html> "target=\"\_blank\"") version 5.4.7).

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.3.0 - 2026 Edition (21.02.2026)

* ![Image](<lib/IMG\_New.png>)**Updated:** **Public Talk Manager** now uses a [menu button](<msa-talkdb-manage-public-talks#TALK\_UPDATES>) and supports **bulk submission** of updated talk information.
* **Internal:** Updated **Google Calendar Interface** NuGet Packages.
* **Internal:** Updated **MSA Tools** NuGet Packages.
* **Internal:** Updated **MSA Tools Library** NuGet Packages.
* **Internal**: Updated **WebView2** NuGet packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.2.2 - 2026 Edition (31.01.2026)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Songs 1 and 79 are now available in Gujarati.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update Arabic outlines: 47, 63, 112 and 131.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.2.1 - 2026 Edition (01.01.2026)

* ![Image](<lib/IMG\_New.png>) **New Attendance Trends Report:** Added a new interactive "Trends Chart" report. This report uses a dynamic line graph to visualize attendance patterns over time, featuring interactive tooltips that display specific figures when hovering over data points.
* ![Image](<lib/IMG\_New.png>) **Data Accuracy Optimization**: Updated attendance reports and average calculations to automatically exclude meetings with zero attendance. This ensures that averages remain accurate and that trend charts are not skewed by missing data or cancelled meetings due to special events like the Memorial.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.2.0 - 2026 Edition (29.12.2025)

* ![Image](<lib/IMG\_New.png>) [Meeting Attendance](<msa-meeting-attendance>): Added a new window featuring calendar-based date selection, automatic totals/averages, and integration with the **Database Report Viewer**.
* ![Image](<lib/IMG\_New.png>) **Database Report Viewer**: Updated to support Meeting Attendance data, including a new dedicated tab, [setup](<msa-attend-report-viewer-setup>) window, and two built-in reports (*Averages by Month* and *Averages by Period*).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Added Song 162 in Haitian Creole.. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/169> "target=\"\_blank\""))

- ![Image](<lib/IMG\_Bug.png>) UI: Resolved an issue in dark mode where the focus rectangle was misaligned with the text labels.

* **Internal**: Updated WebView2 NuGet package to the latest version.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.1.7 - 2026 Edition (01.12.2025)

* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_SRR.png>) Better dark mode handling when [showing assignment conflicts](<srr-editor-auto-assign-menu#CONFLICTS>) in the **Assignments Editor**, improving clarity and readability.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.1.6 - 2026 Edition (23.11.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 162 now available in Cinyanja. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/169> "target=\"\_blank\""))
* ![Image](<lib/IMG\_New.png>) It is now possible to [navigate](<msa#WEEK\_OVERVIEW>) between history weeks on the main application window.
* Internal: Updated internal libraries ([Scintilla](<https://www.scintilla.org/> "target=\"\_blank\"") version 5.5.8).
* Internal: Updated internal libraries ([Lexilla](<https://www.scintilla.org/Lexilla.html> "target=\"\_blank\"") version 5.4.6).
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.1.5 - 2026 Edition (15.11.2025)

* ![Image](<lib/IMG\_Bug.png>) Fixed: Resolved an issue where dark mode users were getting a dark background on printed output. This was caused by enabling WebView2’s “default background colour” feature to prevent the initial flash before the viewer initialized, which inadvertently made the dark background part of the printed content. The change has now been reverted — although the viewer may momentarily flash again, printed pages will display correctly.

- Internal: Updated **WebView2** NuGet package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.1.4 - 2026 Edition (13.11.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Songs 51, 72, 85 and 88 are now available in Gujarati.
* ![Image](<lib/IMG\_New.png>) You can now export data to the **iCalendar (ICS) file format** directly from both the [Meeting Editor](<mwb-editor-file-menu#EXPORT>) and [Assignment Editor](<srr-editor-file-menu#EXPORT>), making it easier to share schedules with external calendar applications.
* ![Image](<lib/IMG\_New.png>) The **Calendar Options** window has been improved. A new [Common Settings](<msa-options-calendars-common>) page has been added and is shared by all calendar features (such as Outlook, Google, and iCalendar).

- ![Image](<lib/IMG\_Bug.png>) Resolved a bug that occurred during startup when reading the special event database. The "All Day" setting was not being processed correctly, which led the Meeting Editor to incorrectly indicate that special events had been updated.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.1.3 - 2026 Edition (23.10.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **New Feature – Reset Meeting Assignments:** A new option, **Reset Meeting Assignments**, has been added to the [Edit](<mwb-editor-edit-menu#RESET>) menu in the **Meeting Editor**. This allows you to clear selected meeting assignments for one or more weeks — ideal for removing outdated or incorrect entries before rescheduling. For step-by-step guidance, refer to the&nbsp; [Reset Meeting Assignments](<mwb-editor-edit-reset>) instructions.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **New Feature – Check for Latest Schedule Info:** You can now access the[ Check for Latest Schedule Information](<mwb-editor-help-menu#CHECK\_FOR\_MWB\_DATA>) feature directly from the Help menu inside the **Meeting Editor**. This makes it easier to verify whether newer Meeting Workbook data is available to request — without switching back to the main window.
* ![Image](<lib/IMG\_Language.png>) ![Image](<lib/IMG\_MWB.png>) **Hebrew Support for S-89 (11/23 Edition):** The S-89 template (November 2023 edition) is now available in Hebrew. To access it, please request the new template through the usual process.
* ![Image](<lib/IMG\_New.png>) **New Feature – Social Icons Panel**: The Social Icons [panel](<msa#SOCIAL\_ICON\_NEWS\_FEED>) now includes a direct link to the **Support Forum**, making it easier to follow updates, share feedback, and connect with the community.
* ![Image](<lib/IMG\_Bug.png>) Minor improvements for dark mode theme.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.1.0 - 2026 Edition (13.10.2025)

* ![Image](<lib/IMG\_New.png>) Added a [News and Articles](<msa#SOCIAL\_ICON\_NEWS\_FEED>) feed to the main application window. This feature requires an active internet connection and displays the latest updates about Meeting Schedule Assistant, including version announcements and workbook availability. Key articles may be pinned for quick access.
* ![Image](<lib/IMG\_New.png>) The main application window now features two [grippers](<msa#GRIPPERS>), giving you greater control over how the window is arranged. You can adjust the layout more flexibly to suit your preferences.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 162 now available in Saramaccan. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/169> "target=\"\_blank\""))
* Internal: Updated internal libraries. ([Guideline Support Library](<https://github.com/microsoft/GSL?tab=readme-ov-file#readme> "target=\"\_blank\"") version 4.2.0)
* Internal: Updated library. ([Boost](<https://www.boost.org/> "target=\"\_blank\"") version 1.89.0)

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 26.0.0 - 2026 Edition (05.10.2025)

* ![Image](<lib/IMG\_New.png>) Added a new option to [import publishers](<msa-import-publishers-deckhand>) directly from a **Deckhand** CSV file. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/167> "target=\"\_blank\""))
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 162 now available in many languages. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/169> "target=\"\_blank\""))
* ![Image](<lib/IMG\_Language.png>) Implemented partial **Hebrew** translation. Grateful thanks to our brother who reached out to provide and maintain this new translation.
* ![Image](<lib/IMG\_Bug.png>) Fixed an issue with the [Report Viewer](<msa-tools-report-viewer>) where the view was not being updated whenever you changed the report mode or updated the report settings.
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.
* Internal: Updated **MSA Tools Library** NuGet Packages.
* Internal: Updated **WebView2** NuGet package.

## Navigation

* Parent topic: [Meeting Schedule Assistant](<MeetingScheduleAssistant>)
* Previous topic: [Editors](<msa-editors>)
* Next topic: [Contacting Me](<contact-form>)