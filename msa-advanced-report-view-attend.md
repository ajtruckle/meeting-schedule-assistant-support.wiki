# Meeting Attendance XML Structure

The actual meeting attendance data is securely held within the **Congregations database**. However, the **Report Viewer** makes this data available in a friendly XML format for generating reports. Having a good understanding of this XML structure is essential if you want to customize built-in reports or write your own using XSLT.

## &#49;. The Main Container

Everything is housed inside a master record called **MeetingAttendance**. This is the digital folder holding all the settings and data exported for your report.

## &#50;. Report Settings

The **Settings** section tells the Report Viewer how to display the information.

* **Language \& Direction:** Handles localization (e.g., English, Left-to-Right).
* **Today:** Provides the generation date. Notice the attributes (Day, Month, Year)—these allow you to pull just the year or month without needing to "split" the text date.

## &#51;. The Reporting Timeframe

The **Period** section defines the "Window of Time" the report covers.

* **Global Averages:** At the top of this section, the \<Average\> tag provides the mean for the *entire* report duration (e.g., the last 12 months).
* **Monthly Groups:** Data is organized into **Month** containers, each labeled with its own attributes for easy sorting.

## &#52;. How Monthly Data is Organized

Each **Month** container acts as a sub-folder for that month's events.

* **Monthly Averages:** Specific averages for just that month's Midweek and Weekend meetings.
* **Meeting Entries:** Every service is listed as an individual entry.

## &#53;. Anatomy of a Meeting Entry

Each meeting entry contains the raw numbers retrieved from the database and "helper" attributes for formatting:

* **Meeting Attributes:** The Day and Type (Midweek/Weekend) are available right in the tag for quick filtering.
* **Attendance Splits:** Tracks **In-Person**, **Online**, and the **Total**.
* **The Date Element:** This is highly detailed. It provides attributes like DayShort (Thu), DayFull (Thursday), and YearShort (25). This allows you to create highly customized headers in your reports without doing any date math yourself.

***

## Data Structure Sample

This sample demonstrates the full attribute set. Use this as your reference guide when writing XSLT paths to ensure you are targeting the correct data points.

&nbsp;

\<?xml version="1.0" encoding="UTF-8"?\>

\<MeetingAttendance xmlns="http://www.publictalksoftware.co.uk/msa"\>

&nbsp; &nbsp; \<Settings\>

&nbsp; &nbsp; &nbsp; &nbsp; \<LanguageCode\>en\</LanguageCode\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Today Day="22" DayShort="Mon" DayFull="Monday" Month="12" MonthShort="Dec" MonthFull="December" Year="2025" YearShort="25"\>22/12/2025\</Today\>

&nbsp; &nbsp; \</Settings\>

&nbsp;

&nbsp; &nbsp; \<Period startYear="2024" startMonth="8" months="12"\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Midweek\>111.42\</Midweek\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Weekend\>113.04\</Weekend\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Average\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; \<Month value="9" year="2024" name="September" short="Sep"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Average\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Midweek\>114.75\</Midweek\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Weekend\>116.00\</Weekend\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Average\>

&nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="5" Type="Midweek"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>86\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>20\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>106\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="5" DayShort="Thu" DayFull="Thursday" Month="9" MonthShort="Sep" MonthFull="September" Year="2024" YearShort="24"\>Thu, Sep 05\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Month\>

&nbsp; &nbsp; \</Period\>

\</MeetingAttendance\>

