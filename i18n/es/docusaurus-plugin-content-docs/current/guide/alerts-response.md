---
title: Alertas y respuesta
sidebar_position: 7
description: Alertas, notificaciones por correo y webhook, y acciones de respuesta que requieren aprobación.
---

# Alertas y respuesta

## Alertas

Una alerta agrupa los hallazgos de un equipo para una regla. Tiene una severidad, la técnica MITRE ATT&CK cuando la regla la tiene, y la **fuente y la licencia de la regla**.
Reconozca una alerta cuando la esté atendiendo, resuélvala al terminar y reábrala si vuelve.

![Alertas](@site/docs/guide/img/en-alerts.png)

## Notificaciones

Abra **Configuración**, **Rutas de notificación**, y agregue una ruta:

- **Correo**: la dirección del destinatario. El operador del Controller elige el relé de correo; usted solo elige quién recibe.
- **Webhook**: una dirección https. Cada entrega se firma con un secreto que se muestra una sola vez al crear la ruta (`X-Nexwall-Signature`).

Elija la severidad mínima que debe enviarse. También se envía cada paso de una acción de respuesta (solicitada, aprobada, exitosa, fallida); consulte [Respuesta automática](automatic-response.md). **Entregas recientes**, debajo de las rutas, muestra lo enviado y por qué falló una entrega.

![Configuración](@site/docs/guide/img/en-settings.png)

## Acciones de respuesta

Desde un equipo puede solicitar: **isolate** (aislarlo salvo del Controller), **release**, **kill a process tree** (terminar un árbol de procesos), **quarantine a file** (poner un archivo en cuarentena) y **collect** (recopilar información).
Las acciones destructivas necesitan la aprobación de un segundo administrador cuando **Require a second approver** está activo en Configuración. Cada solicitud y decisión queda en la **Auditoría**.

![Respuesta](@site/docs/guide/img/en-response.png)

El aislamiento en Windows no cubre ICMPv6 ni DHCP, y una regla de firewall creada por otro producto puede mantener un puerto abierto.
