---
title: "KBA-E009: Regras de firewall permanecem após a desinstalação"
sidebar_position: 9
description: "Desative primeiro as opções e depois desinstale."
---

# Regras de firewall permanecem após a desinstalação

## Sintoma
Após remover o agente, permanecem regras do Firewall do Windows ou bloqueios de USB.

## Causa
O agente remove suas regras quando uma opção é desativada. A desinstalação não verifica se isso aconteceu.

## Solução
Coloque as opções de proteção em **off** no console e aguarde um minuto antes de desinstalar. Se restarem regras no Windows: `Get-NetFirewallRule -Group "Nexwall HostFW","Nexwall Web" | Remove-NetFirewallRule`. No Linux, apague as tabelas criadas pelo agente com `nft delete table inet nexwall_hostfw` e `nft delete table inet nexwall_web`; um dispositivo USB bloqueado volta a funcionar ao ser reconectado, ou com `echo 1 > /sys/bus/usb/devices/<device>/authorized`. Depois revogue o dispositivo no console.
