# Archived Revision History 19.0

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.2.0 - 2019 Edition** (3rd September 2019)

* &nbsp;
  * Bug: Assignment History Not Being Retained. (MantisBT: 0000850)

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.9 - 2019 Edition** (25th August 2019)

* &nbsp;
  * Translations: Updated *Sing Out Joyfully to Jehovah* in **Tamil**.
  * Bug: Third RV on S-89. Now resolved. (MantisBT: 0000846)
  * Minor bug fixes.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.8 - 2019 Edition** (10th August 2019)

* &nbsp;
  * Translations: Updated *Sing Out Joyfully to Jehovah* in **Tamil**.
  * Minor bug fixes.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.7 - 2019 Edition** (6th July 2019)

* &nbsp;
  * Bug: Could not use [Check for Latest Schedule Information](<msa-help-menu#CHECK\_LATEST\_INFORMATION>) and [Download Schedule Information](<mwb-editor-file-menu#DOWNLOAD\_SCHEDULE\_INFORMATION>) tools on new installations. Now resolved. (MantisBT: 0000842)

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.6 - 2019 Edition** (28th June 2019)

* &nbsp;
  * Bug: [Meeting Editor](<mwb-editor>) was not showing **conflicts of assignment**.
  * Update: **Meeting Editor** now **prompts** you about **resetting assignments** when you [remove](<mwb-editor-section1#SPECIAL\_EVENTS>) a special event.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.5 - 2019 Edition** (24th June 2019)

* &nbsp;
  * Update: *Meeting Schedule Assistant* **no longer** comes installed with **help documentation**. This is to keep the main **setup** executable **file size** to a **minimum**. From now on the application will provide any help topics by taking you to the [online](<https://help-msa.publictalksoftware.co.uk>) help documentation instead.\
\
However, a new feature has been implemented to allow you to make the help documentation available [offline](<msa-options-settings#OFFLINE\_HELP\_DOCUMENTATION>).\
\
**In addition**, the **installer** will **detect** if you had opted to use offline documentation and will **download** it during the **installation** procedure.
  * Minor bug fixes.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.4 - 2019 Edition** (20th June 2019)

* &nbsp;
  * Update: Special Events for [Foreign-Language Groups](<msa-database-special-events#FOREIGN\_LANGUAGE\_GROUP>). (MantisBT: 0000838).
  * Update: [Auxiliary Classes](<mwb-editor-section3#AUX\_CLASSROOM>) can now be assigned during the Circuit Visit. This is when you are using [Foreign Language Group](<mwb-editor-foreign-lg>) mode. This change is in harmony with the **S-38 instructions, paragraph 10**. (MantisBT: 0000839).
  * Update: Implemented a **new tool** for [Monthly Volunteers](<mwb-editor-data-volunteering>). Gmail users are no longer required to [allow less secure apps](<https://support.google.com/accounts/answer/6010255?hl=en> "target=\"\_blank\"") in their profile. Instead, go to the **Email Settings** window and click the new [Connect to Google](<msa-options-email#CONNECT\_TO\_GOOGLE>) check option. This new tool needs to be **authorised**. Read about the authorisation process [here](<msa-options-email-google>). (MantisBT: 0000840).
  * Update: [Preview in Browser](<mwb-editor-file-menu#PREVIEW\_IN\_BROWSER>) feature has been improved. You can now preview the schedule in a number of different Internet Browsers (if they are installed).
  * Minor bug fixes.

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.3 - 2019 Edition** (16th May 2019)

* &nbsp;
  * Update: Removed email scope from Google Sync utility - you might have to [authenticate](<msa-calendars-google-auth>) again.\
Note: [Monthly Volunteers](<mwb-editor-data-volunteering>) who use GMail will need to:
1) &nbsp;

   1) &nbsp;

      1) Change their GMail account online to [allow less secure apps](<https://support.google.com/accounts/answer/6010255?hl=en> "target=\"\_blank\"").
      1) Consider using another email provider for [sending](<msa-options-email>) the data to me.
      1) **Manually** email me the monthly data.
* &nbsp;

  * Update: [Treasures 1](<mwb-editor-section3#TREASURES\_ITEMS>) item **Meeting Editor** now has "Talk with Videos" in the dropdown list of methods.
  * Bug: Brother's Names still listed in [Auto Assign Single Column](<srr-editor-assign-single-column>) feature despite being removed from an assignment (MantisBT: 0000830).
  * Bug: Incorrect material when the student item is a video (MantisBT: 0000833).
  * Bug: The student material [Reset](<mwb-editor-section4#EDIT\_STUDENT\_MATERIAL\_RESET>) feature was incorrectly setting the student item **times** (MantisBT: 0000835).
  * Bug: The student material [Reset](<mwb-editor-section4#EDIT\_STUDENT\_MATERIAL\_RESET>) feature was resetting the third item description incorrectly for the fourth week (MantisBT: 0000836).

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.2 - 2019 Edition** (1st May 2019)

* &nbsp;
  * Update: The **Meeting Editor** now has a new [Preview in Browser](<mwb-editor-file-menu#PREVIEW\_IN\_BROWSER>) feature. This has been implemented for those of you who use **Ultra HD** (also known as **4K**) monitor.
  * Update: The application copies default files when it starts (if required). Sometimes this might fail and now you will be informed. For example:\
![Startup - Popup Error](<lib/DLG\_StartUp\_Error.jpg>)
  * Update: The pop-up window that is displayed when you need to request the [S-89 Templates](<mwb-editor-file-menu#TEMPLATE\_FILES>) has been improved:\
![Image](<lib/DLG\_Popup\_Install\_Slips.jpg>)

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.1 - 2019 Edition** (18th April 2019)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Google Interfaces**:\
![Nuget Package Updates](<lib/RevisionGooglepackages9.jpg>)
  * Internal: Updated internal libraries (**Boost** version 1.69.0).
  * Update: The Student Material window now has a [Reset](<mwb-editor-section4#EDIT\_STUDENT\_MATERIAL\_RESET>) feature:\
![Reset Week floyout menu](<lib/DLG\_AssignTypeMaterial\_Reset.jpg>)
  * Update: The Living As Christian section **defaults** to **one item** as follows:\
![Default LAC Item](<lib/Revision\_LAC\_Default.jpg>)\
This has been done for the benefit of [Monthly Volunteers](<mwb-editor-data-volunteering>) and for those who use *Meeting Schedule Assistant* in a language that **does not** have a Monthly Volunteer.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.1.0 - 2019 Edition** (8th April 2019)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Google Interfaces**:

![Nuget package updates](<lib/RevisionGooglePackages8.jpg>)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Outlook Interfaces**:

![Nuget package updates](<lib/RevisionOutlookPackages8.jpg>)

* &nbsp;
  * Bug: [Font Properties](<srr-editor-settings-overview#FONT>) for 'Report Notes' does not work (it uses settings for 'Report Title' instead) (MantisBT: 0000826).
  * Bug: [Exclusions](<srr-editor-brother-exclude>) not showing all publishers (MantisBT: 0000824).
  * Bug: Sometimes the **Meeting Editor** displayed a white preview and you had to refresh to see the schedule. This has now been resolved.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.9 - 2019 Edition** (1st April 2019)

* &nbsp;
  * Update: Add **Assistant** category in [Publishers Database](<msa-database-publishers>) (MantisBT: 0000820).
  * Update: Reminders can now be **repeated** (MantisBT: 0000821).
- &nbsp;

  - Update: [Reminders Manager](<msa-database-reminders>) window with **multi-line** support (MantisBT: 0000822).
  - Update: Improve reminders [deletion](<msa-database-reminders#POPUP\_DELETE>) with **double confirmation** (MantisBT: 0000823).
  - Partial Translation: **Gujarati**
  - Monthly Workbook Data: **Gujarati**

![Note Icon](<lib/IMG\_Note.png>)Your database will be **automatically upgraded** so that each **Publisher** that is assigned as a **Student** will also be assigned as an **Assistant**. Thereafter you can fine-tune everyone as required. Just remember when adding **new** Publishers though that there are **two assignments** now related to **Student Assignments**.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.8 - 2019 Edition** (23rd March 2019)

* &nbsp;
  * Improvements in "Demonstration/Student Assignment Selector" dialog and Preview pane (MantisBT: 0000812)
  * Update: The [LabelsInfo](<msa-advanced-srr-duty-hist#LABELS\_INFO>) file now includes the label for **Date** heading.
  * Update: A new [Foreign-Language Group](<mwb-editor-foreign-lg>) mode has been implemented. Please read the overview topic to learn more about how to use this new feature.
  * Update: The **Publishers Database** window now has a new [Assigned To](<msa-database-publishers#ASSIGNED\_TO>) category. Each publisher can be assigned to the **Congregation** and / or **Foreign-Language Group**. Any existing publishers from a previous version of the application will automatically default to Congregation.
  * Update: A new [Display Filter](<msa-database-publishers#DISPLAY\_FILTER>) had been added to the **Publishers Database** window. This limits the publishers presented in the list.
  * Update: The **Calendar Options** window can now be updated from within the [Meeting Editor](<mwb-editor-options-menu#CALENDAR\_OPTIONS>).
  * Update: A new [Calendar to use](<mwb-editor-options-menu#CALENDAR\_PANE>) status bar pane bas be added to the Meeting Editor.
  * Update: You can now get the Meeting Editor to work in a [Foreign-Language Group](<mwb-editor-options-menu#FOREIGN\_LANGUAGE\_GROUP>) mode.
  * Update: A new [Foreign-Language Group](<mwb-editor-options-menu#FOREIGN\_LANGUAGE\_GROUP\_PANE>) status bar pane bas be added to the Meeting Editor.
  * Update: The **Calendar Options** window can now be updated from within the [Assignments Editor](<srr-editor-menus#OPTIONS\_MENU>).
  * Bug: Changing [Midweek Meeting Time](<mwb-editor-edit-menu#MEETING\_TIMES>) in the MWB file Doesn't Save the Changes (MantisBT: 0000816).
  * Bug: Deleting Publisher and Duty History file (MantisBT: 0000819).
  * Bug: Changing Publisher name and Duty History file (MantisBT: 0000818).

![Note Icon](<lib/IMG\_Note.png>)There is a customized script is available to [download](<https://www.publictalksoftware.co.uk/sdm\_downloads/workbook-s140-fgroup/> "target=\"\_blank\"") on the website that supports the Foreign-Language Group. There is also a [help topic](<msa-advanced-howto-mwb-flgflg>) provided that provides more information about the types of changes to make to the schedule templates.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.7 - 2019 Edition** (2nd February 2019)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Outlook Interfaces**:

CommandLineParser 2.3.0 -\> 2.4.3

Microsoft Graph 1.11.0 -\> 1.13.0

Microsoft Graph Core 1.11.0 -\> 1.13.0

Newtonsoft.Json 11.0.2 -\> 12.0.1

Microsoft.Identity.Client 1.1.0-preview -\> 2.7.0

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Google Interfaces**:

Google.Apis.Calendar 3.1.36.1.1424 -\> 3.1.38.0.1482

Google.Apis.Auth 1.36.1 -\> 1.38.0

Google.Apis 1.36.1 -\> 1.38.0

Google.Apis.Core 1.36.1 -\> 1.38.0

![Note Icon](<lib/IMG\_Note.png>)Due to the major upgrade of **Microsoft identity Client** you will be required to re-authenticate your Outlook credentials. This will be displayed automatically.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.6 - 2019 Edition** (8th January 2019)

* &nbsp;
  * Update: [Export](<mwb-editor-file-menu#EXPORT>) Midweek Schedule to HTML.
  * Update: *Sing Out Joyfully To Jehovah* in **Arabic** (*start date 4th February 2019*).
  * Update: [Students](<mwb-editor-section4#EDIT\_STUDENT\_ASSIGNMENTS>) window now remembers its position.
  * Bug: After updating I can not sync with google agenda, error: **RESULT\_ADD\_CALENDAR\_ERROR**. (MantisBT: 0000802).
  * Bug: The **Workbook S-140** default templates did not display the information correctly when there was more than one class on the meeting. The following changes were made to the scripts:

**&nbsp;** \<\!-- ***Teaching assigning - 10 minute talk on the first week of the month*** --\>\
**&nbsp;** \<**xsl:template** match="**Teaching**"\>\
**&nbsp;** &nbsp; \<**tr**\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:apply-templates** select="**Time**" mode="**End**"/\>\
**&nbsp;** &nbsp; &nbsp; \<**td** class="**cellTheme**" colspan="**2**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**span** class="**bulletAYFM**"\>**\&#8226;**\</**span**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**span** class="**textTheme**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Type**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**span**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Theme**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Time**" mode="**Duration**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**StudyPointDescription**"/\>\
**&nbsp;** &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; &nbsp; \
**&nbsp;** &nbsp; &nbsp; \<\!-- ***There is only ONE "Name" element, so we need to factor in for the two extra classes***--\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:apply-templates** select="**Name**"/\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:if** test = "**../@NumberClasses \&gt;= 2**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<\!-- ***Include the "Name" element again*** --\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Name**"/\>\
**&nbsp;** &nbsp; &nbsp; \</**xsl:if**\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:if** test = "**../@NumberClasses \&gt;= 3**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<\!-- ***Include the "Name" element again*** --\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Name**"/\>\
**&nbsp;** &nbsp; &nbsp; \</**xsl:if**\>\
**&nbsp;** &nbsp; \</**tr**\>\
**&nbsp;** \</**xsl:template**\>

A similar bug affected the **Workbook** default templates.&nbsp; The following changes were made to the scripts:

**&nbsp;** \<**xsl:template** match="**Teaching**"\>\
**&nbsp;** &nbsp; \<**tr**\>\
**&nbsp;** &nbsp; &nbsp; \<**td** class="**borderDotTime**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Time**"/\>\
**&nbsp;** &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; &nbsp; \<**td** class="**borderDotTheme**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**../NumberClasses=2**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:attribute** name="**class**"\>**borderDotTheme2Classes**\</**xsl:attribute**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**../NumberClasses\&gt;2**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:attribute** name="**class**"\>**borderDotTheme3Classes**\</**xsl:attribute**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Theme**" disable-output-escaping="**yes**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**br** /\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**span** class="**textMethod**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\>**\[**\</**xsl:text**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**StudyPointDescription**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textStudyNumberReference**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\> \</**xsl:text**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**StudyPointDescription/@StudyPoint**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\>**\]**\</**xsl:text**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**span**\>\
**&nbsp;** &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; &nbsp; \<**td** class="**borderDotName**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Name**"/\>**\&#160;**\
**&nbsp;** &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; &nbsp; \<\!-- ***There is only ONE "Name" element, so we need to factor in for the two extra classes***--\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:if** test = "**../NumberClasses \&gt;= 2**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<\!-- ***Include the "Name" element again*** --\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**td** class="**borderDotName**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Name**"/\>**\&#160;**\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; &nbsp; \</**xsl:if**\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:if** test = "**../NumberClasses \&gt;= 3**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<\!-- ***Include the "Name" element again*** --\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**td** class="**borderDotName**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Name**"/\>**\&#160;**\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; &nbsp; \</**xsl:if**\>\
**&nbsp;** &nbsp; \</**tr**\>\
**&nbsp;** \</**xsl:template**\>

* &nbsp;
  * Bug: [Student Selector](<mwb-editor-selecting-students>) window was not highlighting the correct students.
  * Bug: [Backup Settings](<msa-backup>) was showing a pop-up file name (this was left in accidentally whilst debugging the improved feature.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.5 - 2019 Edition** (21st December 2018)

* &nbsp;
  * Translations: **Hungarian** translation fix.
  * Update: [Restore Settings](<msa-restore>) and [Backup Settings](<msa-backup>) now use **progress monitoring**

![Progress bar showing the backup process in Meeting Schedule Assistant. The bar is at 68% and displays the current file being processed (“AssignmentSlips\\2020\\s‑89‑ptg.css”). The local congregation name is shown on the right side of the window.](<lib/DLG\_MSA\_ProgressMonitoring.png>)

* &nbsp;
  * Update: *Sing Out Joyfully To Jehovah* in **Hindi** (*start date 7th January 2019*).
  * Update: *Sing Out Joyfully To Jehovah* in **Saramaccan** (*start date 7th January 2019*).
  * Bug: Fixed bug with **Student Selector** window. It was showing incorrect contextual information in certain scenarios.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.4 - 2019 Edition** (12th December 2018)

* &nbsp;
  * Update: Sing Out Joyfully to Jehovah in **Hindi** has had some songs updated.
  * Update: New [date format specifiers](<msa-options-settings#DATE\_FORMAT\_EX>) have been added to the application. These support **genitive** / **nominative** months (where applicable).
  * Update: Polish dates now show months correctly. Some languages (like Polish) use a different case of nouns to express dates (**genitive** instead of **nominative**).\
\
Example:In Polish **nominative** for January is "styczeń" but to express a date 2 January you need to use **genitive** "2 stycznia".

![Polish dates](<lib/DLG\_MWBEditor\_DatesPolish.png>)

* &nbsp;
  * Update: [Week of meeting](<mwb-editor-section1#WEEK\_OF\_MEETING>) dropdown list is now resized to display all information. Example:

![Drop-down dates list](<lib/DLG\_MWBEditor\_DatesDropDownWidth.png>)

* &nbsp;
  * Translations: Polish months translation fix. (MantisBT: 0000798).
  * Update: Slight revision to the [Student Material](<mwb-editor-section4#EDIT\_STUDENT\_MATERIAL>) window.
  * Internal: Updated *NuGet Packages* for **Google Interfaces**:

![Nuget package updates](<lib/RevisionGooglePackages7.jpg>)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Outlook Interfaces**:

![Nuget package updates](<lib/RevisionOutlookPackages7.jpg>)

* &nbsp;
  * Minor bug fixes.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.3 - 2019 Edition** (4th December 2018)

* &nbsp;
  * Translations: **Apply Yourself to Reading and Teaching** in **Saramaccan**.
  * Update: The [Duty Assignment Slips](<srr-editor-settings-duty-slips>) are now a style template.
  * Update: Removed **Print** from the [Assignments Editor](<srr-editor>).
  * Update: Renamed **Export Settings** as **Report Settings** on the [Assignments Editor](<srr-editor>) and it can now be found the new **Edit** menu.
  * Update: A new [Tools](<msa-tools-menu>) menu has been added to the main application window. From here you can invoke **VisitsRota** (if it is installed on your computer). You must have VisitsRota version **19.0.0** or higher installed for this feature to work.
  * Update: The [Assignments Editor](<srr-editor>) now uses XML / XSL / CSS data files to create the schedules. There is now consistency between both application Editors. Please read this [help topic](<msa-advanced-srr>) for detailed information about customizing the assignment schedules. (MantisBT: 0000787).
  * Bug: Tabbing out of sequence on the edit material form. (MantisBT: 0000788).
  * Bug: Fixed several Lingala translations.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.2 - 2019 Edition** (2nd November 2018)

* &nbsp;
  * Update: **Student Edit** controls now show with a yellow background when they have focus.

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.1 - 2019 Edition** (29th October 2018)

* &nbsp;
  * Update: The **information panel** on the [Edit Student Assignments](<mwb-editor-section4#EDIT\_STUDENT\_ASSIGNMENTS>) window now includes the **item number** for clarity.
  * Update: The **information panel** on the [Edit Student Assignments](<mwb-editor-section4#EDIT\_STUDENT\_ASSIGNMENTS>) window is now **automatically displayed** as you set focus to / choose a student.
  * Update: The [Student Selector](<mwb-editor-selecting-students>) window now highlights the existing students using a distinct colour scheme.
  * Update: *Sing Out Joyfully To Jehovah* in **Saramaccan** (*start date not known yet*)
  * Minor bug fixes

***

![New Version Icon](<lib/IMG\_NewVersion.png>)**Version 19.0.0 - 2019 Edition** (25th October 2018)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Google Interfaces**:

![Nuget package updates](<lib/RevisionGooglePackages6.png>)

* &nbsp;
  * Internal: Updated *NuGet Packages* for **Outlook Interfaces**:

![Nuget package updates](<lib/RevisionOutlookPackages6.png>)

* &nbsp;
  * Update: You now specify the study numbers for student items on the [Student Materials](<mwb-editor-section4#EDIT\_STUDENT\_MATERIAL>) window. This extra information is now being supplied by the **monthly volunteers**.
  * Update: The [View Selected Slips](<mwb-editor-section8#SELECTED\_SLIPS>) feature now supports the fourth student item.
  * Update: The default **Workbook** and **Worksheet** templates have been revised to include the **study numbers**, **Teaching** item and **fourth** student item.
  * Update: The **Students** menu will not be available when the program is in 2019 mode. This is automatically determined based on the literal date being 7th January, 2019 or later.
  * Update: Sing Out Joyfully to Jehovah in **Hindi** has had some songs updated.
  * Minor bug fixes.

![Note Icon](<lib/IMG\_Note.png>)Please note that all of the affected help topics have not been revised yet\! And you can find more detailed information about the changes made in version on the [website](<https://www.publictalksoftware.co.uk/2018/10/14/msa-changes-for-2019/> "target=\"\_blank\""). Please provide any feedback on the link by adding a comment.

## Navigation

* Parent topic: [Revision History](<msa-revision-history>)
* Previous topic: [Archived Revision History 20.0](<msa-revision-history-v20>)
* Next topic: [Archived Revision History 18.0](<msa-revision-history-v18>)