---
title: Bloquear una categoría web para todos los equipos
sidebar_position: 3
description: Elija categorías de una lista en lugar de escribir dominios.
---

# Bloquear una categoría web para todos los equipos

1. Abra **Políticas** y elija **Nueva política**. Póngale nombre, por ejemplo *Equipos de oficina*.
2. En **Se aplica a** marque **Todos**.
3. En **Protección web** deje primero el modo **monitorizar**.
4. Busque en la lista de categorías (por ejemplo *juegos de azar*) y marque las que desee. Las categorías sin lista de dominios aparecen señaladas y no se pueden aplicar.
5. Guarde. Los equipos reciben la política en un minuto.
6. Después de unos días mire **Alertas** para ver qué se habría bloqueado. Luego cambie el modo a **aplicar** y guarde.

En modo aplicar, el equipo responde «no such name» para los dominios de la categoría, en Linux y Windows. Las categorías se consultan en el Controller; vea [Aplicar el bloqueo](../guide/enforcement.md) y KBA-E004.
