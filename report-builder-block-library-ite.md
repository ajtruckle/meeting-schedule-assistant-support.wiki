# Library item

A library item is a set of blocks that you make once and use in many places. When you change the item, every place where it is used changes too. For example, the S-140 sample uses one **Time cell** item and places it on every programme row. To change the look of all the times, you edit the item once.

![Image](<lib/rb-block-library-item.png>)

*Figure 290. Placing a library item and filling in its inputs.*

## Making an item

Select a block, or Shift+click to select a run of blocks, then right-click and choose **Make library item...**. Give the item a name. The blocks move into the report's library, and one **Library item** block takes their place. The preview stays the same.

## Using an item

Choose **Add**, then **Library item**, and pick the item from the list. Or open the **Library** tab under the blocks list and **drag** the item onto the blocks list: a line shows where it will go, and it is placed when you let go. Or select the item in the **Library** tab and click **Place**. Fill in the item's inputs under **Values for this use** (if it has any). A Library item block can go anywhere a Group can go. It takes its look from where it is placed, like any other block. Use the **Appearance** tab to change the look of this one use only, for example to make it bold.

Like a Group, a Library item can show its blocks as a bullet list. Tick **Show as a bullet list** to give each block in the item its own bullet and indent. A block with nothing to show gets no bullet. By default a bullet is the same colour as its text. Use **Bullet colour** to colour only the bullets: **Light appearance** is used normally and **Dark appearance** when the report is shown in dark mode. Until you choose a colour, each button shows the default (light #212529, dark #E3E5E8). **Reset** goes back to it. The colours are available when **Show as a bullet list** is ticked.

## Inputs

An input is a value that can be different in each place where the item is used. For example, a **Name with label** item can have a *caption* input and a *field* input, so the same item can show "Chairman: name" or "Prayer: name".

You do not add inputs by hand. Inside the item, write {name} in a block's text, the same way you write a parameter, and the item gets an input called *name*. Take the last {name} out of the item and the input goes too. If a place that uses the item has given that input a value of its own, the input stays in the list, greyed and marked *unused*, until you click **OK** in the Library item window, so that nothing is lost by accident. **Cancel** brings it back.

If a Field block's **Field** box holds only one {name}, the input is a **Field** input: each place that uses the item then chooses a field of the records it sits in. A Field block that names one fixed field, for example *Chairman*, has nothing to change from place to place, so it has no input. To let each use choose the field, type {field} in the Field box instead.

An item can have up to 6 inputs. If a use leaves an input empty, the input's **Default** is used. The names of parameters, and of Repeat values inside the item, are not inputs.

In short: an **input** is a blank in the item, written {name} inside it; a **value** is what one use puts in that blank. To see the values of a use, select it and look at **Values for this use** in the [Properties tab](<report-builder-window>). While you edit the item, **Values in each use** in the Library item window lists the values that every use gives.

## Editing an item

Double-click a Library item block and click **Edit item**. You can also select the item in the **Library** tab under the blocks list and click **Edit**, or double-click it (or press Enter).

## The Library item window

The item opens in its own window, called **Editing library item:** followed by the item's name. The report's blocks list stays as it is, behind the window.

![Image](<lib/rb-block-edit-library-item.png>)

*Figure 291. The Library item window.*

The left side of the window shows:

* **Name** of the item. You can change it here; every use follows.
* **Inputs of this item**: the item's inputs, in the order they first appear in the blocks, each with its kind and default, for example *Field {field}*. Double-click an input, or select it and press Enter, to change its **Name**, **Label**, **Kind** and **Default**. When you rename an input, every {name} in the item and every use's value follow. If you change the kind from Text to Field and some uses hold a value that is not a field of their records, you are told which, and asked first. There is no button to add an input: type {name} in a block.
* **Values in each use**: a grid with one row for each place where the item is used and one column for each input. The first column says where the use sits, for example *Student items (2)*; hover over it to see the whole way down to it. Each other column shows the value that use gives. If the use gives none, the input's default is shown in grey, in brackets. If there are many inputs, the grid scrolls sideways. The grid is for reading only.

The right side shows the item's blocks, with the same toolbar buttons as the main blocks list. Add, edit, drag, copy, paste and undo all work as usual, and so do the right-click menu and the keys.

The preview still shows the whole report and refreshes on every change, so you can see every use change as you work. Move the window aside to watch it. When you open the window, the preview scrolls to the first use of the item, and when you select a block in the window, its copy at the first use is marked in the preview. Until you close the window, you cannot click or scroll the preview.

A change that would break one of the places where the item is used is not allowed. For example, you cannot add a Field to an item that is used outside a Records block. When this happens, you get a message that says why, and the change is undone.

**Ctrl+Z** and **Ctrl+Y** work inside the window, but undo stops at the point where you opened it.

* **OK** keeps your changes. If the name is empty or already used by another item, you are asked for a different one. Everything you did in the window becomes one step in the report, so a single **Undo** in the builder takes it all back. Inputs that are greyed as *unused* are removed.
* **Cancel**, **Esc** or the close button of the window throws the changes away. If you changed anything, you are asked first whether to discard the changes. If you did nothing, the window just closes.

When the window closes, the item's first use is selected in the blocks list.

## The Library tab

The report's items are listed in the **Library** tab of the panel under the blocks list (**Report \> Library...** takes you there). It shows how many inputs each item has and how many times it is used, and has buttons to **Place**, **Edit**, **Rename**, **Duplicate** and **Delete** an item. **Next Use** finds the places where an item is used, one after the other. You can also drag an item from the list onto the blocks list to place it. See [The Window](<report-builder-window>).

## Convert to blocks

Right-click a Library item block and choose **Convert to blocks**. The use is replaced by ordinary copies of the item's blocks, with its inputs filled in. The item stays in the library.

## Copying to another report

When you copy blocks that use a library item, the item goes with them. When you paste them into a report that already has an item with the same name but different blocks, the pasted item is named "Name (2)".

## Later

A library item belongs to one report. A personal library that you can share between your reports may come in a later version. An item cannot hold another library item.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Group](<report-builder-block-group>)
* Next topic: [If and Else](<report-builder-block-if>)