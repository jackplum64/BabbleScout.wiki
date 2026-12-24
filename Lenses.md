# Lenses

New in 2.2.0. A window that draws the coming fight over the board. Open it with **F2** or the button in the plan panel. Everything in it is a prediction. It works only while open, and clicks on the board go through to the game.

## What it shows
- **Enemy paths**: the walk from each entrance to the first building each group reaches. A thicker line means more enemies, the number says how many arrive, and red means no tower reaches that ground. You can show one kind of enemy at a time.
- **Cover**: each square colored by how many towers reach it, or by the damage per second they deal to one enemy there, before armor.
- **Tower ranges**: every tower's range outlined.

While you hold a tower, pink marks ground only it would cover, and the window says how much of the open path it would close.

## The simulated fight
Since 3.3.0 (the fight itself is older):

- **Fight**: which buildings enemies hit first, how much work each tower does and what it fires at.
- **View: Over time**: the predicted wave with a slider. You see where enemies walk, take damage and die, and which buildings fall.
- **Auras**: how far auras reach and who gains from them.
- **Last wave**: what really happened next to the prediction: paths, deaths, buildings lost, damage and idle time. It needs a wave that BabbleRack saw from start to end since you opened the level.
- While a wave runs, buildings that have fallen are marked with the time.

A real wave never matches a prediction exactly, because enemies come at random times.

## Switches
- **Show**: the board now, or the plan selected in the plan panel.
- **Wave**: this wave or the next.

## Limits
The path view ends at the first building. **Over time** shows what happens after it falls.
