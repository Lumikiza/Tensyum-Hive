# Tensyum-Hive

**Um modelo de linguagem de 117 bilhões de parâmetros em 8 máquinas comuns de processador. Nenhuma GPU. 0,106 s por token. A mesma
resposta, bit a bit, em todas as rodadas e em processadores de dois fabricantes.**

O Tensyum-Hive roda grandes modelos de linguagem nos processadores que um datacenter já tem: um modelo maior que qualquer máquina é
dividido entre várias, que trabalham como uma só. É construído sobre o **Tensyum**, uma linguagem de programação e o seu compilador
criados por Cristiano Lima do Sacramento (Lumikiza), em que cada operação aritmética é definida pela própria linguagem; por isso o
resultado não depende do processador, do seu fabricante nem de quantas máquinas dividem o trabalho.

English version: [README.md](README.md).

## Em números

O gpt-oss-120b, o modelo aberto da OpenAI (117 bilhões de parâmetros), inteiro, em 8 máquinas da Microsoft Azure de 8 núcleos
virtuais e 64 GB (AMD EPYC 9V74), 1º de dezembro de 2026. Cada número é uma linha de um log deste repositório (*medido*).

| | |
|---|---|
| **0,106 s** | por token depois do primeiro: cerca de 9,4 tokens por segundo, mais rápido do que uma pessoa lê |
| **nenhuma GPU** | 8 máquinas comuns de processador |
| **9,4 GB** | do modelo em cada máquina, os especialistas nos 4 bits em que a OpenAI os publicou |
| **um SHA-256** | os mesmos tokens e os mesmos logits em todas as rodadas; os mesmos bits em 15 máquinas misturando processadores AMD e Intel |
| **22 tokens/s** | o total da colmeia com 128 usuários ao mesmo tempo, cada um recebendo os mesmos bits que receberia sozinho |
| **2,3×** | mais rápido em um dia de trabalho nas mesmas máquinas: de 0,254 para 0,110 s por token em 16 tokens |

## Contra o caminho usual

| | o caminho usual | Tensyum-Hive |
|---|---|---|
| o hardware do gpt-oss-120b | uma GPU de 80 GB (anúncio da OpenAI, agosto de 2025: *publicado*) | 8 máquinas de processador de 64 GB, sem GPU (*medido*) |
| a mesma pergunta em outro hardware | os números de uma resposta podem mudar com o hardware e com o lote em que ela é calculada (*publicado*: "Defeating Nondeterminism in LLM Inference", Thinking Machines, 2025) | os mesmos bits em processadores AMD e Intel, e para um usuário sozinho ou entre outros 127 (*medido*) |

O que isso dá: IA generativa em hardware que a empresa já sabe operar, com respostas que podem ser reproduzidas e auditadas, bit a bit,
em outra máquina de outro fabricante.

## As publicações

A pasta de cada publicação tem uma página com cada número que ela dá, o log e a linha em que ele está, e as saídas para conferir.

| | resultado | onde |
|---|---|---|
| 1 | **gpt-oss-120b em 8 máquinas de processador, sem GPU:** 0,106 s por token depois do primeiro; os mesmos tokens e logits em todas as rodadas; os mesmos bits em 15 máquinas AMD e Intel (1º de dezembro de 2026) | [publications/1-117b-without-gpu/](publications/1-117b-without-gpu/README.pt-BR.md) |
| 2 | **O mesmo programa, o mesmo resultado bit a bit, em dez máquinas de quatro fabricantes:** 41 programas de sete áreas em seis placas de vídeo (NVIDIA, AMD, Intel, Apple) e quatro processadores (Intel, AMD, Arm) (o laudo de 28 de novembro de 2026) | [publications/2-ten-machines/](publications/2-ten-machines/README.pt-BR.md) |
| 7 | **Até 128 usuários ao mesmo tempo:** 22 tokens por segundo no total nas mesmas 8 máquinas, 2,5 vezes o de um usuário sozinho, cada usuário com os bits da sua pergunta sozinha (1º de dezembro de 2026) | [publications/7-users-at-once/](publications/7-users-at-once/README.pt-BR.md) |

## A família

| | |
|---|---|
| [Tensyum-CFD](https://github.com/Lumikiza/Tensyum-CFD) | dinâmica dos fluidos com os mesmos bits em placas de qualquer fabricante, e filmes que a própria simulação renderiza |
| [Tensyum-Seismic](https://github.com/Lumikiza/Tensyum-Seismic) | modelagem e inversão sísmica, os mesmos bits na NVIDIA e na Apple, contra o Devito |
| [Tensyum-Crypt](https://github.com/Lumikiza/Tensyum-Crypt) | cálculo sobre dados cifrados: busca em um milhão de modelos cifrados, um modelo de 117B lendo documentos cifrados |

## O que este repositório guarda

Os logs das rodadas, como as máquinas os escreveram, e as suas saídas. Nenhum código-fonte, nenhum programa e nada de como a
linguagem ou o seu compilador funcionam. Nos logs o endereço de uma máquina vira `machine-N`; ficam de fora as linhas que nomeiam os
arranjos carregados, a impressão digital de cada canal e os nomes dos arranjos e passos do programa, assim como o aviso de uma conexão
ao fechar; um arquivo salvo aparece sem a sua pasta. O cabeçalho de cada log diz o que ficou de fora.

---

Autor: Cristiano Lima do Sacramento.
