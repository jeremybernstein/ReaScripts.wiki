* Introduction
  * [Background & Basics](#background--basics)
  * [Availability](#availability)
  * [Presets...](#presets)
  * [...and Scripts](#and-scripts)
* [Parameter Types](https://github.com/jeremybernstein/ReaScripts/wiki/Parameter-Types)
* Selection Criteria
  * [Selection Scope](https://github.com/jeremybernstein/ReaScripts/wiki/Selection-Scope)
  * [Selection Criteria Reference](https://github.com/jeremybernstein/ReaScripts/wiki/Selection-Criteria-Reference)
* Actions
  * [Action Scope](https://github.com/jeremybernstein/ReaScripts/wiki/Action-Scope)
  * [Action Reference](https://github.com/jeremybernstein/ReaScripts/wiki/Action-Reference)

### Background & Basics

**MIDI Transformer** is like "find and replace" for MIDI events. It's a fast way to generate transformations on MIDI data without needing to hunt down a custom script or write your own. You can run transformations directly from the MIDI Transformer script, or export them as REAPER Actions for quick access.

The basic operation of this script is fairly straightforward -- you set up some selection criteria, you set up some actions, hit _Apply_ and go. But there are a ton of ways to combine the _selection criteria_ and the _actions_ to achieve some complex and exotic transformations. Some knowledge of MIDI message structure might be useful, but it's not necessary for most of what you'll do using this tool.

Although this script is very heavily based on the Logical Editor, it departs from it in some respects, and steals good ideas from other DAWs, as well.

_@smandrap and @__Stevie__, who assisted in testing over the past several weeks, were so kind as to put together a bunch of Factory Presets to get you started. I'd like to take this opportunity to publicly thank them for their patience, diligence and wisdom along the way to getting this out the door. Anyway, you can find their great work from the Recall Presets… menu at the top-left of the Transformer pane._

*Also, check out [@smandrap's Quickstart Guide](https://github.com/jeremybernstein/ReaScripts/wiki/guide/Transformer_Quickstart_Guide) for a quick introduction to the usage and operation of Transformer!*

### Availability

MIDI Transformer is available immediately via [ReaPack](https://reapack.com), at [my repository link](https://github.com/jeremybernstein/ReaScripts/raw/main/index.xml). _You may need to enable pre-releases globally for ReaPack from the Options menu of the Manage Repositories... window (open via Actions List) in order to see MIDI Transformer in the Browse list. Once you've installed it, you can disable the pre-releases flag again if you want._

This script depends on @cfillion's incredible **ReaImGui** library (install via [ReaPack](https://reapack.com)), and will be happiest if you also have **SWS** installed (install via [ReaPack](https://reapack.com)).

It also depends on [my MIDI Utils API](https://forum.cockos.com/showpost.php?p=2629997&postcount=1) (which is automagically installed when you get MIDI Transformer). The very few bits of code in this project which actually touch MIDI data are based on this library, which is a drop-in replacement for REAPER's built-in MIDI functions, with a lot of bugfixes and (IMO) improvements. I mention that mostly to toot my own horn, but also to raise awareness of it, since I think it's a good, solid tool which will save you, dear REAPER Lua developer, a shitload of time and aggravation. If you intend to do MIDI scripting in REAPER, consider checking it out.

### Presets...

Any set of rows can be saved as a preset and recalled later for use. The _Recall Preset..._ button/menu at the top of the pane can be used to locate and load presets (it has a filter function). The _Save Preset..._ button at the bottom of the pane can be used to store them. The '...' button/menu next to the Save Preset... button has some additional options for saving, such as _where_ in the Transformer Presets folder you'd like to save your work.

The Transformer Presets folder is in _{REAPER Resources}/Scripts/sockmonkey72 Scripts/Transformer Presets_. That's where it is, it belongs there, please don't try to move it somewhere else. _If you save presets to the Factory Presets folder, they will be deleted whenever the script is updated by ReaPack. Don't do it._

You can also drag and drop .tfmrPreset documents onto the Transformer pane, in case you want to try out someone else's presets without moving them into your presets folder.

### ...and Scripts

If you hold the alt/option key, the _Save Preset…_ button becomes an _Export Script…_ button – you can also export scripts which do the thing you've built, without needing to have the Transformer window open (although you need to have it installed). Pretty neat, right? The exported .lua script just refers to the .tfmrPreset preset file, so if you move the script, move the preset file with it. You can export scripts to the Main or MIDI action contexts in REAPER, or both.

There's a checkbox available when exporting a script (on by default, off for scripts exported previous to alpha.27), _Ignore Selection in Arrange View_. This means that, if your script uses the Active MIDI Editor scope with any of the modifiers (Selected Events, Active Note Row), and you trigger it from the Main context / Arrange view, the script will ignore the modifier and apply to everything. If you trigger the script from a MIDI context, it will pay attention to the modifier. This sounds a little complicated, but I think it's desirable behavior. If you want modified scope to be considered, even from the Arrange view, uncheck that box.

Exported scripts can have a prefix (to help find them in the Actions window), by default this is `Xform_`, e.g. *Xform_myScript.lua* for the *myScript.tfmr* preset. You can set this prefix from the Gear menu (top right of the MIDI Transformer window), or delete it entirely, if you'd prefer.

[note: It should probably go without saying that exported scripts from the MIDI Transformer will be somewhat less performant than something hand-crafted for a single purpose. The scripts should be more than fast enough for most usage, though.]

### **Keyboard Shortcuts**

Just a few convenience shortcuts...

**Cmd/Ctrl-Enter**: Apply the current preset

**Cmd/Ctrl-UpArrow**: move a selected row up

**Cmd/Ctrl-DownArrow**: move a selected row down

**Cmd/Ctrl-K**: disable a row (disabled rows are _not_ saved as such in the preset; disabling a row might screw up your parentheses)

**Backspace**: delete a row

---

*This document reflect the state of the MIDI Transformer as of v1.0-beta.15*