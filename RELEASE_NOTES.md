# Turnip Testimony 0.2.0: Autumn

One autumn week in Willow's End, with three mysteries to solve and four new neighbours.

## New

- Two more mysteries: The Soured Jam and The Ribbon Mix-up. They open one after the other once you have closed The Missing Pumpkin.
- Four new neighbours. Marta keeps the inn, Ansel keeps bees, Silas lights the lamps, and Pip is a child who collects smooth stones. Ten people live in the village now.
- Seasons. A season lasts one week. Winter, spring and summer have their own crops, weather and festival, and a parcel of seeds comes at the start of each. There are no mysteries in them yet.
- A prize giving at the Harvest Fair, on Saturday at four on the village green.
- A clearer case sheet. When your answers are right and the proof is thin, it tells you which question still needs proof.

Two fixes: the villager's name above the talk box is no longer half hidden, and you can look around a place while somebody stands in front of it.

New to the game? Start with [QUICK_START.md](QUICK_START.md).

## If you have a save from 0.1.0

It still loads. If you had already closed the first case, the next one opens the next morning, but not before Thursday.

Seasons used to last 28 days. A save from after the first week therefore wakes up in a later season. Crops that do not grow in that season have wilted, and its seeds are in your bag.

## What you need

A Mac with Apple silicon, 16 GB of memory and macOS 14 or later. The download is about 1.1 GB. After that the mysteries need no internet connection.

Small talk is optional. It needs one more download of 4.3 GB, and the game asks before it starts. It is the same file as in 0.1.0, so if you already have it, the game uses it again.

## Good to know

**What the villagers do.** A small language model on your Mac picks most of it from a short list. Two things are written into the game: the prize giving, and Silas's lamp round and night watch from Monday to Saturday. The model always picks from the list, but it did not pass our test of how steady its choices are. We ship it anyway. You will see neighbours do the same thing at the same time. On the afternoon of the fair all ten stand at the well from one to four, and the green is empty until the prize giving. Half an hour later most of them go back to the well.

**Pip does not chat.** Pip is a child. In our safety test Pip answered one of ten romantic lines in kind, and our limit was none. Free small talk with Pip is off. Pip still says hello and answers questions about the cases.

**The small-talk filter stops some harmless lines,** most often about jam and pumpkins. In our test it was 7 of 120. Our limit was 6.

Clues never come from a model. Each one is a line the game wrote down, and small talk is never evidence.

The three model files are the same as in 0.1.0: our base v0.3 with adapter v2.4 for what the villagers do, and Qwen3-4B-Instruct-2507 for small talk. All test results, with the ones that missed, are in [MODEL_CARD.md](MODEL_CARD.md).

---

# Turnip Testimony 0.1.0: The First Case

The first public build: one complete mystery in the village of Willow's End.

- Farm turnips, beets and pumpkins, take notice-board requests, and watch villagers keep their own daily schedules.
- Solve the case of Bram's missing prize pumpkin with clues from a truthful ledger, a notebook and a case sheet.
- Optional small talk with villagers, on your Mac, after a one-time 4.3 GB download (labelled "not evidence").
- Villager moods of the day, emotes, a talk log, music and sound.

Requirements: Apple silicon Mac, 16 GB of memory, macOS 14 or later.
Known limits are listed in MODEL_CARD.md.
