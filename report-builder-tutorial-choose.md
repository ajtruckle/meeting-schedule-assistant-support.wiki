# Lesson 2: Choosing What Is Shown

Your list shows every weekend meeting in the period, in date order. In this lesson you will choose the dates, leave out the weeks with no speaker, change the order, and let the report ask a question before it runs.

Open **Weekend talks** if it isn't open already: double-click it in the list of reports.

All of this belongs to the "for each weekend meeting" half of the sentence, so you will be working in the **Records** block. Double-click it now. Its window has four tabs, and you will use the first three.

## Choose the dates

Suppose you want the next three months, whatever today's date is.

1. On the **Records** tab, choose **Next** and set it to **3** months.
1. Click **OK** and look at the preview.

The report works this out again each time it runs, so it is still right next month. The other choices are explained in [Records](<report-builder-records>).

## Leave out the empty weeks

Weeks with no speaker yet only clutter the list. A **filter** keeps the records you want and drops the rest.

1. Double-click the Records block and go to the **Filter** tab.
1. Click **Add**.
1. Set the field to **Speaker** and the test to **NOT LIKE**. Leave the value empty.
1. Click **OK**.

Read it aloud: "the speaker is not *nothing*". In other words, there *is* a speaker. **LIKE** and **NOT LIKE** simply mean "is" and "is not".

## Change the order

1. Double-click the Records block and go to the **Sort** tab.
1. Click **Add**, choose **Congregation** in **Field**, and leave **Order** as ascending.
1. Click **OK**.

The talks are now listed by congregation, from A to Z. To go back to date order, remove the row again.

## Let the report ask a question

Now for something more useful: one report that can show *any* congregation's speakers. You do this with a **parameter**, which is a question the report asks.

First, make the question:

1. Choose **View \> Parameters...** and click **Add**.
1. In **Name**, type **visitingFrom**. This is the short name the report uses.
1. In **Label**, type **Which congregation?** This is what people see.
1. Set **Type** to **Choice**.
1. Click the **{ }** button beside **Choices** and pick **{congregations}**. MSA will fill the list with your congregations, so you don't have to type them.
1. Click **OK**.

Then use the answer:

1. Double-click the Records block and go to the **Filter** tab.
1. Click **Add**. Set the field to **Congregation** and the test to **LIKE**.
1. Click the **{ }** button beside the value and pick **{visitingFrom}**.
1. Click **OK**.

To try it, click the **Parameter Values** button (the spanner) above the blocks list. Choose a congregation and click **OK**. Now click the spanner again and leave the answer empty: every congregation is back. An empty answer always means "don't filter".

![Records window on the Filter tab, with one filter for weeks that have a speaker and one that uses the visitingFrom parameter.](<lib/NewItem 162.png>)

*Figure 301. Two filters: one fixed, and one that uses the answer to a question.*

Save the report before you go on.

## If it doesn't look right

* **The list is empty.** A filter is dropping everything. Remove the filters one at a time until the talks come back.
* **{visitingFrom} is not in the list.** Only parameters that suit the field are offered. Check that its type is **Choice**.

## What you have learned

The Records block decides which records you see (dates and filters) and their order (sort). A parameter lets the person running the report decide.

So far your report is a plain table. Next, you will make something you would be happy to put on the notice board.

## Navigation

* Parent topic: [Tutorial: Your First Reports](<report-builder-tutorial>)
* Previous topic: [Lesson 1: A List of Talks](<report-builder-tutorial-start>)
* Next topic: [Lesson 3: Making It Look Good](<report-builder-tutorial-layout>)