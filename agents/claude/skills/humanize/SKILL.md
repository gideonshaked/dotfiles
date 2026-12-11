---
name: humanize
description: "Rewrite AI-written text with a fine-tuned model (humanizer, Gemma 4 12B), run locally or on a cloud GPU, so it reads as human-written and passes AI detectors. Keeps headings, code, tables and links; checks that numbers and names survive."
when_to_use: "Use when asked to humanize text, de-AI a draft, make text pass Pangram or another AI detector, or make AI-written prose read as if a person wrote it. Triggers on humanize, humanizer, pass Pangram, beat the AI detector, make this not sound like AI."
---

# Humanize

`scripts/humanize` in this skill's folder rewrites a `.txt`, `.md` or `.docx` file with the model.
It takes `hz`'s arguments (`-o FILE`, `--json`, `--dry-run`, `--retries`, `--max-words`).
When a server already answers on port 18080, such as a cloud instance reached through an SSH tunnel, it uses that one; otherwise it starts a local llama-server for the length of the call and stops it after.

## Local or cloud

Run it locally for a quick, one-off rewrite: a few drafts or a single document.
Run it on a cloud GPU when there is a lot of text, such as a folder of documents or a long batch, because a GPU rewrites far faster and one server takes several rewrites at once.
A cloud instance takes several minutes to start and download the model, and it bills for every hour it runs, so it only pays off for real volume.
If it is not clear which one the job needs, ask the user before starting either.
Launching an instance is a billed action on the user's account, so confirm it with the user first, and terminate the instance when the batch is done.

## Workflow

1. Write the draft to a file under the job's tmp folder, as `.md` if it has structure. Keep the original untouched as `draft.md`; it is the fact reference for every later step.
2. Rewrite: `scripts/humanize draft.md -o out.md --json > report.json`. On a cloud server with several slots, run one of these per slot at the same time, each on its own file, because `hz` sends one request at a time.
3. Check facts. Read `report.json` for pieces with `flagged: true`, `missing_numbers` or `added_numbers`, then read `out.md` against `draft.md` for every number, date, unit, name, quotation and the direction of every claim. The model swaps single tokens ("37 complaints" became "37% of complaints"), so restore the draft's token with the smallest possible edit. Also restore a dropped subject line, sign-off or list.
4. If a paragraph reads badly or stays close to the draft, put it in its own file, run `scripts/humanize` on it again and splice the new version in. Each run is a fresh sample.
5. Give the user the final path or text and every fact you restored.

Do not edit the rewrite beyond restoring facts and layout, and do not run the `writing` skill or any other polish over it: prose written by Claude is what detectors are trained on, so any sentence you rephrase brings the signal back.

## Limits

- Drafts under about 120 words, social posts with emoji or hashtags, and formal policy memos come out flagged most often. For a short draft, run the rewrite three times and give the user the one that reads best.
- `hz` keeps headings, code, tables, short list items and anything under a References heading verbatim and never sends them to the model. In `.docx`, bold or italic inside a rewritten paragraph is lost.
- Casual drafts sometimes pick up slang or profanity the draft did not have; take it out in step 3.

## The model

The model is `jialinyyzz/humanizer` on Hugging Face, a Gemma 4 12B fine-tune published as GGUF files at several quantizations.
It is a plain text-completion model with its own prompt (`prompt_format.json` beside the GGUF) and needs temperature 1.0 with top-k, min-p and repetition penalty off.
`hz` builds that prompt and sampling, so do not call the model through Ollama or a chat endpoint: Ollama's Gemma chat template breaks it.
`hz`'s full reference, including every file's size and sha256, is `docs/USAGE.md` in `github.com/sgaofen/humanizer-local-model`.

| File | Size | sha256 | Used for |
|---|---|---|---|
| `humanizer-12b-Q4_K_M.gguf` | 7.6 GB, about 10 GB at peak | `2229574dec5178629575ee4a153dfee7d9e924ab997d0ad9d2ac622b67e44834` | Local runs; `scripts/humanize` loads this exact file |
| `humanizer-12b-Q8_0.gguf` | 12.7 GB | `8d7a457b56de6530eaaf0151ccfa7550a4b20dab979737e259da9c63e960e0b0` | Cloud GPUs; the quantization closest to the unquantized weights |

## Setting it up on a machine without it

A machine needs 16 GB of memory or more to run the model locally; on anything smaller, use the cloud.

1. `llama-server`: `brew install llama.cpp` on macOS, which uses the GPU through Metal. On Linux, use a build from the llama.cpp releases page, or build it with `cmake -B build -DGGML_CUDA=ON && cmake --build build --config Release -j` for an NVIDIA GPU.
2. `hz`: `uv tool install git+https://github.com/sgaofen/humanizer-local-model`. Reading `.docx` needs its extra instead: `uv tool install "humanize-model[docx] @ git+https://github.com/sgaofen/humanizer-local-model"`.
3. The model, in the folder the wrapper reads from: `uvx --from 'huggingface_hub[cli]' hf download jialinyyzz/humanizer humanizer-12b-Q4_K_M.gguf prompt_format.json --local-dir ~/.local/share/humanizer`. Then compare `shasum -a 256` (macOS) or `sha256sum` (Linux) of the GGUF with the table above, and download again if it differs.
4. Check `hz` without loading the model: `hz draft.md --dry-run` shows how the draft will be split. Calling `scripts/humanize` with `--dry-run` would still start the server first.

## Running it on AWS

AWS is the preferred cloud.
Use one GPU instance with 24 GB of GPU memory, `g6.xlarge` (NVIDIA L4) or `g5.xlarge` (NVIDIA A10G): that holds the Q8_0 file with room for several parallel slots.
Use the AWS Deep Learning Base OSS Nvidia Driver GPU AMI (Ubuntu 24.04), which ships the NVIDIA driver, CUDA and Docker; its current ID for a region is in the public SSM parameter `/aws/service/deeplearning/ami/x86_64/base-oss-nvidia-driver-gpu-ubuntu-24.04/latest/ami-id`.
The account needs a "Running On-Demand G and VT instances" vCPU quota of at least 4, which new accounts often lack; check it in Service Quotas before launching, since an increase can take a while to be granted.

1. Make sure the AWS CLI has working credentials. An expired SSO token means `aws sso login`.
2. Launch the instance from that AMI with a key pair whose private key is on this machine, a 100 GB root volume, and a security group that allows SSH from the user's IP address only. Nothing else needs to be reachable, because the server is only reached through an SSH tunnel. The login user is `ubuntu`.
3. On the instance, download the model and check it: `mkdir -p ~/humanizer && cd ~/humanizer && curl -L -O https://huggingface.co/jialinyyzz/humanizer/resolve/main/humanizer-12b-Q8_0.gguf && sha256sum humanizer-12b-Q8_0.gguf`.
4. Start the server: `docker run -d --gpus all --name humanizer -v ~/humanizer:/models -p 127.0.0.1:8080:8080 ghcr.io/ggml-org/llama.cpp:server-cuda -m /models/humanizer-12b-Q8_0.gguf -c 32768 -np 4 -ngl 99 --host 0.0.0.0 --port 8080`. llama-server splits `-c` evenly across the `-np` slots, so keep `-c` at 8192 times `-np` to give each slot the 8192-token context the model is run with. `docker logs humanizer` should report every layer offloaded to the GPU; if it runs out of memory, lower `-np` and `-c` together.
5. From this machine, open the tunnel in the background: `ssh -i <key> -N -L 18080:127.0.0.1:8080 ubuntu@<public-ip>`. `scripts/humanize` then finds a healthy server on port 18080 and uses it, so the workflow above is unchanged.
6. Run one `scripts/humanize` per slot at a time, and watch `nvidia-smi` on the instance; raise `-np` only while GPU memory and utilization leave room.
7. When the batch is done, close the tunnel and terminate the instance with `aws ec2 terminate-instances`. A running instance bills by the hour, and a stopped one still bills for its volume.

## Running it on DigitalOcean

Use DigitalOcean only when AWS is not available.
Create a GPU Droplet with at least 20 GB of GPU memory from DigitalOcean's AI/ML-ready image, which ships the NVIDIA driver, and allow SSH from the user's IP address only.
If `docker run --gpus all` fails there, install Docker and the NVIDIA Container Toolkit first.
Steps 3 to 7 of the AWS section then apply as written, with the Droplet's IP address, the login user `root`, and destroying the Droplet at the end, since a powered-off Droplet still bills.
