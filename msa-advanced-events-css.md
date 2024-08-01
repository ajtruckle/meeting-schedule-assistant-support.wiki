# Cascade Style Sheets

# Stylesheet Classes

These **classes** have been provided for you to customize how the information is displayed. These can be found towards the end of the stylesheet:

**.event-heading** {\
&nbsp; &nbsp; **padding**: 1mm;\
&nbsp; &nbsp; **color**: #fff;\
&nbsp; &nbsp; **background-color**: #FD00FF;\
&nbsp; &nbsp; **width**: 90mm;\
&nbsp; &nbsp; **font-size**: 12pt;\
&nbsp; &nbsp; **font-weight**: 700;\
&nbsp; &nbsp; **text-transform**: uppercase;\
&nbsp; &nbsp; **vertical-align**: middle;\
}\
\
**.event-date** {\
&nbsp; &nbsp; **padding-left**: 1mm;\
&nbsp; &nbsp; **float**: left;\
&nbsp; &nbsp; **text-transform**: uppercase;\
&nbsp; &nbsp; **font-size**: 11pt;\
&nbsp; &nbsp; **font-weight**: 700;\
}\
\
**.event-description** {\
\
}\
\
**.bullet-event** {\
&nbsp; &nbsp; **padding-right**: 1mm;\
&nbsp; &nbsp; **color**: #FD00FF;\
&nbsp; &nbsp; **font-weight**: normal;\
}\
\
**.event-container** {\
&nbsp; &nbsp; **text-align**: center;\
}\
\
**.event-location** {\
}\
\
**.event-textbefore** {\
}\
\
**.event-textafter** {\
}\
\
**.event-image** {\
}\
\
**.cell-event** {\
&nbsp; &nbsp; **padding-left**: 1mm;\
}\
\
\
/\* For right-to-left: text directions swapped \*/\
\[dir=rtl\] **.event-date** {\
&nbsp; &nbsp; **float**: right;\
}

&nbsp;

The **table-event** class needs to be added to the print section of the CSS file too:

@media print {\
&nbsp; &nbsp; **body** {\
&nbsp; &nbsp; &nbsp; &nbsp; **background**: #FFF;\
&nbsp; &nbsp; }\
\
**&nbsp; &nbsp; .containerPage, .containerMeeting,** \
**&nbsp; &nbsp; .tableDATE, .tableHEADING, .tableTFGW,** \
**&nbsp; &nbsp; .tableAYFM, .tableLAC, .tableWeekend, .table-event** {\
&nbsp; &nbsp; &nbsp; &nbsp; **width**: 99%;\
&nbsp; &nbsp; &nbsp; &nbsp; **min-width**: 99%;\
&nbsp; &nbsp; &nbsp; &nbsp; **max-width**: 99%;\
&nbsp; &nbsp; &nbsp; &nbsp; **padding-left**: 0;\
&nbsp; &nbsp; &nbsp; &nbsp; **padding-right**: 0;\
&nbsp; &nbsp; &nbsp; &nbsp; **margin-left**: auto;\
&nbsp; &nbsp; &nbsp; &nbsp; **margin-right**: auto;\
&nbsp; &nbsp; }\
}
