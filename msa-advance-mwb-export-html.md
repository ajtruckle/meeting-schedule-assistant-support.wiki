# Exporting to HTML

Exporting the schedule to HTML is a straightforward process if you are using any of the **built-in** templates.

But, there are some things you need to be aware of if you are using a customized template or your own template.

Example:

\<?xml version="1.0" encoding="utf-8"?\>\
\<**xsl:stylesheet** version="**1.0**" xmlns:xsl="**http://www.w3.org/1999/XSL/Transform**" xmlns="**http://www.w3.org/1999/xhtml**"\>\
**&nbsp;** \<**xsl:output** method="**html**" indent="**yes**" version="**4.01**"\
&nbsp; &nbsp; doctype-system="**http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd**"\
&nbsp; &nbsp; doctype-public="**-//W3C//DTD XHTML 1.0 Transitional//EN**"/\>\
**&nbsp;** \<**xsl:param** name="**CSSFile1**"\>\</**xsl:param**\>\
**&nbsp;** \<**xsl:template** match="**/**"\>\
**&nbsp;** &nbsp; \<**html** xmlns="**http://www.w3.org/1999/xhtml**"\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:attribute** name="**lang**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Settings//LanguageCode**"/\>\
**&nbsp;** &nbsp; &nbsp; \</**xsl:attribute**\>\
**&nbsp;** &nbsp; &nbsp; \<**xsl:attribute** name="**dir**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**//Settings/Direction**"/\>\
**&nbsp;** &nbsp; &nbsp; \</**xsl:attribute**\>\
**&nbsp;** &nbsp; &nbsp; \<**head**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**meta** content="**text/html; charset=utf-8**" http-equiv="**Content-Type**" /\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:choose**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:when** test="**$CSSFile1 \!=''**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**style** type="**text/css**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$CSSFile1**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \</**style**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:when**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \<**xsl:otherwise**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; \<**link** rel="**stylesheet**" type="**text/css**" href="**Workbook-S-140.css**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; &nbsp; \</**xsl:otherwise**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \</**xsl:choose**\>

## Step 1

Two things to note from the example above:

**&nbsp;** \<**xsl:param** name="**CSSFile1**"\>\</**xsl:param**\>

This is a list of parameters for all of the CSS style-sheets you are using in your script. So if your template use **two** stylesheets, it would look like this:

**&nbsp;** \<**xsl:param** name="**CSSFile1**"\>\</**xsl:param**\>\
**&nbsp;** \<**xsl:param** name="**CSSFile2**"\>\</**xsl:param**\>

Just replace the line and sequentially number **CSSFile**.

## Step 2

You would then adjust the choose logic if your template uses two style sheets. Example:

\<**xsl:choose**\>\
**&nbsp;** &nbsp; \<**xsl:when** test="**$CSSFile1 \!='' and $CSSFile2 \!=''**"\>\
**&nbsp;** &nbsp; \<**style** type="**text/css**"\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$CSSFile1**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**xsl:value-of** select="**$CSSFile2**"/\>\
**&nbsp;** &nbsp; \</**style**\>\
**&nbsp;** &nbsp; \</**xsl:when**\>\
**&nbsp;** &nbsp; \<**xsl:otherwise**\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**link** rel="**stylesheet**" type="**text/css**" href="**Workbook-S-140.css**"/\>\
**&nbsp;** &nbsp; &nbsp; &nbsp; \<**link** rel="**stylesheet**" type="**text/css**" href="**Workbook-S-140-Extra.css**"/\>\
**&nbsp;** &nbsp; \</**xsl:otherwise**\>\
\</**xsl:choose**\>

You only need to make the above changes if you are using a **customized script**. If you are not sure then please [contact](<contact-form>) me.

![Note Icon](<lib/IMG\_Note.png>)In addition, you need to make sure that you **include the path** to the CSS file so that it can be found. This is **important** if the HTML file is in a different folder. The same principle applies for **Assignment Slips** where they use **images**.
