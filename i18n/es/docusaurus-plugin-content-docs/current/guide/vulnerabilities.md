---
title: Software vulnerable
sidebar_position: 5
description: Cómo encuentra Nexwall Endpoint los programas instalados con vulnerabilidades conocidas, cómo se genera y entrega el feed de avisos, y cómo leer y actuar sobre los resultados.
---

# Software vulnerable

:::tip Una función para recordar
Nexwall Endpoint mantiene un **inventario de cada programa instalado en cada equipo, con su versión**, y lo compara con una lista
actualizada continuamente de vulnerabilidades conocidas. Usted ve, en una página y en el panel, **cuántos equipos están afectados y
qué programas necesitan actualización**, y puede recibir un correo cuando aparece una vulnerabilidad grave. Nexwall también publica la propia lista
como un sitio web público para socios y clientes.
:::

## Qué se recopila

El agente lee el software instalado, sin analizar archivos ni la red:

| Plataforma | Fuente del inventario |
|---|---|
| Linux | La base de datos de paquetes: dpkg, apk o RPM. |
| Windows | Los programas registrados para todo el equipo (64 y 32 bits). Se omiten actualizaciones, revisiones y componentes ocultos del sistema; no se leen los programas instalados para un solo usuario. |
| macOS | Los paquetes de aplicaciones en `/Applications` y `/System/Applications`. |

El inventario se compara en el propio equipo con un feed de avisos firmado. Solo los hallazgos salen del equipo.

## El feed de avisos

Un feed es una lista firmada de vulnerabilidades, cada una con el paquete afectado, la versión de la distribución y la **primera versión que la corrige**.
Nexwall lo genera cada seis horas a partir del **Debian Security Tracker**, los **Ubuntu Security Notices** y el **catálogo CISA de vulnerabilidades explotadas activamente**,
y lo califica con el **Exploit Prediction Scoring System** (EPSS). El resultado es:

- **Crítica**: se sabe que los atacantes la explotan ahora.
- **Alta**: el tracker la califica como alta, o la puntuación de predicción indica que la explotación es probable (50 % o más).
- **Media**: el tracker la califica como media o no la ha evaluado, y existe una actualización de seguridad.

El feed contiene correcciones publicadas como actualizaciones de seguridad después de una versión de la distribución, y vulnerabilidades sin corregir que están calificadas
o se explotan. Las correcciones ya incluidas en la versión no se listan, porque toda instalación las tiene.

El agente confía en un feed solo si su firma se verifica con una clave que se le entregó, no es más antiguo que el que ya usa, no ha
caducado y cada entrada está bien formada. Un feed que falla cualquier comprobación se rechaza por completo y se conserva el anterior; un equipo nunca informa
"no vulnerable" porque un feed esté dañado.

## Activarlo

Abra **Vulnerabilidades** y elija **Turn on software scanning**. Esto activa las opciones `vuln.scan` e `inventory.device` en la
política base. Los primeros resultados llegan en unos minutos, y después cada vez que cambia el software o el feed.

![Vulnerabilidades](@site/docs/guide/img/en-vulnerabilities.png)

En los equipos, el agente necesita la clave que firma el feed (`NEXWALL_ADVISORY_KEY` en `agent.conf`, o la propiedad del instalador
`NEXWALL_ADVISORY_KEY_FILE` en Windows). Con la clave de actualización también configurada, el feed se recibe por el canal de actualización y no requiere más acciones.

## Leer la página

- **Endpoints affected**: equipos con al menos un programa vulnerable.
- **Software to update**: programas y versiones distintos que necesitan una corrección.
- **Advisories**: cuántos, y cuántos no tienen corrección publicada.
- **Exploited in the wild**: los que hay que atender primero.

La tabla de avisos está ordenada por urgencia: primero los explotados, luego la severidad y luego el número de equipos. La tabla de software lista cada
programa y versión, la versión que lo corrige y el número de equipos. Las mismas cifras aparecen en el **Panel**.

## Alertas y correo

Un hallazgo **alto, crítico o explotado** también genera una alerta para ese equipo y aviso, por lo que aparece en **Alertas** y se envía a
las rutas de notificación de la organización (consulte [Alertas y respuesta](alerts-response.md)). La alerta se resuelve sola cuando el programa se actualiza o se elimina.
Los hallazgos medios aparecen en la página Vulnerabilidades y en el panel sin alerta.

## El sitio web público de avisos

La misma lista se publica como un sitio web en el que cualquiera puede buscar por CVE, paquete o texto, filtrando por severidad, versión (Debian o Ubuntu) o "explotado".
Los socios pueden dirigir a sus clientes a él. Se regenera cada seis horas e indica la hora de actualización y las fuentes.

## Lo que aún no cubre

- Hay avisos para paquetes de **Debian 12 y 13** y **Ubuntu 20.04, 22.04, 24.04 y 25.10** (el tracker de Debian ya no lista Debian 11). No se ofrecen las correcciones que requieren Ubuntu Pro, porque una actualización normal no puede instalarlas. Las distribuciones basadas en RPM y Alpine aún no están en el feed.
- **Las aplicaciones de Windows y macOS se inventarían**, pero sus avisos aún no están en el feed. Mientras tanto, esos equipos no muestran hallazgos; eso
  significa "no cubierto", no "no vulnerable".
- La severidad procede de la calificación de la distribución (Debian o Canonical), la lista de explotadas y la puntuación de predicción. Solo se muestra una puntuación CVSS en el texto de los avisos de Ubuntu.
- El análisis informa y no actualiza el software. Actualizar es una decisión del administrador.
