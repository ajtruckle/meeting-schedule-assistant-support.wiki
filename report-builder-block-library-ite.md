# Library item

A library item is a set of blocks that you make once and use in many places. When you change the item, every place where it is used changes too. For example, the S-140 sample uses one **Time cell** item and places it on every programme row. To change the look of all the times, you edit the item once.

![Image](<lib/rb-block-library-item.png>)

*Figure 289. Placing a library item and filling in its inputs.*

## Making an item

Select a block, or Shift+click to select a run of blocks, then right-click and choose **Make library item...**. Give the item a name. The blocks move into the report's library, and one **Library item** block takes their place. The preview stays the same.

## Using an item

Choose **Add after**, **Add inside** or **Add before**, then **Library item**, and pick the item from the list. Or select the item in the **Library** tab under the blocks list and click **Place**. Fill in the item's inputs under **Values for this use** (if it has any). A Library item block can go anywhere a Group can go. It takes its look from where it is placed, like any other block. Use the **Appearance** tab to change the look of this one use only, for example to make it bold.

## Inputs

An input is a value that can be different in each place where the item is used. For example, a **Name with label** item can have a *caption* input and a *field* input, so the same item can show "Chairman: name" or "Prayer: name".

Inside the item, write an input as {name}, the same way you write a parameter. An input whose **Kind** is **Field** holds a field name. Each place that uses the item can then choose a field of the records it sits in. An item can have up to 6 inputs. If a use leaves an input empty, the input's **Default** is used.

In short: an **input** is a blank in the item, written {name} inside it; a **value** is what one use puts in that blank. Hover over the **Inputs...** button to be reminded. To see the values of a use, select it and look at **Values for this use** in the [Properties tab](<report-builder-window>). While you edit the item, the Properties tab lists the values that each use gives.

## Editing an item

Double-click a Library item block and click **Edit item blocks**. You can also select the item in the **Library** tab under the blocks list and click **Edit**, or double-click it.

The blocks list now shows only the item's blocks. An amber bar across the top says **Editing library item:** and the item's name, and the title bar says the same. The preview still shows the whole report, so you can see every use change as you work. Add, edit, drag, copy, paste and undo all work as usual.

The bar has three buttons:

* **Inputs...** adds, renames or removes the item's inputs. When you rename an input, the item and every use of it follow.
* **Discard changes** puts the item back as it was when you started editing it, then takes you back to the report. You can undo this.
* **Back to report** keeps your changes and shows the whole report again.

A change that would break one of the places where the item is used is not allowed. For example, you cannot add a Field to an item that is used outside a Records block. When this happens, you get a message that says why.

If you choose **New**, **Open**, **Import** or **Close**, or close the window, while a changed item is open, you are asked whether to keep the item's changes. After that you get the usual question about saving the report.

## The Library tab

The report's items are listed in the **Library** tab of the panel under the blocks list (**Report \> Library...** takes you there). It shows how many inputs each item has and how many times it is used, and has buttons to **Place**, **Edit**, **Rename**, **Duplicate** and **Delete** an item. **Next Use** finds the places where an item is used, one after the other. See [The Window](<report-builder-window>).

## Convert to blocks

Right-click a Library item block and choose **Convert to blocks**. The use is replaced by ordinary copies of the item's blocks, with its inputs filled in. The item stays in the library.

## Copying to another report

When you copy blocks that use a library item, the item goes with them. When you paste them into a report that already has an item with the same name but different blocks, the pasted item is named "Name (2)".

## Later

A library item belongs to one report. A personal library that you can share between your reports may come in a later version. An item cannot hold another library item.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Group](<report-builder-block-group>)
* Next topic: [If](<report-builder-block-if>)