## MIDI Transformer

### Detailed Documentation

---

### Parameter Types

* **position**

  A time value representing a position. Time values may be in one of the following formats:

  * **measures.beats.fraction(.subfrac)**: like `1.3.50` or `1.3.50.5`. The former means measure 1, beat 3, 50% of the way through. This is REAPER's default, parts-per-quarter-note (PPQ)-agnostic way of telling time. Because REAPER supports MIDI items with different PPQs, this is a unified means of referring to time for the kind of stuff that the Transformer is doing. If you really want to directly specify absolute ticks, though, see the next entry, below.

    The subfrac term is not supported by REAPER's time entry code, but it's an additional x10 resolution if you need it. So where `1.3.10` would indicate 10% of a beat after beat 3 in measure 1, `1.3.01.1` would indicate 1.1% of a beat. If you need it, you have it.

  * **measures.beats.ticks**`t` : like `1.3.480t` or `4.2.240t`. See the `t` at the end, right next to the number without a space in between? That's the only thing which makes this different from the version above, so don't forget it. Here's the rub: REAPER, god bless its little heart, supports multiple PPQs in a single project. So 1 tick might not mean what you think it means if you have items at PPQ=960 as well as items at PPQ=96000. Most of the time, if you do all of your recording inside of REAPER, and aren't importing MIDI files from questionable sources, you'll have a PPQ of 960 (REAPER's default, Cubase's default, Logic's default, Live's default, you get the idea...), and ticks will be a safe time mode to use. But sometimes it won't be (Digital Performer's default PPQ is 480, for instance), so use it responsibly.

  * **minutes:seconds.fraction**: like `0:30.500`. This is a normal REAPER-supported clock-time format. The fraction term is already in 1000ths of a second (so, milliseconds) and doesn't require additional resolution.

  * **hours:minutes:seconds:frames**: like `1:23:45:06`. This is also a normal REAPER-supported time format.


* **length**

  A time value representing a length. Time values may be in any of the formats given above for 'position'

* **channel**

  A 4-bit value between 0 - 15, representing a MIDI channel. In menus, channels are given as 1-16.

* **MIDI value**

  A 7-bit value between 0 - 127, representing a MIDI data byte. Pitch bend is an exception, and is represented as a signed 14-bit value from -8192 - 8191. When both 7- and 14-bit events are in the selection, MIDI values are given as a *percentage* (0.0 -100.0), so that all events can be uniformly transformed.

* **velocity**

  A 7-bit value between 1 - 127 (0 is used to indicate a note-off, and is not allowed by MIDI Transformer -- you cannot convert a note-on to a note-off).

* **release velocity**

  A 7-bit value between 0 - 127, representing the note-off velocity. Often unimplemented by MIDI devices.


* **menu enum**

  A symbolic value representing a menu entry.

* **percent**

  A floating-point value between 0 and 100 (e.g. `33.3`)

* **metric grid**

  A symbolic expression combining a number of musical time parameters into a single string. Generally, these options can be chosen from a menu. For the purposes of the macro language, it comprises 5 sections, separated by the `|` character (pipe).

  * The grid division, one of:
    * `$1/64` (64th note)
    * `$1/32` (32nd note)
    * `$1/16` (...)
    * `$1/8`
    * `$1/4`
    * `$1/2`
    * `$1/1` (1 measure)
    * `$2/1` (2 measures)
    * `$4/1` (4 measures)
  * Dotted or Triplet flags, one of:
    * `-` (no flags)
    * `d` (dotted)
    * `t` (triplet)
  * Wants Bar Restart flag, one of:
    * `-` (no bar restart)
    * `b` (bar restart)
  * Slop Before (percent of grid division), e.g. `20.5`
  * Slop After (percent of grid division), e.g. `10.8`

  A complete metric grid expression might look like `$1/16|t|-|5.00|10.00`, meaning triplet 16th notes, no bar restart, pre-slop 5%, post-slop 10%.

* **musical time**

  A symbolic expression combining a number of musical time parameters into a single string. Generally, these options can be chosen from a menu. For the purposes of the macro language, it comprises 5 sections, separated by the `|` character (pipe). Musical time notation is identical to the **metric grid** notation, above, but the *Wants Bar Restart* parameter is ignored (and should be given as `-`); all other parameters are used.

* **binary bitfield**

  A string of 0s and 1s, e.g. `00110`, representing steps along a grid or a group of events, where a 0 means unselected, or a rest, or a nothing, and a 1 means selected, or an event.

* **every N configuration**: TODO

* **new event configuration**: TODO


---

### Selection Scope:

#### <u>Scope</u>

* **Everywhere** [`$everywhere`]: all events in all items in the project
* **Selected Items** [`$selected`]: all events in any selected items in the project
* **Active MIDI Editor** [`$midieditor`]: the events in the MIDI take in the active MIDI Editor

The Active MIDI Editor scope has some additional modifiers (pre-processors):

 * **Selected Events** [`$selectedonly`]: only already selected events will serve as the event pool from which a selection is made.
 * **Active Note Row** [`$activenoterow`]: only note events in the MIDI Editor's active note row will serve as the event pool from which a selection is made.

When exporting presets as a script, there is an option to disable these modifiers when running the script from the Arrange View (where neither selection nor the active note row are visible).

---

### Selection Criteria:

#### <u>Targets</u>

* **Position** [`$position`]

  ##### <u>**Conditions**</u>

  * **Equal** [`==`]

    	Parameter 1: value to compare (position)

  * **Equal (Slop)** [`:eqslop`]

    	Parameter 1: value to compare (position)
    	Parameter 2: +- slop (length)

    Selects events which fall at a specific time, with a +- slop factor for events close to, but not exactly at the specified point. A slop length of `0.0.00` is equivalent to the **Equal** condition.

  * **Greater Than** [`>`]

    	Parameter 1: value to compare (position)

  * **Greater Than or Equal** [`>=`]

    	Parameter 1: value to compare (position)

  * **Less Than** [`<`]

    	Parameter 1: value to compare (position)

  * **Less Than or Equal** [`<=`]

    	Parameter 1: value to compare (position)

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (position)
    	Parameter 2: end of range (position)

    Selects events which fall between two absolute positions in time. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    	Parameter 1: start of range (position)
    	Parameter 2: end of range (exclusive) (position)

    Selects events which fall between two absolute positions in time. The end of the range *is not* included in the selection.

  * **On Grid** [`:ongrid`]

    	no parameters

    Selects events which fall exactly on the current grid division of the MIDI Editor.

  * **Inside Bar Range %** [`:inbarrange`]

    	Parameter 1: start of range (percent)
    	Parameter 2: end of range (percent)

    This condition selects events in every measure which fall within the range provided by the parameters, `0%` indicates the beginning of the measure and `100%` the end, so to select events in the first half of every measure, a range from `0%` to `49.9%` would be appropriate.

  * **On Metric Grid** [`:onmetricgrid`]

    	Parameter 1: grid spec (metric grid)
    	Parameter 2: pattern (binary bitfield)

    Metric grid is a complex condition which allows events to be selected based on a grid-based pattern. For instance, given a 16th note grid and a pattern of `01001`, the first 16th note will be unselected, the second selected, the third and fourth unselected, and the fifth selected. The pattern then repeats. If the optional 'Restart Pattern at Next Bar` option is enabled in of the metric grid menu, the repeating pattern restarts at the beginning of each measure. An optional slop factor is also permitted to select events which don't fall directly on the grid (independently configurable for events before and events after the grid).

  * **Cursor Position** [`:cursorpos`]

    	Parameter 1: cursor-relative (menu enum):

    * Before Cursor [`$before`]
    * After Cursor [`$after`]
    * At Cursor [`$at`]
    * Before or At Cursor [`$before_at`]
    * After or At Cursor [`$after_at`]
    * Under Cursor [`$under`] (selected notes which intersect the cursor)

  * **Inside Time Selection** [`:intimesel`]

    	no parameters

    Selects events from the beginning to the end (exclusive) of REAPER's current Time Selection.

  * **Inside Razor Area** [`:inrazor`]

    ```
    no parameters
    ```

    Select events from the beginning to the end (exclusive) of any Razor Edit area on the track/lane of the MIDI take.

* **Length** [`$length`] *N.B.: NOTES ONLY*

  * **Equal** [`==`]

    ```
    Parameter 1: value to compare (length)
    ```

  * **Equal (Slop)** [`:eqslop`]

    	Parameter 1: value to compare (length)
    	Parameter 2: +- slop (length)

    Selects notes which have a specific length, with a +- slop factor for events of approximately the same length. A slop size of `0.0.00` is equivalent to the **Equal** condition.

  * **Equal (Musical)** [`:eqmusical`]

    ```
    Parameter 1: value to match (musical time)
    ```

  * **Greater Than** [`>`]

    ```
    Parameter 1: value to compare (length)
    ```

  * **Greater Than or Equal** [`>=`]

    ```
    Parameter 1: value to compare (length)
    ```

  * **Less Than** [`<`]

    ```
    Parameter 1: value to compare (length)
    ```

  * **Less Than or Equal** [`<=`]

    ```
    Parameter 1: value to compare (length)
    ```

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (length)
    	Parameter 2: end of range (length)

    Selects notes with a length between two absolute values. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    	Parameter 1: start of range (length)
    	Parameter 2: end of range (exclusive) (length)

    Selects notes which fall between two absolute positions in time. The end of the range *is not* included in the selection.

* **Channel** [`$channel`]

  Corresponds to the low 4 bits of the status byte of the MIDI message, identifying the channel.

  * **Equal** [`==`]

    ```
    Parameter 1: value to compare (channel)
    ```

  * **Equal (Slop)** [`:eqslop`]

    ```
    Parameter 1: value to compare (channel)
    Parameter 2: slop (channel)
    ```

  * **Greater Than** [`>`]

    ```
    Parameter 1: value to compare (channel)
    ```

  * **Greater Than or Equal** [`>=`]

    ```
    Parameter 1: value to compare (channel)
    ```

  * **Less Than** [`<`]

    ```
    Parameter 1: value to compare (channel)
    ```

  * **Less Than or Equal** [`<=`]

    ```
    Parameter 1: value to compare (channel)
    ```

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (channel)
    	Parameter 2: end of range (channel)

    Selects events on a channel within the given range. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    ```
    Parameter 1: start of range (channel)
    Parameter 2: end of range (exclusive) (channel)
    ```

    Selects events within the given channel range. The end of the range *is not* included in the selection.

* **Type** [`$type`]

  Corresponds to the high 4 bits of the status byte of the MIDI message, identifying the type of the message.

  * **Equal** [`==`]

    Select events matching the given type:

    ```
    Parameter 1: event type (menu enum), one of:
    ```

    * Note (`0x90`) [`$note`]

      (MIDiots: note that you cannot directly select note-off events (`0x80`), but you can modify position and velocity of the note-off by adjusting the length and release velocity via the note-on event)

    * Poly Pressure (`0xA0`) [`$polyat`]

    * Controller (`0xB0`) (continuous controller) [`$cc`]

    * Program Change (`0xC0`) [`$pc`]

    * Aftertouch (channel pressure, `0xD0`) [`$at`]

    * Pitch Bend (`0xE0`) [`$pb`]

    * System Exclusive/Text (`0xF0`) [`$syx`]

  * **All** [`:all`]

    This is the default if no type is given

    ```
    no parameters
    ```

* **Property** [`$property`]

  * **Selected** [`:isselected`]

    ```
    no parameters
    ```

  * **Muted** [`:ismuted`]

    ```
    no parameters
    ```

  * **In Chord** [`:inchord`] *N.B.: NOTES ONLY*

    A chord, for purposes of this script, is defined as 3+ notes with note-ons within +-5% of the PPQ value to one another.

    ```
    no parameters
    ```

  * **In Scale** [`:inscale`] *N.B.: NOTES ONLY*

    ```
    Parameter 1: scale (menu enum), one of:
    ```

    * Major [`$major`] ("Ionian")
    * Natural Minor [`$minor`] ("Minor", "Aeolian")
    * Harmonic Minor [`$harmonicmminor`]
    * Melodic Minor [`$melodicminor`]
    * Dorian [`$dorian`]
    * Phrygian [`$phrygian`]
    * Lydian [`$lydian`]
    * Mixolydian [`#mixolydian`]
    * Locrian [`$locrian`]
    * Whole Tone [`$wholetone`]
    * Major Pentatonic [`$majorpentatonic`] ("Gagaku Ryo Sen Pou")
    * Minor Pentatonic [`$minorpentatonic`] ("Zokugaku Yo Sen Pou")
    * Major Bebop [`$majorbebop`]
    * Altered Scale [`$alteredscale`]
    * Dorian Bebop [`$dorianbebop`]
    * Mixolydian Bebop [`$mixolydianbebop`]
    * Blues Scale [`$blues`] ("Blues")
    * Diminished Whole Half [`$dimwholehalf`]
    * Diminished Half Whole [`$dimhalfwhole`]
    * Neapolitan Major [`$neapolitanmajor`]
    * Hungarian Major [`$hungarianmajor`]
    * Harmonic Major [`$harmonicmajor`]
    * Hungarian Minor [`$hungarianminor`]
    * Lydian Minor [`$lydianminor`]
    * Neapolitan Minor [`$neapolitanminor`] ("Byzantine")
    * Major Locrian [`$majorlocrian`]
    * Leading Whole Tone [`$leadingwholetone`]
    * Six Tone Symmetrical [`$sixtone`]
    * Balinese [`$balinese`]
    * Persian [`$persian`]
    * East Indian Purvi [`$eastindianpurvi`]
    * Oriental [`$oriental`]
    * Double Harmonic [`$doubleharmonic`]
    * Enigmatic [`$enigmatic`]
    * Overtone [`$overtone`]
    * Eight Tone Spanish [`$eighttonespanish`]
    * Prometheus [`$prometheus`]
    * Gagaku Rittsu Sen Pou [`$gagaku`]
    * In Sen Pou [`$insenpou`]
    * Okinawa [`$okinawa`]
    * Chromatic [`$chromatic`]

    ```
    Parameter 2: Root note (menu enum), one of:
    ```

    * C [`c`]

    * C# [`c#`]

    * D [`d`]

    * D# [`d#`]

    * E [`e`]

    * F [`f`]

    * F# [`f#`]

    * G [`g`]

    * G# [`g#`]

    * A [`a`]

    * A# [`a#`]

    * B [`b`]

      *Sorry, enharmonic spellings not currently supported :-/*   

* **Value 1** [`$value1`]

  Corresponds to the first data byte of a 2/3-byte MIDI message. Pitch Bend messages in MIDI Transfomer use Value 1 for the entire, consolidated 14-bit value; Value 2 is not used in that case.

  **note**: When both 7- and 14-bit events are in the selection, MIDI values are given as a *percentage* (0.0 -100.0), so that all events can be uniformly transformed.

  * **Equal** [`==`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127 (or -8192 - 8191 (pitch bend)), or percent)
    ```

  * **Equal (Slop)** [`:eqslop`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    Parameter 2: +- slop (MIDI value, or percent)
    ```

  * **Greater Than** [`>`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Greater Than or Equal** [`>=`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Less Than** [`<`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Less Than or Equal** [`<=`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (MIDI value, or percent)
    	Parameter 2: end of range (MIDI value, or percent)

    Selects events with a Value 1 byte (1st data byte) within the specified range. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    	Parameter 1: start of range (MIDI value, or percent)
    	Parameter 2: end of range (MIDI value, or percent)

    Selects events with a Value 1 byte (1st data byte) within the specified range. The end of the range *is not* included in the selection.

* **Value 2** [`$value2`]

  Corresponds to the second data byte of a 2/3-byte MIDI message. Program Change and Channel Pressure (Aftertouch) messages do not use a 2nd data byte byte (it will be 0). Pitch Bend messages in MIDI Transformer do not use Value 2: the consolidated 14-bit value can be selected using Value 1.

  **note**: When both 7- and 14-bit events are in the selection, MIDI values are given as a *percentage* (0.0 -100.0), so that all events can be uniformly transformed.

  * **Equal** [`==`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127 (or -8192 - 8191 (pitch bend)), or percent)
    ```

  * **Equal (Slop)** [`:eqslop`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    Parameter 2: +- slop (MIDI value, or percent)
    ```

  * **Greater Than** [`>`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Greater Than or Equal** [`>=`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Less Than** [`<`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Less Than or Equal** [`<=`]

    ```
    Parameter 1: value to compare (MIDI value, or percent)
    ```

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (MIDI value, or percent)
    	Parameter 2: end of range (MIDI value, or percent)

    Selects events with a Value 2 byte (2nd data byte) within the specified range. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    	Parameter 1: start of range (MIDI value, or percent)
    	Parameter 2: end of range (MIDI value, or percent)

    Selects events with a Value 2 byte (2nd data byte) within the specified range. The end of the range *is not* included in the selection.

* **Velocity** [`$velocity`] *N.B.: NOTES ONLY*

  Velocity is equivalent to Value 2 for note events (it's the 2nd data byte of a note-on event). MIDI Transformer does not permit you to turn a note-on into a de facto note-off by changing its velocity to 0.

  * **Equal** [`==`]

    ```
    Parameter 1: value to compare (velocity, 1-127)
    ```

  * **Equal (Slop)** [`:eqslop`]

    ```
    Parameter 1: value to compare (velocity, 1-127)
    Parameter 2: +- slop (velocity, 1-127)
    ```

  * **Greater Than** [`>`]

    ```
    Parameter 1: value to compare (velocity, 1-127)
    ```

  * **Greater Than or Equal** [`>=`]

    ```
    Parameter 1: value to compare (velocity, 1-127)
    ```

  * **Less Than** [`<`]

    ```
    Parameter 1: value to compare (velocity, 1-127)
    ```

  * **Less Than or Equal** [`<=`]

    ```
    Parameter 1: value to compare (velocity, 1-127)
    ```

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (velocity, 1-127)
    	Parameter 2: end of range (velocity, 1-127)

    Selects note events with a velocity within the specified range. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    	Parameter 1: start of range (velocity, 1-127)
    	Parameter 2: end of range (velocity, 1-127)

    Selects note events with a velocity within the specified range. The end of the range *is not* included in the selection.

* **Release Velocity** [`$relvel`] *N.B.: NOTES ONLY*

  Release Velocity is the 2nd data byte of a note-**off** event, and as such otherwise unreachable using MIDI Transformer. Many MIDI devices and plugins ignore release velocity.

  * **Equal** [`==`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127)
    ```

  * **Equal (Slop)** [`:eqslop`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127)
    Parameter 2: +- slop (MIDI value, 0-127)
    ```

  * **Greater Than** [`>`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127)
    ```

  * **Greater Than or Equal** [`>=`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127)
    ```

  * **Less Than** [`<`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127)
    ```

  * **Less Than or Equal** [`<=`]

    ```
    Parameter 1: value to compare (MIDI value, 0-127)
    ```

  * **Inside Range** [`:inrange`]

    	Parameter 1: start of range (MIDI value, 0-127)
    	Parameter 2: end of range (MIDI value, 0-127)

    Selects note events with a release velocity within the specified range. The end of the range *is* included in the selection.

  * **Inside Range (Exclusive End)** [`:inrangeexcl`]

    	Parameter 1: start of range (MIDI value, 0-127)
    	Parameter 2: end of range (MIDI value, 0-127)

    Selects note events with a release velocity within the specified range. The end of the range *is not* included in the selection.

* **Last Event** [`$lastevent`]

  * **Every N event** [`:everyN`]

    Select every N events, according to an interval or a binary bitfield pattern. An optional offset can be used to change the 'phase' of the selection, e.g. 1 out of every 3 events, starting on the 2nd event.

    The pattern selection permits specification of multiple selected events out of N events. For instance, the pattern  `10010`  would specify a repeating group of 5 events, the first and fourth of which are selected.

    Each type and subtype of event on each channel is handled separately (that is, if there are multiple notes on 2 different channels, every N notes will be selected *per channel*). Likewise, every N CC#1 events, every N CC#5 events, etc. 

    In the case of notes, a chord is counted as a single event.

    ```
    Parameter 1: everyN configuration
    ```

  * **Every N event (note)** [`:everyNnote`]

    See the description for `:everyN` above for more information. This version selects only notes of a specific note class (e.g. C, F#), which can be chosen from a menu. As such, it's only available for note events.

    ```
    Parameter 1: everyN configuration
    Parameter 2: note class, one of { c, c#, d, d#, e, f, f#, g, g#, a, b }
    ```

  * **Every N event (note#)** [`:everyNnotenum`]

    See the description for `:everyN` above for more information. This version selects only notes of a specific pitch (e.g. `60`, AKA "C3"). As such, it's only available for note events.

    ```
    Parameter 1: everyN configuration
    Parameter 2: note number (0-127)
    ```

  * **Highest Note in Chord** [`:chordhigh`]

    ```
    no parameters
    ```

  * **Lowest Note in Chord** [`:chordlow`]

    ```
    no parameters
    ```

  * **Position in Chord** [`:chordpos`]

    ```
    Parameter 1: position (0-based, where 0 is the lowest note in the chord); negative values permitted, where -1 is the top note, -2 2nd from the top, etc.
    ```

---

### Actions:

#### <u>Targets</u>

* **Position** [`$position`]

  * **Add** [`+`]

    ```
    Parameter 1: time to add
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: time to subtract
    ```

  * **Multiply** [`*`]

    ```
    Parameter 1: value by which to multiply the current position (final position is relative to item start)
    ```

  * **Divide By** [`/`]

    ```
    Parameter 1: value by which to divide the current position (final position is relative to item start)
    ```

  * **Round By** [`:round`]

    ```
    Parameter 1: time to which to quantize current position; a time of 0.1.00 would round positions to the nearest beat, for example.
    ```

  * **Quantize to Musical Value** [`:roundmusical`]

    ```
    Parameter 1: musical time to which to quantize current position (menu)
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: position
    ```

  * **Random Values Between** [`:random`]

    Generate random position values within a range of two points in time.

    ```
    Parameter 1: minimum position
    Parameter 2: maximum position
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random positional offset within a range of two time values.

    ```
    Parameter 1: minimum offset position
    Parameter 2: maximum offset position
    ```

  * **Move to Cursor** [`:tocursor`]

    Move events to current edit cursor position. Selected events are handled as a group, the first event in the group is moved to the edit cursor position, following events retain their position relative to the first event.

    ```
    no parameters
    ```

  * **Add Length** [`:addlength`] *NOTES ONLY*

    Add the note event's current length to the event's position; that is, move the event by its duration.

    ```
    no parameters
    ```

  * **Scale + Offset** [`:scaleoffset`]

    Scale (multiply) and offset (add) to the current position. Convenience method combining the two operations.

    ```
    Parameter 1: scale factor
    Parameter 2: offset time
    ```

* **Length** [`$length`] *N.B.: NOTES ONLY*

  * **Add** [`+`]

    ```
    Parameter 1: time to add
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: time to subtract
    ```

  * **Multiply** [`*`]

    ```
    Parameter 1: value by which to multiply the current length
    ```

  * **Divide By** [`/`]

    ```
    Parameter 1: value by which to divide the current length
    ```

  * **Round By** [`:round`]

    ```
    Parameter 1: time to which to quantize the current length. For instance, a value of 0.1.00 would round the length of selected events to the nearest beat.
    ```

  * **Quantize Length to Musical Value** [`:roundlenmusical`]

    ```
    Parameter 1: musical time to which to quantize the current length (menu)
    ```

  * **Quantize Note-Off to Musical Value** [`:roundendmusical`]

    ```
    Parameter 1: musical time to which to quantize the current note-off position (menu). For instance, choosing 1/8 would move the note-off of selected events to the nearest 1/8th note grid division.
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: an absolute length to apply to selected note events
    ```

  * **Set to Musical Length** [`:quantmusical`]

    ```
    Parameter 1: a musical length to apply to selected note events (menu)
    ```

  * **Random Values Between** [`:random`]

    Generate random length values within a range of two time values.

    ```
    Parameter 1: minimum length
    Parameter 2: maximum length
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random offset to apply to the current length of selected events.

    ```
    Parameter 1: minimum offset length
    Parameter 2: maximum offset length
    ```

  * **Move To Cursor** [`:tocursor`]

    Move the note-off of selected events to the edit cursor position.

    ```
    no parameters
    ```

  * **Scale + Offset** [`:scaleoffset`]

    Scale (multiply) and offset (add) to the current length. Convenience method combining the two operations.

    ```
    Parameter 1: scale factor
    Parameter 2: offset length
    ```

* **Channel** [`$channel`]

  * **Add** [`+`]

    ```
    Parameter 1: value to add (-15 - 15)
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: time to subtract (-15 - 15)
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: a channel to assign to selected note events
    ```

  * **Random Values Between** [`:random`]

    Generate random channel values within a range of two time values.

    ```
    Parameter 1: minimum channel
    Parameter 2: maximum channel
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random offset to apply to the current channel of selected events.

    ```
    Parameter 1: minimum offset channel distance
    Parameter 2: maximum offset channel distance
    ```

  * **Linear Change in Selection Range** [:`line`]

    Given the time domain of the selected events, generate a line between the minimum and maximum channel values and distribute it across all selected events. Or, if you prefer, the first event is set to the minimum, the last event is set to the maximum, and the events in-between are interpolated between those extremes based on their position.

    ```
    Parameter 1: lower bound of channel range
    Parameter 2: upper bound of channel range
    ```

  * **Relative Change in Selection Range** [`:relline`]

    Give the time domain of the selected events, generate a line between the minimum and maximum values and apply it as an offset to the channel value of all selected events.

    ```
    Parameter 1: lower bound of channel offset range
    Parameter 2: upper bound of channel offset range
    ```

* **Type** [`$type`]

  * **Set to Fixed Value** [`=`]

    Set the event type. All other event information (channel, data bytes, etc.) remains unchanged, so this may have unexpected results.

    ```
    Parameter 1: event type (menu enum), one of:
    ```

    * Note (`0x90`) [`$note`]
    * Poly Pressure (`0xA0`) [`$polyat`]
    * Controller (`0xB0`) (continuous controller) [`$cc`]
    * Program Change (`0xC0`) [`$pc`]
    * Aftertouch (channel pressure, `0xD0`) [`$at`]
    * Pitch Bend (`0xE0`) [`$pb`]

* **Property** [`$property`]

  * **Set to Fixed Value** [`=`]

    Set the event flags.

    ```
    Parameter 1: event flags (menu enum), one of:
    ```

    * Clear [`0`]: unselected, unmuted
    * Selected [`1`]: selected, unmuted
    * Muted [`2`]: unselected, muted
    * Selected + Muted [`3`]: selected, muted

* **Value 1** [`$value1`]

  * **Add** [`+`]

    ```
    Parameter 1: value to add
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: value to subtract
    ```

  * **Multiply** [`*`]

    ```
    Parameter 1: value by which to multiply the current value
    ```

  * **Divide By** [`/`]

    ```
    Parameter 1: value by which to divide the current value
    ```

  * **Round By** [`:round`]

    ```
    Parameter 1: value to which to quantize the current value. For instance, a value of 5 would round the current value to a multiple of 5.
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: value
    ```

  * **Clamp Between** [`:clamp`]

    ```
    Parameter 1: lower range of clamp
    Parameter 2: upper range of clamp
    ```

  * **Random Values Between** [`:random`]

    Generate random values within a range of two values.

    ```
    Parameter 1: minimum value
    Parameter 2: maximum value
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random offset to apply to the current value of selected events.

    ```
    Parameter 1: minimum offset value distance
    Parameter 2: maximum offset value distance
    ```

  * **Use Value 2** [`:getvalue2`]

    Replace the current value with the Value 2 value (for instance, set the note# to the velocity)

    ```
    no parameters
    ```

  * **Mirror** [`:mirror`]

    Mirror/invert the current value around a reference value.

    ```
    Parameter 1: mirror reference value
    ```

  * **Linear Change in Selection Range** [:`line`]

    Given the time domain of the selected events, generate a line between the minimum and maximum values and distribute it across all selected events. Or, if you prefer, the first event is set to the minimum, the last event is set to the maximum, and the events in-between are interpolated between those extremes based on their position.

    ```
    Parameter 1: lower bound of value range
    Parameter 2: upper bound of value range
    ```

  * **Relative Change in Selection Range** [`:relline`]

    Give the time domain of the selected events, generate a line between the minimum and maximum values and apply it as an offset to the value of all selected events.

    ```
    Parameter 1: lower bound of value offset range
    Parameter 2: upper bound of value offset range
    ```

  * **Scale + Offset** [`:scaleoffset`]

    Scale (multiply) and offset (add) to the current value. Convenience method combining the two operations.

    ```
    Parameter 1: scale factor
    Parameter 2: offset value
    ```

* **Value 2** [`$value2`]

  * **Add** [`+`]

    ```
    Parameter 1: value to add
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: value to subtract
    ```

  * **Multiply** [`*`]

    ```
    Parameter 1: value by which to multiply the current value
    ```

  * **Divide By** [`/`]

    ```
    Parameter 1: value by which to divide the current value
    ```

  * **Round By** [`:round`]

    ```
    Parameter 1: value to which to quantize the current value. For instance, a value of 5 would round the current value to a multiple of 5.
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: value
    ```

  * **Clamp Between** [`:clamp`]

    ```
    Parameter 1: lower range of clamp
    Parameter 2: upper range of clamp
    ```

  * **Random Values Between** [`:random`]

    Generate random values within a range of two values.

    ```
    Parameter 1: minimum value
    Parameter 2: maximum value
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random offset to apply to the current value of selected events.

    ```
    Parameter 1: minimum offset value distance
    Parameter 2: maximum offset value distance
    ```

  * **Use Value 1** [`:getvalue1`]

    Replace the current value with the Value 1 value (for instance, set the velocity to the note#)

    ```
    no parameters
    ```

  * **Mirror** [`:mirror`]

    Mirror/invert the current value around a reference value.

    ```
    Parameter 1: mirror reference value
    ```

  * **Linear Change in Selection Range** [:`line`]

    Given the time domain of the selected events, generate a line between the minimum and maximum values and distribute it across all selected events. Or, if you prefer, the first event is set to the minimum, the last event is set to the maximum, and the events in-between are interpolated between those extremes based on their position.

    ```
    Parameter 1: lower bound of value range
    Parameter 2: upper bound of value range
    ```

  * **Relative Change in Selection Range** [`:relline`]

    Give the time domain of the selected events, generate a line between the minimum and maximum values and apply it as an offset to the value of all selected events.

    ```
    Parameter 1: lower bound of value offset range
    Parameter 2: upper bound of value offset range
    ```

  * **Scale + Offset** [`:scaleoffset`]

    Scale (multiply) and offset (add) to the current value. Convenience method combining the two operations.

    ```
    Parameter 1: scale factor
    Parameter 2: offset value
    ```

* **Velocity** [`$velocity`] *N.B.: NOTES ONLY*

  Velocity is synonymous with Value 2 *for note events only*. The only real difference vis a vis Value 2 is that Velocity actions offer a range from 1-127 (rather than 0-127).

  * **Add** [`+`]

    ```
    Parameter 1: velocity to add
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: velocity to subtract
    ```

  * **Multiply** [`*`]

    ```
    Parameter 1: value by which to multiply the current velocity
    ```

  * **Divide By** [`/`]

    ```
    Parameter 1: value by which to divide the current velocity
    ```

  * **Round By** [`:round`]

    ```
    Parameter 1: value to which to quantize the current velocity. For instance, a value of 5 would round the current velocity to a multiple of 5.
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: velocity
    ```

  * **Clamp Between** [`:clamp`]

    ```
    Parameter 1: lower range of clamp
    Parameter 2: upper range of clamp
    ```

  * **Random Values Between** [`:random`]

    Generate random values within a range of two values.

    ```
    Parameter 1: minimum value
    Parameter 2: maximum value
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random offset to apply to the current value of selected events.

    ```
    Parameter 1: minimum offset velocity distance
    Parameter 2: maximum offset velocity distance
    ```

  * **Use Value 1** [`:getvalue1`]

    Replace the current value with the Value 1 value (for instance, set the velocity to the note#)

    ```
    no parameters
    ```

  * **Mirror** [`:mirror`]

    Mirror/invert the current value around a reference value.

    ```
    Parameter 1: mirror reference velocity
    ```

  * **Linear Change in Selection Range** [:`line`]

    Given the time domain of the selected events, generate a line between the minimum and maximum velocity values and distribute it across all selected events. Or, if you prefer, the first event is set to the minimum, the last event is set to the maximum, and the events in-between are interpolated between those extremes based on their position.

    ```
    Parameter 1: lower bound of velocity range
    Parameter 2: upper bound of velocity range
    ```

  * **Relative Change in Selection Range** [`:relline`]

    Give the time domain of the selected events, generate a line between the minimum and maximum values and apply it as an offset to the velocity value of all selected events.

    ```
    Parameter 1: lower bound of velocity offset range
    Parameter 2: upper bound of velocity offset range
    ```

  * **Scale + Offset** [`:scaleoffset`]

    Scale (multiply) and offset (add) to the current value. Convenience method combining the two operations.

    ```
    Parameter 1: scale factor
    Parameter 2: offset velocity
    ```

* **Release Velocity** [`$relvel`] *N.B.: NOTES ONLY*

  Release velocity (note-off velocity) is unimplemented in many, if not most MIDI instruments. But for those times where it is implemented, it's nice to have.

  * **Add** [`+`]

    ```
    Parameter 1: release velocity to add
    ```

  * **Subtract** [`-`]

    ```
    Parameter 1: release velocity to subtract
    ```

  * **Multiply** [`*`]

    ```
    Parameter 1: value by which to multiply the current release velocity
    ```

  * **Divide By** [`/`]

    ```
    Parameter 1: value by which to divide the current release velocity
    ```

  * **Round By** [`:round`]

    ```
    Parameter 1: value to which to quantize the current release velocity. For instance, a value of 5 would round the current release velocity to a multiple of 5.
    ```

  * **Set to Fixed Value** [`=`]

    ```
    Parameter 1: release velocity
    ```

  * **Clamp Between** [`:clamp`]

    ```
    Parameter 1: lower range of clamp
    Parameter 2: upper range of clamp
    ```

  * **Random Values Between** [`:random`]

    Generate random release velocities within a range of two release velocities.

    ```
    Parameter 1: minimum release velocity
    Parameter 2: maximum release velocity
    ```

  * **Relative Random Values Between** [`:relrandom`]

    Generate a random offset to apply to the current release velocity of selected events.

    ```
    Parameter 1: minimum offset release velocity distance
    Parameter 2: maximum offset release velocity distance
    ```

  * **Use Value 1** [`:getvalue1`]

    Replace the current release velocity with the Value 1 value (for instance, set the velocity to the note#)

    ```
    no parameters
    ```

  * **Mirror** [`:mirror`]

    Mirror/invert the current release velocity around a reference value.

    ```
    Parameter 1: mirror reference value
    ```

  * **Linear Change in Selection Range** [:`line`]

    Given the time domain of the selected events, generate a line between the minimum and maximum release velocity values and distribute it across all selected events. Or, if you prefer, the first event is set to the minimum, the last event is set to the maximum, and the events in-between are interpolated between those extremes based on their position.

    ```
    Parameter 1: lower bound of value range
    Parameter 2: upper bound of value range
    ```

  * **Relative Change in Selection Range** [`:relline`]

    Give the time domain of the selected events, generate a line between the minimum and maximum values and apply it as an offset to the release velocity of all selected events.

    ```
    Parameter 1: lower bound of release velocity offset range
    Parameter 2: upper bound of release velocity offset range
    ```

  * **Scale + Offset** [`:scaleoffset`]

    Scale (multiply) and offset (add) to the current release velocity. Convenience method combining the two operations.

    ```
    Parameter 1: scale factor
    Parameter 2: offset release velocity
    ```

* **New Event** [`$newevent`]

  * **Create New Event** [`:newmidievent`]

    Generate a new MIDI event

    ```
    Parameter 1: event properties (menu)
    Parameter 2: position for new event, one of
    ```

    * At Edit Cursor [`$atcursor`]
    * Rel. Edit Cursor [`$relcursor`]: a time value relative to the edit cursor (e.g. `-0.1.00` would indicate a beat prior to the edit cursor position)
    * At Position [`$atposition`]: an absolute time value in the project
