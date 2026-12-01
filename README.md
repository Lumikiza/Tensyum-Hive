# Tensyum-Hive

**Tensyum-Hive** runs large language models on standard processor machines, with no GPU, and gives the same answer, bit for bit,
on any of them: a model larger than any one machine is divided among several, working as one. It is built on **Tensyum**, a
programming language and its compiler created by Cristiano Lima do Sacramento (Lumikiza).

This repository holds the **logs of runs**, as the machines wrote them, so that anyone can see what was run and what came out. It
holds no source code and no program, and does not describe how the language or its compiler work.

Versão em português: [README.pt-BR.md](README.pt-BR.md).

## The results

| | result | where |
|---|---|---|
| 1 | **gpt-oss-120b (117 billion parameters) on 8 processor machines, no GPU:** 0.106 s a token after the first; the same tokens and logits in every run; the same bits on 15 machines mixing AMD and Intel processors (1 December 2026) | [publications/1-117b-without-gpu/](publications/1-117b-without-gpu/) |
| 2 | **The same program, the same result bit for bit, on ten machines of four makers:** 41 programs of seven areas on six graphics cards (NVIDIA, AMD, Intel, Apple) and four processors (Intel, AMD, Arm); a flow of 134 million cells, the same 10.2 GB file on six machines of three makers (the report of 28 November 2026) | [publications/2-ten-machines/](publications/2-ten-machines/) |
| 3 | **An encrypted search over 1,048,576 biometric templates:** about 40 s on 14 processor machines, 0 wrong answers, the same result bit for bit on two formations of machines of two makers, in 28 regions of the world (30 November 2026) | [logs/encrypted-search/](logs/encrypted-search/) |

Each publication's folder has a page with every number it gives, the log and the line it stands on, and the outputs to check.

## The encrypted search

A server holds 1,048,576 biometric templates of 128 numbers, encrypted (BGV, exact integers), and receives one encrypted probe. It
computes the probe's score against every template **without decrypting anything**; only the key's holder can read the result.
One template is the probe's own, planted; the templates are synthetic, drawn by the program. The work is divided among 14
processor machines of Microsoft Azure (8 virtual cores and 32 GB each), started from a machine in São Paulo that holds no part of
it.

- **Formation A:** 9 AMD EPYC 9V74 and 5 Intel Xeon 8573C, in 14 regions of Asia, Oceania, Europe and the United States.
- **Formation B:** 14 Intel Xeon 8573C, in 14 other regions of the Americas, Europe, Asia, Africa and the Middle East.

| | formation A | formation B |
|---|---|---|
| templates whose result differs from the same computation in the clear | **0** | **0** |
| the result's fingerprint (all its data) | `db134db7c1859c22` | `db134db7c1859c22` |
| time | 39.9 s | 40.6 s |
| the most memory a machine used | 1.7 GB | 1.7 GB |

In a log, `wrong_answers` counts the templates whose encrypted result differs from the clear computation's; `planted_answer` and
`top_answer` are the planted template's result and the best one; `state fingerprint` is the first 16 digits of the SHA-256 of all
the program's data at the end; `wall` is the run's whole time.

## How to check

- Each publication's page names, for every number, the file and the line it is in, and how to recompute it.
- Each log's header gives the SHA-256 of its outputs and of its binary; `sha256sum` on the outputs gives the same.

## What was changed in the logs

A machine's address is replaced by `machine-N`; the lines that name each array loaded, each channel's fingerprint (the state's,
all of them in one, is kept) and the names of the program's arrays and steps are left out, as is a connection's notice as it
closes; a saved file is named without its folder. Each log's header says what was left out. Nothing else is changed.

---

Author: Cristiano Lima do Sacramento.
