# Column Headings

The **Generic Importer** recognises the following column headings when processing assignment history data.

* Fields are grouped by functional area (meeting, teaching, student items, and weekend programme).
* Where patterns repeat, numeric suffixes are used (e.g. StudentItem1–4, Class1–3).

## Core Fields

| **Column Heading** | **Possible Values** | **Notes** |
| --- | --- | --- |
| Week | dd/MM/yyyy | **Monday** of the week |
| MidweekMeeting | Y \| N | Legacy field (ignored) |
| WeekendMeeting | Y \| N | Legacy field (ignored) |
| NumClasses | &#48; \| 1 \| 2 \| 3 | May be ignored if out of range |


## Midweek Meeting Roles

| **Column** | **Values** |
| --- | --- |
| Host | Name or empty |
| Cohost | Name or empty |
| ZoomAttendant | Name or empty |
| Chairman | Name or empty |
| AuxCounsellor1 | Name or empty |
| AuxCounsellor2 | Name or empty |
| PrayerOpen | Name or empty |
| PrayerClose | Name or empty |


## Teaching / Programme Items

| **Column** | **Values** | **Notes** |
| --- | --- | --- |
| Treasures\_Name | Name or empty |  |
| Treasures\_Theme |  |  |
| Treasures\_Method | T \| TV \| TVS | See Methods topic |
| Gems\_Name | Name or empty |  |
| Teaching | Y \| N |  |


## Student Items (Pattern-Based Fields)

Student item fields follow a repeating structure:

* StudentItem{1–4}\_Study (0–20)
* StudentItem{1–4}\_Description
* StudentItem{1–4}\_Class{1–3}\_Name
* StudentItem{1–4}\_Class{1–3}\_Assistant

Descriptions use method codes (IC, RV, BS, T, etc.).\
Study values represent a study number (0–20).

## Living Parts

| **Column** | **Values** | **Notes** |
| --- | --- | --- |
| LivingX\_Name | Name or empty | X = 1–3 |
| LivingX\_Theme |  |  |
| LivingX\_Method | V \| T \| TVS \| TV \| TD \| TI \| TDI \| QA \| QAD \| QAI \| QADI \| D \| DD \| DI \| DDI \| DV \| DVS | See Methods topic |


## Weekend Meeting

| **Column** | **Values** | **Notes** |
| --- | --- | --- |
| Weekend\_Host | Name or empty |  |
| Weekend\_Cohost | Name or empty |  |
| Weekend\_ZoomAttendant | Name or empty |  |
| Weekend\_Chairman | Name or empty |  |
| Weekend\_PrayerOpen | Name or empty |  |
| Weekend\_PT\_Speaker | Name or empty |  |
| Weekend\_PT\_Theme |  |  |
| Weekend\_PT\_Number | Integer | Public Talk number |
| Weekend\_PT\_Hospitality | Name or empty |  |
| Weekend\_PT\_Interpreter | Name or empty |  |
| Weekend\_AT1\_Name | Name or empty |  |
| Weekend\_AT2\_Name | Name or empty |  |
| Weekend\_WT\_Conductor | Name or empty |  |
| Weekend\_WT\_Reader | Name or empty |  |
| Weekend\_WT\_BibleVersesReader | Name or empty |  |
| Weekend\_PrayerClose | Name or empty |  |
| Weekend\_Misc | Free text | Optional |


## Related Topics

* [Generic Importing](<msa-pub-db-import-generic>)

## Navigation

* Parent topic: [Assignment History](<msa-import-gen-assign-hist>)
* Next topic: [Method Abbreviations](<msa-import-gen-assign-hist-meth>)