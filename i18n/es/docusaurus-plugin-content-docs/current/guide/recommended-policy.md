---
title: Política base recomendada
sidebar_position: 6
description: Las opciones con las que empieza toda organización nueva y cómo cambiarlas.
---

# Política base recomendada

Un Controller nuevo empieza con una **política base recomendada**. Está por debajo de cualquier política que usted escriba, de modo que cualquier política reemplaza una
opción de la base para los equipos a los que se aplica. Una opción guardada como **off** queda desactivada.

| Opción | Empieza como | Contenido |
|---|---|---|
| Control de aplicaciones | monitor | Categorías: herramientas de hacking, minería de criptomonedas, intercambio de archivos (peer-to-peer), túneles VPN y proxy. Las herramientas de acceso remoto no se incluyen porque muchas organizaciones las usan legítimamente. |
| Protección web | monitor | Categorías: malware, phishing, hacking, cryptojacking, stalkerware, piratería |
| Control de dispositivos | monitor | El almacenamiento USB se informa (y se bloquea al aplicar enforce) |
| Protección contra amenazas | monitor | Reglas de detección predeterminadas |
| Firmas de malware (YARA) | monitor | Familias de malware conocidas en programas y scripts nuevos y modificados |
| Inventario de software y análisis de vulnerabilidades | on | Cada hora |

Todo lo protector empieza en **monitor** para que nada se rompa el primer día. Cuando esté listo, establezca el modo
**enforce** en una política (consulte [Aplicar bloqueo](enforcement.md)). El socio puede ajustar la base para la organización.

Nexwall mantiene actualizadas las listas gestionadas detrás de las categorías; usted elige categorías, no programas ni dominios individuales.
