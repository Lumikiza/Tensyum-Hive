# Tensyum-Hive

**Tensyum** é uma linguagem de programação e o seu compilador, criados por Cristiano Sacramento (Lumikiza). **Tensyum-Hive** é o
Tensyum em várias máquinas de processador trabalhando como uma só, sem GPU: um programa maior que qualquer uma das máquinas é
dividido entre elas.

Este repositório guarda os **logs das rodadas**, como as máquinas os escreveram, para que qualquer pessoa veja o que foi rodado
e o que saiu. Não tem código-fonte e não descreve como a linguagem ou o seu compilador funcionam.

English version: [README.md](README.md).

## O que os logs mostram

| o que foi rodado | máquinas | resultado | logs |
|---|---|---|---|
| **Qwen3-235B-A22B**, inteiro: 470 GB de pesos em 16 bits | 8 máquinas de processador de 64 GB, sem GPU | **0,99 s por token** | [logs/llm/qwen3-235b/](logs/llm/qwen3-235b/) |
| **Qwen3-30B-A3B**, inteiro: cerca de 61 GB de pesos | as mesmas 8 máquinas | **0,33 s por token** (três rodadas) | [logs/llm/qwen3-30b/](logs/llm/qwen3-30b/) |
| **41 programas** de sete áreas | uma máquina de processador, sem GPU | o resultado de cada programa como um SHA-256 | [logs/programs/](logs/programs/) |

- **Nenhuma máquina guarda o modelo 235B sozinha.** Cada uma guarda um oitavo dele: 59,9 GB dos seus 64 GB.
- **As respostas.** Para "The capital of France is", o 235B escreveu "Paris. The capital of Italy is Rome. The capital" e o 30B
  escreveu "Paris. The capital of the United Kingdom is London."
- **Os mesmos bits em toda rodada.** As 3 rodadas do 235B têm um só SHA-256 para os ids dos tokens e um só para os logits. As 9
  rodadas do 30B também. Isso vale nos três modos em que as máquinas foram arranjadas (abaixo).

## As máquinas

- **Os modelos de linguagem:** Microsoft Azure, West US, um grupo de posicionamento por proximidade, 30 de novembro de 2026. 8
  máquinas `Standard_E8as_v6`, cada uma um AMD EPYC 9V74 com 8 núcleos virtuais e 64 GB. Sem GPU.
- **Os 41 programas:** o processador de um notebook, um Intel Core i7-13620H, 30 de novembro de 2026. Sem uso de GPU.

## Os modelos de linguagem: três modos, lado a lado

Cada modelo foi rodado de três modos nas mesmas 8 máquinas, com o mesmo binário, uma rodada depois da outra:

| arquivo | o modo |
|---|---|
| `hive` | **Tensyum-Hive:** as máquinas trocam dados diretamente entre si, uma a uma |
| `links-only` | para comparação: as máquinas trocam dados diretamente, sem o uso que a colmeia faz dos núcleos de cada máquina |
| `central` | para comparação: toda troca passa por uma das máquinas |

Segundos para os 16 tokens, contados depois que todas as máquinas carregaram a sua parte do modelo:

| o modo | Qwen3-30B-A3B, três rodadas | mediana, por token | Qwen3-235B-A22B, uma rodada | por token |
|---|---|---|---|---|
| **hive** | 5,284, 5,178, 5,289 | **0,330 s** | 15,775 | **0,99 s** |
| links-only | 6,217, 5,774, 5,710 | 0,361 s | 17,329 | 1,08 s |
| central | 5,844, 5,926, 6,482 | 0,370 s | 18,247 | 1,14 s |

"16 tokens" são os 5 tokens do prompt e 11 gerados, cada um com uma passagem pelo modelo inteiro. O tempo de carregar o modelo
do disco não está nesses números.

## Como ler o log de um modelo de linguagem

As linhas que começam com `#` foram acrescentadas aqui: elas dizem o que foi rodado. O resto é a saída da própria rodada, em
inglês.

| linha | o que diz |
|---|---|
| `device: split over …` | as máquinas da rodada: `proc:cpu` é a máquina 1, onde a rodada começou; `remote:machine-N:cpu` são as outras |
| `split: … computed X s, waited Y s` | uma linha por máquina: os segundos que ela calculou. O `waited` conta desde a carga dela, e por isso inclui a espera pela última máquina a carregar |
| `split: 28 joints …; a hop N µs` | as ligações diretas entre as 8 máquinas, uma para cada par, e o tempo que uma mensagem leva em uma delas |
| `split: the coordinator passed 0 bytes …` | nenhum dado de uma máquina passou por uma máquina no meio |
| `split: X s from the last band's load to the end` | **o tempo dos 16 tokens** |
| `split: … the plan N MB; peak M MB` | uma linha por máquina: a memória planejada para ela antes da rodada e o máximo que ela usou |

Num log, uma "band" é a parte de uma máquina na rodada.

## Como ler o log dos 41 programas

Uma linha por programa: o nome (a primeira palavra é a área), os segundos que levou, `state` (o SHA-256 de todos os dados do
programa no fim da rodada) e `program` (os 8 primeiros dígitos do SHA-256 do texto do programa). A linha abaixo traz as medidas
do próprio programa, quando ele as tem: a contagem de respostas erradas de uma busca cifrada, um erro, uma soma.

## Como conferir

- **As saídas estão aqui.** A pasta de cada modelo tem `outputs/token-ids.npy` (os 16 ids de token) e
  `outputs/logits-series.csv` (um número por token, calculado de todos os logits dele). O SHA-256 deles é o que está no
  cabeçalho de todo log daquele modelo: `sha256sum logs/llm/*/outputs/*`.
- **A resposta pode ser lida** dos ids de token com o vocabulário público do modelo (o `vocab.json` do Qwen).
- **O tempo por token pode ser recalculado:** os segundos de um log para os 16 tokens, divididos por 16.

## O que foi mudado nos logs

O endereço de uma máquina foi trocado por `machine-N`; as linhas que nomeiam cada array carregado dos arquivos do modelo foram
deixadas de fora; um arquivo salvo é nomeado sem a sua pasta. O cabeçalho de cada log diz isso. Nada mais foi mudado.

## Escopo

Estes logs cobrem os modelos, os programas e as máquinas listados. Os tempos do 235B são de uma rodada de cada modo; os do 30B,
de três rodadas de cada modo.

---

A ideia, a arquitetura e as decisões do Tensyum são de Cristiano Sacramento.
