# Revision History

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.9 - 2025 Edition (xx.09.2025)

* ![Image](<lib/IMG\_New.png>) Added a new option to [import publishers](<msa-publishers-db-import-deck>) directly from a **Deckhand** CSV file.&nbsp; &nbsp; (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/167> "target=\"\_blank\""))
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 162 now available in many languages. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/169> "target=\"\_blank\""))
* ![Image](<lib/IMG\_Language.png>) Implemented partial **Hebrew** translation. Grateful thanks to our brother who reached out to provide and maintain this new translation.
* ![Image](<lib/IMG\_Bug.png>) Fixed an issue with the [Report Viewer](<msa-congdb-report-viewer>).

- Internal: Updated **WebView2** NuGet package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.8 - 2025 Edition (08.09.2025)

* ![Image](<lib/IMG\_Language.png>) Implemented partial **Thai** translation. Grateful thanks to our brother who reached out to provide and maintain this new translation.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.7 - 2025 Edition (14.08.2025)

* ![Image](<lib/IMG\_New.png>) Added a [View Log](<msa-help-menu#ABOUT>) menu button to the About window, providing quick access to recent error and installation logs, as well as their folders in File Explorer.

- Internal: Updated **WebView2** NuGet package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.6 - 2025 Edition (07.08.2025)

* ![Image](<lib/IMG\_New.png>) Added a new **social icons panel** to the main application window, giving quick access to various application resources. [Learn more](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/159> "target=\"\_blank\"").
* ![Image](<lib/IMG\_Bug.png>) Fixed an issue affecting **32-bit users** where email and Outlook calendar features required the .NET 8 64-bit runtime. These features now work as expected. [Details here](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/160> "target=\"\_blank\"").

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.5 - 2025 Edition (03.08.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Added new hotkey (Shift + F6) to import English [schedule Information](<mwb-editor-file-menu#IMPORT\_SCHEDULE\_INFO>) in the Meeting Editor, regardless of the active language.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) New option to automatically detect when updated schedule information is available for your selected language. Configure this in [Check for Update](<msa-options-check-for-update>) settings (internet connection required).
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Anonymous statistics can now be submitted again when requesting monthly workbook data. This replaces the recently removed feature. Submitting data is optional, can be toggled in Check for Updates settings, and requires an internet connection.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.4 - 2025 Edition (28.07.2025)

* ![Image](<lib/IMG\_Bug.png>) Fixed an issue with the [Google Email Authorization](<msa-options-email-google>) functionality.

- ![Image](<lib/IMG\_New.png>) Added [Check for Latest Schedule Information](<msa-help-menu#CHECK\_FOR\_MWB\_DATA>) option to the Help menu, with support for requesting data automatically via email.
- ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Added [Import Schedule Information](<mwb-editor-file-menu#IMPORT\_SCHEDULE\_INFO>) option to the **File** menu in the Meeting Editor.
- ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Spanish** outlines 83, 99, 115, 134, 147.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.3 - 2025 Edition (22.07.2025)

* ![Image](<lib/IMG\_New.png>) Added **Public Talk** report samples shortcut to Report Viewer [Help](<msa-report-viewer-menu-help>) menu&nbsp;
* ![Image](<lib/IMG\_New.png>) Added [Go to Line](<msa-advanced-editor-menu-search>) feature to the Script Editor.
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.
* Internal: Updated **MSA Tools Library** NuGet Packages.
* Internal: Updated **WebView2** NuGet package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.2 - 2025 Edition (10.07.2025)

* Added **Group Overseer** and **Group Assistant** drop-downs to the [Field Service Group Manager](<msa-group-manager#GROUP\_OVERSEER\_AND\_ASSISTANT>), allowing assignment of responsible brothers for each group. A red border highlights if either field is left unassigned.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.1 - 2025 Edition (04.07.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Songs 20, 22, 34, 36, 52, 54, 74, 93, 97, 121 and 140 are now available in Gujarati.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.6.0 - 2025 Edition (01.07.2025)

* ![Image](<lib/IMG\_Language.png>) Implemented partial **Cinyanja** translation, a language used by many congregations in Zambia. Grateful thanks to our brother who reached out to provide and maintain this new translation.
* ![Image](<lib/IMG\_New.png>) Added [File](<msa-report-viewer-menu-file>) menu to the Report Viewer with options to export to HTML/PDF, preview in a browser, or print the report.
* ![Image](<lib/IMG\_New.png>) Added [Edit](<msa-report-viewer-menu-edit>) menu with clipboard actions and a Find feature for easier content navigation.
* ![Image](<lib/IMG\_New.png>) Added [View](<msa-report-viewer-menu-view>) menu to control zoom level and refresh the displayed report.
* ![Image](<lib/IMG\_New.png>) Added [Help](<msa-report-viewer-menu-help>) menu with a convenient shortcut to online sample templates.
* ![Image](<lib/IMG\_New.png>) Added built-in **Publisher History (Midweek Meeting)** template to the Report Viewer, including a new [setup](<msa-pubdb-report-viewer-setup>) window to customize the report’s look and feel.
* ![Image](<lib/IMG\_Bug.png>) Fixed an issue in the **Publisher Assignment History** template where column headings did not display correctly in right-to-left languages.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** Resolved an issue where the [Apply and Add](<msa-congdb-manage-speakers#APPLY>) function in the *Speaker* dialog did not reset the **Jump to Talk** and **Talk numbers** fields after adding a speaker.
* ![Image](<lib/IMG\_Bug.png>) **Fixed:** **Speaker** dropdown in the **Congregation** dialog now refreshes correctly when "Apply \& Add" is used in the [Speakers](<msa-congdb-manage-speakers>) window, even if the subsequent addition is cancelled.
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) **Fixed:** Custom colour setting for [Ministerial Servants](<msa-database-options#TEXT\_COLOURS>) was being ignored and overridden by the default blue. The selected colour from **Database Options** is now correctly applied throughout the application.
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) **Fixed:** Resolved an issue where the [Talk History](<mwb-editor-weekend-meeting#TALK\_HISTORY>) grid was not updating when a **speaker** was selected via the **Assignment History** grid in the **Weekend Meeting Editor**. It now refreshes correctly to show the speaker's past talks.
* ![Image](<lib/IMG\_MWB.png>) The provision of monthly data for the Meeting Editor has been suspended.
* Internal: Updated internal libraries ([Scintilla](<https://www.scintilla.org/> "target=\"\_blank\"") version 5.5.7).
* Internal: Updated internal libraries ([Lexilla](<https://www.scintilla.org/Lexilla.html> "target=\"\_blank\"") version 5.4.5).

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.5.0 - 2025 Edition (17.06.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Updated Arabic translation.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Updated Sesotho (South Africa) — Outline 58.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Assignment History**: Added a shortcut to customize the [filter](<mwb-editor-section6#FILTERING>) drop-down list.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Meeting Editor**: Added a shortcut to customize the [note](<mwb-editor-section1#NOTE>), [theme](<mwb-editor-section5#LIVING\_ITEMS>) and [method](<mwb-editor-section5#LIVING\_ITEMS>) drop-down lists.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Student Material**: Added shortcuts to customize the [assignment type](<mwb-editor-section3-material>) and [material](<mwb-editor-section3-material>) drop-down lists.
* ![Image](<lib/IMG\_Bug.png>) **Bug Fix**: Resolved an issue affecting [updates](<msa-database-publictalks#UPDATE>) to public talk outlines in a few specific languages.
* Internal: Updated **WebView2** NuGet package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.9 - 2025 Edition (03.06.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **English** outlines 83, 99, 115, 134, 147, 182.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Romanian** outlines 83, 99, 115, 134, 147.
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.
* Internal: Updated security tokens

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.8 - 2025 Edition (13.05.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) Add the "Last as a student" column to the [Student Selector Window](<mwb-editor-selecting-students>) for Bible Reading and Talk. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/138> "target=\"\_blank\""))
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Arabic** outlines 83, 99, 115, 134, 147.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Danish** outlines 83, 99, 115, 134, 147, 182.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Gujarati** outlines 107. 108, 121, 132, 166.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Italian** outlines 83, 99, 115, 134, 147, 182.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Public Talks**: Update **Portuguese Brazil** outlines 83, 99, 115, 134, 147, 182.
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) Colour of icons on WebView2 context menu on Light mode. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/136> "target=\"\_blank\""))
* Internal: Updated **WebView2** NuGet Package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.7 - 2025 Edition (01.05.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 161 now available in Saramaccan. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/132> "target=\"\_blank\""))
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.
* Internal: Updated **MSA Tools Library** NuGet Packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.6 - 2025 Edition (11.04.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 161 now available in Haitian Creole. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/132>))
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) **Importing**: Importing Duty information from CSV during Circuit Visit. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/135>))
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) **Assignment History**: Missing assignment history during Special Talk week. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/134>))
* Internal: Updated **WebView2** NuGet Package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.5 - 2025 Edition (03.04.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 161 now available in Aukan, Gun, Malagasy and Tamil. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/132>))

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.4 - 2025 Edition (29.03.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 160 now available in Sranatongo, Tsonga and Zulu. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/121>))
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 161 now available in French, Hindi, Lingala, Maltese, Punjabi, and Sranatongo. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/132>))

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.3 - 2025 Edition (19.03.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 161 now available in many languages. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/132>))

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.2 - 2025 Edition (18.03.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 160 now available in Sesotho (South Africa). (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/121>))
* ![Image](<lib/IMG\_Bug.png>) Minor improvements for dark mode theme.
* Internal: Updated internal libraries ([Chilkat](<https://www.chilkatsoft.com/> "target=\"\_blank\"") version 10.1.3).
* Internal: Updated internal libraries ([Scintilla](<https://www.scintilla.org/> "target=\"\_blank\"") version 5.5.5).
* Internal: Updated internal libraries ([Lexilla](<https://www.scintilla.org/Lexilla.html> "target=\"\_blank\"") version 5.4.3).

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.1 - 2025 Edition (14.03.2025)

* ![Image](<lib/IMG\_Bug.png>) **Publishers Assignment Report**: Several assignment headings were missing from this built-in report. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/129>))
* ![Image](<lib/IMG\_Bug.png>) [Field Service Group Manager](<msa-group-manager>): In some cases, specifically when removing one or more publishers from all groups, the changes were not saved. This issue has been fixed. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/130>))
* ![Image](<lib/IMG\_Bug.png>) Minor improvements for dark mode theme.
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.
* Internal: Updated **MSA Tools Library** NuGet Packages.
* Internal: Updated **WebView2** NuGet Package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.4.0 - 2025 Edition (06.03.2025)

* ![Image](<lib/IMG\_New.png>) [Appearance](<msa-options-menu#APPEARANCE>): Added support for light, dark, and automatic colour modes.
* ![Image](<lib/IMG\_New.png>) [Memorial Event](<msa-database-specialevents-mem>): You can now assign the brothers to offer prayers over the Memorial emblems. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/128>))
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 160 now available in many languages. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/121>))
* ![Image](<lib/IMG\_Bug.png>) ![Image](<lib/IMG\_MWB.png>) **Meeting Times**: Updating the Special Events database caused meeting times to display incorrectly in the Meeting Editor. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/127>))
* ![Image](<lib/IMG\_Bug.png>) [Schedule Types](<msa-options-settings#SCHEDULE\_TYPES>): Fix critical bug with deleting a Schedule Type.
* Internal: Updated **WebView2** NuGet Package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.3.1 - 2025 Edition (26.01.2025)

* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 160 now available in Arabic and Twi. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/121>))
* Internal: Updated **WebView2** NuGet Package.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.3.0 - 2025 Edition (21.01.2025)

* ![Image](<lib/IMG\_New.png>) **Automatic Indent**: Improved Script Editor to apply indentation based on the previous line. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/123>))
* ![Image](<lib/IMG\_New.png>) [**Auto-complete**](<msa-advanced-editor#AUTOCOMPLETE\_LIST>) **support added**: The Script Editor now supports auto-complete lists, providing relevant suggestions as you type. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/76>))
* ![Image](<lib/IMG\_New.png>) [**Call tip**](<msa-advanced-editor#CALL\_TIPS>) **functionality introduced**: When hovering over a function name, the Script Editor displays the function’s parameters for better context. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/77>))
* ![Image](<lib/IMG\_New.png>) [Indentation Settings](<msa-adv-menu-edit-indent>): The Script Editor now allows customization of tab and indentation settings, giving you greater control over code formatting. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/75>))
* ![Image](<lib/IMG\_New.png>) **Find Entries**: The Find feature feature has now been added to the [Public Talks Manager](<msa-talkdb-manage-public-talks#FIND>), allowing you to search for relevant information for quicker and more efficient access. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/118>))
* ![Image](<lib/IMG\_New.png>) [Find Entries](<msa-database-find#MATCH>): Finding by number now includes its own dedicated set of matching criteria options, such as 'Must Be,' 'Must Be Greater Than,' and more.
* ![Image](<lib/IMG\_New.png>) [Find by Number](<msa-congdb-manage-congregations#FIIND>): The Congregation Manager’s search functionality has been enhanced to include the "Find by Number" option. This new feature allows you to search specifically for talk numbers associated with each speaker.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) [Date Range](<mwb-editor-edit-menu#DATE\_RANGE>): The schedule's date range can now be adjusted up to 52 weeks into the future, an increase from the previous limit of 10 weeks. Please note that extending the range to include a large number of weeks may impact performance while using the editor.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Sing Out Joyfully**: Song 160 now available in many languages. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/121>))
* Internal: Updated internal libraries ([Guideline Support Library](<https://github.com/microsoft/GSL?tab=readme-ov-file#readme> "target=\"\_blank\"") version 4.1.0).
* Internal: Updated internal libraries ([Boost](<https://www.boost.org/> "target=\"\_blank\"") version 1.87.0).
* Internal: Updated internal libraries ([Chilkat](<https://www.chilkatsoft.com/> "target=\"\_blank\"") version 10.1.0).
* Internal: Updated internal libraries ([Scintilla](<https://www.scintilla.org/> "target=\"\_blank\"") version 5.5.4).
* Internal: Updated internal libraries ([Lexilla](<https://www.scintilla.org/Lexilla.html> "target=\"\_blank\"") version 5.4.2).

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.2.2 - 2025 Edition (03.01.2025)

* ![Image](<lib/IMG\_Bug.png>) [Updating Public Talks](<msa-database-publictalks#UPDATE>): The update mechanism previously did not work correctly for some languages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.2.1 - 2025 Edition (01.01.2025)

* ![Image](<lib/IMG\_Bug.png>) [Time Changes Manager](<msa-congdb-times-manager>): Fixed a bug with the meeting time manager.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.2.0 - 2025 Edition (01.01.2025)

* ![Image](<lib/IMG\_New.png>) [Find Entries](<msa-database-find>): A new Find feature has been added to the Congregation Manager, allowing you to search for relevant information by text or date for quicker and more efficient access. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/102>))
* ![Image](<lib/IMG\_New.png>) [Jump To](<msa-congdb-manage-speakers#JUMP\_TO>): A new Jump To feature has been added to the Speaker window. This allows you to quickly locate talks in the list. As you type in the edit box, the list automatically highlights the first matching talk. Use the spinner control to navigate to the next or previous match in the list. (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/117>))
* ![Image](<lib/IMG\_New.png>) **Speaker Memo Info**: This information is now displayed in read-only mode in the [Congregation Manager](<msa-congdb-manage-congregations>) window and is integrated with the Find/Find Next functionality.
* ![Image](<lib/IMG\_Bug.png>) **Default Availability**: When adding new publishers or speakers, the lists of dates for their availability now default to checked, indicating that they are available.
* ![Image](<lib/IMG\_Bug.png>)**Reset Button**: The "Clear All Dates" button in the Speaker window has been renamed to "Reset." Clicking it now selects all dates, indicating full availability.&nbsp; (Based on GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/119>))
* Internal: Updated **MSA Tools** NuGet Packages.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.1.0 - 2025 Edition (17.12.2024)

* ![Image](<lib/IMG\_New.png>) [Field Ministry Manager](<msa-field-ministry-manager>): A new tool for organizing and managing field ministry meetings. Schedule multiple meetings across different days, specify times and locations, and assign conductors directly in the app. (GitHub [discussion](<https://github.com/ajtruckle/meeting-schedule-assistant-support/issues/116> "target=\"\_blank\""))
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Customizable Ministry Arrangements**: Use the [Field Ministry Manager](<mwb-editor-database-menu#MINISTRY\_MANAGER>) in the Meeting Editor to tailor ministry schedules for specific weeks. Changes are saved within the data file, ensuring they’re retained, and you can update default arrangements to apply to future weeks.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **New Default Setting**: In the Meeting Editor, decide whether Field Ministry information should appear on your schedules by activating a new [default](<mwb-editor-options-menu#SET\_DEFAULTS>) option.
* ![Image](<lib/IMG\_New.png>) ![Image](<lib/IMG\_MWB.png>) **Workbook Template Updates**: Built-in Workbook templates now include Field Ministry details when the corresponding setting is enabled.
* ![Image](<lib/IMG\_New.png>) **Field Ministry Assignments Template**: New template has been added to the [Report Viewer](<msa-database-menu#REPORT\_VIEWER>) that allows you to display default Field Ministry arrangements in a clear, visually appealing report format.
* ![Image](<lib/IMG\_Language.png>) **Lingala**: Updated translations to match latest meeting workbooks.

## ![New Version Icon](<lib/IMG\_NewVersion.png>)Version 25.0.0 - 2025 Edition (29.11.2024)

* ![Image](<lib/IMG\_New.png>) The Congregation Report Viewer has been removed from the main toolbar and replaced with the option to display the [Congregation Manager](<msa-congdb-manage-congregations>).
* ![Image](<lib/IMG\_New.png>) A new [Congregation Manager](<msa-congdb-manage-congregations>) has been introduced, making it significantly easier to add, edit, or remove congregations and speakers. This streamlined system replaces the previous menu-based navigation, offering a more efficient and user-friendly experience.
* Internal: Updated **Google Calendar Interface** NuGet Packages.
* Internal: Updated **MSA Tools** NuGet Packages.
* Internal: Updated **MSA Tools Library** NuGet Packages.
* Internal: Updated **WebView2** NuGet Package.

[](<MARKDOWN>)

[Meeting Schedule Assistant 24.0](<msa-revision-history-v24>)

