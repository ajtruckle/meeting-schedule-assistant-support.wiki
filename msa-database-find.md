# Find Entries

Open the **Find** window from the **Search** menu or by pressing **Ctrl+F**.

![Search menu](<lib/DLG\_Find\_Menu.png>)

***

## Overview

This window allows you to search for specific entries based on text, numbers, or dates. The available options and their functions are:

## ![Image](<lib/DLG\_Find.png>)

### **Search Criteria**

* **Find this text:**\
Enable this option to search for a text string across all fields. Enter the desired text in the input box.
* **Find this number:**\
Enable this option to search for a number in numerical fields only. Enter the desired number in the input box.

  * When this option is selected, the *Match* dropdown displays the number match options, with the default being "Must Be".

* **Find this date:**\
Enable this option to search for a specific date in date fields only. Use the calendar control or type the date manually.

  * When this option is selected, the *Match* dropdown displays the date match options, with the default being "Exact Date".

### **Match Options**

Select how the search should match entries.

#### **Text Matching Options**

* **Whole Field**: Matches the entire field.
* **Any Part of Field**: Matches if the search term appears anywhere in the field.
* **Start of Field**: Matches if the search term appears at the beginning of the field.

#### **Number Matching Options**

* **Must Be**: Matches numbers that are exactly equal to the specified value.
* **Must Not Be**: Excludes numbers that are exactly equal to the specified value.
* **Must Be Less Than**: Matches numbers that are less than the specified value.
* **Must Be, or Be Less Than**: Matches numbers that are equal to or less than the specified value.
* **Must Be More Than**: Matches numbers that are greater than the specified value.
* **Must Be, or Be More Than**: Matches numbers that are equal to or greater than the specified value.
* **Must Be Multiple Of**: Matches numbers that are exact multiples of the specified value.

#### **Date Matching Options**

* **Exact Date:** Matches the exact date entered.
* **Before Date:** Matches any date before the entered date.
* **After Date:** Matches any date after the entered date.

### **Performing the Search**

1. Set your search criteria and options.
1. Click **Find** to locate the first matching record.

   * If the input is invalid (e.g., an empty string), you’ll hear a beep.
   * If a match is found, it will be displayed.

1. To find additional matches, use **Find Next** on the Search menu (or the F3 hotkey).
