---
title: Políticas
sidebar_position: 4
description: La política base, las políticas con nombre con prioridades y destinos, las siete opciones de protección y lo que hace realmente cada una hoy.
---

# Políticas

Una política indica cómo deben protegerse los equipos. Cada opción de protección está en **off**, **monitor** (solo informar) o **enforce**.

## Cómo se combinan las políticas

- La **política base** se aplica a todos los equipos de la organización. Una opción de la política base puede **bloquearse**, de modo que ninguna
  otra política pueda cambiarla.
- Las **políticas con nombre** están en una lista ordenada. La prioridad 1 es la más alta. Una política se aplica a los equipos que **tiene como destino**: todos,
  un grupo, una unidad organizativa, una etiqueta, un equipo concreto, un usuario o un grupo de usuarios. Elija los destinos de la lista (busque y marque) en lugar de escribir nombres.
- Para un equipo se combinan la política base y todas las políticas que coinciden; gana la de mayor prioridad cuando discrepan, salvo que la política base haya bloqueado la opción.
- Abra un equipo y consulte su **política efectiva** para ver qué políticas coincidieron y cuáles se omitieron, y por qué.

![Políticas](@site/docs/guide/img/en-policies.png)

## Crear una política

Abra **Políticas**, elija **Nueva política**, póngale nombre, elija a quién se aplica y establezca las opciones de protección. Las categorías web y
las aplicaciones se eligen de listas con búsqueda.

![Editor de políticas](@site/docs/guide/img/en-policy-editor.png)

## Las opciones de protección

| Opción | Qué hace hoy |
|---|---|
| Firewall del equipo | Una lista de permitidos de entrada; el enlace con el Controller siempre se mantiene. Aplicar enforce sin una regla de permiso se rechaza al guardar. Las reglas de otros productos no se eliminan. |
| Control de dispositivos | Bloquea dispositivos de almacenamiento USB retirando su autorización en el kernel; se pueden listar los identificadores de proveedor y producto permitidos. |
| Protección web | En **enforce** el equipo responde "no such name" para los dominios listados (y sus subdominios), para comodines como `*.example.net` y para las **categorías** elegidas, mediante un pequeño filtro DNS que se ejecuta en el equipo. Todo lo demás se reenvía sin cambios a los servidores DNS que el equipo ya usaba. En Linux se mantienen también las reglas por dirección. En **monitor** solo genera un hallazgo. Consulte [Aplicar bloqueo](enforcement.md). |
| Firmas de malware (YARA) | Los programas y scripts nuevos y modificados en los lugares habituales se comprueban contra familias de malware conocidas. **Monitor** genera una alerta, **enforce** además mueve el archivo a cuarentena. Consulte [Análisis de malware](malware-scanning.md). |
| Control de aplicaciones | En **monitor** se informa de las aplicaciones y categorías elegidas cuando se inician. En **enforce** se rechazan al iniciarse, en Linux y en Windows. Se puede usar en su lugar una lista de permitidos de rutas o hashes. El bloqueo es por nombre de programa. Consulte [Aplicar bloqueo](enforcement.md). |
| Exclusiones | Los eventos de una ruta o proceso se descartan en el agente; las reglas de alerta pueden excluirse en el Controller. |
| Protección contra amenazas | Desactivar reglas, fijar una severidad mínima, elegir reglas para las que se solicita aislamiento (una persona sigue aprobando). |
| Antimanipulación | Una opción de firewall, USB o web modificada se restaura y se informa; un equipo que deja de informar genera una alerta a los cinco minutos. |

## Análisis de software

El análisis del software instalado en busca de vulnerabilidades conocidas se activa desde la página **Vulnerabilidades**; consulte [Software vulnerable](vulnerabilities.md).
