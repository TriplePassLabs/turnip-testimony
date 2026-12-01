# Turnip Testimony

A cozy village mystery for the Mac. Farm your plot in Willow's End, take requests from the notice board, and find out what happened to Bram's prize pumpkin before the Harvest Fair.

Villagers with real personalities and a truthful ledger: every clue you collect is a line the game wrote down, and your notebook shows where each one came from. Small language models run on your own Mac to decide what villagers do from a fixed list and to power an optional small-talk chat that never counts as evidence.

## Download

Get `Turnip-Testimony-0.1.0.dmg` from the [Releases](../../releases) page. It is free.

**You need** a Mac with Apple silicon (M1 or later), at least 16 GB of memory and macOS 14 or later (a real Mac: it does not run in a virtual machine), plus about 1.3 GB of disk space (4.3 GB more if you turn on small talk).

**To install**, open the .dmg and drag Turnip Testimony into Applications. The app is signed with a Developer ID and notarized by Apple.

## Small talk (optional)

Small talk lets you chat freely with villagers. It runs Qwen3-4B-Instruct-2507 on your Mac and needs a one-time 4.3 GB download. The game asks first, and you can say Later; the mystery works fully offline without it. The file comes from its pinned page on Hugging Face, with a backup copy on this repo's release, and the game checks its sha256 before using it. Small talk is labelled "not evidence" and never affects the case.

## Privacy

The game collects nothing and sends nothing. Its only network use is that optional model download, after you say yes.

## How the models were made and tested

See [MODEL_CARD.md](MODEL_CARD.md): what each model does, how it was trained, the safety layers, the test results (including where a bar was not met) and the known weak spots.

## Licenses

See [LICENSE.md](LICENSE.md) and the [licenses](licenses/) folder.

Made by TriplePass Labs.
