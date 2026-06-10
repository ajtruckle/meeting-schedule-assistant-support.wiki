# Import Menu

The **Import** menu provides tools for bringing congregation, publisher, and speaker information into Meeting Schedule Assistant from a variety of external sources. These options help you migrate data, coordinate with other congregations, and keep your records consistent across different applications.

Importing does not replace the normal use of the Congregations or Publishers databases. Instead, it provides a quick way to populate or update them using information you already have.

## What You Can Import

The Import menu is organised into three groups:

### Congregations

Used to import basic congregation information such as the congregation name, meeting details, and talk coordinator. Some importers can also populate memo fields.

* [From NWS Desktop](<msa-import-congregation-nws>)

### Publishers

Used to import publisher lists from supported applications. Depending on the source, this may include roles, notes, assignment eligibility, and other optional fields.

* [From Deckhand](<msa-import-publishers-deckhand>)
* [From KHS](<msa-import-publishers-khs>)
* [From NWS Desktop](<msa-publishers-db-import-nws>)

### Speakers

Used to import public speakers and the outlines they can give. Some importers also include notes or privilege information.

* [From NWS Desktop](<msa-import-speakers-nws>)

Each importer is designed for a specific application or file format. The required fields vary depending on the source, and each importer has its own dedicated help page with full details.

## Other Importers

Two additional publisher importers — CLM Explorer and Assignment History — are available only from within the Publishers Database window. Their help topics are titled [Importing Data from CLM Explorer](<msa-publishers-db-import-clm>)&nbsp; and [Generic Importing](<msa-pub-db-import-generic>) . These importers do not appear in the main Import menu.

## Why You Might Import Congregations

Importing congregations is useful when:

* You are setting up Meeting Schedule Assistant for the first time
* You are migrating from another scheduling application
* You receive congregation lists from neighbouring congregations
* You want to keep your congregation and speaker databases aligned
* You need to add multiple congregations quickly without entering them manually

Some importers can automatically create congregations if they do not already exist. This is especially helpful when importing speakers, as speakers must belong to a congregation.

## Reset vs Merge (Publishers Only)

Some publisher importers will ask how you want to handle your existing publisher database before importing.

![Confirmation dialog titled ‘Import Publishers from NWS Desktop’ showing options to reset or merge the Publishers Database, with a reminder that Assignment History databases will also be reset.](<lib/IMG\_Reset\_Publisher\_Database\_Confirmation.png>)

Figure 1: Reset or merge the Publishers Database before importing.

| **Option** | **What It Does** | **When to Use It** |
| --- | --- | --- |
| **Yes — Reset Database** | Removes all publishers, memo fields, group assignments, and assignment eligibility settings before importing. *(Assignment history databases are not modified.)* | Use when you want a completely fresh publisher list from the import file. |
| **No — Merge** | Keeps existing publishers and adds new ones. Existing publishers may be skipped or updated depending on the importer. | Use when you want to add or update publishers without losing your current list. |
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

Not all steps apply to every importer; each importer’s help page explains its specific workflow.

## Detailed Importer Pages

Each importer has its own help topic that explains the required CSV format and how the importer processes your data.

You can find these topics in the Help system under **Import Menu**. Some importers also include a Help button in their own windows.
