
#### <u>Scope</u>

* **Everywhere** [`$everywhere`]: all events in all items in the project
* **Selected Items** [`$selected`]: all events in any selected items in the project
* **Active MIDI Editor** [`$midieditor`]: the events in the MIDI take in the active MIDI Editor

The Active MIDI Editor scope has some additional modifiers (pre-processors):

 * **Selected Events** [`$selectedonly`]: only already selected events will serve as the event pool from which a selection is made.
 * **Active Note Row** [`$activenoterow`]: only note events in the MIDI Editor's active note row will serve as the event pool from which a selection is made.

When exporting presets as a script, there is an option to disable these modifiers when running the script from the Arrange View (where neither selection nor the active note row are visible).
