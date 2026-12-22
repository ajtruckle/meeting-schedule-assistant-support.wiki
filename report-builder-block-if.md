# If and Else

An **If** shows the blocks inside it only when its test passes. Use it for things like "a line between records, but not after the last one", "bold only on odd rows", or "show this note only when the report was asked to".

![If window with Row set to Any and a condition where Item kind is like student.](<lib/rb-block-if.png>)

*Figure 294. Showing blocks only when the conditions are met.*

The If editor has a **Row** list and a **Condition** tab. Both must pass.

* **Row** (only when the If is inside a Records block): **Any**, **First**, **Last**, **Not first**, **Not last**, **Odd** or **Even**. The count is of the records after sorting and filtering, and inside a nested Records block it starts again for each outer record. Outside a Records block only **Any** is offered.
* **Condition**: works like a Records filter, with a **Field**, a **Test** and a **Value**, joined by **and** / **or** (**and** is stronger). The Field list holds the fields of the surrounding Records block's source (not offered outside a Records block), the report's parameters shown as {name}, {today} and **Expression...**. A parameter is tested as its own type. As in Records filters, a condition that refers to an empty parameter is skipped and passes. A condition on a field the record does not have passes. For a text field, the **{ }** button beside the Value also offers {congregationName} (your congregation's name). For the **Item kind** field, **Value** is a drop-down list (**reading**, **student**, **discussion**, **wwys**); you can also type a value. The **Del** key removes the selected condition.
* **Expression...**: tests what an [expression](<report-builder-expressions>) gives, for example Length(chairman) equals 0. Choosing it opens the Expression window; after **OK** the expression appears in the Field list, starting with =. The tests offered follow the result: number tests for a number, date tests for a date, otherwise text tests. To change it, choose **Expression...** again: the window opens with the row's expression. **Cancel** leaves the row as it was.

A condition on a field with a fixed set of words (such as **Gender**, **Appointed** or a day field) works as it does in a Records filter: **equals** or **not equals**, a value from the drop-down list, and the same result in every language. An **Expression...** condition on such a field tests the word as it is shown, so test the field itself if the report will be used in more than one language. See [Records](<report-builder-records>).

The **Field** list also offers {showFieldMinistry}, which follows the Meeting Editor's **Include Field Ministry information** option: Yes when it is ticked, No when it is not. You are not asked for it when the report runs. To show field service information only when the option is on, use the test **equals** with the value **Yes**.

{showWWYSMaterial} works the same way and follows the Meeting Editor's **Show Material** setting.

To show something else when the test fails, select the If, click **Add inside** and choose **Else**. The Else holds its own blocks. It cannot be moved out of its If, cannot be duplicated, and always stays last. Duplicating an If copies its Else too.

In the blocks list an If shows its row test and the number of conditions (for example Not last · 2), and the Else sits at the same indent as its If.

Example: Records, then a Field for the chairman, then an If with Row = **Not last** containing a Separator. This gives a line between records but none after the last.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Snippet](<report-builder-block-snippet>)
* Next topic: [Comment](<report-builder-block-comment>)