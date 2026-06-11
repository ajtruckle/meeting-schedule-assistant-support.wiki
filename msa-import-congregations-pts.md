# From PTS

Use this importer if you maintain congregation and speaker information in **Public Talks (PTS)**. It reads the PTS database directly and imports congregation data and memo labels into Meeting Schedule Assistant.

The **importer** only available when the [Public Talks](<https://www.publictalksoftware.co.uk/public-talks/> "target=\"\_blank\"") application is installed.&nbsp;

## **What this importer does**

* Reads the **PTS database** directly (no file selection required)
* Imports all congregation records
* Retrieves memo labels for:

  * Congregations
  * Talk Coordinator
  * Speaker Coordinator

* Saves these memo labels into Meeting Schedule Assistant settings (see [**Labels**](<msa-database-options#LABELS> "github.com") for where these are stored and customised)
* Shows a confirmation message when complete

This importer does **not** provide mapping options, preview screens, or overwrite settings.

## ⚠️ **Important: Backup Recommended Before Using This Importer**

The PTS importer begins importing **immediately** when you select the menu option.

There is **no preview**, **no confirmation step**, and **no way to undo** the changes once the import starts.

Because this importer writes congregation data, speakers, availability, talk outlines, memo fields, and coordinator details **directly into your Congregations database**, it is strongly recommended that you **create a backup first**.

You can make a backup using the [Backup Settings](<msa-backup-settings>) feature before running this importer.

## Opening the Importer

### From the Import Menu

**Import → Congregations → From PTS**

![Image](<lib/IMG\_Import\_Congregations\_PTS.png>)

*Figure 1: Selecting the PTS Congregation importer from the Import menu.*

## **Import steps**

### **&#49;. Open the importer**

Go to **Congregations → Import from PTS**.

### **&#50;. Import begins immediately**

The importer reads the PTS database and loads all congregation records.

### **&#51;. Memo labels are saved**

The importer retrieves memo labels from PTS and stores them in Meeting Schedule Assistant using language‑specific settings.

### **&#52;. Review the result**

A confirmation message appears when the import is complete.

## **Summary**

The PTS importer reads congregation data directly from the Public Talks database. It supports:

* Importing all congregations from the PTS database
* Retrieving memo labels for congregations and coordinators
* Saving memo fields automatically into Meeting Schedule Assistant settings

After processing, the importer displays a confirmation message when the operation is complete.

Back to [Congregation Importers](<msa-import-congregations>)

## Related Importers

* [From MSA](<msa-import-congregations-msa>)
* [From NWS Desktop](<msa-import-congregations-nws>)
