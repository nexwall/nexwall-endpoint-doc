---
title: "KBA-E012: O agente fica sem memória em uma máquina virtual pequena"
sidebar_position: 12
description: "O agente usa cerca de 40 MB; os sensores usam o restante."
---

# O agente fica sem memória em uma máquina virtual pequena

## Sintoma
Uma máquina virtual com cerca de 1 GB de memória fica lenta depois que o agente e seus sensores iniciam.

## Causa
O agente é pequeno, mas o Falco e o osquery consomem memória cada um, e o feed de avisos é carregado para a comparação. Em um computador de 1 GB sobra pouco para o sistema.

## Solução
Dê 2 GB ao computador ou execute apenas um sensor (`NEXWALL_SENSORS=osquery`). Verifique com `ps -o rss,cmd -C nx-agent`.
