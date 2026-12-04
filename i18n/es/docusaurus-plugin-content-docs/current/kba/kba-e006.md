---
title: "KBA-E006: El agente rechaza el feed de avisos"
sidebar_position: 6
description: "Un feed se rechaza por completo si falla la firma, la antigüedad, la caducidad o el contenido."
---

# El agente rechaza el feed de avisos

## Síntoma
El registro dice que el feed de avisos fue rechazado, o que el módulo de vulnerabilidades no es conforme.

## Causas
| Mensaje | Significado | Solución |
|---|---|---|
| signature does not verify | El feed no fue firmado con la clave en la que confía el agente. | Dé al agente la clave pública correcta (`NEXWALL_ADVISORY_KEY`) o vuelva a firmar el feed. Durante una rotación de claves indique ambos identificadores. |
| feed is older than the one already in use | El número de secuencia es menor que el usado antes. | Publique un feed con una secuencia mayor. Las secuencias crecen con cada compilación. |
| feed has expired | El feed supera su validez (21 días). | Recompile y publique. La causa habitual es una tarea de compilación detenida. |
| invalid feed | Una entrada está mal formada. | Recompile; el generador valida antes de firmar. |

Mientras un feed es rechazado se sigue usando el anterior y no se cierra ningún hallazgo.
