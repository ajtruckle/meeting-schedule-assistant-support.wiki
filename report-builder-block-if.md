# If and Else

An **If** shows the blocks inside it only when something is true. Use it for things like these:

* a line between the records, but not after the last one
* a special layout for the week of the circuit overseer's visit
* notes that only appear when the reader asks for them

![If window with Row set to Any and a condition where Item kind is like student.](<lib/rb-block-if.png>)

*Figure 293. Showing blocks only when the conditions are met.*

You can test two things, and if you use both, both must be true.

## Row: where the record is in the list

Choose **First**, **Last**, **Not first**, **Not last**, **Odd** or **Even**. Leave it on **Any** if the position doesn't matter. The count comes after sorting and filtering, and starts again for each outer record when one Records block is inside another.

**Example.** To draw a line between records, add an If inside the Records block, set **Row** to **Not last**, and put a **Separator** inside it.

## Condition: what the record holds

A condition works like a [filter](<report-builder-records>): a field, a test and a value. You can add several, joined by **and** or **or**. The **Field** list offers:

* the fields of the Records block around it
* your [parameters](<report-builder-parameters>), shown as {name}, and {today}
* settings from the Meeting Editor: {showFieldMinistry} (**Include Field Ministry information**) and {showWWYSMaterial} (**Show Material**)
* **Expression...**, to test something you work out. See [Expressions](<report-builder-expressions>)

**Example.** To show the field service arrangements only when the Meeting Editor is set to include them, test {showFieldMinistry} for **Yes**.

If a condition uses a parameter that the reader left empty, it is skipped and counts as true. The same goes for a field that the record doesn't have.

For a field with fixed words, such as **Gender** or a day, pick the value from the list. It then works in every language. An expression tests the word as it is shown, so use the field itself in a report for more than one language.

## Else: something different when it isn't true

Select the If, click **Add inside** and choose **Else**. Its blocks are shown when the If's are not.

**Example.** The If tests *Speaker NOT LIKE* with an empty value and shows the speaker. The Else shows the words "No speaker yet".

The Else always stays at the end of its If, and goes with it when you copy or move it. In the blocks list it is on the same level as the If.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Snippet](<report-builder-block-snippet>)
* Next topic: [Comment](<report-builder-block-comment>)