---
title: Aplicar bloqueo
sidebar_position: 5
description: Cómo bloquean el control de aplicaciones y la protección web en modo enforce, cómo cambiar con seguridad y qué no pueden hacer.
---

# Aplicar bloqueo

El control de aplicaciones y la protección web tienen tres modos: **off**, **monitor** y **enforce**. Los equipos empiezan en **monitor**:
informan de lo que bloquearían y no bloquean nada. No se bloquea nada hasta que usted, o el socio que gestiona el Controller,
establezca **enforce**.

## Cambiar con seguridad

1. Deje la opción en **monitor** unos días y lea los hallazgos y las alertas.
2. Agregue exclusiones o quite las entradas que eran legítimas.
3. Establezca **enforce** primero para un grupo de prueba (consulte [Políticas](policies.md)) y después para todos.
4. Abra la página de **salud** del equipo: cada opción muestra `COMPLIANT`, `NON_COMPLIANT` o `MONITOR_ONLY` con un motivo. Una opción
   que no puede aplicarse en un equipo lo dice; nunca se informa como aplicada cuando no lo está.

## Control de aplicaciones

| | Linux | Windows |
|---|---|---|
| Cómo se rechaza un inicio | El kernel consulta al agente antes de ejecutar un programa (fanotify) | Windows inicia `nx-blocked.exe` en su lugar (Image File Execution Options) |
| Lo que ve la persona | El programa no se inicia | Un mensaje indica que la política bloquea el programa |
| Lista de permitidos | Rutas y hashes SHA-256; todo lo demás se rechaza | No disponible en esta versión |
| Nunca se bloquea | El agente, intérpretes de comandos, servicios del sistema y herramientas de administración remota | El agente y los programas del sistema |

El bloqueo es por **nombre de programa**. Una copia renombrada se inicia y se informa como una aplicación nueva en modo monitor.

## Protección web

El agente ejecuta un pequeño filtro DNS en el equipo. En modo enforce, el DNS del equipo se envía a él. Los nombres de la lista (y sus
subdominios), los comodines y las categorías reciben "no such name"; toda otra consulta se reenvía sin cambios a los servidores DNS que el
equipo usaba antes. Desactivar la opción restaura el DNS del equipo.

- Las categorías se consultan en el Controller. Si la consulta no responde en unos 1,5 segundos, el nombre se permite y el
  estado lo indica.
- El filtro no ve el DNS cifrado (DoH/DoT) ni las conexiones a una dirección fija.
- Si el agente se detiene o se termina, el siguiente inicio elimina la redirección, de modo que el equipo no pierde el DNS.

Consulte también [KBA-E004](../kba/kba-e004.md), [KBA-E013](../kba/kba-e013.md) y [KBA-E014](../kba/kba-e014.md).
