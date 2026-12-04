---
title: "KBA-E002: El registro del agente dice 'controller has no policy for this tenant'"
sidebar_position: 2
description: "Es normal hasta que exista una política; guarde cualquiera y desaparece."
---

# El registro del agente dice "controller has no policy for this tenant"

## Síntoma
`journalctl -u nexwall-agent` repite `policy fetch failed ... controller has no policy for this tenant`.

## Causa
La organización aún no tiene política, así que no hay nada que aplicar. El agente consulta cada minuto y funciona con normalidad mientras tanto; el equipo no tiene ningún problema.

## Solución
Abra **Políticas** y guarde la política base o una política con nombre. La siguiente consulta tiene éxito. Activar el análisis de software en **Vulnerabilidades** también crea la política base.
