# Getting Started

The Assignment History importer relies on a simple UTF‑8 text file containing your historical meeting assignments. This topic explains how to generate the empty template file and prepare it before adding your data.

## Creating the Empty File

Open the **Publishers Database** and press **CTRL + E**.\
This displays a **File** window where you can choose the location and name of your new Assignment History file.

When created:

* The file is saved using **UTF‑8** encoding, ensuring compatibility with all supported languages of *Meeting Schedule Assistant*.
* A header row containing all supported **Column Headings** is automatically inserted (comma‑separated).

Use this generated file as your starting point and populate it with your assignment history information.

> [!NOTE]
> *Meeting Schedule Assistant* retains a maximum of **2 years** of assignment history. Older entries are automatically purged once a month.


## Before You Begin

Before populating the file, ensure the following:

* All publishers referenced in the file already exist in the **Publishers Database**.
* You are familiar with the supported **Method Abbreviations** used in the Assignment History process.
* You understand the required **date format** and rules applied by the importer.
* You have reviewed the list of supported **Column Headings** so your data aligns with the importer’s expectations.

These steps help prevent warnings or exceptions during import.

## Next Steps

Once your file is populated:

1. Open the **Publishers Database**.
1. Select **Import → Assignment History** from the **Database** menu.
1. Choose your prepared CSV file.
1. Review any warnings or exceptions logged during the import.

## Navigation

* Back to: [Generic Importing](<msa-pub-db-import-generic>)
* Next: [Assignment History](<msa-import-gen-assign-hist>)