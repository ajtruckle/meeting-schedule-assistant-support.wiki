# Meeting Attendance XML Sample

This is a great idea. Reducing the XML to a structural skeleton makes it much easier for developers or users to understand the hierarchy without getting lost in the numbers.

## &#49;. Reduced XML Structural Sample

This sample retains the namespace, attributes, and nested hierarchy while removing redundant monthly and meeting-level entries.

\<?xml version="1.0" encoding="UTF-8"?\>

\<?xml-stylesheet type="text/xsl" href="AttendDB--AveragesByMonth.xsl"?\>

\<MeetingAttendance xmlns="http://www.publictalksoftware.co.uk/msa"\>

&nbsp; &nbsp; \<Settings\>

&nbsp; &nbsp; &nbsp; &nbsp; \<LanguageCode\>en\</LanguageCode\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Direction\>ltr\</Direction\>

&nbsp; &nbsp; &nbsp; &nbsp; \<Today Day="22" Month="12" Year="2025"\>22/12/2025\</Today\>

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

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="5" DayShort="Thu" DayFull="Thursday" Month="9" Year="2024"\>Thu, Sep 05\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Meeting Day="1" Type="Weekend"\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<InPerson\>79\</InPerson\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Online\>38\</Online\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Total\>117\</Total\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<Date Day="1" DayShort="Sun" DayFull="Sunday" Month="9" Year="2024"\>Sun, Sep 01\</Date\>

&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</Meeting\>

&nbsp; &nbsp; &nbsp; &nbsp; \</Month\>

&nbsp; &nbsp; \</Period\>

\</MeetingAttendance\>

&nbsp;

***

## &#50;. Advanced Help Topic: XML Structure Overview

### Overview

The **Meeting Attendance XML** format is designed to store and report on congregation attendance metrics over a defined period. It utilizes a hierarchical structure that segregates metadata (Settings) from raw and calculated data (Period).

### Schema Hierarchy

| **Element** | **Level** | **Description** |
| --- | --- | --- |
| \<MeetingAttendance\> | Root | The primary container. Includes the xmlns namespace. |
| \<Settings\> | &#49; | Contains UI and localization metadata like language and report date. |
| \<Period\> | &#49; | Defines the data scope using startYear, startMonth, and months duration. |
| \<Month\> | &#50; | A logical grouping of meetings. Contains attributes for sorting and display. |
| \<Meeting\> | &#51; | The granular data point for a specific service or event. |


### Component Details

#### &#49;. The Period Element

The \<Period\> element acts as a wrapper for all statistical data.

* **Attributes:** It defines the chronological start and the span of the report.
* **Global Averages:** The first \<Average\> child of \<Period\> represents the calculated mean for the *entire* duration defined in the attributes.

#### &#50;. The Month Element

Each \<Month\> node acts as a sub-total container.

* **Calculation Scope:** The \<Average\> within a \<Month\> represents only the meetings contained inside that specific node.
* **Attributes:** Includes value (numerical month) and name (string) for flexible XSLT transformations.

#### &#51;. The Meeting Entry

This is the lowest level of data.

* **Type Attribute:** Differentiates between Midweek and Weekend services, which allows for separate averaging logic.
* **Data Points:** Contains \<InPerson\>, \<Online\>, and \<Total\> counts.
* **Date Node:** While the parent \<Meeting\> has a Day attribute, the child \<Date\> element provides a rich set of attributes (DayShort, DayFull, etc.) to support diverse localized formatting in XSLT stylesheets without requiring external logic.

### Formatting \& Stylesheets

The XML header includes a processing instruction for AttendDB--AveragesByMonth.xsl. This suggests that the XML is designed to be viewed directly in a web browser or processed via an XSLT engine to generate a visual report.

> **Note:** When modifying values, ensure that the \<Total\> value equals the sum of \<InPerson\> and \<Online\> to maintain data integrity across reports.

Would you like me to create an XSLT template that could transform this XML into a clean HTML table?
