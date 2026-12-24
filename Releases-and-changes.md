# Releases and changes

| Release | Date | Notes |
| --- | --- | --- |
| [BabbleRack 3.3.0](https://github.com/jackplum64/BabbleScout/releases/tag/v3.3.0) | 2026-12-23 | Current |
| [BabbleRack 3.2.0](https://github.com/jackplum64/BabbleScout/releases/tag/v3.2.0) | 2026-12-23 | Previous |
| [BabbleRack 3.1.0](https://github.com/jackplum64/BabbleScout/releases/tag/v3.1.0) | 2026-12-23 | Superseded |
| [BabbleRack 3.0.0](https://github.com/jackplum64/BabbleScout/releases/tag/v3.0.0) | 2026-12-23 | Superseded |
| [BabbleRack 2.15.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.15.0) | 2026-12-23 | Superseded |
| [BabbleRack 2.14.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.14.0) | 2026-12-23 | Superseded |
| [BabbleRack 2.13.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.13.1) | 2026-12-23 | Superseded |
| [BabbleRack 2.13.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.13.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.12.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.12.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.11.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.11.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.10.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.10.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.9.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.9.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.8.3](https://github.com/jackplum64/BabbleScout/releases/tag/v2.8.3) | 2026-12-22 | Superseded |
| [BabbleRack 2.8.2](https://github.com/jackplum64/BabbleScout/releases/tag/v2.8.2) | 2026-12-22 | Superseded |
| [BabbleRack 2.8.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.8.1) | 2026-12-22 | Superseded |
| [BabbleRack 2.8.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.8.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.7.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.7.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.6.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.6.1) | 2026-12-22 | Superseded |
| [BabbleRack 2.6.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.6.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.5.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.5.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.4.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.4.0) | 2026-12-22 | Superseded |
| [BabbleRack 2.3.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.3.0) | 2026-12-22 | Older |
| [BabbleRack 2.2.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.2.1) | 2026-12-22 | Older |
| [BabbleRack 2.2.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.2.0) | 2026-12-22 | Older |
| [BabbleRack 2.1.1](https://github.com/jackplum64/BabbleScout/releases/tag/v2.1.1) | 2026-12-22 | Older |
| [BabbleRack 2.0.0](https://github.com/jackplum64/BabbleScout/releases/tag/v2.0.0) | 2026-12-21 | First mod release |
| [Web app, final](https://github.com/jackplum64/BabbleScout/releases/tag/webapp-2026-12-21) | 2026-12-21 | Legacy |
| [Web app, live watching](https://github.com/jackplum64/BabbleScout/releases/tag/webapp-2026-12-15-live) | 2026-12-15 | History |
| [Web app, first build](https://github.com/jackplum64/BabbleScout/releases/tag/webapp-2026-12-15) | 2026-12-15 | History |

## Changes from 3.2.0 to 3.3.0

- **The best way to play is the normal way.** Strongest targeting, more weight on early wood and harvesting, and practice battles for the best three plans are always on. In simulated Abyssal levels that won 782 of 2,000, against 326 for 3.2.0 as shipped. Plan options, Autopilot targeting and Plans tried in battle are gone.
- **Every plan is fought first:** its kills and losses come from a practice battle.
- **Lenses:** the predicted wave over time, auras, what each tower fires at, and the last real wave next to its prediction.
- Planning takes about a quarter longer.
- Fixed: recordings keep where enemies died.
- Fixed: aura circles of a planned word have the game's size.
- Fixed: in rare cases the simulator counted a building it had just placed as already destroyed.

## Changes from 3.1.0 to 3.2.0

Plans for your own games are the same.

- **Challenge batches:** under For tests, a batch can play your word mastery challenges, by major quest or by score.
- Fixed: just after a win, the panel could briefly say a score challenge was missed when it was reached.

## Changes from 3.0.0 to 3.1.0

A small version for batch runs and recordings. Plans for your own games are the same.

- **By wave:** a batch test that draws Nearest or Strongest by chance for each wave.
- The batch menu says when the game is set to drop to 30 frames a second in the background, and the result says how many waves ran slow.
- Recordings hold your buildings' health at each wave's start, lowest point and end, what the forecast expected, and expected damage to bosses.

## Changes from 2.15.0 to 3.0.0
- Word mastery challenges: plans and the autopilot work toward the staged challenge, and the level picker names the major quest beforehand
- Deep search is the default, and in normal play it runs by itself after the quick plan
- The quick plan is faster
- The Mastery goal switch is gone, as a challenge no longer needs one

## Changes from 2.14.0 to 2.15.0
- Panels stop at the edge of the screen and scroll, so the batch run buttons stay reachable
- Switches in the plan panel for early wood, counting on Strongest and mastery goals, off by default
- A batch plans for the targeting its towers get
- Game version 256 is accepted for batch runs without a second click

## Changes from 2.13.1 to 2.14.0
- Faster battle simulation and plan search, with the same advice
- Mastery goals for major quests and score challenges, off by default
- Batch runs ask for a second click on a game version that hasn't been checked

## Changes from 2.13.0 to 2.13.1
- Fixed two batch run faults that could lose Abyssal kills or, rarely, damage word files (2.7.0 to 2.13.0)

## Changes from 2.12.0 to 2.13.0
- Batch runs: quit when done, several batches from one click, and levels played twice to compare two ways
- The autopilot stops when a wave goes on for ten minutes

## Changes from 2.11.0 to 2.12.0
- Recordings show more of each wave, for comparing real games with the simulator

## Changes from 2.10.0 to 2.11.0
- Autopilot option to keep every tower on Strongest, off by default

## Changes from 2.9.0 to 2.10.0
- Main menu art, off until turned on in the Keys window (F6)
- Fixed the enemy count on math levels and the forecast for the CAPITALIST relic

## Changes from 2.8.3 to 2.9.0
- The panel's colors are no longer washed out, and it is rearranged and reworded
- Batch runs remember their choices, show the time so far and can set towers to Strongest for tests

## Changes from 2.8.2 to 2.8.3
- The planner values armor and harvest auras as the game does
- Restarting a level no longer confuses the autopilot or records a false loss

## Changes from 2.8.1 to 2.8.2
- Safer openings on levels with helpless civilians, and the autopilot stops before a wave that would probably kill one
- The forecast rests the right tower on levels where the top tower can't attack

## Changes from 2.8.0 to 2.8.1
- A deeper search is faster, with the same answers
- Words to master suggest the word-alone challenge first on every difficulty

## Changes from 2.7.0 to 2.8.0
- The level picker suggests words to master and the challenge to play next
- Batch runs can take the best starting words each level allows, and pause while the game menu is open
- Mastered words and enemy spawn times now follow the game

## Changes from 2.6.1 to 2.7.0
- Batch runs: play 1 to 100 games on autopilot for recordings, with nothing counted or sent to the game's server. Not yet seen with a won level
- The recording of a won level includes its last wave

## Changes from 2.6.0 to 2.6.1
- Autopilot no longer gets stuck before a reroll, or on a second copy of a modifier
- Autopilot says what it is waiting for
- Nine more relics get an estimate, 73 of 113

## Changes from 2.5.0 to 2.6.0
- Harvesters are no longer placed where they can't reach a resource
- 43 more relics get an estimate, 64 of 113
- A deeper search shows the best plan so far, and answers with it if time runs out
- The live forecast knows eight relics it used to ignore
- Simulated battles need less than half the work

## Changes from 2.4.0 to 2.5.0
- Lenses shows the fight: damage and deaths, the order buildings are hit, and what each tower contributes
- Deeper searches are faster, show the time left and use less memory, on a second processor core
- "Hold" quests block fewer purchases
- Run recordings forecast with a copy of the game's combat rules; new Accuracy, Simulator and Tuning pages in the companion

## Changes from 2.3.0 to 2.4.0
- The panel shows how the last wave went
- Run recordings keep much more about each wave, on your computer only
- Shortcuts shown on the Lenses and Keys buttons, a count of offers the compact view leaves out, and the Lenses color scale starting at 0

## Changes from 2.2.1 to 2.3.0
- No more priority setting; plans match the old default, Balanced
- Planning takes roughly 10% to 37% less processor work, with the same plans
- "Buy relic" is no longer highlighted, because nothing has judged it

## Changes from 2.2.0 to 2.2.1
- Fixed: clicks, drags and scrolling on BabbleRack's windows no longer move, zoom or place things on the map behind them

## Changes from 2.1.1 to 2.2.0
- Lenses: enemy paths, tower cover heatmaps and tower ranges
- Solver setting: Full, Single plays only, or Off
- Talent recommendations with an Equip button
- A tip naming owned relics the forecast leaves out

## Changes from 2.0.0 to 2.1.1

**New**
- Live search progress in the panel
- Enemy counts recorded on levels below difficulty 6
- Move, swap or delete buildings as part of a plan
- Level and starting lineup advice
- Level rules, open quests and enemy paths taken into account
- Reroll advice
- Purchases, letter cards, relics and quest rewards in the panel, with Favorite and Avoid
- Single play hover cards and aura filters
- Autopilot

**Fixed**
- Moving a building onto a bonus square no longer leads to moves that weaken towers
- Rack prices, nodes that looked empty while mined, and the ore saving target
- Burn auras were about 1.6 times too strong
