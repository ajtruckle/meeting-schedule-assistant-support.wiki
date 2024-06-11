# How to use Script Builder

## Sample Scenario

Objective: To add Duty Assignments to the Workbook S-140 Legacy template.

In this tutorial you will see how to add a Duty Assignments list to an existing schedule template. What you learn can help you make more extensive schedules\!

* [Step 1](<msa-advanced-howto-script-build#STEP1>) — Start the Meeting Editor
* [Step 2](<msa-advanced-howto-script-build#STEP2>) — Configure
* [Step 3](<msa-advanced-howto-script-build#STEP3>)&nbsp; — Update the stylesheet
* [Step 4](<msa-advanced-howto-script-build#STEP4>) — Update the template
* [Updating the display](<msa-advanced-howto-script-build#Updating>)&nbsp;
* [Additional Resources](<msa-advanced-howto-script-build#ADDITIONAL\_RESOURCES>)

![Notes Icon](<lib/IMG\_Note.png>)This **How To** tutorial uses the **Legacy** template as a worked example and is not to be treated as an exhaustive set of instructions. It does go through the fundamentals of the steps involved in using the [Script Builder](<mwb-editor-script-builder>). Please use the [Discussions](<https://github.com/ajtruckle/meeting-schedule-assistant-support/discussions> "target=\"\_blank\"") area on GitHub if you need further assistance.

***

### Step 1

* Start the **Meeting Editor** by creating a new schedule or opening an existing one.
* Select "Workbook S-140 Legacy" from the [Styles](<mwb-editor-section8>) list.

![Select template](<lib/IMG\_ScriptBuilder\_Tutorial\_SelectTemplate.png>)

### Step 2

* Open Script [Script Builder](<mwb-editor-script-builder>) by clicking Tools \> Script Builder.

![Script Builder](<lib/IMG\_ScriptBuilder\_Tutorial\_ScriptBuilder.png>)

* Adjust the following settings:

  * **Schedule Type**: Default.
  * **Duty History Mode**: Midweek.
  * **Duty assignments to include**: Select the assignments that you want to include.
  * **Adjust order**: Change the order of the assignments if you want to.

You should now see some sample CSS / XSL code on the right-hand side.

![Notes Icon](<lib/IMG\_Note.png>)In this tutorial the *Report Mode* is *Meeting* and we are only interested in the **Midweek** duty assignments. So we selected **Midweek** in the drop-down list. So go ahead and select the mode you want to use.

### Step 3

* Move the **Script Builder** window to one side (keep it open).
* Right-click the schedule and select **View** -\> **CSS** from the context menu and it should open the stylesheet in the built-in text editor.

![Context menu \> View \> CSS](<lib/IMG\_ScriptBuilder\_Tutorial\_ViewCSS.png>)

* Adjust the layout so you can see both the **Script Builder** and **Script Editor** side by side:

![Both editor windows side by side](<lib/IMG\_ScriptBuilder\_Tutorial\_EditorsSideBySide.png>)

* Save the stylesheet with a new name (**File** \> **Save As File ..**.). Rename it by added a suffix (eg: "-Duty"):

![Image](<lib/IMG\_ScriptBuilder\_Tutorial\_SaveScript.png>)

* Select all the CSS code from the **Script Builder** window, then right click and select **Copy** (or press **CTRL+A**). **Paste** the copied CSS code into the Duty.css at the very beginning (line 1). Like this:

![CSS code copied to Script Editor](<lib/IMG\_ScriptBuilder\_Tutorial\_CopyPasteCSS.png>)

* **Save** the CSS file and close the **Script Editor**. But keep the **Script Builder** open.

![Image](<lib/IMG\_ScriptBuilder\_Tutorial\_SaveXSL.png>)

### Step 4

* Right-click the schedule and select **View** -\> **XSL** from the context menu and it should open the template in the **Script Editor**.
* Save the template with a new name (**File** \> **Save As File ...**). Rename it by added a suffix (eg: "-Duty"):
* Select the **XSL** tab in the **Script Builder**.

The script needs to be copied into the renamed template in **several stages** as detailed below.

### Stage 1

As instructed "Add this to the **xsl:stylesheet** node right at the top". Like this:

![XSL \> copy first line into Duty.xsl](<lib/IMG\_ScriptBuilder\_Tutorial\_Step4\_Stage1.png>)

### Stage 2

As instructed "This goes towards the top of the script, just after the **xsl:output** node". Like this:

![XSL \> Copy stage 2](<lib/IMG\_ScriptBuilder\_Tutorial\_Step4\_Stage2.png>)

### Stage 3

Change the name of the linked CSS file to the new file. Do this by locating the line which has the word **link**:

![XSL \> Copy Stage 3](<lib/IMG\_ScriptBuilder\_Tutorial\_Step4\_Stage3.png>)

### Stage 4

Now copy the **function call** line and paste *where you would like the duty history displayed*.

![Notes Icon](<lib/IMG\_Note.png>)This **How To** help topic assumes you want the assignments displayed at the bottom.

![XSL \> Copy Stage 4](<lib/IMG\_ScriptBuilder\_Tutorial\_Step4\_Stage4.png>)

### Stage 5

Copy the **actual function** and paste it towards the bottom of the XSL file:

![XSL \> Final stage](<lib/IMG\_ScriptBuilder\_Tutorial\_Step4\_Stage5.png>)

* **Save** the template and close the editor.
* **Close** the Script Builder.

***

## Updating the Display

1. **Close** the Script Builder.
1. **Select** the new Duty template from the drop-down list.

![Final example showing duty assignments](<lib/IMG\_ScriptBuilder\_Tutorial\_FinalExample.png>)

![Notes Icon](<lib/IMG\_Note.png>)There is no right or wrong way to present the duty info. This **How To** help topic presents the assignments in a basic list to cover all needs as simply as possible but you could now re-work the script to display the information in anyway you like.

***

## Additional Resources

Help Topics

* [Duty Assignment History](<msa-advanced-srr-duty-hist>)
* [Script Builder](<mwb-editor-script-builder>)&nbsp;

Other Templates / Tutorials

* [Custom Workbook S-140: With Weekend Meeting and Duty Assignments (in English)](<https://www.publictalksoftware.co.uk/sdm\_downloads/workbook-s-140-with-weekend-meeting-and-duty-assignments-in-english/> "target=\"\_blank\"")
