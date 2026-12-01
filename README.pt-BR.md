# Tensyum-Hive

**Tensyum-Hive** roda grandes modelos de linguagem em máquinas comuns de processador, sem GPU, e dá a mesma resposta, bit a bit, em
qualquer uma delas: um modelo maior que qualquer máquina é dividido entre várias, trabalhando como uma só. É construído sobre o
**Tensyum**, uma linguagem de programação e o seu compilador criados por Cristiano Lima do Sacramento (Lumikiza).

Este repositório guarda os **logs das rodadas**, como as máquinas os escreveram, para que qualquer pessoa veja o que foi rodado e
o que saiu. Não tem código-fonte nem programa, e não descreve como a linguagem ou o seu compilador funcionam.

English version: [README.md](README.md).

## Os resultados

| | resultado | onde |
|---|---|---|
| 1 | **gpt-oss-120b (117 bilhões de parâmetros) em 8 máquinas de processador, sem GPU:** 0,106 s por token depois do primeiro; os mesmos tokens e logits em todas as rodadas; os mesmos bits em 15 máquinas misturando processadores AMD e Intel (1º de dezembro de 2026) | [publications/1-117b-without-gpu/](publications/1-117b-without-gpu/README.pt-BR.md) |
| 2 | **O mesmo programa, o mesmo resultado bit a bit, em dez máquinas de quatro fabricantes:** 41 programas de sete áreas em seis placas de vídeo (NVIDIA, AMD, Intel, Apple) e quatro processadores (Intel, AMD, Arm); um escoamento de 134 milhões de células, o mesmo arquivo de 10,2 GB em seis máquinas de três fabricantes (o laudo de 28 de novembro de 2026) | [publications/2-ten-machines/](publications/2-ten-machines/README.pt-BR.md) |
| 3 | **Uma busca cifrada em 1.048.576 modelos biométricos:** cerca de 40 s em 14 máquinas de processador, 0 resposta errada, o mesmo resultado bit a bit em duas formações de máquinas de dois fabricantes, em 28 regiões do mundo (30 de novembro de 2026) | [logs/encrypted-search/](logs/encrypted-search/) |

A pasta de cada publicação tem uma página com cada número que ela dá, o log e a linha em que ele está, e as saídas para conferir.

## A busca cifrada

Um servidor guarda 1.048.576 modelos biométricos de 128 números, cifrados (BGV, inteiros exatos), e recebe uma consulta cifrada.
Ele calcula o escore da consulta contra cada modelo **sem decifrar nada**; só quem tem a chave lê o resultado. Um dos modelos é o
da própria consulta, plantado; os modelos são sintéticos, sorteados pelo programa. O trabalho é dividido entre 14 máquinas de
processador da Microsoft Azure (8 núcleos virtuais e 32 GB cada), a partir de uma máquina em São Paulo que não guarda parte dele.

- **Formação A:** 9 AMD EPYC 9V74 e 5 Intel Xeon 8573C, em 14 regiões da Ásia, Oceania, Europa e Estados Unidos.
- **Formação B:** 14 Intel Xeon 8573C, em 14 outras regiões das Américas, Europa, Ásia, África e Oriente Médio.

| | formação A | formação B |
|---|---|---|
| modelos cujo resultado difere da mesma conta em claro | **0** | **0** |
| a impressão digital do resultado (todos os seus dados) | `db134db7c1859c22` | `db134db7c1859c22` |
| tempo | 39,9 s | 40,6 s |
| a maior memória usada por uma máquina | 1,7 GB | 1,7 GB |

Num log, `wrong_answers` conta os modelos cujo resultado cifrado difere da conta em claro; `planted_answer` e `top_answer` são o
resultado do modelo plantado e o melhor; `state fingerprint` são os 16 primeiros dígitos do SHA-256 de todos os dados do programa
ao fim; `wall` é o tempo inteiro da rodada.

## Como conferir

- A página de cada publicação diz, para cada número, o arquivo e a linha em que ele está, e como recalculá-lo.
- O cabeçalho de cada log dá o SHA-256 das suas saídas e do seu binário; o `sha256sum` das saídas dá o mesmo.

## O que foi mudado nos logs

O endereço de uma máquina vira `machine-N`; ficam de fora as linhas que nomeiam cada arranjo carregado, a impressão digital de cada
canal (a do estado, que reúne todas, fica) e os nomes dos arranjos e passos do programa, assim como o aviso de uma conexão ao
fechar; um arquivo salvo aparece sem a sua pasta. O cabeçalho de cada log diz o que ficou de fora. Nada mais foi mudado.

---

Autor: Cristiano Lima do Sacramento.
