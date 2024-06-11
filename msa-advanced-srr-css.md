# Cascade Style Sheets

## Sample CSS Document

The default cascade style sheet is called **SRRSchedule.CSS**. It is automatically overwritten every time a schedule is displayed from the current [report settings](<srr-editor-settings-overview>). The sample provide here is based on the settings that I was using at the time. So your default file will have different values.

![Notes Icon](<lib/IMG\_Note.png>)You should never try to change the contents of this file yourself as your changes will be overwritten.

I have provided this sample so that you can see what all the class names are.

| **body** { &nbsp; &nbsp; **font-family**: 'Arial Narrow'; &nbsp; &nbsp; **font-size**: 8pt; &nbsp; &nbsp; **text-align**: left; &nbsp; &nbsp; **color**: #000000; &nbsp; &nbsp; **background-color**: #ffffff; } **.textReportTitle** { &nbsp; &nbsp; **font-family**: 'MS Sans Serif'; &nbsp; &nbsp; **font-size**: 12pt; &nbsp; &nbsp; **font-weight**: 700; &nbsp; &nbsp; **text-align**: center; &nbsp; &nbsp; **color**: #000000; &nbsp; &nbsp; **background-color**: #ffffff; } **.cellHeading** { &nbsp; &nbsp; **font-family**: 'MS Sans Serif'; &nbsp; &nbsp; **font-size**: 12pt; &nbsp; &nbsp; **font-weight**: 700; &nbsp; &nbsp; **text-align**: left; &nbsp; &nbsp; **color**: #000000; &nbsp; &nbsp; **background-color**: #804040; } **.cellSpecialEvent** { &nbsp; &nbsp; **font-family**: 'MS Sans Serif'; &nbsp; &nbsp; **font-size**: 12pt; &nbsp; &nbsp; **font-style**: italic; &nbsp; &nbsp; **text-align**: center; &nbsp; &nbsp; **color**: #000000; &nbsp; &nbsp; **background-color**: #ffffff; } **.cellNote** { &nbsp; &nbsp; **font-family**: 'MS Sans Serif'; &nbsp; &nbsp; **font-size**: 12pt; &nbsp; &nbsp; **font-weight**: 700; &nbsp; &nbsp; **text-align**: center; &nbsp; &nbsp; **color**: #000000; &nbsp; &nbsp; **background-color**: #ffffff; } **table** { &nbsp; &nbsp; **border**: 1px solid #000000; &nbsp; &nbsp; **border-spacing**: 0mm; &nbsp; &nbsp; **border-collapse**: collapse; &nbsp; &nbsp; **width**: 100%; } **table td** { &nbsp; &nbsp; **border**: 1px solid #000000; &nbsp; &nbsp; **padding**: 1mm; } **.cellGap** { &nbsp; &nbsp; **max-height**: none; &nbsp; &nbsp; **padding**: 0; &nbsp; &nbsp; **height**: 5mm; &nbsp; &nbsp; **background-color**: #808040; } **.cellDate** { &nbsp; &nbsp; **text-transform**: uppercase; &nbsp; &nbsp; **background-color**: #ffff80; } **.cellHighlight** { &nbsp; &nbsp; **background-color**: #00ffff; } /\* Use this class if you do want to display any conflicts of assignment \*/ **.cellConflict** { &nbsp; &nbsp; /\* background-color: #ff0000; \*/ } **.rowOdd** { &nbsp; &nbsp; **background-color**: #ff8000; } **.rowEven** { &nbsp; &nbsp; **background-color**: #ff0000; } **.cellEmpty** { &nbsp; &nbsp; **background-color**: #ffffff; } |
| --- |


