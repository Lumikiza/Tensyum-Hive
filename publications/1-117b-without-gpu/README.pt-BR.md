# 1. Um modelo de 117 bilhões de parâmetros só em processadores, os mesmos bits em todas as rodadas

**Cristiano Lima do Sacramento** (Lumikiza) · a publicação de 1º de dezembro de 2026 · [English version](README.md)

O gpt-oss-120b, o modelo aberto da OpenAI (117 bilhões de parâmetros, 128 especialistas por camada), rodado inteiro em 8 máquinas
de processador, sem GPU, pelo Tensyum-Hive; e o gpt-oss-20b (21 bilhões de parâmetros) em 1 a 8 dessas máquinas e num notebook.
Cada número da publicação é uma linha de um log desta pasta. Uma velocidade em tokens por segundo é um sobre o tempo por token
depois do primeiro.

| a publicação diz | onde está | marca |
|---|---|---|
| **0,106 s por token depois do primeiro** | `logs/1-december/run-1.txt` a `run-3.txt`: a linha `turns: ... then ... s a turn (the median of 14 ...)` de cada máquina; as medianas das oito máquinas vão de 105,2 a 106,6 ms, e a mediana delas é 105,4, 106,3 e 106,1 ms nas três rodadas | medido |
| **0,110 s por token nos 16 tokens** | os mesmos logs: `1.743 s`, `1.757 s` e `1.752 s from the last band's load to the end`; a mediana, 1,752 s, dividida por 16 | medido |
| na mesma manhã, o binário de antes da última mudança do dia: 0,123 s | `logs/1-december/before-change-1.txt` a `-3`: 1,964, 1,971 e 1,989 s para os 16 tokens | medido |
| **na véspera, nas mesmas 8 máquinas: 0,254 s** | `logs/30-november/8-machines.txt`: 4,069 s para os 16 tokens | medido |
| **os mesmos tokens e logits em todas as rodadas, conferidos por SHA-256** | o cabeçalho de cada log: os ids dos tokens `323f641e…` nas oito rodadas; os logits `ff3a9b4b…` nas seis de 1º de dezembro | medido |
| **os mesmos bits em 15 máquinas misturando processadores AMD e Intel** | `logs/30-november/15-machines.txt`: os ids e os logits de `8-machines.txt`, bit a bit | medido |
| **cada máquina guarda cerca de 9,4 GB do modelo** | a linha `the plan 9348 MB` de cada máquina nos logs de 1º de dezembro (30.235 MB em 30 de novembro, abaixo) | medido |
| o caminho usual: uma GPU de 80 GB | o anúncio do gpt-oss pela OpenAI (agosto de 2025): o gpt-oss-120b "roda de forma eficiente numa única GPU de 80 GB" | publicado |
| **gpt-oss-120b: 9,4 tokens por segundo nas 8 máquinas** | um sobre 0,106 s, o tempo por token depois do primeiro acima | por construção |
| **gpt-oss-20b: 7,6 tokens por segundo numa máquina, 11,4 nas 8** | `logs/1-december/20b/1-machines-1.txt` a `-3` (0,138, 0,130, 0,132 s por token depois do primeiro: a mediana 0,132) e `8-machines-1.txt` a `-3` (0,088, 0,085, 0,092: a mediana 0,088); em 2 máquinas 9,1 e em 4 10,5 (`2-machines-*`, `4-machines-*`) | medido |
| **gpt-oss-20b num notebook de 32 GB: 5,3 tokens por segundo** | `logs/1-december/20b/laptop-1.txt` a `-3`: 0,137, 0,188 e 0,189 s por token depois do primeiro, a mediana 0,188 (a primeira rodada antes de o notebook esquentar); o pico de memória 15,7 GB | medido |
| **128 usuários ao mesmo tempo nas 8 máquinas: 30 tokens por segundo no total com o 20b, 22 com o 120b** | `logs/1-december/20b/users-128.txt` (29,9; de 1 a 256 usuários em `users-*.txt`, 256 somando menos de 5%); o 120b: publicação 7 | medido |
| **os bits do 20b iguais nas máquinas AMD e num notebook Intel** | `outputs/20b-token-ids.npy` (`923df607…`) e `outputs/20b-logits-series.csv` (`85cc0c31…`): os mesmos em todos os logs de um usuário do 20b, os das máquinas e os do notebook | medido |

## A pergunta e a resposta

O prompt é "The capital of France is" (5 tokens). O modelo escreveu " Paris.\n\nGreat! If you have any more questions" (11
tokens). Os 16 ids dos tokens estão em `outputs/token-ids.npy`; voltam a esse texto com o vocabulário do próprio modelo
(`tokenizer.json` de `openai/gpt-oss-120b` no Hugging Face). O gpt-oss-20b, com o mesmo prompt, escreveu " Paris.\"\n    # Test with a
non-existent article\n" (`outputs/20b-token-ids.npy`).

## As máquinas

- **1º de dezembro de 2026:** Microsoft Azure, West US, um grupo de posicionamento: 8 máquinas `Standard_E8as_v6`, cada uma com um
  AMD EPYC 9V74 de 8 núcleos virtuais e 64 GB. Sem GPU. As seis rodadas alternam dois binários nas mesmas máquinas, com minutos
  de diferença: o de antes da última mudança do dia no motor e o de depois, três vezes cada.
- **30 de novembro de 2026:** as mesmas 8 máquinas; depois uma formação de 15: essas 8, uma máquina AMD EPYC 9V45 e seis máquinas
  Intel Xeon 8573C, cada uma com 8 núcleos virtuais e 64 GB. Sem GPU.
- O cabeçalho de cada log dá o SHA-256 do seu binário.

## Como conferir

- `sha256sum outputs/*` dá os SHA-256 que os cabeçalhos dos logs citam.
- O tempo por token: os segundos de um log para os 16 tokens, divididos por 16; ou a mediana de cada máquina na sua linha `turns:`.
- A resposta: os ids dos tokens lidos com o vocabulário do modelo.

## Por que os logits de 30 de novembro têm outros bits

Em 30 de novembro os pesos dos especialistas eram ampliados, em cada máquina, dos 4 bits em que a OpenAI os publicou para 16 bits
(30.235 MB por máquina). Desde 1º de dezembro eles ficam nos 4 bits publicados, e o produto de cada especialista é uma soma exata de
inteiros (9.348 MB por máquina). Os ids dos tokens são os mesmos; os últimos bits dos logits não (`outputs/logits-series-30-november.csv`).
As rodadas de cada dia concordam entre si, bit a bit, e as 15 máquinas de dois fabricantes concordam com as 8.

## O que foi mudado nos logs

O endereço de uma máquina vira `machine-N`; ficam de fora as linhas que nomeiam cada arranjo carregado, a impressão digital de cada
canal (a do estado, que reúne todas, fica), os nomes que a linha do corte lista e o aviso de uma conexão ao fechar (não é linha
da rodada); um arquivo salvo aparece sem a sua pasta. O
cabeçalho de cada log diz o que ficou de fora. Nada mais foi mudado.

---

Autor: Cristiano Lima do Sacramento.
