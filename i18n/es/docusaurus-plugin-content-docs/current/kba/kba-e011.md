---
title: "KBA-E011: Recopilar un paquete de diagnóstico para soporte"
sidebar_position: 11
description: "Un comando en el equipo y otro en el servidor; no incluye claves ni tokens."
---

# Recopilar un paquete de diagnóstico para soporte

## Equipo
Linux: `nx-agent diag` genera `nexwall-diag-<time>.tar.gz`. Windows: el servicio registra en el Registro de eventos, origen `NexwallAgent`; exporte la última hora.

## Servidor
`nexwall-ctl diag` en un Controller propio. En un Controller alojado, el socio o el soporte pueden leer los registros del servicio.

Envíe el paquete con la hora del problema, lo que hizo y lo que esperaba.
