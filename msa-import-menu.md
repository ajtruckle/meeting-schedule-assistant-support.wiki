# Import Menu

The **Import Menu** provides tools for bringing congregation, publisher, and speaker information into Meeting Schedule Assistant from supported external sources.

Importing provides a way to populate or update databases using existing information from other applications.

![Screenshot of the Import menu in Meeting Schedule Assistant. The menu lists four items with icons: Congregations, Publishers, Speakers, and About importing data…. The first three items have right‑pointing arrows indicating submenus, and the last item includes a blue question‑mark icon representing help or information.](<lib/MAP\_MNU\_Import.png>)

*Figure 104. The Import menu.*

### Congregation Importers

Imports congregation information such as congregation details, meeting information, and other supported fields.

**Available importers:**

* [From MSA](<msa-import-congregations-msa>)
* [From NWS Desktop](<msa-import-congregations-nws>)
* [From PTS](<msa-import-congregations-pts>)

See the full overview: [Congregation Importers](<msa-import-congregations>)&nbsp;

### Publisher Importers

Imports publisher information from supported applications. Depending on the source, this may include roles, notes, assignment eligibility, and other optional fields.

#### Available importers:

* [From Deckhand](<msa-import-publishers-deckhand>)
* [From Hourglass](<msa-import-publishers-hourglass>)
* [From KHS](<msa-import-publishers-khs>)
* [From NWS Desktop](<msa-import-publishers-nws>)
* [From PTS](<msa-import-publishers-pts>)

See the full overview: [Publisher Importers](<msa-import-publishers>)

### Speaker Importers

Imports public speakers and related information from supported applications.

#### Available importers:

* [From Deckhand](<msa-import-speakers-deckhand>)
* [From Hourglass](<msa-import-speakers-hourglass>)
* [From NWS Desktop](<msa-import-speakers-nws>)

See the full overview: [Speaker Importers](<msa-import-speakers>)&nbsp;

## Import Notes

Each importer is designed for a specific application or file format. Required fields vary depending on the source, and each importer has its own dedicated help topic.

### Handling Existing Publisher Data

Some publisher importers will ask how you want to handle your existing publisher database before importing.

![Confirmation dialog titled ‘Import Publishers from NWS Desktop’ showing options to reset or merge the Publishers Database, with a reminder that Assignment History databases will also be reset.](<lib/IMG\_Reset\_Publisher\_Database\_Confirmation.png>)

*Figure 105. Reset or merge the Publishers Database before importing.*

| **Option** | **What It Does** | **When to Use It** |
| --- | --- | --- |
| **Yes — Reset Database** | Removes all publishers, memo fields, group assignments, assignment eligibility settings, and resets assignment history databases before importing. | Use when you want a completely fresh publisher list from the import file. |
| **No — Merge** | Preserves existing publishers and assignment history while adding or updating records from the import file. | Use when you want to add or update publishers without losing your current list. |
| **Cancel** | Stops the import with no changes. | Use if you selected the wrong file or want to review your data first. |


This prompt appears only for importers that modify the **Publishers Database**.

## How the Import Process Works

Although each importer has its own details, the general workflow is the same:

1. Choose the import source
1. Select the CSV or export file
1. Map any optional memo fields (if supported)
1. Review the summary
1. Complete the import

After the import finishes, a summary is displayed showing how many items were added, updated, or skipped.

## Related Topics

* [Congregation Importers](<msa-import-congregations>)
* [Publisher Importers](<msa-import-publishers>)
* [Speaker Importers](<msa-import-speakers>)
* [Importing Data from CLM Explorer](<msa-publishers-db-import-clm>)
* [Generic Importing](<msa-pub-db-import-generic>)

## Navigation

* Parent topic: [Menu Bar](<msa-menu-bar>)
* Previous topic: [Database Menu](<msa-database-menu>)
* Next topic: [Options Menu](<msa-options-menu>)