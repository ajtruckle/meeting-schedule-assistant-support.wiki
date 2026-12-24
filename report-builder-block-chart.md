# Chart

A chart lets you see something at a glance that would take a while to read in a table, such as whether attendance is going up. You can draw a line, bars or a pie.

![Chart window, Chart tab, with a line chart of meeting attendance set up with two series.](<lib/rb-block-chart.png>)

*Figure 280. The Chart tab.*

A chart gets its information in the same way as a [Records](<report-builder-records>) block. The source, the dates, the sort and the filters all work just as they do there. The extra tab, **Chart**, says what to draw. The two things it must have are a **Label**, which names each point, and at least one **Series**, which gives the values.

## The Chart tab

* **Type**: Line, Bar, Stacked bar, Horizontal bar, Pie or Doughnut.
* **Label**: what names each point, bar or slice (for example the date of a meeting). Pick a field from the list, or press **Expression** to write a formula. For a date, choose how it is written in **Format**.
* **Series**: the values to draw. Each series is one line, or one bar in each group. Use the small toolbar to add, remove or move a series, or double-click one to edit it. A chart can have up to 8 series.
* **Title**: a heading above the chart. You can use labels ({label:Name}), parameters and {today}, as in a Text block.
* **X axis title** and **Y axis title**: titles for the two axes. They are not used by a Pie or Doughnut.
* **Legend**: where the key to the series is shown: Top, Bottom, Right or None.
* **Show values**: writes each value on its bar, point or slice. A slice of a pie also shows its label, unless the slice is too thin. It works best with only a few points.
* **Pie slices**: for a Pie or Doughnut only. **One per row** draws a slice for each record, using the first series. **One per series** draws a slice for each series, adding up its values over all the records, for example In person against Online for a whole period.
* **Height** (in points) and **Width** (as a percentage of the space the chart sits in).
* **Start at zero**: the value axis begins at 0. Clear it to zoom in on small changes.
* **Smooth lines**: a Line chart is drawn with gentle curves. Clear it for straight lines.

### The Series window

* **Value**: the field, or a formula, that gives the number for each record. Text, or an empty value, leaves a gap in a line and counts as 0 in a pie.
* **Title**: the name shown in the legend. If you leave it empty, the Value is used.
* **Colour** and **Dark colour**: the colour used in the light and in the dark appearance. **Reset** goes back to the colour MSA chooses for that position in the list.

## A chart of counts

A Chart normally draws one point for each record. With **Group by** set on its **Sort** tab, it draws one point for each group, so it can show counts and totals.

**Example: publishers in each field service group**

1. Add a **Chart** and choose **Publishers** as the source.
1. On the **Sort** tab, sort by **Group** and set **Group by** to **Group**.
1. On the **Chart** tab, set **Type** to **Bar** and **Label** to **Group**.
1. Add a series with the value Count({groupRows}) and the title Publishers.

## Good to know

* A Chart draws at most 500 points. If there are more records, the first 500 are drawn and a note says so.
* The chart follows the light or dark appearance of MSA, and is always drawn in light colours when you print, save a PDF or use **Copy for Word**.
* In Word the chart arrives as a picture, not as a chart you can edit.
* The chart has no animation, and cannot be clicked or zoomed. To see the figures, tick **Show values**.
* In the Title, an icon ({icon:name}) is shown, but the axis and series titles show only text.
* A Chart cannot hold other blocks, and cannot go inside a Header. It can go inside Records (one chart for each record), Columns, Group, If and Repeat.
* To draw only the first few records, for example a "Top 10", use **Limit to** on the **Sort** tab. See [Records](<report-builder-records>).
* You can give the Chart a **Name** and count its points in an expression, for example Count({attendance}).

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Image](<report-builder-block-image>)
* Next topic: [Repeat](<report-builder-repeat>)