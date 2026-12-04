---
title: Respuesta automática y Response Desk
sidebar_position: 8
description: Deje que el Controller aísle un equipo por sí solo dentro de los límites que fije, empiece en simulación y sepa qué se envía y qué se notifica por correo.
---

# Respuesta automática y Response Desk

Nexwall Endpoint detecta y contiene. La **respuesta automática** permite que el Controller aísle un equipo por sí solo cuando
se activan varias detecciones distintas en él. Está desactivada por defecto.

## Respuesta automática

Abra **Respuesta**, sección **Respuesta automática**.

| Opción | Significado |
|---|---|
| **Modo** | **Off** no hace nada. **Dry run** (simulación) registra lo que habría ocurrido y no cambia nada. **Enforce** aísla. |
| **Severidad mínima (4 a 6)** | Solo cuentan las detecciones con esta severidad o mayor. |
| **Detecciones distintas necesarias** en **Dentro de (minutos)** | Corroboración: una regla ruidosa no basta. |
| **Aislar durante (minutos)** | Todo aislamiento termina solo después de este tiempo. |
| **Máximo de aislamientos por hora**, **Máximo por equipo y día** | Límites de frecuencia. Una decisión por encima de un límite se registra como retenida por un límite. |
| **Solo estos identificadores de regla** | Vacío significa cualquier detección. |
| **Nunca aislar estos equipos** | Identificadores de dispositivo que siempre se excluyen. |

Empiece con **Dry run** durante unos días y lea la lista de decisiones bajo las opciones: cada fila muestra el equipo, la
decisión (aislado, aislaría, retenido por un límite, excluido) y el motivo. Cambie a **Enforce** cuando las decisiones
sean las que usted habría tomado.

Los hallazgos de software vulnerable, las alertas de salud y los registros que Nexwall genera sobre sus propios pasos de respuesta nunca cuentan como
detecciones. El aislamiento conserva la conexión con el Controller, de modo que puede liberar el equipo desde la consola.

## Response Desk (asistente opcional)

Response Desk es un servicio de asistente operado por Nexwall. En **Respuesta**, elija cómo funciona:

- **Off**: no se envía nada.
- **Recommend**: el asistente propone un aislamiento o una liberación y una persona lo aprueba en la consola.
- **Act**: las solicitudes dentro de sus límites se aprueban solas.

Cuando está activo, el Controller envía las detecciones de cada equipo (regla, severidad, título, técnicas y acciones de
respuesta recientes). Nunca envía archivos, comandos, usuarios ni eventos, ni hallazgos de vulnerabilidades. El asistente solo puede
pedir un aislamiento con límite de tiempo o una liberación; sus límites siguen aplicándose y cada solicitud queda en la
**Auditoría**. Puede desactivarlo en cualquier momento.

## Correo de cada paso

Las alertas y cada paso de una acción de respuesta (solicitada, aprobada, rechazada, cancelada, exitosa, fallida) se envían a sus
rutas de notificación (**Configuración**, **Rutas de notificación**). El mensaje indica la acción, el estado y quién la solicitó.
El motivo y el resultado permanecen en la consola.

El operador del Controller define el relé de correo (consulte [Relé de correo](install.md#relé-de-correo-operador)).
