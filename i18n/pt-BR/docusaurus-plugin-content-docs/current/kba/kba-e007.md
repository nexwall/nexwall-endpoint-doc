---
title: "KBA-E007: Um computador está isolado e não alcança a rede"
sidebar_position: 7
description: "Libere-o em Resposta; ele sempre alcança o Controller."
---

# Um computador está isolado e não alcança a rede

## Sintoma
Um computador perdeu o acesso à rede após uma ação de resposta.

## Causa
Alguém solicitou **isolate** e foi aprovado. O isolamento mantém apenas o vínculo com o Controller.

## Solução
Abra **Resposta**, localize a ação de isolamento e solicite **release**; depois aprove (um segundo administrador, se essa opção estiver ativa). O computador reconecta em um minuto. Se o Controller também não for alcançado, remova as regras no computador: Linux: `nft delete table inet nexwall_isolate`; Windows, remova o grupo de regras de firewall "Nexwall Isolate" com `Get-NetFirewallRule -Group "Nexwall Isolate" | Remove-NetFirewallRule`.
