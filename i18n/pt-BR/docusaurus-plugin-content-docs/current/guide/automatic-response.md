---
title: Resposta automática e o Response Desk
sidebar_position: 8
description: Deixe o Controller isolar um computador sozinho dentro dos limites que você define, comece em simulação e saiba o que é enviado e notificado por e-mail.
---

# Resposta automática e o Response Desk

O Nexwall Endpoint detecta e contém. A **resposta automática** permite que o Controller isole um computador sozinho quando
várias detecções diferentes disparam nele. Vem desativada por padrão.

## Resposta automática

Abra **Resposta**, seção **Resposta automática**.

| Opção | Significado |
|---|---|
| **Modo** | **Off** não faz nada. **Dry run** (simulação) registra o que teria acontecido e não altera nada. **Enforce** isola. |
| **Severidade mínima (4 a 6)** | Apenas detecções com esta severidade ou maior contam. |
| **Detecções diferentes necessárias** em **Dentro de (minutos)** | Corroboração: uma regra ruidosa não basta. |
| **Isolar por (minutos)** | Todo isolamento termina sozinho depois desse tempo. |
| **Máximo de isolamentos por hora**, **Máximo por computador por dia** | Limites de frequência. Uma decisão acima de um limite é registrada como retida por um limite. |
| **Somente estes ids de regra** | Vazio significa qualquer detecção. |
| **Nunca isolar estes computadores** | Ids de dispositivo sempre excluídos. |

Comece com **Dry run** por alguns dias e leia a lista de decisões abaixo das opções: cada linha mostra o computador, a
decisão (isolado, isolaria, retido por um limite, excluído) e o motivo. Mude para **Enforce** quando as decisões
forem as que você mesmo teria tomado.

Achados de software vulnerável, alertas de saúde e os registros que a Nexwall faz sobre suas próprias etapas de resposta nunca contam como
detecções. O isolamento mantém a conexão com o Controller, então você pode liberar o computador pelo console.

## Response Desk (assistente opcional)

O Response Desk é um serviço de assistente operado pela Nexwall. Em **Resposta**, escolha como ele funciona:

- **Off**: nada é enviado.
- **Recommend**: o assistente propõe um isolamento ou uma liberação e uma pessoa aprova no console.
- **Act**: as solicitações dentro dos seus limites são aprovadas sozinhas.

Quando ativo, o Controller envia as detecções de cada computador (regra, severidade, título, técnicas e ações de
resposta recentes). Nunca envia arquivos, comandos, usuários nem eventos, nem achados de vulnerabilidades. O assistente só pode
pedir um isolamento com limite de tempo ou uma liberação; seus limites continuam valendo e cada solicitação fica na
**Auditoria**. Desative-o a qualquer momento.

## E-mail sobre cada etapa

Os alertas e cada etapa de uma ação de resposta (solicitada, aprovada, rejeitada, cancelada, concluída, com falha) são enviados às suas
rotas de notificação (**Configurações**, **Rotas de notificação**). A mensagem informa a ação, o estado e quem a solicitou.
O motivo e o resultado ficam no console.

O operador do Controller define o relé de e-mail (veja [Relé de e-mail](install.md#relé-de-e-mail-operador)).
