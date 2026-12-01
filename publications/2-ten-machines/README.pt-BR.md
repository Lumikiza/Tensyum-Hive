# 2. O mesmo programa, o mesmo resultado bit a bit, em dez máquinas de quatro fabricantes

**Cristiano Lima do Sacramento** (Lumikiza) · a publicação de 3 de dezembro de 2026 · [English version](README.md)

O laudo de 28 de novembro de 2026 ([laudo-pt.md](laudo-pt.md), [report-en.md](report-en.md)) e os seus anexos: os arquivos de
resultado que cada máquina escreveu. Cada número da publicação está neles.

| a publicação diz | onde está | marca |
|---|---|---|
| **41 programas de sete áreas deram o mesmo resultado, bit a bit, nas 10 máquinas** | a seção 4 do laudo; o arquivo de cada máquina em `anexos/`: uma linha por programa, `NOME: ok, segundos, state SHA-256` | medido |
| **6 placas de vídeo (três NVIDIA, uma AMD, uma Intel e uma Apple) e 4 processadores (dois Intel, um AMD e um Arm)** | a seção 2 do laudo; a primeira linha de cada arquivo em `anexos/` diz a máquina | medido |
| **a conferência é o SHA-256 de todos os dados de cada programa ao fim da execução** | a seção 3 do laudo | por construção |
| as sete áreas: criptografia homomórfica, biometria cifrada, sísmica, dinâmica dos fluidos, circuitos quânticos, redes neurais e programas gerais | as seções 1 e 4 do laudo | medido |
| **um escoamento turbulento de 134 milhões de células (512³) gravou o mesmo arquivo de 10,2 GB, byte a byte, em seis máquinas de três fabricantes** | a seção 6.1 do laudo; `vortice/` | medido |
| **a simulação inteira, 28.240 passos, idêntica numa placa NVIDIA e numa AMD** | a seção 6.2 do laudo; `vortice/completo-rtx-4050.txt` e `vortice/completo-radeon-v710.txt` | medido |

## Como conferir

- Cada programa tem um só estado em todas as máquinas que o rodaram. Sobre todos os arquivos de `anexos/`, isto não imprime nada
  quando vale:

  ```
  cat anexos/*.txt | grep -oE '^[a-z0-9_-]+: ok, [0-9.]+ s, state [0-9a-f]+' | sed -E 's/, [0-9.]+ s//' | sort -u | cut -d: -f1 | uniq -d
  ```

  (o `gemm` rodou só nas seis placas, como o laudo diz.)
- `tabela-pt.md` dá o estado de cada programa e um `=` para cada máquina com o mesmo estado.
- `sha256sum -c MANIFEST.sha256` confere os arquivos dos anexos desta pasta.
- O atestado da máquina confidencial (a máquina 9) e a sua conferência estão em `atestado/`, com a cadeia pública de certificados
  da AMD.

## O que esta pasta tem, e o que não tem

O laudo e os arquivos de resultado que as máquinas escreveram. Nenhum código-fonte, nenhum programa e nada do compilador: um
programa aparece só pelo nome e pelos primeiros dígitos do SHA-256 do seu texto. A folha de assinatura do laudo não faz parte desta
pasta; o `MANIFEST.sha256` foi feito para ela.

---

Autor: Cristiano Lima do Sacramento.
