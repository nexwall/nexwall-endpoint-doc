---
title: Tour pelo console
sidebar_position: 3
description: Cada página do console e para que serve, com capturas de tela.
---

# Tour pelo console

O console tem a mesma aparência do Portal de Parceiros e do Firewall Controller, em inglês, espanhol, português e italiano, com um
tema claro e um escuro. Cada página tem uma descrição de uma linha sob o título.

## Painel

Saúde da frota (computadores online, offline, desatualizados), alertas abertos por severidade, alertas ao longo do tempo, principais regras e computadores mais afetados,
e o painel **Software vulnerável**: quantos computadores executam software com vulnerabilidades conhecidas e quantos programas precisam de atualização.

![Painel](@site/docs/guide/img/en-dashboard.png)

## Dispositivos

Todos os computadores inscritos. Pesquise por nome e abra um para ver seus alertas, as opções de proteção e se cada uma está em vigor, e
as ações de resposta.

![Dispositivos](@site/docs/guide/img/en-devices.png)
![Detalhe do dispositivo](@site/docs/guide/img/en-device-detail.png)

## Alertas

Detecções agrupadas por computador e regra, com severidade, técnica MITRE ATT&CK e a fonte e licença da regra.
Reconheça, resolva ou reabra. Vulnerabilidades graves em software instalado também geram alertas aqui.

![Alertas](@site/docs/guide/img/en-alerts.png)

## Vulnerabilidades

Os programas instalados com vulnerabilidades conhecidas em toda a frota. Veja [Software vulnerável](vulnerabilities.md).

![Vulnerabilidades](@site/docs/guide/img/en-vulnerabilities.png)

## Eventos

Pesquise todos os eventos enviados pelos agentes, por texto livre ou por campo.

![Eventos](@site/docs/guide/img/en-events.png)

## Resposta

Ações em computadores (isolar, liberar, encerrar uma árvore de processos, colocar um arquivo em quarentena, coletar) e suas aprovações.

![Resposta](@site/docs/guide/img/en-response.png)

## Políticas

A política base e a lista ordenada de políticas nomeadas. Veja [Políticas](policies.md).

![Políticas](@site/docs/guide/img/en-policies.png)

## Diretório

O que a sincronização de diretório entregou: grupos, unidades organizacionais, usuários e os computadores que contêm. Veja [Sincronização de diretório](directory.md).

![Diretório](@site/docs/guide/img/en-directory.png)

## Relatórios, Auditoria e Configurações

Os **Relatórios** produzem um resumo da frota, dos alertas e da atividade de um período. A **Auditoria** é o registro à prova de adulteração do que os
administradores fizeram, e pode ser verificada. **Configurações** reúne os ajustes de resposta e notificação.

![Relatórios](@site/docs/guide/img/en-reports.png)
![Auditoria](@site/docs/guide/img/en-audit.png)
![Configurações](@site/docs/guide/img/en-settings.png)
