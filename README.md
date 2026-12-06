# Word Heist

A four-dial word ladder heist for make.fun's [Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) bounty.

Open `index.html` in any browser. No build, no network, no dependencies — the dictionary (1,125 common
four-letter English words) is embedded in the page.

## The wordplay

The vault opens on a start word and hides a target word. Each turn you turn **exactly one letter**, and the
position you land on has to be a real word: `COLD → CORD → CARD → WARD → WARM`. Shortest-path distance between
the two ends decides your move budget, so the puzzle is a word-ladder problem you solve by feel: which single
letter keeps the ladder alive without wandering.

Reaching the target pays out: moves to spare are worth 2 loot each (a floor of 5), every clean run adds 2 to
your streak, and a rejected word breaks the streak. Vaults are seeded by the calendar day, so the same day
gives the same sequence everywhere, and "Next vault" walks through it.

## Controls

- Click a dial, then type a letter — or type a whole four-letter word and press **Enter**
- **Backspace** turns a dial back, **H** reveals a step (costs one move), **R** resets the vault
- Buttons: Reset vault, Reveal a step, Next vault

## Feedback

The ladder panel shows every word you have played, the vault door and the prize, with a live move meter and a
"at least N more turns" estimate after each legal word, so you always know how much rope is left.

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/TejashPrakash/word-heist/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/TejashPrakash/word-heist/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
