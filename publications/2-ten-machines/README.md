# 2. The same program, the same result bit for bit, on ten machines of four makers

**Cristiano Lima do Sacramento** (Lumikiza) · the post of 3 December 2026 · [versão em português](README.pt-BR.md)

The report of 28 November 2026 ([report-en.md](report-en.md), [laudo-pt.md](laudo-pt.md)) and its annexes: each machine's own
result files. Every number of the post is in them.

| the post says | where it is | label |
|---|---|---|
| **41 programs of seven areas gave the same result, bit for bit, on the 10 machines** | the report's section 4; each machine's file in `anexos/`: one line a program, `NAME: ok, seconds, state SHA-256` | measured |
| **6 graphics cards (three NVIDIA, one AMD, one Intel, one Apple) and 4 processors (two Intel, one AMD, one Arm)** | the report's section 2; the first line of each file in `anexos/` names its machine | measured |
| **the check is the SHA-256 of all of each program's data at the end of its run** | the report's section 3 | by construction |
| the seven areas: homomorphic encryption, encrypted biometrics, seismic, fluid dynamics, quantum circuits, neural networks and general programs | the report's sections 1 and 4 | measured |
| **a turbulent flow of 134 million cells (512³) wrote the same 10.2 GB file, byte for byte, on six machines of three makers** | the report's section 6.1; `vortice/` | measured |
| **the whole simulation, 28,240 steps, identical on an NVIDIA card and on an AMD card** | the report's section 6.2; `vortice/completo-rtx-4050.txt` and `vortice/completo-radeon-v710.txt` | measured |

## How to check

- Each program has one state on every machine that ran it. Over all the files of `anexos/`, this prints nothing when that holds:

  ```
  cat anexos/*.txt | grep -oE '^[a-z0-9_-]+: ok, [0-9.]+ s, state [0-9a-f]+' | sed -E 's/, [0-9.]+ s//' | sort -u | cut -d: -f1 | uniq -d
  ```

  (`gemm` ran on the six cards only, as the report says.)
- `tabela-en.md` gives each program's state and an `=` for each machine with that same state.
- `sha256sum -c MANIFEST.sha256` checks the annexes' files of this folder.
- The confidential machine's attestation (machine 9) and its check are in `atestado/`, with AMD's public certificate chain.

## What this folder holds, and what not

The report and the result files the machines wrote. No source code, no program and nothing of the compiler: a program appears
only by its name and the first digits of the SHA-256 of its text. The report's signature sheet is not part of this folder;
`MANIFEST.sha256` was made for it.

---

Author: Cristiano Lima do Sacramento.
