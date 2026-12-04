---
title: Bloquear uma categoria web para todos os computadores
sidebar_position: 3
description: Escolha categorias em uma lista em vez de digitar domínios.
---

# Bloquear uma categoria web para todos os computadores

1. Abra **Políticas** e escolha **Nova política**. Dê um nome, por exemplo *Computadores do escritório*.
2. Em **Aplica-se a** marque **Todos**.
3. Em **Proteção web** deixe primeiro o modo **monitorar**.
4. Pesquise na lista de categorias (por exemplo *jogos de azar*) e marque as desejadas. Categorias sem lista de domínios aparecem sinalizadas e não podem ser aplicadas.
5. Salve. Os computadores recebem a política em até um minuto.
6. Depois de alguns dias veja **Alertas** para saber o que teria sido bloqueado. Então mude o modo para **aplicar** e salve.

No modo aplicar, o computador responde «no such name» para os domínios da categoria, no Linux e no Windows. As categorias são consultadas no Controller; veja [Aplicar o bloqueio](../guide/enforcement.md) e a KBA-E004.
