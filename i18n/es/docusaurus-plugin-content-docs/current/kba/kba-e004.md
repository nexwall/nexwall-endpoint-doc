---
title: "KBA-E004: Una regla de categoría web no bloquea nada en un equipo Linux"
sidebar_position: 4
description: "El bloqueo por categorías en Linux requiere la política en modo enforce y un Controller accesible."
---

# Una regla de categoría web no bloquea nada en un equipo Linux

## Síntoma
Una política con categorías web no muestra hallazgos ni bloquea nada en un equipo Linux.

## Causa
Revise el estado de protección del equipo en la consola (salud del dispositivo):

- El modo es **monitor**. Monitor solo informa; cambie **Protección web** a **enforce** para bloquear (consulte [Aplicar bloqueo](../guide/enforcement.md)).
- El estado indica que no se pudo alcanzar el servicio de categorías. Las categorías se consultan en el Controller cuando se pide un nombre. Si la consulta no responde en unos 1,5 segundos, el nombre se permite (fail open) y el estado lo indica. Revise la ruta de red hacia el Controller.
- El estado indica que el filtro DNS local no pudo iniciar, por ejemplo porque otro programa ya usa el puerto. El texto del estado da el motivo.
- El navegador usa DNS cifrado (DoH/DoT), que el filtro no ve. Desactívelo en el navegador o bloquéelo con un firewall.

## Qué hacer
Corrija la causa que muestra el estado. Las versiones candidatas anteriores no tenían fuente DNS en Linux; el filtro DNS local la sustituye.
