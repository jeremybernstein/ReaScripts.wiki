# Transformer Quickstart Guide

## Preamble

Editing MIDI is pretty easy these days. You get a nice visual representation of the data in a piano roll form, and use your trusty mouse and a couple keyboard shortcuts to speed up your work.

While this covers the majority of many people needs, i’m pretty sure you run into a situation where you wanted to do something where the visual workflow of the piano roll is a little finicky, for example raising the velocity of all Hi-Hat hits that fall on the downbeat in a specific section of the masterpiece you’re crafting, changing their articulation from close to open at the same time. Or maybe you would really like to hear how the whole brass section would sound if it did an ear blasting crescendo for the duration of the selected notes.

Of course, you can do this all by hand, but if you found yourself in a situation like this you know how annoying programming all of that data manually can be.

But hey, you’re using REAPER, and you know some lua, so you sit down and write a script to avoid  all the manual work. You end up with a nice little script that will save your time the next time you want to do the same operation. Nice!!

Now i don’t know you, but I personally don’t love the idea of interrupting the composer mindset and spend from 10 minutes to 2 hours writing a script. If you’re a hobbyist, you may have limited time to write music, and time is money so it’s probably a no-go. If you’re a professional, then time is LITERALLY money, so it’s *definitely* a no-go.

Enter Transformer

## What is this guide?

This document is NOT meant to be a complete and thorough reference guide to Transformer, but should serve merely as an introductory helping hand to get you started in navigating the interface and encourage you to learn by doing.

Transformer is deep. *Very* deep. If you need more help understanding some of its features, behaviours or need some help setting up some preset, don’t be shy and ask on the [dedicated REAPER Forum thread](https://forum.cockos.com/showthread.php?t=290155), or if you want more insight on a specific thing you can refer to the [Detailed Documentation](https://github.com/jeremybernstein/ReaScripts/wiki/MIDI-Transformer-%E2%80%90-Detailed-Documentation).

## What is Transformer

To put it simply, Transformer is very similar in concept to the “Search and Replace” function found in many text editors. It allows to define something you want to affect based on some *criterias* and apply transformations (and more) to the search results based on *actions*. Sounds simple enough? No? Let’s make an example.

Consider this text:

> Never gonna give you up
> Never gonna let you down
> Never gonna run around and desert you

Let’s say you want to change all occurrences of “Never” with “Always”: we set the *Search Criteria* to the word “Never”, and the *Action* to replace all found occurrences with the word “Always”. Result:

> Always gonna give you up
> Always gonna let you down
> Always gonna run around and desert you

Pretty basic stuff. But we’re talking about MIDI stuff here, you may say. Well, it’s *almost* the exact same thing, except you have more options/power/flexibility and, most importantly, you can do all the desired transformations with the click of a button. 



Example:

Consider this passage:

![Schermata 2024-05-07 alle 15.56.12.png](/Users/Federico/Desktop/trguide/Transformer%20Quickstart%20Guide%20-%20Images/1.png)

Cool. Now let’s say you want to add 25 velocity to all 16th notes in the passage. The above example is pretty short, so you can do this easily with the mouse, but imagine having 64 measures to process… Good luck with that.

In Transformer let’s search for all the Notes with Length Equal to 1/16th by inserting and defining some *Selection Criterias:* Click **Insert Criteria** twice, Select **Type** and **Length** from the dropdowns in the *Target* column and adjust the parameters to make your table look like the following:



![I won’t explain the *exact* steps to obtain this result. The purpose of this guide is letting **you** click around to discover stuff in order to get comfy with Transformer’s interface.](Transformer%20Quickstart%20Guide%20-%20Images/2.png)



The above is you saying: “Hey Mr. Transformer, please find all notes that are 1/16th long”. That’s it. Let’s go down and define some *Actions* in the table below. We said add 25 to velocity right? **Insert Action**, then under the “Target” column select **Velocity (Notes)** from the list that appears by clicking the first button in the row.



![Schermata 2024-05-07 alle 16.14.41.png](Transformer%20Quickstart%20Guide%20-%20Images/3.png)



Cool, now go on, hit **Apply** and look at what happened in your MIDI Editor

![Schermata 2024-05-07 alle 16.16.21.png](Transformer%20Quickstart%20Guide%20-%20Images/4.png)

Congratulations, you just created your first Transformer Preset. You can save it by pressing the **Save Preset** button at the bottom of the window, or **Export as Script** by Alt+Clicking that button. (Yes you read it right, Transformer can export the presets you create and make it automagically appear in REAPER’s Action List, ready to be assigned to a keyboard shortcut.)

The above example was a very simple one, but while clicking around to create the presets, you may have noticed that there’s a *huge* amount of Selection Criterias and Actions available. Plus, you have multiple *Selection* and *Action Scopes *****which  greatly expand your capabilities and will be explained later in this document.

We have only scratched the surface of what Transformer can do, and a healthy amount of Factory Presets are included to give you an idea of what’s possible.

To load a preset, click **Recall Preset…** on top of the window and navigate the dropdown menu. You can also search what you want via the search filter, so go on and explore some of the provided presets. You can also think of those as a big juicy MIDI scripts pack ready to be used and shared with other users (remember you can export them as scripts to assign them to keyboard shortcuts) and, perhaps even more importantly, *easily modified* to suit your needs via the interface.

## Value 1 and Value 2

You certainly noticed these generic Targets in both *Selection Criteria* and *Actions.* What do they mean?

If you are accustomed with how MIDI Protocol works under the hood then you can probably skip this section. If not, i would definitely recommend grabbing your favorite drink and [do some reading about the topic.](https://www.cs.cmu.edu/~music/cmsip/readings/MIDI%20tutorial%20for%20programmers.html)

But long story short, the meat of a MIDI message is made of 2 separate “chunks” (well, it’s not *always* like that but let’s keep it simple for now) called “Data Bytes”, plus another which defines the type of message (Note/CC/Program Change/etc.) and its channel called “Status Byte”. 

Let’s consider a Note, C3 on channel 1 with velocity 127. It’s made of 3 separate messages:

- **Status Byte says:** “Hey, i’m a Note and i’m on Channel 1 !!”
- **Data Byte 1 (or Value 1) says:** “Hey, the *pitch* is C3 (60) !!”
- **Data Byte 2 (or Value 2) says:** “Hey, the *velocity* is 127 !!”

That’s it, the values refers to specific parts of data we want to address, and each message type use these values for different things.

Let’s now consider a CC1 on channel 2 with value 60. Again 3 messages:

- **Status Byte says:** “Hey, i’m a Control Change and i’m on Channel 2 !!”
- **Data Byte 1 (or Value 1) says:** “Hey, the *Control Number* is 1 !!”
- **Data Byte 2 (or Value 2) says:** “Hey, the Control Value is 60 !!”

See? Same “Values” used, but for different purposes.

## Selection Scope and Scope Mods

Below the Selection Criteria table, you can find two widgets which will define *where* Transformer will look for events to process. 

By default, this is set to Active MIDI Editor with Scope Mods set to mode. This means that when you hit Apply to run the preset, Transformer will scan only the (you guessed it) active take in the MIDI editor. 

The other Selection Scopes are also pretty self explanatory: Selected Items will operate on all the selected items (the preset will also run without any MIDI editor open!) and Everywhere runs on *all* MIDI items in the current project.

**Scope Mods** is where things get more interesting. Setting this to *Selected Events,* allows Transformer to perform the search only among events that are selected **if any, otherwise apply the Selection Criterias to the entire Selection Scope.**

Example: recall the preset you previously built (or create another, have fun!) and set the Scope Mod to *Selected Events**.*** Notice how the behaviour changes when you hit Apply: if you had some selections active in the MIDI editor, only the **selected** 1/16 notes are increased in velocity, otherwise ALL of them are affected.

The other Scope Mod, *Active Note Row,* allows to target only pitches in the active note row in the midi editor. It’s useful for example in drum parts, to automagically target all the hi-hats by pressing the corresponding note in the piano pane on the left of the MIDI editor. You can combine this Mod with selected events too.

## Action Scope and Post Action

If Selection Scope defines the *where* , **Action Scope** defines the *how* (and also the *what* in some cases)*.* Click on the Action Scope button below the Actions table to discover *how* you can do things.

Let’s look at the default behaviour, Transform, with our trusty preset we created at the beginning. What happens is… well what happenes before. But try to change the Action Scope to Extract to Track and hit Apply again: the 1/16th notes will still be increased in velocity, but they are moved to a brand new track this time.

**Post Actions,** right next to Action Scope, provides the ability to Select/Add to the current selection whatever events were transformed/created by your presets. This is mainly useful when chaining multiple Transformer presets in a Custom Action by exporting them as scripts, allowing you more granular control over which events are affected by the later presets in the chain.

## What now?

I encourage you again to explore and use the provided factory presets in your projects, and every time you have some MIDI massaging needs that go beyond what’s provided by REAPER or other external tools try opening Transformer and come up with some ways to automate these manual tasks. 

Hope it will be useful to you as much as it is for me. Have a lot of fun 🙂