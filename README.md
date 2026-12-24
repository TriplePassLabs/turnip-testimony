# Turnip Testimony

A cozy village mystery for the Mac. Farm your plot in Willow's End, take requests from the notice board, and solve three small mysteries in one autumn week around the Harvest Fair.

Every clue you collect is a line the game wrote down, and your notebook shows where each one came from. Ten villagers go about their day, and what they tell you depends on what they saw or heard. Small language models run on your own Mac. One picks what the villagers do from a fixed list. The other powers an optional small-talk chat that never counts as evidence.

## Download

Get `Turnip-Testimony-0.2.0.dmg` from the [Releases](../../releases) page. It is free.

You need a Mac with Apple silicon (M1 or later), at least 16 GB of memory and macOS 14 or later. It has to be a real Mac: the game does not run in a virtual machine. It takes about 1.3 GB of disk space, and 4.3 GB more if you turn on small talk.

To install it, open the .dmg and drag Turnip Testimony into Applications. The app is signed with a Developer ID and notarized by Apple.

[QUICK_START.md](QUICK_START.md) takes you through your first day. [RELEASE_NOTES.md](RELEASE_NOTES.md) lists what is new.

## Small talk (optional)

Small talk lets you chat freely with nine of the ten villagers. Pip, the child, does not chat. It runs Qwen3-4B-Instruct-2507 on your Mac and needs a one-time 4.3 GB download. The game asks first, and you can say Later. The mysteries work without it and without an internet connection.

The file comes from its pinned page on Hugging Face, with a backup copy on this repo's Releases page. The game checks its sha256 before using it. Small talk is labelled "not evidence" and never affects a case.

## Privacy

The game collects nothing and sends nothing. Its only network use is that optional model download, after you say yes.

## How the models were made and tested

[MODEL_CARD.md](MODEL_CARD.md) says what each model does, how it was trained, how it was tested and what it does badly. It includes the tests that were not passed.

## Licenses

See [LICENSE.md](LICENSE.md) and the [licenses](licenses/) folder.

Made by TriplePass Labs.
