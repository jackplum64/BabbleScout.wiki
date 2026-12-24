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

Then a deeper search starts by itself. It checks 25 to 100 times as many moves and may replace the plan. Half of these searches take under half a second, but late in a level they can take several seconds, and more on a busy Mac. You can play the quick plan meanwhile: picking up a word, changing the board or starting the wave stops the search, and the plan stays.

The **Search: deep** button in the plan panel switches to **Search: quick**. Then a deeper search runs only when you click **Search deeper now**.

## How it decides
From 3.3.0 there is nothing to set. BabbleRack plays the way that won the most simulated levels:

- **Towers aim at Strongest**: bosses first, then minibosses and elites. **Play** and **Play all** set the towers they place, and the autopilot sets all of them. If you build by hand, set your towers to Strongest yourself. Plans count on it, and the panel says how many towers aren't.
- **Wood counts for more in waves 1 to 3**, because it pays for rack space.
- **Harvesting counts twice at first**, falling to the usual by wave 8.
- **The best three plans fight a practice battle** in the simulator, and the one that does best is recommended.

| Simulated levels won | 3.2.0 as shipped | 3.3.0 |
| --- | --- | --- |
| Abyssal, 2,000 levels | 326 | 782 |
| Nightmare, 1,000 levels | 879 | 920 |
| Very hard, 500 levels | 490 | 497 |
| Hard, 500 levels | 498 | 499 |

These levels were played before a small mistake in the simulator was fixed. Both versions had it, so the exact numbers may shift a little. Difficulties below Hard were not tried.

The kills and losses next to a plan come from a practice battle. A lower plan can show a better battle than the one above it, because its points also count what helps later waves, and one battle has a lot of luck in it. Purchases, and levels the simulator can't play, show a rough estimate and say so.

## Acting on a plan
**Build** and **Play** do one step when you click. If a plan needs an existing building moved, swapped or removed, the panel names it first. **Play all** handles that change before the remaining plays. A button reading **Delete + play** deletes a building, which is permanent. A changed target or refused move stops the queue, and **Stop** cancels what has not run.

## Turning the solver down or off
The **Solver** buttons are in the plan panel, in the Single plays window when it is the only one, and in the game menu (Escape) under **Keybindings**. Your choice is remembered.

- **Full** runs everything.
- **Single plays** only lists words you can build now: no plans, offer ratings, level advice, lenses or autopilot. It does much less work.
- **Off** closes the engine. BabbleRack does not read the game, search or record, and only F4 and the Keybindings key work.

## Level rules and quests
Plans follow the level's rules on which words count, modifier slots, the letter bag and enemies. A rule the planner does not know shows as a tip. Open quests raise the score of words that advance them. For a mystery word the planner uses the answer, which spoils the puzzle.

## Mastery challenges
In a level you started for a mastery challenge, plans work toward it, and the panel shows how far it is. Some quests count a word as soon as you make it. A step can then say **make only**: the word stays in your inventory and needs no square. For long or cursed words the planner may suggest a rack reroll that costs ore.

If a major quest is of a kind the planner never finished in simulated games, the panel says so. See [Known limits](Known-limits).

## Harvesters and enemy paths
On a live level the planner works out the next wave and the path from each entrance. A harvester that enemies would reach before your towers can stop them is treated as lost.

## Rerolls
The first rack reroll each wave is free. The planner checks whether to use it before any word, partway through a plan, or on leftover tiles. A **Reroll** plan holds the words to play first.

## Single plays
Point at a word for all its numbers. Defense is ranked by how much damage a building takes to bring down. Support can show only offensive or only defensive auras.
