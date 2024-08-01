# Memorial

![Notes Icon](<lib/IMG\_Note.png>)Have a read of this [help topic](<msa-advanced-mwb>) to get a basic understanding of what is involved with advanced customization.

# Introduction

All built-in **workbook** **templates** can display the **Memorial** event on your schedule. They are designed to complement the look and feel of default **Workbook S-140** schedule.

Feel free to copy the templates and customize it as you see fit and from herein it is assumed that you are already familiar with advanced customization.

## Quick Navigation

* **XML**

  * [Underlying XML](<msa-advanced-events-memorial#UNDERLYING\_XML>)

* **XSL**

  * [Memorial Info](<msa-advanced-events-memorial#MEMORIAL\_INFO>)
  * [Duties](<msa-advanced-events-memorial#DUTIES>)
  * [Song Titles](<msa-advanced-events-memorial#SONG\_TITLES>)

* **CSS**

  * [Stylesheet Classes](<msa-advanced-events-memorial#STYLESHEET\_CLASSES>)

***

## Underlying XML

The **Memorial** event is included in the Special Events XML database, using the following syntax.

![Notes Icon](<lib/IMG\_Note.png>)Long lines have been word-wrapped for ease of reading.

\<**SpecialEvent** Week="**W20240318**" FLGMode="**false**"\>\
**&nbsp;** &nbsp; \<**Event**\>**Event description**\</**Event**\>\
**&nbsp;** &nbsp; \<**Location**\>**Event location**\</**Location**\>\
**&nbsp;** &nbsp; \<**SRREventType**\>**SRRMeeting**\</**SRREventType**\>\
**&nbsp;** &nbsp; \<**MWBEventType**\>**MWBMemorial**\</**MWBEventType**\>\
**&nbsp;** &nbsp; \<**DateTime** AllDayEvent="**false**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Date** Day="**24**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; DayPadded="**24**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; DayShort="**Sun**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; DayFull="**Sunday**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Month="**3**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; MonthPadded="**03**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; MonthShort="**Mar**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; MonthFull="**March**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Year="**2024**" WeekendEvent="**true**"\>**24/03/2024**\</**Date**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Time** StartHour="**19**" StartMinute="**15**" EndHour="**21**" EndMinute="**0**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**StartTime12**\>**7:15**\</**StartTime12**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**StartTime24**\>**19:15**\</**StartTime24**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**EndTime12**\>**9:00**\</**EndTime12**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**EndTime24**\>**21:00**\</**EndTime24**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**Time**\>\
**&nbsp;** &nbsp; \</**DateTime**\>\
**&nbsp;** &nbsp; \<**Talk**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Speaker**\>**Name**\</**Speaker**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Theme**\>**Appreciate What God and Christ Have Done for You\!**\</**Theme**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**TimeInfo** StartTime12="**7:20**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; StartTime24="**19:20**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EndTime12="**8:05**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EndTime24="**20:05**" DurationShort="**45 min.**"/\>\
**&nbsp;** &nbsp; \</**Talk**\>\
**&nbsp;** &nbsp; \<**Songs**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**SongOpen** Number="**25**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**Title**\>**A Special Possession**\</**Title**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**TimeInfo** StartTime12="**7:15**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; StartTime24="**19:15**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EndTime12="**7:20**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EndTime24="**19:20**" DurationShort="**5 min.**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**SongOpen**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**SongEnd** Number="**18**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**Title**\>**Grateful for the Ransom**\</**Title**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**TimeInfo** StartTime12="**8:05**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; StartTime24="**20:05**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EndTime12="**8:10**" \
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; EndTime24="**20:10**" DurationShort="**5 min.**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**SongEnd**\>\
**&nbsp;** &nbsp; \</**Songs**\>\
**&nbsp;** &nbsp; \<**Duties**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Video**\>**Name**\</**Video**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Audio**\>**Name**\</**Audio**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Zoom**\>**Name**\</**Zoom**\>\
**&nbsp;** &nbsp; \</**Duties**\>\
**&nbsp;** &nbsp; \<**Assignments**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Chairman**\>**Name**\</**Chairman**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**PrayerOpen**\>**Name**\</**PrayerOpen**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**PrayerClose**\>**Name**\</**PrayerClose**\>\
**&nbsp;** &nbsp; \</**Assignments**\>\
**&nbsp;** &nbsp; \<**Media**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**ImagePath**\>**D:\\My Documents\\Memorial\\2024-03-24 Memorial.png**\</**ImagePath**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**ImageWidthPercent**\>**80**\</**ImageWidthPercent**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**TextBeforeImage**\>**Text**\</**TextBeforeImage**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**TextAfterImage**\>**Text**\</**TextAfterImage**\>\
**&nbsp;** &nbsp; \</**Media**\>\
**&nbsp;** &nbsp; \<**Reminder** SetReminder="**true**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**ReminderInterval** Units="**Days**"\>**1**\</**ReminderInterval**\>\
**&nbsp;** &nbsp; \</**Reminder**\>\
\</**SpecialEvent**\>

&nbsp;

# Templates

The template samples provided below are all from the built-in Workbook files. The examples provided below is only a summary of how to display the event. Please examine the built-in templates for full details.&nbsp;

## Memorial Info

Use this template to display the Memorial on your schedule. Please note the following:

* The special event **Description** is used as the **Heading**.

\<\!-- ***Bethel Speaker Visit or Memorial*** --\>\
\<**xsl:template** match="**msa:SpecialEvent**" mode="**BethelSpeakerOrMemorial**"\>\
&nbsp; &nbsp; \<**xsl:param** name="**labelsDatabase**"/\>\
&nbsp; &nbsp; \<**xsl:param** name="**use24HourFormat**"/\>\
&nbsp; &nbsp; \<**xsl:param** name="**useStartTime**"/\>\
&nbsp; &nbsp; \<**table** class="**tableMemorial**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**colgroup**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**col** class="**columnTime**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**col** class="**columnPublicTalk**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**col** class="**columnName**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**colgroup**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Row: Heading*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** class="**cellMemorial**" colspan="**3**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**textMemorialHeading**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:Event**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Date and Chairman*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** class="**cellMemorial**" colspan="**2**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**textMemorialDate**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:DateTime/msa:Date/@DayFull**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\> \</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:DateTime/msa:Date/@Day**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\> **\|** \</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:DateTime/msa:Date/@MonthFull**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**floatRight textHeadingLabel**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/PTS\_Chairman**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** class="**cellName**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:Assignments/msa:Chairman**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
\
&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Row: Audio Visual Team*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**../msa:MWBEventType = 'MWBBethelSpeakerServiceTalk'**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Duties**" mode="**BethelSpeaker**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**labelsDatabase**" select="**$labelsDatabase**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Duties**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**labelsDatabase**" select="**$labelsDatabase**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \
&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Row: Opening Song and Prayer*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Song*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Songs/msa:SongOpen**" mode="**Memorial**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**labelsDatabase**" select="**$labelsDatabase**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**use24HourFormat**" select="**$use24HourFormat**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**useStartTime**" select="**$useStartTime**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Prayer*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Assignments/msa:PrayerOpen**" /\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Row: Theme and Speaker*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Time*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Talk/msa:TimeInfo**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**use24HourFormat**" select="**$use24HourFormat**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**useStartTime**" select="**$useStartTime**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Theme*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** class="**cellTheme**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**bulletMI**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\>**\&#8226;**\</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textPTSLabel**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/PTS\_Theme**"/\>**:**\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\> \</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textPTSValue**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:Talk/msa:Theme**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**floatRight**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/PTS\_Speaker**"/\>**:**\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Speaker*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** class="**cellName**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:Talk/msa:Speaker**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Row: Closing Song and Prayer*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Song*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Songs/msa:SongEnd**" mode="**Memorial**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**labelsDatabase**" select="**$labelsDatabase**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**timeInfo**"\
&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; select="**msa:DateTime/msa:Time/msa:SongEndTimeInfo**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**use24HourFormat**" select="**$use24HourFormat**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**useStartTime**" select="**$useStartTime**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Prayer*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Assignments/msa:PrayerClose**" /\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:if** test="**msa:MWBEventType \!= 'MWBBethelSpeakerServiceTalk'**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Location, Image and Notes*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** colspan="**3**" class="**memorial-container**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Location*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**p** class="**memorial-location**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:Location**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**p**\>\
\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Notes and Media*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Media**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:if**\>\
&nbsp; &nbsp; \</**table**\>\
\</**xsl:template**\>

&nbsp;

Adjust your template to display the **Memorial** as follows. Note that you will need to cater for both the **Midweek** and **Weekend**.

![Notes Icon](<lib/IMG\_Note.png>)The sample below has been extracted from the **Workbook-S-140** templates.

\
\<\!-- ***Memorial*** --\>\
\<**xsl:when** test="**$event/msa:MWBEventType = 'MWBMemorial'**"\>\
&nbsp; &nbsp; \<**xsl:choose**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**$event/msa:DateTime/msa:Date/@WeekendEvent='true'**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Midweek Meeting*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**.**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Event*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**$event**" mode="**BethelSpeakerOrMemorial**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**labelsDatabase**" select="**//Labels**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**use24HourFormat**" select="**//Settings/Use24HourFormat='1'**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**useStartTime**" select="**//Settings/UseStartTime='1'**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Event*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**$event**" mode="**BethelSpeakerOrMemorial**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**labelsDatabase**" select="**//Labels**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- ***Weekend Meeting*** --\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**./PUBLICTALK**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \
&nbsp; &nbsp; \</**xsl:choose**\>\
\</**xsl:when**\>

&nbsp;

## Duties

Use this **template** to display the duties on the schedule.

\<\!-- ***Row: Audio / Visual Team*** --\>\
\<**xsl:template** match="**msa:Duties**"\>\
&nbsp; &nbsp; \<**xsl:param** name="**labelsDatabase**"/\>\
&nbsp; &nbsp; \<**xsl:if** test="**msa:Video \!= '' and msa:Audio \!= '' and msa:Zoom \!= ''**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**tr**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** colspan="**2**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**floatRight**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/VideoConferenceHost**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**br**/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/VideoConferenceCohost**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**br**/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/ZoomAttendant**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**td** class="**cellName**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Video**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**br**/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Audio**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**br**/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:Zoom**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**tr**\>\
&nbsp; &nbsp; \</**xsl:if**\>\
\</**xsl:template**\>

&nbsp;

## Song Titles

Use this **template** to display the two song numbers on the schedule.

\<\!-- ***Song Information*** --\>\
\<**xsl:template** match="**msa:SongOpen \| msa:SongEnd**" mode="**Memorial**"\>\
&nbsp; &nbsp; \<**xsl:param** name="**labelsDatabase**"/\>\
&nbsp; &nbsp; \<**xsl:param** name="**use24HourFormat**"/\>\
&nbsp; &nbsp; \<**xsl:param** name="**useStartTime**"/\>\
\
&nbsp; &nbsp; \<\!-- ***Time*** --\>\
&nbsp; &nbsp; \<**xsl:apply-templates** select="**msa:TimeInfo**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**use24HourFormat**" select="**$use24HourFormat**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**useStartTime**" select="**$useStartTime**"/\>\
&nbsp; &nbsp; \</**xsl:apply-templates**\>\
&nbsp; &nbsp; \<\!-- ***Song*** --\>\
&nbsp; &nbsp; \<**td** class="**cellTheme**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:if** test="**. \!= 0**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**bulletMI**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\>**\&#8226;**\</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textSongLabel**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/Song**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textSongNumber**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**@Number**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textSongTitle**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:Title**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:if**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**floatRight**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$labelsDatabase/Prayer**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
&nbsp; &nbsp; \</**td**\>\
\</**xsl:template**\>

![Notes Icon](<lib/IMG\_Note.png>)The song information is not displayed when the song number has a value of 0. This value represents the first (blank) item in the drop-down list of song titles on the [Memorial](<msa-options-special-events-memor>) window.

&nbsp;

## Media

Use this **template** to display the media on the schedule.

\<\!-- ***Bethel Visit / Memorial Media information*** --\>\
\<**xsl:template** match="**msa:Media**"\>\
&nbsp; &nbsp; \<\!-- ***Info Before*** --\>\
&nbsp; &nbsp; \<**p** class="**memorial-textbefore**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:TextBeforeImage**" disable-output-escaping="**yes**"/\>\
&nbsp; &nbsp; \</**p**\>\
&nbsp; &nbsp; \
&nbsp; &nbsp; \<\!-- ***Media*** --\>\
&nbsp; &nbsp; \<**img** class="**memorial-image**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:attribute** name="**src**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:ImagePath**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:attribute**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:attribute** name="**width**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:ImageWidthPercent**"/\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\>**%**\</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:attribute**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:attribute** name="**alt**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:text**\>**Memorial Image**\</**xsl:text**\>\
&nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:attribute**\>\
&nbsp; &nbsp; \</**img**\>\
&nbsp; &nbsp; \
&nbsp; &nbsp; \<\!-- ***Info After*** --\>\
&nbsp; &nbsp; \<**p** class="**memorial-textafter**"\>\
&nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**msa:TextAfterImage**" disable-output-escaping="**yes**"/\>\
&nbsp; &nbsp; \</**p**\>\
\</**xsl:template**\>

&nbsp;

## Stylesheet Classes

These **classes** have been provided for you to customize how the information is displayed. These can be found towards the end of the stylesheet:

| **.tableMemorial** { &nbsp; &nbsp; **margin-bottom**: 2mm; }&nbsp; **.textMemorialHeading** { &nbsp; &nbsp; **padding**: 1mm; &nbsp; &nbsp; **color**: #fff; &nbsp; &nbsp; **background-color**: #FD00FF; &nbsp; &nbsp; **width**: 90mm; &nbsp; &nbsp; **font-size**: 12pt; &nbsp; &nbsp; **font-weight**: 700; &nbsp; &nbsp; **text-transform**: uppercase; &nbsp; &nbsp; **vertical-align**: middle; }&nbsp; **.textMemorialDate** { &nbsp; &nbsp; **padding-left**: 1mm; &nbsp; &nbsp; **float**: left; &nbsp; &nbsp; **text-transform**: uppercase; &nbsp; &nbsp; **font-size**: 11pt; &nbsp; &nbsp; **font-weight**: 700; }&nbsp; **.bulletMI** { &nbsp; &nbsp; **padding-right**: 1mm; &nbsp; &nbsp; **color**: #FD00FF; &nbsp; &nbsp; **font-weight**: normal; }&nbsp; **.memorial-container** { &nbsp; &nbsp; **text-align**: center; }&nbsp; **.memorial-location** { }&nbsp; **.memorial-textbefore** { }&nbsp; **.memorial-textafter** { }&nbsp; **.memorial-image** { }&nbsp; **.cellMemorial** { &nbsp; &nbsp; **padding-left**: 1mm; } |
| --- |


The **tableMemorial** class needs to be added to the print section of the CSS file too:

| @media print { &nbsp; &nbsp; **body** { &nbsp; &nbsp; &nbsp; &nbsp; **background**: #FFF; &nbsp; &nbsp; }&nbsp; &nbsp; &nbsp; **.containerPage, .containerMeeting, .tableDATE, .tableHEADING, .tableTFGW, .tableAYFM, .tableLAC, .tableWeekend, .tableMemorial** { &nbsp; &nbsp; &nbsp; &nbsp; **width**: 99%; &nbsp; &nbsp; &nbsp; &nbsp; **min-width**: 99%; &nbsp; &nbsp; &nbsp; &nbsp; **max-width**: 99%; &nbsp; &nbsp; &nbsp; &nbsp; **padding-left**: 0; &nbsp; &nbsp; &nbsp; &nbsp; **padding-right**: 0; &nbsp; &nbsp; &nbsp; &nbsp; **margin-left**: auto; &nbsp; &nbsp; &nbsp; &nbsp; **margin-right**: auto; &nbsp; &nbsp; } } |
| --- |


