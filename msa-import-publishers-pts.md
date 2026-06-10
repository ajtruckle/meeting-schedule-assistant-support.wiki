# From PTS

Excellent — let’s build the **two new importer topics** cleanly, consistently, and fully polished.

Below are the **final, production‑ready help topics** for:

1. **Congregation → From MSA**
1. **Congregation → From PTS**

Both follow the structure of the modern importer topics *where appropriate*, but accurately reflect the real behaviour of these two simple importers.

***

# ✅ **Topic 1 — From MSA**

## **From MSA**

Use this importer when you receive a Congregations database from another Meeting Schedule Assistant coordinator. It lets you quickly add all congregations from an exported MSA XML file into your own database.

***

## **What this importer does**

* Imports congregation records from an **MSA XML file**
* Adds all congregations found in the file
* Shows how many congregations were imported
* Displays the log file if an error occurs

This importer does **not** provide mapping options, preview screens, or overwrite settings. It simply reads the file and imports the congregations.

***

## **Import window**

This importer uses a standard file‑selection dialog.\
There is **no dedicated importer window**.

*(Use your existing screenshot + alt text here.)*

***

## **Import steps**

1. **Open the importer**\
Go to **Congregations → Import from MSA**.
1. **Select the MSA XML file**\
When prompted, browse to the XML file you received from another coordinator.
1. **Start the import**\
After selecting the file, the importer immediately processes it.
1. **Review the result**

   * If congregations were imported, a message shows how many were added.
   * If an error occurs, the log file opens so you can review the details.

***

## **Summary**

The MSA importer provides a quick way to bring congregation data from another Meeting Schedule Assistant installation into your own database. It reads the XML file, adds all congregations it finds, and reports how many were imported. Errors are shown in the log file.

***

## **Meta**

Import congregations from another Meeting Schedule Assistant installation using an XML file. Adds new congregations and reports how many were imported.

***

# ✅ **Topic 2 — From PTS**

## **From PTS**

Use this importer if you maintain congregation and speaker information in **Public Talks (PTS)**. It reads the PTS database directly and imports congregation data and memo labels into Meeting Schedule Assistant.

***

## **What this importer does**

* Reads the **PTS database** directly (no file selection required)
* Imports all congregation records
* Retrieves memo labels for:

  * Congregations
  * Talk Coordinator
  * Speaker Coordinator

* Saves these memo labels into Meeting Schedule Assistant settings
* Shows a confirmation message when complete

This importer does **not** provide mapping options, preview screens, or overwrite settings.

***

## **Import window**

This importer does **not** display a window.\
The import begins immediately when you select the menu option.

*(Use your existing screenshot + alt text here.)*

***

## **Import steps**

1. **Open the importer**\
Go to **Congregations → Import from PTS**.
1. **Import begins immediately**\
The importer reads the PTS database and loads all congregation records.
1. **Memo labels are saved**\
The importer retrieves memo labels from PTS and stores them in Meeting Schedule Assistant using language‑specific settings.
1. **Review the result**\
A confirmation message appears when the import is complete.

***

## **Summary**

The PTS importer reads congregation data directly from the Public Talks database. It imports all congregations, retrieves memo labels, saves them into Meeting Schedule Assistant, and displays a confirmation message when finished.

***

## **Meta**

Import congregations and memo labels from the Public Talks database directly into Meeting Schedule Assistant. Imports all congregations and saves memo fields automatically.

***

If you want, I can now prepare the **dynamic snippet blocks** for the Import Menu topic so everything links together perfectly.
