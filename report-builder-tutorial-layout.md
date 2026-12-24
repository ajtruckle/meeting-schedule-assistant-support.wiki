# Lesson 3: Making It Look Good

A table is quick, but every row looks the same. In this lesson you will swap it for a card for each week: a bold date, the speaker and theme, and the chairman, with a line between one week and the next.

## Before you start: make a copy

1. Open **Weekend talks**.
1. Click **Save As** and call the copy **Weekend cards**. Your first report stays as it was.
1. Click the **Parameter Values** button (the spanner).
1. Leave **Which congregation?** empty.
1. Click **OK**. All the congregations are shown.

## Step 1: Swap the table for a Group

1. Select the **Table** and press **Del**.
1. Select the **Records** block, click **Add inside** and choose **Group**.
1. On the **Layout** tab, tick **Keep on one page**.
1. Click **OK**.

A Group holds blocks that belong together. This one will be the card. **Keep on one page** stops a card being cut in half at the bottom of a page.

## Step 2: Add the date

1. Select the **Group**, click **Add inside** and choose **Field**.
1. In **Name**, choose **Meeting date**.
1. Tick **Use Custom Date** and pick a format that includes the day.
1. In the appearance settings lower down, set **Size** to **14** and tick **Bold**.
1. Click **OK**.

A **Field** shows one piece of information from the current record. The preview now has a date for each week, because everything inside Records is repeated.

## Step 3: Put the speaker and congregation on one line

Each Field starts a new line. To put two on the same line, place them in a **Paragraph**.

1. Select the date Field, click **Add after** and choose **Paragraph**. Click **OK**.
1. Select the Paragraph, click **Add inside** and choose **Field**. Choose **Speaker** and click **OK**.
1. Select the Paragraph again, click **Add inside** and choose **Field**. Choose **Congregation**. In **Before** type **(** and in **After** type **)**. Click **OK**.

You should see something like *John Smith (Northfield)*. The brackets belong to the Field, so if a week has no congregation, they disappear with it.

## Step 4: Add the theme and the chairman

1. Select the Paragraph, click **Add after** and choose **Field**. Choose **Talk theme** and click **OK**.
1. Select that Field, click **Add after** and choose **Field**. Choose **Chairman**.
1. Click in the **Before** box, click the **{ }** button and choose **Label...**. Find **Chairman** and click **Insert**.
1. Type a colon and a space after it, so that the box holds **{label:Chairman}:** and a space. Click **OK**.

You could have typed the word *Chairman*. A **label** is better because it changes to the user's own language, so a brother who uses MSA in Spanish sees the Spanish word.

## Step 5: Draw a line between the weeks

You want a line after each card, but not after the last one. That "but not" is a job for an **If** block.

1. Select the **Group**, click **Add after** and choose **If**.
1. Set **Row** to **Not last** and click **OK**.
1. Select the If, click **Add inside** and choose **Separator**. Click **OK**.

## Step 6: Add a heading to every page

1. Select the **Records** block, click **Add after** and choose **Header**. Leave **Show on** as **Every page** and click **OK**. The Header goes to the top of the report by itself.
1. Select the Header, click **Add inside** and choose **Text**.
1. Click **{ }** and choose **{congregationName}**.
1. Set **Alignment** to centre and click **OK**.

![Image](<lib/rb-tutorial-cards.png>)

*Figure 302. A card for each week.*

## Step 7: Change the whole look at once

Double-click the **Report** row, choose a different **Font** and click **OK**. Every block changes, because blocks take their look from whatever they are inside. A block only differs where you gave it a setting of its own, like the size of your date.

That is why it pays to set the look as high up as you can: on the Report row for everything, or on a Group for a few blocks. [Appearance](<report-builder-appearance>) tells you more.

Save the report.

## If it doesn't look right

* **Something appears only once, or outside the cards.** It isn't inside the Group. Drag it onto the Group in the blocks list. A frame around the Group means it will go inside.
* **You can't find a block.** Click the text in the preview, and the blocks list jumps to the block that made it.

## What you have learned

Fields show single values, a Paragraph puts them on one line, and a Group keeps them together. An If shows something only when you want it. Looks are passed down from the Report row.

In the last lesson you will put the report to use.

## Navigation

* Parent topic: [Tutorial: Your First Reports](<report-builder-tutorial>)
* Previous topic: [Lesson 2: Choosing What Is Shown](<report-builder-tutorial-choose>)
* Next topic: [Lesson 4: Using and Sharing It](<report-builder-tutorial-use>)