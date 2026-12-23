# Autopilot

**Autopilot** in the plan panel plays the rest of the level after one click. Each wave it claims quests, buys and picks relics and letter cards, rerolls when advised, plays the best plan, spends leftover wood and starts the wave. **Deep search** makes it search each turn harder, which can take a minute or more late in a run.

Autopilot needs the Solver setting on **Full**.

## Read this first
- It never asks. It takes the top recommendation even when that spends resources, deletes a building or no plan holds the wave.
- The game submits autopilot clears to its online leaderboards like any other clear.
- It is new and has had little use in a real game.

## Relics
- It never takes SCORCHED, which destroys all your towers.
- It takes MINTED, FOCUSED, OVERFLOW or SUPERSTAR only if you marked them Favorite.
- Relics you marked Avoid come last.
- If a draft holds nothing acceptable, it stops so you can choose.

## Batch runs
**Don't use batch runs in 2.7.0 to 2.13.0.** A batch can lose up to 249 Abyssal kills toward your rank and, rarely, damage your word files. Use [2.13.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.13.1) or newer for batches.

On the level picker, choose 1 to 100 games, a difficulty, quick or deep search and which starters to use. The autopilot plays random levels one after the other and records each on your computer. **Stop batch** or F5 ends it, and a batch that was cut off can go on after a restart.

Nothing in a batch counts: no score, first clear, achievement or communal contribution is sent, wins unlock nothing and your save files stay as they were. **Restart the game before you play yourself.** A won level in a batch has not yet been seen in the game, so that case is tested only against a stand-in.

## Stopping it
Press **Stop autopilot** or F5. It also stops when the level ends, when you open the game menu (in a batch run that only pauses), when an action fails or when something unexpected stays on screen, and says why. It is always off when the game starts.
