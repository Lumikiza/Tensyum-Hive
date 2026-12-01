# Tensyum-Hive

**A 117-billion-parameter language model on 8 standard processor machines. No GPU. 0.106 s a token. The same answer, bit for bit,
on every run and on processors of two makers.**

Tensyum-Hive runs large language models on the processors a datacenter already has: a model larger than any one machine is divided
among several, which work as one. It is built on **Tensyum**, a programming language and its compiler created by Cristiano Lima do
Sacramento (Lumikiza), in which every arithmetic operation is defined by the language itself, so the result does not depend on the
processor, its maker or how many machines share the work.

Versão em português: [README.pt-BR.md](README.pt-BR.md).

## In numbers

gpt-oss-120b, OpenAI's open model (117 billion parameters), whole, on 8 Microsoft Azure machines of 8 virtual cores and 64 GB
(AMD EPYC 9V74), 1 December 2026. Every number is a line of a log in this repository (*measured*).

| | |
|---|---|
| **0.106 s** | a token after the first: about 9.4 tokens a second, faster than a person reads |
| **no GPU** | 8 standard processor machines |
| **9.4 GB** | of the model on each machine, its experts in the 4 bits OpenAI published them in |
| **one SHA-256** | the same tokens and the same logits in every run; the same bits on 15 machines mixing AMD and Intel processors |
| **22 tokens/s** | the hive's total with 128 users at once, each user given the very bits it would get alone |
| **2.3×** | faster in one day of work on the same machines: 0.254 to 0.110 s a token over 16 tokens |

## Against the usual way

| | the usual way | Tensyum-Hive |
|---|---|---|
| the hardware for gpt-oss-120b | one GPU of 80 GB (OpenAI's announcement, August 2025: *published*) | 8 processor machines of 64 GB, no GPU (*measured*) |
| the same question on other hardware | the numbers of an answer may change with the hardware and with the batch it is computed in (*published*: "Defeating Nondeterminism in LLM Inference", Thinking Machines, 2025) | the same bits on AMD and Intel processors, and for a user alone or among 127 others (*measured*) |

What this gives: generative AI on hardware a company already knows how to run, with answers that can be reproduced and audited,
bit for bit, on another machine of another maker.

## The publications

Each publication's folder has a page with every number it gives, the log and the line it stands on, and the outputs to check.

| | result | where |
|---|---|---|
| 1 | **gpt-oss-120b on 8 processor machines, no GPU:** 0.106 s a token after the first; the same tokens and logits in every run; the same bits on 15 machines of AMD and Intel (1 December 2026) | [publications/1-117b-without-gpu/](publications/1-117b-without-gpu/) |
| 2 | **The same program, the same result bit for bit, on ten machines of four makers:** 41 programs of seven areas on six graphics cards (NVIDIA, AMD, Intel, Apple) and four processors (Intel, AMD, Arm) (the report of 28 November 2026) | [publications/2-ten-machines/](publications/2-ten-machines/) |
| 7 | **Up to 128 users at once:** 22 tokens a second in all on the same 8 machines, 2.5 times a single user's, each user with the bits of its question alone (1 December 2026) | [publications/7-users-at-once/](publications/7-users-at-once/) |

## The family

| | |
|---|---|
| [Tensyum-CFD](https://github.com/Lumikiza/Tensyum-CFD) | fluid dynamics with the same bits on any maker's card, and films the simulation renders itself |
| [Tensyum-Seismic](https://github.com/Lumikiza/Tensyum-Seismic) | seismic modelling and inversion, the same bits on NVIDIA and Apple, against Devito |
| [Tensyum-Crypt](https://github.com/Lumikiza/Tensyum-Crypt) | computing on encrypted data: search over a million encrypted templates, a 117B model reading encrypted documents |

## What this repository holds

The logs of runs, as the machines wrote them, and their outputs. No source code, no program, and nothing of how the language or its
compiler work. In the logs a machine's address is `machine-N`; the lines naming the arrays loaded, each channel's fingerprint and
the names of the program's arrays and steps are left out, as is a connection's notice as it closes; a saved file is named without
its folder. Each log's header says what was left out.

---

Author: Cristiano Lima do Sacramento.
