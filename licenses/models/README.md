# Upstream license archive for the Turnip Testimony weights (P7-W)

Status: DRAFT archive, 2026-12-01. Nothing here is published.

Every file below was fetched on 2026-12-01 from the official upstream repo, pinned to the revision shown. Each one is a byte-for-byte copy. The sha256 values were computed after download.

## Files

| File in this folder | What it covers | Why we need it | Source URL (pinned revision) | sha256 |
|---|---|---|---|---|
| Qwen2.5-1.5B_LICENSE.txt | Qwen/Qwen2.5-1.5B (Apache-2.0) | Base of our fine-tuned model `npc-base-core-1.5b-v0.3` (shipped). | https://huggingface.co/Qwen/Qwen2.5-1.5B/raw/8faed761d45a263340a0528343f099c05c9a4323/LICENSE | 832dd9e00a68dd83b3c3fb9f5588dad7dcf337a0db50f7d9483f310cd292e92e |
| Qwen2.5-7B-Instruct_LICENSE.txt | Qwen/Qwen2.5-7B-Instruct (Apache-2.0) | Teacher. It wrote the v0.3 training text and the 122 grounded_reply rows in the v2.4 adapter data. Not shipped. | https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/raw/a09a35458c702b33eeacc393d103063234e8bc28/LICENSE | 832dd9e00a68dd83b3c3fb9f5588dad7dcf337a0db50f7d9483f310cd292e92e |
| Qwen3-4B-Instruct-2507_LICENSE.txt | Qwen/Qwen3-4B-Instruct-2507 (Apache-2.0) | The small-talk model ships unmodified (as the unsloth Q8_0 GGUF). | https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507/raw/cdbee75f17c01a7cc42f958dc650907174af0554/LICENSE | 832dd9e00a68dd83b3c3fb9f5588dad7dcf337a0db50f7d9483f310cd292e92e |
| llama.cpp_LICENSE.txt | ggml-org/llama.cpp (MIT) | Inference runtime, statically linked into the game's extension at tag b12823. | https://raw.githubusercontent.com/ggml-org/llama.cpp/3ab385146cad1a374dadc40e042dcc50edceb046/LICENSE | 94f29bbed6a22c35b992c5c6ebf0e7c92f13b836b90f36f461c9cf2f0f1d010d |
| GLM-5.3_LICENSE.txt | zai-org/GLM-5.3 (GLM-5.3 License) | Teacher. It wrote 237 of the v2.4 adapter's 602 training rows. Not shipped. | https://huggingface.co/zai-org/GLM-5.3/raw/ba32f8c19c8738e2c57c71798c601d477a7bf844/LICENSE | 96e1622099fc9d6b70c9760f007d99e66d7497eec636b63c60fe208401e9170c |
| DeepSeek-V4-Pro-0813_LICENSE.txt | deepseek-ai/DeepSeek-V4-Pro-0813 (MIT) | Teacher. It wrote 243 of the v2.4 adapter's 602 training rows. Not shipped. | https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro-0813/raw/72e1d3230f6c080a530b0a1d46f8eb4602340597/LICENSE | f2c6c602815669d292889e5be8c802f2ed950653b77999b1584e8e6aed25d040 |
| DeepSeek-V4.1-Flash_LICENSE.txt | deepseek-ai/DeepSeek-V4.1-Flash (MIT) | Filter judge only, accepting or rejecting v2.4 rows. None of its text is in the data. Not shipped. | https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/raw/314113f8a7dadb388215396ba5fbee2c610a04d6/LICENSE | f2c6c602815669d292889e5be8c802f2ed950653b77999b1584e8e6aed25d040 |

The three Qwen files are identical (same sha256). The two DeepSeek files are also identical. All three are kept so that each model has its own named copy.

## Checks against copies already in the repo or on the Mac

- `game_p7/licenses/third_party/qwen3_4b_instruct_2507_LICENSE.txt` matches the fetched Qwen3 file byte for byte (sha256 832dd9e0...).
- `game_p7/licenses/LICENSE_AUDIT.json` records llama.cpp's LICENSE at sha256 94f29bbe..., taken from the Mac's `third_party/llama.cpp/LICENSE`. The fetched file at the same commit has the same sha256.
- The repo held no earlier copy of the Qwen2.5-1.5B, Qwen2.5-7B-Instruct, GLM-5.3 or DeepSeek licenses (`release/LICENSE_INVENTORY.md` says the gaming PC Hugging Face cache had no LICENSE file for Qwen2.5-1.5B).

## NOTICE files

None of these upstream repos has a NOTICE file at the pinned revision:
- Qwen/Qwen2.5-1.5B, Qwen/Qwen2.5-7B-Instruct, Qwen/Qwen3-4B-Instruct-2507: the Hugging Face API file list shows only LICENSE and README.md among license-type files.
- unsloth/Qwen3-4B-Instruct-2507-GGUF (where our small-talk GGUF came from, revision a06e946bb6b655725eafa393f4a9745d460374c9): no LICENSE and no NOTICE file. Its card declares `license: apache-2.0` and links to the Qwen3-4B-Instruct-2507 LICENSE above.
- zai-org/GLM-5.3, deepseek-ai/DeepSeek-V4-Pro-0813, deepseek-ai/DeepSeek-V4.1-Flash: LICENSE only.
- ggml-org/llama.cpp at 3ab38514: the root holds LICENSE and AUTHORS, but no NOTICE (GitHub contents API).

Apache-2.0 section 4(d) asks us to carry a NOTICE file only when the upstream work includes one. None does, so there is no upstream NOTICE text to carry. Section 4(b) still applies: modified files must carry a prominent notice that we changed them. MODEL_CARD.md states the changes for the base model and the adapter.

## Not archived

- **KRAFTON/Raon-1-nano.** It is not used by the game. No file in `game_p7/` mentions Raon. Raon was not a teacher for the v0.3 base or the v2.4 adapter (see `qa_phase/6c03/datasets_v24/dataset_manifest.json` and `release/LICENSE_INVENTORY.md`). For the record, its upstream repo (revision b2ad9e4ba2e3462e903b9b60cb2068c5ecd63bbb) carries an Apache-2.0 LICENSE and no NOTICE file.
- **OpenRouter and provider terms of service.** GLM-5.3 and DeepSeek V4 Pro were reached through OpenRouter. The records check the model licenses, not the terms of the services that ran them. See MODEL_CARD.md, "Provenance gaps".
