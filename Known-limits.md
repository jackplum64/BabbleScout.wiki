# Known limits

## Mod 2.8.0
- **Don't use batch runs in 2.7.0 to 2.13.0.** At the rank that counts Abyssal kills, a batch can lose up to 249 kills from just before it, and in rare cases, such as a power cut during a batch, the word files could be damaged. Normal play is not affected. Use [2.13.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.13.1) or newer for batches.
- **Versions before 2.6.1 can leave Autopilot stuck on a step for up to four minutes.** Update to 2.8.0.
- **Versions before 2.8.3 overrate armor auras and underrate harvest auras** in the planner.
- **Before 2.10.0, enemies are undercounted on math levels**, in recordings and in the "n of n defeated" line. No advice depends on it. The 2.10.0 fix has not been checked in a played game yet.
- **A won level in a batch run has not been seen in the game.** It is not confirmed there that nothing is sent then.
- **Versions before 2.6.0 can place a harvester where no resource node is in reach**, so it mines nothing. Update to 2.8.0.
- **The forecast on a plan is pessimistic about losses.** It expects more lost buildings than really fall, and can differ from what Lenses shows.
- Some game mechanics are simplified or missing in the combat forecast, including poison, aura reach, splash and slow, several enemy traits and many relic effects.
- Relic estimates cover 73 of 113.
- Rack and harvest values are advice only.
- Talent recommendations come from a small set of simulated games, and some are ranked by judgment.
- Lenses are predictions, and enemy paths end at the first building.
- Autopilot has had little real use.
- Mac only, and not notarized.
- Made for game Patch 4, version 253. A game update may break features.

## Web app
- Screen and photo reading can misread letters, terrain or buildings. Check before acting.
- The wave forecast is an estimate.
- Level restrictions and hidden modifiers need your own check.
