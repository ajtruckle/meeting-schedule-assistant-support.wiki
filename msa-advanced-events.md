# Special Events

# Overview

The Special Events are stored in a XML database file named **MSA\_SpecialEventsDatabase.xml**, which is located in the software's user data folder. This database utilizes the **msa** namespace to structure and manage event data efficiently.&nbsp;

Here is an example of a **Memorial** event:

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

## Understanding the SpecialEvent Element

The **\<SpecialEvent\>** element contains all the details for a special event. Note that some of these elements are included only for specific types of events, such as a *Bethel Speaker Visit*, *Memorial*, or *Videoconference*.

Here’s a breakdown of its components:

## Attributes:

* **Week**: Specifies the week of the event, formatted as \`WYYYYMMDD\`.
* **FLGMode**: A boolean value indicating whether Foreign Language Group mode is active.

## Sub-elements:

1. ### Event:

   * **\<Event\>**: The name or type of the event (e.g., "Memorial").

1. ### Location:

   * **\<Location\>**: The venue of the event, including address details.

1. ### SRREventType:

   * **\<SRREventType\>**: Specifies the type of Assignments Editor event. Possible values include:

     * SRRMeeting
     * SRRSpecialEvent

1. ### MWBEventType:

   * **\<MWBEventType\>**: Specifies the type of Meeting Editor event. Possible values include:

     * MWBMeeting
     * MWBCircuitOverseerMeeting
     * MWBMemorial
     * MWBSpecialEvent
     * MWBVideoconferenceAssembly
     * MWBVideoconferenceConvention
     * MWBBethelSpeakerServiceTalk
     * MWBExcludeFromSchedule

1. ### DateTime:

   * **\<DateTime AllDayEvent="false"\>**: Indicates if it's an all-day event.

     * **Date**:

       * **Attributes**: Various date attributes including day, month, year, and formatted strings.
       * **Content**: The full date formatted using the operating systems shortdate format.

     * **Time**:

       * **Attributes**: Start and end times in both 12-hour and 24-hour formats.

1. ### Talk:

   * **\<Talk\>**: Details of the talk given during the event.

     * **Speaker**: Name of the speaker.
     * **Theme**: Theme of the talk.
     * **TimeInfo**: Attributes detailing the start and end times of the talk, including duration.

1. ### Songs:

   * **\<Songs\>**: Contains details of songs used during the event.

     * **SongOpen**: Opening song details.

       * **Number**: Song number.
       * **Title**: Title of the song.
       * **TimeInfo**: Attributes for start and end times, and duration.

     * **SongEnd**: Closing song details (same structure as **SongOpen**).

1. ### Duties:

   * **\<Duties\>:** Lists individuals responsible for various duties.

     * **Video**: Brother assigned as the Video Operator.
     * **Audio**: Brother assigned as the Audio Operator.
     * **Zoom**: Brother assigned at the Zoom Attendant.

1. ### Assignments:

   * **\<Assignments\>**: Details of assignments for the event.

     * **Chairman**: Brother chairing the event.
     * **PrayerOpen**: Brother delivering the opening prayer.
     * **PrayerClose**: Brother delivering the closing prayer.

1. ### Media:

   * **\<Media\>**: Information regarding media associated with the event.

     * **ImagePath**: Path to an image file.
     * **ImageWidthPercent**: Width of the image as a percentage.
     * **TextBeforeImage**: Text displayed before the image.
     * **TextAfterImage**: Text displayed after the image.

1. ### Reminder:

   * **\<Reminder SetReminder="true"\>**: Indicates if a reminder is set.

     * **ReminderInterval**: Specifies the interval for the reminder.

       * **Units**: Units of time (choose from "Days", "Weeks" or "Months").
       * **Content**: Number of units before the event when the reminder should be sent.

This structure ensures all necessary information for a special event is well-organized and easily accessible for you to use in your own custom report scripts.

* [Bethel Speaker Service Talk ](<msa-advanced-events-bethel-spkr>)\
This help topic provides advanced information about custom scripting for Bethel Speaker Service Talk events.

- [Memorial ](<msa-advanced-events-memorial>)\
This help topic provides advanced information about custom scripting for Memorial events.

* [Videoconference ](<msa-advanced-events-videoconf>)\
This help topic provides advanced information about custom scripting for Videoconference events.
