# Tensyum-Hive

**Tensyum** is a programming language and its compiler, created by Cristiano Lima do Sacramento (Lumikiza). **Tensyum-Hive** is Tensyum
on several processor machines working as one, with no GPU: a program larger than any one machine is divided among them.

This repository holds the **logs of runs**, as the machines wrote them, so that anyone can see what was run and what came out.
It holds no source code and does not describe how the language or its compiler work.

Versão em português: [README.pt-BR.md](README.pt-BR.md).

## Publications

Each post has a folder with every number it gives, the log and the line it stands on, and the outputs to check.

| # | the post | its folder |
|---|---|---|
| 1 | **gpt-oss-120b (117 billion parameters) on 8 processor machines, no GPU:** 0.106 s a token after the first, the same tokens and logits in every run, and the same bits on 15 machines mixing AMD and Intel processors (1 December 2026) | [publications/1-117b-without-gpu/](publications/1-117b-without-gpu/) |
| 2 | **The same program, the same result bit for bit, on ten machines of four makers:** 41 programs of seven areas on six graphics cards (NVIDIA, AMD, Intel, Apple) and four processors (Intel, AMD, Arm); a flow of 134 million cells, the same 10.2 GB file on six machines of three makers (the report of 28 November 2026) | [publications/2-ten-machines/](publications/2-ten-machines/) |

## What the logs show

| what was run | machines | result | logs |
|---|---|---|---|
| **Qwen3-235B-A22B**, whole: 470 GB of weights in 16 bits | 8 processor machines of 64 GB, no GPU | **0.99 s a token** | [logs/llm/qwen3-235b/](logs/llm/qwen3-235b/) |
| **Qwen3-30B-A3B**, whole: about 61 GB of weights | the same 8 machines | **0.33 s a token** (three runs) | [logs/llm/qwen3-30b/](logs/llm/qwen3-30b/) |
| **41 programs** of seven areas | one processor machine, no GPU | each program's result as a SHA-256 | [logs/programs/](logs/programs/) |
| **An encrypted search**: 1,048,576 biometric templates, encrypted | 14 processor machines in 14 regions of the world, two formations | 0 wrong answers; one SHA-256 of the result on both formations | [logs/encrypted-search/](logs/encrypted-search/) |

- **No machine holds the 235B model alone.** Each holds one eighth of it: 59.9 GB of its 64 GB.
- **The answers.** To "The capital of France is", the 235B wrote "Paris. The capital of Italy is Rome. The capital" and the 30B
  wrote "Paris. The capital of the United Kingdom is London."
- **The same bits in every run.** The 3 runs of the 235B have one SHA-256 for their token ids and one for their logits. So do the
  9 runs of the 30B. That holds across the three ways the machines were arranged (below).

## The machines

- **The language models:** Microsoft Azure, West US, one proximity placement group, 30 November 2026. 8 machines
  `Standard_E8as_v6`, each an AMD EPYC 9V74 with 8 virtual cores and 64 GB. No GPU.
- **The 41 programs:** a laptop's processor, an Intel Core i7-13620H, 30 November 2026. No GPU used.

## The language models: three ways, next to each other

Each model was run three ways on the same 8 machines, with the same binary, one run after another:

| file | the way |
|---|---|
| `hive` | **Tensyum-Hive:** the machines exchange directly with one another, one to one |
| `links-only` | for comparison: the machines exchange directly, without the hive's use of each machine's cores |
| `central` | for comparison: every exchange passes through one of the machines |

Seconds for the 16 tokens, counted once every machine had loaded its share of the model:

| the way | Qwen3-30B-A3B, three runs | median, a token | Qwen3-235B-A22B, one run | a token |
|---|---|---|---|---|
| **hive** | 5.284, 5.178, 5.289 | **0.330 s** | 15.775 | **0.99 s** |
| links-only | 6.217, 5.774, 5.710 | 0.361 s | 17.329 | 1.08 s |
| central | 5.844, 5.926, 6.482 | 0.370 s | 18.247 | 1.14 s |

"16 tokens" is the prompt's 5 tokens and 11 generated ones, each one pass through the whole model. The time to load the model
from the disk is not in these numbers.

## How to read a language model's log

The lines that start with `#` were added here: they say what was run. The rest is the run's own output.

| line | what it says |
|---|---|
| `device: split over …` | the machines of the run: `proc:cpu` is machine 1, where the run was started; `remote:machine-N:cpu` are the others |
| `split: … computed X s, waited Y s` | one line a machine: the seconds it computed. Its `waited` counts from its own load, so it holds the wait for the last machine to load |
| `split: 28 joints …; a hop N µs` | the direct links between the 8 machines, one for each pair, and the time a message takes on one |
| `split: the coordinator passed 0 bytes …` | no machine's data went through a machine in the middle |
| `split: X s from the last band's load to the end` | **the time of the 16 tokens** |
| `split: … the plan N MB; peak M MB` | one line a machine: the memory planned for it before the run, and the most it used |

In a log, a "band" is one machine's part of the run.

## How to read the log of the 41 programs

One line a program: its name (the first word is its area), the seconds it took, `state` (the SHA-256 of all the program's data
at the end of the run) and `program` (the first 8 digits of the SHA-256 of the program's text). The line under it holds the
program's own measures, where it has them: the count of wrong answers of an encrypted search, an error, a sum.

## The encrypted search: 14 machines across the world

A server holds 1,048,576 biometric templates of 128 numbers, encrypted, and receives one encrypted probe. It computes the probe's
score against every template **without decrypting anything**; only the key's holder can read the result. One template is the
probe's own, planted. The templates are synthetic, drawn by the program. The work is divided among 14 processor machines of
Microsoft Azure (8 virtual cores and 32 GB each), started from a machine in São Paulo that holds no part of it.

- **Formation A:** 9 AMD EPYC 9V74 and 5 Intel Xeon 8573C, in 14 regions of Asia, Oceania, Europe and the United States.
- **Formation B:** 14 Intel Xeon 8573C, in 14 other regions of the Americas, Europe, Asia, Africa and the Middle East.

| the search | | formation A | formation B |
|---|---|---|---|
| **BGV** (exact integers) | templates whose result differs from the same computation in the clear | **0** | **0** |
| | the result's fingerprint (all its data) | `db134db7c1859c22` | `db134db7c1859c22` |
| | time | 39.9 s | 40.6 s |
| | the most memory a machine used | 1.7 GB | 1.7 GB |
| **CKKS** (approximate numbers) | scores farther than 10⁻⁴ from the clear ones | **0** | **0** |
| | the largest error | 1.19 × 10⁻⁵ | 1.19 × 10⁻⁵ |
| | the result's fingerprint (all its data) | `09c2bab8d6e95d3d` | `09c2bab8d6e95d3d` |
| | time | 428.5 s | 432.8 s |
| | the most memory a machine used | 9.7 GB | 9.7 GB |

**The same bits on two different sets of machines, of two makers, in 28 regions.** That holds for CKKS too, whose numbers are
approximate.

How to read a search log: `wrong_answers` (BGV) and `wrong_scores` (CKKS) count the templates whose encrypted result differs from
the clear computation's; `planted_answer` and `top_answer` are the planted template's result and the best one; `state fingerprint`
is the first 16 digits of the SHA-256 of all the program's data at the end; a line `the plan N MB; peak M MB` a machine is the
memory planned for it before the run and the most it used; `wall` is the run's whole time.

## How to check

- **The outputs are here.** Each model's folder has `outputs/token-ids.npy` (the 16 token ids) and `outputs/logits-series.csv`
  (one number a token, computed from all its logits). Their SHA-256 is the one in the header of every log of that model:
  `sha256sum logs/llm/*/outputs/*`.
- **The answer can be read** from the token ids with the model's public vocabulary (Qwen's `vocab.json`).
- **The time a token can be recomputed:** a log's seconds for the 16 tokens, divided by 16.

## What was changed in the logs

A machine's address is replaced by `machine-N`; the lines that name each array loaded from the model's files are left out; a
saved file is named without its folder. Each log's header says so. Nothing else is changed.

## Scope

These logs cover the models, the programs and the machines listed. The 235B's times are one run of each way; the 30B's are
three runs of each.

---

The idea, the architecture and the decisions of Tensyum are Cristiano Lima do Sacramento's.
