Actions also have a scope. At the moment, these are:

- **Select**
- **Add To Selection**
- **Inverted Select** (select anything which didn't match the criteria)
- **Deselect**

which just perform selections (ignoring the Action section), and then:

- **Transform** (change events in place)
- **Transform & Replace** (change events in place and delete any events in the way of the new ones)
- **Transform to Track** (create a new track, copy the events matching the selection criteria to a new item in that new track, and transform them there)
- **Transform to Lane** (REAPER 7+, same as Transform to Track, but in a new lane)
- **Insert** (copy events matching the criteria and transform the copy in the original item – useful for harmonization, for instance)
- **Insert Exclusive** (same, but delete everything which didn't match the selection criteria)
- **Extract to Track** (like Transform to Track, but the matching events in the original item are deleted)
- **Extract to Lane** (REAPER 7+, same as extract to Track, but in a new lane)
- **Delete** (delete matching events – no processing)

Right-clicking on a row will give you the option to set that row as the default for future new rows. You can also use Cmd/Ctrl+Up/Down-Arrow to rearrange rows.