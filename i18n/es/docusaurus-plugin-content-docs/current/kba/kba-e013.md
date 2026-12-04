---
title: "KBA-E013: Un programa no se bloquea aunque el control de aplicaciones está en modo enforce"
sidebar_position: 13
description: "El bloqueo es por nombre de programa y tiene algunas excepciones."
---

# Un programa no se bloquea aunque el control de aplicaciones está en modo enforce

## Síntoma
Un programa de la lista de denegación sigue iniciándose.

## Causa
- El estado del equipo es `MONITOR_ONLY` o `NON_COMPLIANT`; lea el motivo (por ejemplo: el kernel carece de eventos de permiso de fanotify, o falta `nx-blocked.exe` junto al agente en Windows).
- El programa fue renombrado. El bloqueo es por nombre.
- El programa está protegido y nunca se bloquea (el agente, intérpretes de comandos, servicios del sistema, administración remota).
- La política aún no ha llegado al equipo; compruebe el último contacto.

## Qué hacer
Corrija la causa indicada en el estado. Para copias renombradas, use en Linux una lista de permitidos por rutas o hashes.
