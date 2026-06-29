# Special Events

## How to Access

* **Database → Special Events**
* **Toolbar → Special Events**

![Special Events Window Image Map](<lib/MAP\_Events.png>)

*Figure 1. Special Events Manager window*

The **Special Events** window lets you manage all special meetings that occur during the year. Any events you add here are automatically included in new schedules. When creating schedules, the program checks which events fall within the selected range and inserts them for you.

All special events are saved to your computer and included in any **backup** or **restore** operations.

💡 **Note:** Past events are automatically excluded to keep the file size small.\
Changes are only saved permanently when you press **OK** or **Close**.

## Add Event

Press **Add Event** to open the **Special Event** window.\
After entering the details, press **OK** to save or **Cancel** to discard.\
If you try to add an event on the same day as another, a warning appears.

The Add Event window contains the same fields shown on the right side of the Event Manager.

## Copy Event

Press **Copy Event** to duplicate the selected event on another date.\
A window appears for you to choose the new date.

![Copy Event Window](<lib/DLG\_Events\_CopyEvent\_Date.jpg>)

*Figure 2. Copy Event date selection window*

All event details are copied to the new entry.\
This button is disabled if there are unsaved changes.

## Delete Event

Press **Delete Event** to remove the selected event permanently.\
You’ll be asked to confirm before deletion.

💡 **Tip:** You can also press the **Delete** key to remove the selected event.

## Event Details

Select the **date** for the special event (disabled when editing an existing event).

![Image](<lib/DLG\_Events\_Details.png>)

*Figure 3. Event details window*

Enter a **description** for the event or choose one from the dropdown list.\
See below for details about specifying the **location**.

## Location

Specify the **location** using the dropdown list or by typing an address.

![Location](<lib/DLG\_Events\_Location1.png>)

*Figure 4. Location field with dynamic dropdown list*

💡 **Note:** The location list is dynamic.\
You can press **Delete** to remove entries or type new ones to add them.\
Changes become permanent only after closing the window with **OK** or **Close**.

Including a location is especially useful when exporting events to **Google Calendar**, where the map button displays the event location.

![Google location](<lib/DLG\_Events\_Location2.png>)

*Figure 5. Example of location displayed in Google Calendar*

![Image](<lib/DLG\_Events\_Location3.png>)

Figure 6. Example of map view for an Assembly Hall location

You can also set a default meeting location in **Google Settings**.

## Foreign‑Language Group

Assign the event to a specific **foreign‑language group** if applicable. This affects which events appear in the **Meeting Editor**.

* Events with group set to **None** appear in standard mode.
* Events with a group selected appear only when using foreign‑language mode.

## Duration and Reminders

Specify the **start** and **end** times for your event.

![Duration and Reminder](<lib/DLG\_Events\_DurationReminder.png>)

*Figure 7. Duration and reminder settings*

These options are disabled for all‑day events. They affect how events appear in **Google Calendar** and allow you to override default reminder settings.

## Include As

Schedules can include events in different ways depending on the type of schedule being prepared.

![Event type](<lib/DLG\_Events\_EventType.png>)

Figure 8. Include As options

### Sound Rota Schedules

* **Include as a meeting** — treated as a normal row.
* **Include as a special event** — merges all cells for that row and displays event details.

### Christian Life and Ministry Schedules

* **Include as a meeting** — added as a regular meeting with event details in notes.
* **Include as Circuit Overseer meeting** — adjusts assignments automatically.
* **Include as Memorial** — shows only event details and location.
* **Include as a special event** — displays only event details and location.
* **Include as Circuit Assembly by videoconferencing** — enables the Videoconferencing button for extra details.
* **Include as Regional Convention by videoconferencing** — same as above.
* **Include as Bethel Speaker Service Talk** — enables the Bethel Speaker Service Talk button.
* **Exclude from schedule** — suppresses the event from midweek schedules.

> &nbsp;

> **More Information:**

> * [Assignments Editor](<srr-editor-context-menu#SPECIAL\_EVENTS>)
> * [Meeting Editor](<mwb-editor-section1#SPECIAL\_EVENTS>)

***

## Videoconferencing

Since March 2020, videoconferencing has been used for meetings and special events.\
This feature was introduced in version 20.2.9 to handle these events differently in the **Meeting Editor**.

Hover over the **Videoconferencing** button to view details in a tooltip.

![Videoconference tooltip](<lib/DLG\_Events\_VideoConf\_Tooltip.jpg>)

*Figure 9. Tooltip showing videoconference details*

## Apply or Cancel Changes

When you select an event, its details appear for editing.\
The **date** field is always disabled — to change it, delete and re‑add the event or use **Copy Event**.

> 💡 **Tip:** Use **Copy Event** to duplicate an event to the correct date, then delete the original.

If you modify the description or location, the **Apply Changes** and **Cancel Changes** buttons become active.\
You must apply or cancel changes before adding or deleting other events.

## OK / Close

Press **OK** or **Close** to save all event information to your computer.

## Cancel

Press **Cancel** to exit without saving.\
If the button label changes to **Close**, it means changes have already been applied and can no longer be undone.

## Navigation

* Back to: [Database Menu](<msa-database-menu>)
* Previous: [Reminders](<msa-options-reminders>)
* Next: [Options](<msa-database-options>)
