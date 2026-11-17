# Filtering Options

Filtering in the **Public Talks** list is handled through three complementary tools: the **Category Filter**, the **Additional Filters** menu, and the **Advanced Filters** panel. Each targets a different aspect of the talk data, and all three can be used together to narrow the list to exactly what you need.

![Screenshot of the Additional Filters menu with Advanced mode enabled, showing the filter controls above the talk list.](<lib/DLG\_TalkDB\_Manage\_Talk\_Filter.png>)

*Figure 75. Additional Filters menu with the Advanced filter controls enabled.*

## How to Access

* From the menu: Database **→** Public Talks
* From the toolbar: Click the **Filter** button above the talk list.

## Category Filter

The **Category Filter** lets you quickly narrow the list by outline category.

* When **no category** is selected, all talks are displayed.
* When you select a category, **only talks assigned to that category** are shown.
* The filter is applied immediately and does **not** affect any congregation‑specific data (such as **Count**, **Notes**, and **Last Given**).

Use it to locate talks within a particular category, such as *Family/Youth* or *Religion/Worship*.

## Additional Filters

The **Additional Filters** menu (opened from the **Filter** button above the talk list) provides several toggle‑based filters for refining the talk list. A tick beside an item shows that it is on. These filters can be combined with one another and with the **Category Filter**.

| **Filter** | **Options** | **Description** |
| --- | --- | --- |
| **Has Media** | Has Media / No Media | Filters talks based on whether they include media (slides, images, etc.). These options are mutually exclusive. |
| **Excluded** | Excluded / Included | Filters talks based on whether they are marked as excluded in your congregation. These options are mutually exclusive. |
| **Booked** | Booked / Not Booked | Filters talks based on whether they have a future booking or scheduled assignment. These options are mutually exclusive. |
| **Never Given** | — | Shows only talks that have never been given in your congregation (no last-heard date and never invited). |
| **Unassigned** | — | Shows talks that have no speakers assigned. This may indicate your speaker list needs updating or highlight talks that could be assigned locally. |
| **Updated** | — | Shows only talks that have a **pending talk update**, that is, the talks marked with the pencil icon because you have added an update that has not yet been sent. See [Submitting Talk Updates](<msa-talkdb-manage-pt-update>). |


### About the Updated Filter

The **Updated** filter only covers updates that are still waiting to be sent. When you **Remove** an update, **Clear** all updates, or **Send** them successfully, the affected talks are no longer pending, so they disappear from the list straight away while the filter is on.

Use it to review what you are about to send, or to find a talk you queued an update for earlier.

### Icons in the Talk List

Each talk can show a small icon beside its theme:

| **Icon** | **Meaning** |
| --- | --- |
| Picture | The talk has multimedia (slides, images, etc.). |
| Circle with a red slash | The talk is excluded in your congregation. |
| Pencil with an amber dot | The talk has a pending talk update. |


If a talk matches more than one, the pending update icon takes priority, then excluded, then multimedia.

### How These Filters Combine

All enabled Additional Filters are applied simultaneously.\
For example, you can combine:

* Category: *Family/Youth*
* Has Media
* Not Booked
* Unassigned

The talk list updates automatically as filters are switched on or off.

## Advanced Filters

The Advanced option in the filter menu enables a more precise, data‑driven way to filter the talk list. When it is on, the filter controls above the list become available, allowing you to build a structured filter based on a **field**, an **operator**, and a **value**.

Advanced filtering works in five simple steps:

### &#49;. Enable Advanced Mode

Choose **Advanced...** from the filter menu.\
The advanced filter controls become enabled above the talk list.

### &#50;. Choose the Field

Use the **Field** combo to select which part of the talk record you want to filter on.\
The available fields are:

* Theme
* Notes
* Number
* Count
* Outline date
* Last given
* Next invited
* Exclude from

Each field has a specific data type (Text, Number, or Date).\
The correct operators and input control are selected automatically based on the field you choose.

### &#51;. Choose the Operator

The operator defines how the selected field is compared to the value you enter.\
The available operators depend on the **data type** of the selected field.

| **Field Type** | **Operator** | **Description** |
| --- | --- | --- |
| **Date / Number** | \= | Equals *(default)* |
|  | \!= | Not equal |
|  | \< | Less than |
|  | \<= | Less than or equal |
|  | \> | Greater than |
|  | \>= | Greater than or equal |
| **Text** | \= | Exact match |
|  | \!= | Does not exactly match |
|  | Contains | Field contains the specified text *(default)* |
|  | Does not contain | Field does not contain the specified text |
|  | Starts with | Field begins with the specified text |
|  | Ends with | Field ends with the specified text |


### &#52;. Enter the Value

The value control changes automatically based on the field type:

* **Date fields** show a date picker.
* **Number fields** show a numeric input with spinner.
* **Text fields** show a free‑text edit box.

### &#53;. Apply the Filter

After entering your value, click **Apply (✓)**. The talk list updates when you click **Apply**.

### How Advanced Filters Interact with Other Filters

Advanced Filters work alongside the other filtering options. You can combine:

* One Category Filter
* One or more Additional Filters
* One optional Advanced Filter

The talk list displays only talks that match all active filters.

For example, you could display only **Family/Youth** talks that are **Not Booked**, then apply an Advanced Filter to show only those whose theme contains **"family"**.

## Clearing the Filter

Click **Clear Filter** to switch off **all** of the Additional Filters (including **Updated**) and the Advanced filter, and return to the full talk list. The **Category Filter** is not changed by this button; to remove it, choose the blank entry at the top of the category list.

## Related Topics

* [Finding Entries](<msa-database-find>)
* [Submitting Talk Updates](<msa-talkdb-manage-pt-update>)

## Navigation

* Parent topic: [Public Talk Manager](<msa-talkdb-manage-public-talks>)
* Next topic: [Submitting Talk Updates](<msa-talkdb-manage-pt-update>)