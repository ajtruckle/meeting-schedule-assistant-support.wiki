# How to use Foreign-Language Group mode

| The following help topic has been kindly provided by one of our users. We hope that the information provided will assist you in making any needed changes to your scripts. |
| --- |


## Overview

We are in a **English** speaking congregation and we have the privilege of sponsoring a **Lingala** Foreign-Language Group. The foreign language group attached to our congregation conducts sections of the midweek meeting each week, though that **varies** depending on the **week of the month**:

* During weeks **one**, **two** and **four** all the parts are automatically presented in the foreign language (except some of the *Living as Christian* items).
* During the **remaining weeks**, only the *Congregation Bible Study* is conducted.

![Note Icon](<lib/IMG\_Note.png>)We had to make changes to the **Workbook-S-140 template** to cater the above issues.

## Frequently Asked Questions

### How do we test if we are in Foreign-Language Group mode?

There is an attribute that you can check for this. For example:

| \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1')**"\> &nbsp; \<\!-- ***Do something*** --\> \</**xsl:when**\> |
| --- |


### How do we test which week number we are on?

Each week as an attribute indicating this. For example:

| \<**xsl:when** test="**(@BookmarkId='2' or @BookmarkId='4')**"\> &nbsp; \<\!-- ***Do something*** --\> \</**xsl:when**\> |
| --- |


![Note Icon](<lib/IMG\_Note.png>)The (**@BookmarkId='2'** or **@BookmarkId='4'**) refers to **weeks 3 and 5** (zero based indexing).

## Issue 1

First, we needed to make sure that during the weeks when we are conducting just the *Congregation Bible Study* (the **third** and **fifth weeks**) that the schedule points to the **main auditorium**.

Find this section:

| \<**td** class="**cellName**"\> &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; \<**xsl:when** test="**Chairman/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Chairman**"/\>**\&#160;** &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Chairman**"/\>**\&#160;** &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; \</**xsl:choose**\> &nbsp; \<**xsl:if** test="**@NumberClasses \&gt;= 2**"\> &nbsp; &nbsp; \<**br**/\> &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**AuxCounsellor1/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**AuxCounsellor1**"/\>**\&#160;** &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**AuxCounsellor1**"/\>**\&#160;** &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**xsl:if**\> &nbsp; \<**xsl:if** test="**@NumberClasses = 3**"\> &nbsp; &nbsp; \<**br**/\> &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**AuxCounsellor2/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**AuxCounsellor2**"/\>**\&#160;** &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**AuxCounsellor2**"/\>**\&#160;** &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**xsl:if**\> |
| --- |


See the first \<**xsl:choose**\> entry? We add a new \<**xsl:when**\> clause at the top so that it looks like this:

| \<**xsl:choose**\> &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and (@BookmarkId='2' or @BookmarkId='4')**"\> &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; \</**xsl:when**\> &nbsp; \<**xsl:when** test="**Chairman/@Duplicate=1**"\> &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Chairman**"/\>**\&#160;** &nbsp; &nbsp; \</**span**\> &nbsp; \</**xsl:when**\> &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; \<**xsl:value-of** select="**Chairman**"/\>**\&#160;** &nbsp; \</**xsl:otherwise**\> \</**xsl:choose**\> |
| --- |


We have applied a combination of the principles explained in the Frequently Asked Questions section. The new \<**xsl:when**\> clause does the following:

* Confirms that we are in the **Foreign-Language Group** mode.
* Confirms that we are on **week 3** or **5**
* Displays the **Main Hall** label instead of the Chairman's name.

Now locate this section in the script:

| \<\!--***Display the name of the brother assigned***--\> \<**xsl:template** match="**Name \| PrayerOpen \| PrayerEnd**"\> &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**td**\> \</**xsl:template**\> |
| --- |


We need to introduce two new \<**xsl:when**\> clauses at the top like this:

| \<\!--***Display the name of the brother assigned***--\> \<**xsl:template** match="**Name \| PrayerOpen \| PrayerEnd**"\> &nbsp; \<**td** class="**cellName**"\>&nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and (**&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='2'\] or** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='4'\] or self::PrayerOpen or self::PrayerEnd)**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and .='' and self::Name**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\>&nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**td**\> \</**xsl:template**\> |
| --- |


In the **first clause** we are:

1. Confirming that we are in the **Foreign-Language Group** mode.
1. Confirming that we are on **weeks 3** or **5**.
1. Or testing if the **current element** is **PrayerOpen** or **PrayerEnd**.\
In the **second clause** we are again confirming that we are in the **Foreign-Language Group** mode. Except, this time, we limit our test to the **Name** element. It checks to see if there is an **assigned participant** for that item (mainly the *Living as Christian* section). If it finds it is **blank** it will display the label for the **main auditorium**.

![Note Icon](<lib/IMG\_Note.png>)This allows our group to assign a speaker for some of those items but not all and still correctly display on the schedule where the part originates from.

***

## Issue 2

Now all that is required is to make similar changes to a few more of the templates in the file:

* Locate the **Chairman** template:

| \<\!--***Displays the chairman label***--\> \<**xsl:template** name="**Chairman**"\> &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; \<\!--***Trims the " :" from the end of the chairman label***--\> &nbsp; &nbsp; \<**xsl:value-of** select="**normalize-space(translate(//Labels/Chairman,':',''))**"/\> &nbsp; \</**td**\> \</**xsl:template**\> |
| --- |


And change it like this:

| \<\!--***Displays the chairman label***--\> \<**xsl:template** name="**Chairman**"\> &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; \<\!--***Trims the " :" from the end of the chairman label***--\> &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and (**&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='2'\] or** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='4'\])**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**normalize-space(translate(//Labels/Chairman,':',''))**"/\> &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**td**\> \</**xsl:template**\> |
| --- |


* Locate the **BibleReadingItem** template and identify the **Readers** loop:

| \<\!--***Displays all of the bible reading students for each class***--\> \<**xsl:template** match="**BibleReadingItem**"\> &nbsp; \<**tr**\> &nbsp; &nbsp; \<**xsl:apply-templates** select="**Time**" mode="**End**"/\> &nbsp; &nbsp; \<**td** class="**cellTheme**"\> &nbsp; &nbsp; &nbsp; \<**span** class="**bulletTFGW**"\>**\&#8226;**\</**span**\> &nbsp; &nbsp; &nbsp; \<**span** class="**textTheme**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Type**"/\> &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Time**" mode="**Duration**"/\> &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Material**"/\> &nbsp; &nbsp; \</**td**\> &nbsp; &nbsp; \<**td** class="**cellPosition**"\> &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Labels/Student**"/\> &nbsp; &nbsp; \</**td**\> &nbsp; &nbsp; \<**xsl:for-each** select="**Readers/Reader**"\> &nbsp; &nbsp; &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; \</**td**\> &nbsp; &nbsp; \</**xsl:for-each**\> &nbsp; \</**tr**\> \</**xsl:template**\> |
| --- |


We introduce a new \<**xsl:when**\> clause here so it looks like this:

| \<\!--***Displays all of the bible reading students for each class***--\> \<**xsl:template** match="**BibleReadingItem**"\> &nbsp; \<**tr**\> &nbsp; &nbsp; \<**xsl:apply-templates** select="**Time**" mode="**End**"/\> &nbsp; &nbsp; \<**td** class="**cellTheme**"\> &nbsp; &nbsp; &nbsp; \<**span** class="**bulletTFGW**"\>**\&#8226;**\</**span**\> &nbsp; &nbsp; &nbsp; \<**span** class="**textTheme**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Type**"/\> &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Time**" mode="**Duration**"/\> &nbsp; &nbsp; &nbsp; \<**xsl:apply-templates** select="**Material**"/\> &nbsp; &nbsp; \</**td**\> &nbsp; &nbsp; \<**td** class="**cellPosition**"\> &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Labels/Student**"/\> &nbsp; &nbsp; \</**td**\> &nbsp; &nbsp; \<**xsl:for-each** select="**Readers/Reader**"\> &nbsp; &nbsp; &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and (**&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='2'\] or** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='4'\])**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**.**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**td**\> &nbsp; &nbsp; \</**xsl:for-each**\> &nbsp; \</**tr**\> \</**xsl:template**\> |
| --- |


* Locate the **Students** template:

| \<\!--***Displays the student and assistant for the current student item***--\> \<**xsl:template** match="**Students**"\> &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**../@IsSampleVideo=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**@ChairmanHandleSampleVideo=0**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Labels/Counsellor**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!--***Trims the " :" from the end of the chairman label***--\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**normalize-space(translate(//Labels/Chairman,':',''))**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**Student/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Student**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Student**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:if** test="**../@IsTalk=0**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**br**/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**Assistant/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Assistant**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Assistant**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:if**\> &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**td**\> \</**xsl:template**\> |
| --- |


We change it like this:

| \<\!--***Displays the student and assistant for the current student item***--\> \<**xsl:template** match="**Students**"\> &nbsp; \<**td** class="**cellName**"\> &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**../@IsSampleVideo=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and (**&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='2'\] or** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='4'\])**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**@ChairmanHandleSampleVideo=0**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Labels/Counsellor**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<\!--***Trims the " :" from the end of the chairman label***--\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**normalize-space(translate(//Labels/Chairman,':',''))**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**//MeetingWorkBook/Settings/ForeignGroupMode='1' and (**&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='2'\] or** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; **ancestor::Meeting\[@BookmarkId='4'\])**"\> &nbsp; &nbsp; &nbsp; &nbsp; \<**em**\>\<**xsl:value-of** select ="**//Labels/MainHall**"/\>\</**em**\> &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**Student/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Student**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Student**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:if** test="**../@IsTalk=0**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**br**/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**Assistant/@Duplicate=1**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**span** class="**textDuplicate**"\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Assistant**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**span**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**Assistant**"/\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:if**\> &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\> &nbsp; &nbsp; \</**xsl:choose**\> &nbsp; \</**td**\> \</**xsl:template**\> |
| --- |


This last change ensures that we correctly insert the right term for the auxiliary classroom in the foreign language.

***

## Download

We hope you have found this article helpful and that it has given you an insight into the power of using XML / XSL scripting. You should be able to prepare your schedules in such a manner that fits the needs of your congregation and Foreign-Language Group.

![Note Icon](<lib/IMG\_Note.png>)This customized script is available to [download](<https://github.com/ajtruckle/meeting-schedule-assistant-support/discussions/90> "target=\"\_blank\"") on the website. Feel free to give it a try and see if it meets the needs of your group.
