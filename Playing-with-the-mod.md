# Playing with the mod

## What you see
- **Ghost buildings** on the squares the plan uses.
- **Plan panel**: the steps in order, with buttons to act on them.
- **Single plays**: the best individual words by role.

Drag a window by its header. Clicks, drags and scrolling on a window don't reach the map behind it.

## Keys

| Key | Action |
| --- | --- |
| Shift or Control + S | Shuffle the rack |
| Shift or Control + A | Sort the rack |
| Shift or Control + Return | Start the next wave |
| F7 | Single plays |
| F8 | All advice |
| F9 | Plan panel |
| F10 | Ghosts on the board |
| F5 | Stop the autopilot |
| F4 | Turn the solver off, or back on |
| F2 | [Lenses](Lenses) |

Hold **Fn** for F-keys on a Mac keyboard with media keys. Change keys under **Keybindings** in the panel.

## Plans
A plan stays put while you move a building, type a word or fight, and ticks off steps as you follow it. Any other change on the board starts a new search, usually done in well under a tenth of a second.

**Search deeper** checks 25 to 100 times as many moves. It takes a few seconds to over a minute late in a run. Changing the board stops it.

## Acting on a plan
**Build** and **Play** do one step when you click. If a plan needs an existing building moved, swapped or removed, the panel names it first. **Play all** handles that change before the remaining plays. A button reading **Delete + play** deletes a building, which is permanent. A changed target or refused move stops the queue, and **Stop** cancels what has not run.

## Turning the solver down or off
The **Solver** buttons are in the plan panel, in the Single plays window when it is the only one, and in the game menu (Escape) under **Keybindings**. Your choice is remembered.

- **Full** runs everything.
- **Single plays** only lists words you can build now: no plans, offer ratings, level advice, lenses or autopilot. It does much less work.
- **Off** closes the engine. BabbleRack does not read the game, search or record, and only F4 and the Keybindings key work.

## Level rules and quests
Plans follow the level's rules on which words count, modifier slots, the letter bag and enemies. A rule the planner does not know shows as a tip. Open quests raise the score of words that advance them. For a mystery word the planner uses the answer, which spoils the puzzle.

## Harvesters and enemy paths
On a live level the planner works out the next wave and the path from each entrance. A harvester that enemies would reach before your towers can stop them is treated as lost.

## Rerolls
The first rack reroll each wave is free. The planner checks whether to use it before any word, partway through a plan, or on leftover tiles. A **Reroll** plan holds the words to play first.

## Single plays
Point at a word for all its numbers. Defense is ranked by how much damage a building takes to bring down. Support can show only offensive or only defensive auras.
