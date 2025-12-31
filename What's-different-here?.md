# Loading order
Mods were loading in a peculiar order, and the code responsible was filled with errors and bad assumptions. The current version only loads mods when the mod has no other dependencies to load. While it still is not perfect, it behaves much more reasonably.

# Molecule editor
## Atom selection panel
Atoms used to go along a column straight down to the right of the vanilla atoms, that was fine if you only had 5 modded atoms to place, but if you had more, then some of the atoms couldn't be interacted with at all! The solution was to use the same technology books use to have more words in them without needing to be rolled up: pages.

When additional atoms are added, 3 new UI elements appear in the atom panel, 2 buttons and a pair of numbers separated by a slash. The set of 15 vanilla atoms will be present on page 1, clicking the > button gives you a next set of 15 atoms, clicking the < button gives the previous batch. In addition holding shift while hovering over an atom will display its' name underneath it, incase you forget.

The order the atoms appear in is the same as the order they are loaded in via the `QApi.AddAtomType()` method. The actual atom selected is determined by the atom type's ID, so it is important that you keep this unique.

## Triplex Bonds
Despite your ability to make a triplex bond between any cardinal on the engine, the editor only permits fire-fire triplexes, with the increasing amount of mods that allow triplex bonds to be created across more elements (currently 3 mods) totaling in 435 pairs of atoms, including fire-fire, it seems reasonable to lift that restriction.

# Puzzle editor
## Display Puzzle IDs and hash
Opus Magnum uses a random sequence of digits to prevent puzzles from being accidently overwritten, and it can be hard to determine what file a specific puzzle is written to. Well wonder no longer, holding the shift key will replace the puzzle's name in the list with the filename it is written to. It also shows the hash, which is used in the save.dat file.

#  Solution editor
## Better handle placement
The handle on a molecule or glyph is placed on the furthest, rightmost, axis-aligned hex of the shape. This works great until you have disjoint parts, in which case the game crashes. Using some fancy mathematics, the handle is placed inline with the furthest right most hex instead, but only if the vanilla handle fails. Even if that too, fails, a fixed handle 1 unit to the right is there to prevent a crash.

# Puzzle Format (Upcoming 0.5.5)
## Conduits in the transmutation engine
Conduits are normally restricted to cabinet puzzles, and require mods to access them on the transmutation engine.
With the `EngineConduits` list however, you can specify conduits like you would in the `ProductionInfo` property
## Payloads
Conduits are cool, but what about other operations? With the `Payloads` property and a small mod, you can modify a puzzle using a sequence of payloads.
Puzzle initializers execute on the puzzle after it has been loaded.
Currently, Quintessential prevents puzzles with these initializers from being saved; this is signified by the [floppy disk](https://en.wikipedia.org/wiki/Floppy_disk#Legacy) with a slash in the puzzle editor.
Solution initializers execute on new solutions after the conduits are placed, these do not interfere with the saving procedure. 
```
...
Payloads:
  PuzzleInitialization:
  - Address: "Quintessential:log"
    Data: "Hello, World!"
  SolutionInitialization:
  - Address: "Quintessential:place"
    Data: "-1,1,0,bonder-prisma"
  - Address: "Quintessential:place"
    Data: "1,-2,0,glyph-marker"
```