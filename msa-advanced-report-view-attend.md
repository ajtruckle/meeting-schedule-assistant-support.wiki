# Meeting Attendance XML Structure

The actual meeting attendance data is held within the **Congregations** database. However, the **Report Viewer** makes this data available in a friendlier XML format for generating reports. Having a good understanding of this XML structure is useful if you want to customize the built-in reports or write your own using XSLT.

## &#49;. The Main Container

Everything is housed inside a master record called **MeetingAttendance**. Think of this as the digital "folder" that holds all the settings and data for your specific report.

## &#50;. Report Settings

The **Settings** section tells the software how to behave. It includes:

* **Language \& Direction:** Ensures the text reads correctly (e.g., English, Left-to-Right).
* **Current Date:** A specific "Today" marker used to tell the report when it was generated.

## &#51;. The Reporting Timeframe

The **Period** section is the most important part of the data. It defines the "Window of Time" the report covers.

* **Averages for the Whole Period:** At the top of this section, you will find the calculated average for the *entire* duration (usually 12 months).
* **Monthly Groups:** Inside the Period, data is broken down into **Month** containers.

## &#52;. How Monthly Data is Organized

Each **Month** container acts as a sub-folder. It includes:

* **Monthly Averages:** The software calculates a specific average for just that month's Midweek and Weekend meetings.
* **Individual Meeting Records:** Every single meeting is listed here as a **Meeting** entry.

## &#53;. Anatomy of a Meeting Entry

Each meeting entry contains the specific "raw numbers" for that day:

* **Meeting Type:** Labelled as either "Midweek" or "Weekend" so the software knows which average to update.
* **Attendance Splits:** It tracks **In-Person**, **Online**, and the **Total** (the sum of both).
* **Detailed Date Labels:** To make the report look nice, the data includes "friendly" date labels, such as the full name of the day (e.g., "Thursday") and its short version (e.g., "Thu").

***

## Data Structure Sample

Below is a simplified example of how this looks "under the hood." It shows one month with two different meeting types to illustrate the pattern.

&nbsp;

\<?xml version="1.0" encoding="UTF-8"?\>

\<MeetingAttendance xmlns="http://www.publictalksoftware.co.uk/msa"\>

&nbsp; &nbsp; \<Settings\>

&nbsp; &nbsp; &nbsp; &nbsp; \<LanguageCode\>en\</LanguageCode\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Today Day="22" Month="12" Year="2025"\>22/12/2025\</Today\>

&nbsp; &nbsp; \</Settings\>

&nbsp;

&nbsp; &nbsp; \<Period startYear="2024" startMonth="8" months="12"\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Midweek\>111.42\</Midweek\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Weekend\>113.04\</Weekend\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Average\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<Month value="9" year="2024" name="September"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Midweek\>114.75\</Midweek\> \<Weekend\>116.00\</Weekend\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Average\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="5" Type="Midweek"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>86\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>20\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>106\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date DayFull="Thursday"\>Thu, Sep 05\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="1" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>79\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>38\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>117\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date DayFull="Sunday"\>Sun, Sep 01\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Month\>

&nbsp; &nbsp; \</Period\>

\</MeetingAttendance\>

