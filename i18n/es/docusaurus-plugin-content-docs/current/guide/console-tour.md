---
title: Recorrido por la consola
sidebar_position: 3
description: Cada página de la consola y para qué sirve, con capturas de pantalla.
---

# Recorrido por la consola

La consola tiene el mismo aspecto que el Portal de Socios y el Firewall Controller, en inglés, español, portugués e italiano, con un
tema claro y uno oscuro. Cada página tiene una descripción de una línea bajo su título.

## Panel

Salud de la flota (equipos conectados, desconectados, obsoletos), alertas abiertas por severidad, alertas en el tiempo, reglas principales y equipos más afectados,
y el panel **Software vulnerable**: cuántos equipos ejecutan software con vulnerabilidades conocidas y cuántos programas necesitan actualización.

![Panel](@site/docs/guide/img/en-dashboard.png)

## Dispositivos

Todos los equipos inscritos. Busque por nombre y abra uno para ver sus alertas, las opciones de protección y si cada una está en vigor, y
las acciones de respuesta.

![Dispositivos](@site/docs/guide/img/en-devices.png)
![Detalle del dispositivo](@site/docs/guide/img/en-device-detail.png)

## Alertas

Detecciones agrupadas por equipo y regla, con severidad, técnica MITRE ATT&CK y la fuente y licencia de la regla.
Reconozca, resuelva o reabra. Las vulnerabilidades graves del software instalado también generan alertas aquí.

![Alertas](@site/docs/guide/img/en-alerts.png)

## Vulnerabilidades

Los programas instalados con vulnerabilidades conocidas en toda la flota. Consulte [Software vulnerable](vulnerabilities.md).

![Vulnerabilidades](@site/docs/guide/img/en-vulnerabilities.png)

## Eventos

Busque todos los eventos que envían los agentes, por texto libre o por campo.

![Eventos](@site/docs/guide/img/en-events.png)

## Respuesta

Acciones sobre equipos (aislar, liberar, terminar un árbol de procesos, poner un archivo en cuarentena, recopilar) y sus aprobaciones.

![Respuesta](@site/docs/guide/img/en-response.png)

## Políticas

La política base y la lista ordenada de políticas con nombre. Consulte [Políticas](policies.md).

![Políticas](@site/docs/guide/img/en-policies.png)

## Directorio

Lo que ha entregado la sincronización de directorio: grupos, unidades organizativas, usuarios y los equipos que contienen. Consulte [Sincronización de directorio](directory.md).

![Directorio](@site/docs/guide/img/en-directory.png)

## Informes, Auditoría y Configuración

Los **Informes** producen un resumen de la flota, las alertas y la actividad de un período. La **Auditoría** es el registro a prueba de manipulación de lo que
hicieron los administradores, y puede verificarse. **Configuración** contiene los ajustes de respuesta y notificación.

![Informes](@site/docs/guide/img/en-reports.png)
![Auditoría](@site/docs/guide/img/en-audit.png)
![Configuración](@site/docs/guide/img/en-settings.png)
