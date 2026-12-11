---
name: humanize
description: "Rewrite AI-written text with a local fine-tuned model (humanizer, Gemma 4 12B) so it reads as human-written and passes AI detectors. Keeps headings, code, tables and links; checks that numbers and names survive."
when_to_use: "Use when asked to humanize text, de-AI a draft, make text pass Pangram or another AI detector, or make AI-written prose read as if a person wrote it. Triggers on humanize, humanizer, pass Pangram, beat the AI detector, make this not sound like AI."
---

# Humanize

`scripts/humanize` in this skill's folder rewrites a `.txt`, `.md` or `.docx` file with the local model.
It takes `hz`'s arguments (`-o FILE`, `--json`, `--dry-run`, `--retries`, `--max-words`), starts llama-server for the length of the call and stops it after.

## Workflow

1. Write the draft to a file under the job's tmp folder, as `.md` if it has structure. Keep the original untouched as `draft.md`; it is the fact reference for every later step.
2. Rewrite: `scripts/humanize draft.md -o out.md --json > report.json`.
3. Check facts. Read `report.json` for pieces with `flagged: true`, `missing_numbers` or `added_numbers`, then read `out.md` against `draft.md` for every number, date, unit, name, quotation and the direction of every claim. The model swaps single tokens ("37 complaints" became "37% of complaints"), so restore the draft's token with the smallest possible edit. Also restore a dropped subject line, sign-off or list.
4. If a paragraph reads badly or stays close to the draft, put it in its own file, run `scripts/humanize` on it again and splice the new version in. Each run is a fresh sample.
5. Give the user the final path or text and every fact you restored.

Do not edit the rewrite beyond restoring facts and layout, and do not run the `writing` skill or any other polish over it: prose written by Claude is what detectors are trained on, so any sentence you rephrase brings the signal back.

## Limits

- Drafts under about 120 words, social posts with emoji or hashtags, and formal policy memos come out flagged most often. For a short draft, run the rewrite three times and give the user the one that reads best.
- `hz` keeps headings, code, tables, short list items and anything under a References heading verbatim and never sends them to the model. In `.docx`, bold or italic inside a rewritten paragraph is lost.
- Casual drafts sometimes pick up slang or profanity the draft did not have; take it out in step 3.

## Setup on this machine

- Model: `~/.local/share/humanizer/humanizer-12b-Q4_K_M.gguf` from Hugging Face `jialinyyzz/humanizer`, sha256 `2229574dec5178629575ee4a153dfee7d9e924ab997d0ad9d2ac622b67e44834`. Q4_K_M is the quantization-aware 4-bit file, about 10 GB at peak; Q6_K and Q8_0 do not leave this 16 GB Mac room for anything else.
- Runtime: `llama-server` from Homebrew `llama.cpp`, on port 18080. The model is a plain text-completion model with its own prompt (`prompt_format.json` beside the GGUF) and needs temperature 1.0 with top-k, min-p and repetition penalty off. `hz` builds that prompt and sampling, so do not call the model through Ollama or a chat endpoint: Ollama's Gemma chat template breaks it.
- `hz`: installed with `uv tool install git+https://github.com/sgaofen/humanizer-local-model`. Its full reference is `docs/USAGE.md` in that repo.
