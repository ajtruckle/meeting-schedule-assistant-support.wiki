# Image

Shows a picture: either one fixed picture, or a different one for each record. In the editor:

* **File**: browse for the picture (PNG, JPG, GIF, BMP, SVG, WebP, AVIF or ICO). You can also type a web address. TIFF pictures cannot be shown.
* **Field**: available when the Image is inside a Records block. Choose the field that holds each record's picture, such as the image of a special event. A record without a picture shows nothing.
* **Alternative text**: a short description, shown if the picture cannot be loaded.
* **Width (%)**: how much of the available space the picture uses, from 1 to 100. Leave it empty to show the picture at its actual size. A picture is never wider than the space it sits in.
* **Width field**: used with **Field**. Takes the width from each record, such as the image width of a special event. If a record has no width, **Width (%)** is used. Choose **(Default)** to use **Width (%)** for every record.
* **Alignment**: left, centre or right.

![Image window with a Field and Width field chosen and a preview showing a tropical beach.](<lib/rb-block-image.png>)

*Figure 279. Showing a different picture for each record.*

The **Preview** shows the picture with your width, alignment and background settings. With **Field**, it shows the first record that has a picture. SVG pictures and web addresses cannot be previewed, but they still appear in the report.

On the **Colours** tab you can set a **background colour** for light and dark appearance. On the **Layout** tab you can set the space above and below, and page breaks.

The report only links to the picture; it does not keep a copy. If you move, rename or delete the file, the picture no longer appears. Pictures are not included in MSA backups. A block with no file or field shows nothing.

An Image can go inside Columns, Records, Group and If blocks.

## Navigation

* Parent topic: [Blocks](<report-builder-blocks>)
* Previous topic: [Separator](<report-builder-block-separator>)
* Next topic: [Repeat](<report-builder-repeat>)