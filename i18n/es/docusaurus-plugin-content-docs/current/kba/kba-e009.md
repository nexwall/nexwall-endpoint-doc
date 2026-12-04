---
title: "KBA-E009: Las reglas de firewall permanecen tras desinstalar"
sidebar_position: 9
description: "Desactive primero las opciones y luego desinstale."
---

# Las reglas de firewall permanecen tras desinstalar

## Síntoma
Tras quitar el agente, permanecen reglas del Firewall de Windows o bloqueos USB.

## Causa
El agente elimina sus reglas cuando se desactiva una opción. Desinstalar no comprueba que esto haya ocurrido.

## Solución
Ponga las opciones de protección en **off** en la consola y espere un minuto antes de desinstalar. Si quedan reglas en Windows: `Get-NetFirewallRule -Group "Nexwall HostFW","Nexwall Web" | Remove-NetFirewallRule`. En Linux elimine las tablas que creó el agente con `nft delete table inet nexwall_hostfw` y `nft delete table inet nexwall_web`; un dispositivo USB que bloqueó vuelve a funcionar al conectarlo de nuevo, o con `echo 1 > /sys/bus/usb/devices/<device>/authorized`. Después revoque el dispositivo en la consola.
