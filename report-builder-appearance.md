# Appearance

The secret to a good-looking report is to set as little as possible. Choose a font on the **Report** row and every block uses it. Give a **Group** a colour and everything in it follows. You only need to change a single block when you want it to look different.

This works because looks are passed down, from the report to the blocks that hold others, and from those to the blocks inside. A block uses its own setting if it has one. If not, it takes the nearest one above it.

You will find the settings in the block's own window: lower down in Heading, Text and Field, and on the **Appearance** tab in Records, Table and others.

## The settings

**Text** page

* **Font** and **Size**: pick from the list. Until you choose, the list shows the inherited value (the default is Segoe UI, 11 pt). To go back to the inherited value, pick it again.
* **Bold, Italic, Underline**: each box has three states. **Grey (indeterminate)** = leave as inherited. **Ticked** = on. **Unticked** = off. Because of the "off" state, a block can switch off bold that its container turned on.
* **Alignment**: left, centre, right or justified. The default is left.
* **Banner**: shows the text on a coloured band across the page (Heading and Text only).

**Colours** page

* **Text colour** and **Background colour**, each for **light** and for **dark** appearance. Until you choose a colour, the report's own colour is used, and the button shows it. **Reset** puts it back. The dark colours are used when the report is shown in dark mode.
* If you set only a light colour, the dark appearance uses the colour the block inherits (or the normal dark text colour). Set both when the look matters in dark mode.

**Layout** page

* **Line spacing**, **Space above**, **Space below**, and **Page break** before or after the block. Until you choose, a block uses the inherited values. The defaults are line spacing 1.4, space below 6 pt and no space above.
* **Line spacing** can be picked from the list (1.0 to 2.0) or typed, for example 1.15. A typed value must be from 1.0 to 2.0. Picking the default value, or emptying the box, goes back to the inherited value.
* **Vertical alignment** – sets where the content sits when there is spare height: Top, Middle or Bottom. It is available for Columns, Column and Table blocks. A Column uses its Columns block's setting unless you choose its own. The default is Top.
* **Keep on one page**: stops the block being split across two printed pages. It is offered on Group, If, Else and Columns blocks.

**Border** page (not on the Report row)

* **Sides**: tick Top, Bottom, Left and Right for the lines you want.
* **Thickness**: thin, medium or thick.
* **Colour**, for light and for dark appearance. Until you choose one, the report's normal line colour is used (light #DEE2E6, dark #3F4247) and the button shows it. **Reset** goes back to it.
* **Padding**: the space inside the block. The default is 0 for a block with no border and 3 for a block with a border, so text does not touch the line.
* To show two bordered blocks as one box with a single line between them, give the upper one a bottom line and **Space below** 0 pt, and the lower one a top line with no space above. This also works from one record to the next.
* On an Image, the border goes round the picture. Tables ignore padding.

The little preview shows the effect in light and dark appearance, including what the block inherits.

![Border page of the appearance settings, with sides, thickness, colours and padding, and a preview of the bordered text.](<lib/rb-appearance-border.png>)

*Figure 298. Adding a border to a block.*

## Light and dark

MSA's reports follow its light or dark appearance. A report always has light colours and may also have dark ones. Colours you choose for "light" are used in light appearance; those you choose for "dark" are used in dark appearance. The preview in the Report Builder shows the current appearance.

## Where a block's look comes from

From top to bottom:

1. The **Report** row (the font, size, colours and so on of the whole report).
1. A **block that holds others** (Group, Records, Columns, Column, Paragraph, If and Else).
1. The **block** itself.

In a block's window, the list or button for a setting shows the value you get if you leave it alone. The grey text next to it, for example (default: Segoe UI) or (default: 11pt), appears only when you have chosen something different, to remind you what the default is. Picking the default value again clears your choice, so the block goes back to inheriting. The preview shows the effective result.

**Passed down** (inherited): font, size, bold, italic, underline, alignment, line spacing, text colour.

**Not passed down** (belong to the block's own box): background colour, banner, space above and below, page breaks, border and padding. A container's background still shows behind its contents.

Practical uses:

* Set the font once on the **Report** row and everything follows.
* Put several blocks in a **Group** and give the Group a colour.
* Give a **Records** block a smaller font so everything inside it is smaller.

### Exceptions

* Headings keep their own line height and weight unless you change them on the heading.
* A heading's size is relative: Level 1 is 175 %, Level 2 140 % and Level 3 115 % of the inherited size.
* Table cell alignment is chosen per column in the Table block.

- Table style (striped, compact, borders), paper size, orientation and margins are set on the Report row only.

## Copying a look to other blocks

To give several blocks the same look, set up one of them, select it and choose **Copy appearance** (right-click the block, or use the **Edit** menu). Then select another block, or a run of blocks with Shift, and choose **Paste appearance**. One Undo takes it back.

The font, colours, alignment, spacing and border are copied. The text of the blocks is not changed, nor are their page breaks or Keep on one page. Settings that one of the two blocks does not have are left as they are: pasting onto a picture changes no text settings, and a separator takes only the colours.

## Printing and PDF

The preview shows the report on a sheet the size of the page, with its margins. Printing and PDF export use the paper size, orientation and margins set on the Report row. Scale and background graphics are still set in **PDF settings** (right-click in the preview).

## Navigation

* Parent topic: [Report Builder](<report-builder>)
* Previous topic: [Labels](<report-builder-labels>)
* Next topic: [Running Your Reports](<report-builder-run-reports>)