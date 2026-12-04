---
title: Alertas e resposta
sidebar_position: 7
description: Alertas, notificações por e-mail e webhook, e ações de resposta que exigem aprovação.
---

# Alertas e resposta

## Alertas

Um alerta agrupa os achados de um computador para uma regra. Tem uma severidade, a técnica MITRE ATT&CK quando a regra a possui, e a **fonte e a licença da regra**.
Reconheça um alerta quando estiver tratando dele, resolva-o ao terminar e reabra-o se voltar.

![Alertas](@site/docs/guide/img/en-alerts.png)

## Notificações

Abra **Configurações**, **Rotas de notificação**, e adicione uma rota:

- **E-mail**: o endereço do destinatário. O operador do Controller escolhe o relé de e-mail; você escolhe apenas quem recebe.
- **Webhook**: um endereço https. Cada entrega é assinada com um segredo exibido uma única vez ao criar a rota (`X-Nexwall-Signature`).

Escolha a menor severidade que deve ser enviada. Cada etapa de uma ação de resposta (solicitada, aprovada, concluída, com falha) também é enviada; veja [Resposta automática](automatic-response.md). **Entregas recentes**, abaixo das rotas, mostra o que foi enviado e por que uma entrega falhou.

![Configurações](@site/docs/guide/img/en-settings.png)

## Ações de resposta

Em um computador você pode solicitar: **isolate** (isolá-lo, exceto do Controller), **release**, **kill a process tree** (encerrar uma árvore de processos), **quarantine a file** (colocar um arquivo em quarentena) e **collect** (coletar informações).
Ações destrutivas exigem a aprovação de um segundo administrador quando **Require a second approver** está ativo em Configurações. Cada solicitação e decisão fica na **Auditoria**.

![Resposta](@site/docs/guide/img/en-response.png)

O isolamento no Windows não cobre ICMPv6 nem DHCP, e uma regra de firewall criada por outro produto pode manter uma porta aberta.
