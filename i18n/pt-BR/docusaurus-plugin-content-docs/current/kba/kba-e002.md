---
title: "KBA-E002: O log do agente diz 'controller has no policy for this tenant'"
sidebar_position: 2
description: "É normal até existir uma política; salve qualquer uma e a mensagem some."
---

# O log do agente diz "controller has no policy for this tenant"

## Sintoma
`journalctl -u nexwall-agent` repete `policy fetch failed ... controller has no policy for this tenant`.

## Causa
A organização ainda não tem política, então não há nada a aplicar. O agente consulta a cada minuto e funciona normalmente nesse meio tempo; não há problema no computador.

## Solução
Abra **Políticas** e salve a política base ou uma política nomeada. A próxima consulta tem sucesso. Ativar a verificação de software em **Vulnerabilidades** também cria a política base.
