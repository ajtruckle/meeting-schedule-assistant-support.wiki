# Snippet

Do you use the same few blocks again and again? Turn them into a **snippet**. You make it once and use it wherever you like, and when you change it, every place changes with it. The S-140 reports, for example, use one **Time cell** snippet on every row. To change the look of all the times, you change that one snippet.

Each place where you use a snippet is called an **instance**.

**Try it.** Select a block, right-click it and choose **Make snippet...**. Then open the **Snippets** tab and drag your snippet to another place. That is all you need to get going. The rest of this topic is for when you want to do more.

![Inserted Snippet window with the snippet Week song and prayer row, its four variables and their values, bullet list options and appearance settings.](<lib/rb-block-snippet-item.png>)

*Figure 291. Placing a snippet and filling in its variables.*

## Making a snippet

Select a block, or Shift+click to select a run of blocks, then right-click and choose **Make snippet...**. Give the snippet a name. The blocks move into the report's snippets, and one **Snippet** block takes their place. The preview stays the same.

## Using a snippet

Choose **Add**, then **Snippet**, and pick it from the list. Or open the **Snippets** tab under the blocks list and **drag** the snippet onto the blocks list: a line shows where it will go, and it is placed when you let go. Or select it in the **Snippets** tab and click **Place**. Fill in its variables (if it has any). A Snippet block can go anywhere a Group can go. It takes its look from where it is placed, like any other block. Use the **Appearance** tab to change the look of this one instance only, for example to make it bold.

Like a Group, a snippet can show its blocks as a bullet list. Tick **Show as a bullet list** to give each block in it its own bullet and indent. A block with nothing to show gets no bullet. By default a bullet is the same colour as its text. Use **Bullet colour** to colour only the bullets: **Light appearance** is used normally and **Dark appearance** when the report is shown in dark mode. Until you choose a colour, each button shows the default (light #212529, dark #E3E5E8). **Reset** goes back to it. The colours are available when **Show as a bullet list** is ticked.

A **Text** variable has a **{ }** button beside its value. It inserts a label, or a value such as today's date or a parameter, where the cursor is. You can also select some text and make it a label.

**Edit snippet definition** opens the Snippet definition window on top of the Inserted Snippet window. When you close it, you are back at the instance you were filling in.

## Variables

A variable is a value that can be different in each instance. For example, a **Name with label** snippet can have a *caption* variable and a *field* variable, so the same snippet can show "Chairman: name" or "Prayer: name".

You do not add variables by hand. Inside the snippet, write {name} in a block's text, the same way you write a parameter, and the snippet gets a variable called *name*. Take the last {name} out and the variable goes too. If an instance has given that variable a value of its own, the variable stays in the list, greyed and marked *unused*, until you click **OK** in the Snippet definition window, so that nothing is lost by accident. **Cancel** brings it back.

If a Field block's **Field** box holds only one {name}, the variable is a **Field** variable: each instance then chooses a field of the records it sits in. A Field block that names one fixed field, for example *Chairman*, has nothing to change from place to place, so it has no variable. To let each instance choose the field, type {field} in the Field box instead.

A snippet can have up to 6 variables. If an instance leaves a variable empty, the variable's **Default** is used. The names of parameters, and of Repeat values inside the snippet, are not variables.

In short: a **variable** is a blank in the snippet, written {name} inside it; a **value** is what one instance puts in that blank. To see the values of an instance, select it and look at **Values for this instance** in the [Properties tab](<report-builder-window>). While you edit the definition, **Values in each instance** in the Snippet definition window lists the values that every instance gives.

## Editing a snippet definition

Double-click a Snippet block and click **Edit snippet definition**. You can also select the snippet in the **Snippets** tab under the blocks list and click **Edit snippet blocks**, or double-click it (or press Enter).

## The Snippet definition window

The snippet opens in its own window. The report's blocks list stays as it is, behind the window.

![Window for editing the snippet Week song and prayer row, with its variables, the places it is used and its blocks.](<lib/rb-block-edit-snippet-definition.png>)

*Figure 292. The Snippet definition window.*

The left side of the window shows:

* **Snippet name**. You can change it here; every instance follows.
* **Variables**: each with its kind and default. A new variable is added at the end of the list. Select one and use the **Move Up** and **Move Down** buttons above the list to change the order, which is also the order an instance asks for them in. The heading shows how many there are: a snippet can have at most 6. Double-click a variable, or select it and press Enter, to change its **Name**, **Label**, **Kind** and **Default**. When you rename a variable, every {name} in the snippet and every instance's value follow. If you change the kind from Text to Field and some instances hold a value that is not a field of their records, you are told which, and asked first. There is no button to add a variable: type {name} in a block.
* **Where this snippet is used**: each instance and the values it gives. If an instance gives no value, the variable's default is used.

Drag the bar under the Variables list to give more room to either list.

The right side shows the snippet's blocks, with the same toolbar buttons as the main blocks list. Add, edit, drag, copy, paste and undo all work as usual, and so do the right-click menu and the keys.

The preview still shows the whole report and refreshes on every change, so you can see every instance change as you work. Move the window aside to watch it. When you open the window, the preview scrolls to the first instance, and when you select a block in the window, its copy at the first instance is marked in the preview. Until you close the window, you cannot click or scroll the preview.

A change that would break one of the instances is not allowed. For example, you cannot add a Field to a snippet that is used outside a Records block. When this happens, you get a message that says why, and the change is undone.

**Ctrl+Z** and **Ctrl+Y** work inside the window, but undo stops at the point where you opened it.

* **OK** keeps your changes. If the name is empty or already used by another snippet, you are asked for a different one. Everything you did in the window becomes one step in the report, so a single **Undo** in the builder takes it all back. Variables that are greyed as *unused* are removed.
* **Cancel**, **Esc** or the close button of the window throws the changes away. If you changed anything, you are asked first whether to discard the changes.

When the window closes, the first instance is selected in the blocks list.

## The Snippets tab

The **Snippets** tab of the panel under the blocks list (**Report \> Snippets...** takes you there) lists the snippets in three groups: **In this report**, **My library** and **Built-in**. **Type** shows **Mine**, **Changed** or **Built-in** for library snippets, and **Instances** shows how many times this report uses each one. The buttons act on the selected snippet. **Next Instance** finds its instances, one after the other. You can also drag a snippet from the list onto the blocks list. See [The Window](<report-builder-window>).

## Convert to blocks

Right-click a Snippet block and choose **Convert to blocks**. The instance is replaced by ordinary copies of the snippet's blocks, with its variables filled in. The definition stays in the report.

## Copying to another report

When you copy blocks that use a snippet, the snippet goes with them. When you paste them into a report that already has a snippet with the same name but different blocks, the pasted one is named "Name (2)".

## The snippet library

A snippet can live in three places:

| **Where** | **What it is** | **Who can use it** |
| --- | --- | --- |
| **In this report** | Saved inside the report file | That report only |
| **My library** | Your own snippets | All your reports |
| **Built-in** | Supplied with Meeting Schedule Assistant | All your reports |


When you place a library snippet, the report does not get a copy. It only remembers the snippet's name. Change the library snippet once and every report that uses it changes.

To use a library snippet, choose **Add**, then **Snippet**, or drag it from the **Snippets** tab. The list shows your report's snippets first, then your library, then the built-in ones.

A report cannot use a library snippet if one of its parameters has the same name as one of the snippet's variables. You are told which name clashes.

## Saving a snippet to your library

Select a snippet under **In this report** and click **Save to my library**. You are then asked whether this report should use the library version. **Yes** removes the report's copy, so later changes to the library snippet reach this report. **No** leaves the report as it is. A snippet that uses one of the report's parameters cannot be saved to the library.

## Changing a library snippet

Select it in the **Snippets** tab and click **Edit snippet blocks**, or double-click it. When you click **OK**, you are asked whether to save the changes to your library, and told how many of your saved reports use the snippet.

A built-in snippet is never changed. **Edit a copy** saves your own version under the same name, shown as **Changed**, and your reports use it instead. **Reset to built-in** removes your version.

To change a library snippet for one report only, click **Copy into this report**, or right-click its Snippet block and choose **Convert to report snippet**.

A library snippet cannot be renamed. Use **Duplicate**, then **Delete** the old one. **Delete** tells you how many saved reports use the snippet; those places then print nothing.

## Missing snippets

If a report uses a library snippet that this computer does not have, nothing is printed in that place. The blocks list shows **(missing)** beside the name.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Notes area](<report-builder-block-notes-area>)
* Next topic: [If and Else](<report-builder-block-if>)