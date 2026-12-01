# 7. Up to 128 users at once on the same 8 processor machines, each with its own bits

**Cristiano Lima do Sacramento** (Lumikiza) · the post of 22 December 2026 · [versão em português](README.pt-BR.md)

gpt-oss-120b (117 billion parameters) on the 8 processor machines of publication 1, serving several users in one pass, each with
its own conversation: its own question, its own cache, its own picks of experts. Users added in doubles until the total stopped
growing.

| users in one pass | each user's time a token | the hive's tokens a second | log |
|---|---|---|---|
| 1 | 0.112 s | 8.9 | `logs/users-1.txt` |
| 2 | 0.167 s | 11.9 | `logs/users-2.txt` |
| 4 | 0.282 s | 14.2 | `logs/users-4.txt` |
| 8 | 0.500 s | 16.0 | `logs/users-8.txt` |
| 16 | 0.928 s | 17.2 | `logs/users-16.txt` |
| 32 | 1.647 s | 19.4 | `logs/users-32.txt` |
| 64 | 3.132 s | 20.4 | `logs/users-64.txt` |
| **128** | 5.829 s | **22.0** | `logs/users-128.txt` |
| 256 | 11.355 s | 22.5 (2.7% more than 128: the test stops) | `logs/users-256.txt` |

| the post says | where it is | label |
|---|---|---|
| **the totals above, from 8.9 to 22.0 tokens a second, 2.5 times a single user's** | each log's machines' `turns:` lines: the median turn after the first (one token for every user); the hive's tokens a second, users over that time | measured |
| **from 128 to 256 users the total grows less than 3%** | `users-128.txt` and `users-256.txt` | measured |
| **each user more costs about 45 ms a pass** | the times above, from 64 to 256 users | measured |
| **each user gets exactly the answer it would get alone, the same bits** | user 0's question is publication 1's: in every log its logits' series has the SHA-256 `ff3a9b4b…`, publication 1's alone; with 1 user its ids are publication 1's `323f641e…` | measured |
| **every user its own answer** | `outputs/users-N-token-ids.npy`: each user's 16 ids (5 of its question, 11 written); 255 distinct answers of 256 | measured |

## The machines and the questions

The same 8 machines as publication 1 (Microsoft Azure `Standard_E8as_v6`, AMD EPYC 9V74, 8 virtual cores and 64 GB each, no GPU),
1 December 2026. User 0's question is "The capital of France is"; each other user's is 5 tokens of its own text (four public texts
and enwik8), so that each reads its own words and picks its own experts. Each log's header gives its binary.

---

Author: Cristiano Lima do Sacramento.
