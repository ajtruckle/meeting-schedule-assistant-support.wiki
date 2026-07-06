# Column Headings

The Generic Importer recognises the following column headings when processing assignment history data. Each field supports specific values, and some include additional notes to help ensure your imported data is valid.

| **Column Heading** | **Possible Values** | **Additional Remarks** |
| --- | --- | --- |
| Week | Date in format dd/MM/yyyy. | This is the **Monday** for the Week. |
| MidweekMeeting | Y \| N | Present for compatibility with legacy formats; ignored during import. |
| WeekendMeeting | Y \| N | Present for compatibility with legacy formats; ignored during import. |
| NumClasses | &#48; \| 1 \| 2 \| 3 | The importer does not validate this field; values outside the expected range may be ignored. |
| Host | Name or empty |  |
| Cohost | Name or empty |  |
| ZoomAttendant | Name or empty |  |
| Chairman | Name or empty |  |
| AuxCounsellor1 | Name or empty |  |
| AuxCounsellor2 | Name or empty |  |
| PrayerOpen | Name or empty |  |
| Treasures\_Name | Name or empty |  |
| Treasures\_Theme |  |  |
| Treasures\_Method | T \| TV \| TVS | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. Only a subset of methods is valid for Treasures. |
| Gems\_Name | Name or empty |  |
| Teaching | Y \| N |  |
| Teaching\_Class1\_Name | Name or empty |  |
| Teaching\_Class2\_Name | Name or empty |  |
| Teaching\_Class3\_Name | Name or empty |  |
| BibleReading\_Study | &#48; to 20 | Represents the study number. |
| StudentItem1\_Study | &#48; to 20 | Represents the study number. |
| StudentItem2\_Study | &#48; to 20 | Represents the study number. |
| StudentItem3\_Study | &#48; to 20 | Represents the study number. |
| StudentItem4\_Study | &#48; to 20 | Represents the study number. |
| StudentItem1\_Description | IC\_Video \| RV\_Video IC \| RV \| BS \| T \| Other | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| StudentItem2\_Description | IC \| RV \| BS \| T \| Other | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| StudentItem3\_Description | IC \| RV \| BS \| T \| Other | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| StudentItem4\_Description | IC \| RV \| BS \| T \| Other | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| BibleReading\_Class1\_Name | Name or empty |  |
| BibleReading\_Class2\_Name | Name or empty |  |
| BibleReading\_Class3\_Name | Name or empty |  |
| StudentItem1\_Class1\_Name | Name or empty |  |
| StudentItem1\_Class1\_Assistant | Name or empty |  |
| StudentItem2\_Class1\_Name | Name or empty |  |
| StudentItem2\_Class1\_Assistant | Name or empty |  |
| StudentItem3\_Class1\_Name | Name or empty |  |
| StudentItem3\_Class1\_Assistant | Name or empty |  |
| StudentItem4\_Class1\_Name | Name or empty |  |
| StudentItem4\_Class1\_Assistant | Name or empty |  |
| StudentItem1\_Class2\_Name | Name or empty |  |
| StudentItem1\_Class2\_Assistant | Name or empty |  |
| StudentItem2\_Class2\_Name | Name or empty |  |
| StudentItem2\_Class2\_Assistant | Name or empty |  |
| StudentItem3\_Class2\_Name | Name or empty |  |
| StudentItem3\_Class2\_Assistant | Name or empty |  |
| StudentItem4\_Class2\_Name | Name or empty |  |
| StudentItem4\_Class2\_Assistant | Name or empty |  |
| StudentItem1\_Class3\_Name | Name or empty |  |
| StudentItem1\_Class3\_Assistant | Name or empty |  |
| StudentItem2\_Class3\_Name | Name or empty |  |
| StudentItem2\_Class3\_Assistant | Name or empty |  |
| StudentItem3\_Class3\_Name | Name or empty |  |
| StudentItem3\_Class3\_Assistant | Name or empty |  |
| StudentItem4\_Class3\_Name | Name or empty |  |
| StudentItem4\_Class3\_Assistant | Name or empty |  |
| Living1\_Name | Name or empty |  |
| Living1\_Theme |  |  |
| Living1\_Method | V \| T \| TVS \| TV \| TD \| TI \| TDI \|&nbsp; QA \|QAD \| QAI \| QADI \|&nbsp; D \| DD \| DI \| DDI \| DV \| DVS | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| Living2\_Name | Name or empty |  |
| Living2\_Theme |  |  |
| Living2\_Method | V \| T \| TVS \| TV \| TD \| TI \| TDI \|&nbsp; QA \|QAD \| QAI \| QADI \|&nbsp; D \| DD \| DI \| DDI \| DV \| DVS | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| Living3\_Name | Name or empty |  |
| Living3\_Theme |  |  |
| Living3\_Method | V \| T \| TVS \| TV \| TD \| TI \| TDI \|&nbsp; QA \|QAD \| QAI \| QADI \|&nbsp; D \| DD \| DI \| DDI \| DV \| DVS | Read the [Methods](<msa-import-gen-assign-hist-meth>) help topic for an explanation of the Method abbreviations. |
| CBS\_Conductor | Name or empty |  |
| CBS\_Reader | Name or empty |  |
| PrayerClose | Name or empty |  |
| Weekend\_Host | Name or empty |  |
| Weekend\_Cohost | Name or empty |  |
| Weekend\_ZoomAttendant | Name or empty |  |
| Weekend\_Chairman | Name or empty |  |
| Weekend\_PrayerOpen | Name or empty |  |
| Weekend\_PT\_Speaker | Name or empty |  |
| Weekend\_PT\_Theme |  |  |
| Weekend\_PT\_Number |  | Public Talk number (integer) |
| Weekend\_PT\_Hospitality | Name or empty |  |
| Weekend\_PT\_Interpreter | Name or empty |  |
| Weekend\_AT1\_Name | Name or empty |  |
| Weekend\_AT2\_Name | Name or empty |  |
| Weekend\_WT\_Conductor | Name or empty |  |
| Weekend\_WT\_Reader | Name or empty |  |
| Weekend\_WT\_BibleVersesReader | Name or empty |  |
| Weekend\_PrayerClose | Name or empty |  |
| Weekend\_Misc |  | Optional free‑form text. |


## Related Topics

* [Generic Importing](<msa-pub-db-import-generic>)

## Navigation

* Back to: [Assignment History](<msa-import-gen-assign-hist>)
* Next: [Method Abbreviations](<msa-import-gen-assign-hist-meth>)