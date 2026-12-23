# Lesson 1: A List of Talks

In this lesson you will make a simple table: the date, speaker, congregation and theme of each weekend talk.

## Step 1: Open the Report Builder

On the main window, choose **Tools \> Report Builder**.

Your saved reports are at the top left. The reports with a padlock came with MSA. Below them is the **blocks list**, which is empty until a report is open. The large area on the right is the **preview**, where your report appears as you build it.

## Step 2: Start a new report

Click **New** above the list of reports, or press **Ctrl+N**.

The blocks list now has two rows. **Report** holds the settings for the whole report, such as the paper size. **Comment** is a short welcome note. Comments never print, so you can leave it there or select it and press **Del**.

## Step 3: Add a title

1. Click **Add after** on the toolbar above the blocks list and choose **Heading**.
1. In **Text**, type **Weekend talks**.
1. Click **OK**.

Your title appears in the preview straight away. Every change you make works like this, so you can always see where you are.

## Step 4: Choose the information

Now for the Records block, the "for each weekend meeting" part.

1. With the Heading selected, click **Add after** and choose **Records**.
1. In **Source**, choose **Weekend meetings**.
1. Under **Date range**, leave **Weeks in the Meeting Editor** selected.
1. Click **OK**.

Nothing new shows in the preview yet, and that is right. You have said *which* meetings to use, but not *what* to show about them.

> \[\!TIP\]\
Here in the builder, **Weeks in the Meeting Editor** gives you the current workbook period. When you use the report in the Meeting Editor, it follows the weeks you choose there.

## Step 5: Add the table

The table must go *inside* the Records block, so this time you use the other button.

1. Select the **Records** block.
1. Click **Add inside** and choose **Table**.
1. Click **Add** (the first button at the right of the list) and choose **Meeting date** in **Field**.
1. Do the same for **Speaker**, **Congregation** and **Talk theme**. Remove any column you don't want.
1. Click **OK**.

![Report Builder with a heading, a Records block and a table in the blocks list, and the finished table of weekend talks in the preview.](<lib/NewItem 161.png>)

*Figure 300. Your first report.*

There is your list of talks, with one row for each week. In the blocks list, the Table is indented under Records. That indent is how you can tell that it is inside.

## Step 6: Save it

Click **Save As** above the list of reports, or press **Ctrl+S**. Type **Weekend talks** and click **OK**.

The report joins the list at the top left. From now on, **Save** keeps your changes.

## If it doesn't look right

* **There are no rows.** The current workbook period has no weekend meetings yet. Open the Records block, choose **All dates** and look again.
* **Table is greyed out in the menu.** The Records block isn't selected. Click it, then use **Add inside**.
* **The table is above the title.** Select a block and use **Up** and **Down** to move it.

## What you have learned

You made a report from three blocks. **Add after** put blocks one below the other, and **Add inside** put the table inside the Records block. Almost every report starts this way.

Next, you will decide which talks are listed and in what order.

## Navigation

* Parent topic: [Tutorial: Your First Reports](<report-builder-tutorial>)
* Next topic: [Lesson 2: Choosing What Is Shown](<report-builder-tutorial-choose>)