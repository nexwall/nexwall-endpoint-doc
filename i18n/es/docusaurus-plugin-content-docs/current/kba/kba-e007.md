---
title: "KBA-E007: Un equipo está aislado y no alcanza la red"
sidebar_position: 7
description: "Libérelo desde Respuesta; siempre puede alcanzar el Controller."
---

# Un equipo está aislado y no alcanza la red

## Síntoma
Un equipo perdió el acceso a la red tras una acción de respuesta.

## Causa
Alguien solicitó **isolate** y fue aprobado. El aislamiento conserva solo el enlace con el Controller.

## Solución
Abra **Respuesta**, localice la acción de aislamiento y solicite **release**; luego apruébela (un segundo administrador, si esa opción está activa). El equipo se reconecta en un minuto. Si tampoco se alcanza el Controller, elimine las reglas en el equipo: Linux: `nft delete table inet nexwall_isolate`; Windows, elimine el grupo de reglas de firewall "Nexwall Isolate" con `Get-NetFirewallRule -Group "Nexwall Isolate" | Remove-NetFirewallRule`.
