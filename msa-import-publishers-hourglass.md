# From Hourglass

This importer allows you to bring publisher information exported from **Hourglass** into **Meeting Schedule Assistant**. It is available from the [Import menu](<msa-import-menu>) and also from the Publishers Database window.

Use this importer when you have an Hourglass JSON export containing congregation groups and publisher details. Only **new publishers** are added; existing publishers are skipped.

## What the Importer Does

The Hourglass Publisher importer reads a JSON file exported from Hourglass and imports:

* Congregation groups
* Publisher names
* Their gender
* Their appointment (Elder, Ministerial Servant)
* Their serving status (Unbaptized Publisher, Publisher, or Regular Pioneer)
* Their congregation group assignment
* Group Overseer and Assistant roles (based on Hourglass group data)
* Optional internal notes for continuous auxiliary pioneers

**Only new publishers are added.**\
If a publisher already exists, they are skipped.

It does not modify existing speakers, congregations, assignment history, or meeting schedules.

## Required Format

The JSON file must contain the following sections:

* **fsGroups** — congregation groups, including overseer and assistant IDs
* **publishers** — publisher records with names, gender, appointment, serving status, and group assignment

These sections must appear exactly as exported by Hourglass.

Hourglass exports publishers and groups as a single JSON file using its built‑in Data Export feature. You must export the “Publishers + Groups” dataset to ensure all required information is included.

## Opening the Importer

### From the Import Menu

**Import → Publishers → From Hourglass**

![Image](<lib/IMG\_Import\_Publishers\_Hourglass.png>)

*Figure 1: Selecting the Hourglass Publisher importer from the Import menu.*

## Import Steps

### **&#49;. Select the Hourglass JSON file**

Choose the JSON file exported from Hourglass.

### **&#50;. Complete the import**

A summary is displayed showing how many groups / publishers were added or skipped.

## Field Mapping

| **Field** | **How it’s used in Meeting Schedule Assistant** |
| --- | --- |
| **id** | Used internally to match overseer and assistant roles. |
| **first\_name + last\_name** | Combined to create the publisher’s full name. |
| **sex** | Determines the publisher’s gender. |
| **privileges** | Indicates the publisher’s appointment (Elder,&nbsp; Ministerial Servant) |
| **status** | Indicates the publisher’s serving status (Unbaptized Publisher, Publisher, Regular Pioneer). |
| **group\_id** | Assigns the publisher to a congregation group. |
| **overseer\_id** *(from fsGroups)* | Marks the publisher as the Group Overseer when their ID matches. |
| **assistant\_id** *(from fsGroups)* | Marks the publisher as the Group Assistant when their ID matches. |


## Summary

The Hourglass Publisher importer provides a simple way to bring publisher and group information into Meeting Schedule Assistant. It supports:

* Importing congregation groups
* Publisher names
* Their gender
* Their appointment (Elder, Ministerial Servant)
* Their serving status (Unbaptized Publisher, Publisher, Regular Pioneer)
* Their congregation group assignment
* Group Overseer and Assistant roles

**Only new publishers are added.**\
Existing publishers are skipped.

After processing the file, a summary report shows how many publishers were added or skipped.

Back to [Publisher Importers](<msa-import-publishers>)

## Related Importers

* [From Deckhand](<msa-import-publishers-deckhand>)
* [From KHS](<msa-import-publishers-khs>)
* [From NWS Desktop](<msa-import-publishers-nws>)
* [From PTS](<msa-import-publishers-pts>)
