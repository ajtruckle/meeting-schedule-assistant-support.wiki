# Header

Use a Header for whatever belongs at the top of the page, such as the congregation name, the title and a line under them. Unlike an ordinary heading, it can be repeated on every page. It holds other blocks, like a [Group](<report-builder-block-group>), so you can put anything you like in it.

![Header editor with Show on set to Every page, and the Text tab for font, size and alignment with light and dark samples.](<lib/rb-block-header.png>)

*Figure 278. Choosing where the header is printed.*

Choose **Show on**:

* **Every page** (the default): the header is printed at the top of every page, including pages that start because the one before is full. The hint (default: every page) appears only when **First page** is chosen.
* **First page**: the header is printed once, at the top of the report.

A report can have only one Header, and it is always the first block, straight under **Report**. When you add it, it goes there whichever block is selected. It cannot be moved, dragged or duplicated, and no other block can go above it. You can remove it, cut it, or copy it into a report that has no Header yet.

A Header can hold anything a Group can. It is outside every Records block, so it shows things that belong to the whole report: text, labels, the congregation name, today's date, parameters and expressions using them. It cannot show something that changes from page to page, such as the week on that page.

Page breaks set inside a Header are ignored.

In the preview, an Every page header is shown at the top and again after each grey page-break band. On pages that start because the one before is full it is only printed, but the dashed page-end lines allow for its height. **Copy for Word** copies it once, at the top.

The S-140 sample reports use a Header for the congregation name and the schedule title.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Heading](<report-builder-block-heading>)
* Next topic: [Text](<report-builder-block-text>)