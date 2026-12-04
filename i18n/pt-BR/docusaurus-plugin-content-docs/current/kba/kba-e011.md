---
title: "KBA-E011: Coletar um pacote de diagnóstico para o suporte"
sidebar_position: 11
description: "Um comando no computador e outro no servidor; não inclui chaves nem tokens."
---

# Coletar um pacote de diagnóstico para o suporte

## Computador
Linux: `nx-agent diag` grava `nexwall-diag-<time>.tar.gz`. Windows: o serviço registra no Log de Eventos, origem `NexwallAgent`; exporte a última hora.

## Servidor
`nexwall-ctl diag` em um Controller próprio. Em um Controller hospedado, o parceiro ou o suporte podem ler os logs do serviço.

Envie o pacote com o horário do problema, o que você fez e o que esperava.
