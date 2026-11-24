# Sources and Fields

# Sources and fields

A **source** is a kind of record: a week of the midweek meeting, a weekend meeting, or an away talk. A **field** is one piece of information in a record. Fields are used in [Table](<report-builder-blocks#\_Table>) columns, [Field](<report-builder-blocks#\_Field>) blocks, and in [sort orders and filters](<report-builder-records>). The names below are as they appear in the builder's lists.

Dates are shown in MSA's date format (or your own, with **Use Custom Date**). Times follow the 12 / 24 hour setting in the meeting editor's Date and Time settings.

## Midweek meetings

One record per week. Every role is a field, in the order of the meeting:

| **Field** | **What it holds** |
| --- | --- |
| Week | The Monday of the week (a date) |
| Meeting date | The date of the meeting (a date) |
| Chairman |  |
| Auxiliary classroom counsellor 1 / 2 |  |
| Opening prayer |  |
| Treasures talk |  |
| Spiritual gems |  |
| Bible reading |  |
| Student | The student(s) with a part this week |
| Assistant | The assistant(s) with a part this week |
| Living as Christians part 1, part 2, part 2b, part 3 |  |
| Congregation Bible study conductor |  |
| Congregation Bible study reader |  |
| Closing prayer |  |
| Video conference host |  |
| Video conference co-host |  |
| Zoom attendant |  |


If a role is filled by more than one person (for example several students), the names are shown together, separated by commas.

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


Private notes are not available to reports.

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


A standalone **Away talks** Records block lists every away talk, including those of weeks where there is no weekend meeting. When the block is inside a Weekend meetings block (see [nested Records](<report-builder-records#\_Records,\_sorting\_and\_filtering>)) you see only the talks of that week.

## Which fields a source cannot show

* Only what is in the tables above is available. Information MSA does not store per week (for example song titles) is not available; song fields show numbers.
* Special event weeks, weeks with no meeting and circuit overseer visits are listed like any other week and are not flagged.

If a field you need is missing, tell the developer. New fields are added to the sources over time.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Records](<report-builder-records>)
* Next topic: [Testing](<report-builder-testing>)