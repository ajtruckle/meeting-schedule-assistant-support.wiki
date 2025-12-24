# Sample

This document provides a complete sample of the **MeetingAttendance** XML structure described in the [MeetingAttendance XML Schema Documentation](<msa-advanced-attend-xml-schema>). The sample demonstrates actual data populated according to the schema specifications, focusing on September 2024 with complete attendance records, monthly averages, and individual meeting details. This example can be used for understanding the complete data structure.

## Example Usage

The following sample shows a MeetingAttendance document with detailed data for September 2024 presented in chronological order:

&nbsp;

\<?xml version="1.0" encoding="UTF-8"?\>

\<?xml-stylesheet type="text/xsl" href="AttendDB--AveragesByMonth.xsl"?\>

\<MeetingAttendance xmlns="http://www.publictalksoftware.co.uk/msa"\>

&nbsp; &nbsp; \<Settings\>

&nbsp; &nbsp; &nbsp; &nbsp; \<LanguageCode\>en\</LanguageCode\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Direction\>ltr\</Direction\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Today Day="22" DayShort="Mon" DayFull="Monday" Month="12" MonthShort="Dec" MonthFull="December" Year="2025" YearShort="25"\>22/12/2025\</Today\>

&nbsp; &nbsp; \</Settings\>

&nbsp; &nbsp; \<Period startYear="2024" startMonth="8" months="12"\>

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Overall period averages --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Midweek\>111.42\</Midweek\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Weekend\>113.04\</Weekend\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Average\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<\!-- Complete monthly data for September 2024 --\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Month value="9" year="2024" name="September" short="Sep"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Midweek\>114.75\</Midweek\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Weekend\>116.00\</Weekend\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!-- All individual meeting records for September 2024 in chronological order --\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="1" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>79\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>38\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>117\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="1" DayShort="Sun" DayFull="Sunday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Sun, Sep 01\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="5" Type="Midweek"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>86\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>20\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>106\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="5" DayShort="Thu" DayFull="Thursday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Thu, Sep 05\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="8" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>78\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>22\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>100\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="8" DayShort="Sun" DayFull="Sunday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Sun, Sep 08\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="12" Type="Midweek"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>86\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>22\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>108\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="12" DayShort="Thu" DayFull="Thursday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Thu, Sep 12\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="15" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>81\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>28\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>109\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="15" DayShort="Sun" DayFull="Sunday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Sun, Sep 15\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="19" Type="Midweek"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>101\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>29\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>130\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="19" DayShort="Thu" DayFull="Thursday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Thu, Sep 19\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="22" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>106\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>40\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>146\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="22" DayShort="Sun" DayFull="Sunday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Sun, Sep 22\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="26" Type="Midweek"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>84\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>31\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>115\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="26" DayShort="Thu" DayFull="Thursday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Thu, Sep 26\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="29" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>84\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>24\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>108\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="29" DayShort="Sun" DayFull="Sunday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Sun, Sep 29\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Month\>

&nbsp; &nbsp; \</Period\>

\</MeetingAttendance\>

&nbsp;

## Key Features Demonstrated in This Sample

* **Complete September 2024 Dataset**: Shows all meetings for September 2024 in chronological order
* **Chronological Presentation**: Meetings are ordered by date (Sep 1, Sep 5, Sep 8, Sep 12, etc.)
* **Alternating Meeting Types**: Demonstrates the weekend-midweek-weekend pattern typical of meeting schedules
* **Monthly Averages**: Shows calculated averages for the month (Midweek: 114.75, Weekend: 116.00)
* **Mixed Attendance Patterns**: Shows variations in in-person vs. online attendance across meetings

## Notes for Implementation

* The xml-stylesheet processing instruction links to "AttendDB--AveragesByMonth.xsl" for transformation
* Meetings are presented in true chronological order (by day of month)
* The period is configured for 12 months (August 2024 start) but only September data is fully populated in this sample
* The chronological ordering reflects the actual sequence of meetings throughout the month
