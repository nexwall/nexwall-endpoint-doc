---
title: "KBA-E006: O agente recusa o feed de avisos"
sidebar_position: 6
description: "Um feed é recusado por inteiro se a assinatura, a idade, a validade ou o conteúdo falhar em uma verificação."
---

# O agente recusa o feed de avisos

## Sintoma
O log diz que o feed de avisos foi recusado, ou que o módulo de vulnerabilidades não está em conformidade.

## Causas
| Mensagem | Significado | Solução |
|---|---|---|
| signature does not verify | O feed não foi assinado pela chave em que o agente confia. | Forneça ao agente a chave pública correta (`NEXWALL_ADVISORY_KEY`) ou assine o feed novamente. Durante uma rotação de chaves, informe os dois identificadores. |
| feed is older than the one already in use | O número de sequência é menor que o usado antes. | Publique um feed com sequência maior. As sequências crescem a cada compilação. |
| feed has expired | O feed passou da validade (21 dias). | Recompile e publique. A causa habitual é uma tarefa de compilação parada. |
| invalid feed | Uma entrada está malformada. | Recompile; o gerador valida antes de assinar. |

Enquanto um feed é recusado, o anterior continua em uso e nenhum achado é encerrado.
