# Additional Filters

## Additional Filters

The **Additional Filters** menu (opened from the filter button above the talk list) provides quick, toggle‑based ways to refine the list. These filters can be combined with each other and with the Category Filter.

![Image](<lib/DLG\_TalkDB\_Manage\_Talk\_Filter.png>)

### Has Media / No Media

* **Has Media** — Shows only talks that include media (slides, images, etc.).
* **No Media** — Shows only talks that do not include media.\
These options are mutually exclusive.

### Excluded / Included

* **Excluded** — Shows only talks that you have marked as excluded in your congregation.
* **Included** — Shows only talks that are not excluded.\
These options are mutually exclusive.

### Booked / Not Booked

* **Booked** — Shows talks that have a future booking or scheduled assignment.
* **Not Booked** — Shows talks that currently have no upcoming assignments.\
These options are mutually exclusive.

### Never Given

Shows only talks that have never been given in your congregation.\
A talk is considered “never given” when it has no last‑heard date and has never been invited.

### Unassigned

Shows talks that have no speakers assigned to give them.\
This may indicate that your congregation’s speaker list needs updating, or highlight talks that could be assigned to local brothers in the future.

### How These Filters Combine

All Additional Filters are applied simultaneously.\
For example, you can combine:

* Category: *Christian Living*
* Has Media
* Not Booked
* Unassigned

The talk list updates instantly as you toggle each filter.

***

## Advanced Filters

The **Advanced** option in the filter menu enables a more precise, data‑driven way to filter the talk list. When enabled, an extra filter panel appears above the list.

Advanced filtering works in four steps:

### &#49;. Enable Advanced Mode

Select **Advanced** from the filter menu.\
This reveals the advanced filter controls.

### &#50;. Choose the Filter Type

You can filter on one of three data types:

* **Date** — e.g., last given date, last invited date
* **Number** — e.g., talk number
* **Text** — e.g., talk title, or notes

The available fields depend on the type you select.

### &#51;. Choose the Operator

The available operators depend on the selected **Filter Type**. The software uses the following operator sets:

#### Date and Number Operators

These two types share the same operator list:

* **\=** — Equal
* **\!=** — Not equal
* **\<** — Less than
* **\<=** — Less than or equal
* **\>** — Greater than
* **\>=** — Greater than or equal

The default operator for Date and Number filters is **=**.

#### Text Operators

Text fields support a wider range of matching options:

* **\=** — Exact match
* **\!=** — Does not exactly match
* **LIKE** — SQL‑style pattern match (use % as a wildcard)
* **NOT LIKE** — SQL‑style negative pattern match
* **CONTAINS** — Field contains the specified text
* **NOT CONTAINS** — Field does *not* contain the specified text
* **STARTS WITH** — Field begins with the specified text
* **ENDS WITH** — Field ends with the specified text

The default operator for Text filters is **CONTAINS**.

### &#52;. Enter the Value

Specify the value to filter against.

* Date fields use a date picker.
* Number fields accept numeric input.
* Text fields accept free‑text input.

For “Between” operators, two values are required.

### How Advanced Filters Interact with Other Filters

Advanced Filters run **in addition to**:

* Category Filter
* Additional Filters
* Search box (if used)

This allows very fine‑grained combinations, such as:

* Category: *Christian Living*
* Additional Filter: *Not Booked*
* Advanced Filter: *Last Given Date* → *Before* → *1 Jan 2020*
* Advanced Filter: *Title* → *Contains* → “family”

***

## Double‑click Behaviour

Double‑clicking a talk in the list will:

* Add a new update for that talk, **or**
* Edit the existing update for that talk\
depending on whether an update already exists.\
This is equivalent to choosing **Add Update for This Talk…** or **Edit Update for This Talk…** from the Talk Updates menu button.
