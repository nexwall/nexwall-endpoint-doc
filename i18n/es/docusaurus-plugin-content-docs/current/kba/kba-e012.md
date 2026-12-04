---
title: "KBA-E012: El agente se queda sin memoria en una máquina virtual pequeña"
sidebar_position: 12
description: "El agente usa unos 40 MB; los sensores usan el resto."
---

# El agente se queda sin memoria en una máquina virtual pequeña

## Síntoma
Una máquina virtual con aproximadamente 1 GB de memoria se vuelve lenta tras iniciar el agente y sus sensores.

## Causa
El agente es pequeño, pero Falco y osquery consumen memoria cada uno, y el feed de avisos se carga para la comparación. En un equipo de 1 GB queda poco para el sistema.

## Solución
Asigne 2 GB al equipo, o ejecute un solo sensor (`NEXWALL_SENSORS=osquery`). Verifique con `ps -o rss,cmd -C nx-agent`.
