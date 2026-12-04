---
title: "KBA-E013: Um programa não é bloqueado embora o controle de aplicativos esteja em modo enforce"
sidebar_position: 13
description: "O bloqueio é por nome de programa e tem algumas exceções."
---

# Um programa não é bloqueado embora o controle de aplicativos esteja em modo enforce

## Sintoma
Um programa da lista de negação ainda inicia.

## Causa
- O estado do computador é `MONITOR_ONLY` ou `NON_COMPLIANT`; leia o motivo (por exemplo: o kernel não tem eventos de permissão do fanotify, ou falta o `nx-blocked.exe` ao lado do agente no Windows).
- O programa foi renomeado. O bloqueio é por nome.
- O programa é protegido e nunca é bloqueado (o agente, shells, serviços do sistema, administração remota).
- A política ainda não chegou ao computador; verifique o último contato.

## O que fazer
Corrija a causa indicada no estado. Para cópias renomeadas, use no Linux uma lista de permissão por caminhos ou hashes.
