# 1. A 117-billion-parameter model on processors alone, the same bits in every run

**Cristiano Lima do Sacramento** (Lumikiza) · the post of 1 December 2026 · [versão em português](README.pt-BR.md)

gpt-oss-120b, OpenAI's open model (117 billion parameters, 128 experts a layer), run whole on 8 processor machines with no GPU,
by Tensyum-Hive; and gpt-oss-20b (21 billion parameters) on 1 to 8 of those machines and on a laptop. Every number of the post
is a line of a log in this folder. A speed in tokens a second is one over the time a token after the first.

| the post says | where it is | label |
|---|---|---|
| **0.106 s a token after the first** | `logs/1-december/run-1.txt` to `run-3.txt`: each machine's line `turns: ... then ... s a turn (the median of 14 ...)`; the eight machines' medians are 105.2 to 106.6 ms, and their median 105.4, 106.3 and 106.1 ms in the three runs | measured |
| **0.110 s a token over the 16 tokens** | the same logs: `1.743 s`, `1.757 s` and `1.752 s from the last band's load to the end`; the median, 1.752 s, over 16 | measured |
| the same morning, the binary before the day's last change: 0.123 s | `logs/1-december/before-change-1.txt` to `-3`: 1.964, 1.971 and 1.989 s for the 16 tokens | measured |
| **the day before, on the same 8 machines: 0.254 s** | `logs/30-november/8-machines.txt`: 4.069 s for the 16 tokens | measured |
| **the same tokens and logits in every run, checked by SHA-256** | each log's header: the token ids `323f641e…` in all eight runs; the logits `ff3a9b4b…` in the six of 1 December | measured |
| **the same bits on 15 machines mixing AMD and Intel processors** | `logs/30-november/15-machines.txt`: the token ids and the logits of `8-machines.txt`, bit for bit | measured |
| **each machine holds about 9.4 GB of the model** | each machine's line `the plan 9348 MB` in the logs of 1 December (30,235 MB on 30 November, below) | measured |
| the usual way: one GPU of 80 GB | OpenAI's announcement of gpt-oss (August 2025): gpt-oss-120b "runs efficiently on a single 80 GB GPU" | published |
| **gpt-oss-120b: 9.4 tokens a second on the 8 machines** | one over 0.106 s, the time a token after the first above | by construction |
| **gpt-oss-20b: 7.6 tokens a second on one machine, 11.4 on the 8** | `logs/1-december/20b/1-machines-1.txt` to `-3` (0.138, 0.130, 0.132 s a token after the first: the median 0.132) and `8-machines-1.txt` to `-3` (0.088, 0.085, 0.092: the median 0.088); on 2 machines 9.1 and on 4 10.5 (`2-machines-*`, `4-machines-*`) | measured |
| **gpt-oss-20b on a 32 GB laptop: 5.3 tokens a second** | `logs/1-december/20b/laptop-1.txt` to `-3`: 0.137, 0.188 and 0.189 s a token after the first, the median 0.188 (the first run before the laptop warmed up); its peak memory 15.7 GB | measured |
| **128 users at once on the 8 machines: 30 tokens a second in all with the 20b, 22 with the 120b** | `logs/1-december/20b/users-128.txt` (29.9; from 1 to 256 users in `users-*.txt`, 256 adding less than 5%); the 120b: publication 7 | measured |
| **the 20b's bits the same on the AMD machines and on an Intel laptop** | `outputs/20b-token-ids.npy` (`923df607…`) and `outputs/20b-logits-series.csv` (`85cc0c31…`): the same in every one-user log of the 20b, the machines' and the laptop's | measured |

## The question and the answer

The prompt is "The capital of France is" (5 tokens). The model wrote " Paris.\n\nGreat! If you have any more questions" (11
tokens). The 16 token ids are `outputs/token-ids.npy`; they read back to that text with the model's own vocabulary
(`tokenizer.json` of `openai/gpt-oss-120b` on Hugging Face). gpt-oss-20b, given the same prompt, wrote " Paris.\"\n    # Test with a
non-existent article\n" (`outputs/20b-token-ids.npy`).

## The machines

- **1 December 2026:** Microsoft Azure, West US, one proximity placement group: 8 machines `Standard_E8as_v6`, each an AMD EPYC
  9V74 with 8 virtual cores and 64 GB. No GPU. The six runs alternate two binaries on the same machines, minutes apart: the one
  before the day's last change to the engine, then the one after it, three times.
- **30 November 2026:** the same 8 machines; then a formation of 15 machines: those 8, one AMD EPYC 9V45 machine and six Intel
  Xeon 8573C machines, each with 8 virtual cores and 64 GB. No GPU.
- Each log's header names its binary by its SHA-256.

## How to check

- `sha256sum outputs/*` gives the SHA-256 that the logs' headers name.
- The time a token: a log's seconds for the 16 tokens, divided by 16; or each machine's median turn in its `turns:` line.
- The answer: the token ids read with the model's vocabulary.

## Why the logits of 30 November are other bits

On 30 November the experts' weights were widened from the 4 bits that OpenAI published them in to 16 bits on each machine (30,235
MB a machine). Since 1 December they stay in their published 4 bits and each expert's product is an exact sum of integers (9,348
MB a machine). The token ids are the same; the logits' last bits are not (`outputs/logits-series-30-november.csv`). Each day's
runs agree among themselves, bit for bit, and the 15 machines of two makers agree with the 8.

## What was changed in the logs

A machine's address is `machine-N`; the lines naming each array loaded, each channel's fingerprint (the state's fingerprint, all
of them in one, is kept), the names the cut's line lists and a connection's notice as it closed (not the run's own line) are
left out; a saved file is named without its folder. Each log's
header says what was left out. Nothing else is changed.

---

Author: Cristiano Lima do Sacramento.
