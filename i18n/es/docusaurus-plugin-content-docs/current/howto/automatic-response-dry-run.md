---
title: Probar la respuesta automática en simulación
sidebar_position: 8
description: Vea qué aislaría la respuesta automática antes de que cambie nada.
---

# Probar la respuesta automática en simulación

1. Abra **Respuesta** y busque **Respuesta automática**.
2. Ponga **Modo** en **Prueba en seco (solo registrar)**. Mantenga **Severidad mínima (4 a 6)** en 4 o más y **Detecciones distintas necesarias** en 2 o más.
3. Elija **Guardar**. No cambia nada en ningún equipo.
4. Después de unos días lea la lista de decisiones: las filas **Habría aislado**, **Retenido por un límite** y **Excluido** muestran qué haría Aplicar y por qué.
5. Añada a **No aislar nunca estos equipos (ids de dispositivo)** los equipos que jamás deben aislarse (por ejemplo, servidores).
6. Cuando las decisiones sean correctas, ponga **Modo** en **Aplicar**. Cada aislamiento termina solo al cabo de **Aislar durante (minutos)** y puede liberar un equipo antes desde **Respuesta**.
