# 7. Até 128 usuários ao mesmo tempo nas mesmas 8 máquinas de processador, cada um com os seus bits

**Cristiano Lima do Sacramento** (Lumikiza) · a publicação de 22 de dezembro de 2026 · [English version](README.md)

O gpt-oss-120b (117 bilhões de parâmetros) nas 8 máquinas de processador da publicação 1, atendendo vários usuários na mesma
passada, cada um com a sua conversa: a sua pergunta, o seu cache, os seus especialistas. Os usuários foram dobrados até o total parar
de crescer.

| usuários na passada | tempo por token de cada usuário | tokens por segundo da colmeia | log |
|---|---|---|---|
| 1 | 0,112 s | 8,9 | `logs/users-1.txt` |
| 2 | 0,167 s | 11,9 | `logs/users-2.txt` |
| 4 | 0,282 s | 14,2 | `logs/users-4.txt` |
| 8 | 0,500 s | 16,0 | `logs/users-8.txt` |
| 16 | 0,928 s | 17,2 | `logs/users-16.txt` |
| 32 | 1,647 s | 19,4 | `logs/users-32.txt` |
| 64 | 3,132 s | 20,4 | `logs/users-64.txt` |
| **128** | 5,829 s | **22,0** | `logs/users-128.txt` |
| 256 | 11,355 s | 22,5 (2,7% acima de 128: o teste para) | `logs/users-256.txt` |

| a publicação diz | onde está | marca |
|---|---|---|
| **os totais acima, de 8,9 a 22,0 tokens por segundo, 2,5 vezes o de um usuário sozinho** | as linhas `turns:` das máquinas de cada log: a mediana da volta depois da primeira (um token para cada usuário); os tokens por segundo da colmeia, usuários sobre esse tempo | medido |
| **de 128 para 256 usuários o total cresce menos de 3%** | `users-128.txt` e `users-256.txt` | medido |
| **cada usuário a mais custa cerca de 45 ms por passada** | os tempos acima, de 64 a 256 usuários | medido |
| **cada usuário recebe exatamente a resposta que receberia sozinho, os mesmos bits** | a pergunta do usuário 0 é a da publicação 1: em todos os logs a série dos seus logits tem o SHA-256 `ff3a9b4b…`, o da publicação 1 sozinha; com 1 usuário os ids são os `323f641e…` da publicação 1 | medido |
| **cada usuário com a sua resposta** | `outputs/users-N-token-ids.npy`: os 16 ids de cada usuário (5 da sua pergunta, 11 escritos); 255 respostas distintas em 256 | medido |

## As máquinas e as perguntas

As mesmas 8 máquinas da publicação 1 (Microsoft Azure `Standard_E8as_v6`, AMD EPYC 9V74, 8 núcleos virtuais e 64 GB cada, sem GPU),
1º de dezembro de 2026. A pergunta do usuário 0 é "The capital of France is"; a de cada outro usuário são 5 tokens do seu próprio
texto (quatro textos públicos e o enwik8), para que cada um leia as suas palavras e escolha os seus especialistas. O cabeçalho de
cada log dá o seu binário.

---

Autor: Cristiano Lima do Sacramento.
