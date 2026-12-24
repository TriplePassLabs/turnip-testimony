# Third-Party Licenses & Attribution (Ledger — Phase 7 P7-01)

Generated from `licenses/LICENSE_AUDIT.json` (24 individual entries). Every single entry is backed by its own downloaded original license file and SHA-256 (zero entries rely on CREDITS.md alone).

- **Rust `npc-core` external crates linked into native library:** `0` (pure Rust `std` only).
- **GPL / LGPL / AGPL in native library:** None.
- **DawnLike status:** Replaced `overworld/characters/character_generic.png` with a 73×163 animated character sprite sheet generated from **Kenney Tiny Dungeon** `tile_0096.png` (`CC0-1.0`, verified from official `License.txt`).
- **Music audit:** Removed `assets/music/Apple Cider.mp3` (no standalone license file); all remaining music tracks are verified OpenGameArt CC0.

| Component | Version / Commit | License | Usage | License File SHA-256 |
| --- | --- | --- | --- | --- |
| Godot Engine | `4.7.2-stable (ed1daf0bf)` | MIT | Game engine runtime and macOS export templates | `b0435e3b3e4e5523...` |
| godot-cpp | `c83a65144f01ad65b4fbbca76f1a4108d2fca1f2` | MIT | C++ GDExtension bindings statically linked into libnpc_foundry_gdext | `26a5b210d9076015...` |
| llama.cpp / ggml | `tag b12823 (3ab385146cad1a374dadc40e042dcc50edceb046)` | MIT | In-process Metal LLM inference and LoRA adapter runtime statically linked into libnpc_foundry_gdext | `94f29bbed6a22c35...` |
| GDQuest Open RPG (forked code) | `d59f2f71bc046ac53239a4e590861269e7100a36` | MIT | Town map, grid movement, camera, cutscenes, and UI scaffolding (146 combat files removed) | `34592284a6ef4db8...` |
| Dialogue Manager | `25ec764587e570150cc7d5909900c2c819a299ff` | MIT | Runtime dialogue addon integrated in addons/dialogue_manager/ | `21c98fa971b5dd23...` |
| gdUnit4 (dev-only, excluded from export) | `2e4c574fa5fc989396e3e6444dfaeeb04c1a3d9d` | MIT | Headless unit test framework in addons/gdUnit4/ (excluded from macOS export preset) | `b87775063bcbcb01...` |
| Dialogic (bundled in Open RPG) | `2.0-Alpha-21 WIP (from Open RPG d59f2f71)` | MIT | Dialogue/cutscene plugin shipped in Open RPG addons/dialogic/ | `940c176e43e3bd31...` |
| Roboto Fonts (Dialogic Example Assets) | `bundled in Open RPG d59f2f71` | Apache-2.0 | Roboto font files in addons/dialogic/Example Assets/Fonts/ | `cfc7749b96f63bd3...` |
| Dialogic Example Sound Effects (Tim Krief) | `bundled in Open RPG d59f2f71` | MIT | UI typing SFX in addons/dialogic/Example Assets/sound-effects/ | `977908295af53ec7...` |
| Kenney Tiny Town | `1.1` | CC0-1.0 | Town overworld tilemap (overworld/maps/tilesets/town_tilemap.png) | `c483c167cc3bdfe1...` |
| Kenney Tiny Dungeon | `1.0` | CC0-1.0 | Dungeon tilemap (dungeon_tilemap.png), knight/smith/monk/thief/wizard/ghost sprites, AND replacement character_generic.png (from tile_0096.png) | `9f574a2f1f636a3d...` |
| Kenney Emotes Pack | `1.0` | CC0-1.0 | Overworld emote bubbles in assets/gui/emotes/ | `b57743037569a9f7...` |
| Kenney Impact Sounds | `1.0` | CC0-1.0 | Wood impact SFX in assets/sfx/impactWood_*.ogg | `b49aa9c56b04528b...` |
| Kenney Interface Sounds | `1.0` | CC0-1.0 | UI confirmation/drop/error SFX in assets/sfx/ | `f7966c773bbed0ec...` |
| Kenney RPG Audio | `1.0` | CC0-1.0 | Door and chop SFX in assets/sfx/ | `5735dfd72cb64cbb...` |
| Kenney Fonts (Kenney Pixel) | `free` | CC0-1.0 | Pixel UI font in assets/gui/font/Kenney Pixel.ttf | `98402691e89c9685...` |
| Ninja Adventure Asset Pack (Pixel-boy, AAA) | `itch.io upload 16981275 (2026-03-29)` | CC0-1.0 | Villager and player walk sheets and portraits in assets/ledger/characters/; turnip, beet and pumpkin crop and seed icons, coin and goods icons and a sprout tile in assets/ledger/items/ (the leek, carrot, strawberry, corn and melon icons, the wilted crop and the wool scarf icon beside them are code-drawn in the pack's style by scripts/draw_season_crops.py); music, ambience and sound effects in assets/ledger/audio/; pixel UI frames and buttons in assets/ledger/ui/; rain, rain splash, fog, snow and blossom petal effect art in assets/ledger/fx/; emote bubbles in assets/ledger/emotes/; typing blips in assets/ledger/audio/sfx/; keyboard key pictures in assets/ledger/ui/keys/ | `9bc2cd77030dd73f...` |
| Adobe Source Code Pro | `release (bundled SourceCodePro-Bold.ttf in Open RPG d59f2f71)` | OFL-1.1 | Monospace bold font in assets/gui/font/SourceCodePro-Bold.ttf | `7c940e28a5388e9b...` |
| Zane Little Music — The Fun Run (Day 3) | `bundled in Open RPG d59f2f71` | CC0-1.0 | Background music track (assets/music/the_fun_run.mp3); CC0 1.0 verified on OpenGameArt release page | `3fb5a6f408a2c77e...` |
| Zane Little Music — Insect Factory | `bundled in Open RPG d59f2f71` | CC0-1.0 | Background music track (assets/music/Insect Factory.mp3); CC0 1.0 verified on OpenGameArt release page | `9205f7b4293e3dae...` |
| Zane Little Music — Squashin' Bugs (Day 15) | `bundled in Open RPG d59f2f71` | CC0-1.0 | Background music track (assets/music/squashin_bugs_fixed.mp3); CC0 1.0 verified on OpenGameArt release page | `e58e618ee05638bd...` |
| npc-base-core-1.5b-v0.3 (case model base, our fine-tune of Qwen2.5-1.5B) | `358d632b...` (file sha256) | Apache-2.0 | Case model for action picks. Ships in the .dmg. | `832dd9e00a68dd83...` |
| candidate_v24_all5 (villager adapter v2.4) | `0ebe5398...` (file sha256) | Apache-2.0 (follows its base). Training text credit: GLM-5.3 (Z.ai), DeepSeek V4 Pro (DeepSeek), Qwen2.5-7B-Instruct (Qwen team) | Shared villager adapter for action picks. Ships in the .dmg. | `832dd9e00a68dd83...` |
| Qwen3-4B-Instruct-2507 (small-talk model) | `Q8_0 GGUF (unsloth), sha256 391c1e410fd9f4cf...` | Apache-2.0 | Villager small talk in the talk panel: second language model run in-process by llama.cpp. Not in the .dmg: downloaded once on first run, after the player agrees, from a pinned Hugging Face revision and checked against its sha256 (models/smalltalk-qwen3-4b-instruct-2507-q8_0.gguf). Small talk stays off until verified. The guard checks every line | `832dd9e00a68dd83...` |

## Attribution Notices
- **Godot Engine** (MIT): Godot Engine (c) Juan Linietsky, Ariel Manzur, and contributors (MIT License).
- **godot-cpp** (MIT): godot-cpp (c) Godot Engine contributors (MIT License).
- **llama.cpp / ggml** (MIT): llama.cpp / ggml (c) The ggml authors (MIT License).
- **GDQuest Open RPG (forked code)** (MIT): Based on GDQuest Open RPG (MIT License).
- **Dialogue Manager** (MIT): Dialogue Manager (c) Nathan Hoad (MIT License).
- **gdUnit4 (dev-only, excluded from export)** (MIT): gdUnit4 (c) Mike Schulze (MIT License), development/test only.
- **Dialogic (bundled in Open RPG)** (MIT): Dialogic (c) Emilio Coppola and contributors (MIT License).
- **Roboto Fonts (Dialogic Example Assets)** (Apache-2.0): Roboto Font Family (Apache License 2.0).
- **Dialogic Example Sound Effects (Tim Krief)** (MIT): Sound effects (c) 2020 Tim Krief (MIT License).
- **Kenney Tiny Town** (CC0-1.0): Kenney Tiny Town by Kenney (CC0 1.0 Universal; attribution optional).
- **Kenney Tiny Dungeon** (CC0-1.0): Kenney Tiny Dungeon by Kenney (CC0 1.0 Universal; attribution optional).
- **Kenney Emotes Pack** (CC0-1.0): Kenney Emotes Pack by Kenney (CC0 1.0 Universal; attribution optional).
- **Kenney Impact Sounds** (CC0-1.0): Kenney Impact Sounds by Kenney (CC0 1.0 Universal; attribution optional).
- **Kenney Interface Sounds** (CC0-1.0): Kenney Interface Sounds by Kenney (CC0 1.0 Universal; attribution optional).
- **Kenney RPG Audio** (CC0-1.0): Kenney RPG Audio by Kenney (CC0 1.0 Universal; attribution optional).
- **Kenney Fonts (Kenney Pixel)** (CC0-1.0): Kenney Fonts (Kenney Pixel) by Kenney (CC0 1.0 Universal; attribution optional).
- **Adobe Source Code Pro** (OFL-1.1): Source Code Pro (c) Adobe Systems Incorporated (SIL Open Font License 1.1).
- **Zane Little Music — The Fun Run (Day 3)** (CC0-1.0): Zane Little Music — The Fun Run (Day 3) by Zane Little Music (CC0 1.0 Universal).
- **Zane Little Music — Insect Factory** (CC0-1.0): Zane Little Music — Insect Factory by Zane Little Music (CC0 1.0 Universal).
- **Zane Little Music — Squashin' Bugs (Day 15)** (CC0-1.0): Zane Little Music — Squashin' Bugs (Day 15) by Zane Little Music (CC0 1.0 Universal).
- **npc-base-core-1.5b-v0.3 (case model base, our fine-tune of Qwen2.5-1.5B)** (Apache-2.0): This model is a modified version of Qwen/Qwen2.5-1.5B by the Qwen team, Alibaba Cloud (Apache License 2.0). Changes by TriplePass Labs: full-weight supervised fine-tuning and DPO on synthetic NPC dialogue, conversion to GGUF and Q4_K_M quantization.
- **candidate_v24_all5 (villager adapter v2.4)** (Apache-2.0): Villager adapter by TriplePass Labs, licensed Apache-2.0 like its base. Credit: part of its training data was written by GLM-5.3 (Z.ai) and DeepSeek V4 Pro (DeepSeek), and the rest by Qwen2.5-7B-Instruct (Qwen team, Alibaba Cloud).
- **Qwen3-4B-Instruct-2507 (small-talk model)** (Apache-2.0): Qwen3-4B-Instruct-2507 (c) 2024 Alibaba Cloud, Qwen team (Apache License 2.0).
