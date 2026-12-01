# Laudo de reprodutibilidade bit a bit: os mesmos programas Tensyum em dez máquinas de quatro fabricantes

**Cristiano Lima do Sacramento**, autor e criador · Lumikiza

28 de novembro de 2026 · versão 3

Cada afirmação leva uma destas marcas:

- **medido**: rodado nas máquinas listadas, com os arquivos de resultado em anexo;
- **por construção**: decorre de como o teste foi montado;
- **publicado**: dado de terceiros;
- **não testado**.

Este laudo diz o que foi rodado e o que saiu. Não descreve como a linguagem ou o seu compilador funcionam.

---

## 1. O que este laudo afirma

1. **Quarenta e um programas de sete áreas deram o mesmo resultado, bit a bit, em dez máquinas de quatro fabricantes**
   (*medido*): seis placas de vídeo (três NVIDIA, uma Intel, uma Apple e uma AMD) e quatro processadores (dois Intel, um AMD e um
   Arm). O resultado comparado é o SHA-256 de
   todos os dados de cada programa ao fim da execução.
2. **Um escoamento de 134 milhões de células (512³) gravou o mesmo arquivo de 10,2 GB, byte a byte, em seis máquinas de três
   fabricantes** (*medido*): três placas NVIDIA, uma placa AMD, um processador Intel e um processador AMD.
3. **A simulação inteira desse escoamento, 28.240 passos até 20 tempos convectivos, e um filme de 200 quadros a 256³, renderizado pelo
   próprio programa saíram idênticos numa placa NVIDIA e numa placa AMD** (*medido*).
4. Entre os 41 programas estão 13 de criptografia homomórfica e 2 de identificação biométrica cifrada. Os outros 26 são de
   ponto flutuante: sísmica, dinâmica dos fluidos, circuitos quânticos, redes neurais e programas gerais.

O escopo está na seção 7.

## 2. As máquinas

| | fabricante | máquina | tipo | onde |
|---|---|---|---|---|
| 1 | NVIDIA | GeForce RTX 4050 Laptop (6 GB) | placa de vídeo | notebook do autor |
| 2 | NVIDIA | Tesla T4 (15 GB) | placa de vídeo | Kaggle |
| 3 | NVIDIA | Tesla T4 (15 GB), a segunda da mesma máquina | placa de vídeo | Kaggle |
| 4 | Intel | UHD Graphics | placa de vídeo integrada | notebook do autor |
| 5 | Apple | M1 | placa de vídeo | Mac hospedado pelo GitHub |
| 6 | AMD | Radeon PRO V710 (fração com 8 GB) | placa de vídeo | Microsoft Azure, Texas |
| 7 | Intel | Core i7-13620H (16 núcleos lógicos) | processador | notebook do autor |
| 8 | Intel | Xeon a 2,00 GHz (4 núcleos) | processador | Kaggle |
| 9 | AMD | EPYC 9V74 (4 núcleos virtuais, 15 GB) | processador | Microsoft Azure, São Paulo, máquina confidencial |
| 10 | Apple (Arm) | M1 (3 núcleos, 7 GB) | processador | Mac hospedado pelo GitHub |

- A máquina 9 roda com a memória cifrada (AMD SEV-SNP). O relatório assinado pelo próprio processador foi conferido de fora,
  contra a cadeia de certificados que a AMD publica (*medido*; anexo `atestado/`). Ele prova que a máquina é
  confidencial.
- As máquinas 2, 3, 5, 6, 8, 9 e 10 são de terceiros (Kaggle, GitHub e Microsoft). Quem rodou e coletou foi o autor.

## 3. O método

- **Três binários**, todos compilados na máquina do autor:
  - Linux x86-64, revisão `e9a9cc780d9b`, SHA-256 `06839aabc388cda55aefbf8b1fa563d43e73ea4a7e71205909832d5b519e6b3d`: máquinas 1,
    2, 3, 4, 7, 8 e 9;
  - macOS arm64, mesma revisão, SHA-256 `9bc96b3b38b6a3ea09d00f39870b8b54e383042c9b4c92c86850400cadf8f27a`: máquinas 5 e 10;
  - Linux x86-64, revisão `d815bfb`, SHA-256 `078f45d4c34bb1b17bbb12b6442332ea7bff23a8010c599611cc2f205f28d1b2`: máquina 6. Nas
    máquinas 4 e 7 ele deu os mesmos estados do primeiro binário (*medido*: 42 de 42 e 41 de 41).
- **Os mesmos programas** em todas as máquinas. A tabela traz o começo do SHA-256 de cada um.
- **Cada programa roda guardando todos os seus dados até o fim.** O "estado" é o SHA-256 desses dados. Dois estados iguais
  significam que todos os números do programa são iguais, bit a bit.
- Os dados de entrada são gerados pelos próprios programas. Dois programas leem dados públicos (seção 5).
- Tamanhos reduzidos foram usados em quatro programas, iguais em todas as máquinas, para caberem no tempo de um processador.

## 4. Resultado: 42 programas, dez máquinas

**41 programas com o mesmo estado nas dez máquinas; o 42º igual nas seis placas; nenhuma diferença** (*medido*).

O 42º (`gemm`, uma camada densa) foi rodado nas seis placas.

`=` igual ao estado da linha · `–` não rodou · as colunas 1 a 10 são as máquinas da seção 2

| área | programa | hash do programa | estado (SHA-256) | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| redes | `attention` | `0793a7f0` | `954f29105357f95f…` | = | = | = | = | = | = | = | = | = | = |
| redes | `gemm` | `0fb484d1` | `fd6cf7217aee3ae6…` | = | = | = | = | = | = | – | – | – | – |
| redes | `one_canvas` | `650f701c` | `b9fcd52ab425ef8c…` | = | = | = | = | = | = | = | = | = | = |
| redes | `order` | `ea7a7004` | `6efcbdfa12ba7ae3…` | = | = | = | = | = | = | = | = | = | = |
| redes | `stacked` | `d8e8cdb8` | `126dcfb03d14cdbd…` | = | = | = | = | = | = | = | = | = | = |
| redes | `step` | `11c40a03` | `2f011e7beacc7577…` | = | = | = | = | = | = | = | = | = | = |
| redes | `transformer` | `4802bd34` | `077c29bd14e0c2ac…` | = | = | = | = | = | = | = | = | = | = |
| fluidos | `cfd_cavity` | `d55b6b5e` | `8afb5b7c2e99dc79…` | = | = | = | = | = | = | = | = | = | = |
| fluidos | `cfd_cavity3d` | `d90e3ec1` | `e484c013981e14eb…` | = | = | = | = | = | = | = | = | = | = |
| fluidos | `cfd_cavity_vec` | `e51595a7` | `d38b444f9f46f29f…` | = | = | = | = | = | = | = | = | = | = |
| fluidos | `cfd_d3q19` | `281c54e3` | `55bf2a67b2eab39a…` | = | = | = | = | = | = | = | = | = | = |
| fluidos | `cfd_tgv1600` | `8b0b9df0` | `9c31f8d30ba34a9f…` | = | = | = | = | = | = | = | = | = | = |
| fluidos | `cfd_tgv1600_fixed16` | `ee323753` | `1125bc148c95e8bd…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `bfv16k` | `ac214be7` | `0786b04725868061…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `bfv_max` | `c0ea58a9` | `aa20f877ce795048…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `bgv_batch` | `1a4b2f5a` | `930d7b15f45462f8…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `bgv_max` | `0ead6a82` | `8552dc2bf25ced44…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `bgv_mul` | `bee1a3ea` | `e7344a3adc58ff1e…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `camera` | `a4a7cc74` | `6864af7bd8758f71…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `ckks` | `dd845f08` | `752ce4ccfc2d6f9e…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `ckks_depth` | `4e2270b3` | `9492336f6e9e7dd6…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `fields` | `706c103d` | `5bdaeeae826f35db…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `ntt` | `345c0b4b` | `2a29426afa0731bf…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `pnns` | `65b1e5b7` | `2cae02690157e59b…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `psi` | `88d8bf7a` | `716f3c27535f05ba…` | = | = | = | = | = | = | = | = | = | = |
| criptografia | `rlwe` | `c7f0b9b4` | `eeae06eb64262b3d…` | = | = | = | = | = | = | = | = | = | = |
| biometria | `biometria` | `e8b8e6fe` | `4974dc5f37a547a2…` | = | = | = | = | = | = | = | = | = | = |
| biometria | `biometria_ckks` | `f7844ef3` | `f045c0a73471edd9…` | = | = | = | = | = | = | = | = | = | = |
| geral | `cascade` | `48479509` | `1b31915bc9ff4bf4…` | = | = | = | = | = | = | = | = | = | = |
| geral | `degradation` | `1997031c` | `1357f43dcc66944f…` | = | = | = | = | = | = | = | = | = | = |
| geral | `fire_montecarlo` | `486ed7f4` | `207acbfbeb93c8e5…` | = | = | = | = | = | = | = | = | = | = |
| geral | `heat` | `9cf04679` | `5c2614729f4616b2…` | = | = | = | = | = | = | = | = | = | = |
| geral | `heat_mx8` | `f4fbe53c` | `dfe3eb32bdddc960…` | = | = | = | = | = | = | = | = | = | = |
| geral | `spacetime4d` | `cd9a5792` | `33cd617d6a903300…` | = | = | = | = | = | = | = | = | = | = |
| geral | `spectrum_filter` | `d20fc59e` | `cda9a92fb8ec549a…` | = | = | = | = | = | = | = | = | = | = |
| quântica | `quantum_grover` | `3b6ca6db` | `5474ec19cfdeefb2…` | = | = | = | = | = | = | = | = | = | = |
| quântica | `quantum_qft` | `1411b2ec` | `23048ef2e993813f…` | = | = | = | = | = | = | = | = | = | = |
| sísmica | `mamute-case` | `5679f39e` | `b246cc2d299cc6c1…` | = | = | = | = | = | = | = | = | = | = |
| sísmica | `salt3d` | `214aa4a0` | `ee0105835b88faff…` | = | = | = | = | = | = | = | = | = | = |
| sísmica | `seismic2d` | `a06d9760` | `f98d06069fd9a5fb…` | = | = | = | = | = | = | = | = | = | = |
| sísmica | `seismic_gather` | `46beb7a5` | `63e0158f26a0605e…` | = | = | = | = | = | = | = | = | = | = |
| sísmica | `wave3d_exact` | `50cfb657` | `9d9678bbc0168bda…` | = | = | = | = | = | = | = | = | = | = |

Os SHAs completos estão no anexo `tabela.md`; a saída de cada máquina, em `anexos/`.

## 5. Dois programas com dados públicos

Rodaram nas dez máquinas (*medido*; anexo `dados/`).

| programa | dados | resultado |
|---|---|---|
| `credit` (decisão de crédito cifrada) | UCI, *default of credit card clients* | o mesmo estado nas dez |
| `zonal` (estatística por zona de um raster) | um raster de exemplo | o mesmo estado nas dez |

## 6. Um escoamento grande: o vórtice de Taylor-Green a Re = 1600

### 6.1 Cem passos de tempo

Comparam-se dois arquivos gravados pelo programa: a série de energia e o campo inteiro (*medido*; anexo `vortice/`).

| tamanho | arquivos idênticos em | milhões de células por segundo |
|---|---|---|
| 128³, precisão simples | as dez máquinas | Radeon 427 · RTX 379 · Intel UHD 360 · T4 248 · M1 placa 218 · i7 171 · EPYC 51 · Xeon 23 · M1 proc. 21 |
| 512³, populações em 16 bits (campo de 10,2 GB) | RTX 4050, as duas Tesla T4, Radeon V710, i7-13620H e EPYC 9V74 | T4 1.470 e 1.502 · Radeon 989 · RTX 474 · i7 89 · EPYC 23,5 |
| 512³, precisão simples (campo de 10,2 GB) | Tesla T4, i7-13620H e EPYC 9V74 | T4 1.139 · i7 143 · EPYC 43 |

- SHA-256 do campo a 512³ em 16 bits: `afa736b7b551878e25736fdf82ed1b9c14120f2735c5291933030a0c69f1f03f`.
- SHA-256 do campo a 512³ em precisão simples: `916c86f1bd9df715fc392718184ba85f561c49f6ea58af816da6d42cace82a8a`.
### 6.2 A simulação inteira, com o filme

**O filme do vórtice a 256³** (200 quadros de 1280 × 720, 14.200 passos de tempo, renderizados pelo próprio programa) tem o
mesmo SHA-256 na Radeon PRO V710 e na RTX 4050 (*medido*; anexo `vortice/completo-*.txt`):

`bc6601a0ee3742a6ab737a4067fd1adbf6e104393dcf683dc216b8644e7f9c92` (os três planos de cor, em sequência).

**A simulação completa a 512³** (28.240 passos de tempo, até 20 tempos convectivos, populações em 16 bits) gravou três arquivos
com o mesmo SHA-256 na RTX 4050 e na Radeon PRO V710 (*medido*; anexo `vortice/completo-*.txt`):

| arquivo | SHA-256 |
|---|---|
| a série da energia cinética (80 amostras) | `ed85ef479a8ab53d9e6cebe78befe5f6e8a5f022c60df260f24ce464812341ec` |
| a série da enstrofia | `1d11a1c4dbb9399760b5a058d1d3705a3f4a5878f237b0defd25019ef36d2b27` |
| a vorticidade numa face do cubo, ao fim | `ae46edc57d983443e0c1a5181974f178587eb1c9d7cef6ab8ae35d0a20ebe5f3` |

A Radeon levou 65 minutos; a RTX, 102.

## 7. Escopo

O laudo cobre os programas, os tamanhos e as máquinas listados nas tabelas, com os binários da seção 3.

## 8. Como conferir

- O arquivo `MANIFEST.sha256` lista o SHA-256 de cada anexo. O SHA-256 do próprio manifesto está na folha de assinatura.
- Com os binários e os programas, qualquer uma das máquinas listadas repete a tabela. O autor atende pedidos de verificação: o
  interessado escolhe os números de entrada e vê o SHA sair numa máquina que não é do autor, sem receber o binário.
- O atestado da máquina 9 pode ser conferido de novo com os três arquivos do anexo `atestado/` e a cadeia pública da AMD.

---

A ideia, a arquitetura e as decisões do Tensyum são de Cristiano Lima do Sacramento.
