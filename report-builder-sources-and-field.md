# Sources and Fields

This is the reference for everything a report can show. You don't need to read it through. Look up the source you are using and see what it offers.

![Image](<lib/rb-xml-file-window.png>)

*Figure 296. Picking fields from your own XML file and previewing the records.*

A **source** is a kind of record: a week of the midweek meeting, an away talk, a publisher and so on. A **field** is one piece of information in it. Fields are used in [Table](<report-builder-block-table>) columns, [Field](<report-builder-block-field>) blocks, and in [sort orders and filters](<report-builder-records>). The names below are as they appear in the builder's lists.

Dates are shown in MSA's date format (or your own, with **Use Custom Date**). Times follow the 12 / 24 hour setting in the meeting editor's Date and Time settings. Day and month names are shown in MSA's language.

Your own XML files can be sources too: see [XML Files](<report-builder-xml-files>).

## Midweek meetings

One record per week. Every role is a field, in the order of the meeting:

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Meeting date | The date of the meeting (a date) |
| Week heading | What the built-in reports print above a week: the week's date range, as the Meeting Editor lists it. If your Date and Time settings say to use the meeting date, it shows that date instead, in your chosen format. |
| Chairman |  |
| Auxiliary classroom counsellor 1 / 2 |  |
| Opening prayer |  |
| Treasures talk |  |
| Spiritual gems |  |
| Bible reading |  |
| Student | The student(s) with a part this week |
| Assistant | The assistant(s) with a part this week |
| Living as Christians part 1, part 2, part 3 | The second and third are empty when the week does not have them |
| Circuit Overseer Service Talk | The circuit overseer, in the week of his visit |
| Congregation Bible study conductor |  |
| Congregation Bible study reader |  |
| Closing prayer |  |
| Video conference host |  |
| Video conference co-host |  |
| Zoom attendant |  |
| No meeting, Locked, Special event | Yes / No |
| Circuit Visit, Circuit visit (group) | Yes / No |
| Number of classes | A number |
| Number of Living as Christians items | A number, from 1 to 3 |
| Event type | See **Special events in reports**, below |
| Meeting time | Time of the meeting |
| Weekly Bible reading |  |
| Opening song, Middle song, Closing song | The song numbers |
| Notes | The week's notes |
| Review question | The week's review question |
| Next week's review question | The following week's review question |
| Next week | The Monday of the following week (a date). Link an inner Records block on it to show something from next week |
| Next Week's Students | Yes / No: the week's setting for including next week's students |


If a role is filled by more than one person (for example several students), the names are shown together, separated by commas.

## Midweek parts

One record for each item of the midweek programme that is not a student item, in meeting order.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Meeting date | The date of the meeting (a date) |
| Section | &#49; opening, 2 Treasures, 4 Living as Christians, 5 closing |
| Number | The item number, as in the built-in reports |
| Assignment | song\_open, opening\_comments, treasure1, treasure2, song\_middle, living1, living2, living2b, living3, cbs, closing\_comments or song\_close. Use it in filters and If blocks |
| Name | The brother. For the opening and closing songs, the one giving the prayer; for comments, the chairman |
| Reader | Congregation Bible Study only |
| Theme | The part's theme, the song title or custom song text, or the comments label |
| Method |  |
| Song | The song number |
| Minutes, Start Time, End Time |  |
| Notes | The chairman's notes for that part |
| Notes images | Pictures kept with the notes of the circuit overseer's service talk |


## Student items

One record for each item in each class: the Bible reading, the student items, the discussion with video items and What Would You Say?. Records come in meeting order.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Meeting date | The date of the meeting (a date) |
| Item key | The same for every class of one item, so a nested Records block can be linked by it |
| Item kind | reading, student, discussion or wwys. Use it in filters and If blocks |
| Number | The item number, as in the built-in reports |
| Class | &#48; main hall, 1 or 2 for the auxiliary classes |
| Type | The type of student item (empty for discussion and What Would You Say?) |
| Talk | Yes for a student item that is a talk |
| Theme | Discussion and What Would You Say? only |
| Material |  |
| Student | The student. For discussion and What Would You Say?, the brother taking the item |
| Assistant | Student items only |
| Study Point, Lesson, Study point reference, Study point title and reference | Bible reading and student items only |
| Prompt 1, Prompt 2, Prompt 3 | What Would You Say? only, for the prompts that are ticked |
| Minutes, Start time, End time |  |


## Announcements

One record for each announcement of a midweek meeting.

| **Field** | **What it holds** |
| --- | --- |
| Week, Meeting date | Dates |
| Position | opening or closing |
| Order | &#49;, 2, 3 ... in the order of the meeting |
| Text | The announcement |


## Assignment Slips

One row for each slip: the student assignments, then the opening prayer, closing prayer and Congregation Bible Study reader.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the meeting's week (a date) |
| Meeting date | The date of the midweek meeting |
| Slip kind | The kind of slip: reading (Bible reading), student (other student assignments), prayer\_open, prayer\_close or cbs\_reader |
| Slip ID | The class and item number, such as 0-0 (main hall, Bible reading) or 1-2 (class 1, second student assignment). Empty for the prayers and the reader |
| Student | The student's name. For the prayers and the reader, the brother's name |
| Assistant | The assistant's name. Empty if there is none, and for the prayers and the reader |
| Part number | The part's number and name, such as "4. Starting a Conversation". The prayers and the reader have the name only |
| Assignment | The name of the assignment, without the number |
| Slip type | Which box to tick on the slip: reading, initialCall, returnVisit, bibleStudy, talk or other. The prayers and the reader are other |
| Study point title and reference | The study point's title and reference, such as "Conversational Manner (th study 2)". Empty for the prayers and the reader |
| Material | The material for the assignment. Empty for the prayers and the reader |
| Class | &#48; (main hall), 1 or 2 (auxiliary classes). Always 0 for the prayers and the reader |


Weeks with no midweek meeting and sample conversation videos have no slips. A prayer or reader slip appears only when a name has been entered.

## Weekend meetings

One record per week that has a weekend meeting.

| **Field** | **What it holds** |
| --- | --- |
| Week, Meeting date | Dates |
| Meeting time | Time of the meeting (empty if none stored) |
| Chairman, Opening prayer, Closing prayer |  |
| Talk number | The public talk number |
| Talk theme | The talk title from the public talks list; if the talk has no number, the custom theme |
| Speaker |  |
| Second speaker | For a symposium |
| Symposium | Yes / No, so you can show the second speaker only for symposiums |
| Congregation | The speaker's congregation |
| Confirmed | Yes / No |
| Interpreter, Hospitality |  |
| Watchtower Study theme, conductor, reader |  |
| Bible verses reader |  |
| Video conference host, co-host, Zoom attendant |  |
| Service talk theme | Used in circuit overseer weeks |
| Opening song, Middle song, Closing song | The song numbers |
| Miscellaneous |  |
| Away speakers | The names of the speakers going away that week, joined with commas |
| No meeting, Locked, Special event | Yes / No |
| Circuit Visit, Circuit visit (group) | Yes / No |
| Circuit overseer | The circuit overseer's name |
| Speaker notes, Speaker notes images | The notes and pictures for the public talk |
| Service talk notes, Service talk notes images | The notes and pictures for the circuit overseer's service talk. A Bethel speaker's service talk has none |


## Weekend parts

One record for each part of the weekend meeting, in meeting order.

| **Field** | **What it holds** |
| --- | --- |
| Week, Meeting date | Dates |
| Assignment | song\_open, home\_talk, song\_middle, watchtower, service\_talk or song\_close. Use it in filters and If blocks |
| Name | The brother. For the opening and closing songs, the one giving the prayer |
| Reader | The Watchtower Study reader |
| Theme | The talk or study theme, or the song title |
| Song | The song number |
| Minutes, Start Time, End Time |  |
| Speaker notes, Speaker notes images | Filled on the home\_talk and service\_talk rows |


## Away talks

One record per talk given away (talks that MSA's speakers give in other congregations).

| **Field** | **What it holds** |
| --- | --- |
| Week, Meeting date | Dates |
| Meeting time |  |
| Speaker | The brother giving the talk |
| Talk number, Talk theme |  |
| Congregation | The congregation visited |
| Confirmed | Yes / No |


A standalone **Away talks** Records block lists every away talk, including those of weeks where there is no weekend meeting. When the block is inside a Weekend meetings block (see [nested Records](<report-builder-records>)) you see only the talks of that week.

## Public talks

One record for each talk in the public talks list. The titles come from the public talks file for MSA's language; if there is none for that language, the English titles are used.

| **Field** | **What it holds** |
| --- | --- |
| Talk number, Talk theme |  |
| Category |  |
| Outline date | The date of the outline (a date) |
| Media |  |
| Excluded | Yes / No |
| Excluded from | The date the exclusion applies from (a date). Blank if the talk is not excluded or the period has ended |
| Excluded until | The last excluded day (a date). Blank if there is no end date |
| Note |  |
| Times heard | How many times the talk has been given |
| Last heard | The date the talk was last given (a date) |
| Next booked | The date of the next booking (a date) |


## Congregations

One record for each congregation.

| **Field** | **What it holds** |
| --- | --- |
| Name |  |
| Local congregation | Yes / No |
| Talk Coordinator |  |
| Midweek meeting day, Midweek meeting time |  |
| Weekend meeting day, Weekend meeting time |  |
| Last invited | The date a speaker was last invited (a date) |
| Map link, Meeting link |  |
| Notes |  |
| Memo 1 to Memo 5 | The memo fields of the congregation |


## Speakers

One record for each visiting speaker.

| **Field** | **What it holds** |
| --- | --- |
| Congregation, Speaker |  |
| Speaker and congregation | The two together. Use it to link to Speaker talks |
| Ministerial servant | Yes / No |
| Not available | Yes / No |
| Speaker link |  |
| Notes |  |
| Memo 1 to Memo 5 |  |
| Number of talks | How many talks the speaker gives |
| Talk numbers | All the talk numbers, joined with commas |
| Favourite talks | The numbers of the talks marked as the speaker's favourites, e.g. 3, 17, 42 |


## Speaker talks

One record for each talk that a speaker can give.

| **Field** | **What it holds** |
| --- | --- |
| Congregation, Speaker, Speaker and congregation | As for Speakers |
| Talk number, Talk theme |  |
| Favourite | Yes / No |


## Meeting attendance

One record per meeting with attendance, for your own congregation.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Meeting date | The date of the meeting |
| Month start | The 1st of the meeting's month (a date) |
| Meeting type | Midweek or Weekend |
| In Person, Online | The numbers entered |
| Total | In person and online together |


## Attendance by month

One record per month.

| **Field** | **What it holds** |
| --- | --- |
| Month start | The 1st of the month (a date) |
| Year, Month | Numbers |
| Midweek average, Weekend average | The month's average attendance |
| Midweek meetings, Weekend meetings | How many meetings had a total above 0 |
| Midweek total, Weekend total | Those meetings' totals added together |
| In person total, Online total | The month's figures for each, added together |
| Midweek period average, Weekend period average | The average over all the months the report shows. It is the same on every record, so show it once |


Averages count each meeting equally: all the totals divided by the number of meetings. Meetings left blank or at 0 are not counted.

**Tips**

* To show the month and year, use the expression FormatDate(MonthStart, "%B %Y").
* To list each month's meetings, put a **Meeting attendance** Records block inside an **Attendance by month** one, and link them on **Month start**.
* To show a period average once, under the last month, put it inside an **If** block set to the **last** record.

## Publishers

One record for each publisher.

| **Field** | **What it holds** |
| --- | --- |
| Name |  |
| Gender | Male or Female |
| Appointed |  |
| Serving |  |
| Group | The field service group name (empty if the publisher has no group) |
| Group overseer, Group assistant | Yes / No |
| Available midweek, Available weekend | Yes / No |
| Foreign language group | Yes / No |
| Notes |  |


Each duty a publisher can be given is a Yes / No field:

* **Midweek**: Chairman, Prayer, Treasures talk, Spiritual gems, Living as Christians part, Congregation Bible study conductor, Congregation Bible study reader, Auxiliary class counsellor
* **Students**: Student Bible reading, Student talk, Student discussion, Assistant
* **Weekend**: Weekend Chairman, Weekend Prayer, Watchtower Conductor, Watchtower Reader, Bible verses reader, Interpreter
* **Duties**: Host, Co-host, Zoom attendant, Sound, Microphones, Attendant, Platform attendant

In an [expression](<report-builder-expressions>) these fields start with **Can**, for example CanChairman, so that they are not confused with the fields of the meetings.

Use one in a filter, such as *Chairman = Yes*, to list the brothers who can chair the midweek meeting.

## Field service groups

One record for each field service group.

| **Field** | **What it holds** |
| --- | --- |
| Name |  |
| Overseer, Assistant |  |
| Members | The publishers in the group, joined with commas |


## Field ministry meetings

One record for each field ministry meeting in the default arrangement. For the meetings of particular weeks, use **Meetings For Field Service**.

| **Field** | **What it holds** |
| --- | --- |
| Day |  |
| Arrangement |  |
| Meeting time | Time (a time) |
| Conductor |  |
| Location, Map link |  |


## Meetings For Field Service

The field service meetings of each week, one record for each meeting on each day. A day with no meeting still has one record, so a weekly grid can show all seven days. A week with its own arrangement shows that arrangement (even if it has no meetings); every other week shows the default arrangement. The date range applies to this source.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Meeting date | The date of that day (a date) |
| Day number | &#49; Monday to 7 Sunday. Use it in filters |
| Day, Day (short) | The day name, in full and short |
| Order | &#49;, 2... for the meetings of a day; 0 on a day with no meeting |
| Has meeting | Yes / No. Filter on Yes to list only real meetings |
| Meeting time | Time (a time) |
| Conductor, Location, Map link |  |
| Arrangement | The arrangement number |
| Most meetings per day | The largest number of meetings on any one day of that week |


For an example, see the end of the report **Workbook S-140 Midweek**. Under each week it shows a grid with the days across the top and rows for the time, conductor and location, with room for three meetings a day. It is printed only when **Include Field Ministry information** is ticked.

## Special events

One record for each special event.

| **Field** | **What it holds** |
| --- | --- |
| Week, Date | Dates |
| Event, Location |  |
| Start Time, End Time | Times |
| All day, Weekend event | Yes / No |
| Speaker, Theme |  |
| Opening song, Closing song | Song numbers (and the titles in the Title fields) |
| Video, Audio, Zoom | Yes / No |
| Chairman, Opening prayer, Closing prayer, Prayer over the bread, Prayer over the wine |  |
| Image path, Image width (%) | The name of the image file; the picture itself is not included |
| Text before image, Text after image |  |
| Reminder set | Yes / No |


## Special events in reports

**Midweek meetings** and **Weekend meetings** have an **Event type** field. It is empty for a week with no special event. Use it in a filter or an If block:

| **Value** | **Event** |
| --- | --- |
| MWBSpecialEvent | Special event |
| MWBMemorial | Memorial |
| MWBBethelSpeakerServiceTalk | Bethel speaker and service talk |
| MWBVideoconferenceAssembly | Videoconference assembly |
| MWBVideoconferenceConvention | Videoconference convention |
| MWBCircuitOverseerMeeting | Circuit overseer visit |


**Weekend meetings** also have a **Weekend programme** field:

* **Full**: the whole weekend meeting.
* **Study**: only the Watchtower Study (videoconference weeks).
* **None**: no weekend meeting.

The **Special events** source has these further fields: **Event type**, **Talk time**, **Opening song time** and **Closing song time**. The times follow the Meeting Editor's setting to show start or end times. Link it to a meeting source by **Week** to print an event's details in that week.

## Reminders

One record for each reminder.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Reminder | The reminder text |


## Backup log

One record for each backup MSA has made.

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week of the backup (a date) |
| Date, Time | When the backup was made |
| Type, Mode |  |
| Path | Where the backup was saved |


## Which fields a source cannot show

* Only what is in the tables above is available. Information MSA does not store per week is not available; song fields show numbers.
* Not yet available: a publisher's dates not available, default exclusions and custom assignments, a speaker's dates not available, a congregation's meeting time changes.

If a field you need is missing, please [get in touch](<contact-form>). New ones are added over time.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Blocks](<report-builder-blocks>)
* Next topic: [XML Files](<report-builder-xml-files>)