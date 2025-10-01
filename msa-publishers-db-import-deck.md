# Importing Data from Deckhand

# Import from Deckhand

The **Import from Deckhand** tool allows you to import publishers from a Deckhand database (CSV format) into your current database.

![Image](<lib/DLG\_Import\_From\_Deckhand.png>)

## How to Use

1. **Select the Deckhand CSV file**

   * Click the folder icon to browse and select your Publishers Database (CSV) file.
   * The file must be UTF-8 encoded and include column headers.

1. **Configure Student Assignment Defaults**

   * Choose which assignments are available by default for **Brothers** and **Sisters**:

     * **Brothers**: Bible Reading, Discussion, Talk, Assistant
     * **Sisters**: Discussion, Assistant

1. **Other Settings**

   * **Import as Notes**: Select a single CSV field (e.g., *Mobile*) to store as the publisher’s notes.

1. **Start the Import**

   * Click **OK** to begin the import.
   * A log dialog will show any errors or warnings (e.g., duplicate publishers).
   * After a successful import, the database is automatically saved.

⚠️ **Important:** Always back up your database before importing, as this operation cannot be undone.

## Field Mappings

### Standing

| **CSV Value** | **Result in Application** | **Notes** |
| --- | --- | --- |
| UP | Unbaptized Publisher | Overrides all other values. |
| E | Elder | Sets **Appointed = Elder**. |
| MS | Ministerial Servant | Sets **Appointed = MS**. |
| *(other values)* | **Not supported** | Ignored. |


### Publisher Type

| **CSV Value** | **Result in Application** | **Notes** |
| --- | --- | --- |
| P | Publisher | Only set if Standing ≠ UP. |
| RP | Regular Pioneer | Only set if Standing ≠ UP. |
| *(other values: IN, CA, SP, BS, M, CS, RPI, A, G)* | **Not supported** | Ignored. |


### Gender

| **CSV Value (Title)** | **Result in Application** |
| --- | --- |
| Sister | Female |
| *(any other)* | Male |


***

### Notes

* Only **one column** can be imported as Notes (selected in the dialog).
* Complex or multi-field notes are not supported.

## Limitations / Unsupported Features

* **Partial imports** are not supported — the whole CSV is processed.
* **Duplicate publishers** are skipped (existing records are not updated).
* **Groups**: New groups are created if missing; name clashes are not resolved.
* **Assignments**: Only the defaults shown in the dialog are imported.
* **Other Deckhand fields** are ignored (no advanced mappings).
* **Invalid or unexpected values** may be silently skipped.

✅ After import, you can manually update publisher details or adjust assignments if needed.

## Supported vs Not Supported

| **Feature** | **Supported?** | **Notes** |
| --- | --- | --- |
| **CSV Encoding** | ✅ Yes | Must be UTF-8 with column headers. |
| **Groups** | ✅ Yes | New groups are created automatically. Existing ones reused. |
| **Duplicate Publishers** | 🚫 No | Existing records are not updated — duplicates are skipped. |
| **Standing** | ✅ Partial | Only UP, E, MS are supported. Others ignored. |
| **Publisher Type** | ✅ Partial | Only P and RP are supported. Others ignored. |
| **Gender Detection** | ✅ Yes | Based on Title = Sister → Female, otherwise Male. |
| **Assignments** | ✅ Yes | Limited to defaults shown in the dialog (Bible Reading, Talk, Discussion, Assistant). |
| **Notes Import** | ✅ Partial | Only one column can be mapped to Notes. |
| **Partial Import** | 🚫 No | Entire CSV is processed. |
| **Advanced Deckhand Fields** | 🚫 No | Not imported. |
| **Error Logging** | ✅ Yes | Shown in the log dialog after import. |


