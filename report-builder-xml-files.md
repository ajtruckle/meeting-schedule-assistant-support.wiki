# XML Files

You can use an XML file of your own as the source of a Records block. MSA never changes the file and never copies it: it is read each time the report runs.

![Image](<lib/rb-xml-file-window.png>)

*Figure 296. Picking fields from your own XML file and previewing the records.*

## The example file

This example uses a small file of study notes:

```xml
<Study>
  <Week Date="2027-01-04">
    <Part Number="4"><Title>Lorem ipsum</Title></Part>
    <Part Number="5"><Title>Dolor sit amet</Title></Part>
  </Week>
  <Week Date="2027-01-11">
    <Part Number="4"><Title>Consectetur</Title></Part>
  </Week>
</Study>
```

## Set up the file

1. In the Report Builder choose **Tools \> XML Files**, then **Add**.
1. Choose the file. Its contents are shown as a tree.
1. Change the **Name** if you wish, for example to *Study notes*.
1. Open a branch to see what is inside it, then double-click **@Date**, **@Number** and **Title** to add them as separate fields. (If you select **Part** itself and click **Add**, you get just one field, with all the text inside the part run together.)
1. Check the **Type** of each field: Text, Number or a date in the order your file uses.
1. **One record for each** says what a record is. Here it is **Part**, so the Date of each record is the date of the week the part is in.
1. Check the **Preview**, then click **OK** in both windows.

Where an element has words of its own and other elements inside it, **Text only** adds just its own words.

## List the records

Add a **Records** block and choose *Study notes* as its source. Add a **Field** for Title inside it. The block's date range does not apply to an XML file: use the filters to choose records.

## Show each part's notes under the Midweek parts

1. Add a Records block on **Midweek parts** (or Student items).
1. Inside it, add a Records block on *Study notes*.
1. Under **Link**, set the outer field to **Week** and the inner field to **Date (week)**. Every date field has a second field with "(week)": the Monday of that date.
1. On the **Filter** tab add a filter: **Number** equals. Click **{ }**, then **Outer record \> Number**.

Each part now shows only the note with its own number, for its own week. Names are matched exactly, so a filter on a name or a title only works when your file spells it as MSA does.

## Files with named items

Some files hold items such as \<field name="Title"\>Lorem ipsum\</field\>. Add **name** and **field** as two fields, make **One record for each** the *field* element, and filter on the name.

## Images

A field can hold the address of a picture. Put an **Image** block inside the Records and choose that field.

## Another PC

The setup is kept with your report files. An exported report carries the setup, but not your XML file or where it is: on the other PC choose the file in **Tools \> XML Files**. If the file is not there, the list shows "(missing)" and the report prints no records from it.

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Sources and Fields](<report-builder-sources-and-field>)
* Next topic: [Expressions](<report-builder-expressions>)