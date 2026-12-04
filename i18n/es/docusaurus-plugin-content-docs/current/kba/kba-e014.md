---
title: "KBA-E014: Un sitio web bloqueado sigue abriéndose"
sidebar_position: 14
description: "El bloqueo web es un filtro DNS; parte del tráfico no lo usa."
---

# Un sitio web bloqueado sigue abriéndose

## Síntoma
Un dominio o categoría en modo enforce sigue abriéndose en un navegador.

## Causa
- El navegador usa DNS cifrado (DoH/DoT) o un proxy, por lo que no se consulta el filtro DNS del equipo.
- La página ya estaba abierta o el nombre está en caché; espere a que caduque la caché o reinicie el navegador.
- El estado del equipo indica que el filtro no inició o que la consulta de categoría no respondió (el nombre se permite entonces a propósito).
- La opción sigue en **monitor**.

## Qué hacer
Revise el estado en la página de salud del dispositivo, desactive el DNS cifrado en los navegadores y mantenga la opción en enforce.
