# Known limits

## Mod 3.3.0
- **3.3.0 has not been played in the real game yet.** What it wins was measured in simulated levels only, and before a small mistake in the simulator was fixed (it sometimes counted a new building as already destroyed). Both versions compared had it, so the exact numbers may shift a little.
- **Mastery challenges were measured in simulated levels only.** The major quest was finished and the level won in 373 of 640 games, against 101 before.
- **Three kinds of major quest were never finished there:** destroying buildings, buildings of three classes, and a metaword of 8 letters or more. The panel says so. Holding ore or crystal, cursed words and a word of 12 letters or more work in about a fifth to a third of the games.
- **What deep search gains in levels won has not been measured**, and neither has its effect on how smoothly the game runs.
- **What 3.1.0 to 3.3.0 added for batches and recordings has not been tried in the game yet**, challenge batches included.
- **Batch runs have had little use in the real game.** One has run to its end: 10 Abyssal levels with 3.0.0, 4 won, save and word files unchanged afterwards. That is one check on one Mac. It is not proven there that nothing is sent.
- **After a batch, restart the game before you play yourself.** Until then, none of your own progress is saved or sent.
- **The planner gives most auras far too short a reach.** A 3-point heal aura reaches almost 4 tiles in the game, and the planner counts about 1. So it places heal, attack speed, harvest, armor, slow and burn buildings without seeing what they would cover. The simulated fight in Lenses (F2) and the practice battles use the game's reach. Correcting it was tested in simulation and did not win more levels, so plans still use the short reach.
- **Plans count on towers aiming at Strongest.** Towers on another setting make the forecast too good. The panel says how many there are.
- **The enemy count on math levels**, fixed in 2.10.0, has not been checked in a played game yet. No advice depends on it.
- **The rough estimate behind a plan's points is often far too pessimistic late in a level.** In three real games it called 11 of 35 won waves lost, one of them with 169 of 1,553 enemies defeated. The best three plans are now chosen by practice battle, but which three those are still depends on it. The simulated fight in Lenses (F2) uses a better battle model. That model's forecast at the start of each wave was right about won or lost in all 37 waves.
- **Score challenges on Very Easy and Easy levels** are out of reach.
- **A deep search can take several seconds a turn late in a level**, and more on a busy Mac. In recorded Abyssal games the slowest took 16 seconds. The quick plan is there meanwhile.
- Some game mechanics are simplified or missing in the combat forecast, including poison, aura reach, splash and slow, several enemy traits and many relic effects.
- Relic estimates cover 73 of 113.
- Rack and harvest values are advice only.
- Talent recommendations come from a small set of simulated games, and some are ranked by judgment.
- Lenses are predictions, and enemy paths end at the first building.
- Autopilot has had little real use.
- Mac only, and not notarized.
- Made for game Patch 4, versions 253 and 256. A later game update may break features. Don't start a batch after one until a BabbleRack release names the new version: a batch relies on how the game saves.

## Older versions
Update to 3.3.0 if you have one of these.
- **Up to 3.2.0:** recordings are missing almost all places where enemies died. Paths, kills and lost buildings are recorded properly.
- **Before 2.15.0:** the panels can run off the bottom of the screen, with the batch run buttons out of reach.
- **2.7.0 to 2.13.0: don't use batch runs.** At the rank that counts Abyssal kills, a batch can lose up to 249 kills from just before it. In rare cases, such as a power cut during a batch, the word files could be damaged. Normal play is not affected.
- **Before 2.10.0:** enemies are undercounted on math levels, in recordings and in the "n of n defeated" line. No advice depends on it.
- **Before 2.9.0:** the panel's colors look washed out.
- **Before 2.8.3:** the planner overrates armor auras and underrates harvest auras.
- **Before 2.6.1:** Autopilot can get stuck on a step for up to four minutes.
- **Before 2.6.0:** the planner can place a harvester where no resource node is in reach, so it mines nothing.

## Web app
- Screen and photo reading can misread letters, terrain or buildings. Check before acting.
- The wave forecast is an estimate.
- Level restrictions and hidden modifiers need your own check.
