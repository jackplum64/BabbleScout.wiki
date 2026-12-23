# Autopilot

**Autopilot** in the plan panel plays the rest of the level after one click. Each wave it claims quests, buys and picks relics and letter cards, rerolls when advised, plays the best plan, spends leftover wood and starts the wave. It searches every turn deeper first, which takes a few seconds late in a run and can take much longer on a busy Mac. **Search: quick** saves that time. The choice is remembered and counts for your own play too.

In a level started for a mastery challenge it works toward the challenge. It makes words for the quest that it doesn't place, and pays ore for a rack reroll when the plan says so. It stops when the level is won, also when a score challenge is still short. You can then play on in endless yourself.

Autopilot needs the Solver setting on **Full**.

## Read this first
- It never asks. It takes the top recommendation even when that spends resources, deletes a building or no plan holds the wave.
- The game submits autopilot clears to its online leaderboards like any other clear.
- It has had little use in a real game. 3.0.0 has run a batch there, but its mastery challenge features have not been seen in a real game yet. In three recorded games with 2.14.0, all the same Nightmare level with a single starting word, it lost twice and won once. The win completed that word's word-alone mastery challenge, and the autopilot also finished and claimed the major quest.

## Targeting
**Autopilot targeting: Strongest** makes it set every tower to aim at bosses first, then minibosses and elites, with the game's own setting. It is off until you turn it on, and your choice is remembered. It replaces targeting you set by hand, and the towers keep it when the autopilot stops.

In simulated levels it won 442 instead of 335 of 2,000 on Abyssal, and 882 instead of 858 of 1,000 on Nightmare. That has not been confirmed in the real game. In the three games above, the two losses were with Strongest and the win without it, which is too few to say anything.

## Relics
- It never takes SCORCHED, which destroys all your towers.
- It takes MINTED, FOCUSED, OVERFLOW or SUPERSTAR only if you marked them Favorite.
- Relics you marked Avoid come last.
- If a draft holds nothing acceptable, it stops so you can choose.

## Batch runs
**Don't use batch runs in 2.7.0 to 2.13.0.** A batch in those versions can lose up to 249 Abyssal kills toward your rank and, rarely, damage your word files. 2.13.1 and newer fix both.

On the level picker, choose 1 to 100 games, a difficulty, quick or deep search and which starters to use. The autopilot plays random levels one after the other and records each on your computer. Opening the game menu pauses it. **Stop batch** or F5 ends it, and a batch that was cut off can go on after a restart.

- **Add to a list** puts up to six batches behind one click on **Start the list**.
- **Quit the game when done** is off until you turn it on. The game then quits half a minute after the last batch, unless you choose **Keep the game open**. The result is shown on the level picker at the next start.
- **For tests** has the targeting for the batch and **Play each level twice**, which plays the same levels two ways: targeting, starters, early wood, early income, search depth or practice battles. A few levels can't show which way is better. **By wave**, next to Nearest and Strongest, draws one of the two by chance for each wave, so the recordings show in which waves each one helps.
- **Word mastery challenges** (from librarian rank 5) makes the batch play only your major quest or score challenges, each with its word among the starters. A challenge's level is as hard as its word, so you need a word of that difficulty. Endless isn't played, and none of it counts for your words.
- If the game's "In Background" setting is on "Reduce to 30 fps", the batch menu says so: waves played while you use another app compare less well. The result says how many waves ran slow.

Nothing in a batch counts: no score, first clear, achievement or communal contribution is sent, wins unlock nothing and your save files stay as they were. **Restart the game before you play yourself.** Until then, none of your own progress is saved or sent.

A batch doesn't start if the game can't write its save, or if a game update keeps progress in a file BabbleRack doesn't know. On a game version that hasn't been checked, the batch menu says so and starting takes a second click.

One batch has run to its end in the real game: 10 Abyssal levels with 3.0.0, 4 won, save and word files unchanged afterwards. That is one check on one Mac.

## Stopping it
Press **Stop autopilot** or F5. It also stops, and says why:
- when the level ends
- when you open the game menu (a batch only pauses)
- before a wave that would probably kill a helpless civilian (a batch plays on)
- when an action fails
- when a wave goes on for ten minutes
- when something unexpected stays on screen

It is always off when the game starts.
