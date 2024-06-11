# Chairman's Worksheet

You can change how comments are displayed by adjusting the default templates. For example, you could make each type of comment look different on the worksheet if you wanted to\!

Here is summary of how the comments are displayed using the default templates.

* [Style Sheet](<msa-advance-mwb-chairman#STYLE\_SHEET>)
* [XML Data](<msa-advance-mwb-chairman#XML\_DATA>)
* [XSL Script](<msa-advance-mwb-chairman#XSL\_SCRIPT>)

### Style Sheet

The style sheet uses these classes to format how the comments are displayed:

**.cellChairmanNotes** {\
&nbsp; &nbsp; **border-left**: 1px solid #d3d3d3;\
&nbsp; &nbsp; **border-right**: 1px solid #d3d3d3;\
&nbsp; &nbsp; **border-top**: 1px none #d3d3d3;\
&nbsp; &nbsp; **border-bottom**: 1px solid #d3d3d3;\
}\
**.textChairmanNotes** {\
&nbsp; &nbsp; **font-size**: 10pt;\
&nbsp; &nbsp; **padding**: 2mm;\
&nbsp; &nbsp; **margin**: 0;\
&nbsp; &nbsp; **min-height**: 25mm;\
&nbsp; &nbsp; **text-align**: left;\
}\
**.containerAnnounce** {\
&nbsp; &nbsp; **margin-top**: 0.5em;\
}

### XML Data

The XML data includes the comments using the following syntax:

\<**ChairmanNotes**\>\
**&nbsp;** &nbsp; \<**OpeningComments**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Comments**\>**Note 1**\</**Comments**\>\
**&nbsp;** &nbsp; \</**OpeningComments**\>\
**&nbsp;** &nbsp; \<**ClosingComments** IncludeNextWeeksStudents="**1**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**Comments**\>**Note 2**\</**Comments**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**ClosingAnnouncements**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**Announcement**\>**Announcement 1**\</**Announcement**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**Announcement**\>**Announcement 2**\</**Announcement**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**ClosingAnnouncements**\>\
**&nbsp;** &nbsp; \</**ClosingComments**\>\
**&nbsp;** &nbsp; \<**Treasures1**\>**Note 3**\</**Treasures1**\>\
**&nbsp;** &nbsp; \<**Treasures2**\>**Note 4**\</**Treasures2**\>\
**&nbsp;** &nbsp; \<**Living1**\>**Note 5**\</**Living1**\>\
**&nbsp;** &nbsp; \<**Living2**\>**Note 6**\</**Living2**\>\
**&nbsp;** &nbsp; \<**Living3**\>**Note 7**\</**Living3**\>\
\</**ChairmanNotes**\>

### XSL Script

The script includes these templates:

\<**xsl:template** match ="**OpeningComments \| ClosingComments \| Treasures1 \| Treasures2 \| Living1 \| Living2 \| Living3**" mode="**ChairmanNotes**"\>\
**&nbsp;** &nbsp; \<**tr**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**td** colspan="**4**" class="**cellChairmanNotes**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**textChairmanNotes**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**self::OpeningComments**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Comments**" disable-output-escaping="**yes**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**self::ClosingComments**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Comments**" disable-output-escaping="**yes**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**ClosingAnnouncements**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:if** test="**@IncludeNextWeeksStudents='1'**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:variable** name="**AssignHistoryPath**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//Settings/ForeignGroupMode=1**"\>**ForeignAssignHistory.xml**\</**xsl:when**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\>**AssignHistory.xml**\</**xsl:otherwise**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:variable**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:variable** name="**AssignHistory**" select="**document($AssignHistoryPath)**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:variable** name="**week**" select="**../../Date/@NextWeek**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**div** class="**NextWeeksStudents-Container**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**$AssignHistory/AssignmentHistory/\*\[name()=$week\]/StudentItems**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**MainHall**" select="**//Labels/MainHall**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**AuxClass1**" select="**//Labels/AuxClass1**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:with-param** name="**AuxClass2**" select="**//Labels/AuxClass2**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:apply-templates**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:if**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**" disable-output-escaping="**yes**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**div**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**td**\>\
**&nbsp;** &nbsp; \</**tr**\>\
\</**xsl:template**\>\
\
\<**xsl:template** match="**OpeningAnnouncements \| ClosingAnnouncements**"\>\
**&nbsp;** &nbsp; \<**div** class="**containerAnnounce**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**span** class="**textAnnounceHeading**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Labels/Announcements**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**span**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**ul**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Announcement**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**ul**\>\
**&nbsp;** &nbsp; \</**div**\>\
\</**xsl:template**\>\
\
\<**xsl:template** match="**Announcement**"\>\
**&nbsp;** &nbsp; \<**li**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\>\
**&nbsp;** &nbsp; \</**li**\>\
\</**xsl:template**\>

The main template has been designed to display all of the chairman's comments on the worksheet in the same way. This template is called wherever you want a specific comment to be displayed. For example:

\<**xsl:apply-templates** select="**ChairmanNotes/OpeningComments**" mode="**ChairmanNotes**"/\>

You will find similar lines of code in the **Worksheet** script that displays the other comments.
